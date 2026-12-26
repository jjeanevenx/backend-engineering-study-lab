# Treino .NET/C# — Sessão 23: CLR, Garbage Collector e gerenciamento avançado de memória

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../dados-e-consistencia/22-performance-avancada-com-ef-core-e-acesso-a-dados.md) · [Próxima](24-concorrencia-avancada-e-internals-de-async-await.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

10/12/2026  35 minutos  Pleno avançado → Sênior

**Tecnologias:** .NET 8+, C#, CLR, Kubernetes, EKS, SQS, BenchmarkDotNet e ferramentas de diagnóstico.

**Objetivo:** compreender o gerenciamento de memória do runtime, identificar memory leaks, reduzir alocações desnecessárias e diagnosticar problemas de memória em aplicações distribuídas.

Na sessão anterior, estudamos performance com EF Core e acesso a dados. Hoje vamos aprofundar o que acontece dentro do runtime quando materializamos objetos, processamos mensagens e manipulamos grandes volumes de dados.

**Pergunta central:** por que uma aplicação .NET pode sofrer com falta de memória mesmo possuindo um Garbage Collector?

---

## 1. Cenário: incidente de produção

Imagine um Worker .NET responsável pela reconciliação de empréstimos consignados, consumindo mensagens do SQS e executando em um cluster EKS.

Após algumas horas de funcionamento, os pods começam a reiniciar.

Limite de memória do pod

# 2 GiB

Memória antes do restart

# 1,99 GiB

Utilização de CPU

# 34%

Tempo gasto em GC

# 28%

### Comportamento da memória durante o incidente


**Dados ilustrativos do gráfico:**

| time | Memória do pod | Limite do container |
| --- | --- | --- |
| 08:00 | 320 | 2048 |
| 08:30 | 520 | 2048 |
| 09:00 | 780 | 2048 |
| 09:30 | 1050 | 2048 |
| 10:00 | 1340 | 2048 |
| 10:30 | 1690 | 2048 |
| 11:00 | 2038 | 2048 |
| 11:05 | 340 | 2048 |
| 11:30 | 590 | 2048 |
| 12:00 | 850 | 2048 |
| 12:30 | 1190 | 2048 |
| 13:00 | 1570 | 2048 |
| 13:30 | 2040 | 2048 |
| 13:35 | 330 | 2048 |





Telemetria hipotética de crescimento de memória seguido por reinicializações.

A equipe sugere aumentar o limite de memória para 4 GiB.

Entretanto, antes de aprovar essa alteração, precisamos determinar se estamos diante de um memory leak, excesso de alocações, fragmentação, retenção de objetos, memória nativa ou concorrência excessiva.

---

## 2. Como funciona o CLR

O Common Language Runtime é o ambiente de execução responsável por diversos mecanismos fundamentais do .NET.

**Código C#**

Classes, structs, métodos e expressões

**Roslyn Compiler**

Compilação para IL e metadados

### Common Language Runtime

**Sistema operacional e hardware**

Esse fluxo representa a execução tradicional com JIT. Existem também estratégias como ReadyToRun e Native AOT.

Conhecer o CLR permite compreender problemas que não são evidentes apenas pela leitura do código C#.

## 3. Stack versus Heap

Uma simplificação frequentemente ensinada é que value types ficam na Stack e reference types ficam no Heap.

Essa afirmação não é universalmente correta.

Representação conceitual. O JIT pode utilizar registradores e outras otimizações de armazenamento.

Considere:

```csharp
public sealed class LoanContract
{
    public long Id { get; set; }
    public decimal Balance { get; set; }
}

var contract = new LoanContract
{
    Id = 100,
    Balance = 1500m
};
```

Embora `long` e `decimal` sejam value types, seus valores estão armazenados dentro do objeto `LoanContract`, que normalmente está no managed heap.

| Stack | Managed Heap |
|--------|--------|
| Associada à execução de uma thread | Compartilhado pelas threads do processo |
| Contém frames de execução | Contém objetos gerenciados |
| Liberação associada ao fluxo de execução | Memória recuperada pelo GC |
| Espaço relativamente limitado | Capacidade maior, sujeita a limites |

**Conceito avançado:** a localização de um valor depende de seu contexto de armazenamento, e não exclusivamente de sua classificação como value type ou reference type.

---

## 4. Garbage Collector e gerações

O GC utiliza uma estratégia geracional baseada na observação de que muitos objetos possuem vida curta.

Objetos que sobrevivem às coletas podem ser promovidos para gerações superiores.

| Geração | Característica | Exemplos |
|--------|--------|--------|
| Gen 0 | Objetos de vida curta | DTOs, objetos temporários |
| Gen 1 | Geração intermediária | Objetos que sobrevivem a coletas iniciais |
| Gen 2 | Objetos de vida longa | Singletons, caches, estruturas persistentes |

Coletas de Gen 2 geralmente envolvem mais trabalho do que coletas de Gen 0. Entretanto, o custo efetivo depende do volume de objetos vivos, configuração do GC e comportamento da aplicação.

### As regiões do managed heap

| Região | Significado | Finalidade |
|--------|--------|--------|
| SOH | Small Object Heap | Objetos menores |
| LOH | Large Object Heap | Objetos com aproximadamente 85.000 bytes ou mais |
| POH | Pinned Object Heap | Objetos alocados especificamente para permanecer fixos na memória |

O LOH é coletado juntamente com Gen 2 e normalmente não é compactado em todas as coletas.

Objetos fixados com mecanismos tradicionais de pinning também não são automaticamente transferidos para o POH.

### Simulador de promoção de objetos

Objetos inicialmente alocados

> Exercício manual: varie o valor de 10000 a 500000 (passo 10000).

Sobrevivência após Gen 0

**%**

> Exercício manual: varie o valor de 1 a 100.

Sobrevivência após Gen 1

**%**

> Exercício manual: varie o valor de 1 a 100.

---

Modelo didático simplificado. Não representa todos os mecanismos de promoção e coleta do CLR.

---

## 5. LOH e processamento de grandes volumes

Considere um Worker que baixa arquivos financeiros do S3.

```csharp
public async Task ProcessAsync(
    Stream source,
    CancellationToken ct)
{
    using var memory = new MemoryStream();

    await source.CopyToAsync(memory, ct);

    byte[] content = memory.ToArray();

    await ProcessContentAsync(content, ct);
}
```

Se cada arquivo possui 20 MiB, essa implementação pode manter simultaneamente o buffer interno do `MemoryStream` e a cópia criada por `ToArray()`.

Com múltiplas operações concorrentes, o consumo cresce rapidamente.

### Simulador de pressão de memória

Tamanho de cada arquivo

**MiB**

> Exercício manual: varie o valor de 1 a 100.

Operações concorrentes

> Exercício manual: varie o valor de 1 a 100.

Cópias simultâneas por arquivo

> Exercício manual: varie o valor de 1 a 4.

Memória base da aplicação

**MiB**

> Exercício manual: varie o valor de 100 a 1000 (passo 50).

---

Consumo total estimado

0 MiB

Limite: 2.048 MiB

Margem de memória

Concorrência máxima teórica

O limite teórico não deve ser utilizado como configuração segura de produção.

Esse cenário conecta gerenciamento de memória, concorrência, backpressure e dimensionamento de infraestrutura.

Mesmo sem memory leak, a aplicação pode sofrer um OOMKill.

## 6. ArrayPool — reutilização de buffers

Em vez de alocar um novo array a cada operação:

```csharp
byte[] buffer = new byte[65536];
```

Podemos utilizar `ArrayPool<T>`.

```csharp
using System.Buffers;

public async Task ProcessAsync(
    Stream source,
    CancellationToken ct)
{
    const int bufferSize = 64 * 1024;

    byte[] buffer = ArrayPool<byte>.Shared
        .Rent(bufferSize);

    try
    {
        int bytesRead;

        while ((bytesRead = await source.ReadAsync(
            buffer.AsMemory(0, bufferSize), ct)) > 0)
        {
            await ProcessChunkAsync(
                buffer.AsMemory(0, bytesRead),
                ct);
        }
    }
    finally
    {
        ArrayPool<byte>.Shared.Return(
            buffer,
            clearArray: true);
    }
}
```

### O que essa implementação melhora?

- Reutiliza buffers entre operações.
- Reduz a necessidade de alocar novos arrays.
- Evita carregar o arquivo inteiro em memória.
- Garante a devolução do buffer mesmo quando ocorre uma exceção.
- Solicita a limpeza do array devolvido ao pool, importante quando manipulamos dados sensíveis.

### Cuidados de produção

O array retornado por `Rent()` pode ser maior que o solicitado. Além disso, seu conteúdo inicial não deve ser considerado zerado.

Depois de devolver um buffer, a aplicação não pode continuar utilizando suas referências.

O método `ProcessChunkAsync()` também não pode reter o buffer após seu processamento, pois ele será reutilizado na próxima leitura.

Para arquivos CSV, JSON ou registros de tamanho variável, é necessário preservar registros que atravessam a fronteira entre dois chunks.

**ArrayPool reduz alocações, mas não elimina a necessidade de controlar concorrência.**

---

## 7. Span, Memory e processamento sem cópias

Considere a extração de um identificador de instituição financeira.

### Implementação convencional

```csharp
public static int ParseInstitution(string line)
{
    string institution = line.Substring(0, 3);

    return int.Parse(institution);
}
```

`Substring()` normalmente cria uma nova string nesse cenário.

### Implementação otimizada

```csharp
public static int ParseInstitution(string line)
{
    ReadOnlySpan<char> institution =
        line.AsSpan(0, 3);

    return int.Parse(institution);
}
```

#### Substring — cria uma cópia

---

#### ReadOnlySpan — acessa a memória existente

| Tipo | Característica | Pode sobreviver a um `await`? |
|--------|--------|--------|
| `Span<T>` | Visão mutável de memória contígua | Não |
| `ReadOnlySpan<T>` | Visão somente leitura | Não |
| `Memory<T>` | Representação de memória armazenável | Sim |
| `ReadOnlyMemory<T>` | Representação somente leitura | Sim |
| `ArrayPool<T>` | Reutilização de arrays | Sim, respeitando a propriedade do buffer |

Em C# 12, existem restrições adicionais ao uso de ref structs em métodos assíncronos. C# 13 flexibiliza algumas delas, mas um `Span<T>` continua não podendo permanecer vivo através de um ponto de suspensão.

---

## 8. Boxing e alocações invisíveis

Boxing ocorre quando um value type é convertido para `object` ou, em determinados contextos, para uma interface.

```csharp
int movementId = 123;

object boxed = movementId;
```

Essa operação normalmente cria um objeto no managed heap.

Considere:

```csharp
var movements = new List<object>();

for (int i = 0; i < 1_000_000; i++)
{
    movements.Add(i);
}
```

Uma alternativa mais adequada:

```csharp
var movements = new List<int>();

for (int i = 0; i < 1_000_000; i++)
{
    movements.Add(i);
}
```

A coleção genérica evita o boxing dos valores nesse cenário.

### Outras fontes comuns de alocação

| Operação | Possível consequência |
|--------|--------|
| `string.Split()` | Arrays e novas strings |
| `Substring()` | Novas strings |
| `ToList()` | Materialização de coleções |
| Closures | Objetos para capturar variáveis |
| Boxing | Objetos adicionais no heap |
| Serialização | Buffers e objetos intermediários |
| Logging com `params object[]` | Arrays e possível boxing |

Essas operações não são necessariamente ruins. A prioridade deve ser otimizar caminhos críticos cuja frequência e custo foram medidos.

---

## 9. Memory leaks em aplicações gerenciadas

O Garbage Collector recupera objetos que não estão mais acessíveis a partir das raízes do GC.

Ele não sabe se um objeto acessível ainda possui utilidade para o negócio.

### Exemplo: Singleton com retenção ilimitada

```csharp
public sealed class MovementCache
{
    private readonly ConcurrentDictionary<
        Guid, FinancialMovement> _movements = new();

    public void Add(FinancialMovement movement)
    {
        _movements.TryAdd(
            movement.Id,
            movement);
    }
}
```

Registro:

```csharp
services.AddSingleton<MovementCache>();
```

Se novos movimentos forem adicionados continuamente, sem remoção ou expiração, os objetos permanecerão acessíveis.

**GC Root**

Service Provider da aplicação

**MovementCache — Singleton**

**ConcurrentDictionary**

Enquanto a cadeia de referências permanecer acessível, os objetos não serão recuperados pelo GC.

### Simulador de crescimento de um cache ilimitado

Novos objetos por segundo

> Exercício manual: varie o valor de 10 a 1000 (passo 10).

Tamanho estimado por objeto

**KiB**

> Exercício manual: varie o valor de 1 a 20.

Tempo de execução

**horas**

> Exercício manual: varie o valor de 1 a 24.

---

Objetos retidos

Memória teórica acumulada

# GiB

Desconsidera overhead adicional do dicionário e assume objetos únicos, sem expiração ou remoção. A aplicação pode falhar muito antes de atingir esse volume.

### Solução: cache limitado

```csharp
using Microsoft.Extensions.Caching.Memory;

public sealed class MovementCache : IDisposable
{
    private readonly MemoryCache _cache = new(
        new MemoryCacheOptions
        {
            SizeLimit = 10_000
        });

    public void Add(FinancialMovement movement)
    {
        _cache.Set(
            movement.Id,
            movement,
            new MemoryCacheEntryOptions()
                .SetSize(1)
                .SetAbsoluteExpiration(
                    TimeSpan.FromMinutes(5)));
    }

    public void Dispose()
    {
        _cache.Dispose();
    }
}
```

Nesse exemplo, o limite representa uma quantidade lógica de entradas, não bytes.

Para informações financeiras, também é necessário avaliar a tolerância a dados desatualizados, invalidação, isolamento por tenant e necessidade real do cache.

---

## 10. Server GC versus Workstation GC

| Característica | Workstation GC | Server GC |
|--------|--------|--------|
| Foco típico | Responsividade | Throughput |
| Heaps | Normalmente um | Múltiplos, conforme configuração |
| Consumo de recursos | Geralmente menor | Pode ser maior |
| Aplicação típica | Desktop e processos menores | Servidores e Workers |
| Execução em containers | Avaliar recursos | Avaliar recursos |

O Server GC não é automaticamente a melhor escolha para todos os microsserviços.

Em containers com poucos recursos de CPU e memória, é importante comparar o comportamento real das duas configurações.

Exemplo no `.csproj`:

```xml
<PropertyGroup>
    <ServerGarbageCollection>true</ServerGarbageCollection>
    <ConcurrentGarbageCollection>true</ConcurrentGarbageCollection>
</PropertyGroup>
```

O Background GC pode realizar parte do trabalho de coleta de Gen 2 concorrentemente à execução da aplicação, mas ainda existem fases que exigem suspensão de threads gerenciadas.

### GC Heap Hard Limit

Também é possível configurar um limite para o heap gerenciado.

Exemplo ilustrativo de `runtimeconfig.json`:

```json
{
  "runtimeOptions": {
    "configProperties": {
      "System.GC.Server": true,
      "System.GC.HeapHardLimitPercent": 65
    }
  }
}
```

Em um ambiente com limite de memória reconhecido de 2 GiB, 65% corresponde a aproximadamente 1,3 GiB.

Isso não significa que o processo inteiro estará limitado a 1,3 GiB. O processo também consome memória para stacks, código JIT, bibliotecas nativas, buffers e outras estruturas.

Não adote esse percentual sem testes de carga.

---

## 11. Diagnóstico de memória em produção

Uma habilidade importante para evolução a Sênior é distinguir sintomas de causas.

| Sintoma | Hipótese a investigar |
|--------|--------|
| Heap cresce continuamente após coletas | Retenção de objetos |
| Heap oscila intensamente | Alta taxa de alocação |
| Gen 2 aumenta frequentemente | Objetos de vida longa ou pressão de memória |
| LOH cresce | Grandes arrays, strings ou buffers |
| Working set cresce, mas heap permanece estável | Memória nativa, stacks ou memória comprometida |
| CPU baixa e muitos objetos pendentes | Concorrência I/O-bound excessiva |
| OOMKill no Kubernetes | Limite de memória do container atingido |

### Etapa 1 — Monitorar o runtime

```bash
dotnet-counters monitor \
  --process-id 1234 \
  --counters System.Runtime
```

Observe métricas como allocation rate, tamanho do heap, frequência de coletas, working set e tempo gasto no GC.

### Etapa 2 — Capturar informações do heap

```bash
dotnet-gcdump collect \
  --process-id 1234 \
  --output worker.gcdump
```

Um GC dump permite investigar tipos de objetos e referências. Sua coleta pode induzir uma coleta completa e impactar temporariamente a aplicação.

### Etapa 3 — Capturar um dump do processo

```bash
dotnet-dump collect \
  --process-id 1234 \
  --output worker.dmp
```

Análise:

```bash
dotnet-dump analyze worker.dmp
```

Dentro da ferramenta:

```text
dumpheap -stat
dumpheap -type FinancialMovement
gcroot <object-address>
eeheap -gc
```

O comando `gcroot` ajuda a identificar por que determinado objeto continua acessível.

### Etapa 4 — Investigar o Kubernetes

```bash
kubectl describe pod reconciliation-worker
```

```bash
kubectl top pods
```

```bash
kubectl logs reconciliation-worker --previous
```

Procure evidências de `OOMKilled`, reinicializações, consumo de memória e mensagens anteriores à falha.

Dumps de aplicações financeiras podem conter credenciais, tokens e dados pessoais. A coleta, transferência, armazenamento e análise precisam respeitar os controles de segurança da organização.

---

## 12. Exercício de decisão arquitetural

Você é responsável técnico por um Worker de reconciliação financeira e recebe os seguintes indicadores:

| Indicador | Resultado |
|--------|--------|
| Limite do container | 2 GiB |
| Managed Heap | 1,5 GiB |
| Objetos `FinancialMovement` | 450.000 |
| Objetos retidos por Singleton | 420.000 |
| CPU | 30% |
| Reinicializações | 6 por dia |
| Mensagens SQS pendentes | 80.000 |

O time precisa estabilizar a aplicação sem comprometer o processamento financeiro.

**Qual estratégia você defenderia?**

Executar GC.Collect() a cada 100 mensagens processadas.

Aumentar o limite de memória para 8 GiB e manter o cache atual.

Investigar as GC Roots, corrigir a retenção no Singleton, limitar o cache e validar o resultado sob carga.

Aumentar a quantidade de pods e a concorrência de processamento.

Substituir Server GC por Workstation GC sem modificar o código.

[Ver solução comentada]

---

## 13. Laboratório prático com BenchmarkDotNet

Vamos comparar a estratégia de parsing com `Substring()` e `Span<T>`.

Crie um projeto:

```bash
dotnet new console -n MemoryEngineeringLab
cd MemoryEngineeringLab
dotnet add package BenchmarkDotNet
```

Substitua o conteúdo de `Program.cs`:

```csharp
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

BenchmarkRunner.Run<ParsingBenchmark>();

[MemoryDiagnoser]
public class ParsingBenchmark
{
    private const string Movement =
        "001123456789202612100000015000";

    [Benchmark(Baseline = true)]
    public int UsingSubstring()
    {
        return int.Parse(
            Movement.Substring(0, 3));
    }

    [Benchmark]
    public int UsingSpan()
    {
        return int.Parse(
            Movement.AsSpan(0, 3));
    }
}
```

Execute em modo Release:

```bash
dotnet run -c Release
```

### Métricas que você deve analisar

| Métrica | Significado |
|--------|--------|
| Mean | Tempo médio de execução |
| Error | Margem de erro estatística |
| StdDev | Desvio padrão |
| Ratio | Comparação com o baseline |
| Gen0 | Frequência normalizada de coletas Gen 0 |
| Allocated | Bytes alocados por operação |

Espera-se que a implementação com `Span<T>` evite a alocação da substring intermediária. A diferença real de latência deve ser determinada pelo benchmark.

### Calculadora de impacto das alocações

Operações por segundo

> Exercício manual: varie o valor de 1000 a 100000 (passo 1000).

Alocação anterior por operação

**bytes**

> Exercício manual: varie o valor de 16 a 1024 (passo 16).

Alocação otimizada por operação

**bytes**

> Exercício manual: varie o valor de 0 a 1024 (passo 16).

---

Alocação anterior

# MiB/s

Alocação otimizada

# MiB/s

Redução de alocações

Diferença acumulada por dia

# GiB

Volume acumulado de alocações evitadas, não quantidade de RAM permanentemente economizada. Substitua os valores ilustrativos pelos resultados do benchmark.

---

## 14. Desafio avançado — Memory Engineering Lab

Implemente um Worker que simule o processamento de 500 mil movimentos financeiros.

Compare três versões:

| Versão | Estratégia |
|--------|--------|
| V1 | Materialização integral e cache ilimitado |
| V2 | Batches limitados, cache com expiração e concorrência controlada |
| V3 | Streaming, ArrayPool, Span e concorrência controlada |

Utilize o mesmo volume de dados, ambiente e regras de negócio nas três versões.

**Progresso do laboratório**

## %

de 10 critérios concluídos.

### Critérios de aceitação

| Indicador | Meta proposta |
|--------|--------|
| Processamento incorreto | Zero |
| Movimentos perdidos | Zero |
| OOMKill durante o teste | Zero |
| Redução de alocações | Pelo menos 50% |
| Redução do pico de memória | Pelo menos 40% |
| Throughput | Igual ou superior ao baseline |
| Memória após aquecimento | Sem crescimento ilimitado |

Essas metas são objetivos experimentais, não garantias de desempenho.

---

## 15. Teste de conhecimento

### CLR e gerenciamento de memória

/5

---

## 16. Treino de comunicação técnica

Imagine que sua liderança pergunte:

*Por que não podemos simplesmente aumentar a memória dos pods para resolver as reinicializações?*

Formule uma resposta de até 30 segundos, apresentando evidência, causa, risco e recomendação.

**Resposta de referência:**

> Identificamos que a aplicação mantém centenas de milhares de objetos referenciados por um Singleton, impedindo que o Garbage Collector recupere essa memória. Aumentar o limite dos pods pode reduzir temporariamente as reinicializações, mas não elimina a causa. Recomendo corrigir a retenção, limitar a concorrência e validar o comportamento sob carga. Isso reduz o risco operacional e evita custos recorrentes de infraestrutura.

## 17. Evolução de Pleno para Sênior

| Engenheiro Pleno | Engenheiro Sênior |
|--------|--------|
| Conhece Stack e Heap | Compreende o comportamento do runtime |
| Utiliza o Garbage Collector | Analisa alocações, retenção e fragmentação |
| Cria arrays e coleções | Avalia reutilização e propriedade da memória |
| Implementa caches | Define limites, expiração e invalidação |
| Utiliza async/await | Relaciona concorrência ao orçamento de memória |
| Aumenta recursos dos pods | Diagnostica a causa da saturação |
| Investiga logs | Analisa counters, traces e dumps |
| Otimiza código | Valida performance sem comprometer o negócio |

## 18. Material complementar

**Microsoft — Fundamentals of Garbage Collection**

Gerações, alocação, compactação e funcionamento do GC.

[Estudar documentação](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals)

---

**Microsoft — Large Object Heap**

Objetos grandes, fragmentação e implicações de performance.

[Estudar documentação](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/large-object-heap)

---

**Microsoft — Memory e Span**

Gerenciamento eficiente de buffers e propriedade da memória.

[Estudar documentação](https://learn.microsoft.com/en-us/dotnet/standard/memory-and-spans/)

---

**Microsoft — Debug a memory leak in .NET**

Investigação prática de memory leaks.

[Estudar documentação](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-memory-leak)

---

**Microsoft — GC Runtime Configuration**

Configurações de heap, Server GC e limites de memória.

[Estudar documentação](https://learn.microsoft.com/en-us/dotnet/core/runtime-config/garbage-collector)

---

**.NET Runtime — Garbage Collector Internals**

Documentação interna do runtime para aprofundamento avançado.

[Estudar código e arquitetura](https://github.com/dotnet/runtime/blob/main/docs/design/coreclr/botr/garbage-collection.md)

---

**Principal aprendizado da sessão:** o Garbage Collector gerencia a recuperação da memória, mas a aplicação continua responsável pelo ciclo de vida dos objetos, pela propriedade dos buffers e pelo controle dos recursos consumidos.

Os cenários e valores são ilustrativos. Os exemplos não foram compilados nem executados nesta sessão.

### Próxima sessão — 15/12/2026

**Concorrência avançada e internals de async/await.**

Vamos aprofundar:

- Async State Machine e geração de código pelo compilador.
- Thread Pool Starvation.
- `Task<T>` versus `ValueTask<T>`.
- `Interlocked`, `Volatile` e Memory Barriers.
- `Channel<T>` e bounded concurrency.
- Race conditions e sincronização.
- Dimensionamento de Workers SQS com KEDA.
- Diagnóstico de aplicações com CPU baixa e latência elevada.

O próximo nível será conectar os conhecimentos de memória, runtime e concorrência para projetar Workers de alto throughput com consumo previsível de recursos.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../dados-e-consistencia/22-performance-avancada-com-ef-core-e-acesso-a-dados.md) · [Próxima](24-concorrencia-avancada-e-internals-de-async-await.md)
