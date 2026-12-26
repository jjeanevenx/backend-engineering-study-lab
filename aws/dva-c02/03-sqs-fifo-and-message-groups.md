## AWS Practice #3 — Developer Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/02-highly-available-net-api.md) · [Próxima](../saa-c03/04-vpc-networking-and-endpoints.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

The previous session focused on Solutions Architect, so this session switches to **AWS Certified Developer – Associate**.

**Focus: SQS FIFO — ordering, `MessageGroupId`, deduplication, and parallelism.**

### Scenario 1 — Ordering

A .NET service publishes events for loan contracts:

```text
ContractCreated
ContractApproved
ContractDisbursementRequested
ContractDisbursed
```

For the **same contract**, events must be processed in order. Different contracts should still be processed concurrently.

Which design is best?

**A.** Standard SQS queue + `CorrelationId`  
**B.** FIFO queue with the same `MessageGroupId` for every message  
**C.** FIFO queue with `MessageGroupId = ContractId`  
**D.** One FIFO queue per contract

**Answer: C.**

For example:

```text
MessageGroupId = CONTRACT#123

Created → Approved → Requested → Disbursed
```

and simultaneously:

```text
CONTRACT#123 → sequential
CONTRACT#456 → sequential
CONTRACT#789 → sequential

       groups processed concurrently
```

SQS FIFO preserves ordering **within a message group**, not globally across unrelated groups.

A common mistake is using:

```text
MessageGroupId = "CONTRACTS"
```

for everything. Ordering works, but you've unnecessarily serialized the entire workload.

In a .NET producer:

```csharp
await sqs.SendMessageAsync(new SendMessageRequest
{
    QueueUrl = queueUrl,
    MessageBody = json,
    MessageGroupId = $"CONTRACT#{contract.Id}",
    MessageDeduplicationId = eventId
});
```

This pattern maps particularly well to contract-oriented financial workflows.

---

### Scenario 2 — Correlation vs deduplication

Your application sends:

```text
CorrelationId = 8df...
MessageDeduplicationId = 27ab...
```

A developer proposes using `CorrelationId` as the deduplication ID for every event belonging to the same business operation.

Good idea?

**Usually no.**

They represent different concepts.

```text
CorrelationId
    ↓
connect related operations/messages
    ↓
observability and tracing


MessageDeduplicationId
    ↓
identify duplicate sends
    ↓
FIFO deduplication
```

Suppose one workflow legitimately generates:

```text
CorrelationId = ABC

Event 1 → ContractCreated
Event 2 → ContractApproved
Event 3 → ContractDisbursed
```

Those are three different messages. Reusing the same deduplication ID could cause legitimate messages to be treated as duplicates within the FIFO deduplication interval.

A cleaner model is:

```text
CorrelationId          = ABC
MessageGroupId         = CONTRACT#123
MessageDeduplicationId = EVENT#987
```

Each field solves a different distributed-systems problem.

---

### Scenario 3 — FIFO doesn't eliminate idempotency

A developer says:

> "We're using SQS FIFO, so the .NET consumer doesn't need idempotency anymore."

Is that safe?

**No.**

FIFO provides stronger ordering and deduplication semantics than Standard queues, but application-level idempotency is still valuable because failures can occur around side effects.

Consider:

```csharp
await repository.ApplyRepasseAsync(repasse);

// process crashes here

await sqs.DeleteMessageAsync(deleteRequest);
```

The database operation succeeded, but SQS wasn't successfully acknowledged.

Your consumer should be capable of receiving the message again without applying the financial effect twice.

A useful pattern is:

```text
Message received
      ↓
Idempotency key
      ↓
Already processed?
   /        \
 yes         no
 ↓            ↓
ack       transaction
              ↓
        record processed
              ↓
             ack
```

For financial systems, don't make correctness depend solely on messaging guarantees.

---

### Scenario 4 — Find the scalability problem

You process **500,000 contract events/day** using an SQS FIFO queue.

The producer assigns:

```text
MessageGroupId = "FINANCIAL_PROCESSING"
```

You add more EKS consumer pods, but throughput doesn't scale as expected.

What's wrong?

**The message-group design is restricting concurrency.**

All messages belong to one ordered stream.

```text
500,000 messages

        ↓

FINANCIAL_PROCESSING

        ↓

M1 → M2 → M3 → M4 → ...
```

Adding consumers doesn't magically parallelize messages that must respect the same group's ordering.

If ordering is actually required only per contract:

```text
Contract 001 → Group 001 ─┐
Contract 002 → Group 002 ─┤
Contract 003 → Group 003 ─┼→ parallel consumers
Contract 004 → Group 004 ─┤
Contract 005 → Group 005 ─┘
```

Now your partitioning strategy reflects the **business ordering boundary**.

This is similar conceptually to choosing a partition key in other distributed systems: a poor grouping key can become a concurrency bottleneck.

### Certification checkpoint

Map each requirement to the concept:

```text
"Duplicates are acceptable; massive throughput"
                → SQS Standard

"Ordering required per contract"
                → SQS FIFO + MessageGroupId=ContractId

"Trace several messages from one workflow"
                → CorrelationId

"Identify duplicate FIFO sends"
                → MessageDeduplicationId

"Prevent repeated business side effects"
                → Application idempotency
```

The key exam lesson is not simply **FIFO = ordered**. You should ask:

> **What is the smallest business boundary within which ordering must be guaranteed?**

For a .NET financial-processing worker, `ContractId`, `AccountId`, or another aggregate identifier is often a much better grouping boundary than one global constant.

**Next topic to review: AWS Lambda concurrency — reserved concurrency, provisioned concurrency, throttling, and SQS event-source scaling.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/02-highly-available-net-api.md) · [Próxima](../saa-c03/04-vpc-networking-and-endpoints.md)
