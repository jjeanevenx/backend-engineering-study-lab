# Treino .NET/C# — Sessão 27: DDD avançado, invariantes e Aggregate Design

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../dados-e-consistencia/26-consistencia-distribuida-outbox-inbox-e-saga.md) · [Próxima](../dados-e-consistencia/28-ef-core-avancado-e-performance-de-acesso-a-dados.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

24/12/2026  35–45 minutos  Avançado — Sênior

**Stack:** C#, .NET 8+, EF Core, Aurora MySQL, AWS SQS e xUnit.

**Objetivo:** modelar domínios complexos, identificar fronteiras transacionais e garantir que regras críticas de negócio sejam preservadas mesmo diante de concorrência e processamento distribuído.

Na sessão anterior, estudamos Outbox, Inbox e Saga. Hoje vamos aprofundar uma questão anterior à escolha desses padrões: como determinar quais operações precisam ser atomicamente consistentes?

**Pergunta central:** se uma aplicação utiliza Clean Architecture, Repository Pattern e Dependency Injection, mas permite que suas entidades assumam estados inválidos, ela realmente possui uma boa arquitetura de domínio?

---

## 1. Fundamentos de DDD estratégico e tático

Domain-Driven Design (DDD) não é simplesmente uma maneira de organizar pastas, projetos ou classes. É uma abordagem de desenvolvimento orientada à complexidade do negócio.

**DDD estratégico — macroarquitetura**

Define as fronteiras, responsabilidades e relações entre diferentes modelos de negócio.

**DDD tático — implementação do domínio**

Define como representar comportamentos, regras e invariantes dentro de um contexto.

| Conceito | Responsabilidade |
|--------|--------|
| Entity | Representar um objeto com identidade e ciclo de vida |
| Value Object | Representar um conceito definido pelos seus valores |
| Aggregate | Delimitar uma fronteira de consistência |
| Aggregate Root | Controlar o acesso e as alterações do agregado |
| Domain Service | Encapsular comportamento de domínio que não pertence naturalmente a uma entidade |
| Application Service | Coordenar a execução de um caso de uso |
| Domain Event | Representar um fato relevante ocorrido no domínio |
| Repository | Abstrair a recuperação e persistência de agregados |

## 2. Cenário: reconciliação financeira de contratos

Imagine uma plataforma de empréstimos consignados que recebe movimentos financeiros mensalmente.

Cada contrato possui um saldo devedor e pode receber amortizações provenientes de repasses financeiros.

Saldo devedor inicial

# R$ 10.000

Movimentos diários

# 500 mil

Processamento

## Workers concorrentes

Consistência financeira

## Obrigatória

Para este exercício, considere que o negócio possui as seguintes invariantes:

- O saldo devedor nunca pode ser negativo.
- Uma amortização precisa possuir valor positivo.
- Um contrato liquidado não pode receber novas amortizações.
- Um movimento financeiro não pode produzir dois efeitos sobre o mesmo contrato.
- Quando o saldo atingir zero, o contrato deve assumir o estado liquidado.
- Toda amortização confirmada deve ser rastreável.

Essas regras devem ser preservadas independentemente de a operação ser iniciada por uma API, um Worker SQS, um processamento em lote ou uma ferramenta administrativa.

---

## 3. Anemic Domain Model versus Rich Domain Model

### Implementação anêmica

```csharp
public class Contract
{
    public long Id { get; set; }

    public decimal OutstandingBalance { get; set; }

    public ContractStatus Status { get; set; }
}
```

O comportamento fica concentrado em um serviço:

```csharp
public async Task AmortizeAsync(
    long contractId,
    decimal amount,
    CancellationToken ct)
{
    var contract = await repository
        .GetByIdAsync(contractId, ct);

    if (amount <= 0)
        throw new InvalidOperationException();

    if (contract.OutstandingBalance < amount)
        throw new InvalidOperationException();

    contract.OutstandingBalance -= amount;

    if (contract.OutstandingBalance == 0)
        contract.Status = ContractStatus.Settled;

    await repository.SaveAsync(contract, ct);
}
```

O problema é que outro componente pode executar:

```csharp
contract.OutstandingBalance = -5000m;

contract.Status = ContractStatus.Settled;
```

A própria entidade não protege suas regras.

### Comparação arquitetural

**Anemic Domain Model**

As regras ficam fora do objeto que representa o negócio.

**Rich Domain Model**

O próprio modelo controla suas transições e protege suas invariantes.

Um modelo anêmico pode ser suficiente para aplicações CRUD simples. O problema surge quando existe complexidade de negócio significativa e as regras começam a se espalhar por diferentes serviços.

---

## 4. Value Objects: eliminando Primitive Obsession

Considere esta assinatura:

```csharp
public void Amortize(decimal amount, string currency)
```

Ela permite representar valores monetários inválidos e exige que diferentes componentes repitam validações.

Podemos criar um Value Object:

```csharp
public sealed record Money
{
    public decimal Amount { get; }

    public string Currency { get; }

    public Money(decimal amount, string currency)
    {
        if (amount < 0)
            throw new ArgumentOutOfRangeException(
                nameof(amount));

        if (string.IsNullOrWhiteSpace(currency))
            throw new ArgumentException(
                "Currency is required.",
                nameof(currency));

        Amount = amount;
        Currency = currency.Trim().ToUpperInvariant();
    }

    public Money Subtract(Money other)
    {
        EnsureSameCurrency(other);

        if (other.Amount > Amount)
            throw new InvalidOperationException(
                "Insufficient amount.");

        return new Money(
            Amount - other.Amount,
            Currency);
    }

    private void EnsureSameCurrency(Money other)
    {
        if (Currency != other.Currency)
            throw new InvalidOperationException(
                "Currency mismatch.");
    }
}
```

Agora o comportamento monetário possui uma representação explícita no domínio.

```csharp
var balance = new Money(10000m, "BRL");

var payment = new Money(1500m, "BRL");

var remaining = balance.Subtract(payment);

// Money(8500, BRL)
```

### Entity versus Value Object

| Característica | Entity | Value Object |
|--------|--------|--------|
| Identidade própria | Sim | Não |
| Igualdade | Identidade | Valores |
| Ciclo de vida independente | Pode possuir | Normalmente não |
| Mutabilidade | Controlada | Preferencialmente imutável |
| Exemplo | Contract | Money |
| Exemplo | FinancialMovement | CompetencePeriod |

**Observação avançada:** utilizar `record` não torna automaticamente uma classe um Value Object válido. A semântica, a imutabilidade e a proteção das invariantes continuam sendo responsabilidades da implementação.

---

## 5. Aggregate e Aggregate Root

Um Aggregate é um conjunto de objetos de domínio tratados como uma unidade de consistência.

A Aggregate Root é a entidade responsável por controlar as alterações realizadas dentro dessa fronteira.

O tamanho de um Aggregate não deve ser determinado simplesmente pelos relacionamentos existentes no banco de dados.

**Aggregate não é sinônimo de grafo de entidades do EF Core.**

Uma relação `One-to-Many` no banco não significa necessariamente que todos os registros relacionados precisam pertencer ao mesmo Aggregate.

A pergunta correta é: quais objetos precisam permanecer consistentemente atualizados dentro da mesma fronteira transacional?

---

## 6. Implementação de um Rich Domain Model

```csharp
public enum ContractStatus
{
    Active,
    Settled,
    Cancelled
}
```

```csharp
public sealed class Contract
{
    public long Id { get; private set; }

    public Money OutstandingBalance
    {
        get;
        private set;
    } = null!;

    public ContractStatus Status { get; private set; }

    public long Version { get; private set; }

    private Contract() { }

    public Contract(long id, Money initialBalance)
    {
        if (initialBalance.Amount <= 0)
            throw new ArgumentException(
                "Invalid initial balance.");

        Id = id;
        OutstandingBalance = initialBalance;
        Status = ContractStatus.Active;
    }

    public void Amortize(Money amount)
    {
        if (Status != ContractStatus.Active)
            throw new InvalidOperationException(
                "Contract is not active.");

        if (amount.Amount <= 0)
            throw new ArgumentException(
                "Amortization must be positive.");

        OutstandingBalance =
            OutstandingBalance.Subtract(amount);

        if (OutstandingBalance.Amount == 0)
            Status = ContractStatus.Settled;

        Version++;
    }
}
```

O objeto passa a oferecer comportamentos de negócio em vez de setters públicos.

```csharp
contract.Amortize(new Money(1500m, "BRL"));
```

Isso é diferente de:

```csharp
contract.SetBalance(8500m);
```

O primeiro representa uma intenção de negócio. O segundo representa apenas uma alteração de estado.

A deduplicação de movimentos ainda precisa ser implementada na fronteira de persistência. Não seria correto afirmar que essa classe, isoladamente, protege todas as invariantes distribuídas.

### Simulador do Aggregate

Experimente executar amortizações válidas e inválidas.

Saldo devedor

Estado do contrato

% amortizado

Valor da amortização (R$)

[Executar Amortize()][Reiniciar contrato]

Simulação sequencial das invariantes locais do domínio, sem persistência ou concorrência distribuída.

---

## 7. Invariantes locais versus invariantes distribuídas

Esta distinção é fundamental para um engenheiro sênior.

| Invariante | Mecanismo de proteção |
|--------|--------|
| Amortização positiva | Value Object ou entidade |
| Contrato liquidado não recebe amortização | Aggregate Root |
| Saldo não pode ficar negativo | Aggregate + controle de concorrência |
| Movimento não pode ser aplicado duas vezes | Constraint de unicidade + transação |
| Evento precisa ser publicado após alteração | Transactional Outbox |
| Contabilização entre serviços independentes | Workflow, idempotência e reconciliação |

Nem todas as regras podem ser garantidas exclusivamente pelo código do domínio.

Algumas exigem garantias do banco de dados. Outras exigem coordenação distribuída.

Uma boa arquitetura combina esses mecanismos sem confundir suas responsabilidades.

---

## 8. O problema dos Aggregates gigantes

Imagine o seguinte modelo:

**Aggregate excessivamente grande**

Um empregador pode possuir milhares de contratos e movimentos. Carregar e alterar tudo como uma unidade tende a gerar contenção e consumo excessivo de recursos.

---

**Aggregates menores e independentes**

Contratos possuem fronteiras próprias. Relacionamentos entre agregados podem ser representados por identificadores.

Aggregates grandes podem causar maior consumo de memória, aumento do Change Tracker, transações mais longas, contenção de locks, conflitos de concorrência e menor capacidade de processamento paralelo.

### Impacto estimado na memória

Contratos por empregador

> Exercício manual: varie o valor de 100 a 10000 (passo 100).

Movimentos por contrato

> Exercício manual: varie o valor de 10 a 500 (passo 10).

Processamentos concorrentes

> Exercício manual: varie o valor de 1 a 50.

---

Objetos materializados por carregamento completo

Aggregate gigante

Um contrato e seus movimentos

Estimativa hipotética de 256 bytes por objeto. Não representa uma medição real do CLR e exclui Change Tracker, strings, buffers e demais overheads.

Aqui conectamos DDD com os estudos anteriores sobre CLR, managed heap, Garbage Collector e performance.

Uma decisão inadequada de modelagem pode se transformar em um problema de infraestrutura.

---

## 9. Concorrência: quando o domínio correto ainda produz resultados incorretos

Considere dois Workers processando amortizações simultaneamente sobre um contrato com saldo de R$ 10.000.

O Worker A recebe uma amortização de R$ 7.000. O Worker B recebe uma amortização de R$ 6.000.

Ambos carregam o mesmo saldo inicial.

Os dois Aggregates validaram corretamente suas regras em memória. Entretanto, ambos tomaram decisões com base em uma versão desatualizada do estado.

Esse problema é conhecido como **Lost Update**.

Encapsulamento não substitui controle de concorrência.

---

## 10. Estratégias de controle de concorrência

### Optimistic Concurrency

No EF Core:

```csharp
builder.Entity<Contract>()
    .Property(x => x.Version)
    .IsConcurrencyToken();
```

Quando o contrato é atualizado, o EF Core verifica a versão original.

```sql
UPDATE contracts
SET outstanding_balance = 3000,
    version = 6
WHERE id = 123
  AND version = 5;
```

A segunda operação, baseada na versão 5, não encontrará mais o registro naquela versão.

O EF Core poderá lançar `DbUpdateConcurrencyException`.

### Pessimistic Concurrency

Uma alternativa é adquirir um lock no registro antes de tomar a decisão.

```sql
START TRANSACTION;

SELECT outstanding_balance, version
FROM contracts
WHERE id = 123
FOR UPDATE;

-- Validar e aplicar a amortização.

COMMIT;
```

### Atomic Conditional Update

Para operações simples, também podemos avaliar uma atualização condicional diretamente no banco.

```sql
UPDATE contracts
SET status = CASE
        WHEN outstanding_balance = @amount
        THEN 'Settled'
        ELSE status
    END,
    outstanding_balance =
        outstanding_balance - @amount,
    version = version + 1
WHERE id = @contractId
  AND status = 'Active'
  AND outstanding_balance >= @amount
  AND @amount > 0;
```

Nesse caso, o número de linhas afetadas indica se a condição foi satisfeita.

| Estratégia | Vantagem | Limitação |
|--------|--------|--------|
| Optimistic | Menor contenção quando conflitos são raros | Exige reavaliação após conflito |
| Pessimistic | Serializa alterações concorrentes | Pode gerar espera e deadlocks |
| Conditional Update | Operação atômica e eficiente | Pode dificultar regras complexas de domínio |
| SQS FIFO por contrato | Reduz concorrência entre mensagens do mesmo grupo | Não protege contra outros caminhos de escrita |

### Laboratório de concorrência

Saldo inicial

**R$**

> Exercício manual: varie o valor de 1000 a 20000 (passo 1000).

Amortização A

**R$**

> Exercício manual: varie o valor de 500 a 15000 (passo 500).

Amortização B

**R$**

> Exercício manual: varie o valor de 500 a 15000 (passo 500).

Estratégia

Sem controle de concorrência

Optimistic Concurrency + reavaliação

Pessimistic Concurrency

Atomic Conditional Update

---

Worker A

Worker B

Total de amortizações aceitas

Saldo persistido

Modelo determinístico em que A é confirmado primeiro. No cenário otimista, B recarrega o estado e reavalia a operação quando necessário.

Em produção, uma atualização condicional que modifica o saldo também precisa estar corretamente integrada à persistência dos movimentos, à deduplicação e ao Outbox.

---

## 11. Domain Events versus Integration Events

Embora relacionados, esses eventos possuem responsabilidades diferentes.

**Contract.Amortize()**

Comportamento de domínio

**ContractAmortized**

Domain Event — fato interno

**Application Layer**

Transformação para contrato de integração

**Transactional Outbox**

Persistência atômica com o estado de negócio

**contract.amortized.v1**

Integration Event — SNS / SQS

```csharp
public sealed record ContractAmortized(
    long ContractId,
    Money Amount,
    Money RemainingBalance,
    long Version);
```

O Domain Event representa um fato relevante para o domínio.

O Integration Event representa um contrato de comunicação com outros contextos ou sistemas.

| Característica | Domain Event | Integration Event |
|--------|--------|--------|
| Escopo | Domínio ou Bounded Context | Integração entre contextos |
| Versionamento externo | Não necessariamente | Importante |
| Serialização | Opcional | Normalmente necessária |
| Publicação em broker | Não obrigatória | Frequente |
| Dependência do modelo interno | Pode existir | Deve ser controlada |

Evite publicar diretamente uma entidade de domínio inteira no SNS. Isso pode expor dados desnecessários e criar acoplamento entre o modelo interno e seus consumidores.

---

## 12. Specification Pattern

Considere que a elegibilidade para amortização dependa de diversas condições de negócio.

```csharp
public interface ISpecification<T>
{
    bool IsSatisfiedBy(T candidate);
}
```

```csharp
public sealed class ActiveContractSpecification
    : ISpecification<Contract>
{
    public bool IsSatisfiedBy(Contract contract)
    {
        return contract.Status ==
            ContractStatus.Active;
    }
}
```

Uma Specification pode encapsular uma regra de seleção ou elegibilidade reutilizável.

Entretanto, existem duas distinções importantes:

**Domain Specification:** avalia uma condição de negócio sobre um objeto.

**Query Specification:** representa critérios de consulta que podem ser traduzidos pelo EF Core para SQL, frequentemente utilizando `Expression<Func<T, bool>>`.

Não confunda as duas responsabilidades.

Uma Specification que valida elegibilidade também não substitui a proteção da invariante dentro do Aggregate Root. O estado pode mudar entre a avaliação e a execução da operação.

---

## 13. Domain Service versus Application Service

Imagine um processo de amortização que depende de uma política de distribuição financeira.

| Responsabilidade | Camada |
|--------|--------|
| Calcular distribuição entre juros e principal | Domain Service ou política de domínio |
| Validar a transição do contrato | Aggregate Root |
| Buscar o contrato no banco | Repository |
| Coordenar a execução do caso de uso | Application Service |
| Persistir alterações | Infrastructure |
| Publicar evento de integração | Infrastructure / Outbox Publisher |
| Autenticar e autorizar a solicitação | API / Application |

### Domain Service

```csharp
public sealed class AmortizationPolicy
{
    public decimal CalculatePrincipal(
        decimal payment,
        decimal accruedInterest)
    {
        return Math.Max(
            0m,
            payment - accruedInterest);
    }
}
```

Essa é uma política simplificada para fins didáticos, não uma regra real de contabilização de empréstimos.

O Domain Service representa comportamento de negócio. O Application Service coordena o fluxo necessário para executar esse comportamento.

---

## 14. Exercício de decisão arquitetural

Você precisa modelar um sistema com:

| Indicador | Valor hipotético |
|--------|--------|
| Empregadores | 100 mil |
| Contratos | 5 milhões |
| Movimentos por dia | 500 mil |
| Workers concorrentes | 30 |
| Banco de dados | Aurora MySQL |
| Mensageria | SQS |
| Framework | .NET + EF Core |

Um empregador pode possuir milhares de contratos. Cada contrato pode possuir centenas de movimentos financeiros.

**Qual estratégia de modelagem você defenderia em um design review?**

Criar Employer como Aggregate Root contendo todos os contratos e movimentos financeiros.

Criar entidades com setters públicos e centralizar todas as regras em um único FinancialService.

Criar Aggregates menores orientados às invariantes, proteger alterações concorrentes e coordenar a consistência entre fronteiras.

Transformar cada entidade em um microsserviço independente.

Utilizar SQS FIFO como único mecanismo de consistência financeira.

[Ver solução comentada]

### Solução arquitetural proposta

**SQS — movimentos financeiros**

**Reconciliation Worker**

Application Handler + DI Scope

Transação local — Aurora MySQL

**Contract Aggregate**

Invariantes + concurrency token

**Movement**

Unicidade do efeito

**Outbox**

Evento pendente

**Outbox Publisher → SNS**

**Accounting Context**

Contabilização

**Reporting Context**

Projeções de leitura

A proposta pressupõe que cada contrato possa ser amortizado independentemente. Caso exista uma invariante financeira envolvendo simultaneamente vários contratos, a fronteira transacional precisará ser reavaliada.

---

## 15. Testes de domínio com xUnit

Uma das vantagens do Rich Domain Model é a possibilidade de testar regras complexas sem depender de banco de dados, mensageria ou infraestrutura.

```csharp
public sealed class ContractTests
{
    [Fact]
    public void Amortize_ShouldReduceBalance()
    {
        var contract = new Contract(
            1,
            new Money(1000m, "BRL"));

        contract.Amortize(
            new Money(300m, "BRL"));

        Assert.Equal(
            700m,
            contract.OutstandingBalance.Amount);

        Assert.Equal(
            ContractStatus.Active,
            contract.Status);
    }

    [Fact]
    public void Amortize_ShouldSettleContract()
    {
        var contract = new Contract(
            1,
            new Money(1000m, "BRL"));

        contract.Amortize(
            new Money(1000m, "BRL"));

        Assert.Equal(
            ContractStatus.Settled,
            contract.Status);
    }

    [Fact]
    public void Amortize_ShouldRejectExcessAmount()
    {
        var contract = new Contract(
            1,
            new Money(1000m, "BRL"));

        Assert.Throws<InvalidOperationException>(
            () => contract.Amortize(
                new Money(1500m, "BRL")));

        Assert.Equal(
            1000m,
            contract.OutstandingBalance.Amount);
    }
}
```

Observe que o teste verifica também se o estado permanece válido após uma operação rejeitada.

### Estratégia de testes por responsabilidade

```svg


![Diagrama da sessão 27](../assets/session-27-1.svg)


```

Distribuição conceitual: regras de domínio podem ser amplamente testadas de forma isolada, enquanto garantias transacionais exigem testes de integração.

| Teste | Tipo |
|--------|--------|
| Amortização negativa | Unitário |
| Liquidação do contrato | Unitário |
| Moedas incompatíveis | Unitário |
| Transição de estado inválida | Unitário |
| Dois Workers alterando o mesmo contrato | Integração |
| Constraint de movimento duplicado | Integração |
| Atomicidade entre contrato e Outbox | Integração |
| Processamento completo via SQS | E2E |

---

## 16. Desafio avançado — Aggregate Design Lab

**Tempo adicional sugerido:** 30–45 minutos.

Implemente um Aggregate de contrato financeiro com proteção de invariantes, concorrência otimista e geração de eventos de domínio.

**Progresso do laboratório**

## %

de 10 etapas concluídas.

### Desafio de nível Sênior

Implemente duas versões do processamento:

| Versão | Estratégia |
|--------|--------|
| V1 | Aggregate com optimistic concurrency |
| V2 | Atomic Conditional Update com SQL |

Utilize BenchmarkDotNet para microbenchmarks isolados, quando aplicável, e testes de carga com MySQL real para comparar throughput, latência p95, conflitos, alocações de memória e consistência financeira.

O objetivo não é provar que DDD é sempre superior. É identificar quando a complexidade do domínio justifica determinado modelo e quando uma implementação mais simples é suficiente.

---

## 17. Avaliação de conhecimento

**DDD avançado**

/6

---

## 18. Treino de comunicação técnica

Durante uma reunião de arquitetura, outro engenheiro pergunta:

**Por que não modelamos o empregador como Aggregate Root de todos os seus contratos, considerando que eles pertencem ao mesmo empregador?**

Tente responder em até 30 segundos, explicando a decisão e seus trade-offs.

**Resposta de referência:**

> A relação entre empregador e contratos não determina automaticamente uma fronteira transacional. Precisamos identificar quais invariantes exigem consistência imediata. Se cada contrato puder ser amortizado independentemente, agregá-los sob uma única raiz aumentaria a contenção e reduziria a capacidade de processamento paralelo. Recomendo Aggregates menores, com controle de concorrência local e coordenação explícita quando existirem regras entre contratos.

## 19. Evolução de Pleno para Sênior

| Engenheiro Pleno | Engenheiro Sênior |
|--------|--------|
| Modela entidades | Modela comportamentos e invariantes |
| Implementa Repository Pattern | Identifica fronteiras de persistência |
| Utiliza Clean Architecture | Define responsabilidades conforme o domínio |
| Cria Value Objects | Elimina representações inválidas |
| Implementa validações | Identifica garantias locais e distribuídas |
| Configura EF Core | Avalia atomicidade e contenção |
| Aplica design patterns | Avalia necessidade, custo e trade-offs |
| Cria testes unitários | Valida invariantes sob concorrência e falhas |
| Implementa funcionalidades | Defende decisões arquiteturais |

## 20. Material complementar

| Material | Foco |
|--------|--------|
| [Microsoft — Domain Model Layer](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice) | DDD aplicado a .NET |
| [Microsoft — Value Objects](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/implement-value-objects) | Modelagem de conceitos de domínio |
| [Microsoft — Domain Events](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-events-design-implementation) | Eventos e consistência |
| [Microsoft — EF Core Concurrency](https://learn.microsoft.com/en-us/ef/core/saving/concurrency) | Controle de concorrência |
| [BenchmarkDotNet](https://benchmarkdotnet.org/) | Medições de performance |
| *Implementing Domain-Driven Design* — Vaughn Vernon | Aggregate Design e DDD estratégico |
| *Domain-Driven Design* — Eric Evans | Fundamentos de modelagem de domínio |

Os exemplos desta sessão são didáticos, não foram compilados ou executados, e os links não foram verificados em tempo real. Os cenários são fictícios e apresentados para fins de estudo.

---

## Próxima sessão — 29/12/2026

**EF Core avançado: performance, Change Tracker e otimização de acesso a dados.**

Vamos conectar a modelagem de domínio estudada hoje com os custos reais de persistência no .NET, abordando:

- Change Tracker e Identity Resolution.
- Tracking versus No Tracking.
- N+1 Query Problem.
- Cartesian Explosion.
- Split Queries versus Single Queries.
- Compiled Queries e DbContext Pooling.
- ExecuteUpdate e operações em lote.
- Índices, execution plans e otimização SQL.
- Diagnóstico de gargalos com OpenTelemetry.

**Principal aprendizado de hoje:** uma arquitetura de domínio madura não é aquela que possui mais design patterns, mas aquela que protege as invariantes de negócio nas fronteiras corretas, com o menor nível de complexidade necessário.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../dados-e-consistencia/26-consistencia-distribuida-outbox-inbox-e-saga.md) · [Próxima](../dados-e-consistencia/28-ef-core-avancado-e-performance-de-acesso-a-dados.md)
