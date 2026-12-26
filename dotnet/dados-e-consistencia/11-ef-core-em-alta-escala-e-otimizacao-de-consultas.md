# Treino .NET/C# — Sessão 11: EF Core em alta escala e otimização de consultas

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../concorrencia-e-runtime/10-clr-thread-pool-starvation-e-diagnostico-de-performance.md) · [Próxima](../resiliencia-e-operacao/12-resiliencia-avancada-com-polly-e-httpclient.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

Nível: Pleno avançado → Sênior · 20 minutos · .NET 8+ · EF Core · Aurora MySQL

**Objetivo:** aprender a identificar consultas ineficientes, escolher estratégias de paginação e otimizar o acesso a dados sem comprometer a consistência ou a escalabilidade.

Nas sessões anteriores estudamos Thread Pool starvation, GC, observabilidade e transações. Hoje vamos conectar esses conhecimentos ao desempenho do EF Core em uma aplicação com milhões de registros.

## 1. Cenário: API de contratos com 8 milhões de registros

Uma API financeira disponibiliza:

```http
GET /contracts?status=approved&page=5000&pageSize=50
```

A implementação atual é:

```csharp
public async Task<List<Contract>> GetAsync(
    int page,
    int pageSize,
    CancellationToken ct)
{
    return await db.Contracts
        .Where(x => x.Status == ContractStatus.Approved)
        .OrderByDescending(x => x.CreatedAtUtc)
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .ToListAsync(ct);
}
```

Em produção, o time observa:

| Métrica | Página 1 | Página 5.000 |
|--------|--------|--------|
| Latência p95 | 35 ms | 1.850 ms |
| CPU da API | 20% | 22% |
| Memória da API | 450 MB | 470 MB |
| Registros retornados | 50 | 50 |

Valores hipotéticos para o exercício.

A API continua retornando somente 50 contratos. Então, por que a página 5.000 é muito mais lenta?

A resposta pode estar na estratégia de paginação e no trabalho realizado pelo banco.

---

## 2. O custo oculto do `Skip()` e `Take()`

O EF Core traduz essa paginação para SQL semelhante a:

```sql
SELECT *
FROM Contracts
WHERE Status = 'Approved'
ORDER BY CreatedAtUtc DESC
LIMIT 50 OFFSET 249950;
```

Para chegar à página 5.000, o banco precisa avançar sobre aproximadamente 249.950 registros anteriores aos 50 solicitados.

Comparação conceitual das estratégias

```svg


![Diagrama da sessão 11](../assets/session-11-1.svg)


```

Ilustração conceitual, não uma medição de execução. O custo real depende dos índices, filtros e plano SQL.

Além do custo crescente, `OFFSET` pode produzir registros repetidos ou ignorados quando inserções ou exclusões ocorrem entre as páginas. 

## 3. Solução: Keyset Pagination

Em vez de solicitar a página 5.000, o cliente informa a posição do último contrato recebido.

Por exemplo, a página anterior terminou com:

```json
{
  "createdAtUtc": "2026-10-20T14:30:00Z",
  "id": 150020
}
```

A próxima consulta busca registros anteriores a essa posição:

```sql
SELECT Id, CreatedAtUtc, Amount
FROM Contracts
WHERE CompanyId = @companyId
  AND Status = 'Approved'
  AND (
      CreatedAtUtc < @lastDate
      OR (
          CreatedAtUtc = @lastDate
          AND Id < @lastId
      )
  )
ORDER BY CreatedAtUtc DESC, Id DESC
LIMIT 50;
```

A combinação `CreatedAtUtc` + `Id` fornece uma ordenação totalmente única, assumindo `Id` único.

### Implementação em EF Core

```csharp
public sealed record ContractCursor(
    DateTime CreatedAtUtc,
    long Id);

public sealed record ContractSummary(
    long Id,
    DateTime CreatedAtUtc,
    decimal Amount);

public async Task<IReadOnlyList<ContractSummary>> GetNextAsync(
    Guid companyId,
    ContractCursor? cursor,
    int pageSize,
    CancellationToken ct)
{
    var limit = Math.Clamp(pageSize, 1, 100);

    var query = db.Contracts
        .AsNoTracking()
        .Where(x =>
            x.CompanyId == companyId &&
            x.Status == ContractStatus.Approved);

    if (cursor is not null)
    {
        var date = cursor.CreatedAtUtc;
        var id = cursor.Id;

        query = query.Where(x =>
            x.CreatedAtUtc < date ||
            (x.CreatedAtUtc == date && x.Id < id));
    }

    return await query
        .OrderByDescending(x => x.CreatedAtUtc)
        .ThenByDescending(x => x.Id)
        .Select(x => new ContractSummary(
            x.Id,
            x.CreatedAtUtc,
            x.Amount))
        .Take(limit)
        .ToListAsync(ct);
}
```

A consulta possui três melhorias:

**Paginação por cursor:** não precisa percorrer todas as páginas anteriores.

**Projeção:** retorna somente as colunas necessárias para a resposta.

**Ausência de tracking:** explicita que a consulta não pretende modificar entidades. Como a projeção contém apenas valores escalares em um DTO, o EF Core já não rastrearia entidades nessa projeção específica.

A documentação da Microsoft recomenda keyset pagination para navegação sequencial e destaca a necessidade de ordenação única. 

### Uma ressalva importante

Keyset não garante uma fotografia imutável do banco. Alterações nas colunas de ordenação ou filtros entre requisições ainda podem afetar o conjunto percorrido.

Para exportações financeiras que exigem um conjunto consistente, pode ser necessário estabelecer um ponto de corte, snapshot ou estratégia própria de processamento.

---

## 4. Índices: o fator decisivo

A paginação por cursor não resolve tudo sozinha.

Imagine que a tabela tenha apenas um índice sobre `Id`.

O banco pode continuar precisando examinar muitos registros para atender aos filtros e à ordenação.

Para essa consulta, um índice candidato no MySQL 8 seria:

```sql
CREATE INDEX IX_Contracts_Pagination
ON Contracts (
    CompanyId,
    Status,
    CreatedAtUtc DESC,
    Id DESC
);
```

O índice começa pelas colunas de igualdade e continua pelas colunas utilizadas na ordenação.

Mas isso não significa que devemos criar o índice imediatamente em produção.

Precisamos verificar o plano de execução e o custo de manutenção, pois índices adicionais também aumentam o trabalho de escrita e o armazenamento. 

---

## 5. Exercício: qual otimização priorizar?

Você analisa uma consulta executada 1.000 vezes por segundo.

O diagnóstico indica:

| Componente | Tempo médio |
|--------|--------|
| Tradução/cache de consulta EF | 0,2 ms |
| Execução no Aurora | 85 ms |
| Materialização | 4 ms |
| Serialização | 2 ms |

O time propõe utilizar `EF.CompileAsyncQuery` para melhorar a performance.

**Qual decisão você tomaria?**

Aplicar compiled queries imediatamente.

Investigar SQL, índices e plano de execução primeiro.

Aumentar os pods no EKS.

Substituir todas as consultas EF Core por SQL puro.

[Ver solução comentada]

---

## 6. Quando usar `AsNoTracking` e compiled queries?

| Técnica | Quando considerar | Limitação |
|--------|--------|--------|
| `AsNoTracking()` | Consultas de entidades somente leitura | Não mantém entidades no Change Tracker |
| `AsNoTrackingWithIdentityResolution()` | Resultados com entidades repetidas e necessidade de reutilizar instâncias | Usa resolução de identidade temporária |
| Projeção com `Select()` | APIs que retornam DTOs | Precisa selecionar corretamente os dados |
| `EF.CompileAsyncQuery()` | Consulta estável, muito frequente e medida | Ganho pode ser pequeno diante do I/O |
| Keyset pagination | Navegação próxima/anterior | Não permite saltar diretamente para uma página arbitrária |

A escolha deve considerar a carga real e o comportamento do provider, não apenas microbenchmarks isolados. 

---

## 7. Desafio de aprofundamento — 15 minutos

Você recebeu a tarefa de otimizar um endpoint de consulta de contratos com 10 milhões de registros, atendendo 30 empresas diferentes.

A implementação deve cumprir estas condições:

- Isolar os resultados por `CompanyId` obtido do contexto de segurança.
- Retornar no máximo 100 registros por requisição.
- Suportar navegação por cursor.
- Evitar tracking e materialização de entidades desnecessárias.
- Manter ordenação determinística mesmo quando vários contratos possuem a mesma data.
- Demonstrar melhoria com medições reais, sem aumentar significativamente o custo de escrita.

**Sua missão:** implementar duas versões do endpoint, uma com `Skip/Take` e outra com keyset pagination. Use Testcontainers com MySQL e uma massa de dados representativa, compare latência p95, linhas examinadas e plano de execução.

Para validar o comportamento funcional, inclua um teste em que dois contratos possuem exatamente o mesmo `CreatedAtUtc`. A navegação não pode perder nem repetir esses contratos apenas por empate na ordenação.

## Principal aprendizado

A evolução de Pleno para Sênior exige distinguir três camadas de otimização:

**Código C#:** reduzir alocações, tracking e materialização desnecessária.

**EF Core:** escolher projeções, filtros, paginação e formato das consultas.

**Banco de dados:** analisar índices, seletividade, planos SQL e contenção.

O ganho mais significativo geralmente vem de descobrir **qual camada realmente está causando o gargalo**, antes de escolher a técnica de otimização.

**Próxima sessão:** resiliência avançada com Polly e `Microsoft.Extensions.Http.Resilience`, explorando timeout por tentativa, timeout total, circuit breaker e retry budgets em serviços financeiros, com testes de falha determinísticos.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../concorrencia-e-runtime/10-clr-thread-pool-starvation-e-diagnostico-de-performance.md) · [Próxima](../resiliencia-e-operacao/12-resiliencia-avancada-com-polly-e-httpclient.md)
