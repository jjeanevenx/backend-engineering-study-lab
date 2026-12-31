# Treino .NET/C# — Sessão 29: Diagnóstico avançado de incidentes em produção

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../dados-e-consistencia/28-ef-core-avancado-e-performance-de-acesso-a-dados.md)

> Material de estudo com cenário fictício e métricas sintéticas. Charts convertidos em tabelas; simuladores adaptados para exercícios estáticos ilustrativos. Widgets sem conteúdo exportado estão sinalizados. Os exemplos não foram executados nesta sessão.

31/12/2026  40–50 minutos  Avançado — Sênior

**Temas:** CLR, Thread Pool Starvation, Garbage Collector, memory leaks, Dependency Injection, CPU throttling e observabilidade.

**Stack:** .NET 8+, C#, ASP.NET Core, AWS EKS, SQS e OpenTelemetry.

**Objetivo:** desenvolver a capacidade de diagnosticar incidentes complexos em produção, distinguir sintomas de causas raízes e propor soluções sustentadas por evidências técnicas.

Na sessão anterior, estudamos performance do EF Core e acesso a dados. Hoje vamos aprofundar o comportamento do runtime quando uma aplicação está sob pressão.

---

## 1. Cenário: incidente crítico em produção

Imagine um Worker .NET fictício hospedado no EKS que reconcilia registros financeiros recebidos via SQS.

Durante um processamento em lote, a aplicação começa a apresentar degradação progressiva.

| Indicador | Valor hipotético | Referência |
|---|---:|---|
| Latência p95 | 8.200 ms | Normal: 180 ms |
| Mensagens pendentes | 185.000 | Crescimento contínuo |
| CPU | 35% | — |
| Memória | 1,85 GB | Limite: 2 GB |

**Evolução do incidente**

Latência p95 em milissegundos

| Tempo | Latência p95 (ms) |
|---|---:|
| 08:00 | 180 |
| 08:05 | 210 |
| 08:10 | 450 |
| 08:15 | 1300 |
| 08:20 | 3100 |
| 08:25 | 5400 |
| 08:30 | 8200 |

Indicadores sintéticos para fins de estudo.

O banco de dados não apresenta saturação evidente. A equipe propõe aumentar o número de pods.

**Pergunta:** como uma aplicação pode estar praticamente indisponível utilizando apenas 35% de CPU?

Para responder, precisamos compreender os recursos internos do runtime.

---

## 2. Thread Pool Starvation

O Thread Pool é um mecanismo do CLR responsável por gerenciar e reutilizar threads para executar diferentes tipos de trabalho.

Thread Pool Starvation ocorre quando não existem threads disponíveis em quantidade suficiente para atender prontamente aos trabalhos pendentes, frequentemente porque muitas delas estão bloqueadas.

**Thread Pool saudável** e **Thread Pool sob starvation**

> As visualizações originais não estavam disponíveis na exportação. Compare conceitualmente threads disponíveis e trabalhos pendentes com threads bloqueadas e fila crescente.

Nesse cenário, a CPU pode permanecer relativamente baixa porque as threads estão aguardando operações, em vez de executar instruções.

### Principais causas

| Causa | Consequência |
|--------|--------|
| `Task.Result` | Bloqueio síncrono |
| `Task.Wait()` | Retenção de threads |
| `GetAwaiter().GetResult()` | Sync-over-async |
| `Thread.Sleep()` | Thread indisponível |
| Locks com alta contenção | Threads aguardando acesso |
| I/O síncrono | Threads ocupadas durante a espera |
| Concorrência excessiva | Saturação de recursos compartilhados |

---

## 3. Sync-over-async: o problema escondido

Analise esta implementação:

```csharp
public Task ProcessAsync(
    FinancialMovement movement,
    CancellationToken ct)
{
    var contract = contractClient
        .GetContractAsync(movement.ContractId, ct)
        .GetAwaiter()
        .GetResult();

    return repository.SaveAsync(contract, ct);
}
```

Apesar de o método retornar `Task`, parte da sua execução é síncrona e bloqueante.

### Implementação adequada

