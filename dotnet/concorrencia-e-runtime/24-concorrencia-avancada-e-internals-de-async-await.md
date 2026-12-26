# Treino .NET/C# — Sessão 24: Concorrência avançada e internals de async/await

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](23-clr-garbage-collector-e-gerenciamento-avancado-de-memoria.md) · [Próxima](../resiliencia-e-operacao/25-resiliencia-avancada-e-prevencao-de-falhas-em-cascata.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

15/12/2026  35–45 minutos  Pleno avançado → Sênior

**Tecnologias:** .NET 8+, C#, CLR, SQS, EKS, KEDA, OpenTelemetry e xUnit.

**Objetivo:** desenvolver aplicações concorrentes de alto throughput, compreender os mecanismos internos de execução assíncrona e evitar problemas de saturação em sistemas distribuídos.

Nas sessões 22 e 23, trabalhamos performance de acesso a dados, gerenciamento de memória e Garbage Collector. Hoje vamos conectar esses conhecimentos à concorrência.

**Pergunta central:** por que uma aplicação .NET pode apresentar CPU baixa, memória disponível e, mesmo assim, não conseguir processar novas requisições adequadamente?

---

## 1. Cenário: incidente em uma plataforma financeira

Considere um Worker responsável pela reconciliação de movimentos de empréstimos consignados, consumindo mensagens do SQS e realizando consultas a serviços externos e ao banco de dados.

Após um aumento no volume de processamento, os seguintes indicadores são observados:

CPU dos Workers

# 29%

Memória utilizada

# 48%

Latência p95

# 8,4 s

Baseline: 180 ms

Mensagens pendentes

# 180.000

Threads do Thread Pool

# 240

Baseline: 24

Itens na fila do Thread Pool

# 12.800



**Dados ilustrativos do gráfico:**

| time | Thread Pool — threads | CPU (%) |
| --- | --- | --- |
| 08:00 | 24 | 25 |
| 08:05 | 32 | 27 |
| 08:10 | 65 | 29 |
| 08:15 | 105 | 28 |
| 08:20 | 150 | 31 |
| 08:25 | 195 | 30 |
| 08:30 | 240 | 29 |





Telemetria hipotética. O crescimento do número de threads sem aumento proporcional da CPU é um indício de bloqueio, mas não constitui diagnóstico conclusivo.

A equipe sugere aumentar o número de pods. Entretanto, existe uma hipótese mais relevante: **Thread Pool Starvation**.

## 2. O que realmente acontece com async/await?

Um erro conceitual comum é acreditar que `async` cria automaticamente uma nova thread.

Considere:

```csharp
public async Task<decimal> GetBalanceAsync(
    long contractId,
    CancellationToken ct)
{
    var contract = await repository
        .GetByIdAsync(contractId, ct);

    return contract.Balance;
}
```

O compilador transforma esse método em uma estrutura denominada **Async State Machine**, responsável por controlar os estados da execução, preservar variáveis necessárias e permitir a retomada do método após uma operação assíncrona.

```svg


![Diagrama da sessão 24](../assets/session-24-1.svg)


```

Fluxo conceitual de uma operação de I/O genuinamente assíncrona. A continuação não precisa executar na mesma thread original.

Quando a operação aguardada ainda não terminou, o método pode suspender sua execução sem manter a thread bloqueada. Quando a operação termina, sua continuação pode ser executada.

Se a operação já estiver concluída ao chegar ao `await`, a execução pode prosseguir sincronamente.

### Estrutura conceitual gerada pelo compilador

```csharp
struct GetBalanceStateMachine : IAsyncStateMachine
{
    public int State;

    public AsyncTaskMethodBuilder<decimal> Builder;

    public void MoveNext()
    {
        // Controla os estados da execução.
        // Inicia ou retoma operações aguardadas.
        // Propaga resultados e exceções.
    }

    public void SetStateMachine(
        IAsyncStateMachine stateMachine)
    {
        Builder.SetStateMachine(stateMachine);
    }
}
```

Essa é uma representação simplificada, não o código IL efetivamente gerado pelo compilador.

| Conceito | Responsabilidade |
|--------|--------|
| `Task<T>` | Representar uma operação e seu resultado futuro |
| `await` | Aguardar sem necessariamente bloquear a thread |
| State Machine | Preservar e retomar o estado do método |
| Awaiter | Verificar conclusão e registrar continuação |
| Thread Pool | Disponibilizar threads para execução |
| `ExecutionContext` | Propagar contexto lógico de execução |

Uma `Task` não é uma thread. É uma abstração de uma operação que pode estar pendente, concluída, cancelada ou com falha.

---

## 3. Thread Pool Starvation

Considere a seguinte implementação em um serviço ASP.NET Core:

```csharp
public decimal GetBalance(long contractId)
{
    var contract = repository
        .GetByIdAsync(contractId)
        .Result;

    return contract.Balance;
}
```

O acesso a `.Result` bloqueia a thread enquanto a operação assíncrona não termina.

Esse antipadrão é conhecido como **sync-over-async**.

**Sync-over-async**

Threads aguardam a conclusão de operações.

**Async all the way**

Threads podem atender outras operações enquanto o I/O está pendente.

Outras operações que merecem atenção:

```csharp
task.Wait();

Task.WaitAll(tasks);

task.GetAwaiter().GetResult();

Thread.Sleep(1000);
```

Todas podem bloquear a thread chamadora. `GetAwaiter().GetResult()` não transforma uma operação bloqueante em assíncrona.

### Correção

```csharp
public async Task<decimal> GetBalanceAsync(
    long contractId,
    CancellationToken ct)
{
    var contract = await repository
        .GetByIdAsync(contractId, ct);

    return contract.Balance;
}
```

A assincronicidade deve ser propagada por toda a cadeia de execução, desde o endpoint ou Worker até o adaptador de infraestrutura.

### Starvation versus Deadlock

| Thread Pool Starvation | Deadlock |
|--------|--------|
| Threads disponíveis são insuficientes | Operações aguardam dependências que impedem seu progresso |
| A fila de trabalho tende a crescer | Operações envolvidas podem nunca terminar |
| O runtime pode adicionar threads | Adicionar threads não resolve necessariamente |
| Pode causar degradação progressiva | Pode provocar bloqueio permanente |

O ASP.NET Core não possui, por padrão, o mesmo `SynchronizationContext` do ASP.NET clássico. Isso reduz determinados cenários tradicionais de deadlock, mas não elimina starvation nem outras formas de deadlock.

---

## 4. Concorrência, paralelismo e assincronicidade

Esses três conceitos precisam ser diferenciados.

| Tipo de trabalho | Estratégia normalmente adequada |
|--------|--------|
| Consulta ao banco | `async/await` |
| Requisição HTTP | `async/await` |
| Consumo SQS | Concorrência assíncrona limitada |
| Cálculo matemático intensivo | Paralelismo controlado |
| Compressão de arquivos | Avaliar paralelismo CPU-bound |
| Pipeline produtor/consumidor | `Channel<T>` |
| Processamento distribuído | SQS, Workers e autoscaling |

### Quando utilizar Task.Run?

Para trabalho CPU-bound, `Task.Run()` pode ser útil em determinados contextos para deslocar a execução para o Thread Pool.

```csharp
var result = await Task.Run(
    () => CalculateFinancialRisk(data),
    ct);
```

Entretanto, envolver uma operação de I/O já assíncrona em `Task.Run()` normalmente acrescenta overhead desnecessário.

```csharp
// Desnecessário
await Task.Run(
    () => repository.GetByIdAsync(id, ct),
    ct);

// Preferível
await repository.GetByIdAsync(id, ct);
```

Em ASP.NET Core, `Task.Run()` também não aumenta a capacidade computacional disponível para executar trabalho CPU-bound.

---

## 5. Task.WhenAll e concorrência ilimitada

Imagine que o Worker receba 50 mil movimentos para processamento.

```csharp
await Task.WhenAll(
    movements.Select(
        movement => ProcessAsync(movement, ct)));
```

O problema não está no `Task.WhenAll()` em si, mas na ausência de um limite explícito de concorrência.

Essa implementação pode iniciar milhares de operações antes que as anteriores sejam concluídas, pressionando o banco, os serviços externos, o pool de conexões e a memória.

### Alternativa: Parallel.ForEachAsync

```csharp
await Parallel.ForEachAsync(
    movements,
    new ParallelOptions
    {
        MaxDegreeOfParallelism = 16,
        CancellationToken = ct
    },
    async (movement, token) =>
    {
        await ProcessAsync(movement, token);
    });
```

Agora existem, no máximo, 16 iterações simultâneas desse loop.

O valor 16 é ilustrativo. O limite ideal depende da capacidade dos serviços downstream, do orçamento de conexões, da memória e da latência.

### Alternativa: SemaphoreSlim

```csharp
using var semaphore = new SemaphoreSlim(16);

var tasks = movements.Select(async movement =>
{
    await semaphore.WaitAsync(ct);

    try
    {
        await ProcessAsync(movement, ct);
    }
    finally
    {
        semaphore.Release();
    }
});

await Task.WhenAll(tasks);
```

Embora essa abordagem limite as operações dentro da região protegida, ainda pode criar milhares de tarefas aguardando o semáforo.

| Estratégia | Limita operações ativas | Limita trabalho pendente |
|--------|--------|--------|
| `Task.WhenAll()` | Não | Não |
| `SemaphoreSlim` + `WhenAll` | Sim | Não necessariamente |
| `Parallel.ForEachAsync()` | Sim | Evita criar uma tarefa por item antecipadamente |
| Bounded `Channel<T>` | Sim, com consumidores fixos | Sim, com capacidade limitada |

---



## Continuação editorial: concorrência limitada com Channels

O registro original termina antes desta seção. Para completar o exercício, siga a [sessão 15 — Backpressure](15-concorrencia-avancada-e-backpressure-com-channel-t.md).

Compare `Task.WhenAll`, `SemaphoreSlim` e um `Channel<T>` limitado. Crie 1.000 operações simuladas com latência variável, limite a concorrência e observe o tamanho da fila, throughput e latência. Use `BoundedChannelFullMode.Wait`, propague `CancellationToken`, finalize o writer e aguarde os consumidores antes de encerrar. Explique por que limitar concorrência não é necessariamente limitar backlog.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](23-clr-garbage-collector-e-gerenciamento-avancado-de-memoria.md) · [Próxima](../resiliencia-e-operacao/25-resiliencia-avancada-e-prevencao-de-falhas-em-cascata.md)
