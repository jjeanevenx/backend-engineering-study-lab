# Treino .NET/C# — Sessão 8: Arquitetura Hexagonal, Ports & Adapters e Testes de Contrato

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../testes-e-qualidade/07-testes-de-integracao-concorrencia-e-falhas-distribuidas.md) · [Próxima](../seguranca/09-seguranca-avancada-em-asp-net-core-jwt-oauth-2-0-e-autorizacao.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Nível:** Pleno avançado → Sênior  
**Duração:** 20–25 minutos  
**Tecnologias:** .NET 8+, C#, EF Core, xUnit, AWS SQS e Aurora MySQL  
**Objetivo:** projetar aplicações que possam evoluir tecnologicamente sem comprometer as regras de negócio, a testabilidade e a consistência.

**Competência de Sênior:** saber onde criar abstrações, quando evitá-las e como garantir que diferentes implementações respeitem o mesmo contrato.

---

## 1. Cenário: evolução de um serviço financeiro

Imagine um sistema de aprovação de contratos que utiliza:

```text
ASP.NET Core
     │
     ▼
ContractService
     │
     ├── Aurora MySQL
     │
     └── AWS SQS
```

Inicialmente, um desenvolvedor implementa:

```csharp
public sealed class ContractService
{
    private readonly AppDbContext _db;
    private readonly IAmazonSQS _sqs;

    public ContractService(
        AppDbContext db,
        IAmazonSQS sqs)
    {
        _db = db;
        _sqs = sqs;
    }

    public async Task ApproveAsync(
        Guid contractId,
        CancellationToken ct)
    {
        var contract = await _db.Contracts
            .SingleAsync(x => x.Id == contractId, ct);

        contract.Status = "Approved";

        await _db.SaveChangesAsync(ct);

        await _sqs.SendMessageAsync(
            new SendMessageRequest
            {
                QueueUrl = "...",
                MessageBody = contractId.ToString()
            },
            ct);
    }
}
```

O código funciona, mas apresenta três problemas:

1. A aplicação conhece diretamente EF Core e AWS SQS.
2. A regra de aprovação está misturada com detalhes de infraestrutura.
3. Existe o problema de *dual write* estudado anteriormente.

Agora imagine que a empresa precise substituir Aurora por PostgreSQL ou introduzir Kafka.

Quanto da aplicação precisaria mudar?

A resposta depende das fronteiras arquiteturais que definimos.

---

# 2. O princípio central da arquitetura hexagonal

A arquitetura hexagonal, também conhecida como **Ports and Adapters**, procura isolar as regras de negócio dos mecanismos utilizados para executar e persistir operações.

Uma representação simplificada:

```text
                  DRIVING ADAPTERS
               ┌────────────────────┐
               │                    │
               │ ASP.NET Core API   │
               │ BackgroundService  │
               │                    │
               └─────────┬──────────┘
                         │
                         ▼
               ┌────────────────────┐
               │  APPLICATION       │
               │                    │
               │ Use Cases          │
               │ Input Ports        │
               │ Output Ports       │
               └─────────┬──────────┘
                         │
                         ▼
               ┌────────────────────┐
               │ DOMAIN             │
               │                    │
               │ Entities           │
               │ Value Objects      │
               │ Business Rules     │
               └────────────────────┘

               DRIVEN ADAPTERS
               ┌────────────────────┐
               │ EF Core            │
               │ Aurora MySQL       │
               │ AWS SQS            │
               └────────────────────┘
```

A representação mostra os componentes, mas a regra mais importante está na **direção das dependências de código**.

O domínio não deve depender da API, do EF Core ou do SDK da AWS.

A infraestrutura pode depender das abstrações definidas no núcleo da aplicação.

### Driving adapters

São componentes que iniciam interações com a aplicação.

Exemplos:

- Controllers e Minimal APIs.
- Consumers SQS.
- BackgroundServices.
- Handlers de mensagens.
- Comandos CLI.

### Driven adapters

São componentes utilizados pela aplicação para interagir com recursos externos.

Exemplos:

- Repositórios EF Core.
- Clientes HTTP.
- Publishers SQS.
- Armazenamento S3.
- Sistemas de cache.

**Uma distinção importante:** um `BackgroundService` é normalmente um adaptador de entrada, mesmo quando sua implementação está hospedada em um projeto de infraestrutura.

O papel arquitetural de um componente é determinado por sua responsabilidade, não pelo nome da pasta.

---

# 3. Estruturando a solução .NET

Considere esta estrutura:

```text
src/
│
├── Core/
│   ├── Contracts.Domain/
│   │   ├── Entities/
│   │   ├── ValueObjects/
│   │   ├── Events/
│   │   └── Exceptions/
│   │
│   └── Contracts.Application/
│       ├── UseCases/
│       ├── Ports/
│       │   ├── Inbound/
│       │   └── Outbound/
│       └── DTOs/
│
├── Driving/
│   ├── Contracts.Api/
│   └── Contracts.Worker/
│
└── Driven/
    ├── Contracts.Adapters.Persistence/
    └── Contracts.Adapters.Messaging/
```

As referências entre projetos podem ser:

```text
Contracts.Domain
       ▲
       │
Contracts.Application
       ▲
       │
       ├─────────────────────┐
       │                     │
Contracts.Api         Contracts.Worker


Contracts.Application
       ▲
       │
       ├── Persistence Adapter
       │
       └── Messaging Adapter
```

Os projetos executáveis (`Api` e `Worker`) atuam como *composition roots*: referenciam os adaptadores concretos necessários para configurar a injeção de dependência.

Isso não significa que a camada Application precise conhecer as implementações concretas.

---

# 4. Implementação: domínio independente

Começamos pela entidade:

```csharp
public sealed class Contract
{
    public Guid Id { get; private set; }

    public ContractStatus Status { get; private set; }

    public long Version { get; private set; }

    public void Approve()
    {
        if (Status != ContractStatus.Pending)
        {
            throw new DomainException(
                "Only pending contracts can be approved.");
        }

        Status = ContractStatus.Approved;
        Version++;
    }
}
```

Observe que não existem referências a:

```csharp
DbContext
IAmazonSQS
HttpClient
IConfiguration
```

O domínio não precisa conhecer esses componentes.

A regra é:

> Um contrato somente pode ser aprovado quando estiver pendente.

Essa invariante pertence ao domínio, independentemente de quem solicita a aprovação.

---

# 5. Definindo as portas da aplicação

Uma porta representa um contrato de interação.

Vamos definir uma porta de saída para persistência:

```csharp
public interface IContractRepository
{
    Task<Contract?> GetByIdAsync(
        Guid contractId,
        CancellationToken ct);
}
```

Agora uma abstração para persistir atomicamente o contrato e o evento da Outbox:

```csharp
public interface IContractApprovalUnitOfWork
{
    Task<Contract?> GetContractAsync(
        Guid contractId,
        CancellationToken ct);

    void AddOutboxMessage(OutboxMessage message);

    Task CommitAsync(CancellationToken ct);
}
```

Neste exemplo, `OutboxMessage` é um modelo independente de infraestrutura, definido na Application, e não uma entidade EF Core exposta pelo adaptador.

A implementação concreta dessa unidade de trabalho deverá garantir que as alterações do contrato e da Outbox sejam persistidas na mesma transação.

### Caso de uso

```csharp
public sealed class ApproveContractUseCase
{
    private readonly IContractApprovalUnitOfWork _unitOfWork;

    public ApproveContractUseCase(
        IContractApprovalUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }

    public async Task ExecuteAsync(
        Guid contractId,
        CancellationToken ct)
    {
        var contract =
            await _unitOfWork.GetContractAsync(
                contractId, ct);

        if (contract is null)
        {
            throw new ContractNotFoundException(contractId);
        }

        contract.Approve();

        var integrationEvent = new ContractApprovedEvent(
            EventId: Guid.NewGuid(),
            ContractId: contract.Id);

        _unitOfWork.AddOutboxMessage(
            OutboxMessage.From(integrationEvent));

        await _unitOfWork.CommitAsync(ct);
    }
}
```

Agora a Application conhece:

```text
Contract
IContractApprovalUnitOfWork
ContractApprovedEvent
```

Mas não conhece:

```text
Aurora
EF Core
SQS
AWS SDK
```

A implementação pressupõe que a unidade de trabalho acompanha o contrato carregado e persiste suas alterações no `CommitAsync`.

Em produção, também precisamos de controle de concorrência e de uma chave estável de idempotência para solicitações repetidas. Gerar um novo `EventId` a cada execução, como no exemplo didático, não resolve sozinho o reenvio da mesma solicitação.

---

# 6. Criando o adaptador EF Core

O adaptador implementa a porta definida pela aplicação:

```csharp
public sealed class EfContractApprovalUnitOfWork
    : IContractApprovalUnitOfWork
{
    private readonly AppDbContext _db;

    public EfContractApprovalUnitOfWork(AppDbContext db)
    {
        _db = db;
    }

    public Task<Contract?> GetContractAsync(
        Guid contractId,
        CancellationToken ct)
    {
        return _db.Contracts
            .SingleOrDefaultAsync(
                x => x.Id == contractId,
                ct);
    }

    public void AddOutboxMessage(OutboxMessage message)
    {
        _db.OutboxMessages.Add(
            OutboxEntity.From(message));
    }

    public async Task CommitAsync(CancellationToken ct)
    {
        await _db.SaveChangesAsync(ct);
    }
}
```

Aqui assumimos que `AppDbContext` possui os mapeamentos necessários e que `OutboxEntity.From` converte o modelo da aplicação para o modelo persistido.

O `SaveChangesAsync` executa as alterações em uma transação, quando suportado pelo provider relacional.

Para a concorrência otimista funcionar, o adaptador também precisa mapear corretamente a versão original do contrato.

### Registro no container

```csharp
services.AddDbContext<AppDbContext>(options =>
{
    options.UseMySql(
        connectionString,
        ServerVersion.AutoDetect(connectionString));
});

services.AddScoped<
    IContractApprovalUnitOfWork,
    EfContractApprovalUnitOfWork>();

services.AddScoped<ApproveContractUseCase>();
```

Se amanhã mudarmos para PostgreSQL, podemos criar:

```csharp
PostgresContractApprovalUnitOfWork
```

A Application não precisa mudar, desde que o novo adaptador preserve o comportamento contratado.

**Mas atenção:** arquitetura hexagonal não significa que trocar bancos seja automaticamente simples.

Consultas específicas, índices, isolamento transacional, locking, migrations e diferenças entre providers continuam exigindo trabalho técnico.

A arquitetura reduz o acoplamento; não elimina diferenças semânticas entre tecnologias.

---

# 7. O ponto avançado: testes de contrato

Agora chegamos ao conceito principal da sessão.

Imagine duas implementações:

```text
IContractApprovalUnitOfWork
              │
       ┌──────┴──────┐
       │             │
       ▼             ▼
  Aurora Adapter   PostgreSQL Adapter
```

Ambas compilam porque implementam a mesma interface.

Mas isso garante que se comportem da mesma forma?

**Não.**

Uma interface garante compatibilidade estrutural, não equivalência comportamental.

Por exemplo, uma implementação pode:

- Persistir corretamente a aprovação.
- Registrar a Outbox.
- Respeitar transações.
- Detectar conflitos de concorrência.

Outra pode persistir o contrato, mas falhar ao registrar a Outbox.

Ambas podem implementar a mesma interface C#.

### Testes de contrato comportamental

Podemos criar uma suíte de testes que toda implementação de persistência precisa satisfazer.

Exemplo conceitual:

```csharp
public abstract class ContractApprovalStoreTests
{
    protected abstract Task<IContractTestContext>
        CreateContextAsync();

    [Fact]
    public async Task Approval_Should_Persist_Contract_And_Outbox()
    {
        await using var context = await CreateContextAsync();

        var contractId = Guid.NewGuid();

        await context.SeedPendingContractAsync(contractId);

        await context.ApproveAsync(contractId);

        var contract =
            await context.GetContractAsync(contractId);

        var events =
            await context.GetOutboxEventsAsync(contractId);

        Assert.Equal(
            ContractStatus.Approved,
            contract.Status);

        Assert.Single(events);
    }
}
```

`IContractTestContext` é uma abstração do ambiente de testes, responsável por criar dados, executar a operação e consultar o resultado.

Agora criamos uma implementação concreta da suíte:

```csharp
public sealed class MySqlContractApprovalTests
    : ContractApprovalStoreTests
{
    protected override Task<IContractTestContext>
        CreateContextAsync()
    {
        return MySqlTestContext.CreateAsync();
    }
}
```

O mesmo contrato de testes pode ser executado contra outro adaptador:

```csharp
public sealed class PostgreSqlContractApprovalTests
    : ContractApprovalStoreTests
{
    protected override Task<IContractTestContext>
        CreateContextAsync()
    {
        return PostgreSqlTestContext.CreateAsync();
    }
}
```

Esses testes precisam executar contra os bancos reais de teste, por exemplo, utilizando Testcontainers.

**Resultado:** não estamos verificando apenas se as classes implementam a interface. Estamos verificando se preservam as mesmas garantias.

Esse tipo de teste é diferente de um teste de contrato entre APIs ou mensagens, que valida a compatibilidade entre produtores e consumidores de uma integração.

---

# 8. Exercício de decisão arquitetural

Você está revisando um projeto que utiliza arquitetura hexagonal.

Um desenvolvedor criou:

```csharp
public interface IContractRepository
{
    IQueryable<Contract> GetContracts();
}
```

A implementação utiliza EF Core:

```csharp
public IQueryable<Contract> GetContracts()
{
    return _db.Contracts;
}
```

Na Application:

```csharp
var contracts = repository
    .GetContracts()
    .Include(x => x.Payments)
    .Where(x => x.Status == ContractStatus.Approved)
    .ToListAsync(ct);
```

O desenvolvedor argumenta:

> "A Application depende apenas de uma interface. Portanto, estamos seguindo a arquitetura hexagonal."

### Qual é o problema?

Analise antes de consultar a solução.

---

## 9. Solução comentada

A interface existe, mas a abstração não isolou adequadamente o mecanismo de persistência.

O retorno:

```csharp
IQueryable<Contract>
```

permite que a Application construa consultas cuja execução depende do provider.

Além disso:

```csharp
.Include(...)
.ToListAsync(...)
```

são operações associadas ao EF Core.

Consequentemente, a Application continua acoplada a comportamentos específicos da infraestrutura.

### Uma alternativa

Podemos definir uma operação orientada à necessidade do caso de uso:

```csharp
public interface IContractQueryService
{
    Task<IReadOnlyList<ApprovedContractDto>>
        GetApprovedContractsAsync(
            CancellationToken ct);
}
```

A implementação EF Core:

```csharp
public sealed class EfContractQueryService(
    AppDbContext db) : IContractQueryService
{
    public async Task<IReadOnlyList<ApprovedContractDto>>
        GetApprovedContractsAsync(CancellationToken ct)
    {
        return await db.Contracts
            .AsNoTracking()
            .Where(x =>
                x.Status == ContractStatus.Approved)
            .Select(x => new ApprovedContractDto(
                x.Id,
                x.Number))
            .ToListAsync(ct);
    }
}
```

Agora a Application recebe os dados necessários sem conhecer a forma como a consulta foi construída.

Isso não significa que retornar `IQueryable<T>` seja sempre errado em qualquer software.

A decisão depende das fronteiras arquiteturais desejadas.

Porém, quando o objetivo é manter a Application independente de EF Core, expor `IQueryable` costuma enfraquecer essa separação.

---

# 10. Questão de nível Sênior: abstrações excessivas

Agora considere:

```text
ContractController
       │
       ▼
IContractService
       │
       ▼
ContractService
       │
       ▼
IContractManager
       │
       ▼
ContractManager
       │
       ▼
IContractRepository
       │
       ▼
ContractRepository
       │
       ▼
DbContext
```

Cada classe apenas repassa a chamada para a próxima.

Exemplo:

```csharp
public Task<Contract> GetAsync(Guid id)
{
    return _manager.GetAsync(id);
}
```

E:

```csharp
public Task<Contract> GetAsync(Guid id)
{
    return _repository.GetAsync(id);
}
```

**Pergunta:** essa arquitetura é mais flexível porque possui muitas interfaces?

Não necessariamente.

Interfaces adicionais podem aumentar a complexidade sem oferecer isolamento útil.

Uma abstração deve representar uma fronteira significativa, como:

- Uma capacidade exigida por um caso de uso.
- Uma dependência externa.
- Um comportamento com diferentes implementações relevantes.
- Uma política que precisa ser substituída ou testada independentemente.

Não precisamos criar uma interface para cada classe apenas porque estamos utilizando arquitetura hexagonal.

### Comparação

| Aspecto | Abstração útil | Abstração excessiva |
|---|---|---|
| Responsabilidade | Representa uma capacidade | Apenas repassa chamadas |
| Testabilidade | Isola comportamento relevante | Aumenta quantidade de mocks |
| Manutenção | Reduz acoplamento | Aumenta navegação |
| Evolução | Protege fronteiras | Multiplica componentes |
| Complexidade | Justificada | Sem benefício claro |

Um engenheiro Sênior precisa equilibrar desacoplamento e simplicidade.

---

# 11. Desafio prático: dois adaptadores de entrada

Imagine o seguinte requisito:

> Um contrato pode ser aprovado tanto por uma requisição HTTP quanto por uma mensagem recebida do SQS.

Você possui:

```text
ASP.NET Core API
        │
        ▼
ApproveContractUseCase
        │
        ▼
Aurora MySQL
```

Agora precisa adicionar um Worker.

### Arquitetura proposta

```text
          ASP.NET Core API
                 │
                 ▼
          HTTP Adapter
                 │
                 │
                 ▼
        ApproveContractUseCase
                 ▲
                 │
                 │
           SQS Adapter
                 ▲
                 │
           BackgroundService
                 ▲
                 │
                SQS
```

O caso de uso permanece compartilhado.

O que muda são os adaptadores de entrada.

### Seu desafio

Defina como cada adaptador deve lidar com os seguintes cenários:

| Situação | HTTP Adapter | SQS Adapter |
|---|---|---|
| Contrato inexistente | ? | ? |
| Contrato já aprovado | ? | ? |
| Banco indisponível | ? | ? |
| Erro de validação | ? | ? |
| Conflito de concorrência | ? | ? |

### Solução de referência

| Situação | HTTP | SQS |
|---|---|---|
| Contrato inexistente | 404 | Classificar como falha permanente ou encaminhar para tratamento |
| Já aprovado | 409 ou sucesso idempotente, conforme contrato | Confirmar sem repetir efeitos, se a operação já foi concluída |
| Banco indisponível | 503 | Falhar processamento para permitir nova tentativa |
| Validação inválida | 400 | Registrar e tratar como mensagem inválida |
| Conflito de concorrência | 409 ou retry controlado após reavaliar estado | Recarregar estado e reavaliar regra |

Observe que a mesma regra de negócio pode produzir comportamentos de transporte diferentes.

A Application deve comunicar resultados e falhas semanticamente significativos.

Os adaptadores decidem como representá-los:

```text
Domain/Application
        │
        ▼
ContractNotFound
        │
        ├── HTTP → 404
        │
        └── SQS  → política de falha permanente
```

Isso preserva a independência entre negócio e protocolo.

Também evita um antipadrão comum:

```csharp
throw new HttpResponseException(404);
```

dentro do domínio.

O domínio não deveria conhecer códigos HTTP.

---

## 12. Desafio de aprofundamento

Implemente um pequeno projeto contendo:

```text
Contracts.Domain
Contracts.Application
Contracts.Api
Contracts.Worker
Contracts.Adapters.Persistence
Contracts.Tests
```

**Critérios de aceitação:**

1. O domínio não referencia EF Core, ASP.NET Core ou AWS SDK.
2. A Application possui um único caso de uso de aprovação.
3. API e Worker conseguem executar o mesmo caso de uso.
4. O adaptador de persistência grava contrato e Outbox atomicamente.
5. O caso de uso pode ser testado sem banco real.
6. O adaptador EF Core possui testes de integração com MySQL.
7. Uma mensagem duplicada não pode produzir efeitos financeiros duplicados.
8. Um conflito de concorrência não pode sobrescrever silenciosamente o estado persistido.

**Desafio adicional:** identifique quais garantias podem ser verificadas por testes unitários e quais exigem testes de integração.

---

## Principal aprendizado

Arquitetura hexagonal não significa simplesmente organizar o código em projetos chamados `Domain`, `Application` e `Infrastructure`.

O valor está em definir fronteiras que protejam as regras de negócio e permitam evoluir os mecanismos externos com segurança.

**No nível Pleno**, espera-se que você consiga implementar corretamente os padrões e respeitar as dependências.

**No nível Sênior**, espera-se também que consiga justificar as abstrações, identificar acoplamentos ocultos, definir contratos comportamentais e avaliar os custos de manutenção das decisões arquiteturais.

### Próxima sessão — Segurança avançada em ASP.NET Core

Vamos avançar para **autenticação, autorização e segurança entre serviços**, utilizando JWT, OAuth 2.0, políticas de autorização e validação de tokens.

O cenário será uma API financeira em EKS com autenticação via Keycloak, na qual diferentes serviços possuem permissões específicas para consultar, aprovar e cancelar contratos.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../testes-e-qualidade/07-testes-de-integracao-concorrencia-e-falhas-distribuidas.md) · [Próxima](../seguranca/09-seguranca-avancada-em-asp-net-core-jwt-oauth-2-0-e-autorizacao.md)
