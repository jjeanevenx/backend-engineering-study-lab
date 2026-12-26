# AWS Practice #15 — Developer Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/14-rds-proxy-and-failover.md) · [Próxima](../saa-c03/16-vpc-endpoints-and-privatelink.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Certification:** AWS Certified Developer – Associate (DVA-C02)  
**Level:** Intermediate → Advanced  
**Duration:** 7–10 minutes  
**Focus:** Amazon SQS FIFO, message ordering, deduplication, throughput, and idempotency.

Previous session: Solutions Architect — RDS Proxy and Aurora scalability.

**Today's objective:** Design reliable, ordered message processing for distributed .NET financial applications.

## 1. Scenario — Ordering financial transactions

Your application processes loan repayments using:

```text
.NET API → SQS FIFO → .NET Worker (EKS) → Aurora
```

Three messages arrive:

| Message | Contract | Operation |
|---|---|---|
| M1 | 123 | Register repayment |
| M2 | 123 | Calculate balance |
| M3 | 456 | Register repayment |

Requirements: M1 must finish before M2, but M3 should process independently.

**Which MessageGroupId strategy is best?**

**A.** Use the same group for every message.  
**B.** Use a unique group for every message.  
**C.** Use the contract ID as MessageGroupId.  
**D.** Use the current timestamp.

### Correct answer: C

```text
SQS FIFO
   │
   ├── CONTRACT#123
   │      M1 → M2
   │
   └── CONTRACT#456
          M3
```

Amazon SQS FIFO preserves ordering within each message group while allowing independent groups to process concurrently.

**Why the others are wrong:** A unnecessarily serializes the entire workload. B and D do not preserve ordering between related transactions.

**Exam insight:** Message grouping defines both the ordering boundary and an important concurrency boundary. 

---

## 2. Scenario — Message deduplication

Your API publishes:

```text
MessageDeduplicationId = REPASSE#987654
```

The first publication succeeds, but the API experiences a network timeout and retries 30 seconds later using the same deduplication ID.

What happens?

**A.** Both messages are delivered.  
**B.** SQS recognizes the duplicate and suppresses its delivery.  
**C.** SQS automatically sends the duplicate to a DLQ.  
**D.** SQS throws an exception for every duplicate.

### Correct answer: B

SQS FIFO uses a **five-minute deduplication interval**.

```text
10:00:00 → Send Event#123 → Accepted
10:00:30 → Send Event#123 → Duplicate suppressed
10:06:00 → Send Event#123 → Can be accepted again
```

The important distinction:

**FIFO deduplication does not guarantee exactly-once execution of your business logic.**

A message can be redelivered if processing completes but its acknowledgement fails. Your consumer still needs durable idempotency.

Also remember that content-based deduplication hashes the message body, not message attributes. 

---

## 3. Scenario — FIFO throughput bottleneck

A .NET worker processes 50,000 financial movements per hour.

Every message uses:

```text
MessageGroupId = FINANCIAL_PROCESSING
```

You increase the number of EKS worker pods from 2 to 20, but processing throughput barely improves.

**What is the most likely explanation?**

**A.** FIFO queues cannot support multiple consumers.  
**B.** Every message belongs to the same ordered group.  
**C.** SQS requires Lambda instead of EKS.  
**D.** Increasing visibility timeout increases parallelism.

### Correct answer: B

A single message group becomes a serialization bottleneck.

A better design partitions work using a meaningful business identifier:

```text
SQS FIFO
   │
   ├── CONTRACT#100 → Worker A
   ├── CONTRACT#200 → Worker B
   ├── CONTRACT#300 → Worker C
   └── CONTRACT#400 → Worker D
```

Increasing the number of distinct groups improves opportunities for parallel processing.

For higher throughput, FIFO queues also support high-throughput mode, with deduplication scoped per message group and throughput limits configured per message group ID. 

---

## 4. Practical .NET/C# exercise

Consider this publisher:

```csharp
var request = new SendMessageRequest
{
    QueueUrl = queueUrl,
    MessageBody = JsonSerializer.Serialize(movement),

    MessageGroupId =
        $"CONTRACT#{movement.ContractId}",

    MessageDeduplicationId =
        movement.EventId
};

await sqsClient.SendMessageAsync(
    request,
    cancellationToken);
```

**Question:** What happens if two distinct financial events accidentally receive the same `EventId` within five minutes?

### Expected answer

SQS can suppress the second event as a duplicate, even though the business operations are different.

This is a serious correctness risk.

Your `MessageDeduplicationId` must identify a unique logical event, not merely the contract or customer.

For example:

```text
MessageGroupId:
CONTRACT#123

MessageDeduplicationId:
REPASSE#123#202610#EVENT987
```

The first determines **ordering**; the second determines **deduplication**.

For a .NET financial worker, combine these controls with a database uniqueness constraint or transactional idempotency record.

### Bonus concept — Partial batch failures

A Lambda processes FIFO messages in order:

```text
M1 ✓
M2 ✗
M3 Not processed
```

With `ReportBatchItemFailures` enabled, report M2 and M3 as failed or unprocessed. Do not process M3 after M2 fails.

This preserves ordering. 

---

## 5. Certification checkpoint

| Requirement | AWS mechanism |
|---|---|
| Preserve order per contract | `MessageGroupId` |
| Suppress duplicate sends | `MessageDeduplicationId` |
| Deduplication interval | 5 minutes |
| Increase FIFO parallelism | Multiple message groups |
| Increase supported FIFO throughput | High-throughput FIFO |
| Avoid duplicate financial effects | Durable application idempotency |
| Retry failed Lambda batch records | `ReportBatchItemFailures` |

**Key lesson:** FIFO guarantees ordering within message groups and provides send-side deduplication. It does not eliminate the need for idempotent consumers or careful transaction handling.

Official reference: Amazon SQS FIFO Developer Guide.

### Next topic to review

**AWS Certified Solutions Architect – Associate: VPC Endpoints — Gateway vs Interface Endpoints, PrivateLink, private access to S3/SQS/Secrets Manager, and secure networking for .NET applications on EKS.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/14-rds-proxy-and-failover.md) · [Próxima](../saa-c03/16-vpc-endpoints-and-privatelink.md)
