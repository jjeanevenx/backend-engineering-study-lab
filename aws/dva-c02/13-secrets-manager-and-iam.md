# AWS Practice #13 — Developer Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/12-aurora-global-database.md) · [Próxima](../saa-c03/14-rds-proxy-and-failover.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Certification:** AWS Certified Developer – Associate (DVA-C02)  
**Level:** Intermediate → Advanced  
**Duration:** 8–10 minutes  
**Focus:** AWS Secrets Manager, IAM permissions, credential rotation, and .NET integration.

The previous session covered Solutions Architect Associate. Today switches to Developer Associate.

**Learning objective:** Securely manage credentials in distributed .NET applications without hardcoding secrets or introducing unnecessary API calls.

## 1. Scenario — Secure database credentials

Your financial application uses:

```text
.NET BackgroundService (EKS)
          |
          v
     Aurora MySQL
```

Currently, the database password is stored in `appsettings.Production.json`.

Security requirements:
- No hardcoded credentials.
- Automatic password rotation.
- Least-privilege access.
- No application redeployment after rotation.

**Which solution is best?**

**A.** Store the password in an environment variable and update it manually.

**B.** Store credentials in S3 with server-side encryption.

**C.** Use AWS Secrets Manager with rotation and IAM-based access.

**D.** Store credentials in DynamoDB.

### Correct answer: C

[AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) securely stores secrets and supports automated rotation.

```text
       EKS Pod (.NET)
             |
       IAM Role
             |
             v
      Secrets Manager
             |
       GetSecretValue
             |
             v
      Aurora MySQL
```

**Why the others are incorrect:** Environment variables and encrypted storage can protect credentials, but they don't inherently provide coordinated credential rotation.

**Important:** Secrets Manager rotation alone doesn't refresh credentials already cached by your application. The application must support refreshing them.

---

## 2. Scenario — IAM permissions

A Lambda function needs to retrieve one secret:

```text
production/financial-api/mysql
```

The secret is encrypted with a customer-managed AWS KMS key.

Which permissions are generally required?

**A.** `secretsmanager:*`  
**B.** `secretsmanager:GetSecretValue` only  
**C.** `secretsmanager:GetSecretValue` and `kms:Decrypt`  
**D.** `AdministratorAccess`

### Correct answer: C

The execution role requires permission to retrieve the secret and decrypt it using the customer-managed key.

Example IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "<secret-arn>"
    },
    {
      "Effect": "Allow",
      "Action": "kms:Decrypt",
      "Resource": "<kms-key-arn>"
    }
  ]
}
```

The KMS key policy must also permit the access.

**Common mistake:** Giving Lambda or EKS administrator permissions because an application cannot retrieve a secret.

Instead, diagnose the exact missing permission and apply least privilege. 

---

## 3. Scenario — Performance and caching

Your .NET worker processes 100,000 SQS messages daily.

The developer retrieves the database password before processing every message:

```csharp
var response = await secretsManager.GetSecretValueAsync(
    new GetSecretValueRequest
    {
        SecretId = "production/financial-api/mysql"
    });

var credentials = response.SecretString;
```

**What is the primary problem?**

**A.** Secrets Manager cannot handle concurrent requests.

**B.** Retrieving secrets repeatedly adds unnecessary latency, cost, and API traffic.

**C.** Secrets Manager cannot integrate with .NET.

**D.** Secrets Manager requires a separate IAM role for every request.

### Correct answer: B

AWS recommends client-side caching.

A better design:

```text
SQS
 |
 v
.NET Worker
 |
 v
Credential Cache
 |          |
 | HIT      | MISS / EXPIRED
 |          v
 |     Secrets Manager
 |          |
 +----------+
 |
 v
Aurora MySQL
```

For .NET, AWS provides the `AWSSDK.SecretsManager.Caching` package.

**Architectural consideration:** A cache reduces retrieval costs, but cached credentials may become stale after rotation.

Configure an appropriate refresh interval and ensure the application can recover from authentication failures caused by rotated credentials.

Reference: AWS Secrets Manager caching for .NET.

---

## 4. Practical .NET/C# exercise

Consider this simplified service:

```csharp
public sealed class DatabaseSecretProvider
{
    private readonly IAmazonSecretsManager _client;

    public DatabaseSecretProvider(
        IAmazonSecretsManager client)
    {
        _client = client;
    }

    public async Task<string> GetSecretAsync(
        CancellationToken cancellationToken)
    {
        var response = await _client.GetSecretValueAsync(
            new GetSecretValueRequest
            {
                SecretId = "production/financial-api/mysql"
            },
            cancellationToken);

        return response.SecretString;
    }
}
```

**Challenge:** Identify two improvements needed before using this service in a high-throughput financial application.

### Expected answer

**Improvement 1 — Caching**

Avoid retrieving the same secret for every message.

Use a shared, appropriately configured caching component rather than making repeated network calls.

**Improvement 2 — Credential rotation handling**

Suppose Secrets Manager rotates the password while the worker is running.

```text
10:00 → Password A
10:05 → Rotation starts
10:06 → Password B becomes current
10:07 → Worker still uses cached Password A
```

The application may experience authentication failures.

A robust implementation should:

- Refresh credentials when appropriate.
- Recreate affected database connections or pools.
- Retry authentication failures only after safely refreshing credentials.
- Avoid logging secret values.

Secrets Manager uses version labels:

| Label | Meaning |
|---|---|
| `AWSCURRENT` | Current secret version |
| `AWSPENDING` | Version being prepared during rotation |
| `AWSPREVIOUS` | Previous secret version |

`GetSecretValue` retrieves `AWSCURRENT` by default. 

---

## 5. Certification checkpoint

Match each requirement to the appropriate AWS mechanism.

| Requirement | Solution |
|---|---|
| Securely store database passwords | Secrets Manager |
| Automatically rotate supported credentials | Secrets Manager rotation |
| Retrieve secrets from .NET | AWS SDK `GetSecretValueAsync` |
| Reduce repeated retrieval costs | Client-side caching |
| Restrict which application accesses a secret | IAM policy |
| Decrypt using a customer-managed key | KMS permissions |
| Identify the active secret version | `AWSCURRENT` |

### Key exam lesson

**Storing a secret securely is different from managing its complete lifecycle.**

For production applications, consider:

```text
Storage
   +
Access Control
   +
Rotation
   +
Caching
   +
Application Recovery
```

A well-designed solution must address all five.

### Next topic to review

**AWS Certified Solutions Architect – Associate: Amazon RDS Proxy vs direct database connections — connection pooling, Lambda concurrency, failover resilience, and Aurora scalability.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/12-aurora-global-database.md) · [Próxima](../saa-c03/14-rds-proxy-and-failover.md)
