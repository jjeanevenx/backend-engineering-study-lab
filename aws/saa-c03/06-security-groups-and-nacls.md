## AWS Practice #6 — Solutions Architect Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/05-lambda-concurrency-and-sqs-scaling.md) · [Próxima](../dva-c02/07-lambda-cold-starts-and-reuse.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

The previous session focused on Developer Associate, so this one switches to **Solutions Architect Associate**.

**Focus:** Security Groups vs Network ACLs, statefulness, and VPC traffic control.

### Scenario 1 — SG or NACL?

Your architecture is:

```text
Internet
   ↓
  ALB
   ↓
.NET API on EKS
   ↓
Aurora MySQL
```

The database must accept MySQL traffic **only from the application**, not from arbitrary resources in the VPC.

Which is the strongest design?

**A.** Aurora SG: allow TCP 3306 from `10.0.0.0/16`  
**B.** Aurora SG: allow TCP 3306 from the EKS application's Security Group  
**C.** NACL: allow TCP 3306 from the entire private subnet  
**D.** Aurora SG: allow TCP 3306 from `0.0.0.0/0`

**Answer: B.**

Security Groups can reference other Security Groups.

Conceptually:

```text
ALB-SG
  │ 443
  ↓
APP-SG
  │ 3306
  ↓
DB-SG
```

Instead of saying:

> Anything from `10.0.0.0/16` can reach MySQL.

you're expressing:

> Resources associated with the permitted application SG can initiate the allowed database traffic.

This is much closer to least privilege and is a common SAA exam pattern.

---

### Scenario 2 — Stateful vs stateless

Your EC2 Security Group contains:

```text
Inbound:
TCP 443 ← 203.0.113.10/32
```

There is no explicit outbound rule for the client's ephemeral destination port.

Can response traffic still return for the established connection?

**Yes**, assuming the connection was allowed by the SG.

Security Groups are **stateful**.

```text
Client ──443──→ EC2
Client ←response─ EC2
```

Return traffic associated with an allowed connection is automatically permitted by the Security Group.

Now compare that with a Network ACL.

NACLs are **stateless**, so you need to reason about both directions independently.

Remember:

```text
Security Group
→ stateful

Network ACL
→ stateless
```

---

### Scenario 3 — Explicit DENY

A security team wants to block a particular source CIDR at the subnet boundary.

They try:

```text
Security Group

ALLOW 443 from 0.0.0.0/0
DENY  443 from 198.51.100.0/24
```

What's wrong?

Security Groups don't support explicit **DENY** rules.

They contain allow rules.

A Network ACL supports both:

```text
Rule 100
DENY 198.51.100.0/24

Rule 200
ALLOW 0.0.0.0/0
```

NACL rules are evaluated by rule number, starting with the lowest number, until a matching rule is found.

This creates another exam distinction:

```text
SG
→ allow rules
→ stateful
→ resource/ENI level

NACL
→ allow + deny
→ stateless
→ subnet level
```

---

### Scenario 4 — The ephemeral-port trap

Consider:

```text
Client
   │
 HTTPS
   ↓
ALB
```

The subnet NACL allows:

```text
Inbound:
TCP 443
```

but outbound rules are extremely restrictive and don't permit the required return traffic.

Users report connection failures.

Why can this happen even though inbound `443` is allowed?

Because NACLs are **stateless**.

The connection conceptually looks like:

```text
client:53042 → ALB:443
```

The response travels:

```text
ALB:443 → client:53042
```

`53042` is an example of an **ephemeral client port**.

The NACL must permit the required traffic in both directions.

This is one reason AWS exam questions involving NACLs frequently mention:

- inbound rules;
- outbound rules;
- ephemeral ports.

---

## .NET/AWS application

Suppose your financial backend uses:

```text
                  Internet
                     ↓
                    ALB
                     ↓
                  .NET API
                     ↓
                     SQS
                     ↓
               .NET Worker
                  /     \
                 /       \
              Aurora    external provider API
```

A good security model doesn't rely on one giant rule such as:

```text
10.0.0.0/16 → allow everything
```

Instead, think in terms of **communication relationships**:

```text
ALB-SG
   │
   │ HTTPS/application port
   ↓
API-SG
   │
   │ required internal port
   ↓
internal services
```

For Aurora:

```text
WORKER-SG
     │
     │ TCP 3306
     ↓
AURORA-SG
```

The application's network permissions then reflect the architecture.

This also makes architecture reviews easier because you can reason:

> Who needs to initiate communication with whom, over which protocol and port?

rather than merely asking whether two IP ranges can communicate.

---

### Certification checkpoint

When you see an exam requirement, translate it:

```text
"Allow traffic from another application tier"
→ Security Group reference

"Block this specific CIDR"
→ NACL can provide explicit DENY

"Filter traffic at subnet boundary"
→ NACL

"Return traffic automatically allowed"
→ Security Group / stateful

"Configure inbound and outbound independently"
→ NACL / stateless

"Database accessible only from application tier"
→ DB Security Group referencing application SG
```

One subtle point: **Security Groups and NACLs don't replace routing**.

You can have:

```text
SG    ✓
NACL  ✓
```

and still have no connectivity because:

```text
Route Table ✗
```

For SAA troubleshooting questions, mentally evaluate the network path in layers:

```text
DNS
 ↓
Route
 ↓
NACL
 ↓
Security Group
 ↓
Application
```

That prevents the common mistake of assuming every connectivity problem is a Security Group problem.

**Next topic to review: Amazon Route 53 routing policies — Simple, Weighted, Latency-based, Failover, Geolocation, Geoproximity, and Multi-Value Answer.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/05-lambda-concurrency-and-sqs-scaling.md) · [Próxima](../dva-c02/07-lambda-cold-starts-and-reuse.md)
