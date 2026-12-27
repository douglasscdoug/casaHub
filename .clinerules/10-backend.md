---
paths:
  - "backend/src/**/*.cs"
  - "backend/src/**/*.csproj"
---

# Regras do Backend

## Arquitetura e responsabilidades

Respeite a separação entre os projetos:

- API: endpoints, controllers, middlewares, configurações e composição da aplicação.
- Application: serviços, casos de uso, DTOs, interfaces, validações e regras de aplicação.
- Domain: entidades, objetos e regras centrais do domínio.
- Infrastructure: persistência, repositórios, autenticação e integrações externas.

Respeite também as dependências já estabelecidas nos arquivos .csproj.

## Persistência

- PostgreSQL é o banco oficial.
- Utilize Entity Framework Core e Npgsql.
- Não utilize DbContext diretamente em Services.
- Acesse os dados por meio dos repositórios e abstrações existentes.
- Mantenha configurações de entidades em Persistence/Configurations, conforme padrão existente.
- Alterações estruturais devem utilizar migrations.
- Nunca altere o banco diretamente para contornar uma migration.

Não crie, aplique ou remova migrations sem autorização explícita do usuário.

## Serviços e validação

- Preserve a separação entre interfaces e implementações.
- Utilize FluentValidation conforme os padrões existentes.
- Evite concentrar regras de negócio em Controllers.
- Evite classes com responsabilidades excessivas.
- Utilize injeção de dependência.
- Preserve o tratamento global de exceções e o padrão de logging existente.

## Autenticação e segurança

- Utilize a autenticação própria baseada em JWT.
- Senhas devem utilizar BCrypt.
- Respeite o fluxo existente de Refresh Tokens.
- Respeite Roles e Policies.
- Não introduza ASP.NET Core Identity.
- Nunca exponha tokens, senhas, chaves ou connection strings.

## Alterações

Antes de criar ou modificar uma classe, examine implementações semelhantes.

Não adicione bibliotecas ou altere versões de pacotes sem autorização.
