<div align="center">

# Backend Engineering Study Lab

**Engenharia de software além da implementação.**  
Arquitetura, sistemas distribuídos, confiabilidade, segurança e excelência técnica com .NET/C# e AWS.

[Trilha .NET/C#](dotnet/README.md) · [AWS Developer Associate — DVA-C03](aws/dva-c03/README.md) · [AWS Developer Associate — acervo DVA-C02](aws/dva-c02/README.md) · [AWS Solutions Architect Associate](aws/saa-c03/README.md)

</div>

---

## Sobre o projeto

O **Backend Engineering Study Lab** é uma biblioteca de estudos técnicos voltada a profissionais que desejam aprofundar seus conhecimentos em engenharia de software backend, evoluir do nível Pleno ao Sênior e desenvolver capacidade de tomar decisões arquiteturais fundamentadas.

A proposta vai além da sintaxe de uma linguagem ou da memorização de serviços cloud: conectar conceitos, práticas de engenharia e decisões do mundo real. Cada sessão explora problemas comuns de sistemas modernos, como concorrência, consistência distribuída, tolerância a falhas, escalabilidade, observabilidade e segurança.

> **English overview:** A practical learning repository for intermediate and senior backend engineers, covering .NET/C#, distributed systems, software architecture and AWS certification preparation. The .NET track is in Brazilian Portuguese; AWS practice sessions are in English.

## Trilhas de aprendizado

| Trilha | O que você vai desenvolver | Sessões | Acesso |
| :--- | :--- | :---: | :--- |
| **.NET/C# — Pleno a Sênior** | Engenharia backend, arquitetura, performance, segurança e confiabilidade | 29 | [Explorar trilha](dotnet/README.md) |
| **AWS Developer — Associate (DVA-C03)** | Desenvolvimento, integração e segurança de aplicações na AWS, conforme o exame atual | 1 | [Explorar práticas](aws/dva-c03/README.md) |
| **AWS Developer — Associate (DVA-C02, acervo)** | Desenvolvimento, implantação e integração de aplicações na AWS | 11 | [Explorar práticas](aws/dva-c02/README.md) |
| **AWS Solutions Architect — Associate (SAA-C03)** | Arquiteturas resilientes, seguras, escaláveis e eficientes | 11 | [Explorar práticas](aws/saa-c03/README.md) |

**Total: 52 sessões publicadas.** Este é um projeto em evolução, com novas lições incorporadas à medida que os estudos avançam.

## .NET/C# — mapa de competências

Explore por domínio técnico ou siga a [sequência cronológica completa](dotnet/README.md#ordem-cronológica).

| Domínio | Principais tópicos |
| :--- | :--- |
| [Concorrência, CLR e performance](dotnet/concorrencia-e-runtime/README.md) | async/await, Thread Pool, backpressure, Channels, Garbage Collector, Span e ArrayPool |
| [Arquitetura e DDD](dotnet/arquitetura-e-ddd/README.md) | Dependency Injection, lifetimes, Ports & Adapters, Aggregates, invariantes e fronteiras de consistência |
| [Dados e consistência](dotnet/dados-e-consistencia/README.md) | EF Core, otimização de consultas, transações, concorrência otimista, Outbox, Inbox e Saga |
| [Resiliência e operação](dotnet/resiliencia-e-operacao/README.md) | HttpClient, Polly, health checks, graceful shutdown, OpenTelemetry, SLOs e error budgets |
| [Testes e qualidade](dotnet/testes-e-qualidade/README.md) | xUnit, Testcontainers, testes de integração, fault injection e consistência sob falhas |
| [Segurança](dotnet/seguranca/README.md) | JWT, OAuth 2.0, autenticação, autorização e proteção de microsserviços |

### Resultados esperados

Ao aplicar os conteúdos em projetos de estudo, você deverá ser capaz de:

- Diagnosticar gargalos de CPU, memória e I/O antes de propor otimizações.
- Modelar regras de negócio e consistência sem introduzir complexidade desnecessária.
- Projetar APIs e workers resilientes, com processamento idempotente, controle de concorrência e observabilidade.
- Avaliar trade-offs entre desempenho, custo, segurança, manutenção e confiabilidade.
- Definir estratégias de testes capazes de verificar comportamentos, e não apenas cobertura de código.

## AWS — mapa de certificações

> **Atualização da certificação (dezembro de 2026):** a AWS encerrou o DVA-C02 em 30/11/2026 e adotou o DVA-C03 em 01/12/2026. As 11 práticas DVA-C02 permanecem disponíveis para revisão de fundamentos, mas não cobrem integralmente o exame atual. Para se preparar, consulte o [guia oficial DVA-C03](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/) e o [comparativo entre as versões](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

As práticas são organizadas por certificação e por tema. Os cenários exigem análise de alternativas, identificação de restrições e justificativa da decisão técnica.

| Área | Serviços e conceitos abordados |
| :--- | :--- |
| **Compute** | AWS Lambda, Amazon EKS, concorrência, cold starts e processamento assíncrono |
| **Mensageria e eventos** | Amazon SQS, SNS, EventBridge, Kinesis, MSK e Step Functions |
| **Dados e persistência** | DynamoDB, transações condicionais, Aurora, RDS Proxy e recuperação de desastres |
| **Rede e arquitetura** | Amazon VPC, Security Groups, Network ACLs, Route 53, PrivateLink e alta disponibilidade |
| **Segurança e confiabilidade** | IAM, Secrets Manager, arquitetura multi-account, RTO/RPO e tolerância a falhas |

[Consultar todas as práticas AWS por ordem de estudo →](aws/README.md)

## Estrutura do repositório

```text
backend-engineering-study-lab/
├── README.md
├── CONTRIBUTING.md
├── dotnet/
│   ├── README.md
│   ├── concorrencia-e-runtime/
│   ├── arquitetura-e-ddd/
│   ├── dados-e-consistencia/
│   ├── resiliencia-e-operacao/
│   ├── testes-e-qualidade/
│   └── seguranca/
└── aws/
    ├── README.md
    ├── dva-c02/
    ├── dva-c03/
    └── saa-c03/
```

Cada trilha possui um índice, e as categorias reúnem sessões relacionadas. Os arquivos numerados permitem acompanhar a progressão e consultar um assunto específico sem precisar percorrer todo o repositório.

## Método de estudo recomendado

1. **Compreenda:** leia o objetivo, o cenário e os fundamentos da sessão.
2. **Pratique:** implemente os exemplos ou resolva os exercícios antes de consultar a solução comentada.
3. **Valide:** teste casos de sucesso, falhas, limites, concorrência e comportamento em condições realistas.
4. **Justifique:** registre por que uma solução foi escolhida, quais alternativas foram descartadas e quais trade-offs permanecem.
5. **Revise:** retome temas anteriores e aplique o aprendizado em um novo problema.

Para as práticas AWS, tente responder às questões sem consultar a solução. Se utilizar recursos cloud, configure alertas de orçamento e remova os recursos após os laboratórios.

## Referências oficiais

- [Microsoft Learn — .NET](https://learn.microsoft.com/dotnet/)
- [ASP.NET Core](https://learn.microsoft.com/aspnet/core/)
- [Entity Framework Core](https://learn.microsoft.com/ef/core/)
- [OpenTelemetry — .NET](https://opentelemetry.io/docs/languages/dotnet/)
- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Certified Developer — Associate — guia atual DVA-C03](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/)
- [AWS Certified Developer — Associate](https://aws.amazon.com/certification/certified-developer-associate/)
- [AWS Certified Solutions Architect — Associate](https://aws.amazon.com/certification/certified-solutions-architect-associate/)

## Contribuições e qualidade do conteúdo

Sugestões de temas, melhorias nas explicações e correções técnicas são bem-vindas. Consulte as [diretrizes de contribuição](CONTRIBUTING.md) para preservar a organização e a qualidade do acervo.

O conteúdo é educacional, com cenários fictícios, e foi desenvolvido com assistência de IA e adaptado para Markdown. Os trechos de código são exemplos didáticos e não foram todos executados ou compilados. Alguns diagramas e simuladores foram convertidos em recursos estáticos. Verifique os requisitos, versões e limites dos serviços na documentação oficial antes de utilizar qualquer recomendação em produção.

As questões de certificação são práticas independentes, não oficiais, e não reproduzem exames reais. Este projeto não possui afiliação com a Microsoft ou a AWS.

---

<div align="center">

**Estudar. Praticar. Validar. Evoluir.**

Mantido por [@jjeanevenx](https://github.com/jjeanevenx).

</div>
