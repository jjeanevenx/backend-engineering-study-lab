# Treino .NET/C# — Sessão 20: DDD avançado, Aggregates e fronteiras de consistência

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../testes-e-qualidade/19-testes-avancados-fault-injection-e-consistencia-em-sistemas-distribuidos.md) · [Próxima](../seguranca/21-seguranca-avancada-em-asp-net-core-e-microsservicos.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

Nível: Sênior · 25–30 minutos · .NET 8+ · DDD · Clean Architecture · EF Core · AWS

**Objetivo:** aprender a definir Aggregate Roots, proteger invariantes de negócio, estabelecer fronteiras transacionais e decidir quando utilizar consistência eventual e Saga Pattern.

Na sessão anterior, estudamos testes de concorrência, Fault Injection, Transactional Inbox e Outbox. Hoje vamos aprofundar a modelagem do domínio que sustenta essas garantias.

A questão central desta sessão é: **quais informações precisam permanecer consistentes imediatamente e quais podem se tornar consistentes posteriormente?**

---

## 1. Cenário: plataforma de empréstimos consignados

Uma plataforma financeira precisa gerenciar todo o ciclo de vida de um contrato de empréstimo consignado, incluindo parcelas, repasses, escrituração, reconciliação, liquidação e auditoria.

O desenvolvedor responsável propõe concentrar todas essas responsabilidades em uma única entidade.

```csharp
public class LoanContract
{
    public Guid Id { get; set; }

    public decimal OutstandingBalance { get; set; }

    public List<Installment> Installments { get; set; }

    public List<Payment> Payments { get; set; }

    public List<Transfer> Transfers { get; set; }

    public List<Reconciliation> Reconciliations { get; set; }

    public List<AuditEntry> AuditEntries { get; set; }
}
```

Com o crescimento da plataforma, surgem problemas de performance, contenção transacional, carregamento excessivo de entidades e conflitos entre operações independentes.

O erro arquitetural foi confundir **relacionamento entre entidades com fronteira de consistência**.

## 2. O que realmente é um Aggregate?

Um Aggregate é um conjunto de objetos de domínio tratado como uma unidade de consistência.

O Aggregate Root é a entidade responsável por controlar as alterações nesse conjunto e proteger suas invariantes.

#### Aggregate gigante versus agregados especializados

Exemplo de decomposição. As fronteiras definitivas dependem das invariantes identificadas no domínio.

Uma modelagem alternativa poderia separar as responsabilidades:

| Aggregate Root | Responsabilidade |
|--------|--------|
| `LoanContract` | Saldo devedor e situação contratual |
| `Installment` | Estado e regras de pagamento da parcela |
| `Reconciliation` | Correspondência entre movimentos financeiros |
| `Settlement` | Processo de liquidação |

Essa separação não significa necessariamente criar quatro microsserviços. Os agregados podem coexistir dentro de um monólito modular, compartilhando a mesma infraestrutura.

**Aggregate, Bounded Context e microsserviço são conceitos diferentes.**

---

## 3. Invariantes: o fundamento da modelagem

Uma invariante é uma condição de negócio que precisa permanecer verdadeira após uma operação válida.

Considere as seguintes regras simplificadas:

- O saldo devedor não pode ser negativo.
- Um pagamento não pode possuir valor menor ou igual a zero.
- Um contrato liquidado não pode receber novas amortizações.
- Uma liquidação só pode ocorrer quando o saldo devedor for zero.
- Um movimento financeiro não pode produzir efeitos duplicados.

Algumas dessas regras podem ser protegidas diretamente pelo Aggregate. Outras exigem mecanismos transacionais, constraints de banco ou idempotência persistente.

### Implementação em C#

```csharp
public sealed class LoanContract
{
    public Guid Id { get; private set; }

    public decimal OutstandingBalance { get; private set; }

    public ContractStatus Status { get; private set; }

    public long Version { get; private set; }

    private readonly List<IDomainEvent> _events = [];

    public IReadOnlyCollection<IDomainEvent> DomainEvents
        => _events.AsReadOnly();

    public void ApplyPayment(
        Guid movementId,
        decimal amount)
    {
        if (Status != ContractStatus.Active)
            throw new DomainException(
                "Contract is not active.");

        if (amount <= 0)
            throw new DomainException(
                "Invalid payment amount.");

        if (amount > OutstandingBalance)
            throw new DomainException(
                "Payment exceeds outstanding balance.");

        OutstandingBalance -= amount;

        Version++;

        _events.Add(new PaymentApplied(
            Id,
            movementId,
            amount));

        if (OutstandingBalance == 0)
        {
            Status = ContractStatus.Settled;

            _events.Add(new ContractSettled(Id));
        }
    }

    public void ClearDomainEvents()
        => _events.Clear();
}
```

Observe que o saldo e a situação contratual não possuem setters públicos.

O código externo não consegue alterar diretamente o estado do contrato. Precisa utilizar operações de domínio que validam as regras.

Esse estilo é conhecido como **Rich Domain Model**, em contraste com o Anemic Domain Model, no qual entidades são essencialmente estruturas de dados e suas regras ficam dispersas em serviços.

O exemplo é didático: um domínio real também precisa considerar moeda, arredondamento, juros, estornos e as regras específicas de amortização.

---

## 4. O problema avançado: invariantes sob concorrência

Mesmo com um Aggregate bem modelado, ainda podemos violar regras quando múltiplas instâncias da aplicação executam operações simultaneamente.

Imagine um contrato com saldo de R$ 1.000.

Dois Workers recebem movimentos diferentes:

Worker A

# R$ 700

Amortização solicitada

Worker B

# R$ 600

Amortização solicitada

Os dois Workers carregam o mesmo saldo inicial. Individualmente, ambos passam pelas validações de domínio.

Entretanto, juntos, tentam amortizar R$ 1.300 de um saldo de R$ 1.000.

**O encapsulamento do domínio protege o estado dentro de uma instância, mas não resolve concorrência distribuída.**

## 5. Optimistic Concurrency Control com EF Core

Podemos utilizar uma propriedade de versão como concurrency token.

```csharp
public sealed class LoanContractConfiguration
    : IEntityTypeConfiguration<LoanContract>
{
    public void Configure(
        EntityTypeBuilder<LoanContract> builder)
    {
        builder.HasKey(x => x.Id);

        builder.Property(x => x.Version)
            .IsConcurrencyToken();

        builder.Ignore(x => x.DomainEvents);
    }
}
```

Quando o EF Core executar uma atualização, produzirá uma instrução conceitualmente semelhante a:

```sql
UPDATE LoanContracts
SET OutstandingBalance = 300,
    Version = 2
WHERE Id = @contractId
  AND Version = 1;
```

Se outro Worker já tiver atualizado a versão, a instrução não afetará nenhuma linha.

O EF Core poderá lançar:

```csharp
DbUpdateConcurrencyException
```

Nesse exemplo, a versão é gerenciada pela aplicação, o que permite utilizar a estratégia também com MySQL, sem depender do `rowversion` específico do SQL Server.

### Simulador de concorrência otimista

Saldo inicial  **R$**

> Exercício manual: varie o valor de 500 a 5000 (passo 100).

Pagamento A  **R$**

> Exercício manual: varie o valor de 100 a 3000 (passo 100).

Pagamento B  **R$**

> Exercício manual: varie o valor de 100 a 3000 (passo 100).

Ordem de confirmação

- Worker A primeiro
- Worker B primeiro

---

**Worker**

**Worker**

---

Saldo final

Total amortizado

Modelo simplificado considerando reavaliação das regras após conflitos de versão.

### Por que não executar apenas um retry?

Após um conflito de concorrência, é necessário:

1. Descartar ou atualizar o estado obsoleto.
2. Carregar novamente o Aggregate.
3. Reexecutar as regras de negócio.
4. Tentar persistir a nova decisão.
5. Limitar a quantidade de tentativas.

Repetir simplesmente o `SaveChangesAsync()` com os mesmos valores pode preservar uma decisão tomada sobre um estado que não existe mais.

Além disso, os efeitos externos não devem ser repetidos indiscriminadamente durante esse processo.

---

## 6. Domain Events versus Integration Events

Essa distinção é fundamental em arquiteturas orientadas a eventos.

| Característica | Domain Event | Integration Event |
|--------|--------|--------|
| Finalidade | Representar um fato do domínio | Comunicar um fato a outros componentes |
| Escopo | Domínio ou contexto local | Fronteiras entre aplicações ou contextos |
| Transporte | Pode permanecer em memória | Geralmente mensageria |
| Contrato | Pode evoluir internamente | Precisa considerar compatibilidade |
| Durabilidade | Depende da implementação | Deve considerar persistência e entrega |

Exemplo de Domain Event:

```csharp
public sealed record PaymentApplied(
    Guid ContractId,
    Guid MovementId,
    decimal Amount) : IDomainEvent;
```

Exemplo de Integration Event:

```csharp
public sealed record PaymentAppliedV1(
    Guid EventId,
    Guid ContractId,
    Guid MovementId,
    decimal Amount,
    DateTimeOffset OccurredAt);
```

Não é necessário publicar diretamente todos os eventos internos do domínio.

A camada de aplicação pode selecionar quais fatos devem ser transformados em contratos de integração.

**Domain — LoanContract.ApplyPayment()**

Produz PaymentApplied

**Application — Event Mapping**

Converte para PaymentAppliedV1

**Infrastructure — Transactional Outbox**

Persiste atomicamente com o efeito financeiro

**SNS / SQS**

Distribuição assíncrona aos consumidores

Essa abordagem reduz o acoplamento entre o modelo interno e os contratos utilizados por outros sistemas.

Também conecta a modelagem DDD ao Transactional Outbox estudado na sessão anterior.

---

## 7. Consistência forte versus consistência eventual

Nem todas as operações precisam ser confirmadas na mesma transação.

| Operação | Estratégia possível |
|--------|--------|
| Atualizar saldo e situação contratual | Consistência transacional |
| Registrar idempotência do pagamento | Mesma transação do efeito |
| Registrar evento na Outbox | Mesma transação do efeito |
| Atualizar dashboard operacional | Consistência eventual |
| Enviar notificação ao cliente | Consistência eventual |
| Atualizar projeção de relatórios | Consistência eventual |

A escolha depende das invariantes do negócio, não apenas da preferência tecnológica.

Uma regra comum do DDD é manter transações pequenas e evitar alterações desnecessárias em múltiplos agregados. Entretanto, quando existe uma invariante legítima entre agregados dentro da mesma fronteira transacional, uma transação local envolvendo ambos pode ser justificável.

**Consistência eventual não deve ser utilizada para esconder uma invariante que exige consistência imediata.**

---

## 8. Saga Pattern: coordenando operações distribuídas

Considere uma liquidação contratual que envolve sistemas independentes:

- Serviço de contratos.
- Serviço contábil.
- Serviço de gestão de garantias.
- Serviço de comunicação.

Cada serviço possui sua própria fronteira de persistência.

Não podemos assumir que uma única transação EF Core conseguirá abranger todos esses sistemas.

Uma Saga coordena uma sequência de transações locais, com mecanismos de recuperação e, quando aplicável, operações compensatórias.

#### Saga de liquidação contratual

### Choreography versus Orchestration

| Critério | Choreography | Orchestration |
|--------|--------|--------|
| Coordenação | Eventos entre serviços | Coordenador explícito |
| Visibilidade do fluxo | Mais distribuída | Mais centralizada |
| Acoplamento | Contratos de eventos | Contratos de comandos e respostas |
| Fluxos complexos | Podem ser difíceis de acompanhar | Mais fáceis de representar como estados |
| Infraestrutura | Broker e consumidores | Broker e coordenador persistente |

Para processos financeiros com múltiplas etapas, deadlines, compensações e auditoria, a orquestração costuma oferecer maior clareza operacional.

Uma implementação pode utilizar um Worker .NET com estado persistido no DynamoDB ou uma solução como AWS Step Functions.

### Compensação não é rollback

Se um lançamento contábil já foi confirmado, compensá-lo pode significar criar um lançamento de estorno, preservando todo o histórico.

Não significa necessariamente excluir o registro original.

Existem também operações irreversíveis que exigem intervenção operacional ou reconciliação, em vez de compensação automática.

---

## 9. Exercício de decisão arquitetural — nível Sênior

Uma plataforma possui as seguintes características:

| Indicador | Valor |
|--------|--------|
| Contratos ativos | 8 milhões |
| Movimentos diários | 500 mil |
| Workers concorrentes | 200 |
| Persistência contratual | Aurora MySQL |
| Controle de processamento | DynamoDB |
| Mensageria | SNS e SQS |

O time propõe criar um único Aggregate contendo contrato, todas as parcelas, pagamentos, reconciliações, eventos e histórico de auditoria.

O objetivo declarado é garantir consistência em todas as operações.

**Qual decisão você defenderia durante a revisão arquitetural?**

Aprovar o Aggregate gigante, pois todos os dados pertencem ao mesmo contrato.

Criar um microsserviço para cada entidade do banco.

Separar todas as entidades e utilizar consistência eventual para qualquer operação.

Identificar as invariantes, definir agregados menores e utilizar transações locais e eventos conforme as necessidades de consistência.

[Ver solução comentada]

---

## 10. Desafio prático: modelar uma solução com DDD

Implemente um pequeno módulo de amortização contratual utilizando .NET 8, EF Core, MySQL e xUnit.

Organize a solução utilizando arquitetura hexagonal:

**Financial.Loans**

### Critérios de aceitação

**Progresso do laboratório**

### %

de 8 critérios concluídos.

### Desafio adicional: Optimistic versus Pessimistic Locking

Imagine que um único contrato receba centenas de movimentos concorrentes por segundo.

O controle otimista começa a gerar uma quantidade elevada de conflitos e retries.

Qual estratégia você consideraria?

| Estratégia | Quando considerar |
|--------|--------|
| Optimistic Locking | Conflitos relativamente raros |
| Pessimistic Locking | Alta contenção e transações curtas |
| SQS FIFO por `MessageGroupId` | Necessidade de serializar mensagens por contrato |
| Single Writer por partição | Processamento sequencial por chave de negócio |
| Atualização atômica condicional | Invariantes simples protegidas diretamente no banco |

Uma solução possível seria utilizar SQS FIFO com o identificador do contrato como `MessageGroupId`, preservando a concorrência entre contratos diferentes e reduzindo conflitos dentro do mesmo contrato.

Entretanto, a aplicação ainda precisa processar corretamente a ordem das mensagens dentro de cada grupo, garantir idempotência e proteger o banco contra outros caminhos de escrita.

---

## 11. Treino de comunicação técnica

Imagine que seu Tech Lead pergunte:

*Por que não devemos colocar todas as entidades relacionadas ao empréstimo dentro do mesmo Aggregate?*

Tente responder em até 30 segundos, utilizando evidência, risco, recomendação e benefício.

**Resposta de referência**

Um Aggregate representa uma fronteira de consistência, não simplesmente um conjunto de entidades relacionadas. Concentrar todas as informações do contrato em uma única unidade transacional pode aumentar contenção, conflitos de escrita e acoplamento. Recomendo identificar as invariantes críticas, criar agregados especializados e utilizar eventos para operações que toleram consistência eventual. Assim, preservamos a integridade financeira sem limitar desnecessariamente a escalabilidade.

## 12. Glossário técnico da sessão

| Termo | Significado |
|--------|--------|
| Aggregate Root | Entidade que controla uma fronteira de consistência |
| Invariant | Regra que precisa permanecer verdadeira |
| Rich Domain Model | Modelo que encapsula estado e comportamento |
| Lost Update | Atualização sobrescrita por outra operação |
| Optimistic Locking | Detecção de conflitos durante a persistência |
| Pessimistic Locking | Prevenção de determinados conflitos mediante locks |
| Domain Event | Fato relevante ocorrido no domínio |
| Saga | Coordenação de transações locais distribuídas |
| Compensation | Operação de negócio que compensa um efeito anterior |

## Principal aprendizado

| Engenheiro Pleno | Engenheiro Sênior |
|--------|--------|
| Modela entidades | Modela fronteiras de consistência |
| Implementa validações | Identifica e protege invariantes |
| Cria relacionamentos | Avalia contenção e acoplamento |
| Implementa retries | Reavalia decisões após conflitos |
| Publica eventos | Define contratos de integração |
| Aplica design patterns | Avalia seus trade-offs |

**Uma boa arquitetura de domínio não é aquela que possui mais abstrações ou design patterns. É aquela que protege as regras do negócio com a menor complexidade necessária.**

### Material complementar

- [Microsoft — Domain Model e DDD](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)
- [Microsoft — Tratamento de concorrência no EF Core](https://learn.microsoft.com/en-us/ef/core/saving/concurrency)
- [Microsoft — Domain Events](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-events-design-implementation)
- [AWS — Saga Pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga.html)

**Próxima sessão — Segurança avançada em ASP.NET Core:** JWT, OAuth 2.0, OpenID Connect, Keycloak, autorização baseada em políticas, isolamento multi-tenant, BOLA/IDOR e segurança entre microsserviços. Vamos estudar como impedir acessos indevidos mesmo quando o usuário está corretamente autenticado.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../testes-e-qualidade/19-testes-avancados-fault-injection-e-consistencia-em-sistemas-distribuidos.md) · [Próxima](../seguranca/21-seguranca-avancada-em-asp-net-core-e-microsservicos.md)
