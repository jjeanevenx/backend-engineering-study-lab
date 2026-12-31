# Treino .NET/C# — Sessão 28: EF Core avançado e performance de acesso a dados

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../arquitetura-e-ddd/27-ddd-avancado-invariantes-e-aggregate-design.md) · [Próxima](../resiliencia-e-operacao/29-diagnostico-avancado-de-incidentes-em-producao.md)

> Material de estudo; exemplos fictícios e trechos didáticos não executados. Simuladores interativos foram adaptados para exercícios estáticos com exemplos ilustrativos; widgets sem conteúdo exportado foram assinalados.

29/12/2026  40–50 minutos  Avançado — Sênior

**Stack:** C#, .NET 8+, EF Core, Aurora MySQL, ASP.NET Core, OpenTelemetry e xUnit.

**Objetivo:** identificar, diagnosticar e corrigir gargalos de acesso a dados, compreendendo os custos de execução tanto no runtime do .NET quanto no banco de dados.

Nas sessões anteriores, estudamos consistência distribuída, Outbox, Inbox, Saga e modelagem de Aggregates com DDD. Hoje vamos conectar essas decisões arquiteturais aos custos reais de persistência.

**Pergunta central:** por que uma aplicação .NET pode apresentar latência elevada, consumo excessivo de memória e baixa escalabilidade mesmo utilizando consultas assíncronas e um banco de dados com baixa utilização de CPU?

---

## 1. Cenário: incidente de performance em produção

Imagine uma API fictícia responsável por consultar contratos de empréstimos, parcelas, movimentos financeiros e resultados de reconciliação.

Após um aumento no volume de operações, a equipe identifica uma degradação significativa.

| Indicador | Valor hipotético | Meta / limite |
|---|---:|---:|
| Contratos armazenados | 5 milhões | — |
| Requisições por segundo | 300 | — |
| Latência p95 | 2.400 ms | 200 ms |
| Memória por pod | 1,8 GB | 2 GB |

Todos os indicadores desta sessão representam um cenário hipotético de laboratório.

A equipe também observa aumento das alocações de memória, frequência do Garbage Collector, espera por conexões e reinicializações ocasionais dos pods.

A primeira proposta é aumentar a quantidade de réplicas no EKS.

Entretanto, antes de escalar horizontalmente, precisamos descobrir se a aplicação está utilizando seus recursos de maneira eficiente.

---

## 2. O ciclo de execução de uma consulta EF Core

Quando executamos:

```csharp
var contracts = await dbContext.Contracts
    .Where(x => x.Status == ContractStatus.Active)
    .ToListAsync(ct);
```

O trabalho não se limita à execução de um comando SQL.

Cada etapa possui um custo computacional ou operacional.

| Etapa | Possível gargalo |
|--------|--------|
| Query compilation | Expressões dinâmicas e baixa reutilização do cache |
| Connection pool | Saturação das conexões |
| Database execution | Full scans, locks e índices inadequados |
| Network transfer | Volume excessivo de dados |
| Materialization | Alocações de objetos |
| Change Tracker | Memória, snapshots e detecção de alterações |
| Serialization | CPU e alocações adicionais |

Um engenheiro sênior precisa identificar em qual etapa o gargalo está ocorrendo antes de propor uma solução.

---

## 3. Change Tracker: o custo invisível do EF Core

O Change Tracker acompanha as entidades carregadas pelo `DbContext` e permite identificar alterações que precisam ser persistidas.

```csharp
var contract = await dbContext.Contracts
    .SingleAsync(x => x.Id == contractId, ct);

contract.Amortize(amount);

await dbContext.SaveChangesAsync(ct);
```

Nesse cenário, o tracking é útil porque estamos executando uma operação de escrita.

O EF Core trabalha com estados como `Detached`, `Unchanged`, `Added`, `Modified` e `Deleted` (representação estática).

Entretanto, quando uma consulta é exclusivamente de leitura, o tracking frequentemente representa trabalho desnecessário.

### Tracking versus No Tracking

```csharp
// Tracking habilitado por padrão
var contracts = await dbContext.Contracts
    .ToListAsync(ct);
```

```csharp
// Consulta exclusivamente de leitura
var contracts = await dbContext.Contracts
    .AsNoTracking()
    .ToListAsync(ct);
```

O `AsNoTracking()` evita que as entidades retornadas sejam registradas no Change Tracker.

| Característica | Tracking | No Tracking |
|--------|--------|--------|
| Rastreamento de alterações | Sim | Não |
| Persistência automática de alterações via SaveChanges | Sim | Não |
| Identity Resolution | Sim | Não, por padrão |
| Overhead de rastreamento | Presente | Reduzido |
| Uso típico | Commands | Queries |

### Identity Resolution

Imagine uma consulta que retorna 100 parcelas pertencentes ao mesmo contrato.