```csharp
public async Task ProcessAsync(
    FinancialMovement movement,
    CancellationToken ct)
{
    var contract = await contractClient
        .GetContractAsync(movement.ContractId, ct);

    await repository.SaveAsync(contract, ct);
}
```

A diferença está no comportamento durante a espera por uma operação de I/O ainda não concluída.

![Comparação da ocupação de threads na execução bloqueante e assíncrona](../assets/session-29-1.svg)

Na execução assíncrona, a continuação pode ser executada por uma thread diferente da original.

O `await` não torna necessariamente a operação de I/O mais rápida. Seu benefício é permitir que o sistema utilize melhor as threads enquanto aguarda sua conclusão.

### Laboratório: ocupação de threads (adaptação estática)

Varie a taxa de operações entre 100 e 2.000 por segundo (passo 100), I/O médio entre 50 e 2.000 ms (passo 50) e CPU por operação entre 1 e 30 ms.

Exemplo ilustrativo: 500 operações/s, I/O de 200 ms e CPU de 5 ms. Ocupação média bloqueante ≈ 500 × (0,200 + 0,005) = 102,5 threads equivalentes; demanda média apenas de CPU no modelo async ≈ 500 × 0,005 = 2,5 threads equivalentes. Repita com outros valores e compare.

Modelo idealizado baseado na Lei de Little, em regime estável. Não representa o número real de threads criadas pelo CLR.

**Ponto importante:** async/await reduz a ocupação de threads, mas não elimina a necessidade de limitar operações simultâneas, conexões e chamadas a serviços externos.

---

## 4. Thread Pool Hill Climbing

O CLR utiliza mecanismos adaptativos, incluindo o algoritmo Hill Climbing, para ajustar a quantidade de threads do Thread Pool em busca de melhor throughput.

Simplificadamente, o runtime observa o desempenho, ajusta a quantidade de threads e avalia o impacto dessas alterações.

Representação conceitual. O comportamento real depende da carga, dos recursos e da versão do runtime.

Criar mais threads indiscriminadamente pode aumentar context switching, consumo de memória, contenção e competição por recursos.

### Devemos utilizar ThreadPool.SetMinThreads?

```csharp
ThreadPool.SetMinThreads(
    workerThreads: 200,
    completionPortThreads: 200);
```

Essa configuração pode alterar o comportamento de crescimento do pool, mas não corrige a origem de operações bloqueantes.

Versões modernas do .NET também possuem mecanismos de compensação mais rápida para determinados tipos de bloqueio.

Um engenheiro sênior deve avaliar ajustes no Thread Pool como uma intervenção fundamentada em profiling e testes de carga, não como uma configuração padrão para qualquer problema de latência.

---

## 5. Managed Heap e Garbage Collector

O Garbage Collector do .NET gerencia automaticamente a memória dos objetos alocados no managed heap.

Entretanto, gerenciamento automático de memória não significa ausência de problemas de memória.

**Organização conceitual do managed heap**

**Generation 0**

Objetos recém-alocados, normalmente de vida curta.

Sobreviventes podem ser promovidos

**Generation 1**

Objetos sobreviventes de coleções anteriores.

**Generation 2**

Objetos de vida mais longa.

**LOH**

Large Object Heap

Objetos grandes

**POH**

Pinned Object Heap

Objetos alocados como pinned

| Região | Característica |
|--------|--------|
| Gen 0 | Coletas geralmente mais frequentes |
| Gen 1 | Geração intermediária |
| Gen 2 | Objetos sobreviventes de vida longa |
| LOH | Objetos com tamanho a partir de aproximadamente 85.000 bytes, por padrão |
| POH | Objetos especificamente alocados como pinned |

Uma coleta Gen 2 também abrange as gerações mais jovens e o LOH. O LOH normalmente não é compactado em todas as coletas.

### Allocation Rate versus Heap Size

Essas métricas representam problemas diferentes.

- **Allocation Rate:** quantidade de memória alocada por unidade de tempo.
- **Heap Size:** tamanho do heap gerenciado.
- **Retained Memory:** memória que continua retida por objetos alcançáveis.
- **Working Set:** memória física residente utilizada pelo processo, incluindo componentes não gerenciados.

