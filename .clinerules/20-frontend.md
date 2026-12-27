---
paths:
  - "frontend/CasaHub-App/src/**"
  - "frontend/CasaHub-App/package.json"
---

# Regras do Frontend

## Tecnologias

- Angular 22.
- TypeScript 6.
- Tailwind CSS 4.
- RxJS conforme as dependências existentes.

Consulte package.json antes de utilizar recursos ou bibliotecas.

## Organização

Respeite a estrutura existente:

- auth: autenticação, páginas, modelos e serviços relacionados.
- core: configurações, guards, interceptors e validadores globais.
- features: funcionalidades do sistema.
- layout: estrutura visual e navegação.
- shared: elementos reutilizáveis.

As funcionalidades existentes incluem calendário, compras, configurações, dashboard, finanças e tarefas.

Não mova arquivos ou altere a estrutura existente sem autorização.

## Padrões

- Siga o padrão dos componentes e serviços existentes.
- Preserve a separação de responsabilidades.
- Evite duplicação de código.
- Reutilize elementos existentes quando apropriado.
- Respeite os padrões atuais de rotas, formulários e interceptors.
- Utilize Tailwind CSS conforme a configuração existente.
- Preserve responsividade e consistência visual.

## Restrições

- Não introduza bibliotecas sem autorização.
- Não atualize Angular, TypeScript ou outras dependências sem autorização.
- Não substitua configurações existentes por soluções diferentes sem justificativa.
- Não remova funcionalidades existentes durante refatorações.
- Não invente endpoints: confira os contratos disponíveis no backend.
