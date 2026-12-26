# Treino .NET/C# — Sessão 9: Segurança avançada em ASP.NET Core — JWT, OAuth 2.0 e autorização

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../arquitetura-e-ddd/08-arquitetura-hexagonal-ports-adapters-e-testes-de-contrato.md) · [Próxima](../concorrencia-e-runtime/10-clr-thread-pool-starvation-e-diagnostico-de-performance.md)

> Material de estudo; exemplos fictícios e trechos didáticos. Consulte documentação oficial para versões e limites atuais. Simuladores interativos foram adaptados ao formato estático do GitHub.

**Nível:** Pleno avançado → Sênior  
**Duração:** 20–25 minutos  
**Tecnologias:** .NET 8+, ASP.NET Core, JWT, OAuth 2.0, Keycloak e EKS  
**Objetivo:** proteger APIs financeiras utilizando autenticação, autorização baseada em políticas e controle de acesso entre serviços.

**Competência de Sênior:** compreender que validar um token JWT não significa necessariamente que o cliente possui autorização para executar uma operação.

---

## 1. Cenário: API de contratos financeiros

Imagine uma aplicação responsável por consultar, aprovar e cancelar contratos.

Sua arquitetura é:

```text
                 Backoffice
                     │
                     ▼
                  Keycloak
                     │
                     ▼
                Access Token
                     │
                     ▼
                API Gateway
                     │
                     ▼
              Contracts API
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
     Aurora MySQL              SQS
                                 │
                                 ▼
                          Financial Worker
```

A API disponibiliza três endpoints:

| Endpoint | Permissão necessária |
|---|---|
| `GET /contracts/{id}` | `contracts.read` |
| `POST /contracts/{id}/approve` | `contracts.approve` |
| `POST /contracts/{id}/cancel` | `contracts.cancel` |

O time implementa:

```csharp
app.MapPost(
    "/contracts/{id:guid}/approve",
    async (Guid id, IContractService service) =>
    {
        await service.ApproveAsync(id);
        return Results.NoContent();
    })
    .RequireAuthorization();
```

**Pergunta:** essa implementação garante que somente usuários autorizados possam aprovar contratos?

Não.

Ela exige que a requisição satisfaça a política de autorização padrão. Em uma configuração comum, isso significa apenas que o cliente está autenticado.

Um usuário que possui acesso somente de leitura pode conseguir executar a aprovação.

Esse é um exemplo de falha de autorização.

---

## 2. Autenticação não é autorização

Esses conceitos possuem responsabilidades diferentes.

**Autenticação (Authentication)** responde:

> Quem está realizando a requisição?

**Autorização (Authorization)** responde:

> O que essa identidade pode fazer?

Considere um JWT:

```json
{
  "iss": "https://identity.example.com/realms/finance",
  "sub": "user-123",
  "aud": "contracts-api",
  "scope": "contracts.read",
  "exp": 1790000000
}
```

Esse token possui informações relevantes:

| Claim | Significado |
|---|---|
| `iss` | Emissor do token |
| `sub` | Identificador do sujeito |
| `aud` | Destinatário pretendido |
| `scope` | Escopos concedidos |
| `exp` | Data de expiração |

Suponha que a assinatura seja válida e o token ainda não tenha expirado.

Mesmo assim, o usuário não possui:

```text
contracts.approve
```

Portanto, a API deve rejeitar a tentativa de aprovação.

**Regra fundamental:** autenticação válida é uma condição necessária, mas não suficiente, para acessar operações protegidas.

---

# 3. Configurando autenticação JWT no ASP.NET Core

Vamos utilizar o middleware nativo de autenticação JWT.

Primeiro, instale uma versão de `Microsoft.AspNetCore.Authentication.JwtBearer` compatível com o target framework da aplicação.

Em seguida, configure:

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;

var builder = WebApplication.CreateBuilder(args);

var authority = builder.Configuration["Auth:Authority"]
    ?? throw new InvalidOperationException(
        "Auth:Authority não configurado.");

builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = authority;

        options.Audience = "contracts-api";

        options.RequireHttpsMetadata = true;

        options.MapInboundClaims = false;
    });
