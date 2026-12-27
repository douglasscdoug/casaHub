---
paths:
  - "docs/**"
  - "README.md"
  - "CHANGELOG.md"
  - "CONTRIBUTING.md"
---

# Documentação e Git

## Documentação

- Preserve a organização existente em docs/.
- Consulte a documentação relacionada antes de implementar mudanças.
- Atualize a documentação quando uma funcionalidade ou comportamento documentado mudar.
- Não modifique ADRs aceitos sem autorização.
- Mudanças arquiteturais relevantes devem ser discutidas antes de alterar a documentação oficial.
- Não registre como implementado algo que ainda não foi desenvolvido.

## Git

Fluxo de trabalho:

- develop: integração das funcionalidades.
- main: versão estável.

Respeite o fluxo documentado em docs/processos/fluxo-de-desenvolvimento.md.

## Branches e commits

- Utilize Conventional Commits.
- Mantenha commits pequenos e objetivos.
- Utilize a convenção de nomenclatura já documentada.
- Não faça commit, push, merge ou criação de Pull Request sem autorização explícita.

## Segurança

- Nunca inclua secrets, tokens, senhas ou connection strings em commits.
- Não altere .gitignore sem justificar a necessidade.
- Não remova arquivos ou histórico do Git.
