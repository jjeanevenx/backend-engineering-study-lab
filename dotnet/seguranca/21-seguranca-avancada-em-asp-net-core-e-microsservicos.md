# Treino .NET/C# — Sessão 21: Segurança avançada em ASP.NET Core e microsserviços

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../arquitetura-e-ddd/20-ddd-avancado-aggregates-e-fronteiras-de-consistencia.md) · [Próxima](../dados-e-consistencia/22-performance-avancada-com-ef-core-e-acesso-a-dados.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

03/12/2026 · Nível: Pleno avançado → Sênior · 30 minutos · .NET 8+ · Keycloak · OAuth 2.0 · JWT · AWS

**Objetivo:** desenvolver APIs seguras, implementar autorização granular, proteger recursos financeiros contra acessos indevidos e estabelecer fronteiras de confiança entre microsserviços.

Na sessão anterior, estudamos DDD, agregados e fronteiras de consistência. Hoje vamos estudar outra fronteira fundamental: a de segurança.

A pergunta central desta sessão é: **um usuário corretamente autenticado pode comprometer a segurança de uma aplicação?**

Sim. Autenticação válida não implica autorização para acessar qualquer recurso.

## 1. Cenário: vulnerabilidade em uma API financeira

Considere uma API responsável por disponibilizar contratos de empréstimos consignados para instituições financeiras.

A arquitetura utiliza ASP.NET Core, Keycloak, EKS, Aurora MySQL, DynamoDB e SQS.

As três camadas de segurança precisam ser consideradas independentemente.

Um desenvolvedor implementa o seguinte endpoint:

```csharp
[Authorize]
[HttpGet("contracts/{id:guid}")]
public async Task<IActionResult> GetContract(
    Guid id,
    CancellationToken ct)
{
    var contract = await repository.GetByIdAsync(id, ct);

    return contract is null
        ? NotFound()
        : Ok(contract);
}
```

O endpoint exige autenticação. Entretanto, não verifica se o contrato pertence à instituição financeira associada ao usuário.

Um cliente autenticado da instituição A poderia acessar contratos da instituição B caso obtivesse seus identificadores.

Essa vulnerabilidade é conhecida como **BOLA — Broken Object Level Authorization**, também associada ao conceito de IDOR.

Utilizar GUIDs em vez de identificadores sequenciais dificulta a descoberta de recursos, mas não corrige a vulnerabilidade.

---

## 2. Autenticação, autorização e isolamento

| Conceito | Pergunta respondida |
|--------|--------|
| Authentication | Quem está realizando a operação? |
| Authorization | Quais operações essa identidade pode executar? |
| Resource Authorization | Essa identidade pode acessar este recurso específico? |
| Tenant Isolation | Os dados estão restritos à organização correta? |
| Auditing | Quem realizou determinada operação e quando? |

Um sistema financeiro precisa considerar todas essas dimensões.

O atributo `[Authorize]`, isoladamente, normalmente garante apenas que a identidade satisfaz a política de autorização padrão, que exige autenticação.

---

## 3. OAuth 2.0, OpenID Connect e JWT

Esses conceitos frequentemente são confundidos.

| Tecnologia | Responsabilidade |
|--------|--------|
| OAuth 2.0 | Framework de autorização |
| OpenID Connect | Camada de identidade sobre OAuth 2.0 |
| JWT | Formato de representação de tokens |
| Keycloak | Identity Provider e Authorization Server |
| Bearer Token | Credencial utilizável por quem a possui |

JWT não é um protocolo de autenticação e não é necessariamente criptografado.

### Estrutura de um JWT

```svg


![Diagrama da sessão 21](../assets/session-21-1.svg)


```

Estrutura típica de um JWT assinado no formato JWS compacto.

Exemplo de payload:

```json
{
  "iss": "https://identity.example.com/realms/financial",
  "sub": "user-123",
  "aud": "contracts-api",
  "azp": "financial-portal",
  "tenant_id": "institution-001",
  "scope": "contracts.read contracts.write",
  "exp": 1796300000
}
```

| Claim | Finalidade |
|--------|--------|
| `iss` | Emissor do token |
| `sub` | Identificador do sujeito |
| `aud` | Destinatário esperado |
| `exp` | Expiração |
| `nbf` | Momento a partir do qual o token é válido |
| `azp` | Parte autorizada, quando presente |
| `scope` | Permissões delegadas |
| `tenant_id` | Claim customizada de identificação da organização |

**Atenção:** Base64Url é codificação, não criptografia. Não coloque CPF, senhas, credenciais ou informações bancárias sensíveis no payload sem uma necessidade e proteção adequadas.

---

## 4. Configuração segura do JWT Bearer no ASP.NET Core

Instale uma versão do pacote compatível com o framework utilizado:

```bash
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
```

Configure a autenticação:

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

builder.Services
    .AddAuthentication(
        JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority =
            builder.Configuration["Keycloak:Authority"];

        options.Audience = "contracts-api";

        options.RequireHttpsMetadata = true;

        options.MapInboundClaims = false;

        options.TokenValidationParameters = new()
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            RequireSignedTokens = true,
            RequireExpirationTime = true,

            ClockSkew = TimeSpan.FromSeconds(30),

            ValidAlgorithms =
            [
                SecurityAlgorithms.RsaSha256
            ],

            NameClaimType = "sub"
        };
    });
