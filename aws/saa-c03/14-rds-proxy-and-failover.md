# AWS Practice #14 — Solutions Architect Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/13-secrets-manager-and-iam.md) · [Próxima](../dva-c02/15-sqs-fifo-and-throughput.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Certification:** AWS Certified Solutions Architect – Associate (SAA-C03)  
**Level:** Intermediate → Advanced  
**Duration:** 8 minutes  
**Focus:** Amazon RDS Proxy, connection pooling, Aurora failover, and database scalability.

The previous session focused on Developer Associate — AWS Secrets Manager. Today switches to Solutions Architect Associate.

**Learning objective:** Understand when RDS Proxy is preferable to direct database connections and how to design resilient .NET applications.

## 1. Scenario — Lambda concurrency and database connections

Your financial-processing architecture is:

```text
Amazon SQS
     │
     ▼
AWS Lambda (.NET 8)
     │
     ▼
Aurora MySQL
```

During peak traffic:

- Lambda concurrency reaches 1,000 executions.
- Aurora supports approximately 300 connections under the configured limits.
- Database connection errors increase.
- Processing latency rises.

**Which solution best addresses connection exhaustion?**

**A.** Increase Lambda concurrency to 2,000.  
**B.** Add Amazon RDS Proxy between Lambda and Aurora.  
**C.** Increase the SQS visibility timeout.  
**D.** Enable Aurora read replicas.

### Correct answer: B — Amazon RDS Proxy

Amazon RDS Proxy maintains a connection pool and allows application connections to reuse database connections.

```text
1,000 Lambda executions
          │
          ▼
      RDS Proxy
          │
    Connection Pool
          │
          ▼
      Aurora MySQL
```

**Why the other answers are incorrect:**

- **A:** More concurrency can worsen connection exhaustion.
- **C:** Visibility timeout controls SQS message delivery behavior, not database connections.
- **D:** Read replicas can scale reads but do not directly solve connection exhaustion against the writer.

**Important:** RDS Proxy doesn't increase Aurora's underlying transaction-processing capacity. If the database is CPU-bound or overwhelmed by writes, connection pooling alone won't solve the bottleneck. 

---

## 2. Scenario — Connection pinning

Your .NET application uses RDS Proxy.

Despite having 500 application connections, the proxy maintains almost 500 database connections.

Investigation reveals that the application frequently creates temporary tables and modifies session variables.

**What is the likely problem?**

**A.** Aurora doesn't support connection pooling.  
**B.** RDS Proxy automatically creates one connection per Lambda execution.  
**C.** Session pinning prevents effective connection multiplexing.  
**D.** Secrets Manager rotation is disabled.

### Correct answer: C — Session pinning

Normally, RDS Proxy can reuse a database connection after a transaction completes.

However, certain operations require session-specific state.

```text
Normal behavior:

Client A ──┐
Client B ──┼── RDS Proxy ── Shared DB connections
Client C ──┘


Session pinning:

Client A ── RDS Proxy ── DB Connection 1
Client B ── RDS Proxy ── DB Connection 2
Client C ── RDS Proxy ── DB Connection 3
```

For Aurora MySQL, temporary tables and certain session-state changes can trigger pinning.

**How to improve the architecture:**

Avoid unnecessary session-specific state, keep transactions short, and monitor the CloudWatch metric `DatabaseConnectionsCurrentlySessionPinned`.

Don't indiscriminately disable pinning safeguards; doing so can introduce correctness problems. 

---

## 3. Scenario — Aurora failover

Your application runs on EKS:

```text
.NET API
    │
    ▼
RDS Proxy
    │
    ▼
Aurora MySQL
    │
    ├── Writer — AZ-A
    └── Reader — AZ-B
```

The writer becomes unavailable, and Aurora promotes another instance.

**What benefit does RDS Proxy provide?**

**A.** Guarantees that all in-flight transactions succeed.  
**B.** Automatically handles database failover without any possible application errors.  
**C.** Helps reconnect to the new writer while reducing application disruption.  
**D.** Replicates Aurora data across AWS Regions.

### Correct answer: C

RDS Proxy tracks the current writer and helps manage connections during failover.

However, an in-flight transaction can still fail.

Consider:

```text
.NET Worker
    │
    ▼
BEGIN TRANSACTION
    │
    ▼
UPDATE financial_movements
    │
    ▼
Aurora writer fails
    │
    ▼
Connection interruption
    │
    ▼
Application must determine
transaction outcome
```

**Critical lesson:** RDS Proxy improves connection resilience but does not guarantee transaction continuity.

For financial operations, retries must account for ambiguous transaction outcomes and idempotency. 

---

## 4. Practical .NET/C# exercise

Consider an ASP.NET Core application using `MySqlConnector`.

```csharp
builder.Services.AddMySqlDataSource(
    builder.Configuration.GetConnectionString("Aurora")!);
```

Configuration:

```json
{
  "ConnectionStrings": {
    "Aurora": "Server=aurora-proxy.endpoint;Database=financial;..."
  }
}
```

The application uses RDS Proxy and client-side connection pooling.

**Question:** Should you disable `MySqlConnector` connection pooling because RDS Proxy already provides pooling?

### Expected answer: No

They operate at different levels.

| Component | Responsibility |
|---|---|
| MySqlConnector pooling | Reuses connections between the .NET application and RDS Proxy |
| RDS Proxy pooling | Manages and reuses connections between the proxy and Aurora |
| Aurora | Executes SQL operations and transactions |

Both can work together.

However, you must configure connection limits carefully and investigate whether session pinning reduces multiplexing efficiency.

**Architecture consideration:** For a long-running .NET worker on EKS with stable, predictable concurrency, direct connections with application-side pooling may be sufficient. RDS Proxy is particularly valuable when connection demand is bursty or when connection management and failover resilience justify its additional cost.

---

## 5. Certification checkpoint

| Requirement | Recommended approach |
|---|---|
| Thousands of short-lived database clients | RDS Proxy |
| Reuse database connections | Connection pooling |
| Reduce disruption during Aurora failover | RDS Proxy |
| Scale read-heavy workloads | Aurora read replicas |
| Reduce excessive database CPU utilization | Query optimization and appropriate capacity |
| Detect inefficient connection multiplexing | Monitor session pinning |
| Protect against duplicate financial transactions | Application-level idempotency |

**Exam technique:** Distinguish between connection scalability, query throughput, database availability, and data consistency. RDS Proxy primarily addresses connection management and resilience, not all four concerns.

Official documentation: [Amazon RDS Proxy for Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html).

### Next topic to review

**AWS Certified Developer – Associate: Amazon SQS FIFO — MessageGroupId, MessageDeduplicationId, ordering guarantees, throughput limits, and idempotent .NET consumers.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/13-secrets-manager-and-iam.md) · [Próxima](../dva-c02/15-sqs-fifo-and-throughput.md)
