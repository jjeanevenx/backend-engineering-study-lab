# Treino .NET/C# — Sessão 15: Concorrência avançada e Backpressure com `Channel<T>`

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../arquitetura-e-ddd/14-di-captive-dependencies-e-concorrencia-em-workers.md) · [Próxima](16-memoria-gc-e-processamento-eficiente-com-span-t-e-arraypool-t.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

(Pleno avançado → Sênior) 20–25 minutos · .NET 8+ · C# · SQS · EKS

**Objetivo:** construir um pipeline de processamento concorrente com capacidade limitada, evitando crescimento descontrolado de memória, saturação do banco de dados e acúmulo de tarefas no Thread Pool.

Na sessão anterior, estudamos escopos de DI e `DbContext` em Workers concorrentes. Hoje vamos avançar para um problema complementar: **como controlar a velocidade de entrada do trabalho quando a capacidade de processamento é menor que a demanda?**

## 1. Cenário: 500 mil movimentos financeiros por dia

Um Worker .NET no EKS recebe mensagens do SQS para reconciliar movimentos financeiros no Aurora MySQL.

Durante o fechamento de uma competência, chegam 30.000 mensagens em poucos minutos.

A implementação atual é:

```csharp
while (!stoppingToken.IsCancellationRequested)
{
    var messages = await sqs.ReceiveAsync(stoppingToken);

    foreach (var message in messages)
    {
        _ = ProcessAsync(message, stoppingToken);
    }
}
```

O código parece maximizar a concorrência, mas não limita quantas operações podem estar em andamento.

Se o consumo for mais rápido que o processamento, milhares de `Task`s poderão ficar pendentes.

### Exemplo de saturação

Entrada

## 300/s

Processamento

## 100/s

Acúmulo

## 200/s



**Dados ilustrativos do gráfico:**

| minute | Operações acumuladas |
| --- | --- |
| 0 min | 0 |
| 1 min | 12000 |
| 2 min | 24000 |
| 3 min | 36000 |
| 4 min | 48000 |
| 5 min | 60000 |

Cenário hipotético com taxas constantes, sem descarte ou limitação de entrada.



O sistema pode apresentar aumento de memória, latência, timeouts e pressão sobre o pool de conexões.

Isso não significa necessariamente que haverá Thread Pool starvation: tarefas assíncronas aguardando I/O não ocupam obrigatoriamente threads. O problema principal é a ausência de controle sobre a quantidade de trabalho admitido.

---

## 2. Três mecanismos de concorrência

| Mecanismo | Principal responsabilidade |
|--------|--------|
| `SemaphoreSlim` | Limitar a quantidade de operações simultâneas |
| `Parallel.ForEachAsync` | Processar uma coleção com paralelismo controlado |
| `Channel<T>` | Desacoplar produtores e consumidores com fila assíncrona |

A diferença importante é que `SemaphoreSlim` limita a execução, mas não limita automaticamente a quantidade de tarefas criadas e aguardando o semáforo.

Já um `Channel<T>` com capacidade limitada pode bloquear assincronamente o produtor quando a fila interna estiver cheia.

Isso é **backpressure**: a pressão dos consumidores mais lentos é propagada para quem produz ou admite o trabalho.

---

## 3. Implementando um `Channel<T>` limitado

```csharp
using System.Threading.Channels;

var channel = Channel.CreateBounded<PaymentMessage>(
    new BoundedChannelOptions(100)
    {
        FullMode = BoundedChannelFullMode.Wait,
        SingleReader = false,
        SingleWriter = true
    });
```

Essa configuração estabelece:

- Capacidade máxima de 100 mensagens aguardando no canal.
- Escrita assíncrona quando a capacidade estiver esgotada.
- Suporte a múltiplos consumidores.
- Um único produtor, conforme o contrato de uso adotado.

`SingleWriter = true` só deve ser utilizado quando realmente houver um único produtor escrevendo no canal.

### Produtor

```csharp
async Task ProduceAsync(
    ChannelWriter<PaymentMessage> writer,
    CancellationToken ct)
{
    while (!ct.IsCancellationRequested)
    {
        var messages = await sqs.ReceiveAsync(ct);

        foreach (var message in messages)
        {
            await writer.WriteAsync(message, ct);
        }
    }
}
```

Quando o canal estiver cheio, `WriteAsync` aguardará espaço, respeitando o cancelamento.

### Consumidores

```csharp
async Task ConsumeAsync(
    ChannelReader<PaymentMessage> reader,
    CancellationToken ct)
{
    await foreach (var message in reader.ReadAllAsync(ct))
    {
        await ProcessAsync(message, ct);
    }
}
```

Para executar 20 consumidores:

```csharp
var consumers = Enumerable.Range(0, 20)
    .Select(_ => ConsumeAsync(channel.Reader, ct))
    .ToArray();

await Task.WhenAll(consumers);
```

Esse trecho demonstra apenas a criação dos consumidores. Em uma implementação completa, o produtor deve executar simultaneamente, o writer deve ser concluído no encerramento e as falhas precisam ser tratadas para que o pipeline não fique bloqueado.

---

## 4. O detalhe de produção: SQS não é uma fila interna comum

O `Channel<T>` controla apenas o buffer em memória do processo.

Quando uma mensagem é recebida do SQS, seu visibility timeout começa a contar, mesmo que ela ainda esteja aguardando no canal.

Considere:

```text
SQS
 │
 ▼
Channel com 100 mensagens
 │
 ├── 20 em processamento
 │
 └── 100 aguardando
```

Se cada processamento demorar 30 segundos e o visibility timeout for de 60 segundos, algumas mensagens poderão ficar visíveis novamente antes de serem concluídas.

Isso pode gerar processamento duplicado em diferentes pods.

**Uma decisão importante:** para consumidores SQS, não basta limitar a concorrência. Também precisamos limitar a quantidade de mensagens recebidas e ainda não confirmadas.

Uma estratégia é controlar a admissão antes do `ReceiveMessage`, reservar capacidade para o lote e considerar o tempo máximo de espera na fila interna.

Outra possibilidade é utilizar um buffer menor, próximo da concorrência efetiva, ou estender o visibility timeout quando necessário, sem abandonar a idempotência persistente.

---

## 5. Exercício de decisão arquitetural

Um Worker possui 20 consumidores, cada operação demora aproximadamente 10 segundos e o SQS utiliza visibility timeout de 30 segundos.

O time deseja configurar um `Channel<T>` com capacidade de 10.000 mensagens para reduzir chamadas ao SQS.

**Qual decisão você tomaria?**

Aprovar, pois mais buffer sempre melhora o throughput.

Limitar a admissão e dimensionar o buffer considerando concorrência, duração e visibility timeout.

Criar 10.000 Tasks para processar tudo imediatamente.

Desabilitar o visibility timeout.

[Ver solução comentada]

---

## 6. Desafio avançado: controle de concorrência e isolamento transacional

Agora conecte esta sessão à anterior.

Cada consumidor precisa criar um escopo independente:

```csharp
async Task ProcessAsync(
    PaymentMessage message,
    CancellationToken ct)
{
    await using var scope =
        scopeFactory.CreateAsyncScope();

    var processor = scope.ServiceProvider
        .GetRequiredService<IPaymentProcessor>();

    await processor.ProcessAsync(message, ct);
}
```

Isso garante que cada operação tenha suas próprias dependências Scoped, incluindo `DbContext`.

Mas não garante, sozinho, que o banco suporte 20 operações simultâneas por pod.

Com 10 pods, teremos até 200 operações concorrentes no sistema.

Se cada operação mantiver uma conexão aberta durante toda a transação, o banco poderá sofrer pressão significativa.

A solução precisa combinar controle de concorrência, duração de transações, pooling de conexões e observabilidade.

---

## 7. Desafio prático de aprofundamento

Implemente um `BackgroundService` com:

| Requisito | Valor |
|--------|--------|
| Concorrência máxima | 20 |
| Buffer interno | 40 mensagens |
| Fonte | SQS Standard |
| Persistência | Aurora MySQL |
| DI | Escopo por mensagem |
| Confirmação | Após commit bem-sucedido |
| Encerramento | Drain limitado |
| Falhas | Retry controlado e DLQ |

O Worker deve parar de receber mensagens quando não houver capacidade, não compartilhar `DbContext` entre consumidores e não perder mensagens quando uma operação falhar.

**Desafio adicional:** implemente métricas para quantidade de mensagens no canal, operações em andamento, duração do processamento e idade da mensagem mais antiga.

Depois, execute um teste de carga simulando entrada de 300 mensagens/s e capacidade de processamento de 100 mensagens/s.

O comportamento esperado é que o canal atinja sua capacidade e estabilize, enquanto o backlog permanece no SQS, sem crescimento ilimitado de memória no Worker.

## Principal aprendizado

**Concorrência não significa executar o máximo possível de tarefas. Significa controlar quantas operações o sistema consegue executar com segurança.**

Um engenheiro Sênior precisa projetar limites de admissão, buffers, isolamento transacional e mecanismos de recuperação de forma integrada.

O `Channel<T>` é uma ferramenta poderosa, mas o benefício real aparece quando sua capacidade é dimensionada considerando o sistema inteiro, incluindo SQS, banco de dados, pods e limites de infraestrutura.

**Próxima sessão:** performance e memória no .NET — `Span<T>`, `Memory<T>`, `ArrayPool<T>`, alocações no heap e otimização de processamento de arquivos grandes sem pressionar o Garbage Collector.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../arquitetura-e-ddd/14-di-captive-dependencies-e-concorrencia-em-workers.md) · [Próxima](16-memoria-gc-e-processamento-eficiente-com-span-t-e-arraypool-t.md)