```

Configure o pipeline:

```csharp
app.UseAuthentication();

app.UseAuthorization();

app.MapControllers();
```

O algoritmo RS256 foi escolhido como premissa didática. Ele deve corresponder à configuração efetiva do Keycloak.

### O que precisa ser validado?

| Validação | Risco mitigado |
|--------|--------|
| Assinatura | Token adulterado ou não confiável |
| Issuer | Token emitido por autoridade indevida |
| Audience | Token destinado a outra API |
| Lifetime | Token expirado ou ainda não válido |
| Algoritmo | Aceitação de algoritmos não autorizados |
| HTTPS | Interceptação de credenciais em trânsito |

O middleware pode utilizar os metadados OpenID Connect e as chaves públicas disponibilizadas pelo provedor de identidade, evitando a necessidade de consultar o Keycloak a cada requisição.

---

## 5. Authorization Policies: RBAC e ABAC

Existem diferentes modelos de autorização.

| Modelo | Base da decisão | Exemplo |
|--------|--------|--------|
| RBAC | Roles | Administrador, operador, auditor |
| ABAC | Atributos | Instituição, departamento, região |
| Scope-based | Permissões delegadas | `contracts.read` |
| Resource-based | Recurso específico | Contrato pertencente ao tenant |

Em sistemas financeiros complexos, normalmente é necessário combinar esses modelos.

### Definindo uma política por escopo

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("Contracts.Read", policy =>
    {
        policy.RequireAuthenticatedUser();

        policy.RequireClaim("tenant_id");

        policy.RequireAssertion(context =>
            context.User
                .FindAll("scope")
                .SelectMany(claim =>
                    claim.Value.Split(
                        ' ',
                        StringSplitOptions.RemoveEmptyEntries))
                .Contains(
                    "contracts.read",
                    StringComparer.Ordinal));
    });
});
```

Aplicação:

```csharp
[Authorize(Policy = "Contracts.Read")]
[HttpGet("contracts/{id:guid}")]
public async Task<IActionResult> GetContract(
    Guid id,
    CancellationToken ct)
{
    // Consulta e autorização do recurso.
}
```

Essa política verifica se o usuário possui permissão de leitura e uma claim de tenant.

Entretanto, ainda não garante que o contrato solicitado pertence ao tenant correto.

---

## 6. Resource-Based Authorization

O ASP.NET Core permite criar regras de autorização que recebem o próprio recurso como parâmetro.

### Definindo um requisito

```csharp
using Microsoft.AspNetCore.Authorization;

public sealed class SameTenantRequirement
    : IAuthorizationRequirement;
```

### Implementando o Authorization Handler

