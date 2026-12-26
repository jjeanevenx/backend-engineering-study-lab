# Treino .NET/C# — Sessão 19: Testes avançados, Fault Injection e consistência em sistemas distribuídos

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../resiliencia-e-operacao/18-sre-slos-error-budgets-e-confiabilidade-em-sistemas-distribuidos.md) · [Próxima](../arquitetura-e-ddd/20-ddd-avancado-aggregates-e-fronteiras-de-consistencia.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

Nível: Sênior · 25–30 minutos · .NET 8+ · xUnit · Testcontainers · EF Core · AWS SQS

**Objetivo:** desenvolver testes capazes de comprovar que uma aplicação permanece consistente diante de falhas de infraestrutura, concorrência, duplicidade de mensagens e interrupções inesperadas.

Na sessão anterior, estudamos SRE, SLOs e Error Budgets. Hoje vamos avançar para uma competência essencial: demonstrar, por meio de testes automatizados, que as garantias arquiteturais realmente funcionam.

## 1. Cenário: reconciliação financeira de empréstimos consignados

Considere um Worker responsável por processar 500 mil movimentos financeiros diariamente.

A aplicação recebe mensagens do SQS, consulta os contratos, realiza a reconciliação, persiste os resultados no Aurora MySQL e publica eventos para outros sistemas.

Cada fronteira entre componentes representa um ponto potencial de falha que precisa ser considerado nos testes.

O time possui 95% de cobertura de código. Entretanto, durante um incidente em produção, alguns movimentos foram reconciliados duas vezes e outros não tiveram seus eventos publicados.

**Como isso é possível com uma cobertura tão elevada?**

Porque cobertura de código demonstra quais instruções foram executadas durante os testes. Ela não demonstra que as garantias de consistência, atomicidade e recuperação foram validadas.

---

## 2. Estratégia de testes para sistemas distribuídos

Um engenheiro Sênior precisa escolher o tipo de teste de acordo com o risco que deseja controlar.

| Tipo de teste | O que valida |
|--------|--------|
| Unit Test | Regras de negócio e invariantes |
| Integration Test | Banco, transações e adapters reais |
| Contract Test | Compatibilidade entre produtores e consumidores |
| Concurrency Test | Race conditions e operações simultâneas |
| Fault Injection Test | Comportamento diante de falhas induzidas |
| End-to-End Test | Fluxo completo entre componentes |
| Load Test | Capacidade, latência e saturação |
| Property-Based Test | Propriedades válidas para diferentes entradas |

```svg


![Diagrama da sessão 19](../assets/session-19-1.svg)


```

A pirâmide é uma referência, não uma proporção obrigatória. A distribuição dos testes deve refletir os riscos da aplicação.

Em sistemas financeiros, testes de integração e concorrência são especialmente importantes porque mocks não reproduzem necessariamente locks, constraints, isolamento transacional ou conflitos de escrita.

## 3. Identificando uma Race Condition

Considere a seguinte implementação de idempotência:

```csharp
public async Task ProcessAsync(
    PaymentMessage message,
    CancellationToken ct)
{
    var alreadyProcessed = await db.ProcessedMessages
        .AnyAsync(x => x.Id == message.Id, ct);

    if (alreadyProcessed)
        return;

    await ApplyPaymentAsync(message, ct);

    db.ProcessedMessages.Add(
        new ProcessedMessage(message.Id));

    await db.SaveChangesAsync(ct);
}
```

À primeira vista, o código parece impedir pagamentos duplicados.

Mas o que acontece quando dois Workers recebem simultaneamente a mesma mensagem?

#### Race condition — Check-then-act

Esse antipadrão é conhecido como **TOCTOU — Time of Check to Time of Use**.

Existe uma janela entre verificar a condição e executar a operação.

Uma consulta `AnyAsync()` não é um mecanismo de exclusão mútua.

---

## 4. Solução arquitetural: Transactional Inbox e Outbox

Para garantir consistência, podemos combinar dois padrões arquiteturais.

**Transactional Inbox:** registra de maneira persistente quais mensagens já foram processadas.

**Transactional Outbox:** registra eventos que precisam ser publicados após uma transação de negócio.

**Mensagem SQS**

Uma única transação MySQL

COMMIT

ACK no SQS

Outbox Publisher

Publicação independente

A chave da Inbox precisa possuir uma constraint de unicidade no banco.

```csharp
modelBuilder.Entity<InboxMessage>()
    .HasKey(x => x.MessageId);
```

Exemplo simplificado do processamento:

```csharp
public async Task ProcessAsync(
    PaymentMessage message,
    CancellationToken ct)
{
    await using var transaction =
        await db.Database.BeginTransactionAsync(ct);

    db.InboxMessages.Add(
        new InboxMessage(message.Id));

    // Reserva a chave dentro da transação.
    await db.SaveChangesAsync(ct);

    var payment = await db.Payments
        .SingleAsync(
            x => x.Id == message.PaymentId, ct);

    payment.Apply(message.Amount);

    db.OutboxMessages.Add(
        OutboxMessage.From(payment));

    await db.SaveChangesAsync(ct);

    await transaction.CommitAsync(ct);
}
```

Se outra transação tentar registrar a mesma chave, o banco impedirá a duplicidade.

O código pressupõe que todos os efeitos de negócio estejam na mesma transação local. A violação da constraint da Inbox deve ser tratada especificamente, com rollback e descarte do contexto antes de continuar.

Não capture indiscriminadamente qualquer `DbUpdateException` como se fosse uma mensagem duplicada.

### Limitações importantes

O Transactional Outbox não garante publicação exatamente uma vez. Se o publicador enviar o evento e falhar antes de marcá-lo como publicado, poderá enviá-lo novamente.

Os consumidores downstream também precisam ser idempotentes.

Além disso, duas mensagens diferentes que alteram o mesmo contrato podem provocar conflitos de atualização. A Inbox resolve duplicidade de mensagens, mas não substitui controle de concorrência sobre entidades de negócio.

---

## 5. Testcontainers: testando com um banco real

O provider InMemory do EF Core é insuficiente para validar diversas garantias de um banco relacional.

Por exemplo, ele não reproduz fielmente constraints relacionais, isolamento transacional, deadlocks ou comportamento de locks do MySQL.

Podemos utilizar Testcontainers para executar uma instância real do MySQL durante os testes.

```bash
dotnet add package Testcontainers.MySql
dotnet add package Microsoft.NET.Test.Sdk
dotnet add package xunit
dotnet add package xunit.runner.visualstudio
```

### Configurando uma fixture

Exemplo utilizando xUnit v2:

```csharp
using Testcontainers.MySql;
using Xunit;

public sealed class MySqlFixture : IAsyncLifetime
{
    private readonly MySqlContainer _container =
        new MySqlBuilder()
            .WithImage("mysql:8.0")
            .WithDatabase("financial_tests")
            .WithUsername("test_user")
            .WithPassword("test_password")
            .Build();

    public string ConnectionString =>
        _container.GetConnectionString();

    public async Task InitializeAsync()
    {
        await _container.StartAsync();
    }

    public async Task DisposeAsync()
    {
        await _container.DisposeAsync();
    }
}
```

A fixture pode ser compartilhada entre testes, enquanto cada teste mantém isolamento adequado dos seus dados.

Em um projeto real, utilize migrations para preparar o schema e fixe uma versão da imagem compatível com o ambiente de produção.

**Observação:** MySQL em container melhora significativamente a fidelidade dos testes, mas não reproduz todas as características operacionais do Aurora MySQL.

Referência: [Testcontainers para .NET — MySQL](https://dotnet.testcontainers.org/modules/mysql/).

---

## 6. Testando concorrência de maneira determinística

Um erro comum é escrever um teste assim:

```csharp
await Task.WhenAll(
    processor.ProcessAsync(message, ct),
    processor.ProcessAsync(message, ct));
```

Isso não garante que as operações atinjam simultaneamente a região crítica.

O teste pode passar diversas vezes simplesmente porque o escalonamento favoreceu uma execução sequencial.

Uma estratégia melhor é utilizar um ponto de sincronização controlado.

```csharp
public sealed class AsyncGate
{
    private readonly int _participants;

    private int _arrived;

    private readonly TaskCompletionSource<bool> _gate =
        new(TaskCreationOptions.RunContinuationsAsynchronously);

    public AsyncGate(int participants)
    {
        _participants = participants;
    }

    public async Task WaitAsync(CancellationToken ct)
    {
        if (Interlocked.Increment(ref _arrived)
            == _participants)
        {
            _gate.TrySetResult(true);
        }

        await _gate.Task.WaitAsync(ct);
    }
}
```

No teste, os dois processadores devem passar pelo gate antes de tentar registrar a mesma chave de idempotência.

```csharp
[Fact]
public async Task DuplicateMessage_ShouldApplyPaymentOnce()
{
    using var cts = new CancellationTokenSource(
        TimeSpan.FromSeconds(15));

    var message = CreatePaymentMessage();

    var gate = new AsyncGate(2);

    await Task.WhenAll(
        ProcessInNewScopeAsync(message, gate, cts.Token),
        ProcessInNewScopeAsync(message, gate, cts.Token));

    var result = await LoadPaymentAsync(message.PaymentId);

    Assert.Equal(message.Amount, result.AppliedAmount);

    Assert.Equal(
        1,
        await CountInboxMessagesAsync(message.Id));

    Assert.Equal(
        1,
        await CountOutboxMessagesAsync(message.Id));
}
```

Os métodos auxiliares representam a infraestrutura do laboratório. Cada processamento deve utilizar seu próprio escopo de DI e `DbContext`.

O gate deve ser inserido antes da aquisição do lock ou da tentativa de inserção da Inbox, evitando criar um deadlock artificial no próprio teste.

### O que estamos validando?

Não estamos apenas verificando se um método foi chamado uma vez.

Estamos comprovando três invariantes persistidas: o efeito financeiro ocorreu uma única vez, existe um único registro de processamento e existe um único evento correspondente na Outbox.

---

## 7. Fault Injection: simulando falhas nos pontos críticos

Fault Injection consiste em introduzir falhas controladas para verificar o comportamento do sistema.

Considere os seguintes pontos de falha:

### Simulador de falhas distribuídas

Selecione o ponto em que a aplicação falha

---

**Estado persistido**

**Estado da mensageria**

---

**Comportamento esperado na recuperação**

### Implementando pontos de falha

Uma abordagem é criar uma abstração utilizada para introduzir falhas determinísticas nos testes.

```csharp
public enum FailurePoint
{
    BeforeCommit,
    AfterCommit,
    BeforePublish,
    AfterPublish
}

public interface IFaultInjector
{
    void Check(FailurePoint point);
}
```

Implementação para testes:

```csharp
public sealed class TestFaultInjector(
    FailurePoint target) : IFaultInjector
{
    public void Check(FailurePoint point)
    {
        if (point == target)
        {
            throw new InjectedFailureException(
                point.ToString());
        }
    }
}
```

Dentro do fluxo de processamento:

```csharp
faultInjector.Check(FailurePoint.BeforeCommit);

await transaction.CommitAsync(ct);

faultInjector.Check(FailurePoint.AfterCommit);

await consumer.DeleteAsync(message, ct);
```

Em produção, utilize uma implementação que não introduza falhas, ou mantenha esses mecanismos restritos ao ambiente de testes.

Para simular falhas reais de rede, latência e interrupção de conexões, uma alternativa é utilizar [Toxiproxy](https://github.com/Shopify/toxiproxy) em conjunto com Testcontainers.

Uma exceção injetada não reproduz completamente um encerramento abrupto do processo. Para validar esse comportamento, também são necessários testes que interrompam efetivamente o Worker.

---

## 8. Testes determinísticos com `TimeProvider`

Imagine que uma mensagem só possa ser reprocessada após cinco minutos.

Uma implementação dependente diretamente de `DateTime.UtcNow` torna os testes temporais menos previsíveis.

Podemos utilizar `TimeProvider`, disponível no .NET 8.

```csharp
public sealed class RetryPolicy(TimeProvider clock)
{
    public bool CanRetry(DateTimeOffset failedAt)
    {
        return clock.GetUtcNow() >=
            failedAt.AddMinutes(5);
    }
}
```

Registro em produção:

```csharp
services.AddSingleton<TimeProvider>(
    TimeProvider.System);
```

Instale o pacote de testes:

```bash
dotnet add package Microsoft.Extensions.TimeProvider.Testing
```

Teste:

```csharp
using Microsoft.Extensions.Time.Testing;

[Fact]
public void ShouldRetryOnlyAfterFiveMinutes()
{
    var clock = new FakeTimeProvider(
        new DateTimeOffset(
            2026, 11, 26, 8, 0, 0, TimeSpan.Zero));

    var policy = new RetryPolicy(clock);

    var failedAt = clock.GetUtcNow();

    clock.Advance(TimeSpan.FromMinutes(4));

    Assert.False(policy.CanRetry(failedAt));

    clock.Advance(TimeSpan.FromMinutes(1));

    Assert.True(policy.CanRetry(failedAt));
}
```

O teste valida cinco minutos de comportamento sem precisar esperar cinco minutos reais.

Esse mecanismo também é útil para testar expiração de registros de idempotência, deadlines, leases, janelas de processamento e regras temporais de negócio.

---

## 9. Exercício de decisão arquitetural

O time implementou uma plataforma de pagamentos com as seguintes características:

| Indicador | Resultado |
|--------|--------|
| Cobertura de código | 95% |
| Testes unitários | 850 |
| Testes de integração | 0 |
| Testes de concorrência | 0 |
| Testes de recuperação | 0 |
| Persistência nos testes | EF Core InMemory |

Durante uma revisão, o desenvolvedor afirma que o sistema está pronto para produção porque atingiu a meta de cobertura.

**Qual decisão você defenderia como responsável técnico?**

Aprovar, porque 95% de cobertura demonstra confiabilidade.

Exigir 100% de cobertura unitária antes da publicação.

Validar as invariantes financeiras com banco real, testes concorrentes e falhas induzidas.

Substituir todos os testes unitários por testes end-to-end.

[Ver solução comentada]

---

## 10. Desafio avançado: Property-Based Testing

Testes tradicionais utilizam exemplos previamente definidos.

Property-Based Testing verifica propriedades que devem permanecer verdadeiras para diferentes entradas geradas automaticamente.

Em um sistema financeiro, podemos definir propriedades como:

- Reprocessar a mesma mensagem N vezes não altera o resultado financeiro após o primeiro processamento.
- A soma dos lançamentos de uma operação contábil de partidas dobradas deve permanecer igual a zero.
- Uma transação revertida não deve deixar eventos persistidos na Outbox.
- Uma mensagem confirmada deve possuir um processamento durável correspondente.
- A ordem de chegada de operações independentes não deve alterar o resultado final.

Ferramentas como [FsCheck](https://fscheck.github.io/FsCheck/) permitem aplicar essa técnica em projetos .NET.

A vantagem é encontrar combinações de entradas e casos extremos que o desenvolvedor talvez não tenha considerado ao escrever testes convencionais.

---

## 11. Laboratório prático — nível Sênior

Implemente um pequeno sistema de reconciliação financeira utilizando .NET 8, EF Core, MySQL, xUnit e Testcontainers.

O sistema deve possuir Inbox, Outbox e processamento idempotente.

### Matriz de testes obrigatórios

| Cenário | Resultado esperado |
|--------|--------|
| Mensagem válida | Efeito financeiro persistido |
| Mesma mensagem recebida 10 vezes | Um único efeito |
| 20 mensagens idênticas simultâneas | Um único efeito |
| Falha antes do commit | Nenhuma alteração parcial |
| Falha depois do commit | Reprocessamento sem duplicidade |
| Falha na publicação | Evento recuperável na Outbox |
| Falha após publicação | Consumidor downstream deduplica |
| Banco temporariamente indisponível | Recuperação sem perda |
| Expiração do prazo | Comportamento temporal correto |
| Atualizações concorrentes no contrato | Nenhuma atualização perdida |

**Progresso do laboratório**

### %

de 8 etapas concluídas.

### Pergunta adicional de arquitetura

Se a Inbox estiver no DynamoDB e o efeito financeiro estiver no Aurora MySQL, ainda podemos garantir atomicidade utilizando uma transação do EF Core?

**Não.** A transação do EF Core não abrange automaticamente o DynamoDB.

Nesse cenário, precisamos redesenhar a fronteira de consistência, considerar operações condicionais, idempotência no armazenamento do efeito financeiro, reconciliação ou uma estratégia de coordenação distribuída.

Sempre que possível, manter o registro de idempotência e o efeito financeiro dentro da mesma fronteira transacional simplifica consideravelmente a garantia de consistência.

---

## 12. Treino de comunicação técnica

Imagine que sua liderança questione por que precisamos investir em testes de integração se já possuímos 95% de cobertura.

Uma resposta de referência, em aproximadamente 30 segundos:

> A cobertura atual demonstra que grande parte do código é executada pelos testes, mas não valida nossas garantias transacionais e de concorrência. Em um sistema financeiro, precisamos comprovar que falhas e reentregas não provocam pagamentos duplicados ou perda de eventos. Recomendo adicionar testes de integração com banco real e simulações de falhas nos fluxos críticos, reduzindo o risco operacional antes da publicação.

## 13. Evolução de Pleno para Sênior

| Engenheiro Pleno | Engenheiro Sênior |
|--------|--------|
| Testa métodos | Testa invariantes |
| Valida o caminho feliz | Valida cenários de falha |
| Utiliza mocks | Escolhe o nível adequado de fidelidade |
| Busca cobertura | Prioriza cobertura de riscos |
| Testa operações isoladas | Testa interações concorrentes |
| Verifica exceções | Verifica consistência após recuperação |
| Testa funcionalidades | Valida garantias arquiteturais |

**Principal aprendizado:** um teste de qualidade não demonstra apenas que o sistema funciona quando tudo ocorre corretamente. Ele demonstra quais garantias permanecem válidas quando algo falha.

### Material complementar

- [Microsoft — Estratégias de testes com EF Core](https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy)
- [Testcontainers para .NET](https://dotnet.testcontainers.org/)
- [Microsoft — TimeProvider](https://learn.microsoft.com/en-us/dotnet/standard/datetime/timeprovider-overview)
- [FsCheck — Property-Based Testing](https://fscheck.github.io/FsCheck/)
- [AWS — Transactional Outbox Pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

**Próxima sessão — Arquitetura avançada e DDD:** Aggregate Roots, Domain Events, invariantes, fronteiras transacionais, consistência eventual e Saga Pattern. Vamos estudar como modelar operações financeiras complexas sem criar agregados gigantes, acoplamento excessivo ou transações distribuídas desnecessárias.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../resiliencia-e-operacao/18-sre-slos-error-budgets-e-confiabilidade-em-sistemas-distribuidos.md) · [Próxima](../arquitetura-e-ddd/20-ddd-avancado-aggregates-e-fronteiras-de-consistencia.md)
