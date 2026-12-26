# Treino .NET/C# — Sessão 25: Resiliência avançada e prevenção de falhas em cascata

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../concorrencia-e-runtime/24-concorrencia-avancada-e-internals-de-async-await.md) · [Próxima](../dados-e-consistencia/26-consistencia-distribuida-outbox-inbox-e-saga.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

17/12/2026  35–45 minutos  Pleno avançado → Sênior

**Stack:** .NET 8+, ASP.NET Core, Polly v8, Microsoft.Extensions.Http.Resilience, AWS SQS, EKS, OpenTelemetry e xUnit.

**Objetivo:** projetar sistemas distribuídos capazes de lidar com indisponibilidades parciais sem comprometer a estabilidade de todo o ecossistema.

Nas sessões anteriores, estudamos gerenciamento de memória, Garbage Collector, concorrência e Thread Pool Starvation. Hoje vamos elevar a discussão do nível do processo para o nível da arquitetura distribuída.

**Pergunta central:** como uma política de retry, criada para aumentar a disponibilidade, pode derrubar um sistema inteiro?

---

## 1. Cenário: incidente em uma plataforma financeira

Imagine uma plataforma de processamento de empréstimos consignados, composta por uma API, Workers, mensageria, serviços de consulta de contratos e serviços de liquidação financeira.

Uma dependência externa começa a apresentar lentidão e falhas intermitentes.

Latência p95 normal

# 180 ms

Latência p95 durante incidente

# 12,8 s

Requisições originais

# 500/s

Chamadas incluindo retries

# 4.500/s

**API Gateway**

Recebe requisições

**API de contratos — .NET**

Retry habilitado

**Serviço de reconciliação**

Retry habilitado

**Dependência externa**

Saturação, timeouts e HTTP 503

Cada camada pode amplificar a quantidade de chamadas realizadas pela camada seguinte.

O serviço externo começa a falhar. Os serviços consumidores executam retries, aumentando a demanda sobre uma dependência que já está degradada.

O resultado é uma **falha em cascata (cascading failure)**.

Os indicadores deste cenário são hipotéticos.

---

## 2. Os principais padrões de resiliência

Resiliência é a capacidade de um sistema continuar oferecendo um comportamento aceitável diante de falhas, inclusive quando não consegue executar todas as suas funcionalidades.

| Pattern | Responsabilidade |
|--------|--------|
| Retry | Repetir operações diante de falhas transitórias |
| Timeout | Limitar o tempo de espera |
| Circuit Breaker | Interromper chamadas a dependências degradadas |
| Bulkhead | Isolar recursos e limitar o impacto de falhas |
| Fallback | Oferecer comportamento alternativo |
| Rate Limiting | Limitar a taxa ou concorrência de operações |
| Hedging | Executar tentativas redundantes para reduzir latência de cauda |
| Retry Budget | Limitar o volume adicional gerado por retries |
| Idempotency | Evitar efeitos de negócio duplicados |

Um engenheiro sênior precisa compreender não apenas cada padrão isoladamente, mas também **como eles interagem e quais efeitos colaterais produzem**.

---

## 3. Retry Amplification

Considere uma arquitetura com cinco serviços encadeados.

Cada serviço está configurado para executar uma tentativa inicial e dois retries.

No pior caso, a quantidade de chamadas à última dependência pode ser:

\[
3^5 = 243
\]

Uma única requisição original pode gerar até 243 chamadas à última dependência, assumindo que todas as camadas repitam integralmente suas operações.

### Simulador de amplificação de retries

Camadas com retry

> Exercício manual: varie o valor de 1 a 6.

Retries por camada

> Exercício manual: varie o valor de 0 a 4.

Requisições originais por segundo

> Exercício manual: varie o valor de 50 a 1000 (passo 50).

---

---

Fator de amplificação

Chamadas potenciais por segundo

Modelo de pior caso teórico, sem considerar timeouts, circuit breakers, limites de capacidade ou tentativas bem-sucedidas.

### Decisão arquitetural

Evite configurar retries indiscriminadamente em todas as camadas.

Em vez disso, determine qual componente possui contexto suficiente para decidir se uma operação pode ser repetida, considerando a semântica do negócio e o orçamento de latência.

Em uma arquitetura orientada a eventos, o próprio mecanismo de reentrega da mensageria também precisa entrar nessa análise.

---

## 4. Quando executar retry?

Nem toda falha é transitória.

| Falha | Executar retry? | Justificativa |
|--------|--------|--------|
| HTTP 400 | Não | Requisição inválida |
| HTTP 401 | Geralmente não | Problema de autenticação |
| HTTP 403 | Não | Ausência de autorização |
| HTTP 404 | Depende | Pode existir consistência eventual |
| HTTP 408 | Possivelmente | Timeout da requisição |
| HTTP 429 | Sim, condicionalmente | Respeitar `Retry-After` e orçamento |
| HTTP 500 | Depende | Pode ser falha permanente |
| HTTP 502 | Geralmente sim | Possível falha transitória |
| HTTP 503 | Geralmente sim | Indisponibilidade temporária |
| HTTP 504 | Geralmente sim | Timeout intermediário |
| Violação de regra de negócio | Não | Repetição não corrige a regra |
| Deadlock no banco | Possivelmente | Reexecutar a unidade transacional |
| Cancelamento pelo cliente | Não | Operação não é mais solicitada |

Mesmo quando a falha é transitória, a repetição precisa ser segura.

Por exemplo, um timeout em uma operação de pagamento não significa que o pagamento deixou de ser efetuado.

O serviço pode ter concluído a operação antes de a resposta ser perdida.

---

## 5. Exponential Backoff e Jitter

Uma política de retry com intervalo fixo pode provocar o fenômeno conhecido como **Thundering Herd**: vários consumidores voltam a chamar a dependência praticamente ao mesmo tempo.

### Estratégias de espera

#### Fixed Delay — tentativas sincronizadas

---

#### Exponential Backoff + Jitter — tentativas distribuídas

Cada ponto representa uma tentativa. O jitter reduz a sincronização entre consumidores.

No Exponential Backoff, o intervalo aumenta progressivamente:

\[
Delay_n = BaseDelay \times 2^{n-1}
\]

O jitter adiciona variação aos intervalos para evitar que múltiplos clientes repitam operações simultaneamente.

Intervalo inicial

**ms**

> Exercício manual: varie o valor de 100 a 1000 (passo 100).

Quantidade de retries

> Exercício manual: varie o valor de 1 a 8.

Intervalo máximo

**ms**

> Exercício manual: varie o valor de 1000 a 10000 (passo 1000).

---

---

Tempo acumulado somente de espera

# segundos

Modelo de backoff exponencial sem jitter. O tempo de execução de cada tentativa deve ser acrescentado.

---

## 6. Timeout Budget: orçamento de latência

Imagine que uma API possua um SLO de resposta de dois segundos.

Não faz sentido configurar cada uma de suas três dependências com um timeout de 30 segundos.

É necessário distribuir o orçamento de tempo entre as operações.

**Orçamento total da requisição**

**2.000 ms**

Distribuição ilustrativa para operações sequenciais.

### Timeout por tentativa versus timeout total

| Timeout | Responsabilidade |
|--------|--------|
| Attempt Timeout | Limita uma tentativa individual |
| Total Timeout | Limita a operação incluindo retries e esperas |
| Request Deadline | Limita o processamento completo da requisição |

O timeout total precisa envolver a política de retry.

Caso contrário, três tentativas com timeout individual de cinco segundos podem consumir mais de 15 segundos, considerando também o backoff.

### Simulador de orçamento

Orçamento total

**ms**

> Exercício manual: varie o valor de 500 a 10000 (passo 100).

Timeout por tentativa

**ms**

> Exercício manual: varie o valor de 100 a 3000 (passo 100).

Retries

> Exercício manual: varie o valor de 0 a 5.

Backoff inicial

**ms**

> Exercício manual: varie o valor de 100 a 1000 (passo 100).

---

Duração potencial sem timeout total

Estimativa sem jitter e overhead. Um timeout total pode interromper a sequência antes de todas as tentativas serem realizadas.

---

## 7. Circuit Breaker

O Circuit Breaker interrompe temporariamente chamadas a uma dependência quando identifica um nível de falhas acima do aceitável.

Ele possui três estados fundamentais.

```svg


![Diagrama da sessão 25](../assets/session-25-1.svg)


```

### Configurações importantes no Polly v8

| Propriedade | Finalidade |
|--------|--------|
| `FailureRatio` | Proporção de falhas necessária para abrir o circuito |
| `SamplingDuration` | Janela de observação |
| `MinimumThroughput` | Quantidade mínima de execuções na janela |
| `BreakDuration` | Tempo de interrupção das chamadas |
| `ShouldHandle` | Define quais resultados representam falhas |

### Simulador de abertura do circuito

Chamadas na janela

> Exercício manual: varie o valor de 1 a 200.

Chamadas com falha

> **Slider**
>

>
> **Minimum:** 0

Limite percentual de falhas

**%**

> Exercício manual: varie o valor de 10 a 100 (passo 5).

Minimum Throughput

> Exercício manual: varie o valor de 5 a 100 (passo 5).

---

**% de falhas**

Modelo didático de uma janela de observação, sem simulação temporal dos estados anteriores.

Um Circuit Breaker não corrige a dependência externa. Ele protege os consumidores enquanto a dependência se recupera.

---

## 8. Implementação prática com .NET e Polly v8

Instale o pacote:

```bash
dotnet add package Microsoft.Extensions.Http.Resilience
```

Configure um `HttpClient` tipado para consultar contratos.

```csharp
using Microsoft.Extensions.Http.Resilience;
using Polly;

builder.Services
    .AddHttpClient<ContractClient>(client =>
    {
        client.BaseAddress = new Uri(
            "https://contracts.example.com");

        client.Timeout = Timeout.InfiniteTimeSpan;
    })
    .AddStandardResilienceHandler(options =>
    {
        options.TotalRequestTimeout.Timeout =
            TimeSpan.FromSeconds(3);

        options.AttemptTimeout.Timeout =
            TimeSpan.FromMilliseconds(800);

        options.Retry.MaxRetryAttempts = 2;

        options.Retry.Delay =
            TimeSpan.FromMilliseconds(200);

        options.Retry.BackoffType =
            DelayBackoffType.Exponential;

        options.Retry.UseJitter = true;

        options.Retry.DisableForUnsafeHttpMethods();

        options.CircuitBreaker.FailureRatio = 0.5;

        options.CircuitBreaker.MinimumThroughput = 20;

        options.CircuitBreaker.SamplingDuration =
            TimeSpan.FromSeconds(30);

        options.CircuitBreaker.BreakDuration =
            TimeSpan.FromSeconds(15);

        options.RateLimiter.DefaultRateLimiterOptions
            .PermitLimit = 50;

        options.RateLimiter.DefaultRateLimiterOptions
            .QueueLimit = 0;
    });
```

O endereço utilizado é fictício. Os valores das políticas são parâmetros iniciais para estudo, não recomendações universais de produção.

### Ordem das políticas no Standard Resilience Handler

A ordem é importante. Como o Circuit Breaker está dentro do Retry nesse pipeline, ele pode observar falhas de tentativas individuais, e não apenas o resultado final da operação lógica.

---

## 9. Bulkhead Isolation

O nome Bulkhead vem da engenharia naval: compartimentos isolados impedem que uma inundação localizada comprometa toda a embarcação.

Em software, aplicamos o mesmo princípio aos recursos computacionais.

**Sem isolamento**

Uma dependência degradada pode ocupar todos os recursos compartilhados.

**Com isolamento**

A saturação de um compartimento não consome diretamente as permissões dos demais.

Imagine um serviço que integra três dependências:

| Dependência | Limite concorrente ilustrativo |
|--------|--------|
| Consulta de contratos | 30 |
| Liquidação financeira | 20 |
| Envio de notificações | 10 |

Cada dependência deve possuir limites independentes quando suas características e criticidades forem diferentes.

No Polly v8, podemos utilizar estratégias de rate limiting com limitadores de concorrência para implementar esse isolamento.

O isolamento por dependência pode ser complementado com filas distintas, deployments independentes e limites próprios de CPU, memória e conexões.

---

## 10. Retry Budget

Em vez de perguntar apenas quantos retries cada requisição pode executar, um sistema mais maduro também pergunta:

**Quantos retries o sistema inteiro pode suportar?**

Considere um orçamento de retries equivalente a 10% do volume de requisições originais.

Requisições originais por segundo

> Exercício manual: varie o valor de 100 a 5000 (passo 100).

Orçamento de retries

**%**

> Exercício manual: varie o valor de 0 a 50.

Demanda adicional de retries

**%**

> Exercício manual: varie o valor de 0 a 100.

---

Retries permitidos/s

Retries não admitidos/s

Carga sem orçamento

Carga com orçamento

Modelo simplificado de um orçamento agregado. Uma implementação real pode utilizar token buckets e janelas móveis.

O limite de tentativas por requisição e o orçamento agregado de retries são mecanismos diferentes.

O Standard Resilience Handler não implementa automaticamente esse orçamento percentual agregado. É necessário implementar uma estratégia adicional quando esse controle for exigido.

---

## 11. Idempotência: o risco financeiro dos retries

Considere a seguinte sequência:

```svg


![Diagrama da sessão 25](../assets/session-25-2.svg)


```

O retry funcionou tecnicamente, mas violou uma invariante do negócio.

### Solução: Idempotency Key

```csharp
using var request = new HttpRequestMessage(
    HttpMethod.Post,
    "/payments");

request.Headers.Add(
    "Idempotency-Key",
    payment.OperationId.ToString());

request.Content = JsonContent.Create(payment);

using var response = await httpClient.SendAsync(
    request,
    cancellationToken);
```

A chave precisa ser gerada uma única vez para a operação lógica e reutilizada em todas as tentativas.

Entretanto, enviar o header não garante idempotência. O serviço receptor precisa implementar a garantia.

### Persistência da operação

```sql
CREATE TABLE payment_operations (
    operation_id VARCHAR(64) PRIMARY KEY,
    request_hash VARCHAR(64) NOT NULL,
    status VARCHAR(20) NOT NULL,
    response_body JSON,
    created_at TIMESTAMP NOT NULL
);
```

Uma implementação robusta deve garantir unicidade da chave, validação do payload associado, tratamento de operações em andamento, recuperação do resultado anterior e consistência entre o registro de idempotência e o efeito financeiro.

Quando o efeito ocorre em um sistema externo, uma transação local isoladamente não garante atomicidade entre os dois sistemas. Nesse caso, são necessários mecanismos adicionais de coordenação e reconciliação.

**Não confunda entrega exatamente uma vez com efeito de negócio efetivamente único.**

---

## 12. Fallback e Hedging

### Fallback

Fallback oferece um comportamento alternativo quando a operação principal não pode ser executada.

| Operação | Fallback possível |
|--------|--------|
| Consulta de catálogo | Cache |
| Consulta de configuração | Última configuração válida |
| Envio de notificação | Processamento posterior via fila |
| Consulta financeira informativa | Dado anterior, identificado como desatualizado |
| Liquidação financeira | Estado pendente e reconciliação |

Retornar saldo zero quando o serviço de saldo está indisponível não é um fallback seguro. É uma informação potencialmente incorreta.

### Hedging

Hedging consiste em iniciar uma tentativa redundante quando a operação original demora além de determinado intervalo.

A segunda tentativa termina antes da primeira. A tentativa restante pode receber um sinal de cancelamento, sem garantia de interrupção do trabalho remoto.

Hedging pode reduzir a latência de cauda, mas aumenta o consumo de recursos.

É mais apropriado para operações de leitura seguras, especialmente quando existem endpoints ou réplicas independentes. Não deve ser aplicado indiscriminadamente a pagamentos e outras operações com efeitos colaterais.

---

## 13. Resiliência com SQS: retries em múltiplos níveis

No contexto de Workers distribuídos, existem diferentes mecanismos de repetição.

| Nível | Mecanismo |
|--------|--------|
| Cliente HTTP | Polly |
| Acesso ao banco | Execution Strategy ou driver |
| Mensageria | Reentrega pelo SQS |
| Aplicação | Reprocessamento controlado |
| Operacional | Redrive da DLQ |

Considere cinco recebimentos de uma mensagem pelo SQS, três tentativas HTTP por recebimento e três tentativas internas no serviço remoto.

No pior caso:

\[
5 \times 3 \times 3 = 45
\]

Uma mensagem pode gerar 45 tentativas na última dependência.

### Arquitetura proposta

**SQS — fila principal**

**Worker .NET**

Concorrência limitada e CancellationToken

**Verificação de idempotência**

**Resilience Pipeline**

Timeout + Retry + Circuit Breaker

**Sucesso**

Persistir resultado e confirmar mensagem

**Falha**

Classificar e permitir reentrega controlada

**DLQ**

Falhas após o limite de recebimentos

Quando o circuito estiver aberto, evite receber continuamente novas mensagens apenas para rejeitá-las imediatamente. Isso pode consumir o limite de recebimentos e encaminhar mensagens válidas prematuramente para a DLQ.

Considere controlar a recepção, ajustar a visibilidade ou adotar uma estratégia explícita de adiamento.

---

## 14. Observabilidade: como identificar falhas em cascata

Logs isolados não são suficientes. É necessário correlacionar métricas, traces e eventos de resiliência.



**Dados ilustrativos do gráfico:**

| time | Requisições originais/s | Tentativas downstream/s |
| --- | --- | --- |
| 08:00 | 500 | 510 |
| 08:05 | 500 | 650 |
| 08:10 | 500 | 1300 |
| 08:15 | 500 | 2800 |
| 08:20 | 500 | 4500 |
| 08:25 | 500 | 150 |
| 08:30 | 500 | 520 |





Telemetria simulada de amplificação de retries, seguida por interrupção de chamadas e recuperação.

| Métrica | O que permite identificar |
|--------|--------|
| Request rate | Demanda original |
| Attempt rate | Carga efetiva incluindo retries |
| Retry rate | Amplificação de chamadas |
| Timeout rate | Operações que excedem o orçamento |
| Circuit state | Dependências degradadas |
| Rejected requests | Saturação e limitação de recursos |
| Dependency latency p99 | Latência de cauda |
| SQS oldest message age | Atraso operacional |
| DLQ message count | Falhas persistentes |
| Idempotency conflicts | Tentativas duplicadas |

Uma métrica derivada especialmente útil é:

\[
AmplificationFactor =
\frac{TotalAttempts}{OriginalRequests}
\]

### Instrumentação customizada

```csharp
using System.Diagnostics.Metrics;

public static class ResilienceMetrics
{
    private static readonly Meter Meter =
        new("FinancialPlatform.Resilience");

    public static readonly Counter<long> Retries =
        Meter.CreateCounter<long>(
            "financial.retry.attempts");

    public static readonly Counter<long> Timeouts =
        Meter.CreateCounter<long>(
            "financial.timeout.count");
}
```

Ao exportar essas métricas com OpenTelemetry, utilize dimensões de cardinalidade controlada, como nome da dependência, tipo de operação e categoria de falha.

Não utilize CPF, identificador de contrato ou identificador individual de requisição como labels de métricas.

---

## 15. Exercício de decisão arquitetural

Você é o responsável técnico por uma plataforma financeira que apresenta as seguintes condições:

| Indicador | Valor |
|--------|--------|
| Requisições originais | 500/s |
| Capacidade sustentável downstream | 700/s |
| Taxa de falhas downstream | 40% |
| Retries por camada | 3 |
| Camadas com retry | 3 |
| Timeout individual | 10 s |
| SLO da API | 2 s |
| Efeitos financeiros duplicados | Inaceitáveis |

**Qual estratégia você defenderia para estabilizar o sistema?**

Aumentar o número de retries para garantir que todas as operações sejam concluídas.

Aumentar o timeout para 60 segundos e escalar horizontalmente os consumidores.

Centralizar a responsabilidade pelos retries, estabelecer timeout budget, circuit breaker, isolamento, idempotência e controle de carga.

Substituir todas as chamadas síncronas por SQS, independentemente das regras de negócio.

Retornar HTTP 200 para todas as operações que falharem, evitando impacto no indicador de disponibilidade.

[Ver solução comentada]

### Solução comentada — plano de intervenção

| Prioridade | Ação |
|--------|--------|
| P0 | Reduzir a amplificação de retries |
| P0 | Garantir idempotência das operações financeiras |
| P0 | Limitar concorrência e carga downstream |
| P1 | Configurar timeout total compatível com o SLO |
| P1 | Implementar Circuit Breaker por dependência |
| P1 | Isolar recursos de operações críticas |
| P2 | Implementar Retry Budget |
| P2 | Validar a arquitetura com testes de falhas |
| P2 | Documentar decisões e trade-offs em um ADR |

---

## 16. Laboratório prático — Chaos Engineering com .NET

Vamos construir uma API que simula uma dependência instável.

```bash
dotnet new web -n ResilienceLab -f net8.0
cd ResilienceLab
```

Substitua o conteúdo do `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/contracts/{id:long}", async (
    long id,
    CancellationToken ct) =>
{
    var random = Random.Shared.Next(100);

    if (random < 40)
    {
        return Results.StatusCode(503);
    }

    if (random < 60)
    {
        await Task.Delay(
            TimeSpan.FromSeconds(5), ct);
    }
    else
    {
        await Task.Delay(100, ct);
    }

    return Results.Ok(new
    {
        Id = id,
        Balance = 1500m
    });
});

app.Run();
```

Esse serviço simula 40% de respostas HTTP 503, 20% de respostas lentas e 40% de respostas com latência normal.

Crie uma segunda aplicação consumidora e implemente quatro configurações.

| Versão | Estratégia |
|--------|--------|
| V1 | Sem políticas explícitas de resiliência |
| V2 | Retry com intervalo fixo |
| V3 | Retry com backoff, jitter e timeout |
| V4 | Pipeline completo com Circuit Breaker e Rate Limiter |

Execute testes de carga em ambiente local e compare:

| Indicador | V1 | V2 | V3 | V4 |
|--------|--------|--------|--------|--------|
| Throughput | Medir | Medir | Medir | Medir |
| Latência p95 | Medir | Medir | Medir | Medir |
| Latência p99 | Medir | Medir | Medir | Medir |
| Tentativas downstream | Medir | Medir | Medir | Medir |
| Taxa de sucesso | Medir | Medir | Medir | Medir |
| Amplificação | Medir | Medir | Medir | Medir |
| Tempo de recuperação | Medir | Medir | Medir | Medir |

Uma arquitetura resiliente não necessariamente apresenta a maior taxa de sucesso durante uma falha severa. Ela deve evitar o colapso sistêmico e permitir recuperação previsível.

---

## 17. Teste automatizado com xUnit e Polly

Teste se uma política executa exatamente duas novas tentativas diante de falhas transitórias.

```csharp
using Polly;
using Polly.Retry;
using Xunit;

public sealed class ResilienceTests
{
    [Fact]
    public async Task ShouldRetryTransientFailures()
    {
        var attempts = 0;

        var pipeline = new ResiliencePipelineBuilder<int>()
            .AddRetry(new RetryStrategyOptions<int>
            {
                MaxRetryAttempts = 2,

                Delay = TimeSpan.Zero,

                ShouldHandle = new PredicateBuilder<int>()
                    .Handle<HttpRequestException>()
            })
            .Build();

        var result = await pipeline.ExecuteAsync(ct =>
        {
            attempts++;

            if (attempts < 3)
            {
                throw new HttpRequestException(
                    "Transient failure");
            }

            return ValueTask.FromResult(200);
        });

        Assert.Equal(200, result);
        Assert.Equal(3, attempts);
    }
}
```

Esse teste valida a quantidade de tentativas e a recuperação diante de uma falha transitória simulada.

O uso de `TimeSpan.Zero` evita esperas desnecessárias no teste unitário.

Para testes mais avançados, valide também o comportamento quando o orçamento de tempo é esgotado, quando o circuito abre e quando uma operação é cancelada.

---

## 18. Desafio avançado — Financial Resilience Lab

Implemente um Worker de reconciliação financeira capaz de continuar operando diante de indisponibilidades parciais.

**Progresso do laboratório**

## %

de 10 etapas concluídas.

### Critérios de aceitação

| Indicador | Meta experimental |
|--------|--------|
| Efeitos financeiros duplicados | Zero |
| Perda de mensagens | Zero |
| Crescimento ilimitado de operações pendentes | Zero |
| Amplificação de retries | Dentro do orçamento definido |
| Timeout total | Compatível com o SLO |
| Recuperação do circuito | Automática após recuperação da dependência |
| Falhas permanentes | Sem retries desnecessários |
| Isolamento | Validado entre dependências |

---

## 19. Avaliação de conhecimento

**Resiliência avançada**

/6

---

## 20. Treino de comunicação técnica

Imagine que sua liderança pergunte:

*Se o serviço externo está falhando, por que não aumentamos a quantidade de retries para garantir o processamento?*

Prepare uma resposta de até 30 segundos, explicando causa, impacto, risco e recomendação.

**Resposta de referência:**

> Aumentar os retries pode agravar a indisponibilidade, porque cada nova tentativa adiciona carga a uma dependência que já está degradada. Além disso, em operações financeiras, um timeout não garante que a operação deixou de ser executada. Recomendo limitar as tentativas, implementar circuit breaker, controlar a concorrência e garantir idempotência. Assim, protegemos a disponibilidade sistêmica e a integridade financeira.

## 21. Evolução de Pleno para Sênior

| Engenheiro Pleno | Engenheiro Sênior |
|--------|--------|
| Configura retry | Avalia amplificação de carga |
| Configura timeout | Define orçamento de latência |
| Utiliza Polly | Projeta pipelines de resiliência |
| Trata exceções | Classifica falhas e efeitos de negócio |
| Implementa Circuit Breaker | Define isolamento por dependência |
| Reprocessa mensagens | Garante idempotência e reconciliação |
| Analisa logs | Correlaciona métricas, traces e saturação |
| Testa cenários de sucesso | Testa falhas parciais e recuperação |
| Escala infraestrutura | Avalia capacidade e estabilidade sistêmica |

---

## 22. Material complementar

**Microsoft — HTTP Resilience in .NET**

Standard Resilience Handler e integração com HttpClient.

[Estudar documentação](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

---

**Polly v8 — Resilience Strategies**

Retry, Circuit Breaker, Timeout, Hedging e Rate Limiter.

[Estudar documentação](https://www.pollydocs.org/)

---

**AWS Builders' Library — Timeouts, retries and backoff with jitter**

Fundamentos de resiliência em sistemas distribuídos de grande escala.

[Estudar artigo técnico](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)

---

**Google SRE — Addressing Cascading Failures**

Saturação, sobrecarga, falhas em cascata e mecanismos de proteção.

[Estudar capítulo](https://sre.google/sre-book/addressing-cascading-failures/)

---

**Microsoft — Bulkhead Pattern**

Isolamento arquitetural de recursos.

[Estudar documentação](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead)

---

**OpenTelemetry — .NET**

Instrumentação de métricas, logs e traces.

[Estudar documentação](https://opentelemetry.io/docs/languages/dotnet/)

**Principal aprendizado da sessão:** resiliência não significa insistir até que uma operação funcione. Significa controlar como o sistema falha, limitar o impacto da indisponibilidade, preservar invariantes de negócio e permitir recuperação previsível.

Os cenários e valores são ilustrativos. Os exemplos não foram compilados nem executados nesta sessão.

---

## Próxima sessão — 22/12/2026

**Consistência distribuída, Transactional Outbox, Inbox Pattern e Saga.**

Vamos aprofundar os seguintes conceitos:

- Dual Write Problem.
- Atomicidade entre persistência e publicação de eventos.
- Transactional Outbox com EF Core.
- Inbox Pattern e consumidores idempotentes.
- Saga por orquestração versus coreografia.
- Transações compensatórias.
- Consistência eventual e invariantes financeiras.
- Testes de falhas entre commit e publicação.

O próximo passo será conectar concorrência e resiliência com um dos problemas mais complexos da engenharia de sistemas financeiros: garantir a consistência dos dados sem depender de uma transação distribuída global.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../concorrencia-e-runtime/24-concorrencia-avancada-e-internals-de-async-await.md) · [Próxima](../dados-e-consistencia/26-consistencia-distribuida-outbox-inbox-e-saga.md)
