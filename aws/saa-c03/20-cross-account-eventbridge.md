# AWS Practice #20 — Solutions Architect Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/19-eventbridge-routing-and-retries.md) · [Próxima](../dva-c02/21-step-functions-standard-vs-express.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

(SAA-C03)  8 minutes Intermediate–Advanced

**Focus:** Multi-account event-driven architecture — Amazon EventBridge, IAM roles, resource policies, and secure cross-account event routing.

Previous session: Developer Associate — EventBridge event publishing and filtering.

**Today's objective:** Design secure communication between AWS accounts without tightly coupling financial microservices.

## 1. Architecture scenario

A financial institution separates workloads into AWS accounts:

EventBridge rules forward selected events to authorized destination event buses.

## 2. Practice questions

Try to choose an answer before reading each explanation.

### Question 1 — Cross-account authorization

Account A must send events to an EventBridge bus owned by Account B.

Which configuration is required for a new cross-account event bus target?

**A.** Only an IAM policy on the .NET producer.

**B.** An IAM execution role for the sending rule and a resource-based policy on the destination bus.

**C.** A VPC peering connection between the accounts.

**D.** AdministratorAccess on both accounts.

**Correct answer: B**

The sending rule needs an IAM role authorized to call `events:PutEvents` on the destination bus. The destination bus must allow the sender through its resource policy.

A is insufficient for rule-based forwarding. C is unnecessary because EventBridge is a managed service. D violates least privilege.

AWS requires IAM roles for new cross-account event bus targets created after March 2, 2023. 

### Question 2 — AWS Organizations security

Your organization contains 15 AWS accounts. A central audit account should accept events only from accounts belonging to the organization.

What is the most maintainable authorization approach?

**A.** Allow `Principal: "*"` without conditions.

**B.** Create separate access keys for every producer.

**C.** Use a destination event bus policy restricted by `aws:PrincipalOrgID`.

**D.** Disable event bus permissions.

**Correct answer: C**

An organization condition allows approved organization principals while avoiding manual maintenance of every account ID.

A permits excessive access, B introduces unnecessary credentials, and D prevents authorization. For sensitive workloads, further restrict event sources and permitted principals. 

### Question 3 — Multi-account forwarding

An event travels from Account A to Account B using an EventBridge rule. Account B has another rule that forwards the received event to Account C.

What should you expect?

**A.** The event automatically reaches Account C.

**B.** The event reaches Account C only if Lambda concurrency is increased.

**C.** EventBridge does not forward that received event through a second event-bus-to-event-bus rule.

**D.** Cross-account events cannot be delivered to Account B.

**Correct answer: C**

EventBridge prevents this form of chained bus-to-bus forwarding.

Instead, Account A should forward independently to B and C, or an application in B should explicitly publish a new business event when appropriate.

A and B misunderstand the routing restriction; D is false because cross-account delivery is supported. 

## 3. Practical .NET/C# exercise

Your `.NET 8` financial service publishes a repayment event to its local bus:

```csharp
var response = await eventBridge.PutEventsAsync(
    new PutEventsRequest
    {
        Entries =
        [
            new PutEventsRequestEntry
            {
                EventBusName = "financial-events",
                Source = "financial.repasse",
                DetailType = "RepasseCompleted",
                Detail = JsonSerializer.Serialize(new
                {
                    EventId = movement.EventId,
                    ContractId = movement.ContractId,
                    AmountCents = movement.AmountCents
                })
            }
        ]
    },
    cancellationToken);
```

The local rule forwards the event to the audit account. The sending rule's execution role needs narrowly scoped `events:PutEvents` permission on the audit bus ARN.

On the receiving account, a rule can filter the originating account:

```json
{
  "account": ["111122223333"],
  "source": ["financial.repasse"],
  "detail-type": ["RepasseCompleted"]
}
```

Account ID is illustrative. The filter applies to events from that originating account, not every account in the organization.

**Architecture challenge:** What happens if the financial database commits successfully but publishing the event fails?

The financial operation succeeds, but the audit account may never receive the event.

A reliable solution is a **transactional outbox**:

```text
Aurora Transaction
    ├── Save financial movement
    └── Save outbox event
              │
            COMMIT
              │
      Outbox Publisher
              │
        EventBridge
              │
        Audit Account
```

The publisher retries failed sends, and the audit consumer uses `EventId` for idempotency. This avoids losing an event between a database commit and publishing, although duplicates remain possible.

## 4. Certification checkpoint

| Requirement | Architectural choice |
|--------|--------|
| Send to another AWS account | Event bus target |
| Authorize the sending rule | IAM execution role |
| Authorize incoming events | Destination resource policy |
| Restrict to an AWS organization | `aws:PrincipalOrgID` |
| Filter events by origin | Event pattern `account` |
| Recover failed target deliveries | Retry policy and SQS DLQ |
| Avoid losing events after DB commit | Transactional outbox |

**Key lesson:** Cross-account EventBridge architecture requires two independent security decisions: who is authorized to send events and who is authorized to receive them. Reliable financial processing additionally requires durable publishing and idempotent consumers.

Official reference: [AWS EventBridge cross-account event delivery](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-cross-account.html).

### Next topic to review

**AWS Certified Developer – Associate: AWS Step Functions — Standard vs Express Workflows, retries, error handling, and orchestration of .NET financial-processing services.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/19-eventbridge-routing-and-retries.md) · [Próxima](../dva-c02/21-step-functions-standard-vs-express.md)
