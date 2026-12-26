# Treino .NET/C# — Sessão 4: Memória, GC e alocações no Hot Path

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../resiliencia-e-operacao/03-httpclient-connection-pooling-e-resiliencia.md) · [Próxima](../resiliencia-e-operacao/05-observabilidade-opentelemetry-e-diagnostico-de-latencia.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Nível:** Pleno → Sênior  
**Foco:** CLR, managed heap, Garbage Collector, gerações, LOH, allocation rate e performance.

Nas últimas sessões passamos por concorrência, DI/lifetimes e resiliência HTTP. Agora vamos olhar para outro gargalo comum: uma aplicação pode ter CPU disponível, banco saudável e baixa latência de rede, mas ainda sofrer picos de latência por **pressão de memória e GC**.

## Cenário

Um Worker recebe arquivos JSON do S3 com aproximadamente 20 MB e processa milhares deles:

```csharp
public async Task ProcessAsync(Stream stream, CancellationToken ct)
{
    using var reader = new StreamReader(stream);

    var json = await reader.ReadToEndAsync(ct);

    var transactions =
        JsonSerializer.Deserialize<List<Transaction>>(json);

    foreach (var transaction in transactions!)
    {
        await ProcessTransactionAsync(transaction, ct);
    }
}
```

Funcionalmente está correto.

Mas observe o que acontece:

```text
20 MB arquivo
   │
   ▼
string JSON ~20 MB
   │
   ▼
Desserialização
   │
   ├── Transaction
   ├── Transaction
   ├── strings
   ├── arrays
   └── List<Transaction>
```

Um arquivo de 20 MB pode gerar **bem mais que 20 MB de alocações**.

Com vários processamentos concorrentes:

```text
20 workers
 ×
dezenas de MB de alocações
 =
forte allocation pressure
```

E então entra o Garbage Collector.

---

## 1. O que o GC realmente resolve?

C# possui memória gerenciada:

```csharp
var payment = new Payment();
```

Normalmente você não executa algo equivalente a:

```text
free(payment)
```

O CLR acompanha objetos no **managed heap**, e o Garbage Collector recupera memória de objetos que deixaram de ser alcançáveis.

Simplificando:

```text
Roots
 │
 ├── variável ─────► Object A
 │
 └── variável ─────► Object B ───► Object C

Object D
Object E
```

`D` e `E` não são mais alcançáveis.

O GC pode recuperar essa memória.

Importante:

> GC não significa que objetos são coletados imediatamente após deixarem de ser usados.

O runtime decide quando uma coleta é necessária.

---

# 2. Por que existem gerações?

O GC explora uma observação extremamente importante:

> A maioria dos objetos criados em aplicações morre rapidamente.

O managed heap utiliza gerações:

```text
Gen 0
 │
 ├─ objetos recém-criados
 │
 └─ coleta frequente
 │
 ▼ sobreviventes

Gen 1
 │
 ▼ sobreviventes

Gen 2
 │
 └─ objetos de vida longa
```

Imagine:

```csharp
public decimal Calculate(Order order)
{
    var result = new CalculationResult();

    // ...

    return result.Total;
}
```

`CalculationResult` provavelmente terá vida curta.

Idealmente:

```text
aloca
  ↓
usa
  ↓
morre
  ↓
Gen 0 coleta
```

Gen 0 é relativamente barata.

O problema aparece quando muitos objetos sobrevivem.

```text
Gen 0
 ↓
sobrevive
 ↓
Gen 1
 ↓
sobrevive
 ↓
Gen 2
```

Coletas de gerações superiores são geralmente mais custosas.

---

# 3. LOH — Large Object Heap

Existe ainda outro detalhe importante.

Objetos grandes, aproximadamente **85.000 bytes ou mais**, normalmente são alocados no **Large Object Heap**.

Exemplo:

```csharp
var buffer = new byte[1_000_000];
```

Esse array possui aproximadamente 1 MB.

Portanto:

```text
byte[1 MB]
   │
   ▼
LOH
```

Agora volte ao nosso código:

```csharp
var json = await reader.ReadToEndAsync(ct);
```

Estamos criando uma enorme `string`.

Depois:

```csharp
JsonSerializer.Deserialize<List<Transaction>>(json);
```

criamos todo o object graph.

Com alta concorrência:

```text
Worker

Task 1 ──► 20 MB string
Task 2 ──► 20 MB string
Task 3 ──► 20 MB string
...
Task 20 ─► 20 MB string
```

Só essas strings podem representar centenas de MB de memória transitória.

---

# 4. Allocation rate importa tanto quanto memória utilizada

Suponha dois serviços.

**Serviço A**

```text
Heap = 500 MB
Allocation rate = 20 MB/s
```

**Serviço B**

```text
Heap = 300 MB
Allocation rate = 2 GB/s
```

Qual merece investigação?

É tentador olhar apenas:

```text
500 MB > 300 MB
```

e escolher A.

Mas B está criando e descartando memória numa velocidade enorme.

Isso força o GC a trabalhar constantemente:

```text
Aplicação
   │
   ├─ allocate
   ├─ allocate
   ├─ allocate
   ├─ allocate
   │
   ▼
   GC
   │
   ▼
allocate...
```

Consequentemente, uma aplicação pode ter memória aparentemente aceitável e ainda apresentar:

```text
CPU elevada
+
latência irregular
+
GC frequente
```

Por isso, em investigação de performance, **allocation rate** é uma métrica extremamente útil.

---

# 5. Melhorando nosso processamento

Em vez de:

```csharp
var json = await reader.ReadToEndAsync(ct);

var transactions =
    JsonSerializer.Deserialize<List<Transaction>>(json);
```

podemos desserializar diretamente do stream:

```csharp
var transactions =
    await JsonSerializer.DeserializeAsync<List<Transaction>>(
        stream,
        cancellationToken: ct);
```

Já eliminamos a enorme `string` intermediária.

Antes:

```text
Stream
  ↓
gigantic string
  ↓
object graph
```

Depois:

```text
Stream
  ↓
JsonSerializer
  ↓
object graph
```

Mas ainda temos outro problema:

```csharp
List<Transaction>
```

Se existirem 2 milhões de transações, estamos materializando tudo em memória.

Uma estratégia ainda melhor pode ser processamento incremental:

```csharp
await foreach (
    var transaction in JsonSerializer.DeserializeAsyncEnumerable<Transaction>(
        stream,
        cancellationToken: ct))
{
    if (transaction is null)
        continue;

    await ProcessTransactionAsync(transaction, ct);
}
```

Agora conceitualmente:

```text
20 MB JSON
     │
     ▼
   Stream
     │
     ▼
Transaction 1 → processa → libera
Transaction 2 → processa → libera
Transaction 3 → processa → libera
...
```

em vez de:

```text
20 MB
  ↓
carrega tudo
  ↓
List com milhares/milhões
  ↓
processa
```

Esse princípio aparece em muitos lugares:

```text
S3 Stream
CSV streaming
DbDataReader
IAsyncEnumerable<T>
System.IO.Pipelines
```

---

# 6. Cuidado: menos memória pode significar menos throughput

Aqui aparece uma decisão de nível Sênior.

Imagine que você altere:

```csharp
await foreach (var transaction in transactions)
{
    await ProcessAsync(transaction);
}
```

Agora existe apenas uma operação por vez.

Memória:

```text
excelente ✓
```

Throughput:

```text
possivelmente ruim
```

Você precisa combinar os conceitos das sessões anteriores:

```text
Streaming
    +
bounded concurrency
    +
backpressure
```

Arquiteturalmente:

```text
S3 Stream
    │
    ▼
Parser incremental
    │
    ▼
bounded buffer
    │
    ▼
N consumers
    │
    ├─ Process
    ├─ Process
    ├─ Process
    └─ Process
```

Em .NET, `Channel<T>` é uma ferramenta interessante para isso.

Por exemplo:

```csharp
var channel =
    Channel.CreateBounded<Transaction>(100);
```

Agora temos:

```text
Producer
   │
   ▼
┌──────────────────────┐
│ Channel capacity=100 │
└──────────────────────┘
   │
   ├── Consumer 1
   ├── Consumer 2
   ├── Consumer 3
   └── Consumer 4
```

Se os consumidores não acompanharem:

```text
Channel cheio
     │
     ▼
WriteAsync espera
     │
     ▼
Producer desacelera
```

Isso é **backpressure real aplicado dentro do processo**.

Perceba como os assuntos começam a se conectar:

```text
Streaming
    ↓
menos memória
    ↓
Channel<T>
    ↓
bounded buffer
    ↓
backpressure
    ↓
bounded concurrency
    ↓
proteção dos downstreams
```

---

# Exercício de decisão arquitetural

Um serviço recebe um CSV de **5 GB** contendo milhões de transações financeiras.

Um desenvolvedor implementa:

```csharp
var lines =
    await File.ReadAllLinesAsync(path);

var transactions =
    lines
        .Select(Parse)
        .ToList();

await Parallel.ForEachAsync(
    transactions,
    new ParallelOptions
    {
        MaxDegreeOfParallelism = 100
    },
    ProcessAsync);
```

Ele argumenta:

> “Temos 8 GB de memória no pod e `Parallel.ForEachAsync` deixa o processamento rápido.”

Você aprovaria?

---

## Solução comentada

Não para esse volume.

Temos três decisões problemáticas.

### 1. `ReadAllLinesAsync`

`Async` não significa:

```text
baixo consumo de memória
```

Ele evita bloquear uma thread durante determinadas operações de I/O.

Ainda estamos fazendo:

```text
5 GB arquivo
   │
   ▼
milhões de strings
   │
   ▼
memória
```

E o custo real pode superar bastante os 5 GB devido ao representation overhead dos objetos.

### 2. `.ToList()`

Criamos outra materialização completa.

Estamos pagando memória antes mesmo de iniciar efetivamente o processamento.

### 3. Concorrência 100

Por que 100?

Se cada operação fizer:

```text
Aurora
+
HTTP
+
DynamoDB
```

100 operações simultâneas podem simplesmente transferir o gargalo para os downstreams.

Um desenho mais robusto seria:

```text
5 GB CSV
    │
    ▼
FileStream
    │
    ▼
leitura linha a linha
    │
    ▼
Parse
    │
    ▼
bounded Channel<T>
capacity = N
    │
    ▼
consumers limitados
    │
    ▼
persistência
```

A memória passa a depender muito menos do tamanho total do arquivo.

Essa propriedade é extremamente valiosa:

```text
Arquivo 100 MB ─┐
Arquivo 5 GB ───┼──► memória aproximadamente controlada
Arquivo 50 GB ──┘
```

desde que o pipeline inteiro seja realmente incremental.

---

# Pergunta de nível Sênior

Você monitora um pod e encontra:

```text
Memory:           1.2 GB / 4 GB
CPU:              75%
Gen 0 collections: muito altas
Gen 2 collections: aumentando
Allocation rate:  1.8 GB/s
Request latency:  p50 = 40 ms
                  p99 = 850 ms
```

Reiniciar o pod reduz temporariamente o problema.

A conclusão:

> “É memory leak.”

é prematura.

Pode existir leak, mas também pode haver **allocation pressure** extrema.

Um leak tende conceitualmente a apresentar:

```text
live memory
     /
    /
   /
  /
tempo
```

porque objetos continuam alcançáveis.

Allocation pressure pode apresentar algo mais parecido com:

```text
allocate ↑↑↑
    │
    ▼
GC
    │
    ▼
libera
    │
    ▼
allocate ↑↑↑
```

Ou seja: memória sobe e desce, mas o runtime gasta recursos continuamente gerenciando objetos temporários.

Um Sênior deve separar:

**heap size** — quanto está vivo.

**allocation rate** — quão rápido estamos criando objetos.

**GC frequency/pause** — quanto trabalho o runtime está fazendo para recuperar memória.

---

## Desafio desta sessão

Você possui um arquivo de **10 GB**, mas seu pod tem limite de **512 MB**.

Cada item processado gera aproximadamente **20 KB de memória temporária**, e você deseja manter **20 processamentos concorrentes**.

Projete mentalmente:

```text
S3
 ↓
???
 ↓
???
 ↓
20 consumers
 ↓
Aurora
```

Seu objetivo é garantir que aumentar o arquivo de:

```text
10 GB → 100 GB
```

não aumente proporcionalmente o consumo de memória do processo.

A resposta deve envolver pelo menos:

**streaming + bounded buffer + bounded concurrency + backpressure**.

O ponto central desta sessão é este:

> **Performance em .NET não é simplesmente “usar menos memória”. É controlar a taxa de alocação, o tamanho do working set e a quantidade de trabalho simultaneamente em voo.**

Esse raciocínio prepara o próximo nível: diagnosticar isso em produção com **`dotnet-counters`, `dotnet-gcdump`, traces, métricas do runtime e OpenTelemetry**, distinguindo CPU saturation, GC pressure, memory leak e downstream latency.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../resiliencia-e-operacao/03-httpclient-connection-pooling-e-resiliencia.md) · [Próxima](../resiliencia-e-operacao/05-observabilidade-opentelemetry-e-diagnostico-de-latencia.md)
