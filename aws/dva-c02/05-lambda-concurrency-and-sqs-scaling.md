## AWS Practice #5 — Developer Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/04-vpc-networking-and-endpoints.md) · [Próxima](../saa-c03/06-security-groups-and-nacls.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

The previous session was Solutions Architect, so today switches to **Developer Associate**.

**Focus:** AWS Lambda concurrency, throttling, and SQS event-source scaling.

### Scenario 1 — Protecting a downstream database

A Lambda consumes SQS messages and writes to Aurora MySQL. During traffic spikes, Lambda scales aggressively and Aurora starts exhausting database connections.

Which configuration most directly limits how many Lambda executions can run concurrently?

**A.** Provisioned concurrency  
**B.** Reserved concurrency  
**C.** Increase SQS visibility timeout  
**D.** Increase Lambda memory

**Answer: B — Reserved concurrency.**

Reserved concurrency can put an upper bound on concurrent executions for the function:

```text
SQS backlog
    ↓
 Lambda
 max concurrency
    ↓
  Aurora
```

This is an important architectural principle: **the fastest component should not be allowed to overwhelm the slowest component**.

In a .NET financial-processing system, blindly maximizing Lambda concurrency can simply move the bottleneck from SQS to Aurora, an external API, or another constrained dependency.

---

### Scenario 2 — Reserved vs provisioned concurrency

A synchronous Lambda-backed API has strict latency requirements. Traffic is predictable every weekday morning, but users see latency spikes when new Lambda execution environments initialize.

What should you consider?

**Answer: Provisioned concurrency.**

Don't confuse the two:

```text
Reserved concurrency
→ controls/reserves concurrency capacity
→ can cap scaling
→ useful for isolation and protecting dependencies

Provisioned concurrency
→ pre-initializes execution environments
→ reduces cold-start latency
```

For an asynchronous SQS worker, paying for provisioned concurrency is often less compelling because queue processing generally tolerates some startup latency.

For a latency-sensitive API:

```text
Client
  ↓
API Gateway
  ↓
Lambda
  ↑
pre-initialized environments
```

provisioned concurrency can make much more sense.

---

### Scenario 3 — SQS batch failure

Your Lambda receives ten SQS records:

```text
M1 ✓
M2 ✓
M3 ✓
M4 ✓
M5 ✗
M6 ✓
M7 ✓
M8 ✓
M9 ✓
M10 ✓
```

Without partial batch failure handling, what undesirable behavior can occur?

**Successful messages can be delivered again because the batch invocation failed.**

For an SQS-triggered Lambda, use partial batch responses when appropriate so the function reports only failed records.

Conceptually:

```json
{
  "batchItemFailures": [
    {
      "itemIdentifier": "M5"
    }
  ]
}
```

Now AWS knows that `M5` needs another attempt rather than treating all ten records as failures.

But don't conclude:

> "Partial batch responses mean idempotency isn't necessary."

Consider:

```text
M4
 ↓
database update succeeds
 ↓
Lambda crashes before successful response
 ↓
message delivered again
```

Your business operation should still tolerate reprocessing.

For .NET, an idempotency key could be something like:

```text
REPASSE#Contrato123#202609#Event987
```

before applying the financial side effect.

---

### Scenario 4 — Diagnose the system

You have:

```text
SQS
 ↓
Lambda
 ↓
External API
```

The external API permits only **100 concurrent requests**.

Lambda is allowed to scale far beyond 100 concurrent executions.

During a spike you observe:

```text
SQS backlog ↑
Lambda concurrency ↑
HTTP 429 responses ↑
Retries ↑
SQS backlog ↑↑
```

A developer proposes increasing Lambda concurrency further.

Would that solve the underlying problem?

**No.**

You have a **backpressure problem**.

More Lambda concurrency could generate even more requests against an already saturated dependency.

A better design establishes a concurrency boundary:

```text
                 100 max
SQS → Lambda ─────────────→ External API
         │
         └─ excess work remains buffered in SQS
```

The queue is doing something valuable here: **decoupling arrival rate from processing rate**.

This directly relates to a .NET architecture using:

```text
API → SQS → BackgroundService → external API
```

Whether the consumer is Lambda or a .NET worker on EKS, you need to reason about:

**arrival rate → processing capacity → downstream capacity**.

If:

```text
arrival = 1,000 msg/s
consumer capacity = 500 msg/s
downstream capacity = 100 msg/s
```

scaling the consumer to 1,000 msg/s does not solve the system bottleneck. The sustainable throughput is constrained by the downstream dependency.

### Certification checkpoint

Keep these distinctions clear:

```text
Reserved concurrency
→ reserve/cap Lambda concurrency

Provisioned concurrency
→ pre-initialize environments
→ reduce cold-start latency

SQS batch size
→ messages supplied per batch

Partial batch response
→ retry only failed SQS records

Visibility timeout
→ how long an in-flight message stays hidden

DLQ
→ isolate repeatedly failing messages

Idempotency
→ prevent duplicate business effects
```

For Developer Associate questions, look beyond the AWS service name. Identify whether the scenario is testing **latency, concurrency, retry behavior, throughput, or downstream protection**. Those requirements usually reveal the intended configuration.

**Next topic to review: AWS Lambda execution environment reuse and .NET dependency initialization — cold starts, static/AWS SDK clients, connection reuse, and initialization outside the handler.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/04-vpc-networking-and-endpoints.md) · [Próxima](../saa-c03/06-security-groups-and-nacls.md)
