# AWS Practice #22 — Solutions Architect Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/21-step-functions-standard-vs-express.md) · [Próxima](../dva-c03/23-dynamodb-optimistic-locking-and-transactional-idempotency.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

(SAA-C03)  8–10 minutes Intermediate–Advanced

**Focus:** AWS Step Functions vs Amazon SQS vs EventBridge — orchestration, choreography, and reliable financial microservices.

Previous session: Developer Associate — Step Functions Standard/Express Workflows.

**Learning objective:** Select the right integration pattern for distributed .NET services, considering workflow dependencies, resilience, and operational complexity.

## 1. Architecture comparison

Orchestration — centralized workflow

---

Choreography — event-driven reactions

| Service | Best suited for |
|--------|--------|
| Step Functions | Coordinating dependent steps, timeouts, retries, and compensations |
| EventBridge | Routing business events to loosely coupled consumers |
| SQS | Buffering work, controlling processing rates, and isolating failures |

These services are complementary, not mutually exclusive.

## 2. Scenario-based practice

## 3. Practical .NET/C# exercise

Your reconciliation worker consumes SQS messages and updates Aurora MySQL.

```csharp
public async Task ProcessAsync(
    ReconciliationCommand command,
    CancellationToken ct)
{
    await repository.UpdateBalanceAsync(
        command.ContractId,
        command.Amount,
        ct);

    await eventPublisher.PublishAsync(
        new ReconciliationCompleted(
            command.EventId,
            command.ContractId),
        ct);
}
```

**Identify the architectural failure:** The database update can commit successfully while event publishing fails.

This creates an inconsistent state: the reconciliation succeeded, but downstream consumers never learn about it.

**Recommended design:** Transactional outbox.

```text
.NET Worker
    │
    ▼
Aurora Transaction
    ├── Update financial balance
    └── Insert outbox event
    │
    ▼
Commit
    │
    ▼
Outbox Publisher
    │
    ▼
EventBridge
    │
    ├── SQS → Audit
    ├── SQS → Analytics
    └── SQS → Notifications
```

The database mutation and outbox record commit atomically. A separate publisher retries event delivery.

For production, add a unique `EventId`, idempotent consumers, bounded retries, DLQs, and monitoring. A crash after publishing but before marking the outbox event as delivered can still produce duplicate events.

## 4. Certification checkpoint

| Requirement | Preferred architecture |
|--------|--------|
| Sequential dependent steps | Step Functions |
| Explicit saga compensation | Step Functions + application logic |
| Independent business-event consumers | EventBridge |
| Durable work buffering | SQS |
| Protect Aurora from bursts | SQS + bounded concurrency |
| Atomic database change and event intent | Transactional outbox |
| Avoid duplicate financial effects | Durable idempotency |

**Exam trap:** Step Functions does not provide distributed ACID transactions across independent services. A saga uses compensating business operations, which may not perfectly reverse external side effects.

Official references: [AWS Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html), [Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html), and [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html).

### Next topic to review

**AWS Certified Developer – Associate: DynamoDB conditional writes, optimistic locking, and transactional idempotency for concurrent .NET financial operations.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/21-step-functions-standard-vs-express.md) · [Próxima](../dva-c03/23-dynamodb-optimistic-locking-and-transactional-idempotency.md)
