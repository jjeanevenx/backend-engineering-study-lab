# Treino .NET/C# — Sessão 2: DI, lifetimes e concorrência

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../concorrencia-e-runtime/01-async-await-thread-pool-e-escalabilidade.md) · [Próxima](../resiliencia-e-operacao/03-httpclient-connection-pooling-e-resiliencia.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Nível:** Pleno → Sênior  
**Foco:** `Singleton`, `Scoped`, `Transient`, `BackgroundService` e segurança de concorrência.

Na sessão anterior, trabalhamos `async/await`, I/O-bound, CPU-bound e backpressure. Agora vamos conectar concorrência com um problema muito comum em produção: **lifetime incorreto de dependências**.

## Cenário

Você possui um Worker que consome mensagens e persiste alterações com EF Core:

```csharp
public class PaymentWorker : BackgroundService
{
    private readonly IPaymentRepository _repository;

    public PaymentWorker(IPaymentRepository repository)
    {
        _repository = repository;
    }

    protected override async Task ExecuteAsync(
        CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            var messages = await ReceiveMessagesAsync(stoppingToken);

            await Parallel.ForEachAsync(
                messages,
                new ParallelOptions
                {
                    MaxDegreeOfParallelism = 20,
                    CancellationToken = stoppingToken
                },
                async (message, ct) =>
                {
                    await _repository.ProcessAsync(message, ct);
                });
        }
    }
}
```

E:

```csharp
services.AddDbContext<AppDbContext>();

services.AddScoped<IPaymentRepository, PaymentRepository>();

services.AddHostedService<PaymentWorker>();
```

Parece razoável, mas há um problema arquitetural importante.

### O lifetime do `BackgroundService`

`AddHostedService<PaymentWorker>()` registra o hosted service como **Singleton**.

Já `AppDbContext` e `PaymentRepository` são `Scoped`.

Em uma API ASP.NET Core, normalmente temos:

```text
HTTP Request
     │
     ▼
DI Scope
 ├─ Controller
 ├─ Service
 ├─ Repository
 └─ DbContext
     │
     ▼
fim request
     │
 Dispose()
```

O request fornece naturalmente uma fronteira de scope.

Um `BackgroundService` não possui essa fronteira automaticamente:

```text
Application
    │
    ▼
PaymentWorker
   Singleton
    │
    ├────────── horas
    ├────────── dias
    └────────── semanas
```

Por isso, injetar diretamente uma dependência `Scoped` no worker é conceitualmente incorreto e, com validação adequada do container, pode resultar no clássico erro:

```text
Cannot consume scoped service
from singleton
```

---

## Como resolver

Injete `IServiceScopeFactory`:

```csharp
public sealed class PaymentWorker(
    IServiceScopeFactory scopeFactory)
    : BackgroundService
{
    protected override async Task ExecuteAsync(
        CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            var messages =
                await ReceiveMessagesAsync(stoppingToken);

            await Parallel.ForEachAsync(
                messages,
                new ParallelOptions
                {
                    MaxDegreeOfParallelism = 20,
                    CancellationToken = stoppingToken
                },
                async (message, ct) =>
                {
                    await using var scope =
                        scopeFactory.CreateAsyncScope();

                    var processor =
                        scope.ServiceProvider
                            .GetRequiredService<IPaymentProcessor>();

                    await processor.ProcessAsync(message, ct);
                });
        }
    }
}
```

Registro:

```csharp
services.AddScoped<IPaymentProcessor, PaymentProcessor>();
services.AddScoped<IPaymentRepository, PaymentRepository>();

services.AddDbContext<AppDbContext>();

services.AddHostedService<PaymentWorker>();
```

Agora cada processamento possui sua própria unidade de trabalho:

```text
                    PaymentWorker
                      Singleton
                         │
        ┌────────────────┼────────────────┐
        ▼                ▼                ▼
     Scope A          Scope B          Scope C
        │                │                │
 Processor A        Processor B       Processor C
        │                │                │
 Repository A       Repository B      Repository C
        │                │                │
 DbContext A        DbContext B       DbContext C
```

Quando termina:

```text
Scope A
  │
  ├─ DbContext
  ├─ Repository
  └─ Processor
       │
       ▼
    Dispose
```

Isso é particularmente importante porque `DbContext` **não é thread-safe**.

---

# Pergunta de decisão arquitetural

Considere esta alternativa:

```csharp
public class PaymentRepository
{
    private readonly AppDbContext _context;

    public async Task ProcessAsync(...)
    {
        ...
    }
}
```

O desenvolvedor percebe problemas de concorrência e propõe:

```csharp
services.AddSingleton<AppDbContext>();
services.AddSingleton<IPaymentRepository, PaymentRepository>();
```

Argumento:

> "Assim teremos apenas uma conexão com o banco e economizaremos recursos."

### Você aprovaria?

**Não.**

Há dois erros conceituais.

Primeiro, `DbContext` representa uma **Unit of Work**, não uma conexão global da aplicação.

Segundo, tornar o `DbContext` Singleton faria múltiplos processamentos concorrentes compartilharem estado:

```text
Message A ─┐
Message B ─┼──► mesmo DbContext
Message C ─┤
Message D ─┘
```

Isso pode produzir problemas de concorrência, tracking incorreto e exceções relacionadas a operações simultâneas.

Além disso:

```text
DbContext
    │
    ▼
DB Connection Pool
    │
    ├─ Connection 1
    ├─ Connection 2
    ├─ Connection 3
    └─ ...
```

Você normalmente **não mantém um único `DbConnection` para economizar conexões**. O provider utiliza connection pooling.

Criar e descartar `DbContext` não significa necessariamente criar e destruir uma conexão TCP física a cada operação.

---

# Os três lifetimes

A regra básica é:

```text
Transient
    ↓
nova instância sempre que resolvida

Scoped
    ↓
uma instância por scope

Singleton
    ↓
uma instância para toda aplicação
```

Exemplo:

```csharp
services.AddTransient<IValidator, PaymentValidator>();

services.AddScoped<IPaymentRepository, PaymentRepository>();

services.AddSingleton<IMetricsCollector, MetricsCollector>();
```

Mas chegar ao nível Sênior exige ir além de decorar essa definição.

A pergunta importante passa a ser:

> **Qual é a fronteira de estado dessa dependência?**

Se a classe contém estado mutável:

```csharp
public class Counter
{
    private int _value;

    public void Increment()
    {
        _value++;
    }
}
```

registrá-la como Singleton significa que várias threads podem acessar `_value`.

E:

```csharp
_value++;
```

não é atomicamente equivalente a:

```text
read
increment
write
```

Duas threads podem produzir:

```text
Thread A: read 10
Thread B: read 10

Thread A: write 11
Thread B: write 11
```

Esperávamos:

```text
12
```

Obtivemos:

```text
11
```

Agora lifetime virou também um problema de **thread safety**.

---

# Exercício

Você encontra:

```csharp
services.AddSingleton<PaymentService>();
services.AddScoped<PaymentRepository>();
services.AddSingleton<PaymentCache>();
services.AddTransient<PaymentValidator>();
```

E:

```csharp
public class PaymentService
{
    private readonly PaymentRepository _repository;
    private readonly PaymentCache _cache;

    public PaymentService(
        PaymentRepository repository,
        PaymentCache cache)
    {
        _repository = repository;
        _cache = cache;
    }
}
```

Qual dependência merece atenção imediata?

### Solução comentada

Esta:

```text
Singleton PaymentService
        │
        ▼
Scoped PaymentRepository
```

Você criou uma dependência de vida curta sendo capturada por uma de vida longa:

```text
Singleton
    │
    ▼
Scoped
```

Uma regra mental útil é:

```text
Singleton ──X──► Scoped
```

O Singleton pode depender diretamente de outro Singleton, e dependências de lifetime menor precisam ser tratadas respeitando uma fronteira apropriada de resolução.

Mas existe uma segunda pergunta de nível Sênior:

```text
PaymentCache = Singleton
```

Isso **não é automaticamente errado**.

Você precisa perguntar:

```text
Possui estado mutável?
        │
        ├─ não → provavelmente tranquilo
        │
        └─ sim
             │
             ▼
        é thread-safe?
```

É essa análise que diferencia conhecer DI de compreender suas consequências em produção.

---

## Desafio

Você possui:

```text
SQS
 │
 ▼
PaymentWorker
 │
 ├── concorrência = 20
 │
 ▼
PaymentProcessor
 │
 ▼
EF Core
 │
 ▼
Aurora
```

Há **5 pods** do worker.

Cada pod processa no máximo **20 mensagens simultaneamente**.

Portanto, potencialmente:

```text
5 × 20 = 100
```

operações podem chegar simultaneamente à camada de dados.

Agora suponha que o connection pool permita **50 conexões por pod**.

Pergunta para você trabalhar até a próxima sessão:

> Se amanhã você aumentar o KEDA de 5 para 50 pods para eliminar um backlog no SQS, qual novo gargalo pode aparecer mesmo que CPU e memória dos pods estejam excelentes?

Pista:

```text
SQS backlog
      │
      ▼
KEDA escala
  5 → 50 pods
      │
      ▼
concorrência cresce
      │
      ▼
????
      │
      ▼
Aurora
```

O raciocínio que quero desenvolver daqui para frente é justamente esse: **otimização local não implica escalabilidade sistêmica**. Na próxima progressão, esse cenário permite entrar em connection pooling, saturação de downstream, `HttpClient`, `SocketsHttpHandler` e resiliência sem repetir os conceitos anteriores.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../concorrencia-e-runtime/01-async-await-thread-pool-e-escalabilidade.md) · [Próxima](../resiliencia-e-operacao/03-httpclient-connection-pooling-e-resiliencia.md)