```

A configuração pressupõe um provedor OIDC confiável que disponibiliza metadados e chaves públicas para validação.

O middleware realiza verificações como assinatura, emissor, destinatário e validade temporal do token.

O valor de `Audience` precisa corresponder ao destinatário efetivamente configurado no provedor de identidade. Não basta atribuir esse valor apenas na API.

Documentação: [Autenticação JWT no ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication).

### Um erro de segurança importante

Evite configurações como:

```csharp
options.TokenValidationParameters.ValidateAudience = false;
```

ou:

```csharp
options.TokenValidationParameters.ValidateIssuer = false;
```

sem uma justificativa arquitetural específica e controles equivalentes.

Imagine dois serviços:

```text
Identity Provider
       │
       ├── Token para Customer API
       │
       └── Token para Contracts API
```

Se a Contracts API não validar o `aud`, poderá aceitar um token emitido para outro recurso.

Isso pode permitir reutilização indevida de credenciais entre serviços.

---

# 4. Implementando autorização baseada em políticas

Agora precisamos proteger operações específicas.

Vamos criar uma política para aprovação de contratos:

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("contracts.approve", policy =>
    {
        policy.RequireAuthenticatedUser();

        policy.RequireAssertion(context =>
        {
            var scopes = context.User
                .FindAll("scope")
                .SelectMany(claim => claim.Value.Split(
                    ' ',
                    StringSplitOptions.RemoveEmptyEntries));

            return scopes.Contains(
                "contracts.approve",
                StringComparer.Ordinal);
        });
    });
});
```

Essa política exige duas condições:

```text
Requisição
    │
    ▼
JWT válido?
    │
    ├── NÃO → 401 Unauthorized
    │
    ▼
Possui contracts.approve?
    │
    ├── NÃO → 403 Forbidden
    │
    ▼
Executar aprovação
```

A distinção entre `401` e `403` é importante:

**401 Unauthorized:** a requisição não apresentou autenticação válida para acessar o recurso.

**403 Forbidden:** a identidade foi autenticada, mas não possui autorização suficiente.

Agora aplicamos a política:

```csharp
app.MapPost(
    "/contracts/{id:guid}/approve",
    async (
        Guid id,
        IContractService service,
        CancellationToken ct) =>
    {
        await service.ApproveAsync(id, ct);

        return Results.NoContent();
    })
    .RequireAuthorization("contracts.approve");
```

E configuramos o pipeline:

```csharp
var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();

// Mapear endpoints protegidos.

app.Run();
```

O código da política assume que o provedor emite um claim `scope` contendo escopos separados por espaços. Isso deve ser validado no contrato de integração com o provedor.