Uma consulta com tracking pode reutilizar a mesma instância da entidade `Contract` para diferentes resultados.

Uma consulta sem tracking pode materializar múltiplas instâncias quando a mesma entidade aparece repetidamente.

Existe uma terceira alternativa:

```csharp
var installments = await dbContext.Installments
    .AsNoTrackingWithIdentityResolution()
    .Include(x => x.Contract)
    .ToListAsync(ct);
```

Ela utiliza um mecanismo temporário de identity resolution, sem registrar os resultados no Change Tracker principal do contexto.

**Trade-off:** identity resolution também possui custo. A escolha depende do formato dos resultados, da repetição de entidades e da necessidade de atualização posterior.

---

## 4. Projection: não carregue dados que você não utiliza

Considere um endpoint que precisa retornar apenas o identificador, o saldo e o status de cada contrato.

### Implementação ineficiente

```csharp
var contracts = await dbContext.Contracts
    .AsNoTracking()
    .ToListAsync(ct);

return contracts.Select(x => new ContractDto(
    x.Id,
    x.OutstandingBalance,
    x.Status));
```

O problema é que a materialização ocorre antes da projeção.

O banco pode retornar todas as colunas mapeadas, mesmo que a API utilize apenas três.

### Implementação otimizada

```csharp
public sealed record ContractDto(
    long Id,
    decimal OutstandingBalance,
    ContractStatus Status);
```

```csharp
var contracts = await dbContext.Contracts
    .AsNoTracking()
    .Where(x => x.Status == ContractStatus.Active)
    .Select(x => new ContractDto(
        x.Id,
        x.OutstandingBalance,
        x.Status))
    .ToListAsync(ct);
```

Agora o EF Core pode traduzir a projeção para uma consulta SQL equivalente a:

```sql
SELECT
    id,
    outstanding_balance,
    status
FROM contracts
WHERE status = 'Active';
```

### Impacto estimado na transferência de dados

**Exercício estático:** varie o número de registros (1.000–100.000), o tamanho completo (512–8.192 bytes) e a projeção (32–512 bytes).

| Exemplo | Registros | Bytes/registro | Volume estimado |
|---|---:|---:|---:|
| Completo | 10.000 | 2.048 | 19,53 MiB |
| Projeção | 10.000 | 128 | 1,22 MiB |

Redução = 1 − 128/2.048 = 93,75%. Fórmula: `registros × bytes / 1.048.576`.

Modelo teórico baseado no tamanho médio dos registros. Exclui overhead do protocolo, compressão e representação dos objetos no CLR.

A projeção pode reduzir tráfego de rede, materialização, consumo de memória, pressão sobre o GC e custo de serialização.

Uma consulta que projeta exclusivamente valores escalares para um DTO também não precisa rastrear entidades, mesmo sem `AsNoTracking()`.

---

## 5. N+1 Query Problem

O N+1 ocorre quando uma consulta inicial retorna N registros e consultas adicionais são executadas individualmente para cada registro.

```csharp
var contracts = await dbContext.Contracts
    .AsNoTracking()
    .Take(100)
    .ToListAsync(ct);

foreach (var contract in contracts)
{
    var installments = await dbContext.Installments
        .Where(x => x.ContractId == contract.Id)
        .ToListAsync(ct);

    Process(contract, installments);
}
```

Nesse exemplo, teremos uma consulta para os contratos e outras 100 consultas para suas parcelas.

Cada consulta adicional introduz outro round trip entre a aplicação e o banco.

### Alternativa com projeção

```csharp
var contracts = await dbContext.Contracts
    .AsNoTracking()
    .OrderBy(x => x.Id)
    .Take(100)
    .Select(x => new
    {
        x.Id,
        x.OutstandingBalance,

        PendingInstallments = x.Installments
            .Count(i => i.Status ==
                InstallmentStatus.Pending)
    })
    .ToListAsync(ct);
```

Dependendo do provider e da tradução da expressão, o banco pode calcular a quantidade de parcelas pendentes dentro da própria consulta SQL.

### Simulador de latência N+1

**Exercício estático:** varie contratos (10–1.000), round trip (1–30 ms) e execução média (1–20 ms).

| Exemplo idealizado | Consultas | Rede + execução | Latência |
|---|---:|---:|---:|
| N+1, N=100 | 101 | 5 + 2 ms | 707 ms |
| Consulta única | 1 | 5 + 2 ms | 7 ms |

Simulação sequencial simplificada. Uma consulta agregada pode possuir custo de execução superior ao de uma consulta individual.

### Por que não utilizar Task.WhenAll?

```csharp
await Task.WhenAll(
    contracts.Select(contract =>
        dbContext.Installments
            .Where(x => x.ContractId == contract.Id)
            .ToListAsync(ct)));
```

Essa implementação não é segura.

O `DbContext` não suporta múltiplas operações concorrentes sobre a mesma instância.

