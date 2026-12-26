# AWS Practice #19 — Developer Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/18-sqs-vs-kinesis-vs-msk.md) · [Próxima](../saa-c03/20-cross-account-eventbridge.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

(DVA-C02)  8 minutes Intermediate–Advanced

**Focus:** Amazon EventBridge — event routing, filtering, retries, and reliable publishing.

Previous session: Solutions Architect Associate — SQS vs Kinesis vs MSK.

**Today's objective:** Design loosely coupled event-driven .NET microservices while preventing lost or duplicated financial events.

## 1. Architecture scenario

Your financial platform publishes a `RepasseConcluido` event. Three independent services need to react:

## 2. Practice questions

## 3. Practical .NET/C# challenge

Your API publishes repayment events:

```csharp
var response = await eventBridge.PutEventsAsync(
    new PutEventsRequest
    {
        Entries =
        [
            new PutEventsRequestEntry
            {
                EventBusName = "financial-events",
                Source = "financial.repasse",
                DetailType = "RepasseConcluido",
                Detail = JsonSerializer.Serialize(new
                {
                    EventId = movement.EventId,
                    ContractId = movement.ContractId,
                    SchemaVersion = 1,
                    AmountCents = movement.AmountCents,
                    Status = "COMPLETED"
                })
            }
        ]
    },
    cancellationToken);
```

**Spot the issue:** The code doesn't inspect `response.FailedEntryCount` or individual results.

Even when the API call succeeds at the HTTP level, an event can fail ingestion. In production, inspect the results, retry only eligible failed entries, and use a durable outbox when database commits and event publishing must remain reliable across process crashes.

A matching EventBridge rule could use:

```json
{
  "source": ["financial.repasse"],
  "detail-type": ["RepasseConcluido"],
  "detail": {
    "Status": ["COMPLETED"],
    "AmountCents": [
      { "numeric": [">", 1000000] }
    ]
  }
}
```

This matches completed repayments strictly above R$10,000, assuming amounts are represented in integer cents.

For schema evolution, use additive optional fields for backward-compatible changes, include a schema version, and introduce a new event type or version when the contract changes incompatibly.

## 4. Certification checkpoint

| Requirement | AWS mechanism |
|--------|--------|
| Route events to different consumers | EventBridge rules |
| Filter by business attributes | Event patterns |
| Detect partial publish failures | `FailedEntryCount` |
| Recover undelivered target events | Target-level SQS DLQ |
| Preserve database-to-event reliability | Transactional outbox |
| Prevent duplicate financial effects | Consumer idempotency |

**Exam trap:** EventBridge is an event router, not a strict ordered work queue. If processing must remain sequential per contract, use an appropriately designed SQS FIFO consumer.

Official references: [PutEvents and partial failures](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-putevents.html), [Retry policies](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-retry-policy.html), and [EventBridge dead-letter queues](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html). 

### Next topic to review

**AWS Certified Solutions Architect – Associate: Multi-account event-driven architecture — EventBridge cross-account routing, IAM resource policies, and secure event distribution between AWS accounts.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/18-sqs-vs-kinesis-vs-msk.md) · [Próxima](../saa-c03/20-cross-account-eventbridge.md)
