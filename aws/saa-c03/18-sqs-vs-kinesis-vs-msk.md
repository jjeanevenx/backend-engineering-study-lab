# AWS Practice #18 — Solutions Architect Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/17-lambda-sqs-batch-failures.md) · [Próxima](../dva-c02/19-eventbridge-routing-and-retries.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

(SAA-C03) Intermediate–Advanced  8 minutes

**Focus:** Amazon SQS vs Kinesis Data Streams vs Amazon MSK.

Previous session: Developer Associate — Lambda + SQS integration.

Today's objective is to select the right messaging architecture for high-throughput .NET financial systems, considering ordering, replay, scalability, and operational complexity.

## 1. Quick comparison

| Capability | SQS | Kinesis Data Streams | MSK |
|--------|--------|--------|--------|
| Primary model | Work queue | Event stream | Kafka event log |
| Ordering | Per FIFO message group | Per shard | Per partition |
| Independent consumers | Separate queues | Yes | Consumer groups |
| Replay | Limited queue redelivery | Yes, within retention | Yes, within retention |
| Retention | Up to 14 days | Up to 365 days | Configurable |
| Operational complexity | Low | Medium | Higher |

Sources: AWS documentation for [SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html), [Kinesis](https://docs.aws.amazon.com/streams/latest/dev/key-concepts.html), and [MSK](https://docs.aws.amazon.com/msk/latest/developerguide/what-is-msk.html). 

## 2. Test your knowledge

## 3. Practical .NET/AWS connection

For your financial reconciliation architecture, consider this design:

Fan-out architecture with independent processing queues

In this design, SNS FIFO distributes events to separate SQS FIFO queues. Each worker independently controls retries, concurrency, and DLQ behavior. For ordering per contract, configure `MessageGroupId` consistently across producers and subscriptions. 

Example C# publisher:

```csharp
var request = new SendMessageRequest
{
    QueueUrl = queueUrl,
    MessageBody = JsonSerializer.Serialize(movement),
    MessageGroupId = movement.ContractId,
    MessageDeduplicationId = movement.EventId
};

await sqs.SendMessageAsync(request, cancellationToken);
```

**Architecture decision:** For ordered, asynchronous loan reconciliation, SQS FIFO is usually sufficient. Choose Kinesis when independent stream consumption and historical replay are requirements. Choose MSK when Kafka compatibility, its ecosystem, and operational features justify the added complexity.

Regardless of the broker, use durable idempotency to protect financial mutations from duplicate processing. Kinesis consumers can also encounter duplicates during producer or consumer retries. 

## 4. Exam checkpoint

Remember these requirement signals:

- **Task processing + retries + DLQ:** SQS
- **Ordered tasks per business entity:** SQS FIFO
- **Streaming analytics + multiple independent consumers + replay:** Kinesis
- **Existing Kafka clients + Kafka Connect + consumer groups:** MSK

The key exam distinction is **work distribution versus persistent event streaming**.

### Next topic to review

**AWS Certified Developer – Associate: Amazon EventBridge — event buses, rules, filtering, schema evolution, retries, and integration with .NET microservices.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/17-lambda-sqs-batch-failures.md) · [Próxima](../dva-c02/19-eventbridge-routing-and-retries.md)