Mesmo utilizando contextos independentes, paralelizar centenas de consultas pode saturar o connection pool e aumentar a pressão sobre o banco.

**Concorrência não corrige uma estratégia ineficiente de acesso a dados.**

---

## 6. Cartesian Explosion

Outro problema aparece quando carregamos múltiplas coleções relacionadas no mesmo nível.

```csharp
var contracts = await dbContext.Contracts
    .Include(x => x.Installments)
    .Include(x => x.FinancialMovements)
    .ToListAsync(ct);
```

Imagine que cada contrato possua 24 parcelas e 50 movimentos financeiros.

O SQL gerado com JOINs pode retornar 1.200 combinações para um único contrato.

![Explosão cartesiana: 24 parcelas vezes 50 movimentos resultam em 1.200 linhas](../assets/session-28-1.svg)

O EF Core pode reconstruir corretamente o grafo de entidades, mas o banco e a rede já suportaram o custo das combinações.

### Split Queries

```csharp
var contracts = await dbContext.Contracts
    .AsNoTracking()
    .Include(x => x.Installments)
    .Include(x => x.FinancialMovements)
    .AsSplitQuery()
    .ToListAsync(ct);
```

O EF Core pode executar consultas separadas para a entidade principal e suas coleções.

**Exercício estático:** varie contratos (10–1.000), parcelas (1–120) e movimentos (1–200).

| Modelo | Cálculo para 100 contratos, 24 parcelas e 50 movimentos | Linhas |
|---|---|---:|
| Single Query | 100 × 24 × 50 | 120.000 |
| Split Query | 100 × (1 + 24 + 50) | 7.500 |

Razão: 16×.

Modelo com duas coleções irmãs, cardinalidades uniformes e sem filtros adicionais.

### Trade-offs

| Single Query | Split Query |
|--------|--------|
| Menos comandos SQL | Mais comandos SQL |
| Pode multiplicar linhas | Reduz multiplicação cartesiana |
| Menos round trips nesse cenário | Mais round trips |
| Pode transferir dados redundantes | Pode exigir buffering adicional |
| Consistência de uma única instrução | Pode observar estados diferentes entre consultas |

Se houver alterações concorrentes durante uma Split Query, as diferentes consultas podem observar estados distintos. Uma transação com isolamento adequado pode resolver esse problema, mas também possui custos.

Não configure `AsSplitQuery()` globalmente sem avaliar o comportamento das consultas da aplicação.

---

## 7. IQueryable versus IEnumerable

Essa diferença é fundamental para compreender onde uma operação é executada.

### IQueryable

```csharp
IQueryable<Contract> query =
    dbContext.Contracts;

query = query.Where(
    x => x.Status == ContractStatus.Active);

var contracts = await query
    .Take(100)
    .ToListAsync(ct);
```

O filtro e o limite podem ser traduzidos para SQL.

### IEnumerable

```csharp
IEnumerable<Contract> query =
    dbContext.Contracts.AsEnumerable();

var contracts = query
    .Where(x => x.Status == ContractStatus.Active)
    .Take(100)
    .ToList();
```

As operações posteriores ao `AsEnumerable()` são executadas no lado da aplicação.

Isso não significa necessariamente que todos os registros serão materializados simultaneamente, mas o banco não recebe os filtros e limites adicionados posteriormente.

| Característica | IQueryable | IEnumerable |
|--------|--------|--------|
| Representação da consulta | Expression Tree | Delegates |
| Tradução para SQL | Possível | Não nas operações locais |
| Execução de filtros | Provider | Aplicação |
| Deferred execution | Sim | Pode possuir |
| Risco de transferência excessiva | Menor com filtros traduzidos | Maior |

### Erro arquitetural comum

```csharp
public async Task<List<Contract>> GetAllAsync()
{
    return await dbContext.Contracts.ToListAsync();
}
```

Se o consumidor precisa filtrar por competência, empregador ou status, esse contrato de repositório incentiva o carregamento desnecessário de dados.

Uma alternativa é definir métodos orientados ao caso de uso ou utilizar uma abstração de Query Specification.

---

## 8. Paginação: Offset versus Keyset

Considere um endpoint que permite navegar por milhões de contratos.

### Offset Pagination

```csharp
var contracts = await dbContext.Contracts
    .AsNoTracking()
    .OrderBy(x => x.Id)
    .Skip(1000000)
    .Take(100)
    .ToListAsync(ct);
```

O banco pode precisar percorrer uma grande quantidade de registros antes de retornar os 100 desejados.

### Keyset Pagination

```csharp
var contracts = await dbContext.Contracts
    .AsNoTracking()
    .Where(x => x.Id > lastContractId)
    .OrderBy(x => x.Id)
    .Take(100)
    .ToListAsync(ct);
```

Com um índice adequado, o banco pode localizar a posição do cursor e continuar a leitura a partir dela.

