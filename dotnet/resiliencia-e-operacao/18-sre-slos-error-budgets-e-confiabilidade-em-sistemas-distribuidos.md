# Treino .NET/C# — Sessão 18: SRE, SLOs, Error Budgets e confiabilidade em sistemas distribuídos

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](17-observabilidade-avancada-com-opentelemetry.md) · [Próxima](../testes-e-qualidade/19-testes-avancados-fault-injection-e-consistencia-em-sistemas-distribuidos.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

Nível: Sênior · 25–30 minutos · .NET 8+ · OpenTelemetry · AWS · EKS · SQS

**Objetivo:** transformar métricas de observabilidade em decisões arquiteturais, estabelecer objetivos mensuráveis de confiabilidade e desenvolver alertas que identifiquem riscos reais para o negócio.

Na sessão anterior, estudamos instrumentação com OpenTelemetry, traces distribuídos e cardinalidade. Hoje vamos avançar para a interpretação desses dados sob a perspectiva de Site Reliability Engineering (SRE).

A competência que desenvolveremos é fundamental para um engenheiro Sênior: **determinar quanto de confiabilidade um sistema precisa entregar e quanto custa garantir essa confiabilidade.**

---

## 1. Cenário: plataforma de reconciliação de consignado

Considere uma plataforma financeira responsável por reconciliar 500 mil movimentos diariamente, utilizando:

Durante um fechamento mensal, o sistema apresenta os seguintes indicadores:

| Indicador | Resultado |
|--------|--------|
| Disponibilidade da API | 99,98% |
| CPU dos Workers | 38% |
| Taxa de erros HTTP | 0,02% |
| Movimentos recebidos | 500.000 |
| Movimentos reconciliados no prazo | 420.000 |
| Movimentos atrasados | 80.000 |

Os indicadores de infraestrutura parecem saudáveis. Entretanto, 16% dos movimentos não foram reconciliados dentro do prazo.

Disponibilidade técnica

# 99,98%

Cumprimento do prazo financeiro

# 84%

**Conclusão:** o sistema está disponível tecnicamente, mas não está entregando adequadamente o resultado esperado pelo negócio.

---

## 2. SLI, SLO e SLA

Esses três conceitos possuem responsabilidades distintas.

| Conceito | Definição | Exemplo |
|--------|--------|--------|
| SLI — Service Level Indicator | Indicador mensurável de qualidade | Percentual de movimentos reconciliados em até 15 minutos |
| SLO — Service Level Objective | Objetivo estabelecido para o indicador | 99,9% dos movimentos dentro do prazo |
| SLA — Service Level Agreement | Compromisso formal de nível de serviço | 99,5% de cumprimento, com consequências contratuais |

### Definindo um SLI

Para a plataforma de reconciliação, podemos utilizar:

\[
SLI=\frac{\text{Movimentos concluídos no prazo}}{\text{Movimentos elegíveis}}\times100
\]

No cenário apresentado:

\[
SLI=\frac{420.000}{500.000}\times100=84\%
\]

Agora podemos estabelecer objetivos diferentes para cada dimensão do sistema.

| Dimensão | SLO proposto |
|--------|--------|
| Disponibilidade HTTP | 99,95% |
| Latência da API | 99% das requisições em até 500 ms |
| Reconciliação | 99,9% dos movimentos em até 15 minutos |
| Completude | 99,99% dos movimentos em até 24 horas |
| Integridade financeira | Nenhum efeito financeiro duplicado |

Esses valores são ilustrativos e precisam ser negociados com as áreas de negócio e tecnologia.

A integridade financeira deve ser tratada como uma invariante do sistema, e não como uma autorização para produzir determinada quantidade de erros.

---

## 3. Error Budget: o orçamento de falhas

O Error Budget representa a margem de falhas permitida por um SLO durante uma janela de avaliação.

\[
ErrorBudget=1-SLO
\]

Para um SLO de 99,9%, temos uma margem de 0,1%.

Em uma janela de 30 dias, considerando disponibilidade baseada em tempo:

| SLO | Indisponibilidade permitida |
|--------|--------|
| 99% | 7h 12min |
| 99,5% | 3h 36min |
| 99,9% | 43min 12s |
| 99,95% | 21min 36s |
| 99,99% | 4min 19s |
| 99,999% | 26s |

Observe como cada nove adicional aumenta a exigência operacional.

### Simulador de Error Budget

Objetivo de confiabilidade — SLO

99%

99,9%

99,95%

99,99%

Operações em 30 dias

> Exercício manual: varie o valor de 1000000 a 30000000 (passo 500000).

Operações que violaram o objetivo

---

Falhas permitidas

Orçamento restante

Indisponibilidade equivalente*

## h min s

Orçamento consumido

*A equivalência em tempo considera um SLI temporal. Um SLI baseado em eventos possui seu próprio orçamento.

### Como isso influencia decisões de engenharia?

Se uma equipe consome todo o Error Budget antes do encerramento da janela, pode adotar uma política de priorização de confiabilidade: reduzir deploys de funcionalidades arriscadas, corrigir gargalos e investir em automação operacional.

Essa política precisa ser previamente acordada, e não improvisada durante um incidente.

---

## 4. Implementando indicadores de negócio em .NET

Vamos utilizar `System.Diagnostics.Metrics` para registrar resultados da reconciliação.

```csharp
using System.Diagnostics.Metrics;

public static class ReconciliationMetrics
{
    private static readonly Meter Meter =
        new("Financial.Reconciliation");

    public static readonly Counter<long> Evaluated =
        Meter.CreateCounter<long>(
            "reconciliation.evaluated");

    public static readonly Counter<long> DeadlineViolations =
        Meter.CreateCounter<long>(
            "reconciliation.deadline.violations");

    public static readonly Histogram<double> EndToEndDuration =
        Meter.CreateHistogram<double>(
            "reconciliation.end_to_end.duration",
            unit: "s");
}
```

Registrando o resultado de uma avaliação:

```csharp
public static void RecordResult(
    DateTimeOffset acceptedAt,
    DateTimeOffset completedAt)
{
    var duration = completedAt - acceptedAt;

    ReconciliationMetrics.Evaluated.Add(1);

    ReconciliationMetrics.EndToEndDuration.Record(
        duration.TotalSeconds);

    if (duration > TimeSpan.FromMinutes(15))
    {
        ReconciliationMetrics
            .DeadlineViolations.Add(1);
    }
}
```

### O problema oculto dessa implementação

O que acontece com um movimento que nunca termina de ser processado?

Ele não passa pelo método `RecordResult`. Portanto, não entra no cálculo.

Isso pode produzir um SLI artificialmente saudável.

Esse problema é uma forma de **viés de sobrevivência na observabilidade**: medimos somente as operações que conseguiram chegar ao final.

Uma solução mais robusta utiliza um controle persistente dos movimentos aceitos e seus respectivos prazos.

```csharp
public sealed record ReconciliationControl(
    Guid MovementId,
    DateTimeOffset AcceptedAt,
    DateTimeOffset DeadlineAt,
    DateTimeOffset? CompletedAt,
    ReconciliationStatus Status);
```

Um processo avaliador identifica movimentos cujo prazo expirou, inclusive aqueles que continuam pendentes.

A avaliação precisa ser idempotente para evitar contabilizar a mesma violação diversas vezes.

Para indicadores financeiros que exigem precisão, a fonte de verdade deve ser persistente. Métricas OpenTelemetry podem complementar o monitoramento, mas não substituir o controle transacional.

---

## 5. Burn Rate: identificando incidentes antes de esgotar o orçamento

O Burn Rate mede a velocidade com que o sistema está consumindo seu Error Budget.

\[
BurnRate=\frac{\text{Taxa observada de falhas}}{1-SLO}
\]

Considere um SLO de 99,9%, com margem de falha de 0,1%.

| Taxa observada de falhas | Burn Rate | Tempo teórico para consumir o orçamento de 30 dias |
|--------|--------|--------|
| 0,1% | 1x | 30 dias |
| 0,2% | 2x | 15 dias |
| 0,5% | 5x | 6 dias |
| 1% | 10x | 3 dias |
| 5% | 50x | 14h 24min |
| 10% | 100x | 7h 12min |

Estimativas assumindo taxa de falhas e volume de operações constantes.

### Simulador de Burn Rate

SLO fixado em 99,9% durante uma janela de 30 dias.

Taxa observada de falhas  **%**

> Exercício manual: varie o valor de 0.1 a 10 (passo 0.1).

Burn Rate

Tempo para esgotamento

Consumo sustentável (1x)

Consumo observado

Projeção simplificada do orçamento restante, assumindo consumo constante e orçamento inicialmente intacto.

---

## 6. Alertas inteligentes com Prometheus

Um alerta tradicional poderia ser:

```yaml
alert: HighCpuUsage
expr: cpu_usage > 80
for: 5m
```

Esse alerta é útil para infraestrutura, mas não informa necessariamente se o sistema está violando seu objetivo de negócio.

Uma alternativa é monitorar a taxa de violação de prazo.

Exemplo de expressão PromQL, assumindo os nomes abaixo na exportação das métricas:

```promql
(
  sum(rate(reconciliation_deadline_violations_total[1h]))
  /
  sum(rate(reconciliation_evaluated_total[1h]))
)
/
0.001
```

O resultado representa o Burn Rate para um SLO de 99,9%.

### Multi-window Burn Rate Alerts

Em vez de utilizar somente uma janela, podemos combinar janelas longas e curtas.

| Severidade | Burn Rate | Janela longa | Janela curta |
|--------|--------|--------|--------|
| Crítica | 14,4x | 1 hora | 5 minutos |
| Alta | 6x | 6 horas | 30 minutos |
| Moderada | 3x | 24 horas | 2 horas |
| Preventiva | 1x | 3 dias | 6 horas |

Esses são exemplos de limiares para uma janela de SLO de 30 dias.

O alerta dispara quando ambas as janelas ultrapassam o limite correspondente.

Isso reduz alertas provocados por picos momentâneos e permite identificar degradações persistentes.

Em produção, também é necessário tratar ausência de dados, denominadores zerados, baixo volume de eventos e reinicialização dos contadores.

Referência: [Google SRE Workbook — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/).

---

## 7. Dimensionamento de capacidade com a Lei de Little

Agora vamos conectar SRE, concorrência, backpressure e arquitetura distribuída.

A Lei de Little estabelece que, em um sistema estável:

\[
L=\lambda W
\]

Onde:

| Variável | Significado |
|--------|--------|
| L | Quantidade média de operações no sistema |
| λ | Taxa média de chegada ou conclusão |
| W | Tempo médio de permanência no sistema |

Se precisamos processar 200 movimentos por segundo e cada processamento demora, em média, 500 ms:

\[
L=200\times0,5=100
\]

Precisamos sustentar, em média, 100 operações simultâneas em processamento, considerando essa fronteira do sistema.

### Simulador de dimensionamento de Workers

Entrada de movimentos  **/s**

> Exercício manual: varie o valor de 50 a 1000 (passo 50).

Duração média do processamento  **ms**

> Exercício manual: varie o valor de 100 a 3000 (passo 100).

Concorrência por pod

> Exercício manual: varie o valor de 5 a 100 (passo 5).

Pods disponíveis

> Exercício manual: varie o valor de 1 a 50 (passo 1).

Utilização-alvo  **%**

> Exercício manual: varie o valor de 50 a 90 (passo 5).

---

Concorrência média necessária

Pods estimados com margem

Capacidade teórica atual

Backlog adicional por minuto

Modelo idealizado. Não considera contenção, retries, variabilidade da latência, limites do banco ou degradação causada pelo aumento de concorrência.

Essa estimativa ajuda a estabelecer uma capacidade inicial, mas não substitui testes de carga.

Um engenheiro Sênior precisa considerar também o limite agregado de conexões do Aurora, throttling do DynamoDB, quotas de APIs externas e capacidade real de processamento.

---

## 8. Exercício de decisão arquitetural — nível Sênior

O sistema apresenta as seguintes condições:

| Indicador | Valor |
|--------|--------|
| Entrada | 400 mensagens/s |
| Capacidade de processamento | 250 mensagens/s |
| Backlog | 90.000 mensagens |
| CPU dos Workers | 35% |
| Utilização das conexões do Aurora | 92% |
| Error Budget consumido | 85% |
| Idade da mensagem mais antiga | 35 minutos |
| Prazo de reconciliação | 15 minutos |

O time propõe aumentar imediatamente de 10 para 30 pods utilizando KEDA.

**Qual decisão você defenderia na reunião técnica?**

Triplicar os pods imediatamente, pois a CPU está baixa.

Aumentar a concorrência de cada Worker para 100 operações.

Investigar a saturação do banco, reduzir o custo das operações e estabelecer limites seguros de escalabilidade.

Aumentar o prazo do SLO para 60 minutos e considerar o incidente resolvido.

[Ver solução comentada]

### Quanto tempo levaria para recuperar o backlog?

Mesmo após corrigir o gargalo, precisamos de capacidade superior à taxa de entrada.

Se o sistema passar a processar 500 mensagens/s enquanto continuam chegando 400 mensagens/s:

\[
Tempo=\frac{90.000}{500-400}
\]

\[
Tempo=900\ segundos=15\ minutos
\]

Se a capacidade for igual à entrada, o backlog não diminui.

---

## 9. Desafio prático de aprofundamento

Implemente um laboratório com um Worker .NET, OpenTelemetry, Prometheus e Grafana.

O Worker deve simular movimentos financeiros com diferentes tempos de processamento e falhas controladas.

### Critérios de aceitação

**Checklist de implementação**  /8

Para os testes de prazo, utilize `TimeProvider`, disponível no .NET 8, e `FakeTimeProvider`, do pacote `Microsoft.Extensions.TimeProvider.Testing`.

Assim, você consegue simular a passagem de 15 minutos instantaneamente, sem introduzir esperas reais nos testes automatizados.

---

## 10. Treino de comunicação técnica para Sênior

Imagine que seu gestor pergunte:

> Por que não podemos simplesmente aumentar a quantidade de pods para resolver o atraso?

Tente responder em até 30 segundos, apresentando evidência, risco, recomendação e resultado esperado.

Uma resposta de referência seria:

> Identificamos que a capacidade de processamento está limitada pelo banco de dados, que apresenta 92% de utilização das conexões. Aumentar os pods sem corrigir esse gargalo pode elevar a contenção e piorar o atraso. Recomendo otimizar as operações no banco, estabelecer limites de concorrência e validar a capacidade com testes de carga. Nosso objetivo é recuperar o backlog sem comprometer a integridade financeira.

Essa capacidade de traduzir um problema técnico em impacto operacional é um diferencial importante na evolução para Sênior.

---

## Principal aprendizado

| Engenheiro Pleno | Engenheiro Sênior |
|--------|--------|
| Monitora CPU e memória | Define indicadores orientados ao negócio |
| Implementa autoscaling | Avalia a capacidade do sistema inteiro |
| Configura alertas | Estabelece alertas baseados em SLOs |
| Corrige erros | Gerencia riscos e orçamentos de falhas |
| Otimiza componentes | Otimiza o resultado global |
| Implementa requisitos | Questiona e negocia requisitos de confiabilidade |

**Confiabilidade não é ausência absoluta de falhas. É a capacidade de entregar resultados previsíveis, dentro de limites conhecidos, mesmo diante de falhas.**

### Material complementar

- [Google SRE — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Google SRE — Error Budget Policy](https://sre.google/workbook/error-budget-policy/)
- [Microsoft — Métricas no .NET](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/metrics-instrumentation)
- [AWS Well-Architected — Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)

**Próxima sessão — Testes avançados em sistemas distribuídos:** Testcontainers, testes determinísticos com `TimeProvider`, fault injection, testes de concorrência e validação de invariantes financeiras. Vamos estudar como comprovar que um sistema permanece consistente mesmo quando suas dependências falham.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](17-observabilidade-avancada-com-opentelemetry.md) · [Próxima](../testes-e-qualidade/19-testes-avancados-fault-injection-e-consistencia-em-sistemas-distribuidos.md)
