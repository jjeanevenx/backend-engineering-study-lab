# Treino .NET/C# — Sessão 17: Observabilidade avançada com OpenTelemetry

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../concorrencia-e-runtime/16-memoria-gc-e-processamento-eficiente-com-span-t-e-arraypool-t.md) · [Próxima](18-sre-slos-error-budgets-e-confiabilidade-em-sistemas-distribuidos.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

Nível: Pleno avançado → Sênior · 25 minutos · .NET 8+ · OpenTelemetry · AWS SQS · EKS

**Objetivo:** implementar observabilidade distribuída para identificar gargalos, investigar incidentes e acompanhar operações financeiras que atravessam diferentes serviços e fronteiras assíncronas.

Na sessão anterior, estudamos performance, memória e Garbage Collector. Hoje vamos avançar para a capacidade de diagnosticar problemas que envolvem vários componentes de um sistema distribuído.

## 1. Cenário: atraso na reconciliação financeira

Imagine uma plataforma de reconciliação de empréstimos consignados que processa 500 mil movimentos diariamente.

Durante o fechamento mensal, o time identifica um incidente:

| Indicador | Normal | Durante o incidente |
|--------|--------|--------|
| Latência da API | 120 ms | 135 ms |
| CPU dos Workers | 45% | 42% |
| Duração da reconciliação p95 | 800 ms | 4.200 ms |
| Mensagens pendentes | 300 | 85.000 |
| Idade da mensagem mais antiga | 5 s | 28 min |
| Taxa de erros | 0,2% | 0,3% |

Dados hipotéticos para o exercício.

A API está saudável, existem poucos erros e a CPU não está saturada. Mesmo assim, o processamento financeiro está significativamente atrasado.

**Como identificar a causa sem investigar manualmente os logs de dezenas de pods?**

---

## 2. Os três pilares da observabilidade

**Metrics — O que está acontecendo?**

Permitem identificar tendências, saturação, throughput, latência e frequência de falhas.

Exemplo: duração p99 da reconciliação financeira.

---

**Traces — Onde o problema acontece?**

Demonstram o caminho de uma operação entre serviços e quanto tempo cada etapa consumiu.

Exemplo: Worker → consulta external provider API → DynamoDB → Aurora.

---

**Logs — Qual foi o contexto da execução?**

Registram eventos específicos, decisões, exceções e informações relevantes para investigação.

Exemplo: movimento rejeitado por uma divergência de competência.

OpenTelemetry fornece APIs, SDKs e padrões para instrumentação e exportação desses sinais. Ele não é, por si só, um sistema de armazenamento ou visualização de telemetria.

Pode ser integrado a ferramentas como CloudWatch, AWS X-Ray, Prometheus, Grafana e Jaeger.

---

## 3. Instrumentando uma aplicação .NET

Instale os pacotes compatíveis com a versão do seu projeto:

```bash
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Instrumentation.Http
dotnet add package OpenTelemetry.Instrumentation.Runtime
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
```

Configure a instrumentação:

```csharp
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;
using OpenTelemetry.Logs;

builder.Services
    .AddOpenTelemetry()
    .ConfigureResource(resource =>
        resource.AddService(
            serviceName: "financial-reconciliation",
            serviceVersion: "1.0.0"))
    .WithTracing(tracing => tracing
        .AddSource("Financial.Reconciliation")
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddOtlpExporter())
    .WithMetrics(metrics => metrics
        .AddMeter("Financial.Reconciliation")
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddOtlpExporter());

builder.Logging.AddOpenTelemetry(options =>
{
    options.IncludeFormattedMessage = true;
    options.IncludeScopes = true;
    options.AddOtlpExporter();
});
```

Configure o endereço do Collector por variável de ambiente:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
```

O exemplo utiliza comunicação interna para fins didáticos. Em produção, avalie TLS, autenticação, políticas de rede e proteção dos dados exportados.

Referência: [Documentação oficial do OpenTelemetry para .NET](https://opentelemetry.io/docs/languages/dotnet/).

## 4. Criando traces personalizados com `ActivitySource`

O .NET disponibiliza a classe `ActivitySource` em `System.Diagnostics`.

Uma `Activity` representa uma unidade de trabalho que pode ser exportada como um span de um trace distribuído.

```csharp
using System.Diagnostics;

public static class Telemetry
{
    public static readonly ActivitySource ActivitySource =
        new("Financial.Reconciliation");
}
```

Instrumentando o caso de uso:

```csharp
public async Task ReconcileAsync(
    FinancialMovement movement,
    CancellationToken ct)
{
    using var activity =
        Telemetry.ActivitySource.StartActivity(
            "financial.reconcile",
            ActivityKind.Internal);

    activity?.SetTag(
        "financial.operation",
        "reconciliation");

    try
    {
        await ValidateAsync(movement, ct);

        await repository.SaveAsync(movement, ct);

        activity?.SetStatus(ActivityStatusCode.Ok);
    }
    catch (OperationCanceledException)
        when (ct.IsCancellationRequested)
    {
        activity?.SetTag("operation.cancelled", true);

        throw;
    }
    catch (Exception ex)
    {
        activity?.SetTag(
            "error.type",
            ex.GetType().Name);

        activity?.SetStatus(ActivityStatusCode.Error);

        throw;
    }
}
```

A instrumentação permite identificar a duração e o resultado do caso de uso sem misturar sua responsabilidade com a lógica de negócio.

Observe o uso de `activity?`: `StartActivity()` pode retornar `null` quando não existe um listener interessado naquela activity.

---

## 5. Investigando um trace distribuído

Considere uma operação que demorou 4,2 segundos.

#### Trace — financial.reconcile

Duração total

## 4.200 ms

---

Consulta externa  **76,2% do tempo total**

Trace ilustrativo com etapas sequenciais.

A consulta externa representa 3,2 dos 4,2 segundos da operação.

O trace fornece uma evidência concreta de onde concentrar a investigação. Ele não comprova, isoladamente, que a causa raiz está no servidor externo: o tempo também pode incluir espera por conexão, rede ou retries.

Aumentar a quantidade de pods sem investigar essa dependência poderia agravar o incidente.

---

## 6. O problema avançado: propagação de contexto pelo SQS

Em chamadas HTTP, bibliotecas de instrumentação normalmente conseguem propagar automaticamente o contexto distribuído.

Em mensageria, precisamos verificar se a instrumentação utilizada suporta essa propagação. Caso contrário, será necessário implementá-la.

O padrão W3C Trace Context utiliza principalmente:

| Campo | Responsabilidade |
|--------|--------|
| `traceparent` | Identificação do trace, span e flags |
| `tracestate` | Informações complementares do contexto de tracing |

### Publicador SQS

Exemplo simplificado, utilizando atributos customizados da mensagem:

```csharp
using Amazon.SQS.Model;

using var activity =
    Telemetry.ActivitySource.StartActivity(
        "sqs.publish",
        ActivityKind.Producer);

var context = Activity.Current;

if (context?.IdFormat == ActivityIdFormat.W3C)
{
    request.MessageAttributes["traceparent"] = new()
    {
        DataType = "String",
        StringValue = context.Id!
    };

    if (!string.IsNullOrEmpty(context.TraceStateString))
    {
        request.MessageAttributes["tracestate"] = new()
        {
            DataType = "String",
            StringValue = context.TraceStateString
        };
    }
}

await sqs.SendMessageAsync(request, ct);
```

### Consumidor SQS

O consumidor precisa solicitar esses atributos ao receber a mensagem.

```csharp
var request = new ReceiveMessageRequest
{
    QueueUrl = queueUrl,
    MaxNumberOfMessages = 10,
    MessageAttributeNames =
        ["traceparent", "tracestate"]
};
```

Depois, recuperar o contexto:

```csharp
message.MessageAttributes.TryGetValue(
    "traceparent", out var parent);

message.MessageAttributes.TryGetValue(
    "tracestate", out var state);

ActivityContext.TryParse(
    parent?.StringValue,
    state?.StringValue,
    isRemote: true,
    out var parentContext);

using var activity =
    Telemetry.ActivitySource.StartActivity(
        "sqs.process",
        ActivityKind.Consumer,
        parentContext);

await processor.ProcessAsync(message, ct);
```

Esse exemplo ilustra a propagação manual. Em produção, prefira os propagadores padronizados do OpenTelemetry ou uma instrumentação compatível quando disponível, evitando criar spans duplicados.

### Quando utilizar `ActivityLink`?

Imagine um Worker que reúne dez mensagens de diferentes traces para executar um único processamento em lote.

Uma activity possui somente um contexto pai direto, mas pode possuir múltiplos links.

Nesse cenário, `ActivityLink` permite relacionar a operação em lote aos contextos das mensagens originais sem inventar uma relação hierárquica incorreta.

Esse recurso também é útil em fluxos assíncronos de longa duração.

Referência: [Convenções de tracing para mensageria](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/).

---

## 7. Métricas personalizadas e cardinalidade

O .NET disponibiliza `System.Diagnostics.Metrics` para criação de instrumentos de telemetria.

```csharp
using System.Diagnostics.Metrics;

public static class FinancialMetrics
{
    private static readonly Meter Meter =
        new("Financial.Reconciliation");

    public static readonly Counter<long> Processed =
        Meter.CreateCounter<long>(
            "financial.movements.processed");

    public static readonly Histogram<double> Duration =
        Meter.CreateHistogram<double>(
            "financial.reconciliation.duration",
            unit: "s");

    public static readonly UpDownCounter<long> InFlight =
        Meter.CreateUpDownCounter<long>(
            "financial.movements.inflight");
}
```

| Instrumento | Aplicação |
|--------|--------|
| Counter | Total de movimentos processados |
| Histogram | Distribuição da duração e latência |
| UpDownCounter | Operações em andamento |
| ObservableGauge | Estado atual de um recurso |

### O antipadrão da alta cardinalidade

Considere:

```csharp
FinancialMetrics.Processed.Add(
    1,
    new("contract.id", contractId),
    new("customer.id", customerId));
```

Isso pode criar uma quantidade enorme de séries temporais.

Cada combinação distinta de atributos pode representar uma série diferente, dependendo do backend e da configuração de agregação.

### Simulador de cardinalidade

Compare a dimensão potencial de uma métrica com e sem identificadores individuais.

Contratos distintos

> Exercício manual: varie o valor de 10000 a 1000000 (passo 10000).

Status possíveis

> Exercício manual: varie o valor de 2 a 10 (passo 1).

Ambientes

> Exercício manual: varie o valor de 1 a 5 (passo 1).

---

Com ID do contrato

Séries potenciais

Sem ID do contrato

Séries potenciais

Limite combinatório teórico. A quantidade real depende das combinações observadas, dos atributos adicionais e dos limites do SDK ou backend.

Uma implementação mais adequada:

```csharp
FinancialMetrics.Processed.Add(
    1,
    new KeyValuePair<string, object?>(
        "result", "success"));
```

Para métricas, priorize atributos com valores limitados e previsíveis, como status, tipo de operação e categoria de erro.

Identificadores individuais podem ser utilizados em traces ou logs quando necessários, desde que respeitem as políticas de segurança, privacidade, retenção e proteção de dados financeiros.

Nunca exporte indiscriminadamente CPF, tokens, credenciais ou informações bancárias.

---

## 8. Exercício de decisão arquitetural — nível Sênior

Sua plataforma possui aproximadamente 5 milhões de contratos.

O time deseja acompanhar individualmente a situação de cada contrato por meio de métricas OpenTelemetry, utilizando `contractId` como atributo.

Também pretende manter 100% dos traces em produção indefinidamente.

**Qual decisão você tomaria durante a revisão arquitetural?**

Aprovar, porque mais dados sempre proporcionam melhor observabilidade.

Desabilitar métricas e utilizar apenas logs.

Usar métricas de baixa cardinalidade, traces com sampling adequado e armazenamento de auditoria independente.

Criar um dashboard e uma métrica para cada contrato.

[Ver solução comentada]

---

## 9. Head Sampling versus Tail Sampling

Em sistemas de alto volume, manter todos os traces pode ser caro.

| Característica | Head Sampling | Tail Sampling |
|--------|--------|--------|
| Momento da decisão | Início do trace | Após observar seus spans |
| Conhece o resultado final | Não | Pode conhecer |
| Complexidade | Menor | Maior |
| Custo de coleta inicial | Menor | Maior |
| Preservação de traces lentos e com erro | Não garantida | Pode ser priorizada |

Uma configuração de head sampling no .NET:

```csharp
.WithTracing(tracing => tracing
    .SetSampler(
        new ParentBasedSampler(
            new TraceIdRatioBasedSampler(0.10)))
    .AddSource("Financial.Reconciliation")
    .AddOtlpExporter());
```

Nesse exemplo, aproximadamente 10% dos novos traces raiz são selecionados, respeitando também as decisões dos contextos pais.

Já o tail sampling pode ser configurado no OpenTelemetry Collector para priorizar traces com erros, latência elevada ou operações críticas.

**Atenção:** se o SDK descartar um trace por head sampling, o Collector não poderá recuperar os spans que nunca recebeu.

Para uma estratégia de tail sampling eficaz, também é necessário garantir que os spans de um mesmo trace sejam encaminhados à instância apropriada do Collector e considerar operações assíncronas de longa duração.

---

## 10. Desafio prático de aprofundamento

Implemente uma pequena solução .NET contendo uma API que publica mensagens no SQS e um Worker responsável por processá-las.

Instrumente os dois componentes e disponibilize os seguintes indicadores:

| Métrica | Finalidade |
|--------|--------|
| `movements.processed` | Throughput |
| `movements.failed` | Taxa de falhas |
| `movements.inflight` | Concorrência ativa |
| `reconciliation.duration` | Latência p50, p95 e p99 |
| `message.age` | Tempo desde o envio da mensagem |
| `dependency.duration` | Latência das dependências |

Injete artificialmente os seguintes cenários em ambiente de teste:

- API externa respondendo em 3 segundos.
- Banco de dados demorando 2 segundos.
- Mensagens duplicadas e reprocessadas.
- Acúmulo de mensagens no SQS.
- Reinicialização do Worker durante o processamento.

**Critério de sucesso:** você deve conseguir identificar cada cenário utilizando a telemetria, sem precisar acessar diretamente os pods ou modificar o código para adicionar logs emergenciais.

### Pergunta adicional

Se a idade das mensagens no SQS continuar aumentando, mas a latência HTTP, a CPU e a taxa de erros permanecerem estáveis, o sistema pode ser considerado saudável?

Não necessariamente. Se o objetivo de negócio exige que os movimentos sejam reconciliados dentro de determinado prazo, o sistema pode estar violando seu SLO mesmo que todos os indicadores tradicionais de infraestrutura pareçam saudáveis.

É necessário monitorar também indicadores orientados ao resultado do negócio.

---

## 11. Autoavaliação de conhecimento

Competências adquiridas

### /7

## Principal aprendizado

A evolução de Pleno para Sênior exige deixar de apenas perguntar se uma aplicação está funcionando e começar a investigar se ela está entregando o resultado esperado pelo negócio.

**Observabilidade não é coletar o máximo de dados possível. É produzir evidências suficientes para tomar decisões técnicas confiáveis em produção.**

Um engenheiro Sênior precisa dominar tanto a instrumentação do código quanto a interpretação dos sinais e os custos operacionais envolvidos.

**Próxima sessão — SRE aplicado ao backend .NET:** SLIs, SLOs, SLAs, Error Budgets, alertas baseados em burn rate e dimensionamento de serviços financeiros. Vamos conectar observabilidade a decisões de disponibilidade, capacidade e confiabilidade em produção.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../concorrencia-e-runtime/16-memoria-gc-e-processamento-eficiente-com-span-t-e-arraypool-t.md) · [Próxima](18-sre-slos-error-budgets-e-confiabilidade-em-sistemas-distribuidos.md)
