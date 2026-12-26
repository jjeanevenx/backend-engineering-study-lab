# Treino .NET/C# — Sessão 16: Memória, GC e processamento eficiente com `Span<T>` e `ArrayPool<T>`

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](15-concorrencia-avancada-e-backpressure-com-channel-t.md) · [Próxima](../resiliencia-e-operacao/17-observabilidade-avancada-com-opentelemetry.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

Nível: Pleno avançado → Sênior · 20–25 minutos · .NET 8+ · Performance · AWS S3

**Objetivo:** reduzir alocações de memória em aplicações de alto volume, compreender o impacto do Garbage Collector e escolher corretamente entre `Span<T>`, `Memory<T>`, `ArrayPool<T>` e streaming.

Hoje vamos conectar conceitos do CLR a um cenário realista de processamento de arquivos financeiros, sem repetir os tópicos recentes de concorrência e arquitetura.

## 1. Cenário: processamento de arquivos de 1 GB no S3

Um Worker .NET recebe notificações do SQS indicando arquivos CSV armazenados no S3.

Cada arquivo contém aproximadamente 2 milhões de movimentos financeiros.

A implementação inicial é:

```csharp
var content = await File.ReadAllTextAsync(path, ct);

var lines = content.Split('\n');

foreach (var line in lines)
{
    var fields = line.Split(';');

    await ProcessAsync(fields, ct);
}
```

O código é simples, mas pode gerar uma quantidade muito elevada de alocações.

O problema não é apenas o tamanho do arquivo: `ReadAllTextAsync` cria uma string contendo todo o conteúdo, enquanto `Split` cria arrays e novas strings.

Com múltiplos arquivos simultâneos, a pressão sobre o GC pode crescer significativamente.

## 2. O que acontece no heap gerenciado?

O Garbage Collector do .NET utiliza gerações para organizar a coleta de objetos.

| Região | Característica |
|--------|--------|
| Gen 0 | Objetos novos e geralmente de vida curta |
| Gen 1 | Objetos que sobreviveram a coletas anteriores |
| Gen 2 | Objetos de vida mais longa |
| LOH | Large Object Heap, normalmente objetos com aproximadamente 85.000 bytes ou mais |

Objetos grandes, como strings e arrays extensos, podem ir diretamente para o LOH.

O LOH é coletado junto com a geração 2, e sua compactação não ocorre normalmente em todas as coletas.

Ciclo simplificado das alocações

Modelo conceitual: objetos grandes podem ser alocados diretamente no LOH; nem todos os objetos percorrem todas as gerações.

**Ponto importante:** o objetivo não é eliminar todas as alocações. É reduzir as alocações desnecessárias nos caminhos críticos, após identificar seu impacto com medições.

---

## 3. Primeira otimização: streaming

Antes de usar APIs de baixo nível, devemos evitar carregar o arquivo inteiro.

```csharp
await using var stream = File.OpenRead(path);

using var reader = new StreamReader(stream);

while (await reader.ReadLineAsync(ct) is { } line)
{
    await ProcessLineAsync(line, ct);
}
```

Essa implementação processa uma linha por vez e mantém o consumo de memória muito mais previsível.

Entretanto, cada linha ainda gera uma string.

Para muitos sistemas, essa solução já é suficiente. O passo seguinte só se justifica quando as medições indicam que as alocações por linha são relevantes.

## 4. Segunda otimização: `ReadOnlySpan<char>`

Considere um registro:

```text
12345;2026-11-17;1500.75;APPROVED
```

Em vez de utilizar:

```csharp
var fields = line.Split(';');
```

podemos trabalhar com fatias da string original:

```csharp
ReadOnlySpan<char> span = line.AsSpan();

int firstSeparator = span.IndexOf(';');

ReadOnlySpan<char> idSpan =
    span[..firstSeparator];

ReadOnlySpan<char> remaining =
    span[(firstSeparator + 1)..];
```

O `ReadOnlySpan<char>` representa uma região contígua de memória sem precisar copiar seu conteúdo.

Isso permite extrair campos sem criar novas strings.

Para converter um valor:

```csharp
if (!long.TryParse(idSpan, out var id))
{
    throw new FormatException("Invalid contract ID.");
}
```

### Uma restrição importante

`Span<T>` e `ReadOnlySpan<T>` são tipos especiais, com restrições de uso relacionadas à segurança de memória.

Em .NET 8/C# 12, não podemos manter um `Span<T>` atravessando um `await` em um método assíncrono.

Uma boa estratégia é separar parsing síncrono de operações assíncronas:

```csharp
public static ContractMovement Parse(string line)
{
    ReadOnlySpan<char> span = line.AsSpan();

    // Parsing síncrono, sem await.
    return ParseMovement(span);
}
```

Depois:

```csharp
var movement = Parse(line);

await repository.SaveAsync(movement, ct);
```

Isso também melhora a separação entre transformação de dados e persistência.

---

## 5. `Memory<T>` versus `Span<T>`

| Tipo | Principal uso |
|--------|--------|
| `Span<T>` | Acesso síncrono e eficiente a memória mutável |
| `ReadOnlySpan<T>` | Leitura síncrona sem cópia |
| `Memory<T>` | Representar memória que pode ser mantida em operações assíncronas |
| `ReadOnlyMemory<T>` | Representar memória somente leitura com suporte a uso assíncrono |

Por exemplo, uma API assíncrona pode receber:

```csharp
public async Task ProcessAsync(
    ReadOnlyMemory<byte> payload,
    CancellationToken ct)
{
    await SomeOperationAsync(ct);

    ReadOnlySpan<byte> span = payload.Span;

    ParseSynchronously(span);
}
```

O `ReadOnlyMemory<byte>` pode atravessar o `await`, enquanto o span é criado depois dele e utilizado em um trecho síncrono.

---

## 6. Terceira otimização: `ArrayPool<T>`

Imagine que precisamos de um buffer temporário de 64 KB para leitura.

Em vez de alocar um novo array a cada operação:

```csharp
var buffer = new byte[64 * 1024];
```

podemos reutilizar arrays:

```csharp
using System.Buffers;

byte[] buffer = ArrayPool<byte>.Shared.Rent(64 * 1024);

try
{
    // Utilizar o buffer.
}
finally
{
    ArrayPool<byte>.Shared.Return(
        buffer,
        clearArray: false);
}
```

O pool reduz alocações recorrentes, mas exige disciplina.

O array alugado pode ser maior que o tamanho solicitado. Além disso, seu conteúdo anterior não deve ser considerado inicializado ou seguro.

Depois de devolvê-lo ao pool, nenhuma operação deve continuar utilizando aquela referência.

Para dados sensíveis, considere limpar o buffer antes da devolução ou utilizar `clearArray: true`, entendendo que isso possui custo de CPU e não substitui outras medidas de proteção de dados.

---

# 7. Exercício de decisão arquitetural

Um Worker processa arquivos CSV de 1 GB e apresenta alto consumo de memória.

O time propõe substituir imediatamente todo o código por `Span<T>` e `ArrayPool<T>`.

**Qual decisão você tomaria primeiro?**

Substituir todas as strings por spans, independentemente das medições.

Implementar streaming e medir alocações, GC e throughput antes de otimizações adicionais.

Forçar `GC.Collect()` após cada mil registros.

Aumentar a memória dos pods e manter o processamento integral em memória.

[Ver solução comentada]

---

## 8. Diagnóstico: como medir o problema?

Utilize `dotnet-counters` para observar métricas de runtime:

```bash
dotnet-counters monitor \
  --process-id 1234 \
  --counters System.Runtime
```

Observe especialmente:

- Taxa de alocação.
- Tamanho do heap gerenciado.
- Frequência de coletas Gen 0, Gen 1 e Gen 2.
- Tempo de pausa associado ao GC.
- Tamanho do LOH e memória comprometida, conforme os contadores disponíveis na versão utilizada.

Para investigar quais métodos alocam mais, utilize ferramentas como `dotnet-trace`, PerfView ou um profiler de memória.

Atenção: crescimento de memória residente não significa automaticamente vazamento de memória. O runtime pode manter segmentos reservados ou comprometidos para reutilização.

---

## 9. Desafio prático de aprofundamento

Crie um benchmark comparando três estratégias para processar um CSV de 100 MB:

| Estratégia | Implementação |
|--------|--------|
| A | `ReadAllTextAsync` + `Split` |
| B | `StreamReader.ReadLineAsync` + `Split` |
| C | `StreamReader.ReadLineAsync` + parsing com `ReadOnlySpan<char>` |

Meça tempo total, bytes alocados, quantidade de coletas GC e throughput em registros por segundo.

Use `BenchmarkDotNet` para microbenchmarks de parsing e um teste separado de ponta a ponta para medir leitura, parsing e persistência. Isso evita confundir ganhos de CPU com gargalos de I/O.

**Desafio adicional:** implemente um parser que valide quantidade de colunas, formato de datas, valores decimais com cultura explícita e linhas inválidas sem interromper todo o processamento.

O parser não deve reter referências ao buffer de leitura depois que ele for reutilizado.

## Principal aprendizado

A evolução para Sênior exige distinguir otimizações estruturais de micro-otimizações.

**Streaming** resolve o problema de manter arquivos inteiros na memória.

**`Span<T>`** reduz cópias e alocações durante operações síncronas.

**`Memory<T>`** permite representar regiões de memória em fluxos assíncronos.

**`ArrayPool<T>`** permite reutilizar buffers, mas exige controle rigoroso de propriedade e tempo de vida.

A decisão correta começa com medições e termina com testes que comprovem o ganho sem comprometer a integridade dos dados.

**Próxima sessão:** observabilidade avançada com OpenTelemetry — traces distribuídos, métricas, logs estruturados e correlação entre API, SQS, Worker e banco de dados, incluindo propagação de contexto e controle de cardinalidade.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](15-concorrencia-avancada-e-backpressure-com-channel-t.md) · [Próxima](../resiliencia-e-operacao/17-observabilidade-avancada-com-opentelemetry.md)
