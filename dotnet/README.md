# Trilha .NET/C# — Pleno a Sênior

[Voltar ao início](../README.md) · [AWS](../aws/README.md)

29 sessões com explicações, decisões arquiteturais, trechos de código e desafios. Comece pelo assunto que precisa estudar ou siga a ordem cronológica.

## Por assunto

### Concorrência, CLR e performance

| Sessão | Assunto |
|---|---|
| 01 | [`async/await`, Thread Pool e escalabilidade](concorrencia-e-runtime/01-async-await-thread-pool-e-escalabilidade.md) |
| 04 | [Memória, GC e alocações no Hot Path](concorrencia-e-runtime/04-memoria-gc-e-alocacoes-no-hot-path.md) |
| 10 | [CLR, Thread Pool Starvation e diagnóstico de performance](concorrencia-e-runtime/10-clr-thread-pool-starvation-e-diagnostico-de-performance.md) |
| 15 | [Concorrência avançada e Backpressure com `Channel<T>`](concorrencia-e-runtime/15-concorrencia-avancada-e-backpressure-com-channel-t.md) |
| 16 | [Memória, GC e processamento eficiente com `Span<T>` e `ArrayPool<T>`](concorrencia-e-runtime/16-memoria-gc-e-processamento-eficiente-com-span-t-e-arraypool-t.md) |
| 23 | [CLR, Garbage Collector e gerenciamento avançado de memória](concorrencia-e-runtime/23-clr-garbage-collector-e-gerenciamento-avancado-de-memoria.md) |
| 24 | [Concorrência avançada e internals de async/await](concorrencia-e-runtime/24-concorrencia-avancada-e-internals-de-async-await.md) |

### Arquitetura, DDD e injeção de dependência

| Sessão | Assunto |
|---|---|
| 02 | [DI, lifetimes e concorrência](arquitetura-e-ddd/02-di-lifetimes-e-concorrencia.md) |
| 08 | [Arquitetura Hexagonal, Ports & Adapters e Testes de Contrato](arquitetura-e-ddd/08-arquitetura-hexagonal-ports-adapters-e-testes-de-contrato.md) |
| 14 | [DI, Captive Dependencies e concorrência em Workers](arquitetura-e-ddd/14-di-captive-dependencies-e-concorrencia-em-workers.md) |
| 20 | [DDD avançado, Aggregates e fronteiras de consistência](arquitetura-e-ddd/20-ddd-avancado-aggregates-e-fronteiras-de-consistencia.md) |
| 27 | [DDD avançado, invariantes e Aggregate Design](arquitetura-e-ddd/27-ddd-avancado-invariantes-e-aggregate-design.md) |

### Dados, EF Core e consistência distribuída

| Sessão | Assunto |
|---|---|
| 06 | [Transações, consistência e Transactional Outbox](dados-e-consistencia/06-transacoes-consistencia-e-transactional-outbox.md) |
| 11 | [EF Core em alta escala e otimização de consultas](dados-e-consistencia/11-ef-core-em-alta-escala-e-otimizacao-de-consultas.md) |
| 22 | [Performance avançada com EF Core e acesso a dados](dados-e-consistencia/22-performance-avancada-com-ef-core-e-acesso-a-dados.md) |
| 26 | [Consistência distribuída, Outbox, Inbox e Saga](dados-e-consistencia/26-consistencia-distribuida-outbox-inbox-e-saga.md) |
| 28 | [EF Core avançado e performance de acesso a dados](dados-e-consistencia/28-ef-core-avancado-e-performance-de-acesso-a-dados.md) |

### Resiliência, observabilidade e SRE

