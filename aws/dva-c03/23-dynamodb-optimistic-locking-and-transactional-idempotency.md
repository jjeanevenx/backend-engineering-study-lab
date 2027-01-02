# AWS Practice #23 — Developer Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/22-step-functions-vs-sqs-vs-eventbridge.md)

> Text archive of the January 2, 2027 practice. All recovered prose and code are preserved, with a generic fictional financial example; interactive cards are not reproduced where unavailable. Code is illustrative and was not compiled or executed for this publication.

(DVA-C03)  8–10 minutes Intermediate–Advanced

**Focus:** DynamoDB conditional writes, optimistic locking, transactions, and idempotency.

**Previous session:** Solutions Architect Associate — orchestration vs choreography.

**Certification update:** AWS officially introduced DVA-C03 on December 1, 2026, replacing DVA-C02. Today's session follows the updated exam guide, particularly Domain 1, Task 1.3 — using data stores during application development. SAA-C03 remains current.

## 1. Understand the concurrency problem

> The original visual illustration is unavailable in this text archive.

Imagine two .NET workers processing financial movements against the same contract simultaneously.

Optimistic locking prevents stale writes from overwriting concurrent changes.

Without concurrency control, Worker B could overwrite Worker A's update, resulting in an incorrect balance of R$700 instead of R$500. This is known as the **lost update problem**.

## 2. Scenario-based practice

Select your answers before revealing the explanations. These are original educational questions, not actual certification exam questions.

> **Archive limitation:** The interactive quiz questions and answers are not available in the recovered text, so they are not reproduced here. The original knowledge checkpoint in section 4 and the practical exercise in section 3 remain available.

## 3. Practical .NET/C# exercise

Implement optimistic locking using the AWS SDK for .NET.

```csharp
var request = new UpdateItemRequest
{
    TableName = "Contracts",

    Key = new()
    {
        ["ContractId"] = new() { S = contractId }
    },

    UpdateExpression =
        "SET Balance = :balance, #v = #v + :one",

    ConditionExpression =
        "#v = :expectedVersion",

    ExpressionAttributeNames = new()
    {
        ["#v"] = "Version"
    },

    ExpressionAttributeValues = new()
    {
        [":balance"] = new() { N = "80000" },
        [":expectedVersion"] = new() { N = "5" },
        [":one"] = new() { N = "1" }
    }
};

try
{
    await dynamoDb.UpdateItemAsync(request, ct);
}
catch (ConditionalCheckFailedException)
{
    // Reload the item.
    // Revalidate business rules.
    // Recalculate the balance.
    // Retry with bounded attempts.
}
```

This illustrative example represents monetary amounts in integer cents and assumes the contract and version attribute already exist.

### Engineering challenge

Why shouldn't you simply retry the same request after a `ConditionalCheckFailedException`?

Because the expected version is stale. Retrying without reloading the item and recalculating the balance will either fail again or, if you remove the condition, risk overwriting valid financial changes.

For hypothetical SQS-based financial reconciliation workloads, combine optimistic locking with durable transactional idempotency.

Both database operations succeed together or neither succeeds.

If the worker crashes after the transaction commits but before deleting the SQS message, the durable event marker prevents the financial mutation from being applied again.

## 4. Certification checkpoint

| Requirement | Recommended mechanism |
|--------|--------|
| Prevent stale updates | Optimistic locking |
| Insert only if an item doesn't exist | `attribute_not_exists()` |
| Atomically modify multiple items | `TransactWriteItems` |
| Safely retry an identical transaction within 10 minutes | `ClientRequestToken` |
| Prevent long-term duplicate processing | Durable idempotency record |
| Read the latest committed item | Strongly consistent read |
| Perform a simple atomic increment | `UpdateItem` with an atomic counter |

**Exam trap:** Atomic counters prevent lost increments caused by concurrent writes, but they are not inherently idempotent. Retrying an increment after an ambiguous timeout can apply it twice.

## 5. Updated DVA-C03 exam coverage

Official scored domain weights. Today's practice focuses on Domain 1.

> The original interactive weights visualization is unavailable in this text archive; see the official exam guide below.

The updated certification also includes AI-assisted development, automated code review, AI-assisted testing, and secure integration with managed AI services. These competencies will be incorporated into subsequent Developer Associate sessions.

**Official study material:**

- [DVA-C03 official exam guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/)
- [DynamoDB conditional expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)
- [DynamoDB transaction APIs](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)

### Next topic to review

**AWS Practice #24 — Solutions Architect Associate (SAA-C03): DynamoDB partition design, hot partitions, adaptive capacity, and on-demand vs provisioned capacity for high-throughput financial workloads.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/22-step-functions-vs-sqs-vs-eventbridge.md)
