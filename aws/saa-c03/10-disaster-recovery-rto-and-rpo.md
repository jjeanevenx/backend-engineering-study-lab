# AWS Practice #10 — Solutions Architect Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/09-dynamodb-conditional-writes.md) · [Próxima](../dva-c02/11-dynamodb-transactions.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Certification:** AWS Certified Solutions Architect – Associate (SAA)  
**Difficulty:** Intermediate → Advanced  
**Duration:** 8–10 minutes  
**Focus:** Disaster Recovery, RTO, RPO, and Multi-Region Architecture

Previous session: Developer Associate — DynamoDB concurrency and conditional writes.

Today's objective is to understand how to choose the right disaster-recovery strategy based on **availability requirements, acceptable data loss, recovery time, and cost**.

## 1. Essential concepts: RTO vs RPO

Imagine a financial application running on EKS with Aurora MySQL.

At 10:00 AM, the primary AWS Region becomes unavailable.

**RTO — Recovery Time Objective**

The maximum acceptable time to restore the application.

Example:

```text
10:00 → Regional failure
10:05 → Application restored

RTO = 5 minutes
```

**RPO — Recovery Point Objective**

The maximum acceptable amount of data loss, expressed as time.

Example:

```text
09:58 → Last recoverable transaction
10:00 → Regional failure

RPO = 2 minutes
```

Remember:

- **RTO:** How long can the system remain unavailable?
- **RPO:** How much recent data can the business afford to lose?

These are recovery objectives, not guarantees. Actual recovery performance must be tested.

---

## 2. Scenario 1 — Choosing a DR strategy

Your company operates a financial API:

```text
Route 53
    ↓
ALB
    ↓
EKS (.NET API)
    ↓
Aurora MySQL
```

Requirements:

- RTO: 5 minutes
- RPO: 30 seconds
- A secondary Region must remain operational.
- Minimize costs compared with a fully active-active deployment.

Which strategy is most appropriate?

**A.** Backup and Restore  
**B.** Pilot Light  
**C.** Warm Standby  
**D.** Multi-Site Active/Active

### Correct answer: C — Warm Standby

With Warm Standby, a reduced-capacity but functional application runs continuously in another Region.

```text
             Route 53
                │
         Failover Routing
                │
       ┌────────┴────────┐
       ↓                 ↓
  PRIMARY REGION     DR REGION
       │                 │
    EKS: 12 pods      EKS: 2 pods
       │                 │
  Aurora Primary    Aurora Secondary
       │                 ↑
       └── Replication ──┘
```

During a disaster:

1. Detect the failure.
2. Promote or activate the secondary database as required.
3. Scale the standby EKS deployment.
4. Redirect application traffic.

**Why the others are wrong:**

A requires restoring infrastructure and data, generally taking longer.

B keeps essential infrastructure and data replication available, but application components may still need deployment or activation.

D could satisfy aggressive objectives but adds cost and architectural complexity beyond the stated requirements.

**Important:** Warm Standby does not automatically guarantee a five-minute RTO or 30-second RPO. Database replication lag, promotion time, scaling, and traffic switching must be validated. 

---

## 3. Scenario 2 — Cost optimization

A company runs an internal .NET reporting platform.

Requirements:

```text
RTO = 60 minutes
RPO = 15 minutes
```

The company wants to minimize infrastructure costs.

The DR Region maintains:

- continuously replicated business data;
- essential database infrastructure;
- infrastructure-as-code templates;
- no running application servers.

Which strategy best describes this architecture?

**A.** Warm Standby  
**B.** Pilot Light  
**C.** Multi-Site Active/Active  
**D.** Backup and Restore

### Correct answer: B — Pilot Light

Pilot Light maintains the critical foundation of the application without keeping the entire workload running.

```text
PRIMARY REGION          DR REGION

EKS (running)           EKS (not running)
     │                       │
Aurora Primary ─────→ Aurora Replica
     │                       │
Application              Infrastructure
running                  definitions
```

During recovery, application infrastructure is provisioned and started, and the database is made writable.

**Why not Backup and Restore?**

Because the DR Region already has continuously replicated data and essential infrastructure available.

