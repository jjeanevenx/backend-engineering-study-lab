# AWS Practice #17 — Developer Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/16-vpc-endpoints-and-privatelink.md) · [Próxima](../saa-c03/18-sqs-vs-kinesis-vs-msk.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Certification:** AWS Certified Developer – Associate (DVA-C02)  
**Level:** Intermediate → Advanced  
**Duration:** 8–10 minutes  
**Focus:** AWS Lambda + Amazon SQS integration, visibility timeout, batch failures, DLQ, and concurrency.

Previous session: Solutions Architect — VPC Endpoints and private EKS networking.

**Today's objective:** Design reliable, scalable, and idempotent SQS consumers using .NET/C#.

## 1. Scenario — Visibility timeout

Your financial application processes loan repayments:

```text
Amazon SQS
    │
    ▼
AWS Lambda (.NET 8)
    │
    ▼
Aurora MySQL
```

Configuration:

| Parameter | Value |
|---|---|
| Lambda timeout | 60 seconds |
| SQS visibility timeout | 60 seconds |
| Batch size | 10 messages |
| Processing time | 40–55 seconds |

Occasionally, the same message is processed more than once.

**Question 1:** What is the best configuration change?

**A.** Reduce Lambda timeout to 30 seconds.  
**B.** Increase SQS visibility timeout to at least 360 seconds.  
**C.** Increase batch size to 100 messages.  
**D.** Disable Lambda retries.

### Answer: B

AWS recommends configuring the queue visibility timeout to at least **six times the Lambda timeout**, plus any configured batching window.

For this scenario:

```text
60 seconds × 6 = 360 seconds
```

The additional time accommodates throttling and retry behavior.

The visibility timeout hides messages temporarily; it does not delete them.

```text
Message received
      ↓
Message becomes invisible
      ↓
Lambda processes message
      ↓
Successful invocation
      ↓
Lambda deletes message
```

If processing fails, the message becomes available again after its visibility timeout.

**Common mistake:** Assuming that a longer visibility timeout guarantees exactly-once processing. It does not. SQS integrations use at-least-once delivery semantics.



---

## 2. Scenario — Partial batch failures

Your Lambda receives five SQS messages:

```text
Batch:
M1 → Success
M2 → Success
M3 → Failure
M4 → Success
M5 → Success
```

The function throws an exception after processing M5.

By default, what happens?

**A.** Only M3 is retried.  
**B.** All five messages become eligible for retry.  
**C.** Lambda automatically sends M3 to a DLQ.  
**D.** All messages are permanently deleted.

### Answer: B

By default, an invocation failure causes the entire batch to become eligible for redelivery.

This can result in M1, M2, M4, and M5 being processed again.

**Better solution:** Enable `ReportBatchItemFailures`.

Your Lambda can then report only the failed message IDs.

### Practical .NET implementation

```csharp
using Amazon.Lambda.SQSEvents;

public async Task<SQSBatchResponse> Handler(
    SQSEvent sqsEvent)
{
    var failures =
        new List<SQSBatchResponse.BatchItemFailure>();

    foreach (var message in sqsEvent.Records)
    {
        try
        {
            await ProcessMessageAsync(message);
        }
        catch (Exception)
        {
            failures.Add(
                new SQSBatchResponse.BatchItemFailure(
                    message.MessageId));
        }
    }

    return new SQSBatchResponse(failures);
}
```

This example assumes a **standard SQS queue** and independent messages.

For FIFO queues, stop processing after the first failure and report that message plus all unprocessed messages as failures to preserve ordering.

Also remember that returning partial failures requires enabling `ReportBatchItemFailures` on the event source mapping.

---

## 3. Scenario — Protecting Aurora from excessive concurrency

Your architecture is:

```text
SQS
 │
 ▼
Lambda (.NET)
 │
 ▼
RDS Proxy
 │
 ▼
Aurora MySQL
```

During peak processing:

- SQS receives 100,000 messages.
- Lambda scales rapidly.
- Aurora CPU reaches 95%.
- Database transaction latency increases.

**Question 3:** Which configuration best protects Aurora?

**A.** Increase Lambda concurrency without limits.  
**B.** Configure maximum concurrency on the SQS event source mapping.  
**C.** Increase the visibility timeout to 12 hours.  
**D.** Disable RDS Proxy.

### Answer: B

Maximum concurrency limits how many simultaneous Lambda invocations a particular SQS event source mapping can initiate.

Example:

```text
           SQS
            │
            ▼
      Event Source Mapping
            │
     Max Concurrency = 20
            │
            ▼
        20 Lambdas
            │
            ▼
         RDS Proxy
            │
            ▼
          Aurora
```

This provides backpressure by limiting consumption concurrency.

**Important distinction:**

| Configuration | Responsibility |
|---|---|
| Reserved concurrency | Limits and reserves concurrency for a Lambda function |
| Event source maximum concurrency | Limits concurrent invocations from a particular SQS mapping |
| Batch size | Controls maximum messages per invocation |
| Visibility timeout | Controls how long received messages remain hidden |

When using both reserved concurrency and event source maximum concurrency, ensure the function has sufficient reserved concurrency to accommodate its configured mappings.



---

## 4. Architecture challenge — Financial idempotency

Consider the following execution:

```text
SQS Message: REPASSE#98765
          │
          ▼
       Lambda
          │
          ▼
    Aurora Transaction
          │
          ▼
     COMMIT SUCCESS
          │
          ▼
   Lambda times out
          │
          ▼
    SQS redelivery
```

**Question:** How do you prevent the financial movement from being recorded twice?

### Expected solution

Use durable, business-level idempotency.

For example, create a table with a unique event identifier:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL
);
```

Within the same Aurora transaction:

1. Attempt to insert the unique `event_id`.
2. If it already exists, skip the financial mutation.
3. Otherwise, apply the financial operation.
4. Commit the event marker and financial mutation atomically.

A database uniqueness constraint protects against concurrent attempts to process the same event.

**Critical principle:** Successful database commits and successful SQS acknowledgements are separate operations. Your architecture must tolerate failure between them.

---

## 5. Certification checkpoint

| Requirement | Recommended mechanism |
|---|---|
| Allow sufficient processing and retry time | Visibility timeout |
| Avoid retrying successful records in a failed batch | `ReportBatchItemFailures` |
| Isolate repeatedly failing messages | SQS dead-letter queue |
| Protect downstream databases | Event source maximum concurrency |
| Control records processed per invocation | Batch size |
| Prevent duplicate financial effects | Durable idempotency |
| Preserve FIFO processing order after failure | Stop processing and report failed/unprocessed records |

**Exam trap:** For SQS-triggered Lambda functions, configure the DLQ through the **SQS source queue's redrive policy**, rather than relying on the Lambda asynchronous-invocation DLQ. AWS recommends setting `maxReceiveCount` to at least five as a starting point. 

Official references: AWS Lambda SQS configuration and SQS event source mapping parameters.

### Next topic to review

**AWS Certified Solutions Architect – Associate: Amazon SQS vs Amazon Kinesis Data Streams vs Amazon MSK — selecting the right messaging architecture for high-throughput financial systems.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/16-vpc-endpoints-and-privatelink.md) · [Próxima](../saa-c03/18-sqs-vs-kinesis-vs-msk.md)
