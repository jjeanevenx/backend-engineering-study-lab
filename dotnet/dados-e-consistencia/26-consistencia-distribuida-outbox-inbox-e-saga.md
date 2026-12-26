# Treino .NET/C# — Sessão 26: Consistência distribuída, Outbox, Inbox e Saga

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../resiliencia-e-operacao/25-resiliencia-avancada-e-prevencao-de-falhas-em-cascata.md) · [Próxima](../arquitetura-e-ddd/27-ddd-avancado-invariantes-e-aggregate-design.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

22/12/2026  40–50 minutos  Avançado — Sênior

**Stack:** .NET 8+, C#, EF Core, Aurora MySQL, AWS SQS, SNS, EKS, OpenTelemetry e xUnit.

**Objetivo:** projetar sistemas distribuídos que preservem invariantes de negócio mesmo diante de falhas de comunicação, entregas duplicadas e interrupções inesperadas de processos.

### Progressão do aprendizado

1. **Performance e gerenciamento de memória**
   
   Eficiência na utilização de recursos.
2. **Concorrência avançada**
   
   Controle da execução simultânea.
3. **Resiliência**
   
   Controle de falhas e proteção das dependências.
4. **Consistência distribuída — hoje**
   
   Preservação da integridade dos dados entre serviços.
5. Modelagem avançada de domínio e invariantes
   
   Próxima etapa.

**Pergunta central:** como garantir que uma operação financeira persistida no banco de dados seja comunicada aos demais serviços, mesmo que a aplicação falhe imediatamente após o commit?

---

## 1. Cenário realista: reconciliação de empréstimos consignados

Imagine uma plataforma responsável por receber movimentos financeiros, reconciliar contratos, atualizar saldos e notificar outros sistemas.

Movimentos diários

# 500 mil

Instâncias do Worker

# 20

Mensageria

# AWS SQS / SNS

Tolerância a efeitos financeiros duplicados

# Zero

O fluxo de negócio exige que, após reconciliar um movimento, o sistema publique um evento `MovementReconciled`.

Esse evento será consumido pelos serviços de contabilização, atualização de posição financeira, auditoria e notificação.

O problema é que persistir dados no MySQL e publicar mensagens no SNS são operações realizadas em sistemas independentes.

---

## 2. Dual Write Problem

Considere esta implementação:

```csharp
public async Task HandleAsync(
    ReconcileMovementCommand command,
    CancellationToken ct)
{
    var movement = await repository
        .GetByIdAsync(command.MovementId, ct);

    movement.Reconcile();

    await dbContext.SaveChangesAsync(ct);

    await eventPublisher.PublishAsync(
        new MovementReconciled(movement.Id),
        ct);
}
```

À primeira vista, a implementação parece correta. Entretanto, existe uma janela de inconsistência entre as duas operações.

O banco confirma a transação, mas o processo termina antes de publicar o evento.

O banco de dados informa que o movimento foi reconciliado, enquanto os demais serviços desconhecem essa alteração.

### E se invertermos a ordem?

```csharp
await eventPublisher.PublishAsync(domainEvent, ct);

await dbContext.SaveChangesAsync(ct);
```

Também existe um problema. O evento pode ser publicado com sucesso, mas a persistência pode falhar.

| Cenário | Consequência |
|--------|--------|
| Banco confirma, publicação falha | Evento ausente |
| Publicação confirma, banco falha | Evento inconsistente com o banco |
| Publicação confirma, resposta é perdida | Possível publicação duplicada |
| Processo termina entre operações | Estado parcialmente atualizado |

Uma transação do EF Core não inclui automaticamente uma chamada ao SNS ou SQS.

Esse é o **Dual Write Problem**.

---

## 3. Transactional Outbox Pattern

O Transactional Outbox resolve o problema de atomicidade entre a alteração de negócio e o registro da intenção de publicar um evento.

Em vez de publicar diretamente na mensageria, persistimos o evento no mesmo banco e na mesma transação da alteração de negócio.

```svg


![Diagrama da sessão 26](../assets/session-26-1.svg)


```

Se a transação falhar, nenhuma das duas alterações será confirmada.

Se a transação for concluída, tanto o movimento quanto o evento pendente estarão persistidos.

Um processo independente será responsável pela publicação posterior.

### Garantias e limitações

| Propriedade | Garantia |
|--------|--------|
| Atomicidade entre alteração e registro do evento | Sim |
| Recuperação após falha do processo | Possível |
| Publicação imediata | Não |
| Ausência de mensagens duplicadas | Não |
| Ordenação global de eventos | Não automaticamente |
| Entrega eventual | Condicionada à recuperação e operação do publisher |

O Outbox não elimina todos os problemas de sistemas distribuídos. Ele transforma uma falha potencialmente irrecuperável em trabalho durável e recuperável.

---

## 4. Implementação com EF Core

### Entidade de Outbox

```csharp
public sealed class OutboxMessage
{
    public Guid Id { get; init; }

    public string AggregateId { get; init; } = null!;

    public string EventType { get; init; } = null!;

    public string Payload { get; init; } = null!;

    public DateTime OccurredAtUtc { get; init; }

    public DateTime? PublishedAtUtc { get; set; }

    public DateTime? NextAttemptAtUtc { get; set; }

    public int Attempts { get; set; }

    public string? LastError { get; set; }

    public string? LockOwner { get; set; }

    public DateTime? LockedUntilUtc { get; set; }
}
```

### Contrato do evento de integração

```csharp
public sealed record MovementReconciledV1(
    Guid EventId,
    long MovementId,
    decimal Amount,
    long AggregateVersion,
    DateTime OccurredAtUtc);
```

Observe a presença de um identificador estável, uma versão do agregado e uma versão explícita do contrato do evento.

### Application Handler

```csharp
public async Task HandleAsync(
    ReconcileMovementCommand command,
    CancellationToken ct)
{
    var movement = await dbContext.Movements
        .SingleAsync(
            x => x.Id == command.MovementId,
            ct);

    movement.Reconcile();

    var integrationEvent = new MovementReconciledV1(
        Guid.NewGuid(),
        movement.Id,
        movement.Amount,
        movement.Version,
        DateTime.UtcNow);

    dbContext.OutboxMessages.Add(
        new OutboxMessage
        {
            Id = integrationEvent.EventId,

            AggregateId = movement.Id.ToString(),

            EventType = "movement.reconciled.v1",

            Payload = JsonSerializer.Serialize(
                integrationEvent),

            OccurredAtUtc =
                integrationEvent.OccurredAtUtc
        });

    await dbContext.SaveChangesAsync(ct);
}
```

Em um provider relacional que suporta transações, o EF Core normalmente executa todas as alterações de uma única chamada a `SaveChangesAsync()` dentro de uma transação.

Não é necessário abrir uma transação manual exclusivamente para esse exemplo.

Entretanto, também é necessário proteger o comando contra reexecuções e concorrência. O Outbox, sozinho, não impede que o mesmo comando de reconciliação produza múltiplos eventos.

---

## 5. Outbox Publisher: o problema da concorrência distribuída

Imagine que existam 20 pods executando o publisher.

Todos podem consultar simultaneamente os mesmos eventos pendentes.

```sql
SELECT *
FROM outbox_messages
WHERE published_at_utc IS NULL
LIMIT 100;
```

Essa consulta, isoladamente, não garante que apenas um pod obtenha cada registro.

### Estratégias de coordenação

| Estratégia | Trade-off |
|--------|--------|
| Publisher único | Simplicidade, mas limita escalabilidade |
| Row-level locking | Coordenação pelo banco |
| `FOR UPDATE SKIP LOCKED` | Distribuição concorrente de registros |
| Lease com expiração | Recuperação após falha do proprietário |
| Change Data Capture | Menos polling, maior complexidade operacional |

Para Aurora MySQL compatível com MySQL 8.0, podemos avaliar `FOR UPDATE SKIP LOCKED`.

### Reserva de mensagens

```sql
START TRANSACTION;

SELECT id
FROM outbox_messages
WHERE published_at_utc IS NULL
  AND (
      locked_until_utc IS NULL
      OR locked_until_utc <= UTC_TIMESTAMP(6)
  )
  AND (
      next_attempt_at_utc IS NULL
      OR next_attempt_at_utc <= UTC_TIMESTAMP(6)
  )
ORDER BY occurred_at_utc, id
LIMIT 100
FOR UPDATE SKIP LOCKED;

-- Atualizar os IDs selecionados:
-- lock_owner = identificador da reserva
-- locked_until_utc = instante de expiração

COMMIT;
```

O `SELECT` e a atualização da reserva precisam acontecer na mesma transação e conexão.

Após confirmar a reserva, o publisher pode executar a chamada de rede sem manter a transação do banco aberta.

Distribuição de mensagens entre publishers concorrentes por meio de reservas persistentes.

A confirmação da publicação deve verificar se o registro ainda pertence à reserva original. Uma reserva expirada pode ter sido adquirida por outro publisher.

Mesmo com esse mecanismo, duplicidades continuam possíveis.

---

## 6. Por que o Outbox não garante Exactly Once?

Considere esta sequência:

1. Publisher reserva o evento.
2. Publisher envia o evento ao SNS.
3. SNS confirma o recebimento.
4. O pod termina inesperadamente.
5. O registro permanece pendente no Outbox.
6. O lease expira e outro pod reserva o evento.
7. **O mesmo evento é publicado novamente.**

Não existe uma transação atômica compartilhada entre a confirmação do SNS e a atualização do Outbox no MySQL.

Portanto, devemos projetar o sistema considerando a possibilidade de publicação e entrega duplicadas.

A solução complementar é o **Transactional Inbox Pattern**.

---

## 7. Transactional Inbox Pattern

O Inbox registra os eventos processados pelo consumidor.

A identificação do evento e seu efeito de negócio devem ser persistidos atomicamente.

**SQS — MovementReconciled**

EventId: abc-123

**Consumer .NET**

Mesma transação de banco

**Inbox**

Registra EventId

**Ledger**

Registra efeito financeiro

**Commit confirmado**

Somente depois: DeleteMessage

### Modelagem da tabela

```sql
CREATE TABLE inbox_messages (
    consumer_name VARCHAR(100) NOT NULL,
    event_id CHAR(36) NOT NULL,
    processed_at_utc DATETIME(6) NOT NULL,

    PRIMARY KEY (consumer_name, event_id)
);
```

A chave composta permite que diferentes consumidores processem o mesmo evento, mantendo a deduplicação independente por consumidor lógico.

### Implementação conceitual

```csharp
public async Task HandleAsync(
    MovementReconciledV1 message,
    CancellationToken ct)
{
    await using var transaction =
        await dbContext.Database
            .BeginTransactionAsync(ct);

    dbContext.InboxMessages.Add(
        new InboxMessage
        {
            ConsumerName = "AccountingConsumer",

            EventId = message.EventId,

            ProcessedAtUtc = DateTime.UtcNow
        });

    try
    {
        await dbContext.SaveChangesAsync(ct);
    }
    catch (DbUpdateException ex)
        when (IsInboxDuplicateKeyViolation(ex))
    {
        await transaction.RollbackAsync(ct);

        return;
    }

    var entry = LedgerEntry.Create(
        message.MovementId,
        message.Amount);

    dbContext.LedgerEntries.Add(entry);

    await dbContext.SaveChangesAsync(ct);

    await transaction.CommitAsync(ct);
}
```

O método `IsInboxDuplicateKeyViolation()` precisa identificar especificamente a violação de unicidade do Inbox, considerando o provider utilizado.

Não devemos interpretar qualquer `DbUpdateException` como uma mensagem duplicada.

O exemplo pressupõe um `DbContext` independente por processamento e que eventuais estratégias de retry do EF Core sejam coordenadas com a transação explícita.

---

## 8. Race Condition na implementação de idempotência

Uma implementação frequentemente encontrada em code reviews:

```csharp
var alreadyProcessed =
    await dbContext.InboxMessages
        .AnyAsync(x => x.EventId == message.EventId);

if (alreadyProcessed)
    return;

await ProcessFinancialMovementAsync(message);

await RegisterProcessedEventAsync(message);
```

O problema é conhecido como **TOCTOU — Time of Check to Time of Use**.

Os dois pods podem consultar a tabela antes que qualquer um registre o evento.

A consulta `AnyAsync()` não constitui uma garantia de exclusão mútua.

A proteção efetiva deve ser estabelecida por uma operação atômica, como uma constraint de unicidade, associada à mesma transação do efeito de negócio.

---

## 9. Simulador de falhas: Outbox e Inbox

Explore o comportamento das diferentes estratégias diante de interrupções inesperadas.

- [ ] Transactional Outbox habilitado (Current selection unavailable.)

- [ ] Transactional Inbox habilitado (Current selection unavailable.)

Ponto de falha

---

---

Modelo didático de uma falha isolada, com recuperação dos processos e deduplicação transacional quando habilitada.

Teste especialmente o cenário de falha após a publicação com Outbox habilitado e Inbox desabilitado.

Isso demonstra por que os dois padrões são complementares.

---

## 10. Saga Pattern

Outbox e Inbox resolvem problemas de comunicação confiável e deduplicação. Entretanto, uma operação de negócio pode envolver múltiplos serviços, cada um com sua própria transação local.

Considere a liquidação de um empréstimo:

O que acontece se a reserva financeira for concluída, mas o registro contábil falhar permanentemente?

Não podemos simplesmente executar um rollback SQL em todos os bancos.

Uma Saga representa uma sequência de transações locais coordenadas, com mecanismos de recuperação e, quando aplicável, transações compensatórias.

---

## 11. Coreografia versus Orquestração

**Coreografia**

Os serviços reagem a eventos sem um coordenador central explícito.

**Orquestração**

Um coordenador persistente controla o progresso e as decisões do workflow.

| Critério | Coreografia | Orquestração |
|--------|--------|--------|
| Coordenação | Distribuída | Explícita |
| Fluxos simples | Boa adequação | Pode ser excessiva |
| Fluxos complexos | Difíceis de rastrear | Mais previsíveis |
| Compensações | Distribuídas | Centralmente coordenadas |
| Acoplamento | Contratos de eventos | Contratos com o orquestrador |
| Observabilidade do workflow | Mais trabalhosa | Mais direta |
| Complexidade operacional | Cresce com o fluxo | Exige infraestrutura de coordenação |

Para workflows financeiros com múltiplas etapas, auditoria, prazos e compensações, a orquestração costuma ser uma alternativa particularmente interessante.

Isso não significa que todos os eventos de integração precisem participar de uma Saga.

---

## 12. Transações compensatórias

Uma compensação não é necessariamente a inversão técnica de uma operação. É uma nova operação de negócio que neutraliza ou trata o efeito anterior.

| Operação original | Possível compensação |
|--------|--------|
| Reservar valor | Liberar reserva |
| Debitar valor | Registrar estorno |
| Bloquear contrato | Desbloquear contrato |
| Criar solicitação | Cancelar solicitação |
| Enviar notificação | Enviar comunicação corretiva |
| Liquidar operação irreversível | Encaminhar para reconciliação |

Em sistemas financeiros, apagar um lançamento anterior pode violar requisitos de auditoria.

Frequentemente, o correto é preservar o lançamento original e criar um lançamento compensatório.

### Simulador de execução da Saga

Simular falha na etapaCurrent selection unavailable.

- [ ] Simular falha na compensação da reserva (Current selection unavailable.)

---

---

Estado final da Saga

Modelo hipotético que pressupõe falhas conhecidas, operações reversíveis e compensação contábil bem-sucedida.

Uma compensação também pode falhar. Por isso, precisa ser persistente, rastreável, idempotente e recuperável.

---

## 13. Implementando uma Saga como State Machine

```csharp
public enum SettlementStatus
{
    Created,
    ContractValidated,
    FundsReserved,
    AccountingRegistered,
    Completed,
    CompensationPending,
    Compensated,
    Failed
}
```

```csharp
public sealed class SettlementSaga
{
    public Guid Id { get; private set; }

    public long ContractId { get; private set; }

    public SettlementStatus Status { get; private set; }

    public long Version { get; private set; }

    public void ConfirmFundsReservation()
    {
        if (Status != SettlementStatus.ContractValidated)
        {
            throw new InvalidOperationException(
                "Invalid saga transition.");
        }

        Status = SettlementStatus.FundsReserved;

        Version++;
    }

    public void RequestCompensation()
    {
        if (Status is not (
            SettlementStatus.FundsReserved or
            SettlementStatus.AccountingRegistered))
        {
            throw new InvalidOperationException(
                "Compensation not allowed.");
        }

        Status = SettlementStatus.CompensationPending;

        Version++;
    }
}
```

O estado deve ser persistido, e não mantido exclusivamente na memória do orquestrador.

Cada transição que gera um comando para outro serviço pode utilizar Transactional Outbox.

O consumidor do comando pode utilizar Transactional Inbox.

Assim, os três padrões trabalham conjuntamente.

---

## 14. Optimistic Concurrency no EF Core

Imagine que duas instâncias recebam simultaneamente eventos relacionados à mesma Saga.

Ambas carregam a versão 5 do estado e tentam persistir a versão 6.

Para evitar que uma atualização sobrescreva a outra, podemos configurar um concurrency token.

```csharp
builder.Entity<SettlementSaga>()
    .Property(x => x.Version)
    .IsConcurrencyToken();
```

Conceitualmente, o EF Core produzirá uma atualização semelhante a:

```sql
UPDATE settlement_sagas
SET
    status = 'FundsReserved',
    version = 6
WHERE id = @id
  AND version = 5;
```

Se outro processo já tiver atualizado o registro, nenhuma linha será afetada e o EF Core poderá lançar `DbUpdateConcurrencyException`.

```csharp
try
{
    await dbContext.SaveChangesAsync(ct);
}
catch (DbUpdateConcurrencyException)
{
    // Recarregar o estado.
    // Reavaliar a transição.
    // Identificar duplicidade ou conflito.
}
```

Não basta repetir automaticamente o `SaveChangesAsync()`.

É necessário reavaliar a decisão de negócio utilizando o estado atualizado.

Essa é uma conexão importante com a sessão anterior sobre resiliência: **nem todo conflito pode ser tratado por um retry puramente técnico.**

---

## 15. Ordenação e versionamento de eventos

Considere três eventos do mesmo contrato:

**Ordem de produção**

**Possível ordem de recebimento**

Um consumidor que recebe a versão 12 antes da versão 11 precisa saber se pode aplicar o evento imediatamente.

| Condição | Tratamento possível |
|--------|--------|
| Versão igual à última aplicada | Identificar duplicidade |
| Versão inferior | Identificar evento antigo |
| Próxima versão esperada | Aplicar normalmente |
| Versão superior à esperada | Detectar lacuna e recuperar estado |

A estratégia depende da semântica do evento.

Um evento que representa um snapshot completo pode permitir ignorar versões anteriores. Um evento incremental, como um lançamento de débito, pode exigir a aplicação de todas as alterações relevantes.

### SQS Standard versus FIFO

| Característica | Standard | FIFO |
|--------|--------|--------|
| Ordenação | Best effort | Dentro do Message Group |
| Entrega duplicada | Possível | Reentrega ao consumidor continua possível |
| Deduplicação de envio | Sem garantia equivalente | Janela de deduplicação de cinco minutos |
| Idempotência de negócio | Necessária | Continua necessária |

Uma fila FIFO não elimina a necessidade de Inbox.

Além disso, se múltiplos publishers enviarem eventos fora de ordem, o FIFO não corrigirá automaticamente a sequência lógica do agregado.

---

## 16. Capacidade e backlog do Outbox

Um Outbox também é uma fila persistente. Se sua capacidade de publicação for inferior à taxa de criação de eventos, haverá acúmulo de registros.

Eventos produzidos/s

> Exercício manual: varie o valor de 50 a 2000 (passo 50).

Quantidade de publishers

> Exercício manual: varie o valor de 1 a 20.

Publicações/s por instância

> Exercício manual: varie o valor de 10 a 500 (passo 10).

Backlog inicial

> Exercício manual: varie o valor de 0 a 1000000 (passo 10000).

---

Capacidade de publicação

Capacidade líquida

Tempo estimado para eliminar o backlog

Modelo idealizado que pressupõe capacidade constante, sem contenção no banco, throttling ou retries.

O dimensionamento precisa considerar não apenas o volume de eventos, mas também a capacidade do banco de dados de suportar polling, locking, atualizações e limpeza de registros históricos.

---

## 17. Alternativas arquiteturais na AWS

Considerando uma arquitetura com .NET, Aurora MySQL, DynamoDB, SNS e SQS, existem diferentes maneiras de implementar publicação confiável.

**Aurora MySQL + Transactional Outbox**
Persistência relacional, transações ACID e publisher em .NET. Boa opção quando o domínio já utiliza EF Core e MySQL.

---

**DynamoDB + DynamoDB Streams**
Publicação orientada às alterações persistidas. É possível utilizar transações para registrar a alteração de negócio e um item de evento, posteriormente processado pelo stream.

---

**Change Data Capture — CDC**
Captura alterações do log transacional do banco. Pode reduzir a necessidade de polling, mas introduz requisitos adicionais de infraestrutura e recuperação.

---

**AWS Step Functions**
Alternativa para orquestração persistente de workflows e Sagas, com estados, tratamento de falhas e coordenação explícita de etapas.

Nenhuma dessas alternativas elimina automaticamente a necessidade de idempotência nas fronteiras entre serviços.

---

## 18. Observabilidade e segurança

Uma arquitetura distribuída precisa permitir responder rapidamente:

*Onde está o movimento financeiro? Qual etapa foi concluída? Qual evento falhou? Existe uma compensação pendente?*

### Métricas essenciais

| Métrica | Finalidade |
|--------|--------|
| `outbox.pending.count` | Volume de eventos pendentes |
| `outbox.oldest.age` | Atraso de publicação |
| `outbox.publish.failures` | Falhas de comunicação |
| `outbox.lease.expired` | Reservas expiradas |
| `inbox.duplicates` | Eventos duplicados identificados |
| `saga.duration` | Tempo de execução do workflow |
| `saga.compensation.pending` | Compensações não concluídas |
| `saga.concurrency.conflicts` | Conflitos de atualização |
| `saga.stuck.count` | Workflows sem progresso |

### Identificadores de rastreabilidade

| Identificador | Responsabilidade |
|--------|--------|
| `EventId` | Identifica um evento específico |
| `CorrelationId` | Relaciona operações do mesmo fluxo |
| `CausationId` | Identifica o evento ou comando causador |
| `AggregateId` | Identifica a entidade de negócio |
| `TraceId` | Relaciona a telemetria distribuída |
| `AggregateVersion` | Representa a evolução do estado |

Na perspectiva de segurança, os eventos devem carregar somente os dados necessários ao consumidor. Evite armazenar CPF, tokens, credenciais ou informações financeiras desnecessárias no payload do Outbox e nos logs.

Defina também políticas de retenção. Remover registros do Inbox prematuramente pode permitir que eventos antigos, reprocessados posteriormente, voltem a produzir efeitos financeiros.

---

## 19. Exercício de decisão arquitetural

Você precisa implementar um sistema de reconciliação com as seguintes restrições:

| Requisito | Restrição |
|--------|--------|
| Banco principal | Aurora MySQL |
| Mensageria | SNS e SQS |
| Processamento | Workers .NET no EKS |
| Volume | 500 mil movimentos/dia |
| Transação distribuída global | Indisponível |
| Perda de eventos | Inaceitável |
| Efeitos financeiros duplicados | Inaceitáveis |
| Falhas de comunicação | Esperadas |

**Qual arquitetura você defenderia em uma reunião de design review?**

Salvar o movimento e publicar diretamente no SNS, utilizando três retries.

Publicar no SNS antes de persistir o movimento, garantindo que o evento seja entregue primeiro.

Utilizar SQS FIFO e assumir que não haverá efeitos duplicados.

Utilizar Outbox transacional, publishers com reservas persistentes, Inbox transacional e Saga quando o workflow exigir coordenação.

Utilizar SemaphoreSlim singleton para garantir que apenas um Worker processe cada movimento.

[Ver solução comentada]

### Arquitetura de referência

**SQS — movimentos recebidos**

**Reconciliation Worker**

.NET / EKS / KEDA

Aurora MySQL — transação local

**Outbox Publisher**

Lease, retries controlados e métricas

**SNS — eventos de integração**

```svg


![Diagrama da sessão 26](../assets/session-26-2.svg)


```

---

## 20. Laboratório prático — Distributed Consistency Lab

Crie uma solução com a seguinte estrutura:

```text
DistributedConsistencyLab/
├── src/
│   ├── Domain/
│   ├── Application/
│   ├── Infrastructure/
│   ├── Reconciliation.Api/
│   ├── Outbox.Worker/
│   └── Accounting.Worker/
└── tests/
    ├── UnitTests/
    └── IntegrationTests/
```

Utilize EF Core com MySQL, Testcontainers para testes de integração e uma abstração de mensageria que permita simular falhas determinísticas.

### Casos de teste obrigatórios

| Teste | Resultado esperado |
|--------|--------|
| Falha antes do commit | Movimento e Outbox não persistidos |
| Falha após o commit | Evento permanece recuperável |
| Falha após publicação | Possível reenvio com mesmo EventId |
| Duas entregas simultâneas | Um único efeito financeiro |
| Falha durante contabilização | Rollback do Inbox e do lançamento |
| Falha após commit do consumidor | Reentrega sem novo lançamento |
| Expiração de lease | Outro publisher recupera o evento |
| Conflito de versão da Saga | Estado reavaliado |
| Falha de compensação | Estado pendente e recuperável |

### Exemplo de teste de integração

```csharp
[Fact]
public async Task DuplicateEvent_ShouldCreateOnlyOneLedgerEntry()
{
    var message = CreateMovementReconciledEvent();

    await Task.WhenAll(
        ProcessInIndependentScopeAsync(message),
        ProcessInIndependentScopeAsync(message));

    await using var dbContext =
        await CreateDbContextAsync();

    var entries = await dbContext.LedgerEntries
        .CountAsync(
            x => x.MovementId == message.MovementId);

    Assert.Equal(1, entries);

    var inboxCount = await dbContext.InboxMessages
        .CountAsync(
            x => x.EventId == message.EventId);

    Assert.Equal(1, inboxCount);
}
```

Os métodos auxiliares representam a infraestrutura do laboratório. Cada execução concorrente precisa utilizar seu próprio escopo de DI e sua própria instância de `DbContext`.

**Importante:** não utilize exclusivamente o provider EF Core InMemory para validar atomicidade, constraints relacionais, locking ou comportamento transacional. Utilize um banco relacional real compatível com o ambiente de produção.

---

## 21. Desafio de aprofundamento

Implemente o laboratório progressivamente, começando com um produtor e um consumidor. Depois, introduza concorrência e falhas controladas.

**Progresso do desafio**

## %

de 10 etapas concluídas.

**Desafio adicional de nível Sênior:** faça a aplicação processar 10 mil movimentos sintéticos, introduza falhas em pontos específicos do pipeline e demonstre, por meio de consultas ao banco, que nenhum efeito financeiro foi perdido ou duplicado no conjunto de testes executado.

---

## 22. Avaliação de conhecimento

**Consistência distribuída**

/6

---

## 23. Treino de comunicação técnica

Imagine que um arquiteto pergunte durante um design review:

**Por que precisamos criar tabelas de Outbox e Inbox se já utilizamos SQS e políticas de retry?**

Prepare uma resposta de até 30 segundos.

Resposta de referência:

> O SQS oferece transporte durável de mensagens, mas não garante atomicidade entre a persistência do nosso banco e a publicação do evento. O Outbox resolve essa fronteira registrando a intenção de publicação na mesma transação de negócio. Como reenvios continuam possíveis, utilizamos Inbox transacional para impedir efeitos duplicados. Dessa forma, preservamos a consistência financeira mesmo diante de falhas intermediárias.

## 24. Evolução de Pleno para Sênior

| Engenheiro Pleno | Engenheiro Sênior |
|--------|--------|
| Publica eventos | Avalia atomicidade da publicação |
| Implementa consumidores | Preserva invariantes diante de reentregas |
| Utiliza transações SQL | Identifica fronteiras transacionais |
| Implementa retries | Diferencia recuperação técnica de recuperação de negócio |
| Utiliza mensageria | Compreende garantias reais de entrega |
| Implementa workflows | Modela Sagas e compensações |
| Utiliza EF Core | Controla concorrência e conflitos de estado |
| Testa funcionalidades | Testa falhas entre fronteiras transacionais |
| Implementa arquitetura | Documenta garantias, limitações e trade-offs |

---

## 25. Material complementar

**AWS — Transactional Outbox Pattern**

Dual Write Problem e publicação confiável de eventos.

[Estudar documentação](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

---

**Microsoft — EF Core Transactions**

Transações locais, savepoints e controle transacional.

[Estudar documentação](https://learn.microsoft.com/en-us/ef/core/saving/transactions)

---

**Microsoft — Handling Concurrency Conflicts**

Optimistic concurrency e concurrency tokens.

[Estudar documentação](https://learn.microsoft.com/en-us/ef/core/saving/concurrency)

---

**AWS — Saga Orchestration Pattern**

Coordenação de transações distribuídas e compensações.

[Estudar documentação](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-orchestration.html)

---

**Microservices Patterns — Idempotent Consumer**

Fundamentos do processamento idempotente de mensagens.

[Estudar artigo](https://microservices.io/patterns/communication-style/idempotent-consumer.html)

---

**Testcontainers for .NET**

Testes de integração com infraestrutura real em containers.

[Estudar documentação](https://dotnet.testcontainers.org/)

**Principal aprendizado:** em sistemas distribuídos, não devemos pressupor que uma operação será executada exatamente uma vez. Devemos projetar mecanismos que permitam repetir operações, recuperar falhas e preservar as invariantes de negócio, independentemente da quantidade de tentativas.

Os cenários e valores são ilustrativos. Os exemplos não foram compilados nem executados nesta sessão.

---

## Próxima sessão — 24/12/2026

**DDD avançado: Aggregate Design, invariantes e fronteiras transacionais.**

Abordaremos Aggregate Root, Value Objects, Domain Services, Domain Events, anemic domain model, consistência entre agregados, Specification Pattern, modelagem de estados, optimistic concurrency e testes de domínio.

O objetivo será compreender como definir corretamente as fronteiras do domínio antes de decidir quais mecanismos de consistência distribuída devem ser utilizados.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../resiliencia-e-operacao/25-resiliencia-avancada-e-prevencao-de-falhas-em-cascata.md) · [Próxima](../arquitetura-e-ddd/27-ddd-avancado-invariantes-e-aggregate-design.md)
