## AWS Practice #7 — Developer Associate

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/06-security-groups-and-nacls.md) · [Próxima](../saa-c03/08-route-53-routing-policies.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

Previous session was Solutions Architect, so today switches to **AWS Certified Developer – Associate**.

**Focus:** Lambda execution environment reuse, cold starts, and efficient .NET initialization.

### Scenario 1 — AWS SDK client creation

A .NET Lambda writes to DynamoDB. The developer does this inside the handler:

```csharp
public async Task Handler(Request request, ILambdaContext context)
{
    using var dynamoDb = new AmazonDynamoDBClient();

    await dynamoDb.PutItemAsync(...);
}
```

The function executes thousands of times per hour.

Which approach is generally better?

**A.** Keep creating the client inside every invocation.  
**B.** Initialize the SDK client outside the handler and reuse it across invocations.  
**C.** Create one DynamoDB client for every `PutItem`.  
**D.** Store the client in `/tmp`.

**Answer: B.**

A Lambda execution environment can process multiple invocations. Objects initialized outside the handler can therefore be reused when AWS reuses that environment.

Conceptually:

```text
Cold start
    ↓
Initialize runtime
    ↓
Create AmazonDynamoDBClient
    ↓
Handler #1
    ↓
Handler #2
    ↓
Handler #3
```

rather than repeatedly:

```text
Handler
 ↓
create client
 ↓
request
 ↓
dispose
```

This is especially relevant to .NET because AWS SDK clients are designed to be reused and can reuse underlying HTTP connections.

The same principle applies to `HttpClient`: don't create and dispose a new client for every request.

---

### Scenario 2 — Where should expensive initialization happen?

Your Lambda needs configuration data that changes only occasionally. Loading it requires an expensive initialization step.

You currently do:

```csharp
public async Task<Response> Handler(Request request)
{
    var configuration = await LoadConfigurationAsync();

    return await ProcessAsync(request, configuration);
}
```

What optimization should you consider?

**Move reusable initialization outside the handler**, provided the data can safely be cached for the lifetime of the execution environment.

```text
Execution environment initialization
           ↓
     load reusable data
           ↓
     ┌─────┴─────┐
     ↓           ↓
Invocation 1  Invocation 2
```

But notice the architectural trade-off: execution environments can remain alive for some time.

Therefore don't cache data indefinitely if the application requires every invocation to observe immediately changing configuration.

The exam concept is:

> Initialize reusable resources outside the handler, but don't assume the execution environment lives forever.

---

### Scenario 3 — `/tmp`

Your Lambda downloads a 150 MB reference file from S3. Multiple invocations running in the **same execution environment** may need the same file.

Which optimization is reasonable?

**A.** Store the file permanently in Lambda memory across every Lambda instance.  
**B.** Cache the file under `/tmp` and reuse it when available.  
**C.** Write it into the Lambda deployment package during execution.  
**D.** Assume `/tmp` is shared between all concurrent Lambda environments.

**Answer: B.**

The `/tmp` directory belongs to the execution environment and may survive environment reuse.

You can implement:

```text
Invocation
    ↓
/tmp/reference.dat exists?
    │
 ┌──┴──┐
yes    no
 │      │
use   S3 GetObject
        │
       /tmp
```

But don't use `/tmp` as your durable system of record.

Another Lambda environment won't necessarily have that cached file:

```text
Environment A              Environment B
/tmp/file ✓                /tmp/file ✗
```

S3 remains the durable source.

---

### Scenario 4 — Cold-start investigation

An API uses:

```text
API Gateway
     ↓
.NET Lambda
     ↓
DynamoDB
```

Most requests take **40 ms**, but some first requests against new execution environments take substantially longer.

The team proposes increasing DynamoDB provisioned capacity.

Would that necessarily solve the problem?

**No.**

The symptom points toward initialization/cold-start latency rather than database throughput.

Analyze the request path:

```text
New execution environment

runtime initialization
        +
application initialization
        +
dependency initialization
        +
handler execution
```

For .NET, application startup can include DI registration, configuration loading, assembly/JIT work, and initialization of dependencies.

Useful optimizations can include:

```text
reduce unnecessary startup work
          +
reuse SDK/HTTP clients
          +
avoid expensive initialization per invocation
          +
consider provisioned concurrency when latency requirements justify it
```

This connects directly to the previous Developer session:

```text
Provisioned concurrency
        ↓
pre-initialized execution environments
        ↓
reduce cold-start exposure
```

But it shouldn't automatically be your first solution. First identify what initialization is expensive.

---

### .NET architecture connection

Suppose you have:

```csharp
public class Function
{
    private static readonly HttpClient HttpClient = new();

    private readonly IAmazonSQS _sqs;
    private readonly IAmazonDynamoDB _dynamoDb;

    public Function()
    {
        _sqs = new AmazonSQSClient();
        _dynamoDb = new AmazonDynamoDBClient();
    }

    public async Task Handler(SQSEvent request)
    {
        // process messages
    }
}
```

Think of the Lambda lifecycle approximately as:

```text
              COLD START
                  │
                  ↓
          construct Function
                  │
          initialize clients
                  │
                  ↓
             Handler()
                  │
                  ↓
             Handler()
                  │
                  ↓
             Handler()
                  │
                  ↓
       environment eventually removed
```

Not:

```text
new Function
   ↓
Handler
   ↓
destroy everything
```

after every invocation.

That distinction explains why reusable dependencies outside invocation-specific code matter.

### Certification checkpoint

Map the requirement to the concept:

```text
Reduce repeated SDK initialization
→ reuse AWS SDK clients

Reuse outbound HTTP connections
→ reuse HttpClient

Temporary environment-local caching
→ /tmp

Durable object storage
→ S3

Reduce cold-start latency for
latency-sensitive workloads
→ provisioned concurrency

Invocation-specific information
→ handler-local state

Reusable initialization
→ initialization outside handler
```

One final trap: **environment reuse is an optimization opportunity, not a correctness guarantee**.

Your function must still work correctly when AWS creates a completely new execution environment. If correctness requires something to survive between invocations, persist it in an appropriate external service rather than relying on static variables, memory, or `/tmp`.

**Next topic to review: DynamoDB read consistency, conditional writes, optimistic concurrency, and atomic counters.**

---

[Índice geral](../../README.md) · [AWS](../README.md) · [Anterior](../saa-c03/06-security-groups-and-nacls.md) · [Próxima](../saa-c03/08-route-53-routing-policies.md)