Uma aplicação pode apresentar uma taxa elevada de alocações sem possuir um memory leak.

---

## 6. Como distinguir pressão de memória de memory leak

**Cenário A — Pressão de alocação**

| Tempo | Managed heap (MB) |
|---|---:|
| 0 | 200 |
| 1 | 550 |
| 2 | 220 |
| 3 | 590 |
| 4 | 205 |
| 5 | 560 |
| 6 | 210 |
| 7 | 600 |
| 8 | 220 |

O heap cresce e diminui após as coletas. A linha de base permanece relativamente estável.

---

**Cenário B — Possível retenção excessiva**

| Tempo | Managed heap (MB) |
|---|---:|
| 0 | 200 |
| 1 | 500 |
| 2 | 380 |
| 3 | 750 |
| 4 | 620 |
| 5 | 1050 |
| 6 | 890 |
| 7 | 1500 |
| 8 | 1350 |

Mesmo após as coletas, a quantidade de memória retida continua crescendo.

O segundo comportamento é um indício de retenção de objetos, mas não constitui prova isolada de memory leak. Pode existir crescimento legítimo de cache ou estado de negócio.

Precisamos identificar quais objetos permanecem vivos e por quê.

---

## 7. Large Object Heap e processamento de arquivos

Imagine um Worker responsável por baixar documentos financeiros do S3.

```csharp
public async Task ProcessFileAsync(
    Stream source,
    CancellationToken ct)
{
    using var memory = new MemoryStream();

    await source.CopyToAsync(memory, ct);

    byte[] content = memory.ToArray();

    await processor.ProcessAsync(content, ct);
}
```

Essa implementação pode manter simultaneamente o buffer interno do `MemoryStream` e a cópia criada por `ToArray()`.

Com arquivos grandes e múltiplos processamentos concorrentes, o consumo de memória cresce rapidamente.

### Alternativa com streaming e ArrayPool

```csharp
using System.Buffers;

public async Task ProcessFileAsync(
    Stream source,
    CancellationToken ct)
{
    byte[] buffer = ArrayPool<byte>
        .Shared.Rent(64 * 1024);

    try
    {
        int bytesRead;

        while ((bytesRead = await source.ReadAsync(
            buffer.AsMemory(0, 64 * 1024), ct)) > 0)
        {
            await processor.ProcessChunkAsync(
                buffer.AsMemory(0, bytesRead),
                ct);
        }
    }
    finally
    {
        ArrayPool<byte>.Shared.Return(
            buffer,
            clearArray: true);
    }
}
```

O `ArrayPool<T>` permite reutilizar arrays e reduzir alocações repetitivas.

Cuidados importantes:

- O consumidor não deve manter referências ao buffer após sua devolução.
- O processamento precisa suportar dados divididos em partes.
- Buffers contendo informações sensíveis exigem cuidados adicionais de limpeza.
- O pool pode devolver um array maior que o solicitado.

### Exercício: consumo de memória (adaptação estática)

Varie o tamanho do arquivo (1–100 MiB), a concorrência (1–100 arquivos) e o buffer de streaming (16, 64 ou 128 KiB).

Exemplo ilustrativo: 10 arquivos simultâneos de 20 MiB, buffer de 64 KiB por processamento. Com duas cópias completas: 10 × 20 × 2 = 400 MiB. Com streaming: 10 × 64 KiB = 640 KiB (0,625 MiB). Repita com outros valores.

Estimativa dos buffers principais, excluindo objetos de domínio, parser, SDK, overhead e memória retida pelo pool.

---

## 8. Memory leaks em aplicações gerenciadas

O GC consegue liberar objetos que não estão mais alcançáveis a partir de GC Roots.

Se uma referência permanece acessível, o objeto pode continuar vivo mesmo que não seja mais necessário para o negócio.

### Exemplo: cache ilimitado

```csharp
public sealed class ContractCache
{
    private static readonly
        ConcurrentDictionary<long, Contract> Cache
            = new();

    public void Add(Contract contract)
    {
        Cache.TryAdd(contract.Id, contract);
    }
}
```

