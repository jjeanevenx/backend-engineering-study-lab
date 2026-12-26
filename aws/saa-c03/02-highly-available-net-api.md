## AWS Practice #2 — Solutions Architect Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/01-sqs-reliability-and-dlq.md) · [Próxima](../dva-c02/03-sqs-fifo-and-message-groups.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

Last session focused on Developer Associate and SQS reliability. Today switches to **Solutions Architect Associate**.

**Focus: designing a highly available .NET API on AWS.**

### Scenario 1 — Multi-AZ architecture

A financial-services company runs an ASP.NET Core API. The requirements are:

- survive the failure of a single Availability Zone;
- automatically replace unhealthy application instances;
- relational MySQL database;
- no requirement to manage database replication manually.

Which architecture best meets the requirements?

**A.** ALB → EC2 instances in one AZ → RDS MySQL Single-AZ  
**B.** ALB → Auto Scaling Group across multiple AZs → RDS MySQL Multi-AZ  
**C.** API Gateway → one EC2 instance → RDS Read Replica  
**D.** NLB → EC2 instances across multiple AZs → RDS MySQL Single-AZ

**Answer: B.**

The important distinction is **high availability versus scalability**.

```text
                    ALB
                 /       \
              AZ-A       AZ-B
               │           │
            .NET API    .NET API
               \           /
                \         /
                RDS MySQL
                 Multi-AZ
```

The Auto Scaling Group distributes compute across AZs and can replace unhealthy instances. RDS Multi-AZ provides database availability through a standby in another AZ and automated failover.

A common exam trap is **Read Replica ≠ Multi-AZ standby**.

Read replicas primarily address **read scalability**. Multi-AZ deployments address **availability/failover**.

---

### Scenario 2 — Stateless applications

Your ASP.NET Core API stores user session information in process memory:

```csharp
Dictionary<string, UserSession> sessions = new();
```

You deploy six instances behind an ALB.

Requests from the same user can reach different instances. What architectural change is most appropriate?

**A.** Configure a larger EC2 instance.  
**B.** Store session state externally instead of relying on local process memory.  
**C.** Put all instances in one Availability Zone.  
**D.** Create an RDS Read Replica for every API instance.

**Answer: B.**

Horizontal scaling works best when application instances are **stateless**.

Think:

```text
Request
   ↓
  ALB
 ┌─┼───────────┐
 ↓ ↓           ↓
API-1 API-2   API-3
  \    |       /
   external state
```

This principle applies equally well if your .NET services run on EC2, ECS, or EKS.

For example, an EKS pod should generally be disposable:

```text
Pod crashes
    ↓
Kubernetes replaces pod
    ↓
New pod starts
    ↓
Application continues
```

Business-critical state should therefore live in durable external services such as DynamoDB, Aurora/RDS, S3, or another appropriate data store rather than the pod's filesystem or memory.

---

### Scenario 3 — Database scaling

Traffic grows dramatically. Writes remain moderate, but thousands of clients perform read-heavy queries against your relational database.

CPU pressure is primarily caused by SELECT operations.

Which solution most directly addresses the problem?

**A.** RDS Multi-AZ  
**B.** RDS Read Replicas  
**C.** Increase the ALB idle timeout  
**D.** Add another NAT Gateway

**Answer: B.**

This tests whether you identify the actual architectural requirement:

```text
Availability problem → Multi-AZ

Read scaling problem → Read Replicas
```

A possible .NET architecture becomes:

```text
                  ASP.NET Core
                  /          \
                 /            \
            Commands          Queries
               ↓                 ↓
            Writer            Reader
               ↓                 ↓
           RDS Primary ─────→ Read Replica
```

Don't automatically interpret this as a recommendation to implement full CQRS. The architectural point is simply that read-only workloads can be routed to replicas when appropriate.

There's another subtlety: replication can introduce lag. A workflow requiring **read-after-write consistency** may still need to query the writer.

---

### Scenario 4 — Failure analysis

Your architecture is:

```text
Route 53
    ↓
   ALB
    ↓
EKS (.NET API)
    ↓
Aurora MySQL
```

The EKS cluster has 12 pods, but **all worker nodes are located in the same Availability Zone**.

Is the application highly available across AZ failures?

**Answer: No.**

The number of replicas alone does not provide AZ resilience.

```text
12 pods
   ↓
3 nodes
   ↓
ONE AZ
```

An AZ outage can remove all three nodes simultaneously.

A better topology distributes capacity:

```text
             ALB
              │
       ┌──────┼──────┐
       ↓      ↓      ↓
      AZ-A   AZ-B   AZ-C
       │      │      │
     nodes  nodes   nodes
       │      │      │
     pods   pods    pods
```

This is an important Solutions Architect exam pattern:

> **Redundancy must span the failure domain you're trying to survive.**

Ten replicas on one server don't protect against server failure. Ten servers in one AZ don't fully protect against AZ failure.

For your .NET/AWS work, apply the same reasoning to EKS node groups, NAT Gateways, databases, and other infrastructure rather than merely counting pods.

### Exam checkpoint

Given these requirements:

```text
.NET API
50 requests/second normally
5,000 requests/second during peaks
Relational MySQL
AZ failure must not cause prolonged outage
Mostly read-heavy workload
```

A strong architectural direction is:

```text
                    ALB
                     │
          Multi-AZ compute capacity
                     │
                 .NET APIs
                     │
          ┌──────────┴──────────┐
          ↓                     ↓
    Aurora/RDS writer      Read replicas
```

The reasoning matters more than memorizing services:

**traffic variability → elastic compute**

**AZ failure requirement → Multi-AZ design**

**relational requirement → Aurora/RDS**

**read-heavy database pressure → read replicas**

That requirement-to-service mapping is exactly the reasoning the Solutions Architect Associate exam frequently tests.

**Next topic to review: Amazon VPC networking — public/private subnets, route tables, Internet Gateway, NAT Gateway, and VPC endpoints.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/01-sqs-reliability-and-dlq.md) · [Próxima](../dva-c02/03-sqs-fifo-and-message-groups.md)
