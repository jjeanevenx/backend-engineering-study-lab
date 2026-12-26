# Treino .NET/C# — Sessão 13: ASP.NET Core em produção, Health Checks e Graceful Shutdown

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](12-resiliencia-avancada-com-polly-e-httpclient.md) · [Próxima](../arquitetura-e-ddd/14-di-captive-dependencies-e-concorrencia-em-workers.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

Nível: Pleno avançado → Sênior · 20–25 minutos · .NET 8+ · ASP.NET Core · EKS · SQS

**Objetivo:** aprender a encerrar aplicações .NET com segurança durante deploys, evitar perda de processamento e configurar corretamente os mecanismos de disponibilidade do Kubernetes.

Na sessão anterior, estudamos pipelines de resiliência com Polly. Hoje vamos conectar esses conceitos ao ciclo de vida da aplicação em produção.

## 1. Cenário: deploy interrompe processamento financeiro

Você possui um Worker .NET executando no Amazon EKS.

```text
SQS → BackgroundService → Aurora MySQL → SQS DeleteMessage
```

O Worker recebe uma mensagem que exige 45 segundos para ser processada.

Durante o processamento, um novo deploy é iniciado e o Kubernetes precisa encerrar o pod antigo.

O comportamento esperado é que o pod pare de receber novos trabalhos, permita que o processamento em andamento termine dentro de um prazo definido e encerre de maneira controlada.

Mas o sistema apresenta o seguinte problema:

```text
Mensagem recebida
       │
       ▼
Processamento iniciado
       │
       ▼
Kubernetes solicita encerramento
       │
       ▼
Processo termina antes do commit
       │
       ▼
Mensagem reaparece no SQS
```

A reentrega não é necessariamente um erro. O SQS Standard possui semântica *at-least-once*.

O problema real aparece quando a aplicação executa efeitos financeiros sem garantir idempotência.

---

## 2. Como funciona o encerramento de um pod

Ciclo de encerramento simplificado

1. O Kubernetes inicia a terminação do pod e seu período de tolerância.
2. O runtime do container recebe o sinal de encerramento, normalmente `SIGTERM`, após eventual execução de um hook `preStop`.
3. O host .NET inicia o encerramento e sinaliza cancelamento aos serviços hospedados.
4. O Worker interrompe a admissão de novos trabalhos e tenta finalizar os trabalhos existentes.
5. Se o prazo de encerramento expirar, o processo poderá ser encerrado à força.

Existem dois limites de tempo diferentes:

| Configuração | Responsabilidade |
|--------|--------|
| `terminationGracePeriodSeconds` | Prazo máximo de encerramento do pod no Kubernetes |
| `HostOptions.ShutdownTimeout` | Prazo do host .NET para concluir o encerramento dos serviços |

Esses limites precisam ser compatíveis. O prazo do Kubernetes também inclui o tempo consumido por hooks de encerramento e outras etapas.

**Importante:** o Kubernetes não espera indefinidamente uma operação financeira terminar. Por isso, o sistema precisa ser recuperável mesmo diante de encerramentos abruptos.

---

## 3. O erro comum em `BackgroundService`

Considere:

```csharp
public sealed class PaymentWorker(
    IPaymentProcessor processor,
    ISqsConsumer consumer) : BackgroundService
{
    protected override async Task ExecuteAsync(
        CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            var message = await consumer.ReceiveAsync(
                stoppingToken);

            await processor.ProcessAsync(
                message,
                stoppingToken);

            await consumer.DeleteAsync(
                message,
                stoppingToken);
        }
    }
}
```

Essa implementação propaga corretamente o token de cancelamento, mas apresenta uma decisão delicada.

Se o `stoppingToken` for cancelado durante uma transação financeira, o processamento poderá ser interrompido antes da confirmação.

Isso pode ser aceitável quando a operação é transacional, recuperável e idempotente. Entretanto, não podemos assumir que o cancelamento garante rollback de efeitos já realizados em sistemas externos.

Além disso, se o cancelamento ocorrer depois do commit e antes de `DeleteMessage`, a mensagem poderá ser entregue novamente.

**A regra fundamental:** graceful shutdown reduz interrupções, mas não substitui idempotência e recuperação.

---

## 4. Estratégia correta: parar de receber e drenar o processamento

Uma estratégia mais robusta separa duas responsabilidades:

**Admissão:** parar de buscar novas mensagens quando o encerramento começar.

**Drain:** permitir que operações já iniciadas terminem dentro de um orçamento limitado.

O desenho conceitual fica assim:

```text
                SIGTERM
                   │
                   ▼
             StopAsync()
                   │
                   ▼
          Parar novas leituras
                   │
                   ▼
         Aguardar operações ativas
                   │
          ┌────────┴────────┐
          ▼                 ▼
       Concluiu          Prazo expirou
          │                 │
          ▼                 ▼
     Commit + ACK      Encerrar processo
                            │
                            ▼
                     SQS redelivery
```

Uma implementação deve acompanhar explicitamente as operações em andamento, por exemplo, utilizando um conjunto de `Task`s ou um `Channel<T>` com consumidores controlados.

Também precisa definir como o ACK será realizado após a confirmação do efeito de negócio.

### Configuração do host

```csharp
builder.Services.Configure<HostOptions>(options =>
{
    options.ShutdownTimeout =
        TimeSpan.FromSeconds(60);
});
```

No manifesto Kubernetes:

```yaml
spec:
  terminationGracePeriodSeconds: 75
```

Esses valores são ilustrativos, não recomendações universais. Um processamento que normalmente dura 45 segundos pode precisar de margem adicional para concluir commit, comunicação com SQS e encerramento dos demais componentes.

Se houver operações que ultrapassam esse prazo, o sistema deve suportar reprocessamento seguro.

---

# 5. Health Checks: Liveness não é Readiness

Agora considere uma API ASP.NET Core que depende do Aurora MySQL.

O time configura um único endpoint `/health` que verifica o banco e utiliza esse mesmo endpoint para liveness e readiness.

Parece razoável, mas pode gerar um incidente.

Imagine que o Aurora fique indisponível por 20 segundos.

Se a liveness probe depender do banco, todos os pods poderão ser reiniciados durante uma falha externa, aumentando o tempo de recuperação.

### Diferença entre as probes

| Probe | Pergunta respondida | Consequência de falha |
|--------|--------|--------|
| Liveness | O processo precisa ser reiniciado? | Kubernetes pode reiniciar o container |
| Readiness | O pod pode receber tráfego agora? | Pod deixa de ser considerado pronto |
| Startup | A aplicação terminou a inicialização? | Protege inicializações lentas contra reinícios prematuros |

Para uma API, a readiness pode considerar dependências essenciais à capacidade de atender requisições.

A liveness normalmente deve ser mais simples, evitando que uma falha transitória do banco provoque reinícios desnecessários.

## 6. Implementando Health Checks em ASP.NET Core

```csharp
builder.Services
    .AddHealthChecks()
    .AddCheck(
        "self",
        () => HealthCheckResult.Healthy(),
        tags: ["live"])
    .AddCheck<DatabaseHealthCheck>(
        "database",
        tags: ["ready"]);
```

Mapeamento:

```csharp
app.MapHealthChecks("/health/live",
    new HealthCheckOptions
    {
        Predicate = check =>
            check.Tags.Contains("live")
    });

app.MapHealthChecks("/health/ready",
    new HealthCheckOptions
    {
        Predicate = check =>
            check.Tags.Contains("ready")
    });
```

A implementação de `DatabaseHealthCheck` deve verificar a disponibilidade do banco com timeout curto, sem executar consultas pesadas.

Em produção, é importante considerar o custo das probes. Se centenas de pods consultarem o banco a cada poucos segundos, os próprios health checks podem gerar carga desnecessária.

### Exemplo de probes Kubernetes

```yaml
livenessProbe:
  httpGet:
    path: /health/live
    port: 8080
  periodSeconds: 10
  timeoutSeconds: 2

readinessProbe:
  httpGet:
    path: /health/ready
    port: 8080
  periodSeconds: 5
  timeoutSeconds: 2

startupProbe:
  httpGet:
    path: /health/live
    port: 8080
  periodSeconds: 5
  failureThreshold: 12
```

A configuração deve ser validada com o tempo real de inicialização e com a política de disponibilidade da aplicação.

---

# 7. Exercício de decisão arquitetural

Sua API utiliza Aurora MySQL e uma API externa.

Durante um incidente, a API externa começa a retornar HTTP 503, mas o Aurora continua saudável.

O time propõe fazer a liveness probe consultar tanto o Aurora quanto a API externa.

**Qual decisão você tomaria?**

Adicionar todas as dependências à liveness para reiniciar rapidamente os pods.

Desabilitar completamente as probes.

Manter liveness independente das dependências externas e avaliar readiness conforme a capacidade real de atendimento.

Reiniciar os pods automaticamente sempre que ocorrer um HTTP 503.

[Ver solução comentada]

---

## 8. Desafio avançado: deploy durante uma transação

Imagine um Worker com estas características:

| Parâmetro | Valor |
|--------|--------|
| Pods | 10 |
| Concorrência por pod | 20 |
| Duração média | 15 segundos |
| Duração p99 | 65 segundos |
| Visibility timeout SQS | 90 segundos |
| Grace period Kubernetes | 30 segundos |

Durante um deploy, 200 operações podem estar em andamento.

O grace period é menor que a duração p99.

**Seu desafio:** definir uma estratégia de encerramento que reduza reprocessamentos desnecessários, sem depender de que todos os trabalhos terminem antes da finalização do pod.

Uma solução madura deve considerar admissão controlada, drain limitado, idempotência persistente, visibility timeout adequado, recuperação após encerramento abrupto e observabilidade das mensagens reentregues.

### Questão de aprofundamento

Se o Worker confirmar a transação no Aurora e receber `SIGTERM` antes de excluir a mensagem do SQS, o próximo Worker deve executar novamente a operação financeira?

**Não.** Ele deve reconhecer, por uma chave de idempotência persistida atomicamente com o efeito financeiro, que a operação já foi concluída, e então confirmar a mensagem sem repetir seus efeitos.

Essa garantia depende da implementação correta do consumidor e da fronteira transacional envolvida.

---

## Principal aprendizado

Uma aplicação preparada para produção não depende de encerramentos perfeitos.

Ela precisa suportar reinícios, deploys, falhas de rede e reentrega de mensagens sem perder consistência.

**O raciocínio de Sênior é combinar disponibilidade operacional com garantias de negócio:** health checks determinam quando a instância pode operar, graceful shutdown reduz interrupções, e idempotência permite recuperar o processamento quando o encerramento controlado não é suficiente.

**Próxima sessão:** aprofundamento em DI e gerenciamento de recursos — `Singleton`, `Scoped`, `Transient`, `IServiceScopeFactory`, `DbContext` e os riscos de captive dependencies em Workers de alta concorrência.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](12-resiliencia-avancada-com-polly-e-httpclient.md) · [Próxima](../arquitetura-e-ddd/14-di-captive-dependencies-e-concorrencia-em-workers.md)