```csharp
public sealed class SameTenantHandler
    : AuthorizationHandler<
        SameTenantRequirement,
        LoanContract>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        SameTenantRequirement requirement,
        LoanContract resource)
    {
        var tenantId = context.User
            .FindFirst("tenant_id")?.Value;

        if (!string.IsNullOrWhiteSpace(tenantId) &&
            string.Equals(
                tenantId,
                resource.TenantId,
                StringComparison.Ordinal))
        {
            context.Succeed(requirement);
        }

        return Task.CompletedTask;
    }
}
```

Registro no container de DI:

```csharp
builder.Services.AddSingleton<
    IAuthorizationHandler,
    SameTenantHandler>();
```

O Singleton é adequado nesse exemplo porque o handler não possui estado mutável nem dependências Scoped.

Se o handler precisar utilizar um `DbContext`, será necessário rever seu lifetime.

### Utilização no endpoint

```csharp
var result = await authorizationService.AuthorizeAsync(
    User,
    contract,
    new SameTenantRequirement());

if (!result.Succeeded)
    return Forbid();
```

Essa abordagem permite proteger recursos específicos e centralizar regras de autorização.

Contudo, em aplicações multi-tenant, também devemos impedir que dados de outras instituições sejam carregados desnecessariamente.

---

## 7. Defesa em profundidade: isolamento na camada de dados

Uma abordagem mais segura é restringir a consulta ao tenant desde o início.

```csharp
public async Task<LoanContract?> GetByIdAsync(
    Guid contractId,
    string tenantId,
    CancellationToken ct)
{
    return await db.LoanContracts
        .AsNoTracking()
        .SingleOrDefaultAsync(
            contract =>
                contract.Id == contractId &&
                contract.TenantId == tenantId,
            ct);
}
```

O endpoint passa a utilizar a identidade validada:

```csharp
[Authorize(Policy = "Contracts.Read")]
[HttpGet("contracts/{id:guid}")]
public async Task<IActionResult> GetContract(
    Guid id,
    CancellationToken ct)
{
    var tenantId = User.FindFirst("tenant_id")?.Value;

    if (string.IsNullOrWhiteSpace(tenantId))
        return Forbid();

    var contract = await repository.GetByIdAsync(
        id,
        tenantId,
        ct);

    if (contract is null)
        return NotFound();

    return Ok(ContractResponse.From(contract));
}
```

O `tenantId` é obtido do token validado, não de um parâmetro arbitrário enviado pelo consumidor.

A configuração do Identity Provider também precisa garantir que essa claim represente uma associação legítima entre o sujeito e a instituição.

### Global Query Filters no EF Core

Outra camada de proteção pode ser implementada no próprio contexto:

```csharp
public sealed class FinancialDbContext(
    DbContextOptions<FinancialDbContext> options,
    ITenantContext tenantContext)
    : DbContext(options)
{
    public string CurrentTenantId =>
        tenantContext.RequiredTenantId;

    public DbSet<LoanContract> LoanContracts =>
        Set<LoanContract>();

    protected override void OnModelCreating(
        ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<LoanContract>()
            .HasQueryFilter(contract =>
                contract.TenantId == CurrentTenantId);
    }
}
```

O `ITenantContext` deve ser resolvido de maneira confiável e falhar quando não houver um tenant válido.

### Limitações importantes

Global Query Filters não constituem uma fronteira de segurança completa. Eles podem ser desabilitados com `IgnoreQueryFilters()`, não validam automaticamente todas as escritas e não protegem todos os caminhos de acesso direto ao banco.

Além disso, o uso de `DbContext` pooling exige cuidado especial com o estado associado ao tenant, pois instâncias do contexto podem ser reutilizadas.

Para operações críticas, considere também constraints, chaves compostas por tenant, privilégios de banco e isolamento físico quando necessário.

---

## 8. Laboratório interativo: simulador de autorização

Considere um endpoint de consulta de contratos. Altere as condições abaixo para observar o resultado esperado.

### Security Authorization Pipeline

Configure as condições de uma requisição HTTP.

**Validação da identidade**

- [ ] Assinatura válida (Current selection unavailable.)

- [ ] Issuer confiável (Current selection unavailable.)