| Sessão | Assunto |
|---|---|
| 03 | [`HttpClient`, connection pooling e resiliência](resiliencia-e-operacao/03-httpclient-connection-pooling-e-resiliencia.md) |
| 05 | [Observabilidade, OpenTelemetry e diagnóstico de latência](resiliencia-e-operacao/05-observabilidade-opentelemetry-e-diagnostico-de-latencia.md) |
| 12 | [Resiliência avançada com Polly e HttpClient](resiliencia-e-operacao/12-resiliencia-avancada-com-polly-e-httpclient.md) |
| 13 | [ASP.NET Core em produção, Health Checks e Graceful Shutdown](resiliencia-e-operacao/13-asp-net-core-em-producao-health-checks-e-graceful-shutdown.md) |
| 17 | [Observabilidade avançada com OpenTelemetry](resiliencia-e-operacao/17-observabilidade-avancada-com-opentelemetry.md) |
| 18 | [SRE, SLOs, Error Budgets e confiabilidade em sistemas distribuídos](resiliencia-e-operacao/18-sre-slos-error-budgets-e-confiabilidade-em-sistemas-distribuidos.md) |
| 25 | [Resiliência avançada e prevenção de falhas em cascata](resiliencia-e-operacao/25-resiliencia-avancada-e-prevencao-de-falhas-em-cascata.md) |
| 29 | [Diagnóstico avançado de incidentes em produção](resiliencia-e-operacao/29-diagnostico-avancado-de-incidentes-em-producao.md) |

### Testes e qualidade

| Sessão | Assunto |
|---|---|
| 07 | [Testes de integração, concorrência e falhas distribuídas](testes-e-qualidade/07-testes-de-integracao-concorrencia-e-falhas-distribuidas.md) |
| 19 | [Testes avançados, Fault Injection e consistência em sistemas distribuídos](testes-e-qualidade/19-testes-avancados-fault-injection-e-consistencia-em-sistemas-distribuidos.md) |

### Segurança de APIs e microsserviços

| Sessão | Assunto |
|---|---|
| 09 | [Segurança avançada em ASP.NET Core — JWT, OAuth 2.0 e autorização](seguranca/09-seguranca-avancada-em-asp-net-core-jwt-oauth-2-0-e-autorizacao.md) |
| 21 | [Segurança avançada em ASP.NET Core e microsserviços](seguranca/21-seguranca-avancada-em-asp-net-core-e-microsservicos.md) |

## Ordem cronológica

