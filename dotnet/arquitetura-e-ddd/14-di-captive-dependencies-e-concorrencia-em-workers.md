# Treino .NET/C# — Sessão 14: DI, Captive Dependencies e concorrência em Workers

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../resiliencia-e-operacao/13-asp-net-core-em-producao-health-checks-e-graceful-shutdown.md) · [Próxima](../concorrencia-e-runtime/15-concorrencia-avancada-e-backpressure-com-channel-t.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

(Pleno avançado → Sênior) 20 minutos · .NET 8+ · EKS · SQS · EF Core

**Objetivo:** compreender como o ciclo de vida dos serviços no container de DI afeta isolamento, segurança de concorrência e integridade dos dados em aplicações .NET.

Na sessão anterior, estudamos graceful shutdown e processamento seguro de mensagens. Hoje vamos investigar um problema que pode surgir mesmo quando o Worker possui controle de concorrência e idempotência: **compartilhar acidentalmente um `DbContext` entre operações simultâneas**.

## 1. Cenário: Worker financeiro processando mensagens em paralelo

Um Worker no EKS recebe mensagens do SQS e processa até 20 contratos simultaneamente.

O código foi implementado assim:

```csharp
public sealed class FinancialWorker(
    IPaymentProcessor processor,
    ISqsConsumer consumer) : BackgroundService
{
    protected override async Task ExecuteAsync(
        CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            var messages = await consumer.ReceiveAsync(ct);

            await Task.WhenAll(
                messages.Select(message =>
                    processor.ProcessAsync(message, ct)));
        }
    }
}
```

O serviço de processamento utiliza EF Core:

```csharp
public sealed class PaymentProcessor(AppDbContext db)
    : IPaymentProcessor
{
    public async Task ProcessAsync(
        PaymentMessage message,
        CancellationToken ct)
    {
        var payment = await db.Payments
            .SingleAsync(x => x.Id == message.PaymentId, ct);

        payment.Process();

        await db.SaveChangesAsync(ct);
    }
}
```

O time registra as dependências:

```csharp
services.AddDbContext<AppDbContext>();

services.AddScoped<IPaymentProcessor, PaymentProcessor>();

services.AddHostedService<FinancialWorker>();
```

**Qual é o problema?**

O `BackgroundService` é registrado como Singleton. Já `PaymentProcessor` e `AppDbContext` são Scoped.

O Worker está tentando capturar uma dependência Scoped dentro de um Singleton, criando uma *captive dependency*.

Com a validação de escopos habilitada, o container padrão pode rejeitar essa configuração. Sem essa validação, a dependência pode ficar associada ao escopo raiz e sobreviver por toda a execução do Worker.

Isso é especialmente perigoso porque `DbContext` **não é thread-safe**.

---

## 2. Revisão técnica: Singleton, Scoped e Transient

| Lifetime | Comportamento | Uso comum |
|--------|--------|--------|
| Singleton | Uma instância por container | Serviços stateless e thread-safe |
| Scoped | Uma instância por escopo | Unidade de trabalho, `DbContext` |
| Transient | Nova instância por resolução | Componentes leves e sem estado |

Em ASP.NET Core, normalmente existe um escopo por requisição HTTP.

Em `BackgroundService`, não existe um escopo por mensagem criado automaticamente.

Isso significa que precisamos definir explicitamente os limites da unidade de trabalho.

Arquitetura incorreta versus correta

Incorreto

Worker Singleton

DbContext compartilhado

Múltiplas mensagens utilizam o mesmo contexto.

Correto

Worker Singleton

Cada mensagem possui sua própria unidade de trabalho.

---

## 3. Implementação correta com `IServiceScopeFactory`

O Worker deve receber uma dependência Singleton segura, como `IServiceScopeFactory`, e criar um escopo para cada mensagem.

```csharp
public sealed class FinancialWorker(
    IServiceScopeFactory scopeFactory,
    ISqsConsumer consumer) : BackgroundService
{
    protected override async Task ExecuteAsync(
        CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            var messages = await consumer.ReceiveAsync(ct);

            await Task.WhenAll(
                messages.Select(message =>
                    ProcessMessageAsync(message, ct)));
        }
    }

    private async Task ProcessMessageAsync(
        PaymentMessage message,
        CancellationToken ct)
    {
        await using var scope =
            scopeFactory.CreateAsyncScope();

        var processor = scope.ServiceProvider
            .GetRequiredService<IPaymentProcessor>();

        await processor.ProcessAsync(message, ct);
    }
}
```

Agora cada chamada cria um escopo independente, com seu próprio `PaymentProcessor` e `AppDbContext`.

O exemplo está focado no isolamento de DI. Para produção, ainda precisamos limitar explicitamente a concorrência entre lotes, tratar exceções por mensagem e confirmar o SQS somente após o processamento persistido.

### Por que `CreateAsyncScope()`?

Ele permite descarte assíncrono de dependências que implementam `IAsyncDisposable`.

Isso é útil quando recursos precisam realizar operações assíncronas durante sua liberação.

---

## 4. Alternativa: `IDbContextFactory<TContext>`

Outra opção é utilizar uma fábrica de contextos.

```csharp
services.AddDbContextFactory<AppDbContext>(options =>
{
    options.UseMySql(
        connectionString,
        ServerVersion.AutoDetect(connectionString));
});
```

O processador pode criar um contexto por operação:

```csharp
public sealed class PaymentProcessor(
    IDbContextFactory<AppDbContext> factory)
{
    public async Task ProcessAsync(
        PaymentMessage message,
        CancellationToken ct)
    {
        await using var db =
            await factory.CreateDbContextAsync(ct);

        var payment = await db.Payments
            .SingleAsync(
                x => x.Id == message.PaymentId,
                ct);

        payment.Process();

        await db.SaveChangesAsync(ct);
    }
}
```

Essa abordagem oferece controle explícito sobre a criação e o descarte do contexto.

Entretanto, existe uma distinção importante: `IDbContextFactory` gerencia a criação de `DbContext`, mas não cria automaticamente um escopo para todas as outras dependências Scoped de uma operação.

Se o processamento depende de múltiplos repositórios, serviços Scoped e uma unidade de trabalho compartilhada, criar um escopo por mensagem pode representar melhor a fronteira transacional.

Também é importante lembrar que `AddDbContextPool` e `AddPooledDbContextFactory` reutilizam instâncias de contexto após o descarte. Isso não autoriza seu uso concorrente: cada instância continua precisando de uso exclusivo durante a operação.

---

## 5. Exercício de decisão arquitetural

Um Worker processa 500.000 mensagens por dia e utiliza três repositórios EF Core para executar uma única operação financeira.

O desenvolvedor propõe registrar cada repositório como Singleton e utilizar `IDbContextFactory` dentro deles.

**Qual decisão você tomaria?**

Aprovar, porque Singleton sempre melhora a performance.

Preferir uma unidade de trabalho Scoped por mensagem, compartilhada pelos repositórios envolvidos.

Criar um único `DbContext` global e proteger tudo com `lock`.

Registrar todos os componentes como Transient, sem outras alterações.

[Ver solução comentada]

---

## 6. O problema avançado: `Task.WhenAll` com o mesmo contexto

Considere:

```csharp
var payment = await db.Payments.FindAsync(
    [paymentId], ct);

await Task.WhenAll(
    UpdateLedgerAsync(db, payment!, ct),
    UpdateAuditAsync(db, payment!, ct));
```

Mesmo que ambos os métodos sejam assíncronos, eles estão utilizando a mesma instância de `DbContext` simultaneamente.

O EF Core não suporta múltiplas operações paralelas na mesma instância.

Uma implementação pode lançar:

```text
InvalidOperationException:
A second operation was started on this context instance
before a previous operation completed.
```

E a ausência dessa exceção não garante que o acesso concorrente seja seguro.

Se as operações precisam participar da mesma transação, normalmente devem utilizar o contexto sequencialmente ou ser reorganizadas para executar uma única unidade transacional.

Se forem realmente independentes, podem utilizar contextos distintos, mas nesse caso não compartilham automaticamente uma transação.

---

## 7. Desafio prático: concorrência controlada

Implemente um Worker com as seguintes características:

| Requisito | Valor |
|--------|--------|
| Concorrência máxima | 20 mensagens |
| Banco | Aurora MySQL |
| Processamento | 3 repositórios por mensagem |
| Unidade transacional | 1 por mensagem |
| Mensageria | SQS Standard |
| Idempotência | Persistente |
| Encerramento | Graceful shutdown |

**Critérios de aceitação:** cada mensagem deve possuir seu próprio escopo, todos os repositórios da mesma mensagem devem compartilhar a unidade de trabalho, nenhuma instância de `DbContext` pode ser utilizada simultaneamente, e falhas individuais não devem impedir o tratamento das demais mensagens.

Para controlar a concorrência, considere `Channel<T>` com capacidade limitada ou `SemaphoreSlim`, observando o comportamento de backpressure e cancelamento.

### Pergunta de aprofundamento

Você possui 10 pods, cada um com 20 mensagens concorrentes. O pool de conexões MySQL permite até 100 conexões por instância de aplicação, e o Aurora suporta um número limitado de conexões agregadas.

**O limite de 20 operações concorrentes por pod garante que o banco não será sobrecarregado?**

Não. A concorrência é distribuída entre pods, e cada operação pode executar múltiplas consultas. O número de conexões efetivamente utilizadas depende de abertura, retenção, transações e pooling.

É necessário dimensionar a capacidade agregada e observar métricas de conexões, tempo de espera e saturação do banco.

---

## Principal aprendizado

A injeção de dependência não é apenas uma ferramenta de organização de código. Em aplicações concorrentes, **o lifetime determina quem compartilha estado e por quanto tempo**.

Um engenheiro Sênior deve ser capaz de identificar dependências capturadas incorretamente, estabelecer escopos coerentes com as unidades de trabalho e avaliar o impacto dessas decisões na consistência e na escalabilidade.

**Próxima sessão:** concorrência avançada com `Channel<T>`, `SemaphoreSlim` e `Parallel.ForEachAsync` — como implementar backpressure, limitar operações em voo e evitar sobrecarga de dependências em pipelines de alto volume.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../resiliencia-e-operacao/13-asp-net-core-em-producao-health-checks-e-graceful-shutdown.md) · [Próxima](../concorrencia-e-runtime/15-concorrencia-avancada-e-backpressure-com-channel-t.md)