- [ ] Audience correta (Current selection unavailable.)

- [ ] Token dentro da validade (Current selection unavailable.)

---

**Validação da autorização**

- [ ] Possui scope contracts.read (Current selection unavailable.)

- [ ] Contrato pertence ao tenant (Current selection unavailable.)

- [ ] Contrato existe (Current selection unavailable.)

---

Resposta HTTP esperada

Retornar `404` para um recurso de outro tenant pode reduzir a exposição de informações sobre sua existência. Essa é uma decisão de segurança da API, não uma exigência universal do protocolo HTTP.

---

## 9. Segurança entre microsserviços

Imagine o seguinte fluxo:

Um antipadrão comum é assumir que qualquer requisição originada dentro da rede do EKS é confiável.

A rede interna não deve ser considerada uma fronteira de confiança suficiente.

### OAuth 2.0 Client Credentials

Para comunicação máquina a máquina, podemos utilizar o fluxo Client Credentials.

Nesse modelo, um serviço obtém um access token representando sua própria identidade.

```text
grant_type=client_credentials
client_id=reconciliation-worker
scope=contracts.read
```

A autenticação do cliente deve utilizar um mecanismo seguro configurado no Authorization Server.

| Fluxo | Aplicação |
|--------|--------|
| Authorization Code + PKCE | Aplicações com usuários |
| Client Credentials | Comunicação máquina a máquina |
| Token Exchange | Obtenção de token apropriado para outro contexto, quando suportado |
| Refresh Token | Renovação de acesso conforme o fluxo e a política do provedor |

Não encaminhe indiscriminadamente o token original do usuário para todos os microsserviços.

Cada API deve validar sua própria audience. Quando a identidade do usuário precisa ser preservada em chamadas downstream, considere delegação ou Token Exchange, conforme a arquitetura e o suporte do provedor.

### Identidades na AWS

| Comunicação | Mecanismo recomendado |
|--------|--------|
| EKS → SQS | IAM Role via EKS Pod Identity ou IRSA |
| EKS → DynamoDB | IAM Role com menor privilégio |
| Lambda → S3 | Execution Role |
| Microsserviço → API | OAuth 2.0 e, quando necessário, mTLS |
| Aplicação → Secrets Manager | Identidade IAM da workload |

Evite armazenar access keys permanentes da AWS em arquivos de configuração, imagens Docker ou variáveis compartilhadas entre aplicações.

---

## 10. Segurança avançada em processamento assíncrono

Considere uma API que recebe uma solicitação de amortização, valida o JWT e publica uma mensagem no SQS.

O Worker poderá processar essa mensagem horas depois, quando o token original já estiver expirado.

**Devemos transportar o JWT do usuário dentro da mensagem?**

Normalmente, não.

Uma alternativa é persistir a solicitação autorizada e transportar o identificador da operação com o contexto necessário.

```csharp
public sealed record PaymentRequestedV1(
    Guid OperationId,
    Guid ContractId,
    string TenantId,
    string RequestedBy,
    decimal Amount,
    DateTimeOffset RequestedAt);
```

O Worker utiliza sua própria identidade de serviço e verifica o contexto da operação.

Entretanto, os campos `TenantId` e `RequestedBy` de uma mensagem não constituem, isoladamente, prova de autorização.

É necessário controlar quais produtores podem publicar na fila, verificar a origem lógica da solicitação e consultar o registro persistente da operação quando a criticidade exigir.

Também é importante decidir se a autorização deve ser avaliada somente no momento da solicitação ou novamente antes da execução. Isso depende das regras de negócio, revogações e riscos associados à operação.

---

## 11. Segurança e resiliência: o que acontece quando o Keycloak fica indisponível?

Esse é um problema relevante para arquiteturas distribuídas.

| Estratégia | Consequência |
|--------|--------|
| Consultar o Keycloak em toda requisição | Dependência direta da disponibilidade do provedor |
| Validar JWT localmente | Reduz dependência síncrona |
| Manter chaves públicas em cache | Permite validar tokens conhecidos durante determinadas indisponibilidades |
| Aceitar tokens sem validação | Compromete a segurança |
| Utilizar tokens de longa duração | Amplia a janela de exposição após comprometimento |

