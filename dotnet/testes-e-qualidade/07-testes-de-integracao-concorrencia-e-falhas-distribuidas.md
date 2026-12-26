# Treino .NET/C# — Sessão 7: Testes de integração, concorrência e falhas distribuídas

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../dados-e-consistencia/06-transacoes-consistencia-e-transactional-outbox.md) · [Próxima](../arquitetura-e-ddd/08-arquitetura-hexagonal-ports-adapters-e-testes-de-contrato.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Nível:** Pleno avançado → Sênior  
**Duração:** 20–25 minutos  
**Stack:** .NET 8+, C#, xUnit, EF Core, Testcontainers, MySQL e SQS  
**Competência:** demonstrar, por meio de testes automatizados, que uma aplicação mantém suas invariantes de negócio mesmo diante de concorrência, duplicidades e falhas parciais.

## 1. Cenário: processamento financeiro com garantia de idempotência

Na sessão anterior, implementamos conceitualmente o padrão Transactional Outbox.

Nossa arquitetura era:

```text
Contract API
    │
    ▼
Aurora MySQL
    │
    ▼
Outbox Publisher
    │
    ▼
SQS
    │
    ▼
Financial Worker
    │
    ▼
Aurora MySQL
```

Agora precisamos garantir que ela funcione corretamente em situações adversas.

Imagine que o Worker receba o evento:

```json
{
  "eventId": "evt-123",
  "contractId": "contract-456",
  "amount": 1500.00
}
```

A regra de negócio é:

> Um mesmo evento financeiro pode ser entregue várias vezes, mas seu efeito financeiro deve ser aplicado no máximo uma vez.

Um teste tradicional poderia verificar:

```csharp
[Fact]
public async Task Should_Process_Payment()
{
    // Arrange
    var payment = new Payment(1500);

    // Act
    await service.ProcessAsync(payment);

    // Assert
    Assert.True(payment.IsProcessed);
}
```

Esse teste verifica o caminho de sucesso, mas não demonstra que a aplicação suporta mensagens duplicadas.

É aqui que precisamos evoluir nossa estratégia de testes.

---

## 2. Pirâmide de testes: o que testar em cada nível?

Considere três categorias.

| Categoria | Objetivo | Exemplo |
|---|---|---|
| Unitário | Validar regras isoladas | Contrato não pode ser aprovado duas vezes |
| Integração | Validar interação real entre componentes | EF Core + MySQL + transações |
| End-to-end | Validar fluxo completo | API → Outbox → SQS → Worker |

Um erro comum é tentar provar propriedades transacionais utilizando apenas mocks.

Exemplo:

```csharp
repositoryMock
    .Setup(x => x.SaveAsync(
        It.IsAny<Contract>(),
        It.IsAny<CancellationToken>()))
    .Returns(Task.CompletedTask);
```

Esse mock não consegue demonstrar que:

- O banco respeita uma restrição `UNIQUE`.
- Uma transação realmente executa rollback.
- Duas conexões concorrentes produzem o comportamento esperado.
- O SQL gerado pelo EF Core é compatível com MySQL.

A documentação do EF Core recomenda considerar testes contra o mesmo mecanismo de banco utilizado em produção. Ela também desaconselha o provider InMemory para testar comportamentos relacionais, especialmente transações e consultas SQL. 

**Princípio de engenharia:** escolha o nível de teste de acordo com a propriedade que precisa demonstrar.

---

# 3. Criando um ambiente de testes com Testcontainers

O Testcontainers permite iniciar instâncias descartáveis de serviços reais durante os testes.

Em nosso cenário:

```text
xUnit
  │
  ▼
Testcontainers
  │
  ▼
Docker
  │
  ▼
MySQL
  │
  ▼
EF Core
  │
  ▼
PaymentProcessor
```

Assim, podemos testar transações e restrições reais do MySQL sem utilizar um banco compartilhado entre desenvolvedores.

### Dependências

No projeto de testes:

```bash
dotnet add package Microsoft.NET.Test.Sdk
dotnet add package xunit
dotnet add package xunit.runner.visualstudio
dotnet add package Testcontainers.MySql
dotnet add package Pomelo.EntityFrameworkCore.MySql
```

Use versões compatíveis com o target framework e com a versão do EF Core adotada pelo projeto.

A API `MySqlBuilder` faz parte do módulo oficial do Testcontainers para .NET. 

### Criando a fixture

O exemplo utiliza xUnit v2:

```csharp
using Testcontainers.MySql;
using Xunit;

public sealed class MySqlFixture : IAsyncLifetime
{
    private readonly MySqlContainer _container =
        new MySqlBuilder("mysql:8.0")
            .Build();

    public string ConnectionString =>
        _container.GetConnectionString();

    public async Task InitializeAsync()
    {
        await _container.StartAsync();
    }

    public async Task DisposeAsync()
    {
        await _container.DisposeAsync();
    }
}
```

O ciclo de vida é:

```text
Inicializar fixture
       │
       ▼
Iniciar MySQL
       │
       ▼
Aplicar migrations
       │
       ▼
Executar testes
       │
       ▼
Descartar container
```

Em um projeto real, aplicamos as migrations antes dos testes e garantimos isolamento dos dados entre casos.

Uma fixture compartilhada economiza inicializações, mas exige cuidado com paralelismo. Podemos usar bancos ou schemas separados, transações de teste quando apropriado, ou limpeza controlada entre execuções.

Documentação: Testcontainers com xUnit.

---

# 4. Primeiro teste avançado: processamento duplicado

Vamos definir duas entidades simplificadas.

```csharp
public sealed class FinancialAccount
{
    public Guid Id { get; set; }

    public decimal Balance { get; set; }
}

public sealed class ProcessedMessage
{
    public string EventId { get; set; } = default!;

    public DateTime ProcessedAtUtc { get; set; }
}
```

No `DbContext`:

```csharp
protected override void OnModelCreating(
    ModelBuilder modelBuilder)
{
    modelBuilder.Entity<ProcessedMessage>()
        .HasKey(x => x.EventId);

    modelBuilder.Entity<FinancialAccount>()
        .Property(x => x.Balance)
        .HasPrecision(18, 2);
}
```

A chave primária de `ProcessedMessage` impede que dois registros com o mesmo `EventId` sejam persistidos.

**Mas atenção:** uma restrição única, isoladamente, não garante idempotência dos efeitos financeiros. O registro de processamento e a alteração financeira precisam estar na mesma transação.

### Implementação do processamento

Considere:

```csharp
public async Task ProcessAsync(
    PaymentEvent message,
    CancellationToken ct)
{
    await using var transaction =
        await db.Database.BeginTransactionAsync(ct);

    var alreadyProcessed =
        await db.ProcessedMessages.AnyAsync(
            x => x.EventId == message.EventId,
            ct);

    if (alreadyProcessed)
        return;

    var account = await db.FinancialAccounts
        .SingleAsync(
            x => x.Id == message.AccountId,
            ct);

    account.Balance += message.Amount;

    db.ProcessedMessages.Add(new ProcessedMessage
    {
        EventId = message.EventId,
        ProcessedAtUtc = DateTime.UtcNow
    });

    await db.SaveChangesAsync(ct);

    await transaction.CommitAsync(ct);
}
```

Essa implementação possui uma característica positiva: a atualização do saldo e o registro de idempotência participam da mesma transação.

Entretanto, a consulta `alreadyProcessed` **não é suficiente para proteger contra concorrência**.

Duas instâncias podem verificar que o evento ainda não existe e tentar processá-lo simultaneamente.

A restrição única será a última linha de defesa.

Para transformar isso em um consumidor robusto, precisamos tratar especificamente a violação de chave duplicada, executar rollback e verificar o resultado já confirmado. Não devemos tratar qualquer `DbUpdateException` como duplicidade.

Além disso, para eventos diferentes que atualizam a mesma conta, é necessário controle de concorrência ou atualização atômica do saldo.

---

# 5. Teste de idempotência

Vamos começar pelo caso sequencial.

```csharp
[Fact]
public async Task Should_Not_Apply_Same_Event_Twice()
{
    // Arrange
    var accountId = Guid.NewGuid();

    var message = new PaymentEvent(
        EventId: "evt-123",
        AccountId: accountId,
        Amount: 1500m);

    await SeedAccountAsync(
        accountId,
        initialBalance: 0m);

    // Act
    await ProcessInNewScopeAsync(message);

    await ProcessInNewScopeAsync(message);

    // Assert
    var account = await GetAccountAsync(accountId);

    var processedCount =
        await CountProcessedMessagesAsync("evt-123");

    Assert.Equal(1500m, account.Balance);
    Assert.Equal(1, processedCount);
}
```

Os métodos auxiliares representam operações de preparação e consulta do banco de testes; cada processamento deve resolver um novo `DbContext`.

Esse teste verifica duas invariantes:

```text
Evento recebido 2 vezes
          │
          ▼
Saldo atualizado 1 vez
          │
          ▼
Registro de processamento único
```

O teste deve passar sem depender de uma instância compartilhada de `DbContext`.

Isso é importante porque o Change Tracker pode mascarar erros quando usamos o mesmo contexto para preparar, executar e verificar dados.

---

# 6. Segundo teste: concorrência real

Agora aumentamos a dificuldade.

Imagine dois pods consumindo a mesma mensagem simultaneamente:

```text
                   SQS
                    │
           ┌────────┴────────┐
           ▼                 ▼
        Worker A          Worker B
           │                 │
           ▼                 ▼
      Evento 123         Evento 123
           │                 │
           └────────┬────────┘
                    ▼
                  MySQL
```

Nosso teste precisa simular duas operações independentes.

```csharp
[Fact]
public async Task Should_Apply_Event_Only_Once_When_Concurrent()
{
    // Arrange
    var accountId = Guid.NewGuid();

    await SeedAccountAsync(
        accountId,
        initialBalance: 0m);

    var message = new PaymentEvent(
        "evt-123",
        accountId,
        1500m);

    // Act
    var task1 = ProcessInNewScopeAsync(message);
    var task2 = ProcessInNewScopeAsync(message);

    await Task.WhenAll(task1, task2);

    // Assert
    var account = await GetAccountAsync(accountId);

    Assert.Equal(1500m, account.Balance);

    Assert.Equal(
        1,
        await CountProcessedMessagesAsync("evt-123"));
}
```

**Importante:** esse teste pressupõe que `ProcessInNewScopeAsync` já implementa corretamente o tratamento de duplicidade concorrente.

Com a implementação simplificada da seção anterior, uma das tarefas pode lançar uma exceção de chave duplicada.

Esse resultado revela justamente o comportamento que precisamos corrigir.

### Um detalhe importante sobre esse teste

`Task.WhenAll` inicia operações concorrentes, mas não garante que elas alcancem a consulta de idempotência no mesmo instante.

Portanto, o teste pode passar repetidamente sem exercitar a condição de corrida desejada.

Para um teste determinístico, podemos introduzir um ponto de sincronização controlado:

```text
Worker A ──► Verifica EventId
                         │
                         ▼
                       Espera
                         ▲
                         │
Worker B ──► Verifica EventId

Ambos verificaram ausência
             │
             ▼
Liberar simultaneamente
             │
             ▼
Tentar persistir
```

Em testes, podemos implementar essa barreira com `TaskCompletionSource` ou outra primitiva de sincronização.

O importante é que a sincronização esteja em uma abstração de teste, não incorporada permanentemente às regras de domínio.

**Esse é um avanço relevante:** não basta executar testes concorrentes; precisamos garantir que o teste realmente exercite o interleaving que queremos validar.

---

# 7. Terceiro teste: falha entre persistência e publicação

Agora vamos testar a Transactional Outbox.

A regra é:

> Se o contrato for aprovado, o evento correspondente precisa existir na Outbox, mesmo que o SQS esteja indisponível.

O fluxo esperado é:

```text
ApproveContract
      │
      ▼
BEGIN TRANSACTION
      │
      ├── UPDATE Contracts
      │
      └── INSERT OutboxMessages
      │
      ▼
COMMIT
      │
      ▼
Publisher tenta enviar
      │
      ▼
SQS indisponível
      │
      ▼
Evento permanece pendente
```

Um teste de integração pode seguir esta estrutura:

```csharp
[Fact]
public async Task Should_Keep_Outbox_Message_When_Publish_Fails()
{
    // Arrange
    var contractId = Guid.NewGuid();

    await SeedPendingContractAsync(contractId);

    await ApproveContractAsync(contractId);

    var publisher = CreatePublisherWithFailingTransport();

    // Act
    await Assert.ThrowsAsync<SimulatedTransportException>(
        () => publisher.PublishPendingAsync(
            CancellationToken.None));

    // Assert
    var contract = await GetContractAsync(contractId);

    var outbox = await GetOutboxMessageAsync(contractId);

    Assert.Equal(
        ContractStatus.Approved,
        contract.Status);

    Assert.NotNull(outbox);

    Assert.Null(outbox.PublishedAtUtc);
}
```

O transporte com falha é um *test double* intencional. O banco, porém, continua sendo MySQL real.

Esse teste verifica que uma falha de publicação não apaga a intenção de publicar.

### E se o publisher conseguir enviar, mas falhar ao confirmar?

Temos outro cenário:

```text
Publicar SQS                ✓
Atualizar Outbox            ✗
```

O evento será reenviado.

Portanto, precisamos de outro teste:

```text
Given:
  Evento já publicado,
  mas Outbox ainda pendente.

When:
  Publisher executa novamente.

Then:
  Pode haver nova publicação,
  mas consumidor não deve repetir
  os efeitos financeiros.
```

Esse teste exige uma combinação entre teste de publicação e teste de idempotência.

Não é suficiente testar somente o publisher.

---

# 8. Pergunta de decisão arquitetural — Nível Sênior

Você está revisando um Pull Request.

O desenvolvedor criou 150 testes unitários usando:

```csharp
UseInMemoryDatabase("PaymentsTest");
```

Todos passam.

O código utiliza:

- Transações do EF Core.
- Índices únicos.
- Controle de concorrência otimista.
- Consultas LINQ com agregações.
- Atualizações simultâneas.

O desenvolvedor afirma:

> "Temos 100% de cobertura, portanto a implementação está pronta para produção."

Qual seria sua decisão?

**A.** Aprovar, pois 100% de cobertura demonstra correção.

**B.** Substituir todos os testes unitários por testes de integração.

**C.** Manter os testes unitários úteis e adicionar testes de integração contra MySQL para validar as propriedades que dependem do banco real.

**D.** Executar testes manuais diretamente no banco de produção.

## Solução comentada

A alternativa **C** é a mais adequada.

Cobertura de código mede quais partes do código foram exercitadas. Não demonstra, por si só, que todas as invariantes foram verificadas.

Por exemplo:

```csharp
if (alreadyProcessed)
{
    return;
}
```

Você pode ter cobertura de 100% dessa condição e ainda possuir uma race condition entre a verificação e a inserção.

Além disso, o provider InMemory não reproduz fielmente transações, restrições relacionais e comportamento do MySQL.

A estratégia mais sólida é combinar:

| Tipo de teste | Propriedade validada |
|---|---|
| Unitário | Regras de domínio |
| Integração | Persistência e transações reais |
| Concorrência | Interleavings e conflitos |
| Falhas injetadas | Recuperação após falhas |
| End-to-end | Fluxo entre serviços |

A documentação oficial detalha as limitações dos providers substitutos: Estratégias de testes com EF Core.

---

# 9. Desafio avançado: teste de concorrência otimista

Considere a entidade:

```csharp
public sealed class Contract
{
    public Guid Id { get; set; }

    public ContractStatus Status { get; set; }

    public long Version { get; set; }
}
```

Configuração:

```csharp
modelBuilder.Entity<Contract>()
    .Property(x => x.Version)
    .IsConcurrencyToken();
```

Lembre-se de que, nesse modelo, a aplicação precisa incrementar `Version` ao atualizar a entidade.

Agora imagine:

```text
Contrato:
Status = Pending
Version = 10
```

Dois workers carregam o mesmo contrato:

```text
Worker A                    Worker B
   │                           │
   ▼                           ▼
Version 10                  Version 10
   │                           │
   ▼                           ▼
Approve()                   Cancel()
   │                           │
   ▼                           ▼
Version 11                  Version 11
```

O Worker A persiste primeiro.

O Worker B tenta persistir em seguida.

O comportamento esperado é:

```text
Worker A
   │
   ▼
UPDATE ... WHERE Version = 10
   │
   ▼
1 linha atualizada
   │
   ▼
COMMIT ✓


Worker B
   │
   ▼
UPDATE ... WHERE Version = 10
   │
   ▼
0 linhas atualizadas
   │
   ▼
DbUpdateConcurrencyException
```

### Seu desafio

Escreva um teste de integração que demonstre esse comportamento.

O teste deve utilizar:

1. Dois `DbContext` independentes.
2. O mesmo registro carregado por ambos antes da primeira atualização.
3. Uma atualização bem-sucedida no primeiro contexto.
4. Uma tentativa de atualização no segundo contexto.
5. Uma asserção de `DbUpdateConcurrencyException`.
6. Uma consulta final com um terceiro contexto para verificar o estado persistido.

**Critério de sucesso:** o segundo processamento não pode sobrescrever silenciosamente a alteração do primeiro.

### Dificuldade adicional

Imagine que o Worker B receba uma exceção de concorrência.

Ele deveria simplesmente executar um retry?

Não necessariamente.

Um retry automático pode ser inadequado se a operação de negócio deixou de ser válida.

Por exemplo, cancelar um contrato que já foi aprovado pode violar uma invariante de domínio.

O tratamento correto exige:

```text
Concurrency Exception
         │
         ▼
Recarregar estado
         │
         ▼
Reavaliar regra de negócio
         │
         ├── Operação ainda válida
         │          │
         │          ▼
         │      Tentar novamente
         │
         └── Operação inválida
                    │
                    ▼
             Rejeitar conflito
```

É nesse ponto que testes de concorrência se conectam diretamente ao Domain-Driven Design.

---

## 10. Checklist técnico para produção

Antes de considerar um processamento financeiro confiável, verifique:

| Garantia | Como demonstrar |
|---|---|
| Persistência atômica | Teste de rollback real |
| Idempotência | Mesmo evento entregue múltiplas vezes |
| Concorrência | Duas instâncias processando simultaneamente |
| Recuperação | Falha após commit e antes do ACK |
| Consistência | Outbox persistida junto ao estado |
| Isolamento | Contextos e transações independentes |
| Integridade | Restrições e índices reais |
| Segurança operacional | Nenhum teste destrutivo contra produção |

## Principal aprendizado

A diferença entre um teste que simplesmente passa e um teste que realmente fornece confiança está na **propriedade do sistema que ele consegue demonstrar**.

No nível Sênior, o objetivo não é maximizar a quantidade de testes, mas construir uma estratégia capaz de responder a perguntas como:

**O que acontece se duas instâncias executarem a mesma operação ao mesmo tempo?**

**O que acontece se a aplicação encerrar exatamente depois de confirmar uma transação?**

**O que acontece se uma mensagem for entregue novamente?**

**Como demonstramos que nenhuma dessas situações produz inconsistência financeira?**

**Próxima progressão:** arquitetura hexagonal e testes de contrato. Vamos analisar como separar regras de negócio, portas de entrada/saída e adaptadores sem criar abstrações desnecessárias, e como evoluir implementações de infraestrutura preservando os contratos da aplicação.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../dados-e-consistencia/06-transacoes-consistencia-e-transactional-outbox.md) · [Próxima](../arquitetura-e-ddd/08-arquitetura-hexagonal-ports-adapters-e-testes-de-contrato.md)
