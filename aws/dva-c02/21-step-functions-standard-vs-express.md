# AWS Practice #21 — Developer Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/20-cross-account-eventbridge.md) · [Próxima](../saa-c03/22-step-functions-vs-sqs-vs-eventbridge.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

(DVA-C02)  8–10 minutes Intermediate–Advanced

**Focus:** AWS Step Functions — Standard vs Express Workflows, retries, error handling, and financial-processing orchestration.

Previous session: Solutions Architect Associate — cross-account EventBridge architecture.

## 1. Architecture scenario

Your financial platform reconciles payroll loan movements. Each batch must validate data, retrieve repayment information, perform reconciliation, and persist the result.

**Learning objective:** Choose the correct workflow type and implement resilient retries without duplicating financial operations.

## 2. Scenario-based questions

## 3. Practical .NET/C# exercise

Your EKS worker receives a reconciliation task token. After completing its work, it must notify Step Functions.

```csharp
using Amazon.StepFunctions;
using Amazon.StepFunctions.Model;

public sealed class ReconciliationWorker(
    IAmazonStepFunctions stepFunctions)
{
    public async Task CompleteAsync(
        string taskToken,
        string contractId,
        CancellationToken ct)
    {
        await ReconcileContractAsync(contractId, ct);

        await stepFunctions.SendTaskSuccessAsync(
            new SendTaskSuccessRequest
            {
                TaskToken = taskToken,
                Output = JsonSerializer.Serialize(new
                {
                    ContractId = contractId,
                    Status = "COMPLETED"
                })
            },
            ct);
    }
}
```

**Challenge:** The database transaction commits successfully, but the worker crashes before `SendTaskSuccessAsync`. Step Functions eventually times out and retries the task.

What prevents duplicate financial reconciliation?

**Expected solution: Durable idempotency**

Use a unique business operation identifier, such as `RECONCILIATION#CONTRACT123#202611`, stored transactionally with the financial changes.

When the task is retried, the worker checks whether that operation was already committed. If so, it returns the existing result rather than repeating the financial mutation.

Also remember that task tokens can expire. A late `SendTaskSuccess` can fail after a timeout, so worker logic must handle expired tokens without undoing an already committed business operation.

## 4. Certification checkpoint

| Requirement | Recommended solution |
|--------|--------|
| Long-running auditable orchestration | Standard Workflow |
| High-volume short-lived orchestration | Express Workflow |
| Transient service failures | `Retry` with backoff and jitter |
| Business failure recovery | `Catch` with fallback state |
| Wait for an external .NET worker | Callback task token |
| Process multiple independent records | `Map` state |
| Prevent duplicate financial effects | Transactional idempotency |

**Exam trap:** Standard Workflow exactly-once execution semantics do not guarantee exactly-once external side effects. A Task may be retried, and a database commit may succeed even when the workflow receives a timeout.

Official AWS references: [Standard vs Express Workflows](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html), [Retry and Catch](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html), and [Callback task tokens](https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html).

### Next topic to review

**AWS Certified Solutions Architect – Associate: AWS Step Functions vs Amazon SQS vs EventBridge — choosing choreography or orchestration for resilient financial microservices.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/20-cross-account-eventbridge.md) · [Próxima](../saa-c03/22-step-functions-vs-sqs-vs-eventbridge.md)