**Representação estática:** Offset percorre a sequência até a posição pedida; Keyset busca a partir do último ID recebido.

### Comparação

| Critério | Offset | Keyset |
|--------|--------|--------|
| Acesso direto à página 500 | Sim | Não diretamente |
| Navegação sequencial | Sim | Sim |
| Performance em páginas profundas | Pode degradar | Geralmente mais estável |
| Sensibilidade a inserções anteriores | Maior | Menor |
| Adequação a grandes lotes | Menor | Maior |

Para processamento de grandes volumes de movimentos financeiros, Keyset Pagination costuma ser uma escolha mais adequada.

Quando a ordenação utiliza campos não exclusivos, como `CreatedAt`, adicione um identificador como critério de desempate.

---

## 9. Índices e SARGability

Imagine esta consulta:

```sql
SELECT id, amount, status
FROM financial_movements
WHERE employer_id = 123
  AND competence = '2026-12-01'
  AND status = 'Pending'
ORDER BY id
LIMIT 100;
```

Um possível índice composto seria:

```sql
CREATE INDEX ix_movements_reconciliation
ON financial_movements (
    employer_id,
    competence,
    status,
    id
);
```

A ordem das colunas deve considerar filtros, ordenação, cardinalidade, seletividade e outras consultas que utilizam a tabela.

### SARGability — Search Argument Ability

Uma consulta SARGable permite que o mecanismo do banco utilize eficientemente estruturas de busca, como índices.

**Consulta potencialmente problemática:**

```sql
SELECT *
FROM financial_movements
WHERE DATE(created_at) = '2026-12-29';
```

Aplicar uma função sobre uma coluna indexada pode impedir o uso eficiente de um índice convencional.

**Alternativa:**

```sql
SELECT *
FROM financial_movements
WHERE created_at >= '2026-12-29 00:00:00'
  AND created_at <  '2026-12-30 00:00:00';
```

Em C#:

```csharp
var start = new DateTime(
    2026, 12, 29, 0, 0, 0,
    DateTimeKind.Utc);

var end = start.AddDays(1);

var movements = await dbContext.FinancialMovements
    .Where(x =>
        x.CreatedAt >= start &&
        x.CreatedAt < end)
    .ToListAsync(ct);
```

O intervalo deve respeitar o fuso horário e a semântica temporal do negócio.

### Execution Plan

Para verificar a estratégia escolhida pelo MySQL:

```sql
EXPLAIN
SELECT id, amount, status
FROM financial_movements
WHERE employer_id = 123
  AND competence = '2026-12-01'
  AND status = 'Pending'
ORDER BY id
LIMIT 100;
```

Em versões compatíveis, também podemos utilizar:

```sql
EXPLAIN ANALYZE
SELECT ...;
```

A diferença importante é que `EXPLAIN ANALYZE` executa a consulta para produzir informações reais de execução. Utilize-o com cautela em produção.

| Indicador | O que investigar |
|--------|--------|
| `key` | Índice escolhido |
| `possible_keys` | Índices candidatos |
| `rows` | Estimativa de registros examinados |
| `filtered` | Percentual estimado após filtros |
| `type` | Estratégia de acesso |
| `Using filesort` | Operação adicional de ordenação |
| `Using temporary` | Utilização de estrutura temporária |

**Um índice não deve ser criado simplesmente porque uma coluna aparece em um WHERE.** Índices adicionais aumentam armazenamento e custo de INSERT, UPDATE e DELETE.

---

## 10. ExecuteUpdate e operações em lote

Considere um Worker que precisa alterar o status de 50 mil movimentos financeiros.

### Implementação tradicional

```csharp
var movements = await dbContext.FinancialMovements
    .Where(x => x.Status == MovementStatus.Pending)
    .ToListAsync(ct);

foreach (var movement in movements)
{
    movement.MarkAsExpired();
}

await dbContext.SaveChangesAsync(ct);
```

Essa implementação pode envolver materialização de milhares de entidades, tracking, detecção de alterações e múltiplos comandos UPDATE agrupados conforme o provider.

### ExecuteUpdateAsync

Disponível a partir do EF Core 7, quando suportado pelo provider relacional.

```csharp
var affectedRows = await dbContext.FinancialMovements
    .Where(x =>
        x.Status == MovementStatus.Pending &&
        x.ExpiresAt < DateTime.UtcNow)
    .ExecuteUpdateAsync(setters => setters
        .SetProperty(
            x => x.Status,
            MovementStatus.Expired),
        ct);
```

Conceitualmente:

```sql
UPDATE financial_movements
SET status = 'Expired'
WHERE status = 'Pending'
  AND expires_at < UTC_TIMESTAMP();
```

