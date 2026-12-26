# Treino .NET/C# — Sessão 6: Transações, consistência e Transactional Outbox

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../resiliencia-e-operacao/05-observabilidade-opentelemetry-e-diagnostico-de-latencia.md) · [Próxima](../testes-e-qualidade/07-testes-de-integracao-concorrencia-e-falhas-distribuidas.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Nível:** Pleno avançado → Sênior  
**Duração:** 20 minutos  
**Tecnologias:** .NET 8+, EF Core, Aurora MySQL, SQS e BackgroundService  
**Competência:** garantir consistência de dados em sistemas distribuídos, mesmo diante de falhas parciais.

Nas sessões anteriores, estudamos concorrência, resiliência, gerenciamento de memória e observabilidade. Hoje vamos avançar para um problema de arquitetura: **como garantir que uma alteração no banco de dados e a publicação de um evento permaneçam consistentes?**

## 1. Cenário: contratação de empréstimo

Imagine uma API responsável por aprovar contratos de empréstimo.

Quando um contrato é aprovado, o sistema precisa executar duas operações:

1. Atualizar o contrato no Aurora MySQL.
2. Publicar um evento no SQS para iniciar o processamento financeiro.

A implementação inicial é:

```csharp
public async Task ApproveAsync(
    Guid contractId,
    CancellationToken ct)
{
    var contract = await db.Contracts
        .SingleAsync(x => x.Id == contractId, ct);

    contract.Approve();

    await db.SaveChangesAsync(ct);

    await publisher.PublishAsync(
        new ContractApprovedEvent(contractId),
        ct);
}
```

O código parece correto, mas possui um problema de consistência.

### O que acontece se o SQS estiver indisponível?

```text
ContractService
      │
      ▼
Aurora MySQL
      │
      └── Contrato aprovado ✓
      │
      ▼
Publicar evento no SQS
      │
      └── Falha ✗
```

Resultado:

| Operação | Estado |
|---|---|
| Contrato aprovado | Sucesso |
| Evento publicado | Falha |
| Processamento financeiro | Não iniciado |

O contrato foi aprovado, mas o sistema responsável pelo processamento financeiro não recebeu a notificação.

Esse problema é conhecido como **Dual Write Problem**.

Ele ocorre quando uma operação de negócio precisa modificar dois sistemas independentes sem uma transação atômica compartilhada.

---

## 2. Por que `BeginTransactionAsync` não resolve?

Um desenvolvedor propõe:

```csharp
await using var transaction =
    await db.Database.BeginTransactionAsync(ct);

contract.Approve();

await db.SaveChangesAsync(ct);

await publisher.PublishAsync(
    new ContractApprovedEvent(contract.Id),
    ct);

await transaction.CommitAsync(ct);
```

**Pergunta:** agora temos atomicidade?

Não.

A transação do EF Core controla as operações realizadas no banco relacional, mas não inclui automaticamente o envio para o SQS.

Imagine esta sequência:

```text
1. BEGIN TRANSACTION
2. UPDATE Contract
3. Publish SQS                 ✓
4. COMMIT Aurora               ✗
```

Resultado:

```text
Aurora: contrato não aprovado
SQS: evento publicado
```

Criamos a inconsistência inversa.

Além disso, manter uma transação aberta enquanto esperamos uma chamada de rede pode aumentar a duração de locks e o consumo de conexões.

**Conceito fundamental:** uma transação local não oferece atomicidade entre recursos externos independentes.

O EF Core oferece transações automáticas para alterações realizadas em uma única chamada a `SaveChangesAsync`, desde que o provider ofereça suporte. Transações explícitas são necessárias quando a unidade transacional exige operações adicionais ou múltiplos salvamentos. 

Documentação: Transações no EF Core.

---

# 3. Solução: Transactional Outbox Pattern

O padrão Transactional Outbox resolve o problema separando a persistência do evento de sua publicação.

Em vez de publicar diretamente no SQS, a aplicação registra o evento em uma tabela `OutboxMessages`, utilizando a mesma transação que atualiza o contrato.

```text
                  ContractService
                         │
                         ▼
                    Aurora MySQL
                  ┌──────────────┐
                  │ TRANSACTION  │
                  │              │
                  │ UPDATE       │
                  │ Contracts    │
                  │              │
                  │ INSERT       │
                  │ Outbox       │
                  └──────────────┘
                         │
                       COMMIT
                         │
                         ▼
                  Outbox Publisher
                         │
                         ▼
                        SQS
                         │
                         ▼
                  Financial Worker
```

Agora a operação crítica ocorre dentro de uma única transação relacional:

```text
Contrato aprovado + evento registrado
                  │
          ┌───────┴───────┐
          ▼               ▼
        COMMIT          ROLLBACK
          │               │
     ambos salvos     nenhum salvo
```

Esse padrão é documentado na [AWS Prescriptive Guidance — Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html). 

## 4. Implementação em C#

Primeiro, modelamos o registro de saída:

```csharp
public sealed class OutboxMessage
{
    public Guid Id { get; set; }

    public string EventType { get; set; } = default!;

    public string Payload { get; set; } = default!;

    public DateTime CreatedAtUtc { get; set; }

    public DateTime? PublishedAtUtc { get; set; }
}
```

Depois, alteramos o serviço:

```csharp
public async Task ApproveAsync(
    Guid contractId,
    CancellationToken ct)
{
    var contract = await db.Contracts
        .SingleAsync(x => x.Id == contractId, ct);

    contract.Approve();

    var integrationEvent = new ContractApprovedEvent(
        contractId);

    var outboxMessage = new OutboxMessage
    {
        Id = Guid.NewGuid(),
        EventType = nameof(ContractApprovedEvent),
        Payload = JsonSerializer.Serialize(integrationEvent),
        CreatedAtUtc = DateTime.UtcNow
    };

    db.OutboxMessages.Add(outboxMessage);

    await db.SaveChangesAsync(ct);
}
```

Observe que não existe chamada ao SQS dentro desse método.

O `SaveChangesAsync` persiste a alteração do contrato e o registro da Outbox na mesma unidade transacional, considerando um único `DbContext` relacional e sua configuração transacional padrão.

### E quem publica os eventos?

Um `BackgroundService` separado.

Conceitualmente:

```text
OutboxPublisher
       │
       ▼
Buscar eventos pendentes
       │
       ▼
Publicar no SQS
       │
       ▼
Confirmar publicação
       │
       ▼
Marcar como publicado
```

A implementação real precisa considerar concorrência entre publishers, reivindicação de registros por lease, recuperação de registros abandonados e retries.

Por exemplo, dois pods não deveriam simplesmente consultar os mesmos registros pendentes sem algum mecanismo de coordenação.

---

# 5. O problema que continua existindo: mensagens duplicadas

Imagine que o publisher execute:

```text
1. Busca evento na Outbox
2. Publica no SQS                ✓
3. Atualiza PublishedAtUtc       ✗
```

O evento chegou ao SQS, mas a Outbox continua indicando que está pendente.

Na próxima execução:

```text
4. Busca o mesmo evento
5. Publica novamente             ✓
```

Agora temos duas publicações.

Isso demonstra uma propriedade importante:

**Transactional Outbox garante que a intenção de publicar seja persistida atomicamente com a alteração de negócio, mas não garante, isoladamente, entrega exatamente uma vez.**

A publicação normalmente trabalha com semântica *at-least-once*.

O consumidor precisa ser idempotente.

Mesmo filas FIFO possuem limites de deduplicação; não devemos depender exclusivamente da fila para garantir que efeitos de negócio nunca sejam duplicados. 

---

## 6. Implementando idempotência no consumidor

Considere que o evento recebido tenha:

```json
{
  "eventId": "a16d25a2-8a21-4d65-b4f7-14c83f25c2c0",
  "contractId": "e2d7e1c4-4f8b-4f32-9e26-55bc117b8423",
  "eventType": "ContractApproved"
}
```

O consumidor precisa distinguir:

```text
Evento recebido pela primeira vez
                 │
                 ▼
            Processar

Evento já processado
                 │
                 ▼
       Não repetir efeitos
```

Uma estratégia é manter uma tabela:

```sql
CREATE TABLE ProcessedMessages
(
    EventId CHAR(36) PRIMARY KEY,
    ProcessedAtUtc DATETIME(6) NOT NULL
);
```

A chave primária é essencial: ela permite ao banco impedir que duas instâncias registrem o mesmo evento simultaneamente.

### Atenção a uma implementação aparentemente correta

```csharp
if (await db.ProcessedMessages
    .AnyAsync(x => x.EventId == eventId, ct))
{
    return;
}

await ProcessPaymentAsync(message, ct);

db.ProcessedMessages.Add(new ProcessedMessage(eventId));

await db.SaveChangesAsync(ct);
```

Existe uma condição de corrida.

Dois workers podem executar a verificação antes de qualquer um registrar o evento:

```text
Worker A                   Worker B
   │                          │
   ▼                          ▼
Evento existe? NÃO       Evento existe? NÃO
   │                          │
   ▼                          ▼
Processa                  Processa
   │                          │
   ▼                          ▼
Registra                  Registra
```

O índice único impede dois registros com o mesmo `EventId`, mas **não desfaz automaticamente efeitos externos já executados**.

Uma implementação mais robusta deve garantir que o registro de idempotência e as alterações de negócio participem da mesma transação, quando estiverem no mesmo banco.

Se houver efeitos externos, como uma transferência financeira em outra API, será necessário usar também mecanismos próprios de idempotência dessa operação.

---

# 7. Exercício de nível Sênior: concorrência otimista

Agora imagine que dois serviços tentem atualizar o mesmo contrato.

```text
ContractId = 123
Status = Pending
Version = 5
```

Ambos consultam o contrato:

```text
Worker A lê Version = 5
Worker B lê Version = 5
```

O Worker A aprova o contrato.

O Worker B tenta cancelar o mesmo contrato.

Sem controle de concorrência, podemos acabar sobrescrevendo uma alteração baseada em dados desatualizados.

Uma estratégia é utilizar **Optimistic Concurrency Control**.

No EF Core, podemos configurar um token de concorrência:

```csharp
modelBuilder.Entity<Contract>()
    .Property(x => x.Version)
    .IsConcurrencyToken();
```

Suponha que `Version` seja um inteiro gerenciado pela aplicação.

Ao atualizar, precisamos incrementar sua versão explicitamente:

```csharp
contract.Version++;
```

O EF Core pode gerar uma instrução equivalente a:

```sql
UPDATE Contracts
SET Status = 'Approved',
    Version = 6
WHERE Id = 123
  AND Version = 5;
```

Se outro processo já alterou a versão, nenhuma linha será atualizada.

O EF Core detecta o conflito e lança:

```csharp
DbUpdateConcurrencyException
```

Isso permite decidir se devemos recarregar o estado, rejeitar a operação ou aplicar uma política de resolução.

**Importante:** configurar `IsConcurrencyToken()` não incrementa automaticamente uma propriedade inteira. Essa responsabilidade precisa ser implementada pela aplicação ou pelo mecanismo de geração de versão adotado. 

Documentação: Controle de concorrência no EF Core.

---

# 8. Pergunta de decisão arquitetural

Você possui a seguinte arquitetura:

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

Em produção, ocorre a seguinte situação:

O Financial Worker processa um evento, atualiza o banco com sucesso, mas a aplicação encerra antes de executar `DeleteMessage` no SQS.

Depois do visibility timeout, a mensagem reaparece.

Qual alternativa você escolheria?

**A.** Aumentar o visibility timeout para 24 horas.

**B.** Ignorar a mensagem caso o contrato já esteja aprovado.

**C.** Implementar idempotência persistente no consumidor, garantindo que a mesma operação de negócio não produza novamente seus efeitos.

**D.** Usar exclusivamente uma fila FIFO.

### Solução comentada

A alternativa **C** é a mais adequada para o cenário apresentado.

O visibility timeout não impede permanentemente a reentrega de mensagens. Além disso, o SQS possui limite máximo de 12 horas para esse timeout.

A opção B pode parecer suficiente, mas verificar apenas o status do contrato não garante que todos os efeitos de negócio foram concluídos corretamente.

A opção D ajuda em requisitos específicos de ordenação e deduplicação, mas não substitui a idempotência no consumidor. 

O objetivo é garantir que:

```text
Evento 123
   │
   ├── Tentativa 1 → efeito aplicado
   │
   ├── Tentativa 2 → nenhum novo efeito
   │
   └── Tentativa 3 → nenhum novo efeito
```

---

## 9. Desafio prático

Você está desenvolvendo um sistema de processamento financeiro com estas condições:

| Requisito | Valor |
|---|---|
| Contratos processados | 500.000/dia |
| Banco | Aurora MySQL |
| Mensageria | SQS Standard |
| Workers | 10 pods |
| Concorrência por pod | 20 |
| Entrega de mensagens | At-least-once |
| Tolerância a duplicidade financeira | Zero efeitos duplicados |

**Seu desafio é projetar o processamento garantindo três propriedades:**

**Consistência:** nenhum contrato aprovado deve perder definitivamente seu evento de processamento.

**Idempotência:** receber o mesmo evento duas ou mais vezes não deve gerar uma segunda operação financeira.

**Recuperabilidade:** se um pod encerrar durante o processamento, outro deve conseguir continuar com segurança.

Pense também em uma situação adicional: **e se dois eventos diferentes tentarem alterar o mesmo contrato simultaneamente?**

Nesse caso, idempotência por `EventId` não é suficiente. Você também precisa considerar as invariantes do domínio, o estado atual do contrato e mecanismos de controle de concorrência.

---

## Conclusão da sessão

Hoje conectamos quatro conceitos essenciais para sistemas financeiros distribuídos:

| Conceito | Responsabilidade |
|---|---|
| Transação local | Garantir atomicidade dentro do banco |
| Transactional Outbox | Persistir alterações e intenção de publicação atomicamente |
| Idempotência | Evitar efeitos duplicados durante reprocessamentos |
| Concorrência otimista | Detectar alterações concorrentes baseadas em estados desatualizados |

**A principal evolução de Pleno para Sênior é compreender que consistência não depende apenas de transações: depende também de como o sistema se comporta quando operações são repetidas, interrompidas ou executadas simultaneamente.**

**Próxima sessão — Testes avançados em .NET:** vamos construir testes de integração e concorrência para esse cenário, utilizando xUnit, Testcontainers e EF Core. O objetivo será demonstrar, por meio de testes automatizados, que a arquitetura permanece consistente mesmo com falhas, duplicidades e processamento paralelo.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../resiliencia-e-operacao/05-observabilidade-opentelemetry-e-diagnostico-de-latencia.md) · [Próxima](../testes-e-qualidade/07-testes-de-integracao-concorrencia-e-falhas-distribuidas.md)
