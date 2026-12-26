# AWS Practice #12 — Solutions Architect Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/11-dynamodb-transactions.md) · [Próxima](../dva-c02/13-secrets-manager-and-iam.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Certification:** AWS Certified Solutions Architect – Associate (SAA-C03)  
**Level:** Intermediate → Advanced  
**Duration:** 8–10 minutes  
**Focus:** Amazon Aurora Global Database, cross-Region replication, RTO/RPO, and disaster recovery.

The previous session covered Developer Associate — DynamoDB transactions. Today switches to Solutions Architect Associate.

**Learning objective:** Design a highly available relational database architecture for a financial application running on .NET and AWS.

## 1. Essential concepts

Amazon Aurora Global Database allows a database to span multiple AWS Regions.

```text
              Aurora Global Database
                       │
           ┌───────────┴───────────┐
           │                       │
       us-east-1                sa-east-1
        PRIMARY                 SECONDARY
           │                       │
      Read + Write              Read Only
           │                       ▲
           └── Async Replication ──┘
```

Key concepts:

- **Primary Region:** Accepts database writes.
- **Secondary Region:** Serves local reads and receives replicated data.
- **Replication:** Asynchronous, typically with latency below one second.
- **Switchover:** Planned transition between healthy Regions without data loss.
- **Failover:** Unplanned recovery that can result in data loss.

Aurora Global Database uses one primary Region and supports up to ten secondary Regions. 

---

## 2. Scenario 1 — Planned regional migration

Your company operates an ASP.NET Core API using Aurora MySQL.

The database currently runs in Virginia (`us-east-1`), but the company wants to migrate the primary database to São Paulo (`sa-east-1`).

Requirements:

- Both Regions are healthy.
- No committed transactions may be lost.
- The migration is scheduled.
- Minimize operational disruption.

**Which operation should you choose?**

**A.** Unplanned failover  
**B.** Aurora Global Database switchover  
**C.** Restore an old database snapshot  
**D.** Create a new independent Aurora cluster

### Correct answer: B — Switchover

A planned switchover waits for the secondary database to synchronize before completing the transition.

```text
Before:
Virginia  → PRIMARY
São Paulo → SECONDARY

         SWITCHOVER
             ↓

After:
Virginia  → SECONDARY
São Paulo → PRIMARY
```

**Why the others are incorrect:** Failover is intended for unplanned recovery and can lose unreplicated transactions. Restoring snapshots introduces recovery work and potentially outdated data. Creating an independent cluster does not provide a coordinated, zero-data-loss transition.

**Exam insight:** Planned migration with zero data loss strongly indicates *switchover*, not failover. 

---

## 3. Scenario 2 — Regional disaster

A financial application processes loan repayments.

Architecture:

```text
.NET API → SQS → .NET Worker → Aurora MySQL
```

The primary Region becomes unavailable.

The latest transaction committed in the primary Region has not yet reached the secondary Region.

**What happens if the secondary database is promoted?**

**A.** All transactions are guaranteed to be preserved.  
**B.** Aurora automatically reconstructs every unreplicated transaction.  
**C.** Some committed transactions may be missing after failover.  
**D.** Aurora Global Database cannot perform cross-Region failover.

### Correct answer: C

Aurora Global Database uses asynchronous cross-Region replication.

Consider:

```text
10:00:00.000 → Transaction committed
10:00:00.200 → Primary Region fails
10:00:00.300 → Transaction would have replicated
```

The transaction may be absent from the promoted secondary.

This creates an important financial-system requirement: **reconciliation after disaster recovery**.

Your application should have mechanisms to identify potentially missing transactions, reconcile against authoritative records, and safely replay eligible operations.

**Exam distinction:**

| Operation | Data loss | Use case |
|---|---|---|
| Switchover | No committed data loss | Planned migration |
| Failover | Possible | Regional disaster |

The actual RPO depends on replication lag at the time of failure. 

---

## 4. Scenario 3 — Database connection after failover

Your .NET application uses this architecture:

