## Treino .NET/C# — Sessão 1: `async/await`, Thread Pool e escalabilidade

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Próxima](../arquitetura-e-ddd/02-di-lifetimes-e-concorrencia.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Nível:** Pleno → Sênior  
**Cenário:** API ASP.NET Core de alta concorrência  
**Objetivo:** entender por que código assíncrono não significa simplesmente “executar em outra thread”.

Imagine um endpoint que consulta três serviços:

```csharp
public async Task<ResumoCliente> ObterResumoAsync(
    string clienteId,
    CancellationToken ct)
{
    var cliente = await _clienteApi.ObterAsync(clienteId, ct);
    var contratos = await _contratoApi.ObterAsync(clienteId, ct);
    var pagamentos = await _pagamentoApi.ObterAsync(clienteId, ct);

    return new ResumoCliente(cliente, contratos, pagamentos);
}
```

Cada chamada demora aproximadamente **200 ms** e é independente das demais.

### O problema

Apesar de usar `async/await`, as operações continuam sequenciais:

```text
Cliente      200 ms
                 ↓
Contratos    200 ms
                 ↓
Pagamentos   200 ms

Total ≈ 600 ms
```

`await` não significa paralelismo. Quando a operação de I/O ainda não terminou, o método pode devolver o controle ao runtime e a thread que estava atendendo a requisição fica disponível para outro trabalho.

Por isso, em aplicações ASP.NET Core, `async` é especialmente importante para operações **I/O-bound** como HTTP, banco de dados, S3 e chamadas de rede.

Uma implementação melhor para operações realmente independentes é iniciar as três antes de aguardar:

```csharp
public async Task<ResumoCliente> ObterResumoAsync(
    string clienteId,
    CancellationToken ct)
{
    var clienteTask =
        _clienteApi.ObterAsync(clienteId, ct);

    var contratosTask =
        _contratoApi.ObterAsync(clienteId, ct);

    var pagamentosTask =
        _pagamentoApi.ObterAsync(clienteId, ct);

    await Task.WhenAll(
        clienteTask,
        contratosTask,
        pagamentosTask);

    return new ResumoCliente(
        await clienteTask,
        await contratosTask,
        await pagamentosTask);
}
```

Agora aproximadamente:

```text
Cliente      ───────── 200 ms
Contratos    ───────── 200 ms
Pagamentos   ───────── 200 ms

             ↑ simultaneamente

Total ≈ 200 ms + overhead
```

Mas existe uma distinção importante: **concorrência não é necessariamente paralelismo**. Essas operações podem estar simultaneamente pendentes sem três threads permanecerem ocupadas durante os 200 ms.

---

## Pergunta de nível Sênior

Um desenvolvedor encontra lentidão nesse endpoint e propõe:

```csharp
var clienteTask = Task.Run(() =>
    _clienteApi.ObterAsync(clienteId, ct));

var contratosTask = Task.Run(() =>
    _contratoApi.ObterAsync(clienteId, ct));

var pagamentosTask = Task.Run(() =>
    _pagamentoApi.ObterAsync(clienteId, ct));

await Task.WhenAll(
    clienteTask,
    contratosTask,
    pagamentosTask);
```

Ele argumenta:

> "`Task.Run` coloca cada operação em uma thread diferente, então nossa API terá mais performance."

Você aprovaria esse código?

Pense na resposta antes de continuar.

---

### Solução comentada

Para esse cenário, **não**.

`Task.Run` é principalmente uma ferramenta para colocar trabalho síncrono/CPU-bound no Thread Pool. As chamadas HTTP já possuem APIs naturalmente assíncronas.

Adicionar `Task.Run` introduz trabalho desnecessário no Thread Pool:

```text
Request
   │
   ▼
Thread Pool
   │
   ├── Task.Run ──► HTTP async ──► espera I/O
   ├── Task.Run ──► HTTP async ──► espera I/O
   └── Task.Run ──► HTTP async ──► espera I/O
```

Em baixa carga isso pode parecer inofensivo. Sob centenas ou milhares de requisições concorrentes, pode contribuir para **Thread Pool starvation**, aumentar context switches e piorar latência.

O fluxo desejável é simplesmente:

```text
Request
   │
   ▼
HTTP async
   │
   ├──────────── espera I/O
   │
thread liberada
   │
   ▼
continuação quando I/O terminar
```

Essa diferença é fundamental para raciocinar sobre escalabilidade em .NET.

### Regra mental

```text
I/O-bound
HTTP / DB / S3 / arquivos async
        ↓
      async/await


CPU-bound
compressão / cálculo / transformação pesada
        ↓
paralelismo controlado
```

Mesmo no segundo caso, usar `Task.Run` dentro de uma API não deve ser automático. Trabalho CPU-bound pesado frequentemente merece processamento assíncrono fora do request, por exemplo:

```text
API
 │
 ▼
SQS
 │
 ▼
.NET Worker
 │
 ▼
processamento CPU-bound
```

Isso permite controlar concorrência, backpressure e escalabilidade independentemente da API.

---

## Armadilha adicional

Considere:

```csharp
var tasks = clientes.Select(async cliente =>
{
    return await _clienteApi.ObterAsync(cliente.Id, ct);
});

var resultados = await Task.WhenAll(tasks);
```

Para **10 clientes**, provavelmente aceitável.

Para **100.000 clientes**, isso pode iniciar uma quantidade enorme de operações simultaneamente.

O problema deixa de ser somente `async/await` e passa a ser **bounded concurrency**.

Uma alternativa:

```csharp
await Parallel.ForEachAsync(
    clientes,
    new ParallelOptions
    {
        MaxDegreeOfParallelism = 20,
        CancellationToken = ct
    },
    async (cliente, cancellationToken) =>
    {
        await ProcessarAsync(cliente, cancellationToken);
    });
```

Aqui existe uma decisão explícita:

```text
100.000 itens
      │
      ▼
máximo 20 simultâneos
      │
      ▼
serviço externo
```

Um engenheiro Sênior precisa pensar não apenas:

> "Esse código é assíncrono?"

mas:

> "Qual é o comportamento desse código quando o volume aumenta 100×?"

Essa segunda pergunta muda completamente decisões arquiteturais.

---

## Exercício prático

Você possui um Worker .NET consumindo mensagens de uma fila. Cada mensagem exige:

```text
1. Buscar contrato no Aurora        ~80 ms
2. Consultar API externa            ~300 ms
3. Gravar resultado no DynamoDB     ~40 ms
```

Você recebe **500 mensagens por segundo**.

Escolha mentalmente entre:

**A**

```csharp
foreach (var message in messages)
    await ProcessAsync(message);
```

**B**

```csharp
await Task.WhenAll(
    messages.Select(ProcessAsync));
```

**C**

Concorrência limitada + batching + backpressure.

### Resposta

Em produção, **C tende a ser o desenho apropriado**.

A é segura em termos de concorrência, mas provavelmente subutiliza recursos.

B maximiza concorrência sem necessariamente respeitar capacidade de downstreams.

C permite definir explicitamente:

```text
SQS
 │
 ▼
batch
 │
 ▼
bounded concurrency
 │
 ├── Aurora
 ├── API externa
 └── DynamoDB
```

O número correto — 10, 20, 50, 100 etc. — não deveria ser escolhido arbitrariamente. Deve considerar latência, connection pool, limites da API externa, CPU/memória, throughput desejado e métricas em produção.

Esse é um exemplo importante da diferença entre código **funcionalmente correto** e um sistema **operacionalmente sustentável**.

### Desafio para aprofundamento

Implemente conceitualmente um `BackgroundService` que consome SQS e mantém no máximo **20 mensagens sendo processadas simultaneamente**, propagando `CancellationToken` corretamente e sem usar `Task.Run`.

Depois tente responder:

**Se cada processamento demora em média 500 ms, qual throughput teórico máximo um único pod conseguiria com concorrência 20?**

A primeira aproximação é:

\[
Throughput \approx \frac{concorrência}{latência}
=\frac{20}{0,5}
=\mathbf{40\ mensagens/s}
\]

Isso conecta `async/await` diretamente a **capacity planning**. Nas próximas sessões, podemos elevar o nível conectando esse mesmo cenário a Thread Pool starvation, `SocketsHttpHandler`/connection pooling, `SemaphoreSlim`, Channels, GC, KEDA e dimensionamento de pods.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Próxima](../arquitetura-e-ddd/02-di-lifetimes-e-concorrencia.md)
