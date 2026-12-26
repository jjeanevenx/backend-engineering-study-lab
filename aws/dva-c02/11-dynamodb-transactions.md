# AWS Practice #11 — Developer Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/10-disaster-recovery-rto-and-rpo.md) · [Próxima](../saa-c03/12-aurora-global-database.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Certification:** AWS Certified Developer – Associate (DVA-C02)  
**Level:** Intermediate → Advanced  
**Duration:** 8 minutes  
**Focus:** DynamoDB transactions, ACID guarantees, idempotency, and concurrent writes.

The previous session covered Solutions Architect Associate. Today we return to Developer Associate.

**Learning objective:** Understand when to use `TransactWriteItems` instead of individual DynamoDB operations in financial-processing applications.

## Scenario 1 — Atomic financial processing

You are developing a .NET worker that processes loan repayments from Amazon SQS.

Each message requires two changes in Amazon DynamoDB:

1. Update the contract status to `PROCESSED`.
2. Create a financial movement record.

**Business requirement:** Both operations must succeed, or neither should be committed.

Which approach is correct?

**A.** Execute two independent `UpdateItem`/`PutItem` calls.  
**B.** Use `BatchWriteItem`.  
**C.** Use `TransactWriteItems`.  
**D.** Use DynamoDB Streams to coordinate the updates.

### Correct answer: C

`TransactWriteItems` provides atomic, all-or-nothing changes across multiple items.

```text
SQS Message
     │
     ▼
.NET Worker
     │
     ▼
TransactWriteItems
     │
     ├── Update Contract
     │
     └── Insert Movement
              │
       ┌──────┴──────┐
       ▼             ▼
   Both commit    Both fail
```

**Why the others are incorrect:** Independent writes can leave partial business state. `BatchWriteItem` is not transactional and does not support conditional updates. DynamoDB Streams provides change-data capture, not atomic coordination of the original writes.

A transaction can contain up to **100 actions**, targeting distinct items, with an aggregate item-size limit of **4 MB**. 

---

## Scenario 2 — Transaction validation

Consider the following transaction:

```text
TransactWriteItems
    │
    ├── ConditionCheck
    │      PK = CONTRACT#123
    │      Status = PENDING
    │
    └── Update
           PK = CONTRACT#123
           SET Status = PROCESSED
```

Will this transaction succeed?

**A.** Yes, because DynamoDB guarantees ACID transactions.  
**B.** Yes, if the condition evaluates to true.  
**C.** No, because two actions target the same item.  
**D.** No, because conditional expressions aren't supported in transactions.

### Correct answer: C

DynamoDB does not allow two actions in the same `TransactWriteItems` request to target the same item.

**Correct approach:** Place the condition directly inside the `Update` action.

```csharp
var update = new Update
{
    TableName = "Contracts",
    Key = new Dictionary<string, AttributeValue>
    {
        ["PK"] = new() { S = "CONTRACT#123" }
    },
    UpdateExpression = "SET #status = :processed",
    ConditionExpression = "#status = :pending",
    ExpressionAttributeNames = new()
    {
        ["#status"] = "Status"
    },
    ExpressionAttributeValues = new()
    {
        [":processed"] = new() { S = "PROCESSED" },
        [":pending"] = new() { S = "PENDING" }
    }
};
```

This operation changes the status only when the current value is `PENDING`.

**Exam insight:** Conditional expressions can be attached directly to transactional `Put`, `Update`, and `Delete` actions. 

---

## Scenario 3 — Idempotency and retries

Your .NET worker successfully executes a transaction, but the network connection fails before the application receives the response.

The worker retries the transaction.

What is the safest approach?

**A.** Assume the first transaction failed.  
**B.** Retry indefinitely with no additional controls.  
**C.** Use `ClientRequestToken` and durable business-level idempotency.  
**D.** Disable retries.

### Correct answer: C

`ClientRequestToken` makes identical `TransactWriteItems` requests idempotent within a **10-minute window**.

However, it does not replace durable business-level idempotency.

Consider:

```text
EventId = REPASSE#987654

First execution
    │
    ├── Update contract
    ├── Create movement
    └── Create idempotency record
             │
          COMMIT
             │
       Network timeout
             │
          SQS retry
             │
     Idempotency record exists
             │
     Do not process again
```

For robust financial processing, include a conditional creation of the idempotency record in the same transaction as the business updates.

This ensures the marker and financial changes commit atomically.

**Important:** Retrying with the same client token but different transaction parameters during its validity window produces `IdempotentParameterMismatch`. 

---

## Practical challenge — .NET/C#

You have the following transaction:

```csharp
var request = new TransactWriteItemsRequest
{
    ClientRequestToken = eventId,
    TransactItems =
    [
        new TransactWriteItem
        {
            Put = new Put
            {
                TableName = "ProcessedEvents",
                Item = eventItem,
                ConditionExpression =
                    "attribute_not_exists(PK)"
            }
        },
        new TransactWriteItem
        {
            Update = new Update
            {
                TableName = "Contracts",
                Key = contractKey,
                UpdateExpression =
                    "SET #status = :processed",
                ConditionExpression =
                    "#status = :pending",
                ExpressionAttributeNames = new()
                {
                    ["#status"] = "Status"
                },
                ExpressionAttributeValues = new()
                {
                    [":processed"] = new() { S = "PROCESSED" },
                    [":pending"] = new() { S = "PENDING" }
                }
            }
        }
    ]
};

await dynamoDb.TransactWriteItemsAsync(request);
```

Assume `eventId` is a valid client token and the two operations target different items.

**Your challenge:** What happens if two EKS workers process the same event simultaneously?

Think about it before reading the answer.

### Expected behavior

At most one transaction can successfully create the idempotency record with that primary key.

The other transaction cannot commit the duplicate record and business update. It may encounter a conditional-check failure or a transaction conflict, depending on timing.

In production, distinguish business-condition failures from transient transaction conflicts. Retry transient failures with bounded exponential backoff and jitter; do not blindly retry a permanent business-condition failure.

This is particularly relevant to financial reconciliation, where duplicate message delivery must not result in duplicate financial movements.

---

## Certification checkpoint

| Requirement | Correct mechanism |
|---|---|
| Atomically modify multiple items | `TransactWriteItems` |
| Atomically read multiple items | `TransactGetItems` |
| Prevent duplicate record creation | `attribute_not_exists(PK)` |
| Prevent invalid state transitions | Conditional `Update` |
| Make short-term identical transaction retries idempotent | `ClientRequestToken` |
| Prevent duplicate business effects across delayed retries | Durable idempotency record |
| Handle transient transaction conflicts | Bounded retry with backoff |

**Remember:** ACID transactions guarantee atomic changes within their supported scope. They do not automatically make an entire SQS-to-database workflow exactly-once.

Official reference: [AWS DynamoDB Transactions documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html).

### Next topic to review

**AWS Certified Solutions Architect – Associate: Amazon Aurora Global Database — cross-Region replication, replication lag, managed failover, and disaster recovery for financial applications.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/10-disaster-recovery-rto-and-rpo.md) · [Próxima](../saa-c03/12-aurora-global-database.md)
