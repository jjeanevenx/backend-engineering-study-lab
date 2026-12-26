# Treino .NET/C# — Sessão 12: Resiliência avançada com Polly e HttpClient

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../dados-e-consistencia/11-ef-core-em-alta-escala-e-otimizacao-de-consultas.md) · [Próxima](13-asp-net-core-em-producao-health-checks-e-graceful-shutdown.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

Nível: Pleno avançado → Sênior · 20–25 minutos · .NET 8+ · ASP.NET Core · Polly v8 · AWS

**Objetivo:** projetar políticas de resiliência que protejam uma API financeira contra falhas transitórias sem provocar duplicidade de operações, tempestades de retries ou sobrecarga dos serviços externos.

Na sessão anterior, estudamos otimização de consultas EF Core. Hoje vamos avançar para a configuração de pipelines de resiliência e, principalmente, entender **quando uma tentativa de recuperação pode piorar uma falha**.

## 1. Cenário: integração com uma API financeira

Um Worker .NET no EKS consome mensagens SQS e consulta o status de pagamentos em uma API externa.

```text
SQS → Worker .NET → Payment API → Instituição financeira
```

Em condições normais, a API responde em 200 ms. Durante um incidente, começa a responder em 4 segundos ou retornar HTTP 503.

O Worker possui 20 operações concorrentes por pod, com 10 pods em execução.

Concorrência máxima

# 200

10 × 20 operações

Latência degradada

# 4 s

Antes: 200 ms

Erros HTTP

# 503

Serviço indisponível

Um desenvolvedor propõe executar cinco retries imediatos para cada erro.

O problema é que, se todas as chamadas falharem, cada operação original poderá gerar até seis tentativas HTTP.

Com 200 operações simultâneas, isso representa até **1.200 tentativas ao longo dos ciclos de retry**, não necessariamente simultâneas.

A aplicação pode amplificar a indisponibilidade do serviço externo.

---

## 2. Os quatro mecanismos fundamentais

| Mecanismo | Responsabilidade | Risco se mal configurado |
|--------|--------|--------|
| Retry | Repetir falhas potencialmente transitórias | Amplificação de carga |
| Timeout | Limitar a duração de operações | Cancelamento prematuro |
| Circuit Breaker | Interromper temporariamente chamadas a um serviço degradado | Bloquear chamadas recuperáveis |
| Rate Limiter | Limitar a pressão sobre o downstream | Rejeitar ou atrasar trabalho legítimo |

Esses mecanismos não são intercambiáveis.

Um circuit breaker, por exemplo, não substitui um limite global de requisições. E um retry não torna segura uma operação financeira não idempotente.

## 3. Configurando `Microsoft.Extensions.Http.Resilience`

Em .NET 8+, podemos utilizar o pacote `Microsoft.Extensions.Http.Resilience`, integrado ao Polly v8.

```bash
dotnet add package Microsoft.Extensions.Http.Resilience
```

Exemplo de configuração para uma API de consulta, com chamadas HTTP `GET`:

```csharp
using Microsoft.Extensions.Http.Resilience;
using Polly;

builder.Services
    .AddHttpClient<IPaymentStatusClient, PaymentStatusClient>(
        client =>
        {
            client.BaseAddress =
                new Uri("https://payments.example.com");

            client.Timeout = Timeout.InfiniteTimeSpan;
        })
    .AddStandardResilienceHandler(options =>
    {
        options.TotalRequestTimeout.Timeout =
            TimeSpan.FromSeconds(8);

        options.AttemptTimeout.Timeout =
            TimeSpan.FromSeconds(2);

        options.Retry.MaxRetryAttempts = 2;

        options.Retry.Delay =
            TimeSpan.FromMilliseconds(300);

        options.Retry.BackoffType =
            DelayBackoffType.Exponential;

        options.Retry.UseJitter = true;

        options.CircuitBreaker.FailureRatio = 0.5;

        options.CircuitBreaker.MinimumThroughput = 20;

        options.CircuitBreaker.SamplingDuration =
            TimeSpan.FromSeconds(30);

        options.CircuitBreaker.BreakDuration =
            TimeSpan.FromSeconds(15);
    });
```

O handler padrão combina, nesta ordem externa para interna:

Pipeline de resiliência

Rate Limiter

Admissão e concorrência local

Total Request Timeout — 8 s

Orçamento de toda a operação

Retry — até 2 novas tentativas

Backoff exponencial com jitter

Circuit Breaker

Proteção contra falhas persistentes

Attempt Timeout — 2 s

Limite de cada tentativa

O handler padrão possui seus próprios critérios de retry para respostas e exceções transitórias. A configuração acima é ilustrativa: os valores devem ser ajustados conforme SLA, capacidade da API e contrato de negócio.

**Atenção:** o retry padrão pode atingir métodos HTTP não seguros, inclusive `POST`. Para operações financeiras que produzem efeitos, configure explicitamente a política por método ou use um handler dedicado que só repita operações comprovadamente idempotentes.

Referências: [HTTP resilience em .NET](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience) e [Estratégias do Polly v8](https://www.pollydocs.org/strategies/).

---

## 4. Timeout por tentativa versus timeout total

Considere:

- Timeout por tentativa: 2 segundos.
- Até 2 retries.
- Delay inicial: 300 ms, exponencial e com jitter.
- Timeout total: 8 segundos.

Sem um limite total, a operação poderia ultrapassar facilmente o tempo aceitável para o processamento da mensagem.

O timeout total estabelece um orçamento global, incluindo as tentativas e seus intervalos. Ele pode interromper a execução antes de todas as tentativas previstas.

Outro detalhe importante: **cancelar uma chamada HTTP não significa que o servidor externo deixou de processá-la**.

Se o cliente sofrer timeout após o servidor confirmar uma transação financeira, um retry poderá repetir o efeito caso não exista idempotência.

---

## 5. Exercício de decisão arquitetural

Uma API financeira disponibiliza:

```http
POST /payments
```

A requisição envia R$ 2.500 para um beneficiário.

O serviço externo processa o pagamento, mas a resposta sofre timeout. O Worker recebe uma exceção e considera repetir a operação.

**Qual decisão arquitetural é mais adequada?**

Executar três retries imediatos porque timeout é transitório.

Exigir idempotência por operação e tratar o resultado como desconhecido até reconciliar.

Aumentar o timeout para 60 segundos e eliminar qualquer controle adicional.

Utilizar circuit breaker e assumir que isso impede pagamentos duplicados.

[Ver solução comentada]

---

## 6. O desafio distribuído: 10 pods e um rate limit global

Suponha que a Payment API permita apenas 100 requisições por segundo.

Um `RateLimiter` configurado em cada pod não coordena automaticamente o limite entre instâncias.

Limite local versus limite global

Por pod

# 100/s

10 pods → até 1.000/s

Permitido pela API

# 100/s

Limite agregado

Uma estratégia possível é limitar a taxa de processamento na origem, usando um coordenador distribuído ou uma arquitetura de despacho que controle globalmente a admissão das chamadas.

O SQS ajuda a absorver picos, mas não oferece, por si só, um limite exato de chamadas por segundo a uma API externa. O KEDA também não resolve esse problema apenas ajustando a quantidade de pods.

Para um serviço financeiro, considere também:

- Rate limit por instituição financeira ou credencial.
- Separação de operações de consulta e escrita.
- Retries em camadas diferentes, evitando multiplicação de tentativas.
- Métricas de `429`, `503`, circuit breaker aberto e tentativas adicionais.
- DLQ e reconciliação para falhas que não podem ser resolvidas imediatamente.

---

## 7. Desafio prático de aprofundamento

Implemente um cliente HTTP resiliente com dois métodos:

```csharp
Task<PaymentStatus> GetStatusAsync(
    string paymentId,
    CancellationToken ct);

Task<PaymentResult> CreatePaymentAsync(
    CreatePaymentRequest request,
    CancellationToken ct);
```

**Critérios de aceitação:**

1. `GetStatusAsync` pode realizar retries limitados em falhas transitórias.
2. `CreatePaymentAsync` nunca gera uma nova chave de idempotência a cada tentativa.
3. Timeout de criação não é tratado automaticamente como pagamento não realizado.
4. Circuit breaker impede temporariamente novas chamadas quando a dependência apresenta degradação persistente.
5. Os testes simulam respostas `200`, `429`, `503`, timeout e cancelamento.
6. Um teste demonstra que uma falha após o processamento externo não produz duas operações financeiras.

Para os testes, utilize um `HttpMessageHandler` controlado, capaz de retornar sequências determinísticas de respostas. Assim, você consegue validar a quantidade de tentativas e os resultados sem depender de uma API real.

### Pergunta extra de nível Sênior

Se a Payment API retornar `429` com o cabeçalho `Retry-After: 30`, mas seu timeout total for de 8 segundos, o Worker deveria esperar 30 segundos dentro da mesma chamada?

A decisão mais adequada normalmente é **encerrar a tentativa atual e reagendar o processamento**, respeitando o contrato do provedor e a semântica da operação, em vez de manter o Worker aguardando além do orçamento definido.

## Principal aprendizado

Resiliência não significa repetir uma operação até ela funcionar.

Um sistema resiliente precisa controlar **quanto tempo espera, quantas vezes tenta, quando deixa de tentar e como recupera o processamento posteriormente**.

Em sistemas financeiros, isso exige conectar políticas HTTP, idempotência, mensageria, observabilidade e regras de negócio.

**Próxima sessão:** ASP.NET Core em produção — middleware pipeline, tratamento centralizado de exceções, `ProblemDetails`, health checks e graceful shutdown em EKS.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../dados-e-consistencia/11-ef-core-em-alta-escala-e-otimizacao-de-consultas.md) · [Próxima](13-asp-net-core-em-producao-health-checks-e-graceful-shutdown.md)
