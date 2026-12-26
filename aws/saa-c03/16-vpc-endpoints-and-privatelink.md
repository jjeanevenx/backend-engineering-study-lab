# AWS Practice #16 — Solutions Architect Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/15-sqs-fifo-and-throughput.md) · [Próxima](../dva-c02/17-lambda-sqs-batch-failures.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Certification:** AWS Certified Solutions Architect – Associate (SAA-C03)  
**Level:** Intermediate → Advanced  
**Duration:** 8–10 minutes  
**Focus:** VPC Endpoints, AWS PrivateLink, secure networking, and EKS.

The previous session covered Developer Associate — Amazon SQS FIFO.

**Today's objective:** Design private communication between .NET applications and AWS services without requiring internet access or a NAT Gateway.

## 1. Architecture overview

Consider a financial application:

```text
                AWS VPC
                   │
             Private Subnet
                   │
              EKS Cluster
                   │
             .NET 8 Worker
                   │
        ┌──────────┼──────────┐
        ▼          ▼          ▼
       S3         SQS      Secrets
                            Manager
```

The security team requires that communication with these services remain on private AWS networking.

There are two important endpoint types:

| Feature | Gateway Endpoint | Interface Endpoint |
|---|---|---|
| Supported services | S3, DynamoDB | SQS, Secrets Manager, and many others |
| Technology | VPC route tables | AWS PrivateLink |
| Private ENI | No | Yes |
| Security Groups on endpoint | No | Yes |
| Hourly endpoint charge | No | Yes |
| Data processing charge | No additional endpoint charge | Yes |

S3 and DynamoDB also support interface endpoints, but gateway endpoints are often more economical for workloads within the same VPC. 

---

## 2. Scenario 1 — Private S3 access

Your .NET application runs in an EKS private subnet.

Requirements:

- Upload financial documents to S3.
- Avoid internet access.
- Eliminate NAT Gateway dependency for S3 traffic.
- Minimize networking costs.

**Which solution is best?**

**A.** Internet Gateway  
**B.** NAT Gateway  
**C.** S3 Gateway VPC Endpoint  
**D.** S3 Interface VPC Endpoint

**Think about your answer before continuing.**

### Correct answer: C

A Gateway Endpoint provides private access to S3 through VPC routing.

```text
.NET Worker (EKS)
        │
        ▼
Private Subnet
        │
        ▼
Route Table
        │
        ▼
S3 Gateway Endpoint
        │
        ▼
Amazon S3
```

The endpoint is associated with the appropriate VPC route tables.

**Why D is not the best answer:** An S3 Interface Endpoint can also provide private connectivity, but introduces endpoint hourly and data-processing charges that are unnecessary for this scenario.

**Exam trap:** A Gateway Endpoint does not create a network interface in your subnet. It works through route-table entries. 

---

## 3. Scenario 2 — Accessing SQS and Secrets Manager

Your .NET BackgroundService runs in EKS without internet connectivity.

It must:

1. Consume SQS messages.
2. Retrieve database credentials from Secrets Manager.
3. Access DynamoDB.

Which endpoint configuration is appropriate?

**A.** Three Gateway Endpoints.

**B.** Interface Endpoints for SQS and Secrets Manager, plus a Gateway Endpoint for DynamoDB.

**C.** One S3 Gateway Endpoint for all AWS services.

**D.** A NAT Gateway is mandatory.

### Correct answer: B

```text
                 EKS
                  │
            .NET Worker
                  │
        ┌─────────┼─────────┐
        ▼         ▼         ▼
   Interface   Interface  Gateway
   Endpoint    Endpoint   Endpoint
        │         │         │
       SQS      Secrets   DynamoDB
                Manager
```

Interface Endpoints create private network interfaces inside your VPC.

With private DNS enabled and correctly configured, applications can continue using standard regional AWS SDK endpoints.

For example:

```csharp
builder.Services.AddSingleton<IAmazonSQS,
    AmazonSQSClient>();

builder.Services.AddSingleton<IAmazonSecretsManager,
    AmazonSecretsManagerClient>();
```

You generally don't need to change application code to reference custom endpoint URLs.

**Important:** Network connectivity and IAM authorization are separate requirements. A VPC Endpoint does not automatically grant permission to access the AWS service.

---

## 4. Scenario 3 — Security Group troubleshooting

Your EKS worker cannot retrieve a secret.

Architecture:

```text
EKS Pod
   │
   │ HTTPS 443
   ▼
Secrets Manager Interface Endpoint
```

The endpoint exists, private DNS is enabled, and IAM permissions are correct.

However, its Security Group does not allow inbound HTTPS traffic from the application's network interface.

What should you change?

**A.** Open port 3306 on the endpoint.

**B.** Allow inbound TCP 443 on the endpoint Security Group from the application's Security Group.

**C.** Make the subnet public.

**D.** Disable IAM authorization.

### Correct answer: B

Interface Endpoints have Security Groups.

The endpoint must accept traffic from authorized clients.

```text
EKS Application SG
        │
        │ TCP 443
        ▼
Endpoint SG
        │
        ▼
Secrets Manager
```

Also verify application egress rules and DNS resolution.

**Common mistake:** Assuming that creating an Interface Endpoint automatically makes it reachable from every application inside the VPC.

---

## 5. Practical architecture challenge — Private EKS

Your financial-processing platform uses:

```text
                 Private EKS
                      │
                 .NET Worker
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
         SQS         S3         Aurora
          │
          ▼
     Secrets Manager
```

You configure endpoints for SQS, S3, and Secrets Manager.

Then you remove the NAT Gateway.

**Problem:** New EKS nodes cannot download application container images from ECR.

### Why?

Container image downloads involve additional AWS services.

A private EKS environment commonly requires:

| Service | Endpoint |
|---|---|
| ECR API | Interface |
| ECR Docker Registry | Interface |
| S3 image layers | Gateway |
| CloudWatch Logs | Interface |
| STS for IRSA | Interface |
| EKS Auth for Pod Identity | Interface |

The exact requirements depend on your cluster configuration and workloads.

For example, ECR uses S3 to deliver container image layers. Therefore, ECR connectivity alone may not be sufficient.

This is a frequent architectural mistake: **removing NAT before identifying every external dependency**.

AWS documents these requirements in its private EKS cluster guidance. 

---

## 6. Certification checkpoint

| Requirement | Recommended solution |
|---|---|
| Private access to S3 with minimal cost | Gateway Endpoint |
| Private access to DynamoDB | Gateway Endpoint |
| Private access to SQS | Interface Endpoint |
| Private access to Secrets Manager | Interface Endpoint |
| Control network access to an Interface Endpoint | Security Group |
| Restrict permitted API actions through an endpoint | Endpoint policy |
| Resolve standard service hostnames to private endpoint IPs | Private DNS |
| Run EKS without NAT | Configure endpoints for all required dependencies |

### Key lesson

**VPC Endpoints provide private network connectivity, not automatic authorization or complete application availability.**

For production financial systems, validate the complete path:

```text
DNS Resolution
      ↓
VPC Routing
      ↓
Security Groups / NACLs
      ↓
VPC Endpoint
      ↓
Endpoint Policy
      ↓
IAM Authorization
      ↓
AWS Service
```

Official reference: AWS VPC Gateway Endpoints documentation.

### Next topic to review

**AWS Certified Developer – Associate: AWS Lambda + SQS integration — visibility timeout, batch size, partial batch failures, dead-letter queues, and concurrency controls for .NET consumers.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/15-sqs-fifo-and-throughput.md) · [Próxima](../dva-c02/17-lambda-sqs-batch-failures.md)