Se milhões de contratos forem adicionados sem expiração ou remoção, o dicionário continuará mantendo referências para esses objetos.

### Alternativa: cache com limites explícitos

```csharp
using Microsoft.Extensions.Caching.Memory;

public sealed class ContractCache : IDisposable
{
    private readonly MemoryCache _cache = new(
        new MemoryCacheOptions
        {
            SizeLimit = 10_000
        });

    public void Add(Contract contract)
    {
        _cache.Set(
            contract.Id,
            contract,
            new MemoryCacheEntryOptions()
                .SetSize(1)
                .SetAbsoluteExpiration(
                    TimeSpan.FromMinutes(10)));
    }

    public void Dispose() => _cache.Dispose();
}
```

Nesse exemplo, o limite utiliza uma unidade lógica por entrada, não bytes. Se os objetos possuírem tamanhos muito diferentes, será necessário um critério de dimensionamento mais adequado.

Outras fontes comuns de retenção incluem event handlers não removidos, coleções estáticas, timers, closures, tarefas de longa duração e dependências com lifetime inadequado.

---

## 9. Dependency Injection e Captive Dependency

Considere um Worker registrado como Singleton que recebe diretamente um repositório Scoped.

```csharp
public sealed class ReconciliationWorker(
    IContractRepository repository)
    : BackgroundService
{
    protected override async Task ExecuteAsync(
        CancellationToken stoppingToken)
    {
        // Processamento contínuo.
    }
}
```

```csharp
services.AddScoped<IContractRepository,
    ContractRepository>();

services.AddHostedService<ReconciliationWorker>();
```

Um `BackgroundService` possui lifetime Singleton. Capturar uma dependência Scoped pode provocar erros de validação do container ou promover indevidamente a duração efetiva dessa dependência.

Se o repositório utilizar EF Core, os problemas podem incluir retenção do Change Tracker, compartilhamento indevido do `DbContext` e concorrência insegura.

Lifetime incorreto

**Worker**

Singleton

**Repository**

Scoped capturado

**DbContext**

Retenção prolongada

Lifetime controlado

**Worker**

Singleton

**Scope Factory**

Novo escopo

**Repository + Context**

Descarte após operação

### Implementação recomendada

```csharp
public sealed class ReconciliationWorker(
    IServiceScopeFactory scopeFactory,
    IMessageReceiver receiver)
    : BackgroundService
{
    protected override async Task ExecuteAsync(
        CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            var message = await receiver
                .ReceiveAsync(stoppingToken);

            if (message is null)
                continue;

            await using var scope =
                scopeFactory.CreateAsyncScope();

            var handler = scope.ServiceProvider
                .GetRequiredService<IMovementHandler>();

            await handler.HandleAsync(
                message,
                stoppingToken);

            await receiver.AcknowledgeAsync(
                message,
                stoppingToken);
        }
    }
}
```

O escopo é criado e descartado para cada processamento.

Em produção, esse fluxo também precisa contemplar tratamento de falhas, idempotência, visibility timeout, cancelamento, long polling e redrive policy do SQS.

---

## 10. Server GC versus Workstation GC

O .NET possui diferentes modos de Garbage Collection.

| Característica | Workstation GC | Server GC |
|--------|--------|--------|
| Objetivo típico | Responsividade | Throughput |
| Heaps | Normalmente um | Múltiplos, conforme configuração |
| Consumo de recursos | Geralmente menor | Pode ser maior |
| Aplicação típica | Desktop e processos menores | Serviços backend |
| Ambiente com poucos recursos | Pode ser vantajoso | Deve ser avaliado |

Configuração no `.csproj`:

```xml
<PropertyGroup>
    <ServerGarbageCollection>true</ServerGarbageCollection>
    <ConcurrentGarbageCollection>true</ConcurrentGarbageCollection>
</PropertyGroup>
```

O Server GC não é automaticamente a melhor opção para todos os Workers executados em containers.

Um ambiente com dezenas de pods, cada um limitado a uma pequena quantidade de CPU e memória, possui características diferentes de um servidor dedicado com muitos núcleos disponíveis.