| Aspecto | SaveChanges | ExecuteUpdate |
|--------|--------|--------|
| Materialização de entidades | Normalmente necessária nesse fluxo | Não |
| Change Tracker | Utilizado | Ignorado |
| Métodos do Aggregate | Podem ser executados | Não executados |
| Domain Events | Podem ser gerados pelo domínio | Não automaticamente |
| Optimistic Concurrency | Pode ser automática | Precisa ser explícita |
| Execução | Ao chamar SaveChanges | Imediata |

### Conexão com DDD

Na sessão anterior, aprendemos que os Aggregates protegem invariantes.

Ao utilizar `ExecuteUpdateAsync()`, estamos modificando diretamente o estado persistido, sem executar os comportamentos do Aggregate.

Portanto, uma operação mais rápida pode ser arquiteturalmente incorreta.

Por exemplo, atualizar diretamente o saldo de um contrato pode ignorar regras financeiras, versionamento, eventos de domínio e Outbox.

Utilize operações em lote quando conseguir preservar explicitamente as garantias necessárias.

---

## 11. Compiled Queries

O EF Core já possui mecanismos internos de cache de compilação de consultas. Entretanto, consultas compiladas explicitamente podem reduzir overhead em caminhos de execução muito frequentes.

```csharp
private static readonly
    Func<BankDbContext, long, IAsyncEnumerable<ContractDto>>
    GetActiveContracts =
        EF.CompileAsyncQuery(
            (BankDbContext db, long employerId) =>
                db.Contracts
                    .AsNoTracking()
                    .Where(x =>
                        x.EmployerId == employerId &&
                        x.Status == ContractStatus.Active)
                    .Select(x => new ContractDto(
                        x.Id,
                        x.OutstandingBalance,
                        x.Status)));
```

Utilização:

```csharp
await foreach (
    var contract in GetActiveContracts(
        dbContext,
        employerId)
        .WithCancellation(ct))
{
    Process(contract);
}
```

Compiled Queries podem ser interessantes em hot paths com alta frequência e formato estável.

Elas não corrigem índices inadequados, consultas N+1, locks, excesso de dados retornados ou saturação do banco.

**Primeiro otimize a consulta. Depois avalie o overhead do framework.**

---

## 12. DbContext Pooling versus Connection Pooling

Esses dois mecanismos são frequentemente confundidos.

**ASP.NET Core / Worker**

DbContext Pool

Reutilização de instâncias do DbContext.

ADO.NET Connection Pool

Reutilização de conexões físicas com o banco.

**Aurora MySQL**

Configuração convencional:

```csharp
services.AddDbContext<BankDbContext>(options =>
{
    // Configuração do provider MySQL.
});
```

Configuração com pooling:

```csharp
services.AddDbContextPool<BankDbContext>(options =>
{
    // Configuração do provider MySQL.
});
```

| Mecanismo | Recurso reutilizado |
|--------|--------|
| DbContext Pooling | Instâncias do contexto |
| Connection Pooling | Conexões físicas |
| Thread Pool | Threads do runtime |
| ArrayPool | Buffers de memória |

### Risco de segurança: estado compartilhado

Em aplicações multi-tenant, é necessário cuidado especial com contextos reutilizados.

```csharp
public class BankDbContext : DbContext
{
    public string? TenantId { get; set; }
}
```

Se o estado customizado não for inicializado e gerenciado corretamente a cada utilização, informações de um tenant podem afetar a consulta de outro.

O EF Core restaura seu estado interno ao devolver um contexto ao pool, mas isso não significa que todo estado customizado da aplicação seja automaticamente restaurado.

Esse é um exemplo de como uma otimização de performance pode introduzir uma vulnerabilidade de isolamento de dados.

---

## 13. Dimensionamento do Connection Pool

Imagine 20 pods no EKS, cada um com um connection pool configurado para até 100 conexões.

O limite potencial agregado é de 2.000 conexões, considerando um pool por pod.

**Exercício estático:** varie pods (1–60), Max Pool Size (10–200), capacidade do banco (500–5.000) e reserva (0–400).

| Hipótese | Resultado |
|---|---:|
| Pods × máximo do pool: 20 × 100 | 2.000 conexões potenciais |
| Capacidade do banco menos reserva: 1.500 − 200 | 1.300 disponíveis |
| Percentual potencial | 153,85% |
| Limite teórico por pod: piso(1.300 / 20) | 65 conexões |

Limite teórico, não quantidade de conexões efetivamente abertas.

Aumentar a quantidade de pods sem considerar os recursos compartilhados pode transformar um gargalo local em uma indisponibilidade sistêmica.

O dimensionamento também precisa considerar tempo de retenção das conexões, transações longas, múltiplas connection strings, retries e outros consumidores do banco.

---

## 14. Lei de Little aplicada ao acesso a dados

Uma ferramenta importante de capacity planning é a Lei de Little.

\[
L = \lambda \times W
\]

Onde:

| Variável | Significado |
|--------|--------|
| L | Quantidade média de operações no sistema |
| λ | Taxa média de chegada ou throughput |
| W | Tempo médio de permanência no sistema |

