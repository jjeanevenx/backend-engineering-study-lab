## AWS Practice #8 — Solutions Architect Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/07-lambda-cold-starts-and-reuse.md) · [Próxima](../dva-c02/09-dynamodb-conditional-writes.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

Previous session was Developer Associate, so today switches to **Solutions Architect Associate**.

**Focus:** Route 53 routing policies and high-availability DNS design.

### Scenario 1 — Active/passive disaster recovery

A banking API runs primarily in `us-east-1`. A smaller standby environment exists in `us-west-2`.

Requirements:

- send all normal traffic to `us-east-1`;
- automatically direct users to `us-west-2` when the primary endpoint is unhealthy;
- return traffic to the primary after health is restored.

Which Route 53 policy fits best?

**A.** Weighted  
**B.** Latency-based  
**C.** Failover  
**D.** Geolocation

**Answer: C — Failover routing.**

The topology is:

```text
                 Route 53
                    │
               Health Check
                    │
          ┌─────────┴─────────┐
          ↓                   ↓
       PRIMARY             SECONDARY
     us-east-1             us-west-2
        ALB                   ALB
```

Failover routing is designed for **active/passive** architectures.

The important exam signal is not merely "multiple Regions." It's:

> Primary endpoint + standby endpoint + health-based failover.

---

### Scenario 2 — Gradual deployment

You are migrating a .NET API from version 1 to version 2.

You initially want approximately:

```text
v1 → 90%
v2 → 10%
```

and later:

```text
v1 → 50%
v2 → 50%
```

Which policy should you use?

**Answer: Weighted routing.**

For example:

```text
api.example.com

      Route 53
      /      \
 weight 90   weight 10
    ↓            ↓
   ALB-v1       ALB-v2
```

This can support traffic shifting, migrations, and certain canary-style deployment strategies.

A common mistake would be choosing latency-based routing. Latency routing answers:

> Which configured AWS Region currently provides lower latency to this client?

Weighted routing answers:

> How should DNS responses be distributed according to configured weights?

Those are different requirements.

---

### Scenario 3 — Global application

Your ASP.NET Core application runs in:

```text
São Paulo → sa-east-1
Virginia  → us-east-1
Frankfurt → eu-central-1
```

You want users generally directed toward the AWS Region that provides them with the lowest network latency.

Which policy?

**A.** Geolocation  
**B.** Latency-based  
**C.** Failover  
**D.** Weighted

**Answer: B — Latency-based routing.**

Conceptually:

```text
                  Route 53
                 /    |    \
                /     |     \
               ↓      ↓      ↓
           São Paulo Virginia Frankfurt
```

Don't confuse **latency** with **geography**.

Geolocation routing selects responses based on where the DNS query originates geographically.

Latency-based routing selects among configured AWS Regions based on measured network latency.

If a requirement says:

> European users must use the European endpoint because of a business/data-location rule

that points more toward **geolocation**.

If it says:

> Send users to the Region offering the lowest latency

that points toward **latency-based** routing.

---

### Scenario 4 — Architecture trap

Consider:

```text
Route 53 Failover
       │
 ┌─────┴─────┐
 ↓           ↓
ALB-A       ALB-B
Primary     Secondary
```

A developer says:

> "Now we have zero-downtime failover because Route 53 immediately moves every existing connection."

What's wrong with that statement?

Route 53 operates at the **DNS layer**.

Clients resolve:

```text
api.example.com
       ↓
DNS response
       ↓
endpoint
```

Changing the DNS response doesn't migrate an already-established TCP/HTTP connection from one ALB to another.

DNS caching and TTL also matter when reasoning about how quickly clients observe changed DNS answers.

This distinction is important when designing disaster recovery: **DNS failover is not connection migration**.

---

### .NET/AWS architecture connection

Suppose your financial API evolves into:

```text
                        Route 53
                           │
                     Failover policy
                      /           \
                     /             \
                    ↓               ↓
              PRIMARY REGION   DR REGION
                    │               │
                   ALB             ALB
                    │               │
                 EKS/.NET        EKS/.NET
                    │               │
                 database        database
```

Route 53 solves only part of the problem.

If traffic fails over successfully but the secondary Region doesn't have the required data, credentials, secrets, queues, or database state, your application still isn't operational.

So distinguish:

```text
DNS availability
      ≠
application availability
      ≠
data availability
```

For Solutions Architect questions, evaluate the **entire dependency chain**, not just the component explicitly mentioned.

### Certification checkpoint

Memorize the requirement rather than just the service name:

```text
"90% here, 10% there"
→ Weighted

"Lowest network latency"
→ Latency-based

"Primary + disaster-recovery endpoint"
→ Failover

"Route based on user's geographic location"
→ Geolocation

"Several healthy IP resources returned by DNS"
→ Multi-Value Answer

"One resource / basic DNS response"
→ Simple
```

A useful exam technique is to highlight the requirement word:

**percentage** → Weighted  
**latency** → Latency-based  
**primary/secondary** → Failover  
**location** → Geolocation

Then verify that the rest of the scenario doesn't introduce another constraint that changes the architecture.

**Next topic to review: AWS disaster-recovery strategies — Backup & Restore, Pilot Light, Warm Standby, and Multi-Site Active/Active.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../dva-c02/07-lambda-cold-starts-and-reuse.md) · [Próxima](../dva-c02/09-dynamodb-conditional-writes.md)
