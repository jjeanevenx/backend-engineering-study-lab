# Treino .NET/C# — Sessão 5: Observabilidade, OpenTelemetry e diagnóstico de latência

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../concorrencia-e-runtime/04-memoria-gc-e-alocacoes-no-hot-path.md) · [Próxima](../dados-e-consistencia/06-transacoes-consistencia-e-transactional-outbox.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Nível:** Pleno avançado → Sênior  
**Duração estimada:** 15–20 minutos  
**Tecnologias:** .NET 8+, ASP.NET Core, OpenTelemetry, EF Core e AWS

**Objetivo:** aprender a identificar a causa de uma degradação em produção utilizando métricas, traces e logs, sem depender de suposições.

## 1. Cenário real: a API está lenta, mas a CPU está normal

Você é responsável por uma API de consulta de contratos financeiros.

A arquitetura é:

```text
Cliente
   │
   ▼
API Gateway
   │
   ▼
ASP.NET Core API
   │
   ├── Aurora MySQL
   │
   ├── API externa
   │
   └── DynamoDB
```

Após uma publicação, o monitoramento apresenta:

| Métrica | Antes | Depois |
|---|---:|---:|
| Requisições/s | 500 | 500 |
| Latência p50 | 45 ms | 50 ms |
| Latência p95 | 180 ms | 650 ms |
| Latência p99 | 250 ms | 1.400 ms |
| CPU | 30% | 35% |
| Memória | 600 MB | 650 MB |
| Erros HTTP 5xx | 0,1% | 0,2% |

Um desenvolvedor sugere aumentar a quantidade de pods no EKS.

**Pergunta:** você aprovaria essa mudança?

Ainda não temos evidências suficientes.

O fato de a CPU estar relativamente baixa não significa que a aplicação não tenha gargalos. O problema pode estar no banco, em locks, no connection pool ou em uma dependência externa.

Precisamos descobrir **onde os 1.400 ms estão sendo consumidos**.

---

## 2. Os três pilares da observabilidade

### Métricas — O que está acontecendo?

Métricas representam medidas agregadas ao longo do tempo.

Exemplos:

```text
http.server.request.duration
http.server.active_requests
process.cpu.utilization
dotnet.gc.collections
db.client.operation.duration
```

Elas permitem identificar tendências, saturação e degradações.

### Logs — Quais eventos ocorreram?

Exemplo:

```csharp
logger.LogWarning(
    "Consulta de contrato demorou {ElapsedMs} ms",
    elapsedMs);
```

Logs estruturados facilitam filtrar ocorrências por operação, resultado e identificadores de correlação.

### Traces — Onde o tempo foi gasto?

Um trace representa o caminho de uma operação pelo sistema.

Exemplo hipotético:

```text
GET /contracts/123                    1400 ms
│
├── Authentication                       8 ms
│
├── ContractService                   1310 ms
│   │
│   ├── Aurora query                   1100 ms
│   │
│   ├── External API                    150 ms
│   │
│   └── DynamoDB                         40 ms
│
└── Response serialization               25 ms
```

Os tempos apresentados são ilustrativos, e operações aninhadas podem se sobrepor.

Agora temos uma hipótese muito mais específica: **a consulta ao Aurora está contribuindo significativamente para a latência**.

O OpenTelemetry fornece APIs e SDKs para instrumentar esses sinais de forma padronizada. 

---

# 3. Instrumentando uma aplicação .NET

Vamos implementar instrumentação manual para uma operação de negócio.

### Passo 1 — Criar a instrumentação

```csharp
using System.Diagnostics;
using System.Diagnostics.Metrics;

public static class ContractTelemetry
{
    public static readonly ActivitySource ActivitySource =
        new("Contracts.Application");

    public static readonly Meter Meter =
        new("Contracts.Application");

    public static readonly Histogram<double> Duration =
        Meter.CreateHistogram<double>(
            "contracts.processing.duration",
            unit: "s",
            description: "Tempo de processamento de contratos");
}
```

Observe a diferença:

`ActivitySource` produz atividades que podem ser representadas como spans em traces.

`Meter` disponibiliza instrumentos para métricas, como histogramas e contadores.

### Passo 2 — Instrumentar a operação

```csharp
public async Task<Contract> GetContractAsync(
    string contractId,
    CancellationToken ct)
{
    using var activity =
        ContractTelemetry.ActivitySource.StartActivity(
            "contract.get");

    var stopwatch = Stopwatch.StartNew();

    var outcome = "success";

    try
    {
        var contract = await repository.GetAsync(
            contractId, ct);

        activity?.SetTag(
            "contract.operation", "get");

        return contract;
    }
    catch (Exception ex)
    {
        outcome = "error";

        activity?.SetStatus(
            ActivityStatusCode.Error,
            ex.Message);

        throw;
    }
    finally
    {
        stopwatch.Stop();

        ContractTelemetry.Duration.Record(
            stopwatch.Elapsed.TotalSeconds,
            new KeyValuePair<string, object?>(
                "outcome", outcome));
    }
}
```

Esse código permite medir a duração da operação e associar o resultado à métrica.

Para exportar os sinais, também é necessário configurar os providers do OpenTelemetry e registrar os nomes `Contracts.Application` como fontes de traces e métricas.

Documentação: Instrumentação manual com OpenTelemetry .NET.

### Um detalhe de nível Sênior

Evite criar uma dimensão de métrica assim:

```csharp
ContractTelemetry.Duration.Record(
    elapsed,
    new KeyValuePair<string, object?>(
        "contractId", contractId));
```

Por quê?

Imagine 5 milhões de contratos.

Cada identificador diferente pode gerar uma nova série temporal, dependendo do backend de métricas.

Isso é chamado de **alta cardinalidade**.

Consequências possíveis:

- Consumo elevado de memória no backend de observabilidade.
- Aumento de armazenamento e custos.
- Consultas de métricas mais lentas.

Prefira dimensões com valores limitados:

```text
operation = get | create | update
outcome   = success | error
```

Identificadores específicos de contratos devem ser tratados preferencialmente em traces ou logs controlados, considerando privacidade, sensibilidade dos dados e políticas de retenção.

---

# 4. Diagnosticando o runtime com `dotnet-counters`

Na sessão anterior estudamos allocation rate e Garbage Collector.

Agora vamos transformar esse conhecimento em diagnóstico.

Instale a ferramenta:

```bash
dotnet tool install --global dotnet-counters
```

Identifique o processo:

```bash
dotnet-counters ps
```

Monitore os contadores:

```bash
dotnet-counters monitor \
  --process-id 1234 \
  --counters System.Runtime
```

O comando permite observar indicadores do runtime, como atividade do GC, memória e Thread Pool. Os nomes apresentados variam conforme a versão do .NET; aplicações .NET 8 utilizam os EventCounters legados para esses indicadores. 

Em produção, considere também o custo operacional e as permissões necessárias para anexar ferramentas de diagnóstico a processos, especialmente em containers.

## Exercício de interpretação

Você encontra:

```text
CPU Usage:                  28%
GC Heap Size:              450 MB
Allocation Rate:            35 MB/s
Time in GC:                  1%
ThreadPool Queue Length:     0
ThreadPool Thread Count:    32
```

E a API apresenta:

```text
p99 = 1400 ms
```

**Qual seria sua hipótese inicial?**

Os indicadores não sugerem imediatamente saturação de CPU, pressão severa de GC ou acúmulo no Thread Pool.

Isso não elimina essas possibilidades, mas torna razoável investigar primeiro a duração das operações de I/O.

Agora observe um trace:

```text
GET /contracts
│
├── Authentication               5 ms
│
├── GetCustomer                 20 ms
│
├── GetContracts              1200 ms
│
└── Serialization               30 ms
```

O próximo passo é investigar `GetContracts`.

---

# 5. O problema escondido: N+1 queries no EF Core

Você encontra esta implementação:

```csharp
public async Task<List<ContractDto>> GetContractsAsync(
    CancellationToken ct)
{
    var contracts = await db.Contracts
        .AsNoTracking()
        .ToListAsync(ct);

    var result = new List<ContractDto>();

    foreach (var contract in contracts)
    {
        var payments = await db.Payments
            .Where(x => x.ContractId == contract.Id)
            .ToListAsync(ct);

        result.Add(new ContractDto(
            contract.Id,
            payments.Count));
    }

    return result;
}
```

O código funciona.

Mas imagine que existam 100 contratos.

```text
1 query para contratos
+
100 queries para pagamentos
=
101 queries
```

Esse é um exemplo de **N+1 queries**.

Mesmo que cada consulta individual seja relativamente rápida, a soma das latências pode tornar a operação lenta.

### Uma alternativa

Quando precisamos somente da quantidade de pagamentos, podemos projetar diretamente:

```csharp
public async Task<List<ContractDto>> GetContractsAsync(
    CancellationToken ct)
{
    return await db.Contracts
        .AsNoTracking()
        .Select(contract => new ContractDto(
            contract.Id,
            db.Payments.Count(
                payment =>
                    payment.ContractId == contract.Id)))
        .ToListAsync(ct);
}
```

Agora expressamos a agregação dentro da consulta.

O EF Core pode traduzi-la para SQL com subconsulta correlacionada, evitando executar uma consulta separada por contrato.

Isso não garante que a nova consulta será mais rápida em todos os cenários. Precisamos examinar o SQL gerado, o plano de execução, os índices e as medições reais.

A diferença arquitetural é importante:

**Antes:** a aplicação executa diversas consultas e agrega os resultados.

**Depois:** o banco realiza a agregação e devolve somente os dados necessários.

---

# 6. Exercício de decisão arquitetural — Nível Sênior

Após essa alteração, o p99 cai de 1.400 ms para 300 ms.

O time propõe encerrar a investigação.

Você é responsável técnico. O que faria?

Considere as opções:

**A.** Aprovar imediatamente, porque a melhoria é significativa.

**B.** Aumentar os pods para reduzir ainda mais a latência.

**C.** Validar a alteração com testes de carga, métricas e análise do banco antes de concluir.

## Solução comentada

A opção **C** é a decisão mais fundamentada.

A redução de latência é um resultado positivo, mas ainda precisamos verificar se a alteração permanece eficiente sob outras condições.

Por exemplo, a nova consulta pode funcionar bem com 100 contratos e apresentar problemas com 100 mil.

Uma validação adequada deveria examinar:

| Dimensão | O que verificar |
|---|---|
| Latência | p50, p95 e p99 |
| Banco | Tempo de execução e plano SQL |
| Escalabilidade | Comportamento com volumes maiores |
| Recursos | CPU, memória e conexões |
| Correção | Equivalência dos resultados |
| Concorrência | Comportamento com múltiplas requisições |

Também vale comparar os resultados sob uma carga equivalente, usando dados representativos.

**A habilidade de nível Sênior não é apenas encontrar uma otimização. É demonstrar que ela melhora o sistema sem introduzir regressões relevantes.**

---

# 7. Desafio prático: observabilidade em sistemas distribuídos

Considere:

```text
ASP.NET Core API
       │
       ▼
      SNS
       │
       ▼
      SQS
       │
       ▼
.NET BackgroundService
       │
       ▼
     Aurora
```

A API recebe uma requisição e publica uma mensagem.

O Worker processa essa mensagem 15 segundos depois.

Você precisa descobrir quanto tempo o processo completo demorou.

### O desafio

Implemente conceitualmente três mecanismos:

**1. Correlação distribuída**

Propague o contexto de trace na mensagem, utilizando atributos como `traceparent` e `tracestate`, e extraia esse contexto no consumidor.

O `CorrelationId` de negócio pode continuar existindo, mas não substitui automaticamente o contexto de tracing.

**2. Métricas separadas**

Meça individualmente:

```text
Tempo na fila
Tempo de processamento
Tempo total até a conclusão
```

Para o tempo na fila, considere o timestamp de envio e o início efetivo do processamento. Para o tempo total, utilize timestamps de negócio persistidos, pois traces amostrados ou incompletos podem não cobrir todo o ciclo.

**3. Tratamento de falhas**

Garanta que os traces e as métricas permitam distinguir:

```text
Mensagem recebida
Mensagem processada
Mensagem com erro
Mensagem reprocessada
Mensagem enviada para DLQ
```

### Questão avançada

Se o Worker processar uma mensagem com sucesso, mas falhar antes de removê-la do SQS, a mensagem poderá ser entregue novamente.

**Como diferenciar, na observabilidade, uma nova operação de negócio de uma tentativa adicional da mesma operação?**

A solução envolve separar identificadores:

```text
BusinessOperationId
        │
        ├── Attempt 1
        │
        ├── Attempt 2
        │
        └── Attempt 3
```

O identificador da operação de negócio permanece estável; o identificador da tentativa muda a cada processamento.

Essa separação ajuda a investigar duplicidades, idempotência, retries e incidentes.

---

## O que você deve dominar após esta sessão

Um engenheiro Sênior precisa conseguir conduzir uma investigação seguindo esta sequência:

**Sintoma → Métricas → Trace → Hipótese → Evidência → Correção → Validação.**

A principal lição é que **observabilidade não consiste em produzir muitos logs, mas em gerar evidências suficientes para compreender o comportamento do sistema e tomar decisões técnicas fundamentadas**.

**Próxima progressão:** transações e consistência de dados no EF Core, abordando `SaveChangesAsync`, concorrência otimista, isolamento transacional e o problema de *dual write* entre Aurora e SQS.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../concorrencia-e-runtime/04-memoria-gc-e-alocacoes-no-hot-path.md) · [Próxima](../dados-e-consistencia/06-transacoes-consistencia-e-transactional-outbox.md)