Se uma aplicação executa 1.000 operações de banco por segundo e cada operação ocupa uma conexão durante 100 ms:

\[
L = 1000 \times 0{,}1 = 100
\]

Teremos, em condições estáveis, aproximadamente 100 conexões ocupadas em média, assumindo uma conexão por operação.

**Exercício estático:** varie operações (100–5.000/s) e ocupação (10–1.000 ms). Calcule `L = operações/s × ocupação em segundos`. Exemplo: 2.000/s × 0,05 s = 100 operações médias.

Estimativa de estado estável. Não representa dimensionamento para picos, variabilidade ou saturação.

Observe que reduzir o tempo de ocupação de uma conexão pode ser tão importante quanto aumentar o tamanho do pool.

---

## 15. Streaming versus Buffering

### Buffering

```csharp
var movements = await dbContext.FinancialMovements
    .AsNoTracking()
    .ToListAsync(ct);

foreach (var movement in movements)
{
    Process(movement);
}
```

O resultado completo é materializado antes do processamento.

### Streaming

```csharp
var query = dbContext.FinancialMovements
    .AsNoTracking()
    .Select(x => new MovementDto(
        x.Id,
        x.Amount));

await foreach (
    var movement in query
        .AsAsyncEnumerable()
        .WithCancellation(ct))
{
    Process(movement);
}
```

Comportamento conceitual de memória, não resultado de benchmark.

O streaming pode reduzir o volume de objetos mantidos simultaneamente em memória.

Entretanto, pode manter a conexão e o data reader abertos durante todo o processamento.

Se o processamento de cada registro realiza chamadas HTTP lentas, por exemplo, a conexão com o banco pode permanecer ocupada por muito mais tempo que o necessário.

Além disso, alguns mecanismos internos do EF Core, como determinadas estratégias de retry, podem introduzir buffering.

Para Workers de alto volume, uma alternativa frequentemente interessante é utilizar **Keyset Pagination com lotes limitados**, liberar os recursos do banco e somente depois processar os registros.

---

## 16. Observabilidade: como diagnosticar antes de otimizar

Não basta medir o tempo total do endpoint.

Precisamos decompor a latência para identificar sua origem.

**Exemplo de distributed trace — 2.400 ms**

Os 2.400 ms representam a latência total hipotética (eixo de 0 a 2.400 ms); o gráfico original não está disponível nesta exportação estática.

Trace ilustrativo. A separação exata dessas etapas pode exigir instrumentação customizada e ferramentas de profiling.

Nesse cenário, a execução SQL representa apenas uma parte do problema.

O maior componente individual é a espera pela conexão.

### Ferramentas de diagnóstico

| Ferramenta | Responsabilidade |
|--------|--------|
| OpenTelemetry | Traces, métricas e correlação |
| `dotnet-counters` | Métricas do runtime e GC |
| `dotnet-trace` | Eventos e profiling do runtime |
| `dotnet-gcdump` | Investigação do managed heap |
| EF Core Logging | Comandos SQL e comportamento das consultas |
| `ToQueryString()` | Inspeção do SQL gerado |
| MySQL EXPLAIN | Estratégia de execução |
| AWS CloudWatch | Métricas de infraestrutura |
| BenchmarkDotNet | Microbenchmarks controlados |

Exemplo:

```bash
dotnet-counters monitor \
    --process-id 1234 \
    --counters System.Runtime
```

```bash
dotnet-trace collect \
    --process-id 1234 \
    --duration 00:00:30
```

### Métricas que devem ser correlacionadas

| Camada | Indicadores |
|--------|--------|
| API | Throughput, p50, p95, p99, erros |
| EF Core | Consultas por operação, duração dos comandos |
| Connection Pool | Conexões ocupadas, espera, timeouts |
| CLR | Allocation rate, heap size, GC pause time |
| MySQL | CPU, I/O, locks, conexões, registros examinados |
| EKS | CPU throttling, memória, reinicializações |

Evite habilitar `EnableSensitiveDataLogging()` indiscriminadamente em produção. Consultas e parâmetros podem conter CPF, identificadores de clientes e informações financeiras.

---

## 17. Exercício de decisão arquitetural

Você recebe o seguinte código durante um code review:

```csharp
public async Task<List<ContractSummaryDto>> GetAsync(
    long employerId,
    int page,
    CancellationToken ct)
{
    var contracts = await dbContext.Contracts
        .Include(x => x.Installments)
        .Include(x => x.FinancialMovements)
        .ToListAsync(ct);

    return contracts
        .Where(x => x.EmployerId == employerId)
        .OrderBy(x => x.Id)
        .Skip(page * 100)
        .Take(100)
        .Select(x => new ContractSummaryDto(
            x.Id,
            x.OutstandingBalance,
            x.Installments.Count,
            x.FinancialMovements.Count))
        .ToList();
}
```

