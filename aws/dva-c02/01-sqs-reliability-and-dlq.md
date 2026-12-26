## AWS Practice #1 — Developer Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Próxima](../saa-c03/02-highly-available-net-api.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Focus:** SQS reliability, visibility timeout, idempotency, and DLQ.

### Scenario 1

You have a `.NET BackgroundService` running on EKS consuming messages from an **SQS Standard Queue**. Processing normally takes 20 seconds, but occasionally takes 70 seconds. The queue has `VisibilityTimeout = 30s`.

You notice that the **same financial transaction is sometimes processed by two pods simultaneously**.

What is the best solution?

**A.** Change the queue to FIFO because Standard queues guarantee exactly-once delivery only when visibility timeout is configured correctly.  
**B.** Increase the visibility timeout above the expected processing duration **and** make the consumer idempotent.  
**C.** Configure `ReceiveMessageWaitTimeSeconds = 20`.  
**D.** Delete the message immediately after receiving it and process afterward.

**Answer: B.**

When a worker receives an SQS message, it becomes invisible only for the visibility-timeout period. If processing takes 70 seconds but visibility is only 30 seconds, the message can become visible again while the first pod is still processing it. Another pod can then receive it.

Increasing the timeout reduces this problem, but **does not eliminate duplicate delivery**. SQS Standard provides **at-least-once delivery**, so your business operation should still be idempotent.

In your typical .NET worker, think:

```text
SQS
 ↓
BackgroundService
 ↓
Check idempotency
 ↓
Execute business operation
 ↓
Persist result
 ↓
DeleteMessage
```

For a financial operation, you might persist something such as:

```text
OperationId = "REPASSE#123456#2026-09"
Status      = "PROCESSED"
```

A retry sees that the operation was already completed and doesn't apply the financial mutation twice.

---

### Scenario 2

Now imagine that malformed messages repeatedly cause your consumer to throw an exception.

The requirements are:

- retry transient failures;
- prevent poison messages from circulating indefinitely;
- retain failed messages for investigation.

Which architecture is most appropriate?

**A.** SQS → Lambda → SNS  
**B.** SQS → Consumer, with `maxReceiveCount` and a DLQ  
**C.** SQS → S3 lifecycle policy  
**D.** Increase `VisibilityTimeout` indefinitely

**Answer: B.**

Configure a **dead-letter queue (DLQ)** through a redrive policy.

For example:

```text
Main Queue
   │
   ├── attempt 1 → failure
   ├── attempt 2 → failure
   ├── attempt 3 → failure
   ├── attempt 4 → failure
   └── attempt 5 → failure
                     ↓
                    DLQ
```

This distinction matters:

**Visibility Timeout** controls *when an unacknowledged message becomes available again*.

**maxReceiveCount** controls *how many receives are allowed before SQS moves the message to the DLQ*.

**Long polling (`WaitTimeSeconds`)** controls *how long ReceiveMessage waits for messages* and primarily improves polling efficiency; it isn't a retry mechanism.

---

### Scenario 3 — Architecture judgment

Your .NET worker processes batches of **10 SQS messages**. Nine succeed, but one fails.

What should you generally avoid?

**A.** Recording which operations completed successfully.  
**B.** Making processing idempotent.  
**C.** Treating the whole batch as failed without considering already-completed side effects.  
**D.** Sending poison messages to a DLQ after repeated failures.

**Answer: C.**

This is a classic distributed-systems failure mode.

Suppose the batch contains:

```text
M1 ✓
M2 ✓
M3 ✓
...
M9 ✓
M10 ✗
```

If the entire batch is retried, `M1–M9` can execute again. Even if your infrastructure supports partial failure handling, **idempotency remains important** because failures can occur after a side effect but before acknowledgement.

For example:

```csharp
await repository.SaveAsync(transaction);

await sqs.DeleteMessageAsync(...);
```

Imagine the database write succeeds and the process crashes **before `DeleteMessage`**.

SQS eventually delivers the message again.

That's why the deeper certification concept isn't merely *"configure SQS correctly."* It's:

> **Design consumers assuming retries and duplicate delivery will happen.**

This directly applies to reconciliation, repasse, escrituração, payment processing, and other financial workflows where duplicate side effects can be significantly worse than duplicate messages.

### Quick mental model

Remember:

```text
Visibility Timeout → "How long is this message hidden?"

Long Polling       → "How long should I wait for a message?"

DLQ                → "Where do repeatedly failing messages go?"

Idempotency        → "What happens if I process it again?"
```

**Next topic to review:** **SQS FIFO — MessageGroupId, deduplication, ordering, and when FIFO is preferable to Standard queues.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Próxima](../saa-c03/02-highly-available-net-api.md)