Quando o ASP.NET Core possui os metadados e as chaves necessárias em cache, pode continuar validando determinados tokens sem consultar o Keycloak.

Porém, uma nova instância sem cache, uma chave desconhecida ou a necessidade de atualização dos metadados pode impedir a autenticação durante a indisponibilidade.

A aplicação deve falhar de maneira segura, sem desabilitar validações para preservar disponibilidade.

Esse princípio é conhecido como **Fail Closed**.

### Revogação de tokens

Um JWT validado localmente pode permanecer utilizável até sua expiração, mesmo após determinadas revogações no provedor.

Para operações críticas, considere access tokens de curta duração, introspecção quando apropriada, verificações adicionais de autorização e mecanismos específicos de revogação.

---

## 12. Exercício de decisão arquitetural — nível Sênior

Durante uma revisão de segurança, você identifica as seguintes condições:

| Indicador | Situação |
|--------|--------|
| Instituições financeiras | 150 |
| Contratos ativos | 8 milhões |
| Autenticação | JWT via Keycloak |
| Autorização | `[Authorize]` |
| Identificador dos contratos | GUID |
| Banco de dados | Compartilhado entre tenants |
| Filtro por tenant | Implementado apenas no frontend |
| Comunicação interna | Sem autenticação entre serviços |

O time argumenta que a solução é segura porque os usuários precisam estar autenticados e os identificadores dos contratos são difíceis de descobrir.

**Qual decisão você defenderia durante a revisão?**

Aprovar a solução, pois GUIDs e JWT impedem acessos indevidos.

Aumentar a complexidade dos identificadores dos contratos.

Implementar autorização por recurso, isolamento de tenant no backend e identidade entre serviços.

Adicionar criptografia ao JWT sem modificar a autorização da API.

[Ver solução comentada]

---

## 13. Testes de segurança com xUnit

Na sessão 19, estudamos testes orientados a invariantes. Agora vamos aplicar o mesmo princípio à segurança.

Uma invariante fundamental de um sistema multi-tenant é:

**Nenhuma instituição pode acessar ou modificar recursos de outra instituição sem uma autorização explícita.**

Exemplo de teste de integração:

```csharp
[Fact]
public async Task GetContract_FromAnotherTenant_ShouldReturn404()
{
    var contract = await SeedContractAsync(
        tenantId: "institution-B");

    using var client = CreateAuthenticatedClient(
        tenantId: "institution-A",
        scopes: ["contracts.read"]);

    var response = await client.GetAsync(
        $"/contracts/{contract.Id}");

    Assert.Equal(
        HttpStatusCode.NotFound,
        response.StatusCode);
}
```

Os métodos auxiliares representam a infraestrutura de testes utilizando `WebApplicationFactory` e um banco de dados de teste.

Se a autenticação for substituída por um handler de teste, esse cenário valida a autorização, mas não a validação criptográfica do JWT. Para validar ambas, mantenha também testes com tokens assinados e configurações reais de validação.

### Matriz de testes obrigatórios

| Cenário | Resultado esperado |
|--------|--------|
| Requisição sem token | 401 |
| Token expirado | 401 |
| Assinatura inválida | 401 |
| Audience incorreta | 401 |
| Issuer incorreto | 401 |
| Token sem scope necessário | 403 |
| Token sem tenant obrigatório | 403 |
| Contrato de outro tenant | 404 |
| Contrato do próprio tenant | 200 |
| Alteração de contrato de outro tenant | Bloqueada |
| Tenant forjado no corpo da requisição | Sem elevação de privilégios |

Os códigos HTTP refletem as decisões adotadas nesta implementação didática.

---

## 14. Desafio prático de aprofundamento

Implemente uma API multi-tenant utilizando .NET 8, ASP.NET Core, Keycloak, EF Core, MySQL e xUnit.

Utilize dois tenants, três perfis de acesso e permissões independentes de leitura, escrita e auditoria.