| Sessão | Assunto |
|---|---|
| 01 | [`async/await`, Thread Pool e escalabilidade](concorrencia-e-runtime/01-async-await-thread-pool-e-escalabilidade.md) |
| 02 | [DI, lifetimes e concorrência](arquitetura-e-ddd/02-di-lifetimes-e-concorrencia.md) |
| 03 | [`HttpClient`, connection pooling e resiliência](resiliencia-e-operacao/03-httpclient-connection-pooling-e-resiliencia.md) |
| 04 | [Memória, GC e alocações no Hot Path](concorrencia-e-runtime/04-memoria-gc-e-alocacoes-no-hot-path.md) |
| 05 | [Observabilidade, OpenTelemetry e diagnóstico de latência](resiliencia-e-operacao/05-observabilidade-opentelemetry-e-diagnostico-de-latencia.md) |
| 06 | [Transações, consistência e Transactional Outbox](dados-e-consistencia/06-transacoes-consistencia-e-transactional-outbox.md) |
| 07 | [Testes de integração, concorrência e falhas distribuídas](testes-e-qualidade/07-testes-de-integracao-concorrencia-e-falhas-distribuidas.md) |
| 08 | [Arquitetura Hexagonal, Ports & Adapters e Testes de Contrato](arquitetura-e-ddd/08-arquitetura-hexagonal-ports-adapters-e-testes-de-contrato.md) |
| 09 | [Segurança avançada em ASP.NET Core — JWT, OAuth 2.0 e autorização](seguranca/09-seguranca-avancada-em-asp-net-core-jwt-oauth-2-0-e-autorizacao.md) |
| 10 | [CLR, Thread Pool Starvation e diagnóstico de performance](concorrencia-e-runtime/10-clr-thread-pool-starvation-e-diagnostico-de-performance.md) |
| 11 | [EF Core em alta escala e otimização de consultas](dados-e-consistencia/11-ef-core-em-alta-escala-e-otimizacao-de-consultas.md) |
| 12 | [Resiliência avançada com Polly e HttpClient](resiliencia-e-operacao/12-resiliencia-avancada-com-polly-e-httpclient.md) |
| 13 | [ASP.NET Core em produção, Health Checks e Graceful Shutdown](resiliencia-e-operacao/13-asp-net-core-em-producao-health-checks-e-graceful-shutdown.md) |
| 14 | [DI, Captive Dependencies e concorrência em Workers](arquitetura-e-ddd/14-di-captive-dependencies-e-concorrencia-em-workers.md) |
| 15 | [Concorrência avançada e Backpressure com `Channel<T>`](concorrencia-e-runtime/15-concorrencia-avancada-e-backpressure-com-channel-t.md) |
| 16 | [Memória, GC e processamento eficiente com `Span<T>` e `ArrayPool<T>`](concorrencia-e-runtime/16-memoria-gc-e-processamento-eficiente-com-span-t-e-arraypool-t.md) |
| 17 | [Observabilidade avançada com OpenTelemetry](resiliencia-e-operacao/17-observabilidade-avancada-com-opentelemetry.md) |
| 18 | [SRE, SLOs, Error Budgets e confiabilidade em sistemas distribuídos](resiliencia-e-operacao/18-sre-slos-error-budgets-e-confiabilidade-em-sistemas-distribuidos.md) |
| 19 | [Testes avançados, Fault Injection e consistência em sistemas distribuídos](testes-e-qualidade/19-testes-avancados-fault-injection-e-consistencia-em-sistemas-distribuidos.md) |
| 20 | [DDD avançado, Aggregates e fronteiras de consistência](arquitetura-e-ddd/20-ddd-avancado-aggregates-e-fronteiras-de-consistencia.md) |
| 21 | [Segurança avançada em ASP.NET Core e microsserviços](seguranca/21-seguranca-avancada-em-asp-net-core-e-microsservicos.md) |
| 22 | [Performance avançada com EF Core e acesso a dados](dados-e-consistencia/22-performance-avancada-com-ef-core-e-acesso-a-dados.md) |
| 23 | [CLR, Garbage Collector e gerenciamento avançado de memória](concorrencia-e-runtime/23-clr-garbage-collector-e-gerenciamento-avancado-de-memoria.md) |
| 24 | [Concorrência avançada e internals de async/await](concorrencia-e-runtime/24-concorrencia-avancada-e-internals-de-async-await.md) |
| 25 | [Resiliência avançada e prevenção de falhas em cascata](resiliencia-e-operacao/25-resiliencia-avancada-e-prevencao-de-falhas-em-cascata.md) |
| 26 | [Consistência distribuída, Outbox, Inbox e Saga](dados-e-consistencia/26-consistencia-distribuida-outbox-inbox-e-saga.md) |
| 27 | [DDD avançado, invariantes e Aggregate Design](arquitetura-e-ddd/27-ddd-avancado-invariantes-e-aggregate-design.md) |
| 28 | [EF Core avançado e performance de acesso a dados](dados-e-consistencia/28-ef-core-avancado-e-performance-de-acesso-a-dados.md) |
| 29 | [Diagnóstico avançado de incidentes em produção](resiliencia-e-operacao/29-diagnostico-avancado-de-incidentes-em-producao.md) |

## Referências oficiais

- [Microsoft Learn — .NET](https://learn.microsoft.com/dotnet/)
- [ASP.NET Core](https://learn.microsoft.com/aspnet/core/)
- [EF Core](https://learn.microsoft.com/ef/core/)
- [OpenTelemetry .NET](https://opentelemetry.io/docs/languages/dotnet/)

Os exemplos são educacionais, não sistemas completos prontos para produção.