**Why not Warm Standby?**

Because there is no fully functional application running in the secondary Region.

For your .NET applications, Pilot Light can be a reasonable compromise when recovery within tens of minutes is acceptable.

---

## 4. Scenario 3 — Active/Active consistency

A banking platform operates in two Regions.

Both Regions accept writes for the same financial accounts.

```text
             Global Traffic
                   │
           ┌───────┴───────┐
           ↓               ↓
       Region A         Region B
           │               │
        .NET API         .NET API
           │               │
        DynamoDB ←────→ DynamoDB
```

The application uses DynamoDB Global Tables with multi-Region eventual consistency.

Two simultaneous operations update the same account:

```text
Initial balance = $1,000

Region A:
Withdraw $200

Region B:
Withdraw $300
```

What is the primary architectural risk?

**A.** Global Tables cannot replicate data across Regions.

**B.** Concurrent updates can conflict, potentially producing an incorrect financial balance.

**C.** DynamoDB automatically provides globally serializable financial transactions.

**D.** Route 53 prevents concurrent updates.

### Correct answer: B

In an active-active system, data replication does not automatically guarantee global transactional consistency.

With multi-Region eventual consistency, concurrent writes to the same item can result in conflicts resolved using last-writer-wins reconciliation.

This is dangerous for financial balances.

A safer design may require:

```text
AccountId
    ↓
Determine authoritative write Region
    ↓
Validate transaction
    ↓
Atomic conditional update
    ↓
Replicate resulting state
```

Alternatively, use a carefully designed transaction ledger with explicit ordering and consistency guarantees.

**Critical distinction:**

```text
High Availability ≠ Strong Consistency

Multi-Region Replication ≠ Global ACID Transactions
```

The consistency model must be selected explicitly; DynamoDB Global Tables also offer a strong-consistency configuration with different constraints. 

---

## 5. Practical .NET/AWS architecture challenge

Consider this financial-processing architecture:

```text
                    API Gateway
                         │
                      .NET API
                         │
                        SQS
                         │
                  .NET Worker (EKS)
                         │
                      Aurora
```

The primary Region fails immediately after an SQS message triggers a successful database transaction but before the message is acknowledged.

After recovery in another Region, the message is delivered again.

**What must your architecture guarantee?**

The critical requirement is **idempotent financial processing**.

A possible implementation:

```csharp
public async Task ProcessAsync(
    FinancialTransaction transaction,
    CancellationToken cancellationToken)
{
    await repository.ExecuteInTransactionAsync(
        async ct =>
        {
            var processed =
                await repository.IsProcessedAsync(
                    transaction.EventId, ct);

            if (processed)
                return;

            await repository.ApplyTransactionAsync(
                transaction, ct);

            await repository.MarkProcessedAsync(
                transaction.EventId, ct);
        },
        cancellationToken);
}
```

The important assumption is that the business mutation and processed-event marker commit atomically, with a database uniqueness constraint preventing concurrent duplicate processing.

Also consider how queued messages, acknowledgements, and in-flight work survive regional failover. **Database replication alone does not establish end-to-end recovery.**

---

## 6. Certification checkpoint

| Strategy | Recovery characteristics | Relative cost |
|---|---|---|
| Backup & Restore | Restore data and deploy infrastructure after failure | $ |
| Pilot Light | Core infrastructure/data ready; activate application | $$ |
| Warm Standby | Smaller, functional secondary environment | $$$ |
| Active/Active | Multiple Regions actively serving traffic | $$$$ |

These are architectural tendencies, not fixed recovery-time guarantees. AWS recommends selecting a strategy against measured RTO/RPO requirements. 

**Exam technique:** Identify the required RTO, RPO, operational state of the secondary Region, and cost constraint before choosing the architecture.

For additional study, see the official AWS Well-Architected disaster-recovery guidance.

### Next topic to review

**Amazon Aurora Global Database — cross-Region replication, replication lag, managed failover, switchover, and disaster-recovery design for .NET financial applications.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/09-dynamodb-conditional-writes.md) · [Próxima](../dva-c02/11-dynamodb-transactions.md)
