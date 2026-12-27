---
paths:
  - "backend/tests/**/*.cs"
  - "frontend/CasaHub-App/src/**/*.spec.ts"
  - "frontend/CasaHub-App/src/**/*.test.ts"
---

# Regras de Testes

## Princípios

- Testes devem verificar comportamentos e resultados esperados.
- Priorize cenários relevantes e regras de negócio.
- Inclua cenários de sucesso, falha e validação quando aplicável.
- Não altere a implementação apenas para fazer um teste passar sem entender a causa.

## Backend

- Utilize xUnit e as dependências já configuradas.
- Siga a organização existente em CasaHub.UnitTests e CasaHub.IntegrationTests.
- Antes de criar testes, confira as referências e configurações dos projetos de teste.
- Não adicione frameworks de teste ou mocking sem autorização.

## Frontend

- Utilize a configuração de testes já existente com Vitest.
- Reutilize os padrões de teste encontrados no projeto.
- Não introduza outro framework de testes sem autorização.

## Execução

Antes de executar testes ou comandos, solicite aprovação do usuário.

Nunca informe que os testes passaram sem executá-los e verificar o resultado.

Se não for possível executar, informe claramente a limitação.