**Progresso do laboratório**

## %

de 10 critérios concluídos.

### Desafio adicional — Threat Modeling com STRIDE

Analise a arquitetura do laboratório utilizando o modelo STRIDE.

| Ameaça | Exemplo no sistema | Mitigação possível |
|--------|--------|--------|
| Spoofing | Identidade falsificada | Validação de tokens |
| Tampering | Mensagem adulterada | Integridade e controle de acesso |
| Repudiation | Negação de operação financeira | Auditoria persistente |
| Information Disclosure | Exposição de contratos | Isolamento de tenant |
| Denial of Service | Saturação da API | Rate limiting e limites de recursos |
| Elevation of Privilege | Operador executando ações administrativas | Policies e menor privilégio |

O objetivo é identificar ameaças antes da implementação, em vez de depender exclusivamente de correções após incidentes.

---

## 15. Treino de comunicação técnica

Imagine que sua liderança pergunte:

*Por que precisamos investir em autorização granular se já utilizamos Keycloak e todas as APIs exigem JWT?*

Tente responder em até 30 segundos, apresentando o risco, a solução e o benefício para o negócio.

**Resposta de referência:**

> O Keycloak comprova a identidade do usuário, mas não garante automaticamente que ele pode acessar qualquer contrato. Sem autorização por recurso e isolamento de tenant, um usuário legítimo pode acessar informações de outra instituição. Recomendo aplicar políticas de autorização, filtros na persistência e testes de isolamento. Isso reduz o risco de exposição de dados financeiros e fortalece nossa conformidade e segurança operacional.

---

## 16. Evolução de Pleno para Sênior

| Engenheiro Pleno | Engenheiro Sênior |
|--------|--------|
| Implementa JWT | Define fronteiras de confiança |
| Utiliza `[Authorize]` | Modela políticas de autorização |
| Configura roles | Combina RBAC, ABAC e autorização por recurso |
| Protege endpoints | Protege todo o fluxo de dados |
| Utiliza credenciais | Gerencia identidades de workloads |
| Testa usuários autenticados | Testa violações de isolamento |
| Corrige vulnerabilidades | Realiza Threat Modeling |
| Prioriza disponibilidade | Equilibra segurança, disponibilidade e risco |

## Material complementar

**Microsoft — JWT Bearer Authentication**

Configuração e validação de access tokens.

[Estudar documentação](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication)

---

**Microsoft — Resource-Based Authorization**

Autorização baseada em recursos específicos.

[Estudar documentação](https://learn.microsoft.com/en-us/aspnet/core/security/authorization/resourcebased)

---

**OWASP — API Security Top 10**

Principais riscos de segurança em APIs, incluindo BOLA.

[Estudar documentação](https://owasp.org/API-Security/)

---

**Keycloak — Server Administration Guide**

Clients, roles, scopes e gerenciamento de identidades.

[Estudar documentação](https://www.keycloak.org/docs/latest/server_admin/)

---

**AWS — EKS Pod Identity**

Identidade e permissões IAM para workloads Kubernetes.

[Estudar documentação](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

Os exemplos desta sessão utilizam uma arquitetura financeira hipotética, .NET 8 como baseline e Keycloak com tokens RS256. Os trechos são didáticos e não foram executados contra um ambiente real.

**Principal aprendizado:** autenticação estabelece identidade; autorização estabelece limites; isolamento protege os dados. Uma arquitetura segura precisa garantir os três, independentemente da origem da requisição.

---

**Próxima sessão — Performance avançada de EF Core e acesso a dados:** Change Tracker, compiled queries, connection pooling, N+1, índices compostos, execution plans, paginação por cursor e processamento em lote. Vamos analisar como diagnosticar e otimizar consultas financeiras sobre tabelas com dezenas de milhões de registros, sem comprometer a consistência transacional.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../arquitetura-e-ddd/20-ddd-avancado-aggregates-e-fronteiras-de-consistencia.md) · [Próxima](../dados-e-consistencia/22-performance-avancada-com-ef-core-e-acesso-a-dados.md)