A decisão deve considerar throughput, latência, tamanho do heap, tempo de pausa e recursos efetivamente disponíveis ao processo.

---

## 11. CPU Throttling em containers

Imagine um Deployment no Kubernetes com esta configuração:

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "512Mi"
  limits:
    cpu: "500m"
    memory: "2Gi"
```

O container possui um limite de CPU equivalente a 0,5 vCPU.

Mesmo que o nó tenha capacidade disponível, o container pode sofrer throttling ao consumir sua quota de CPU.

**Exemplo simplificado de quota de CPU**

Ilustração de uma carga CPU-bound contínua com quota equivalente a 0,5 vCPU. A distribuição real pode variar.

O throttling pode afetar serialização JSON, criptografia, compressão, processamento de arquivos, Garbage Collection e execução de continuations assíncronas.

### Métrica Prometheus

```promql
100 *
sum by (pod) (
  rate(
    container_cpu_cfs_throttled_periods_total{
      container="reconciliation-worker"
    }[5m]
  )
)
/
sum by (pod) (
  rate(
    container_cpu_cfs_periods_total{
      container="reconciliation-worker"
    }[5m]
  )
)
```

Essa consulta estima o percentual de períodos de CPU nos quais ocorreu throttling, não o percentual exato de capacidade computacional perdida.

Uma utilização média de CPU aparentemente baixa pode esconder picos de throttling em intervalos menores.

---

## 12. Diagnóstico: ferramentas essenciais

| Ferramenta | Finalidade |
|--------|--------|
| `dotnet-counters` | Monitoramento de métricas do runtime |
| `dotnet-stack` | Inspeção de stacks das threads |
| `dotnet-trace` | Coleta de eventos e profiling |
| `dotnet-gcdump` | Investigação de objetos gerenciados |
| `dotnet-dump` | Análise aprofundada de memória e threads |
| OpenTelemetry | Correlação de traces e métricas |
| Prometheus | Métricas da aplicação e containers |
| CloudWatch | Infraestrutura AWS e mensageria |

### Etapa 1 — Monitorar o runtime

```bash
dotnet-counters ps
```

```bash
dotnet-counters monitor \
    --process-id 1234 \
    --counters System.Runtime
```

Indicadores relevantes:

| Indicador | O que investigar |
|--------|--------|
| Thread Pool Thread Count | Crescimento persistente de threads |
| Thread Pool Queue Length | Trabalhos aguardando execução |
| Allocation Rate | Pressão de alocação |
| GC Heap Size | Crescimento do heap |
| Gen 2 Collections | Frequência de coletas completas |
| GC Pause Time | Impacto das pausas |
| Working Set | Memória residente do processo |

Os nomes e a disponibilidade exata das métricas variam conforme a versão do runtime e da ferramenta.

### Etapa 2 — Inspecionar threads bloqueadas

```bash
dotnet-stack report \
    --process-id 1234
```

Procure padrões repetidos relacionados a espera síncrona de tarefas, locks e operações bloqueantes.

### Etapa 3 — Coletar informações do heap

```bash
dotnet-gcdump collect \
    --process-id 1234 \
    --output worker.gcdump
```

### Etapa 4 — Analisar um dump

```bash
dotnet-dump collect \
    --process-id 1234 \
    --output worker.dmp