O [Keycloak](https://www.keycloak.org/) pode emitir roles e scopes de diferentes maneiras. Por exemplo, roles de cliente podem aparecer em `resource_access`, exigindo um mapeamento explícito antes de serem utilizadas nas políticas do ASP.NET Core.

Não se deve presumir que criar uma role no Keycloak automaticamente produzirá o claim `scope` esperado.

Documentação: Autorização baseada em políticas no ASP.NET Core. 

---

# 5. O problema mais perigoso: autorização por recurso

Agora vamos aumentar a dificuldade.

Imagine dois operadores:

```text
Operador A
Empresa: 100

Operador B
Empresa: 200
```

Ambos possuem:

```text
contracts.read
```

O Operador A solicita:

```http
GET /contracts/123
Authorization: Bearer <token>
```

O contrato `123` pertence à Empresa 200.

**A política `contracts.read` deve permitir essa consulta?**

Não necessariamente.

O operador possui permissão para consultar contratos, mas isso não significa que possa consultar contratos de qualquer empresa.

Esse problema é conhecido como **Broken Object Level Authorization (BOLA)**.

### Implementação vulnerável

```csharp
app.MapGet(
    "/contracts/{id:guid}",
    async (
        Guid id,
        IContractRepository repository,
        CancellationToken ct) =>
    {
        return await repository.GetByIdAsync(id, ct);
    })
    .RequireAuthorization("contracts.read");
```

A API verifica a permissão geral, mas não valida se o solicitante possui acesso ao contrato específico.

### Abordagem mais segura

O caso de uso deve considerar a identidade autenticada e o escopo de acesso permitido.

Por exemplo:

```csharp
public async Task<ContractDto?> GetAsync(
    Guid contractId,
    Guid companyId,
    CancellationToken ct)
{
    return await db.Contracts
        .AsNoTracking()
        .Where(x =>
            x.Id == contractId &&
            x.CompanyId == companyId)
        .Select(x => new ContractDto(
            x.Id,
            x.Number,
            x.Status))
        .SingleOrDefaultAsync(ct);
}
```

O `companyId` precisa ser obtido de um contexto de segurança confiável, nunca simplesmente aceito de um parâmetro enviado pelo cliente.

Em aplicações mais complexas, podemos utilizar `IAuthorizationService` e handlers de autorização baseada em recursos.

Também precisamos distinguir isolamento entre empresas de autorização individual: mesmo dentro da mesma empresa, nem todo usuário necessariamente pode consultar qualquer contrato.

**Princípio de nível Sênior:** autorização precisa considerar tanto a operação quanto o recurso específico.

---

# 6. Segurança entre serviços: OAuth 2.0 Client Credentials

Agora imagine que o Financial Worker precise consultar a Contracts API.

```text
Financial Worker
       │
       ▼
Contracts API
```

Não existe um usuário humano executando a operação.

Nesse cenário, podemos utilizar o fluxo OAuth 2.0 **Client Credentials**.

O funcionamento é:

```text
Financial Worker
       │
       ▼
Identity Provider
       │
       │ client_credentials
       ▼
Access Token
       │
       ▼
Contracts API
       │
       ▼
Validação do token
       │
       ▼
Autorização da aplicação
```

O token representa uma identidade de aplicação ou conta de serviço, não uma sessão de usuário humano.

O Keycloak oferece suporte a contas de serviço para esse fluxo. 

### Decisão importante

Imagine que o Worker possua:

```text
contracts.read
```

Ele deve conseguir aprovar contratos?

Não.

A identidade da aplicação deve receber apenas as permissões necessárias para suas responsabilidades.

Esse é o princípio do **menor privilégio** (*Principle of Least Privilege*).

Além disso, a API não deve assumir que todo token válido representa uma pessoa. Operações que exigem uma ação humana precisam de políticas que distingam identidades de usuário e de serviço.

### E a autenticação no SQS?

Aqui existe uma diferença importante.

```text
Worker → Contracts API
```

Pode utilizar OAuth 2.0.

Já:

```text
Worker → SQS
```

normalmente utiliza autenticação e autorização próprias da infraestrutura, por exemplo, credenciais temporárias associadas à identidade IAM do workload no EKS.

Não precisamos utilizar JWT do Keycloak para autenticar cada operação no SQS.

O sistema deve escolher o mecanismo apropriado para cada fronteira de segurança.

---

# 7. Exercício de decisão arquitetural

Você está revisando a segurança de uma API financeira.

O desenvolvedor implementou:

```csharp
app.MapPost(
    "/contracts/{id:guid}/cancel",
    async (Guid id, IContractService service) =>
    {
        await service.CancelAsync(id);

        return Results.NoContent();
    })
    .RequireAuthorization();
```

Ele argumenta:

> "O token é validado pelo Keycloak, então qualquer usuário autenticado pode acessar esse endpoint. As regras de negócio impedem operações inválidas."

A API atende diferentes empresas e perfis de usuários.

Qual seria sua decisão?

**A.** Aprovar, porque o JWT já garante segurança.

**B.** Validar apenas se o token não expirou.

**C.** Exigir uma permissão específica para cancelamento e validar o acesso ao contrato solicitado.

**D.** Permitir a operação porque o sistema está dentro de uma rede privada no EKS.

---

## 8. Solução comentada

A alternativa **C** é a mais adequada.

Precisamos de duas verificações distintas:

```text
Usuário autenticado
        │
        ▼
Possui contracts.cancel?
        │
        ├── NÃO → 403
        │
        ▼
Pode cancelar ESTE contrato?
        │
        ├── NÃO → acesso negado
        │
        ▼
Regra de negócio permite?
        │
        ├── NÃO → conflito de domínio
        │
        ▼
Executar cancelamento
```

Observe a separação de responsabilidades:

| Camada | Responsabilidade |
|---|---|
| Authentication | Validar a identidade |
| Authorization | Validar permissões e acesso ao recurso |
| Application | Orquestrar a operação autorizada |
| Domain | Garantir invariantes de negócio |
| Infrastructure | Persistir e integrar com sistemas externos |

Por exemplo, o domínio pode impedir o cancelamento de um contrato já liquidado.

Mas essa regra não substitui a autorização.

Um usuário sem permissão não deveria conseguir cancelar contratos mesmo quando eles estão em um estado que permitiria o cancelamento.

Da mesma forma, uma rede privada não substitui autenticação e autorização. Serviços internos também podem sofrer comprometimento ou utilizar credenciais com privilégios excessivos.

---

# 9. Desafio prático: testes automatizados de segurança

Considere os endpoints:

```text
GET  /contracts/{id}
POST /contracts/{id}/approve
POST /contracts/{id}/cancel
```

Sua tarefa é criar testes de integração utilizando `WebApplicationFactory` e um esquema de autenticação de teste que produza identidades com diferentes claims.

A suíte deve demonstrar os seguintes comportamentos:

| Cenário | Resultado esperado |
|---|---|
| Sem token | 401 |
| Token inválido | 401 |
| Token expirado | 401 |
| Token com `aud` incorreto | 401 |
| Token válido sem `contracts.approve` | 403 |
| Token válido com permissão adequada | Passa pela autorização |
| Operador acessando contrato de outra empresa | Acesso negado |
| Identidade de serviço sem permissão de cancelamento | 403 |

Uma observação importante: testes com autenticação simulada são úteis para validar políticas e regras de autorização, mas não demonstram que o middleware JWT rejeita assinaturas, emissores ou tokens expirados.

Esses comportamentos precisam de testes adicionais com tokens reais de teste e configuração de validação representativa.

### Dificuldade adicional

Imagine que um operador possua:

```text
contracts.approve
```

e tente aprovar um contrato pertencente à sua empresa.

Porém, esse contrato exige aprovação de dois responsáveis diferentes.

Como garantir que o mesmo operador não realize as duas aprovações?

A solução exige combinar:

```text
Identidade autenticada
        +
Autorização por recurso
        +
Histórico de aprovações
        +
Invariantes de domínio
        +
Controle transacional
```

Não basta verificar um scope.

O domínio precisa garantir que as duas aprovações sejam realizadas por identidades distintas e que concorrência ou retries não violem essa regra.

---

## 10. Principal aprendizado

Hoje avançamos de uma segurança baseada apenas em tokens para um modelo de autorização mais completo.

O ponto central é:

**Um JWT válido não representa autorização irrestrita.**

Um sistema financeiro precisa responder corretamente a três perguntas:

**Quem está executando a operação?** — autenticação.

**Essa identidade pode executar essa operação sobre esse recurso?** — autorização.

**Essa operação é válida considerando o estado atual do negócio?** — invariantes de domínio.

Essas três verificações são complementares e não devem ser confundidas.

### Próxima sessão — CLR, Thread Pool e diagnóstico de starvation

Vamos voltar ao runtime .NET, agora em nível mais avançado.

O cenário será uma API ASP.NET Core com CPU baixa, memória estável e latência crescente, na qual chamadas bloqueantes provocam **Thread Pool starvation**.

Vamos estudar como o CLR gerencia threads, a diferença entre `Task` e `Thread`, os efeitos de `.Result` e `.Wait()`, e como diagnosticar o problema utilizando ferramentas de runtime.

O objetivo será desenvolver a capacidade de identificar gargalos que não aparecem imediatamente nas métricas tradicionais de CPU e memória.

---

[Índice geral](../../README.md) · [.NET/C#](../README.md) · [Anterior](../arquitetura-e-ddd/08-arquitetura-hexagonal-ports-adapters-e-testes-de-contrato.md) · [Próxima](../concorrencia-e-runtime/10-clr-thread-pool-starvation-e-diagnostico-de-performance.md)
