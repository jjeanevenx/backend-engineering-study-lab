## AWS Practice #4 — Solutions Architect Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/03-sqs-fifo-and-message-groups.md) · [Próxima](../dva-c02/05-lambda-concurrency-and-sqs-scaling.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

Previous session was Developer Associate, so today is **Solutions Architect Associate**.

**Focus:** VPC networking — private/public subnets, NAT Gateway, Internet Gateway, and VPC endpoints.

### Scenario 1 — Private EKS workload

You have a .NET `BackgroundService` running on EKS nodes in **private subnets**. It needs to:

- consume SQS messages;
- read/write DynamoDB;
- download objects from S3;
- have **no requirement for general internet access**.

Which architecture minimizes unnecessary internet traversal?

**A.** Internet Gateway on the private subnet  
**B.** NAT Gateway for every AWS service call  
**C.** VPC endpoints for SQS, DynamoDB, and S3  
**D.** Give every EKS node a public IP

**Answer: C.**

A VPC endpoint allows private communication with supported AWS services without routing that traffic through a NAT Gateway or Internet Gateway.

```text
Private subnet
     │
  EKS pods
     │
     ├── SQS ─────── Interface VPC Endpoint
     ├── S3 ──────── Gateway VPC Endpoint
     └── DynamoDB ── Gateway VPC Endpoint
```

An important exam distinction is:

```text
S3 / DynamoDB → Gateway endpoints

SQS / SNS / many other AWS services
               → Interface endpoints (AWS PrivateLink)
```

For a financial backend, this can improve network isolation and potentially reduce NAT data-processing costs.

---

### Scenario 2 — Public versus private subnet

An EC2 instance has a public IPv4 address and its security group allows outbound HTTPS.

However, its subnet route table contains only:

```text
10.0.0.0/16 → local
```

Can the instance access the public internet?

**No.**

Having a public IP doesn't make a subnet public.

For IPv4 internet connectivity, a public subnet normally needs a route such as:

```text
0.0.0.0/0 → Internet Gateway
```

So remember:

> A subnet is considered public because its route table provides a route to an Internet Gateway—not simply because resources have public IP addresses.

---

### Scenario 3 — NAT Gateway

Your ASP.NET Core service runs in:

```text
VPC: 10.0.0.0/16

Private-A: 10.0.10.0/24
Private-B: 10.0.20.0/24
```

The service must call an external banking API over HTTPS, but inbound internet connections to the application instances must not be allowed.

What's the usual architecture?

**Answer: NAT Gateway.**

```text
Internet
   │
Internet Gateway
   │
Public subnet
   │
NAT Gateway
   ↑
0.0.0.0/0
   │
Private subnet
   │
.NET service
```

The private subnet route table contains:

```text
0.0.0.0/0 → NAT Gateway
```

while the public subnet containing the NAT Gateway has:

```text
0.0.0.0/0 → Internet Gateway
```

This allows the private workload to **initiate outbound connections** without making the workload directly internet-reachable.

---

### Scenario 4 — Availability trap

You deploy workloads across:

```text
AZ-A → Private-A
AZ-B → Private-B
AZ-C → Private-C
```

But all private subnets route outbound traffic through **one NAT Gateway in AZ-A**.

What's the architectural weakness?

You've created unnecessary dependency on a single AZ for outbound connectivity.

For stronger AZ resilience, a common architecture is:

```text
AZ-A                 AZ-B                 AZ-C

Private-A            Private-B            Private-C
   │                     │                    │
NAT-A                 NAT-B                NAT-C
   │                     │                    │
Public-A             Public-B             Public-C
```

Each private subnet routes to the NAT Gateway in its AZ.

That also avoids unnecessary cross-AZ NAT routing.

In a real EKS architecture, don't think only about whether your **pods** span AZs. Dependencies such as networking and databases also need to respect the failure domains you're designing for.

---

### Exam checkpoint

You encounter these requirements:

```text
EKS .NET worker
   │
   ├── SQS
   ├── DynamoDB
   ├── S3
   └── external external provider API API
```

A sensible network design might be:

```text
                  Internet
                     │
              Internet Gateway
                     │
               Public subnet
                     │
                NAT Gateway
                     ↑
                     │ external API
                     │
               Private subnet
                     │
                 EKS worker
                /    |     \
               /     |      \
       SQS endpoint  |    S3 endpoint
                     |
              DynamoDB endpoint
```

The worker uses **private AWS networking where possible** and the NAT path for the external API.

Keep this mental model for the exam:

```text
Internet Gateway
→ internet connectivity for public-subnet resources

NAT Gateway
→ outbound IPv4 internet connectivity for private resources

Gateway VPC Endpoint
→ private S3/DynamoDB access

Interface VPC Endpoint
→ private access to services such as SQS/SNS

Route Table
→ determines where subnet traffic is routed

Security Group
→ stateful resource-level traffic filtering

Network ACL
→ stateless subnet-level traffic filtering
```

One frequent SAA trap is treating **routing** and **security** as interchangeable. A security group may permit HTTPS, but if no valid route exists, the packet still has nowhere to go.

**Next topic to review: Security Groups vs Network ACLs — statefulness, inbound/outbound rules, ephemeral ports, and layered VPC security.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/03-sqs-fifo-and-message-groups.md) · [Próxima](../dva-c02/05-lambda-concurrency-and-sqs-scaling.md)