```

```bash
dotnet-dump analyze worker.dmp
```

Dentro do analisador:

```text
dumpheap -stat
```

```text
dumpheap -type System.Byte[]
```

```text
gcroot <object-address>
```

O comando `gcroot` ajuda a identificar a cadeia de referências que mantém um objeto alcançável.

**Atenção em ambientes financeiros:** dumps podem conter credenciais, tokens, CPF e dados financeiros. A coleta deve ser autorizada, armazenada com segurança e realizada considerando o impacto operacional, permissões e espaço disponível no container.

---

## 13. Guia de diagnóstico por sintomas

Selecione uma hipótese de incidenteCurrent selection unavailable.

---

**Próxima investigação**

Os sintomas são indicativos, não critérios suficientes para confirmar isoladamente uma causa raiz.

---

## 14. Exercício de decisão arquitetural

Você recebe as seguintes métricas durante um incidente no Worker de reconciliação.

| Indicador | Antes | Durante |
|--------|--------|--------|
| CPU | 30% | 35% |
| Latência p95 | 180 ms | 8.200 ms |
| Thread Pool Threads | 24 | 180 |
| Thread Pool Queue Length | 2 | 3.800 |
| Managed Heap | 320 MB | 340 MB |
| Tempo de pausa do GC | 0,8% | 1,1% |
| Tempo médio de execução SQL | 15 ms | 17 ms |

Durante a revisão do código, você encontra:

```csharp
public void Process(Movement movement)
{
    var contract = client
        .GetContractAsync(movement.ContractId)
        .Result;

    repository.SaveAsync(contract).Wait();
}
```

**Qual hipótese você investigaria prioritariamente?**

Memory leak causado pelo Garbage Collector.

Thread Pool Starvation causada por sync-over-async.

Ausência de índices no banco de dados.

Quantidade insuficiente de memória no container.

Necessidade de aumentar imediatamente o número mínimo de threads.

[Ver solução comentada]

### Solução comentada

```csharp
public async Task ProcessAsync(
    Movement movement,
    CancellationToken ct)
{
    var contract = await client.GetContractAsync(
        movement.ContractId,
        ct);

    await repository.SaveAsync(
        contract,
        ct);
}
```

Além da correção do sync-over-async, devemos controlar a concorrência para evitar a saturação de dependências externas.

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
        await using var scope =
            scopeFactory.CreateAsyncScope();

        var handler = scope.ServiceProvider
            .GetRequiredService<IMovementHandler>();

        await handler.HandleAsync(
            movement,
            token);
    });
```

O valor 16 é ilustrativo. O limite adequado deve ser definido considerando testes de carga, connection pool, capacidade das dependências e quantidade de pods.

---

## 15. Laboratório prático — reproduzindo Thread Pool Starvation

Crie uma API ASP.NET Core com dois endpoints.

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/blocking", () =>
{
    Task.Delay(200).GetAwaiter().GetResult();

    return Results.Ok();
});

app.MapGet("/async", async (
    CancellationToken ct) =>
{
    await Task.Delay(200, ct);

    return Results.Ok();
});

app.Run();
```

O `Task.Delay()` representa uma espera assíncrona simulada, sem depender de banco de dados ou chamadas HTTP externas.

Execute a aplicação:

```bash
dotnet run -c Release --urls http://localhost:5000
```

Utilize k6 para gerar carga.

```javascript
import http from 'k6/http';

export const options = {
    vus: 200,
    duration: '60s'
};