```text
                  Route 53
                     │
                 ALB / EKS
                     │
                 .NET API
                     │
           Aurora Global Database
                /          \
               /            \
          Region A        Region B
          Primary         Secondary
```

After failover, Region B becomes primary.

The application still uses a connection string pointing directly to the old primary cluster endpoint.

**What is the best architectural improvement?**

**A.** Hardcode both database IP addresses.  
**B.** Use the Aurora Global Database writer endpoint.  
**C.** Disable DNS caching permanently.  
**D.** Configure all database queries to use secondary reader endpoints.

### Correct answer: B

The global writer endpoint automatically points to the current primary writer after switchover or failover.

```text
.NET API
   │
   ▼
Global Writer Endpoint
   │
   ├── Before → Region A
   │
   └── After  → Region B
```

This avoids manually changing the connection string whenever the primary Region changes.

However, **the endpoint alone does not guarantee successful recovery**. DNS caching, network connectivity, existing database connections, and application retry behavior still matter. 

### Practical .NET consideration

For an Aurora MySQL application using `MySqlConnector`:

```csharp
await using var connection =
    await dataSource.OpenConnectionAsync(cancellationToken);

await using var command = connection.CreateCommand();

command.CommandText =
    "SELECT Status FROM Contracts WHERE Id = @id";

command.Parameters.AddWithValue("@id", contractId);

var status = await command.ExecuteScalarAsync(
    cancellationToken);
```

During failover, existing database connections can break.

A production implementation should:

- Reestablish failed connections.
- Use bounded retries with exponential backoff and jitter for transient failures.
- Verify transaction outcomes before retrying non-idempotent writes.
- Configure DNS and connection pooling appropriately.
- Ensure the application can reach the new primary Region.

For financial transactions, **never assume a connection timeout means the database transaction was rolled back**.

---

## 5. Architecture challenge — Financial processing

Consider:

```text
                API Gateway
                     │
                 .NET API
                     │
                    SQS
                     │
              .NET Worker
                     │
             Aurora Global DB
                /        \
               /          \
           Region A     Region B
```

Business requirements:

- RTO ≤ 5 minutes.
- RPO ≤ 30 seconds.
- Prevent duplicate financial movements.
- Survive the loss of an entire AWS Region.

**Question:** Is Aurora Global Database alone sufficient?

### Expected answer: No

Aurora provides database replication and recovery capabilities, but the complete application must also address:

1. **Compute:** A functional application environment in the secondary Region.
2. **Messaging:** Recovery of queued and in-flight messages, including regional queue failure.
3. **Data:** Replication lag, database promotion, and transaction reconciliation.
4. **Traffic:** Regional failover routing and health checks.
5. **Idempotency:** Protection against duplicate financial processing.

A five-minute RTO and 30-second RPO must be demonstrated through recovery tests. They are not guaranteed simply by enabling Aurora Global Database.

For a financial backend, measure replication lag using CloudWatch metrics such as `AuroraGlobalDBProgressLag`, and include application-level recovery validation. 

---

## 6. Certification checkpoint

| Requirement | Architectural decision |
|---|---|
| Planned Region migration without data loss | Aurora switchover |
| Recovery from unexpected primary Region failure | Aurora failover |
| Minimize read latency across Regions | Regional Aurora readers |
| Maintain a stable writer connection target | Global writer endpoint |
| Detect replication delays | CloudWatch replication-lag metrics |
| Prevent duplicate financial transactions | Application-level idempotency |
| Meet strict RTO/RPO requirements | Tested end-to-end DR architecture |

**Key lesson:** Multi-Region database replication improves resilience, but it does not automatically guarantee zero data loss, zero downtime, or exactly-once business processing.

Official reference: [Amazon Aurora Global Database disaster recovery documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html).

### Next topic to review

**AWS Certified Developer – Associate: AWS Secrets Manager — secure credential retrieval, automatic rotation, IAM permissions, and integration with .NET applications.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/11-dynamodb-transactions.md) · [Próxima](../dva-c02/13-secrets-manager-and-iam.md)