O endpoint precisa apenas retornar um resumo dos contratos, sem permitir alterações nas entidades.

**Qual seria sua primeira intervenção?**

Aumentar a quantidade de pods e a memória disponível.

Adicionar AsNoTracking e manter o restante da implementação.

Mover filtros, ordenação, paginação e projeção para o IQueryable antes da materialização, eliminando Includes desnecessários.

Utilizar Task.Run para executar a consulta em outra thread.

Utilizar Compiled Queries sem modificar a consulta.

Consulte a solução comentada a seguir.

### Solução comentada

```csharp
public async Task<List<ContractSummaryDto>> GetAsync(
    long employerId,
    long lastContractId,
    CancellationToken ct)
{
    return await dbContext.Contracts
        .AsNoTracking()
        .Where(x =>
            x.EmployerId == employerId &&
            x.Id > lastContractId)
        .OrderBy(x => x.Id)
        .Take(100)
        .Select(x => new ContractSummaryDto(
            x.Id,
            x.OutstandingBalance,
            x.Installments.Count(),
            x.FinancialMovements.Count()))
        .ToListAsync(ct);
}
```

### Decisões aplicadas

| Alteração | Benefício esperado |
|--------|--------|
| Filtro antes de ToListAsync | Redução dos registros retornados |
| Projeção direta | Redução de colunas e materialização |
| Remoção dos Includes | Eliminação do grafo desnecessário |
| AsNoTracking | Ausência de tracking de entidades |
| Keyset Pagination | Melhor adequação a páginas profundas |
| Count traduzido para SQL | Evita carregar coleções completas |
| CancellationToken | Permite cancelamento cooperativo |

Também devemos avaliar os índices sobre `Contracts(EmployerId, Id)`, `Installments(ContractId)` e `FinancialMovements(ContractId)`.

A mudança para Keyset Pagination altera o contrato de navegação do endpoint. Caso o consumidor precise acessar páginas arbitrárias, essa decisão deverá ser discutida.

---

## 18. Resultados esperados da otimização

Considere os seguintes resultados hipotéticos para orientar o laboratório.

### Latência p95 por implementação

- Redução hipotética: **94,0%**.
- Fator de melhoria: **16,6×**.

Os valores individuais do gráfico não aparecem no texto exportado; os dois indicadores acima constam na lição.

Valores sintéticos para demonstrar a metodologia. Não são resultados de testes executados.

Em produção, a contribuição de cada alteração precisa ser medida individualmente, porque os efeitos podem interagir.

---

## 19. Laboratório prático — EF Core Performance Lab

Crie uma solução de estudo com a seguinte estrutura:

```text
EFCorePerformanceLab/
├── src/
│   ├── PerformanceLab.Api/
│   ├── PerformanceLab.Domain/
│   ├── PerformanceLab.Infrastructure/
│   └── PerformanceLab.Worker/
├── tests/
│   ├── PerformanceLab.UnitTests/
│   ├── PerformanceLab.IntegrationTests/
│   └── PerformanceLab.Benchmarks/
├── scripts/
│   ├── seed.sql
│   └── execution-plans.sql
└── docs/
    ├── baseline.md
    ├── benchmark-results.md
    └── architecture-decision.md
```

### Massa de dados

| Entidade | Quantidade |
|--------|--------|
| Empregadores | 1.000 |
| Contratos | 100.000 |
| Parcelas | 2.400.000 |
| Movimentos financeiros | 5.000.000 |

Comece com uma massa menor se sua máquina possuir recursos limitados.

### Benchmark de exemplo

```csharp
[MemoryDiagnoser]
public class ContractQueryBenchmarks
{
    private DbContextOptions<BankDbContext> _options
        = null!;

    [GlobalSetup]
    public void Setup()
    {
        _options =
            CreateOptionsForSeededDatabase();
    }

    [Benchmark(Baseline = true)]
    public async Task<int> Tracking()
    {
        await using var db =
            new BankDbContext(_options);

        var result = await db.Contracts
            .OrderBy(x => x.Id)
            .Take(1000)
            .ToListAsync();

        return result.Count;
    }

    [Benchmark]
    public async Task<int> NoTracking()
    {
        await using var db =
            new BankDbContext(_options);

        var result = await db.Contracts
            .AsNoTracking()
            .OrderBy(x => x.Id)
            .Take(1000)
            .ToListAsync();

        return result.Count;
    }

    [Benchmark]
    public async Task<int> Projection()
    {
        await using var db =
            new BankDbContext(_options);

        var result = await db.Contracts
            .OrderBy(x => x.Id)
            .Take(1000)
            .Select(x => new ContractDto(
                x.Id,
                x.OutstandingBalance,
                x.Status))
            .ToListAsync();

        return result.Count;
    }
}
```

O método `CreateOptionsForSeededDatabase()` representa a configuração do provider e do banco previamente populado.

Execute em Release:

```bash
dotnet run -c Release \
    --project tests/PerformanceLab.Benchmarks
```

Para avaliar throughput, saturação e latência p95 sob concorrência, complemente o BenchmarkDotNet com testes de carga utilizando k6 ou NBomber.

---

## 20. Desafio de aprofundamento

**Tempo adicional sugerido:** 30–60 minutos.

**Progresso do laboratório:** o checklist interativo original não está disponível na exportação. Registre seu progresso localmente.

### Desafio de nível Sênior

Execute testes de carga em três versões da aplicação:

| Versão | Configuração |
|--------|--------|
| V1 | Consulta original com tracking e Includes |
| V2 | Projection, Keyset Pagination e índices |
| V3 | V2 com DbContext Pooling e Compiled Queries |

Identifique o ponto em que o aumento de concorrência deixa de aumentar o throughput e passa a elevar a latência.

O objetivo é descobrir se o gargalo está no runtime, no connection pool, na execução SQL ou na infraestrutura.

---

## 21. Avaliação de conhecimento

**EF Core avançado:** o questionário interativo de sete questões não aparece no texto exportado. Use os tópicos abaixo como revisão estática complementar, não como reprodução do questionário original:

1. Explique tracking, no tracking e identity resolution.
2. Demonstre como uma projeção evita materialização desnecessária.
3. Identifique N+1 e explosão cartesiana.
4. Compare Single Query e Split Query quanto a round trips e consistência.
5. Explique quando Keyset é preferível a Offset.
6. Calcule o máximo teórico de conexões por pod.
7. Explique os riscos de `ExecuteUpdateAsync` para invariantes de domínio.

---

## 22. Treino de comunicação técnica

Durante uma reunião de incident review, seu Tech Lead pergunta:

**Se o banco está utilizando apenas 30% de CPU, por que nossa API está apresentando latência de dois segundos? Não deveríamos simplesmente aumentar a quantidade de pods?**

Prepare uma resposta de até 30 segundos.

**Resposta de referência:**

> A utilização de CPU do banco não representa todos os possíveis gargalos. Podemos estar enfrentando saturação do connection pool, espera por locks, excesso de round trips, materialização de entidades ou pressão sobre o Garbage Collector. Aumentar os pods sem identificar a causa pode ampliar a contenção. Primeiro correlacionaria traces, métricas do runtime e execution plans para localizar o gargalo e, depois, validaria a otimização com testes de carga.

---

## 23. Evolução de Pleno para Sênior

| Engenheiro Pleno | Engenheiro Sênior |
|--------|--------|
| Escreve consultas LINQ | Compreende o SQL gerado |
| Utiliza Include | Avalia cardinalidade e multiplicação de linhas |
| Utiliza AsNoTracking | Compreende tracking e identity resolution |
| Implementa paginação | Avalia custo e estabilidade da navegação |
| Cria índices | Analisa execution plans e seletividade |
| Utiliza async/await | Compreende ocupação de recursos compartilhados |
| Configura connection pool | Realiza capacity planning |
| Implementa operações em lote | Preserva invariantes e garantias transacionais |
| Aumenta infraestrutura | Identifica a causa raiz da saturação |
| Otimiza código | Mede impacto e documenta trade-offs |

## 24. Material complementar

> Referências complementares para consultar: [EF Core](https://learn.microsoft.com/ef/core/), [OpenTelemetry .NET](https://opentelemetry.io/docs/languages/dotnet/), [BenchmarkDotNet](https://benchmarkdotnet.org/). Os cards de referência originais não constam no texto exportado.

**Nota metodológica:** O cenário de empréstimos, Aurora MySQL e EKS é fictício e exclusivamente educacional. Os indicadores são sintéticos, os exemplos não foram compilados ou executados nesta sessão e os materiais complementares não foram verificados em tempo real.

---

## Próxima sessão — 31/12/2026

**Diagnóstico avançado de produção: Thread Pool Starvation, Garbage Collector, memory leaks e CPU throttling.**

Vamos aprofundar:

- Sync-over-async e bloqueio de threads.
- Thread Pool Hill Climbing.
- Gen 0, Gen 1, Gen 2, LOH e POH.
- Server GC versus Workstation GC.
- Memory leaks em aplicações gerenciadas.
- Captive Dependencies e retenção de objetos.
- Limites de CPU e memória em containers.
- Análise de dumps e profiling.
- Diagnóstico de incidentes em Workers e APIs no EKS.

**Principal aprendizado de hoje:** performance não é simplesmente fazer o código executar mais rápido. É eliminar trabalho desnecessário em todas as camadas, preservar as garantias de negócio e utilizar eficientemente os recursos compartilhados do sistema.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../arquitetura-e-ddd/27-ddd-avancado-invariantes-e-aggregate-design.md) · [Próxima](../resiliencia-e-operacao/29-diagnostico-avancado-de-incidentes-em-producao.md)