export default function () {
    const endpoint = __ENV.ENDPOINT || 'blocking';

    http.get(
        `http://localhost:5000/${endpoint}`
    );
}
```

Execute os cenários separadamente:

```bash
k6 run -e ENDPOINT=blocking load.js
```

```bash
k6 run -e ENDPOINT=async load.js
```

Monitore simultaneamente a aplicação com `dotnet-counters`.

### Registre os resultados

| Métrica | Blocking | Async |
|--------|--------|--------|
| Throughput | Medir | Medir |
| Latência p50 | Medir | Medir |
| Latência p95 | Medir | Medir |
| Latência p99 | Medir | Medir |
| Thread Pool Thread Count | Medir | Medir |
| Thread Pool Queue Length | Medir | Medir |
| Working Set | Medir | Medir |
| Taxa de erros | Medir | Medir |

### Comportamento esperado

**Quantidade de threads sob carga**

| Tempo | Blocking | Async |
|---|---:|---:|
| 0s | 8 | 8 |
| 10s | 30 | 10 |
| 20s | 65 | 12 |
| 30s | 110 | 12 |
| 40s | 145 | 13 |
| 50s | 180 | 13 |
| 60s | 200 | 13 |

Curvas hipotéticas. A evolução real depende da versão do .NET, do hardware, da carga e dos mecanismos adaptativos do Thread Pool.

Repita os testes com 50, 100, 200 e 500 usuários virtuais. Reinicie a aplicação entre os cenários para reduzir a influência do estado anterior do Thread Pool.

---

## 16. Desafio avançado — Production Diagnostics Lab

**Tempo adicional:** 30 minutos.

Implemente um terceiro endpoint que retenha intencionalmente objetos em uma coleção estática, exclusivamente em ambiente local de laboratório.

Depois, utilize as ferramentas de diagnóstico para identificar os objetos retidos e corrigir a implementação.

**Progresso do laboratório:** acompanhe as 10 etapas; os controles interativos originais não estavam disponíveis na exportação.

O diferencial desse laboratório é aprender a investigar uma aplicação sem depender exclusivamente da leitura do código-fonte.

---

## 17. Avaliação de conhecimento

**Diagnóstico de produção**

> A avaliação interativa de sete questões não estava disponível na exportação; as perguntas originais não foram recuperadas.

---

## 18. Treino de comunicação técnica

Durante uma reunião de incident review, seu Tech Lead pergunta:

**Por que você não recomenda aumentar imediatamente a quantidade de pods, considerando que temos milhares de mensagens pendentes no SQS?**

Prepare uma resposta em até 30 segundos.

Resposta de referência:

> As métricas indicam crescimento do Thread Pool e da fila de trabalhos, sem aumento proporcional de CPU ou do tempo de execução SQL. Isso sugere bloqueio de threads, possivelmente causado por sync-over-async. Aumentar os pods pode mitigar temporariamente o backlog, mas também aumentar a pressão sobre dependências compartilhadas. Recomendo confirmar a hipótese por meio de stack traces, corrigir as operações bloqueantes e validar o resultado com testes de carga.

## 19. Evolução de Pleno para Sênior

| Engenheiro Pleno | Engenheiro Sênior |
|--------|--------|
| Utiliza async/await | Compreende seu impacto no runtime |
| Conhece o Garbage Collector | Diagnostica alocação e retenção |
| Configura DI | Avalia ownership e lifetimes |
| Implementa Workers | Dimensiona concorrência e recursos |
| Analisa logs | Correlaciona métricas, traces e dumps |
| Configura limites de containers | Investiga throttling e pressão de memória |
| Resolve erros | Identifica causas raízes |
| Escala aplicações | Avalia gargalos antes de escalar |
| Corrige incidentes | Desenvolve mecanismos preventivos |

## 20. Material complementar

| Documentação | Foco |
|--------|--------|
| [Microsoft — Debug ThreadPool Starvation](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-threadpool-starvation) | Diagnóstico de threads bloqueadas |
| [Microsoft — Fundamentals of Garbage Collection](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals) | Funcionamento do GC |
| [Microsoft — Debug a Memory Leak](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-memory-leak) | Investigação de retenção |
| [Microsoft — Large Object Heap](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/large-object-heap) | Objetos grandes e fragmentação |
| [Microsoft — DI Guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines) | Lifetimes e boas práticas |
| [Kubernetes — Resource Management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) | Limites de CPU e memória |
| [Grafana k6](https://grafana.com/docs/k6/latest/) | Testes de carga |

**Nota metodológica:** o cenário de reconciliação financeira com EKS é fictício e serve para contextualizar o treinamento. As métricas são sintéticas, os códigos não foram executados nesta sessão e os links não foram verificados em tempo real.

---

## Próximo tema previsto

**Resiliência avançada: prevenção de falhas em cascata e proteção de sistemas distribuídos.**

Vamos conectar o diagnóstico de runtime estudado hoje com Retry Storms, Timeout Budgets, Circuit Breaker, Bulkhead Isolation, Jitter, Microsoft.Extensions.Resilience, SQS Visibility Timeout e estratégias de recuperação de serviços financeiros.

**Principal aprendizado de hoje:** um engenheiro sênior não precisa apenas saber desenvolver uma aplicação .NET. Precisa compreender como ela se comporta sob pressão, diagnosticar falhas com evidências e tomar decisões que preservem a estabilidade de todo o ecossistema.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../dados-e-consistencia/28-ef-core-avancado-e-performance-de-acesso-a-dados.md)
