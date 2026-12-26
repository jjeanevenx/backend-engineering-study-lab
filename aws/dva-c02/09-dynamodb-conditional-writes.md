## AWS Practice #9 — Developer Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/08-route-53-routing-policies.md) · [Próxima](../saa-c03/10-disaster-recovery-rto-and-rpo.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

Last session was Solutions Architect, so today switches to **AWS Certified Developer – Associate**.

**Focus:** DynamoDB conditional writes, optimistic concurrency, atomic updates, and consistency.

### Scenario 1 — Preventing concurrent updates

Two .NET workers read the same DynamoDB item:

```text
PK: CONTRATO#87421
Status: PENDENTE
Version: 7
```

Worker A changes it to `PROCESSADO`. At almost the same time, Worker B tries to change it to `CANCELADO`.

You need Worker B's stale update to **fail instead of silently overwriting Worker A**.

Which solution is best?

**A.** Strongly consistent `GetItem` before every update  
**B.** `UpdateItem` with a condition such as `Version = 7`  
**C.** SQS FIFO  
**D.** DynamoDB Streams

**Answer: B.**

This is **optimistic concurrency control**.

Worker A can perform conceptually:

```text
SET Status = PROCESSADO,
    Version = 8

CONDITION Version = 7
```

Then Worker B attempts:

```text
SET Status = CANCELADO,
    Version = 8

CONDITION Version = 7
```

but the stored version is now `8`, so DynamoDB rejects the operation with a conditional-check failure.

The key insight is that a strongly consistent read alone doesn't make the subsequent write atomic:

```text
Read Version=7
        ↓
another process writes Version=8
        ↓
your write executes
```

The condition must be evaluated **as part of the write**.

In .NET, the core idea looks like:

```csharp
var request = new UpdateItemRequest
{
    TableName = "Contracts",
    Key = key,

    UpdateExpression =
        "SET #status = :status, #version = #version + :one",

    ConditionExpression =
        "#version = :expectedVersion"
};
```

This pattern is highly relevant to financial workflows where multiple consumers may race to update the same contract.

---

### Scenario 2 — Creating an idempotency record

An SQS message contains:

```text
EventId = REPASSE#987654
```

Before processing the financial operation, you want exactly one consumer to successfully create an idempotency marker.

Which DynamoDB operation is appropriate?

**A.** `PutItem` with `attribute_not_exists(PK)`  
**B.** `GetItem` followed by unconditional `PutItem`  
**C.** Eventually consistent `Scan`  
**D.** `BatchGetItem`

**Answer: A.**

Conceptually:

```text
Consumer A ─┐
            ├─ PutItem
Consumer B ─┘
               │
       attribute_not_exists(PK)
            /        \
           /          \
          ↓            ↓
      A succeeds    B fails
```

This is much safer than:

```text
GetItem
 ↓
doesn't exist
 ↓
PutItem
```

because two consumers could both perform the read before either writes.

That's the classic:

**check-then-act race condition**.

For your .NET worker:

```text
SQS message
    ↓
conditional PutItem
    ↓
┌───────────────┐
│ success?      │
└───────┬───────┘
    yes │ no
        │
process │ already claimed/processed
```

Conditional writes are therefore useful not only for concurrency control but also for **idempotency**.

---

### Scenario 3 — Counter race condition

You store:

```text
PK: COMPETENCIA#202610
ProcessedItems: 148
```

Twenty Lambda executions simultaneously need to increment `ProcessedItems`.

A developer implements:

```csharp
var current = await ReadAsync();

current.ProcessedItems++;

await SaveAsync(current);
```

What's the problem?

This creates a **read-modify-write race**.

Several executions can read:

```text
ProcessedItems = 148
```

and independently write:

```text
149
```

You processed multiple items but counted only one.

Use an atomic update instead:

```text
SET ProcessedItems = ProcessedItems + :increment
```

Conceptually:

```text
148
 ↓ +1
149
 ↓ +1
150
 ↓ +1
151
```

DynamoDB performs the update atomically on that item.

For counters where the attribute might not exist yet, you'll also encounter patterns using `if_not_exists`.

---

### Scenario 4 — Read consistency

Your service writes:

```text
Status = APROVADO
```

and immediately reads the item.

The business requirement says:

> The next read must observe the latest successful write.

Which read type addresses that requirement for supported DynamoDB operations?

**Strongly consistent read.**

The distinction is:

```text
Eventually consistent
→ may temporarily return stale data
→ lower read-capacity cost

Strongly consistent
→ returns the latest successful write
→ higher read-capacity cost
```

But here's the exam trap:

**Don't use strong consistency as a substitute for conditional writes.**

These solve different problems:

```text
Strong consistency
→ "What version of the data do I read?"

Conditional write
→ "May this mutation occur given the current state?"
```

For concurrent financial processing, the second question is often more important.

---

### .NET/AWS checkpoint

Imagine your reconciliation architecture:

```text
SQS
 ↓
.NET BackgroundService
 ↓
DynamoDB
```

Two pods receive work affecting the same contract.

A robust design could combine:

```text
MessageId
   ↓
conditional idempotency record
   ↓
business processing
   ↓
conditional state transition
   ↓
acknowledge SQS message
```

For example, don't merely execute:

```text
PENDENTE → PROCESSADO
```

Instead express the business invariant:

```text
Change to PROCESSADO
ONLY IF
Status = PENDENTE
```

That shift is important.

DynamoDB condition expressions allow your **data mutation and concurrency assumption to be evaluated atomically**, rather than implementing the assumption only in application code.

Remember this mapping for the exam:

```text
Prevent duplicate creation
→ attribute_not_exists(...)

Prevent stale overwrite
→ conditional write / version attribute

Concurrent increment
→ atomic UpdateItem

Need latest successful read
→ strongly consistent read

Need lower-cost reads and stale data is acceptable
→ eventually consistent read
```

**Next topic to review: DynamoDB transactions — TransactWriteItems, all-or-nothing multi-item operations, condition checks, and when transactions are preferable to individual conditional writes.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/08-route-53-routing-policies.md) · [Próxima](../saa-c03/10-disaster-recovery-rto-and-rpo.md)
