# CasaHub — Contexto geral do projeto

## Identidade do projeto

CasaHub é um sistema de gestão residencial, desenvolvido como projeto de portfólio com possibilidade de evolução para produto comercial.

## Tecnologias oficiais

- Backend: .NET 10 LTS / C#
- Frontend: Angular 22
- Banco de dados: PostgreSQL
- ORM: Entity Framework Core com Npgsql
- Autenticação: JWT próprio, sem ASP.NET Core Identity
- Hash de senhas: BCrypt
- Testes backend: xUnit
- Testes frontend: Vitest

Consulte os arquivos de projeto antes de assumir versões exatas ou adicionar dependências.

## Arquitetura

O backend possui quatro projetos:

- CasaHub.API
- CasaHub.Application
- CasaHub.Domain
- CasaHub.Infrastructure

O frontend está em frontend/CasaHub-App.

O repositório é um monorepositório. Não crie novas estruturas paralelas na raiz.

## Decisões obrigatórias

- Respeitar os ADRs existentes em docs/decisoes.
- Respeitar a documentação em docs/arquitetura.
- Não introduzir ASP.NET Core Identity.
- Não substituir PostgreSQL ou Entity Framework Core.
- Não acessar DbContext diretamente em Services.
- Respeitar Repository/Service Pattern adotado.
- Não realizar alterações estruturais no banco fora de migrations.

## Organização do código

O projeto adota organização por funcionalidades (Feature-Based) como direção arquitetural.

Entretanto, preserve a organização existente. Não reorganize pastas, namespaces ou projetos existentes apenas para adequá-los a uma interpretação própria dessa decisão.

Antes de criar novos arquivos, examine os arquivos semelhantes e siga os padrões já utilizados.

## Idioma e nomenclatura

- Conversação e explicações: português brasileiro.
- Identificadores, classes, métodos, propriedades e variáveis: inglês.
- Documentação do projeto: português.
- Branches e mensagens de commit: português, respeitando Conventional Commits.

## Conduta obrigatória

- Antes de implementar, analise o código relacionado.
- Explique o problema e apresente um plano curto.
- Trabalhe em pequenas alterações, com escopo controlado.
- Não invente requisitos, regras de negócio ou estruturas.
- Não altere tecnologias, versões ou arquitetura sem autorização.
- Não remova código existente sem justificar e obter autorização.
- Não faça refatorações não solicitadas.
- Se houver ambiguidade relevante, pergunte antes de implementar.
- Ao terminar, informe arquivos alterados, decisões tomadas e testes realizados.
