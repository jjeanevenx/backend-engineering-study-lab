# Treino .NET/C# — Sessão 22: Performance avançada com EF Core e acesso a dados

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../seguranca/21-seguranca-avancada-em-asp-net-core-e-microsservicos.md) · [Próxima](../concorrencia-e-runtime/23-clr-garbage-collector-e-gerenciamento-avancado-de-memoria.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

08/12/2026  30 minutos  Pleno avançado → Sênior

**Tecnologias:** .NET 8+, C#, EF Core, Aurora MySQL, OpenTelemetry e EKS.

**Objetivo:** diagnosticar gargalos de persistência, otimizar consultas, reduzir consumo de memória e aumentar a capacidade de processamento sem escalar desnecessariamente a infraestrutura.

Nas últimas sessões, estudamos confiabilidade, testes distribuídos, DDD e segurança. Hoje vamos conectar acesso a dados, gerenciamento de memória, concorrência e performance.

A pergunta central é: **como determinar se um problema de performance está no código C#, no ORM, no banco de dados ou na comunicação entre esses componentes?**

---

## 1. Cenário: processamento financeiro em larga escala

Considere uma plataforma de reconciliação de empréstimos consignados com os seguintes indicadores hipotéticos:

| Indicador | Valor |
|--------|--------|
| Contratos ativos | 8 milhões |
| Histórico de movimentos | 80 milhões |
| Movimentos recebidos diariamente | 500 mil |
| Pods no EKS | 12 |
| CPU dos Workers | 32% |
| CPU do Aurora MySQL | 87% |
| Memória por Worker | 1,4 GB |
| Latência p95 da consulta | 2.800 ms |
| Latência desejada | 200 ms |

A equipe propõe aumentar a quantidade de pods e a capacidade do banco.

Entretanto, uma investigação identifica consultas sem índices adequados, carregamento desnecessário de entidades, paginação ineficiente e excesso de round trips.

#### Distribuição hipotética da latência de uma operação

Exemplo ilustrativo de decomposição de uma operação de 2.800 ms, não uma medição real.

O primeiro aprendizado é que aumentar a capacidade computacional não corrige necessariamente uma estratégia ineficiente de acesso a dados.

## 2. Entendendo o pipeline interno do EF Core

Quando executamos uma consulta LINQ, diversas operações acontecem antes de recebermos o resultado.

Cada etapa pode apresentar um gargalo diferente.

| Etapa | Possível problema |
|--------|--------|
| Compilação | Consultas dinâmicas com formatos diferentes |
| Conexão | Pool esgotado |
| Execução SQL | Full table scan ou contenção |
| Transferência | Volume excessivo de registros |
| Materialização | Alocações desnecessárias |
| Change Tracker | Consumo de memória e CPU |

Um engenheiro Sênior investiga essas etapas separadamente antes de propor uma otimização.

---

## 3. Change Tracker e consumo de memória

Por padrão, consultas que retornam entidades no EF Core normalmente utilizam tracking.

```csharp
var contracts = await db.LoanContracts
    .Where(x => x.Status == ContractStatus.Active)
    .ToListAsync(ct);
```

O EF Core mantém informações sobre as entidades rastreadas para identificar alterações e persistir modificações posteriormente.

Isso é útil para operações de escrita, mas pode representar overhead desnecessário em consultas somente de leitura.

### Alternativa 1 — AsNoTracking

```csharp
var contracts = await db.LoanContracts
    .AsNoTracking()
    .Where(x => x.Status == ContractStatus.Active)
    .ToListAsync(ct);
```

### Alternativa 2 — Projection

```csharp
var contracts = await db.LoanContracts
    .Where(x => x.Status == ContractStatus.Active)
    .Select(x => new ContractSummary(
        x.Id,
        x.OutstandingBalance,
        x.Status))
    .ToListAsync(ct);
```

```csharp
public sealed record ContractSummary(
    Guid Id,
    decimal OutstandingBalance,
    ContractStatus Status);
```

A segunda alternativa evita carregar propriedades desnecessárias e não materializa entidades rastreáveis nesse exemplo.

| Estratégia | Tracking | Carrega todas as propriedades mapeadas |
|--------|--------|--------|
| Consulta de entidades padrão | Sim | Normalmente |
| `AsNoTracking()` | Não | Normalmente |
| Projection para DTO escalar | Não | Não |
| `AsNoTrackingWithIdentityResolution()` | Sem tracking persistente | Normalmente |

`AsNoTrackingWithIdentityResolution()` utiliza um rastreador temporário para evitar materializar múltiplas instâncias da mesma entidade dentro do resultado.

### Simulador de consumo de memória

Quantidade de registros

> Exercício manual: varie o valor de 10000 a 500000 (passo 10000).

Tamanho estimado da entidade

**bytes**

> Exercício manual: varie o valor de 500 a 5000 (passo 100).

Overhead estimado de tracking

**bytes**

> Exercício manual: varie o valor de 100 a 2000 (passo 100).

Tamanho estimado do DTO

**bytes**

> Exercício manual: varie o valor de 50 a 500 (passo 50).

---

---

Redução estimada com projection

Modelo didático. Os tamanhos reais dependem do layout dos objetos, relacionamentos, provider, strings, coleções e comportamento do runtime.

### Conexão com CLR e Garbage Collector

Materializar centenas de milhares de entidades aumenta a pressão sobre o managed heap.

Dependendo do tempo de vida e tamanho dos objetos, isso pode provocar mais coletas, promoção de objetos para gerações superiores, aumento do working set e maior latência.

A melhor otimização de memória frequentemente não é ajustar o Garbage Collector, mas **evitar alocações desnecessárias desde o início.**

---

## 4. N+1 Query Problem

Considere o seguinte código:

```csharp
var contracts = await db.LoanContracts
    .Take(1000)
    .ToListAsync(ct);

foreach (var contract in contracts)
{
    var payments = await db.Payments
        .Where(x => x.ContractId == contract.Id)
        .ToListAsync(ct);

    Process(contract, payments);
}
```

Essa implementação executa uma consulta inicial e uma consulta adicional para cada contrato.

Resultado: 1.001 consultas ao banco.

**N+1 Queries**

# 1.001

Consultas

**Projection SQL**

```svg


![Diagrama da sessão 22](../assets/session-22-1.svg)


```

# 1

Consulta esperada

### Solução: delegar agregações ao banco

Se precisamos apenas do valor total pago por contrato:

```csharp
var contracts = await db.LoanContracts
    .OrderBy(x => x.Id)
    .Take(1000)
    .Select(x => new
    {
        x.Id,
        x.OutstandingBalance,

        TotalPaid = x.Payments
            .Sum(p => (decimal?)p.Amount) ?? 0
    })
    .ToListAsync(ct);
```

O EF Core pode traduzir essa operação para uma única consulta SQL, dependendo do provider e da expressão utilizada.

Utilize `ToQueryString()` para inspecionar a tradução.

### Impacto dos round trips

Quantidade de contratos

> Exercício manual: varie o valor de 100 a 10000 (passo 100).

Overhead por round trip

**ms**

> Exercício manual: varie o valor de 1 a 20 (passo 1).

---

N+1 sequencial

Consulta única

Compara exclusivamente o overhead estimado de comunicação. Não inclui execução SQL, transferência ou materialização dos resultados.

Paralelizar as 1.001 consultas com `Task.WhenAll()` não resolve a causa estrutural. Além disso, o mesmo `DbContext` não suporta operações concorrentes.

---

## 5. Cartesian Explosion: quando Include também se torna um problema

Uma tentativa comum de eliminar N+1 é utilizar múltiplos `Include()`.

```csharp
var contracts = await db.LoanContracts
    .Include(x => x.Payments)
    .Include(x => x.Installments)
    .Include(x => x.Reconciliations)
    .ToListAsync(ct);
```

Quando coleções irmãs são carregadas por JOINs na mesma consulta, pode ocorrer multiplicação das linhas retornadas.

### Simulador de Cartesian Explosion

Quantidade de registros relacionados a um único contrato.

Pagamentos

> Exercício manual: varie o valor de 1 a 100.

Parcelas

> Exercício manual: varie o valor de 1 a 120.

Reconciliações

> Exercício manual: varie o valor de 1 a 100.

---

Linhas com JOINs

Linhas com consultas separadas

Modelo simplificado de três coleções irmãs, todas não vazias.

Uma alternativa é:

```csharp
var contracts = await db.LoanContracts
    .AsNoTracking()
    .AsSplitQuery()
    .Include(x => x.Payments)
    .Include(x => x.Installments)
    .Include(x => x.Reconciliations)
    .ToListAsync(ct);
```

### Trade-offs

| Single Query | Split Query |
|--------|--------|
| Menos round trips | Mais consultas |
| Risco de explosão cartesiana | Menos multiplicação de linhas |
| Pode transferir dados duplicados | Pode reduzir transferência |
| Uma instrução SQL | Possíveis inconsistências entre consultas |

Se consistência entre os resultados das consultas separadas for necessária, avalie o isolamento transacional apropriado.

Quando não precisamos das entidades completas, projection continua sendo uma alternativa importante.

---

## 6. Índices compostos e Execution Plans

Considere uma tabela com 80 milhões de movimentos financeiros.

```sql
SELECT id, contract_id, amount, created_at
FROM financial_movements
WHERE institution_id = '001'
  AND status = 'PENDING'
  AND created_at >= '2026-12-01'
ORDER BY created_at, id
LIMIT 1000;
```

Um índice candidato seria:

```sql
CREATE INDEX ix_movements_processing
ON financial_movements (
    institution_id,
    status,
    created_at,
    id
);
```

### Como funciona um índice composto?

O aproveitamento efetivo do índice depende do otimizador, da seletividade, da distribuição dos dados e dos predicados.

A ordem das colunas influencia quais consultas conseguem utilizar eficientemente o índice.

Entretanto, criar um índice para cada consulta também é um antipadrão: índices aumentam armazenamento, custo de escrita e manutenção.

### Analisando o plano de execução

```sql
EXPLAIN ANALYZE
SELECT id, contract_id, amount, created_at
FROM financial_movements
WHERE institution_id = '001'
  AND status = 'PENDING'
  AND created_at >= '2026-12-01'
ORDER BY created_at, id
LIMIT 1000;
```

Observe principalmente:

| Indicador | O que investigar |
|--------|--------|
| Table scan | Leitura excessiva de registros |
| Index range scan | Aproveitamento do índice |
| Estimated rows | Estimativa do otimizador |
| Actual rows | Registros efetivamente processados |
| Actual time | Tempo real dos operadores |
| Loops | Repetição de operações |
| Sort | Custo adicional de ordenação |

`EXPLAIN ANALYZE` executa a consulta. Utilize com cautela em ambientes de produção.

---

## 7. Paginação por cursor versus OFFSET

Imagine que um Worker precise percorrer milhões de movimentos.

### Offset Pagination

```csharp
var movements = await db.FinancialMovements
    .OrderBy(x => x.CreatedAt)
    .ThenBy(x => x.Id)
    .Skip(5_000_000)
    .Take(1000)
    .ToListAsync(ct);
```

Mesmo retornando apenas mil registros, o banco pode precisar percorrer e descartar milhões de registros anteriores.

### Keyset Pagination

Considerando um identificador numérico:

```csharp
var movements = await db.FinancialMovements
    .AsNoTracking()
    .Where(x =>
        x.CreatedAt > cursor.CreatedAt ||
        (x.CreatedAt == cursor.CreatedAt &&
         x.Id > cursor.Id))
    .OrderBy(x => x.CreatedAt)
    .ThenBy(x => x.Id)
    .Take(1000)
    .Select(x => new MovementDto(
        x.Id,
        x.CreatedAt,
        x.Amount))
    .ToListAsync(ct);
```

O cursor contém os valores da última linha processada.

```csharp
public sealed record MovementCursor(
    DateTimeOffset CreatedAt,
    long Id);
```



**Dados ilustrativos do gráfico:**

| offset | OFFSET | Keyset |
| --- | --- | --- |
| 0 | 1000 | 1000 |
| 1 milhão | 1001000 | 1000 |
| 2 milhões | 2001000 | 1000 |
| 3 milhões | 3001000 | 1000 |
| 4 milhões | 4001000 | 1000 |
| 5 milhões | 5001000 | 1000 |





Quantidade teórica de registros percorridos em um modelo idealizado com páginas de mil registros e índice adequado. Não representa um benchmark real.

### Cuidados em sistemas financeiros

A ordenação precisa ser determinística. Utilizar somente `CreatedAt` pode gerar ambiguidades quando múltiplos registros possuem o mesmo timestamp.

Além disso, paginação por cursor não cria automaticamente um snapshot consistente. Durante o processamento, registros podem ser inseridos ou alterados.

Para processamento batch, considere uma fronteira temporal fixa, ordenação por atributos imutáveis, checkpoints persistentes e idempotência.

---

## 8. Compiled Queries e cache de consultas

O EF Core já mantém um cache interno de consultas baseado no formato da expression tree.

Compiled Queries permitem reduzir parte do overhead de processamento desse pipeline em consultas executadas frequentemente.

```csharp
private static readonly
    Func<FinancialDbContext, long, Task<decimal>>
    GetBalanceAsync =
        EF.CompileAsyncQuery(
            (FinancialDbContext db, long contractId) =>
                db.LoanContracts
                    .Where(x => x.Id == contractId)
                    .Select(x => x.OutstandingBalance)
                    .Single());
```

Utilização:

```csharp
var balance = await GetBalanceAsync(
    db,
    contractId);
```

### Quando utilizar?

| Cenário | Prioridade |
|--------|--------|
| Consulta executada poucas vezes | Baixa |
| Consulta SQL demora vários segundos | Otimizar SQL primeiro |
| Consulta simples executada milhares de vezes | Avaliar |
| Caminho crítico com overhead do EF medido | Alta |
| Consultas dinâmicas com formatos variáveis | Investigar parametrização |

Compiled Queries não corrigem índices inadequados, excesso de dados retornados ou saturação do banco.

**Otimize o componente que efetivamente representa o gargalo.**

---

## 9. Connection Pooling versus DbContext Pooling

Esses mecanismos são frequentemente confundidos.

| Característica | Connection Pooling | DbContext Pooling |
|--------|--------|--------|
| Reutiliza | Conexões com o banco | Instâncias de `DbContext` |
| Responsável | Driver ADO.NET | EF Core |
| Benefício | Reduz abertura de conexões | Reduz inicialização e alocações |
| Risco | Esgotamento de conexões | Estado indevidamente reutilizado |

Configuração de pooling de contexto:

```csharp
builder.Services.AddDbContextPool<FinancialDbContext>(
    options =>
    {
        options.UseMySql(
            connectionString,
            serverVersion);
    },
    poolSize: 128);
```

O `poolSize` acima não determina o número máximo de conexões com o MySQL.

O pooling de conexões é configurado separadamente no driver.

### Simulador de capacidade de conexões

Quantidade de pods

> Exercício manual: varie o valor de 1 a 50.

Pool máximo por pod

> Exercício manual: varie o valor de 10 a 200 (passo 10).

Limite de conexões do banco

> Exercício manual: varie o valor de 500 a 5000 (passo 100).

Reserva para outras aplicações

> Exercício manual: varie o valor de 0 a 400 (passo 50).

---

Limite agregado potencial

Conexões disponíveis

Margem potencial

Pool máximo por pod dentro do orçamento

Considera um pool de conexões por pod. Pools adicionais, outras aplicações e conexões administrativas podem alterar o resultado. Limite potencial não significa conexões efetivamente abertas.

Essa análise é particularmente importante ao configurar autoscaling com KEDA.

Escalar de 12 para 30 pods pode aumentar significativamente a pressão sobre o banco, mesmo sem modificar uma única linha do código.

---

## 10. ExecuteUpdate e processamento em lote

Antes do EF Core 7, era comum carregar entidades para realizar atualizações em massa.

```csharp
var movements = await db.FinancialMovements
    .Where(x => x.Status == MovementStatus.Pending)
    .ToListAsync(ct);

foreach (var movement in movements)
{
    movement.Status = MovementStatus.Expired;
}

await db.SaveChangesAsync(ct);
```

Essa abordagem envolve materialização, tracking e geração de comandos de atualização.

Uma alternativa para operações set-based é `ExecuteUpdateAsync()`.

```csharp
var affectedRows = await db.FinancialMovements
    .Where(x =>
        x.Status == MovementStatus.Pending &&
        x.CreatedAt < deadline)
    .ExecuteUpdateAsync(
        setters => setters
            .SetProperty(
                x => x.Status,
                MovementStatus.Expired)
            .SetProperty(
                x => x.UpdatedAt,
                now),
        ct);
```

A operação é executada diretamente no banco, sem materializar as entidades.

### Riscos arquiteturais

`ExecuteUpdateAsync()` não passa pelo fluxo normal de `SaveChanges()` e não atualiza automaticamente entidades já rastreadas.

Também não executa métodos do Aggregate, Domain Events ou verificações automáticas de concurrency tokens.

Para controle otimista, é necessário incluir explicitamente a condição de versão e verificar a quantidade de linhas afetadas.

```csharp
var affected = await db.LoanContracts
    .Where(x =>
        x.Id == contractId &&
        x.Version == expectedVersion &&
        x.Status == ContractStatus.Active &&
        x.OutstandingBalance >= amount)
    .ExecuteUpdateAsync(
        setters => setters
            .SetProperty(
                x => x.OutstandingBalance,
                x => x.OutstandingBalance - amount)
            .SetProperty(
                x => x.Version,
                x => x.Version + 1),
        ct);
```

Esse exemplo demonstra uma atualização condicional, não um fluxo completo de amortização. Liquidação, idempotência, auditoria e eventos ainda precisariam ser tratados.

**Performance não pode ser obtida à custa das invariantes financeiras estudadas na sessão de DDD.**

---

## 11. Buffering versus Streaming

### Buffering

```csharp
var movements = await db.FinancialMovements
    .AsNoTracking()
    .ToListAsync(ct);

foreach (var movement in movements)
{
    await ProcessAsync(movement, ct);
}
```

Todos os resultados são materializados antes do processamento.

### Streaming

```csharp
await foreach (var movement in db.FinancialMovements
    .AsNoTracking()
    .Select(x => new MovementDto(
        x.Id,
        x.CreatedAt,
        x.Amount))
    .AsAsyncEnumerable()
    .WithCancellation(ct))
{
    await ProcessAsync(movement, ct);
}
```

Streaming pode reduzir significativamente o consumo de memória. Entretanto, a conexão e o data reader podem permanecer ocupados durante a enumeração.

Se `ProcessAsync()` realizar operações demoradas ou chamadas externas, podemos manter uma conexão aberta por muito tempo.

Também existem configurações do EF Core que provocam buffering interno, mesmo quando a aplicação utiliza streaming.

Para Workers financeiros, uma alternativa equilibrada costuma ser **Keyset Pagination + batches limitados + concorrência controlada**, liberando os recursos do banco entre etapas.

---

## 12. Diagnóstico de performance em produção

Antes de modificar a arquitetura, estabeleça um baseline.

| Métrica | Ferramenta |
|--------|--------|
| Latência p50, p95 e p99 | OpenTelemetry |
| Duração das consultas SQL | EF Core Diagnostics |
| Quantidade de consultas | Interceptors e tracing |
| Alocação de memória | `dotnet-counters` |
| Garbage Collection | `dotnet-counters` |
| CPU e stack traces | `dotnet-trace` |
| Plano de execução | `EXPLAIN ANALYZE` |
| Conexões e database load | CloudWatch / Database Insights |

Exemplo de monitoramento do runtime:

```bash
dotnet-counters monitor \
  --process-id 1234 \
  --counters System.Runtime
```

Captura de trace:

```bash
dotnet-trace collect \
  --process-id 1234 \
  --duration 00:00:30
```

Inspeção da consulta gerada:

```csharp
var query = db.FinancialMovements
    .Where(x => x.Status == MovementStatus.Pending)
    .Take(1000);

var sql = query.ToQueryString();
```

Evite habilitar `EnableSensitiveDataLogging()` indiscriminadamente em produção, especialmente em sistemas que manipulam informações financeiras.

---

## 13. Exercício de decisão arquitetural

Uma aplicação apresenta os seguintes resultados:

| Indicador | Resultado |
|--------|--------|
| Movimentos por batch | 50.000 |
| Consultas SQL por batch | 50.001 |
| Memória do Worker | 2,1 GB |
| CPU do Worker | 28% |
| CPU do banco | 91% |
| Conexões ocupadas | 94% |
| Duração do batch | 18 minutos |

O código utiliza tracking, consultas individuais dentro de loops e paginação por OFFSET.

**Qual estratégia você defenderia como responsável técnico?**

Aumentar a memória dos Workers para 8 GB e manter o código atual.

Paralelizar as 50 mil consultas utilizando Task.WhenAll.

Aplicar Compiled Queries em todos os repositórios.

Eliminar N+1, aplicar projection, analisar índices e substituir OFFSET por batches com cursor.

Substituir imediatamente EF Core por Dapper em toda a aplicação.

[Ver solução comentada]

## 14. EF Core versus Dapper: decisão de engenharia

Não existe obrigação de utilizar uma única estratégia de persistência em toda a aplicação.

| Critério | EF Core | Dapper |
|--------|--------|--------|
| Modelagem de agregados | Muito adequado | Implementação manual |
| Change Tracking | Disponível | Não possui |
| Controle explícito do SQL | Disponível | Central na abordagem |
| Migrations integradas | Sim | Não |
| Consultas especializadas | Adequado | Muito adequado |
| Overhead de materialização | Variável | Geralmente menor |
| Produtividade em CRUD | Alta | Depende da implementação |

Uma arquitetura hexagonal permite combinar essas tecnologias sem expor os detalhes de persistência ao domínio.

**Application Layer**

Commands e Queries

**Write Adapter**

EF Core

Agregados e transações

**Read Adapter**

Dapper ou EF Projection

Consultas especializadas

**Aurora MySQL**

Separação lógica entre leitura e escrita sem exigir bancos ou microsserviços independentes.

Essa abordagem é compatível com CQRS, mas não exige Event Sourcing nem consistência eventual.

---

## 15. Desafio prático — Performance Engineering Lab

Crie um projeto .NET 8 com EF Core, MySQL, Testcontainers e BenchmarkDotNet.

Popule o banco com 1 milhão de movimentos financeiros sintéticos. Implemente diferentes estratégias de consulta e compare os resultados.

**Progresso do laboratório**

## %

de 10 etapas concluídas.

### Calculadora para registrar os resultados

Utilize esta ferramenta para comparar suas medições reais depois de executar o laboratório.

Latência anterior (ms)

Latência otimizada (ms)

Memória anterior (MB)

Memória otimizada (MB)

---

Speedup de latência

Redução de latência

Memória economizada

Redução de memória

[Copiar resultados]

Os valores iniciais são ilustrativos. Substitua pelas medições do laboratório.

Para benchmarks de acesso ao banco, mantenha condições comparáveis de volume, concorrência, cache, configuração do servidor e distribuição dos dados.

---

## 16. Treino de comunicação técnica

Imagine que sua liderança pergunte:

*Por que devemos investir na otimização do acesso a dados em vez de simplesmente aumentar a capacidade do Aurora?*

Tente formular uma resposta em até 30 segundos, contendo evidência, impacto, recomendação e benefício.

**Resposta de referência:**

> Identificamos que o gargalo está na estratégia de acesso a dados, com excesso de consultas, materialização desnecessária e paginação ineficiente. Aumentar a capacidade do Aurora pode aliviar temporariamente a saturação, mas mantém o custo estrutural da solução. Recomendo otimizar as consultas, validar os índices e medir novamente a capacidade. Assim, podemos reduzir latência, consumo de infraestrutura e risco operacional antes de investir em escalabilidade adicional.

## 17. Evolução de Pleno para Sênior

| Engenheiro Pleno | Engenheiro Sênior |
|--------|--------|
| Escreve consultas LINQ | Analisa o SQL e o execution plan |
| Utiliza `Include()` | Avalia cardinalidade e transferência |
| Implementa paginação | Escolhe estratégias conforme o volume |
| Configura connection pool | Gerencia o orçamento global de conexões |
| Utiliza async/await | Avalia concorrência e saturação |
| Otimiza métodos | Identifica gargalos sistêmicos |
| Escolhe um ORM | Avalia trade-offs de persistência |
| Mede tempo de execução | Mede latência, throughput, alocação e custo |

## Material complementar

**Microsoft — Efficient Querying**

Projection, índices, buffering, streaming e N+1.

[Estudar documentação](https://learn.microsoft.com/en-us/ef/core/performance/efficient-querying)

---

**Microsoft — Advanced Performance Topics**

Context pooling, compiled queries e cache.

[Estudar documentação](https://learn.microsoft.com/en-us/ef/core/performance/advanced-performance-topics)

---

**Microsoft — ExecuteUpdate e ExecuteDelete**

Operações set-based e limitações transacionais.

[Estudar documentação](https://learn.microsoft.com/en-us/ef/core/saving/execute-insert-update-delete)

---

**MySQL — EXPLAIN**

Interpretação dos planos de execução.

[Estudar documentação](https://dev.mysql.com/doc/refman/8.0/en/explain.html)

---

**BenchmarkDotNet**

Benchmarks e análise de alocações em .NET.

[Estudar documentação](https://benchmarkdotnet.org/)

**Principal aprendizado:** a consulta mais rápida não é necessariamente aquela que utiliza o ORM mais rápido. É aquela que executa somente o trabalho necessário, transfere somente os dados necessários e preserva as garantias do negócio.

Para esta sessão, adotei .NET 8 e Aurora MySQL como referência tecnológica. Os cenários, números e simuladores são didáticos; os trechos de código não foram executados nem submetidos a benchmarks reais.

---

**Próxima sessão — Internals do CLR e gerenciamento avançado de memória:** Stack e Heap, SOH, LOH, POH, Server GC, Workstation GC, boxing, `Span<T>`, `Memory<T>`, `ArrayPool<T>` e diagnóstico de memory leaks em Workers .NET executados no Kubernetes.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../seguranca/21-seguranca-avancada-em-asp-net-core-e-microsservicos.md) · [Próxima](../concorrencia-e-runtime/23-clr-garbage-collector-e-gerenciamento-avancado-de-memoria.md)
