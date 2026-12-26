# Treino .NET/C# — Sessão 10: CLR, Thread Pool Starvation e diagnóstico de performance

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../seguranca/09-seguranca-avancada-em-asp-net-core-jwt-oauth-2-0-e-autorizacao.md) · [Próxima](../dados-e-consistencia/11-ef-core-em-alta-escala-e-otimizacao-de-consultas.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

(Nível avançado · Pleno → Sênior)

Duração: 20–25 minutos · .NET 8+ · ASP.NET Core · Runtime Diagnostics

**Objetivo:** identificar por que uma API pode apresentar latência elevada mesmo com CPU e memória aparentemente saudáveis, compreender o gerenciamento de threads pelo CLR e corrigir bloqueios que prejudicam a escalabilidade.

## 1. Cenário: API financeira lenta em produção

Uma API ASP.NET Core executada no EKS consulta contratos no Aurora e informações em um serviço externo.

Após uma publicação, o time observa:

| Métrica | Antes | Depois |
|--------|--------|--------|
| Throughput | 400 req/s | 160 req/s |
| Latência p99 | 180 ms | 3.200 ms |
| CPU | 35% | 22% |
| Memória | 650 MB | 700 MB |
| Thread Pool threads | 24 | 180 |
| Thread Pool queue length | 0 | 850 |

Valores hipotéticos para o exercício.

A primeira reação do time é aumentar a quantidade de pods.

Entretanto, existe um indício importante: **a quantidade de threads cresceu muito, enquanto a CPU permaneceu baixa**.

Isso pode indicar *Thread Pool starvation*.

## 2. Como o CLR executa trabalho concorrente

O CLR gerencia um conjunto de threads reutilizáveis, conhecido como Thread Pool, utilizado para executar diversos tipos de trabalho, incluindo continuações de operações assíncronas.

É fundamental distinguir três conceitos:

| Conceito | Responsabilidade |
|--------|--------|
| `Thread` | Recurso de execução do sistema operacional |
| `Task` | Representação de uma operação que pode ser concluída no futuro |
| `ThreadPool` | Gerenciamento e reutilização de threads para executar trabalho |

Uma `Task` não corresponde necessariamente a uma thread exclusiva.

Operação I/O assíncrona

A continuação pode executar em outra thread do pool. Não há garantia de reutilização da thread original.

Em uma operação naturalmente assíncrona, como `HttpClient.GetAsync`, a thread não precisa permanecer ocupada durante a espera de rede.

Já um bloqueio síncrono mantém a thread indisponível enquanto aguarda.

---

## 3. O antipadrão: Sync-over-Async

Durante a revisão do código, você encontra:

```csharp
public ContractDto GetContract(Guid id)
{
    var response = _httpClient
        .GetAsync($"/contracts/{id}")
        .GetAwaiter()
        .GetResult();

    response.EnsureSuccessStatusCode();

    return response.Content
        .ReadFromJsonAsync<ContractDto>()
        .GetAwaiter()
        .GetResult()!;
}
```

O método chama APIs assíncronas, mas bloqueia a thread esperando os resultados.

Isso é conhecido como **Sync-over-Async**.

O comportamento pode ser:

Quando o Thread Pool começa a saturar

```svg


![Diagrama da sessão 10](../assets/session-10-1.svg)


```

O runtime tenta compensar a indisponibilidade aumentando o número de threads. Desde .NET 6, existem heurísticas que aceleram essa compensação para determinados bloqueios de `Task`, mas isso não elimina o problema. 

### Implementação correta

```csharp
public async Task<ContractDto?> GetContractAsync(
    Guid id,
    CancellationToken ct)
{
    using var response = await _httpClient.GetAsync(
        $"/contracts/{id}",
        ct);

    response.EnsureSuccessStatusCode();

    return await response.Content
        .ReadFromJsonAsync<ContractDto>(
            cancellationToken: ct);
}
```

Agora a operação permanece assíncrona de ponta a ponta.

Isso não torna o serviço externo mais rápido, mas evita ocupar uma thread enquanto aguardamos a resposta.

---

## 4. Exercício de decisão arquitetural

O time identifica o bloqueio, mas apresenta quatro propostas para resolver o incidente.

**Qual solução você aprovaria como correção estrutural?**

[Verificar resposta]

---

## 5. Diagnóstico real com ferramentas .NET

Um engenheiro Sênior precisa conseguir confirmar a hipótese antes de alterar o código.

### Passo 1 — Observar os contadores

```bash
dotnet tool install --global dotnet-counters

dotnet-counters ps

dotnet-counters monitor \
  --process-id 1234 \
  --counters System.Runtime
```

Para .NET 8, os contadores de `System.Runtime` incluem indicadores de threads e tamanho da fila do Thread Pool. Em versões mais recentes, a apresentação e os nomes das métricas podem variar.

Procure a combinação:

| Indicador | Possível evidência |
|--------|--------|
| Thread count crescendo | Runtime tentando compensar bloqueios |
| Queue length elevada | Trabalho aguardando threads |
| CPU baixa | Threads esperando em vez de calcular |
| p99 crescente | Requisições esperando por execução |

Esses sinais indicam uma hipótese, não uma prova definitiva.

### Passo 2 — Inspecionar as stacks

```bash
dotnet tool install --global dotnet-stack

dotnet-stack report -p 1234
```

Procure stacks contendo chamadas como:

```text
Task.GetAwaiter().GetResult()
Task.Wait()
Task<T>.Result
ManualResetEventSlim.Wait()
SemaphoreSlim.Wait()
```

Se muitas threads estiverem bloqueadas nos mesmos métodos, você terá evidência mais forte da causa.

Para problemas intermitentes, `dotnet-trace` pode capturar o comportamento ao longo do tempo. O evento `WaitHandleWait`, introduzido no .NET 9, ajuda a investigar operações bloqueantes. 

Referência oficial: [Diagnosticar Thread Pool Starvation — Microsoft Learn](https://learn.microsoft.com/pt-br/dotnet/core/diagnostics/debug-threadpool-starvation).

---

## 6. Desafio prático: reproduzir e corrigir

Crie uma Minimal API com dois endpoints:

```csharp
var app = WebApplication.Create();

app.MapGet("/blocking", () =>
{
    Task.Delay(500)
        .GetAwaiter()
        .GetResult();

    return Results.Ok("completed");
});

app.MapGet("/async", async (
    CancellationToken ct) =>
{
    await Task.Delay(500, ct);

    return Results.Ok("completed");
});

app.Run();
```

`Task.Delay` simula uma espera; não representa uma chamada HTTP real. Use somente em ambiente de teste.

Execute um teste de carga local, mantendo o mesmo número de requisições concorrentes para os dois endpoints, e compare p95, p99, throughput, quantidade de threads e tamanho da fila do Thread Pool.

O comportamento esperado é que `/blocking` exija mais threads para sustentar alta concorrência. A diferença exata dependerá da máquina, da versão do runtime e da carga aplicada.

### Pergunta avançada

Agora considere que sua API utiliza um SDK legado que oferece **somente uma operação síncrona de I/O**.

Você não consegue simplesmente adicionar `await` a essa operação.

Qual desenho escolheria para impedir que esse SDK comprometa a capacidade de atendimento de toda a API?

Uma solução arquitetural possível é isolar o trabalho bloqueante em um Worker dedicado, com concorrência limitada e uma fila com capacidade controlada. Isso separa a capacidade do componente legado da capacidade de atendimento HTTP, embora introduza latência e complexidade operacional.

---

## 7. Principal aprendizado

A evolução de Pleno para Sênior exige compreender que **CPU baixa não significa capacidade disponível**.

Uma aplicação pode estar saturada porque suas threads estão bloqueadas, mesmo quando o processador está relativamente ocioso.

O raciocínio correto é:

**Sintoma → Métricas do runtime → Stacks → Identificação do bloqueio → Correção → Teste de carga comparativo.**

Na próxima sessão, avançaremos para um tema diferente: **EF Core em alta escala — tracking, `AsNoTracking`, compiled queries, paginação e otimização de consultas**. O objetivo será decidir quando otimizar o código C#, quando otimizar SQL e quando alterar o modelo de acesso a dados.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../seguranca/09-seguranca-avancada-em-asp-net-core-jwt-oauth-2-0-e-autorizacao.md) · [Próxima](../dados-e-consistencia/11-ef-core-em-alta-escala-e-otimizacao-de-consultas.md)
