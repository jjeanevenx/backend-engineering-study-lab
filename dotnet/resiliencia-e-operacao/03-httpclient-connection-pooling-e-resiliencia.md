# Treino .NET/C# — Sessão 3: `HttpClient`, connection pooling e resiliência

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../arquitetura-e-ddd/02-di-lifetimes-e-concorrencia.md) · [Próxima](../concorrencia-e-runtime/04-memoria-gc-e-alocacoes-no-hot-path.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Nível:** Pleno → Sênior  
**Foco:** `IHttpClientFactory`, `SocketsHttpHandler`, connection pool, timeout e retries.

Na sessão anterior chegamos a este cenário:

```text
SQS
 │
 ▼
PaymentWorker
 │
 ├─ 20 processamentos concorrentes
 │
 ▼
API externa
```

Agora imagine **10 pods**:

```text
10 × 20 = até 200 chamadas concorrentes
```

A pergunta deixa de ser apenas “o `HttpClient` funciona?” e passa a ser:

> Como conexões HTTP se comportam quando escalamos horizontalmente?

## 1. O erro clássico

```csharp
public async Task<Payment> GetPaymentAsync(
    string id,
    CancellationToken ct)
{
    using var client = new HttpClient();

    return await client.GetFromJsonAsync<Payment>(
        $"/payments/{id}",
        ct);
}
```

Parece correto porque `HttpClient` implementa `IDisposable`.

Porém, `HttpClient` não deve normalmente ser criado e descartado por requisição.

O recurso importante está abaixo dele:

```text
HttpClient
    │
    ▼
SocketsHttpHandler
    │
    ▼
Connection Pool
    │
    ├─ TCP connection
    ├─ TCP connection
    └─ TCP connection
```

Reutilizar handlers permite reutilizar conexões.

Criar clientes/handlers indiscriminadamente pode aumentar churn de conexões e contribuir para **socket exhaustion**.

---

# 2. `IHttpClientFactory`

Em ASP.NET Core:

```csharp
services.AddHttpClient<IPaymentGateway, PaymentGateway>(
    client =>
    {
        client.BaseAddress =
            new Uri("https://payment.example.com");

        client.Timeout =
            TimeSpan.FromSeconds(5);
    });
```

Uso:

```csharp
public sealed class PaymentGateway(
    HttpClient client) : IPaymentGateway
{
    public async Task<Payment?> GetAsync(
        string id,
        CancellationToken ct)
    {
        return await client.GetFromJsonAsync<Payment>(
            $"/payments/{id}",
            ct);
    }
}
```

A factory gerencia o ciclo de vida dos handlers.

Conceitualmente:

```text
PaymentGateway
      │
      ▼
 HttpClient
      │
      ▼
handler reutilizado
      │
      ▼
connection pool
      │
      ▼
API externa
```

Isso também centraliza configuração, logging e políticas de resiliência.

---

# 3. Connection pooling

Suponha que sua chamada leve em média:

```text
500 ms
```

e seu worker tenha:

```text
MaxDegreeOfParallelism = 20
```

Em primeira aproximação:

```text
20 / 0,5s = 40 req/s
```

Agora temos 10 pods:

```text
40 × 10 = 400 req/s
```

O problema é que sua aplicação não existe isoladamente.

```text
                ┌─ Pod 1 ─ 40 req/s
                ├─ Pod 2 ─ 40 req/s
SQS → Workers ──┼─ ...
                └─ Pod 10 ─ 40 req/s
                         │
                         ▼
                    400 req/s
                         │
                         ▼
                    API externa
```

Se a API suporta somente 150 req/s, aumentar pods pode **piorar** o sistema.

Você pode começar a receber:

```text
429 Too Many Requests
503 Service Unavailable
timeouts
connection failures
```

Isso conecta diretamente o conceito anterior de **backpressure** com HTTP.

---

# 4. Retry pode causar uma tempestade

Imagine:

```text
400 req/s
```

A API começa a falhar.

Você configura:

```text
3 retries
```

Uma interpretação ingênua seria:

```text
400 req/s
     │
     ├─ tentativa original
     ├─ retry 1
     ├─ retry 2
     └─ retry 3
```

No pior caso, a pressão sobre um downstream já degradado pode crescer drasticamente.

Esse fenômeno é frequentemente chamado de **retry storm**.

Por isso:

```text
retry != repetir imediatamente
```

É preferível pensar em:

```text
retry
+
exponential backoff
+
jitter
+
timeout
+
circuit breaker
```

Por exemplo:

```text
Tentativa 1
    │
    X
    │
   200ms + jitter
    │
Tentativa 2
    │
    X
    │
   500ms + jitter
    │
Tentativa 3
```

O **jitter** adiciona variação ao atraso.

Sem jitter, centenas de instâncias podem fazer:

```text
falha às 10:00:00

Pod 1 ── retry exatamente 10:00:01
Pod 2 ── retry exatamente 10:00:01
Pod 3 ── retry exatamente 10:00:01
...
```

Você cria uma nova rajada.

Com jitter:

```text
Pod 1 ── 1.13s
Pod 2 ── 0.87s
Pod 3 ── 1.42s
Pod 4 ── 1.06s
```

A carga fica distribuída.

---

# 5. Nem todo erro deve sofrer retry

Considere:

```text
HTTP 400
HTTP 401
HTTP 404
HTTP 408
HTTP 429
HTTP 500
HTTP 503
```

Um engenheiro menos experiente pode configurar:

```csharp
if (!response.IsSuccessStatusCode)
    retry();
```

Isso é perigoso.

`400 Bad Request`, por exemplo, normalmente indica:

```text
request inválido
```

Executá-lo novamente provavelmente produzirá:

```text
400
400
400
400...
```

Já:

```text
408
429
500
502
503
504
```

**podem**, dependendo do contrato da API e da operação, representar condições transitórias.

A palavra importante é **podem**.

Retry precisa conhecer a semântica da operação.

---

# 6. Idempotência

Imagine:

```http
POST /payments
```

Seu sistema envia:

```text
Criar pagamento R$ 1.000
```

A API processa corretamente, mas sua resposta sofre timeout:

```text
Seu sistema               Payment API

POST R$1000 ───────────────►

                    pagamento criado ✓

           ◄──── response
                 X timeout
```

Seu cliente pensa:

```text
"Falhou."
```

E faz retry:

```text
POST R$1000 ───────────────►
```

Você pode criar **dois pagamentos**.

Portanto, retry não é somente um problema de infraestrutura.

É também um problema de **semântica de negócio**.

Uma solução comum é:

```http
POST /payments
Idempotency-Key: 8f93...
```

O servidor pode registrar:

```text
IdempotencyKey
      │
      ▼
já processada?
   │       │
  sim     não
   │       │
retorna   processa
resultado operação
anterior
```

Agora resiliência e arquitetura de domínio começam a se encontrar.

---

# Exercício de decisão arquitetural

Seu Worker recebe uma mensagem SQS:

```json
{
  "paymentId": "PAY-123",
  "amount": 1000
}
```

Ele chama:

```http
POST /payments
```

A API retorna:

```text
503 Service Unavailable
```

O desenvolvedor propõe:

```text
retry máximo = 10
intervalo = 100 ms
```

### Você aprovaria?

Não dessa forma.

Há pelo menos quatro perguntas anteriores ao retry:

**1. A operação é idempotente?**

Se não for, retry pode duplicar efeitos.

**2. O erro é transitório?**

Um `503` pode justificar retry; um `400`, normalmente não.

**3. Qual é o orçamento de tempo?**

10 retries podem manter recursos ocupados muito além do aceitável.

**4. Estamos aumentando a pressão sobre um sistema degradado?**

Se milhares de workers fizerem isso simultaneamente, podemos amplificar a falha.

Um desenho melhor poderia ser:

```text
SQS
 │
 ▼
Worker
 │
 ▼
HTTP call
 │
 ├── sucesso ─────────────► ACK
 │
 └── erro transitório
           │
           ▼
     poucos retries
     backoff + jitter
           │
           X
           │
     processamento falha
           │
           ▼
 mensagem reaparece
           │
           ▼
       nova tentativa
```

E após determinado número de recebimentos:

```text
SQS
 │
 ▼
DLQ
```

Observe uma decisão importante: **não precisamos resolver toda indisponibilidade dentro de uma única execução do Worker**.

A própria arquitetura assíncrona fornece mecanismos de recuperação.

---

# Pergunta de nível Sênior

Considere:

```text
SQS backlog crescendo
        │
        ▼
KEDA detecta backlog
        │
        ▼
5 → 50 pods
        │
        ▼
mais chamadas HTTP
        │
        ▼
API externa começa retornar 503
        │
        ▼
cada pod executa 3 retries
```

O autoscaling está ajudando ou piorando?

A resposta correta não é simplesmente “KEDA é ruim”.

O problema é que estamos escalando usando apenas um sinal:

```text
queue depth
```

sem considerar a **capacidade do downstream**.

O sistema precisa equilibrar:

```text
taxa de entrada
      │
      ▼
concorrência
      │
      ▼
número de pods
      │
      ▼
connection pools
      │
      ▼
rate limits
      │
      ▼
capacidade downstream
```

Esse raciocínio sistêmico é uma competência importante na transição de Pleno para Sênior.

---

## Desafio

Você possui:

```text
20 mensagens simultâneas/pod
10 pods
500 ms por chamada
```

Capacidade teórica:

```text
20 / 0,5 = 40 req/s/pod

40 × 10 = 400 req/s
```

Mas a API externa permite somente:

```text
200 req/s
```

Sua tarefa é definir uma estratégia que permita aumentar o número de pods **sem ultrapassar globalmente os 200 req/s**.

Pense especialmente na diferença entre:

```text
limite por processo
```

e:

```text
limite distribuído/global
```

Um `SemaphoreSlim(20)` resolve apenas:

```text
Pod 1 → máximo 20
```

Ele **não sabe** que existem outros nove pods.

Na próxima progressão desse problema entram conceitos mais avançados: **rate limiting distribuído, token bucket, circuit breaker, bulkhead, observabilidade com OpenTelemetry e métricas que deveriam controlar decisões de autoscaling**.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../arquitetura-e-ddd/02-di-lifetimes-e-concorrencia.md) · [Próxima](../concorrencia-e-runtime/04-memoria-gc-e-alocacoes-no-hot-path.md)
