# ADR-006 — Adoção de agente de IA para desenvolvimento assistido

- **Status:** Aceita
- **Data:** 27/12/2026
- **Issue:** #32
- **Categoria:** Developer Experience / Tooling

## Contexto

Com a evolução do CasaHub, identificou-se a oportunidade de incorporar agentes de Inteligência Artificial ao processo de desenvolvimento, permitindo automatizar e apoiar atividades como análise de código, planejamento de implementações, desenvolvimento de funcionalidades, identificação de problemas e execução de testes.

A proposta é utilizar um agente integrado diretamente ao ambiente de desenvolvimento e ao repositório do projeto, proporcionando acesso ao contexto real da aplicação e permitindo que suas atividades sejam conduzidas respeitando a arquitetura, as convenções e os padrões já estabelecidos.

Para essa finalidade, foi escolhido inicialmente o **Cline**, integrado ao Visual Studio Code, utilizando o OpenRouter como provedor de modelos de linguagem.

A adoção considera a necessidade de manter controle sobre as alterações realizadas, evitar modificações não autorizadas e preservar a qualidade e a consistência do código-fonte.

## Decisão

Adotar o Cline como agente de IA inicialmente utilizado no desenvolvimento do CasaHub, permitindo sua integração ao ambiente de desenvolvimento e acesso contextual aos arquivos do projeto.

A utilização seguirá uma abordagem gradual de autonomia, começando com permissões restritas e evoluindo conforme a necessidade e a avaliação dos resultados.

### 1. Ferramentas e integração

A configuração inicial será composta por:

- **Agente:** Cline.
- **Ambiente:** Visual Studio Code.
- **Provedor:** OpenRouter.
- **Modelo inicial:** `liquid/lfm-3-1.7b:free`.
- **Estratégia de automação:** Balanced.
- **Plano:** Gratuito.

A escolha do modelo representa a configuração inicial e não estabelece dependência permanente de um provedor ou modelo específico.

### 2. Permissões e autonomia

Inicialmente, o agente terá acesso somente para leitura dos arquivos do projeto.

As permissões serão configuradas da seguinte maneira:

| Recurso | Configuração inicial |
|---|---|
| Read files | Habilitado |
| Edit files | Desabilitado |
| Execute commands | Desabilitado |
| Fetch web content | Desabilitado |
| Use MCP servers | Desabilitado |

A ampliação dessas permissões deverá ocorrer de maneira controlada, considerando a necessidade da atividade e a avaliação dos riscos envolvidos.

### 3. Diretrizes de atuação

O agente deverá:

- Analisar a estrutura existente antes de propor implementações.
- Respeitar integralmente a arquitetura e os padrões estabelecidos pelo CasaHub.
- Priorizar a reutilização de componentes, serviços e soluções existentes.
- Apresentar um planejamento antes de alterações relevantes.
- Justificar decisões técnicas e alterações propostas.
- Considerar testes e validações compatíveis com cada implementação.
- Não introduzir dependências ou modificar decisões arquiteturais sem autorização.
- Não realizar operações destrutivas ou alterações relevantes sem aprovação humana.

### 4. Integração com o fluxo de desenvolvimento

A utilização do agente deverá respeitar o fluxo de versionamento já adotado pelo projeto:

- Utilização de Issues para rastreabilidade das atividades.
- Criação de branches específicas para cada implementação.
- Desenvolvimento e validação na branch de trabalho.
- Submissão das alterações por Pull Requests.
- Revisão e aprovação humana antes da integração.
- Preservação da estratégia de integração `develop → main`.

O agente não deverá realizar merges ou modificar diretamente a branch principal sem autorização explícita.

### 5. Configuração e segurança

As configurações específicas do ambiente local, incluindo credenciais, chaves de API e informações de autenticação, não deverão ser versionadas.

As instruções de comportamento, diretrizes e configurações compartilháveis deverão ser mantidas no repositório, permitindo que o agente trabalhe de acordo com os padrões definidos para o CasaHub.

## Alternativas consideradas

**1. Desenvolvimento manual, sem agente de IA**

Manter integralmente o processo de desenvolvimento manual, sem integração de agentes ao ambiente.

Alternativa não adotada neste momento devido à oportunidade de utilizar IA para apoiar análises, reduzir tarefas repetitivas e acelerar atividades de desenvolvimento.

**2. Utilização de agentes externos ao ambiente de desenvolvimento**

Utilizar ferramentas de IA sem integração direta com o repositório.

Alternativa não adotada por oferecer menor integração com o contexto real do projeto e exigir maior intervenção manual na transferência de informações e alterações.

**3. Integração do Cline com autonomia irrestrita desde o início**

Permitir acesso completo aos arquivos, execução de comandos e demais recursos desde a configuração inicial.

Alternativa não adotada devido aos riscos de alterações não desejadas, execução de operações inadequadas e perda de controle sobre o processo de desenvolvimento.

## Consequências

### Positivas

- Maior integração da IA ao processo de desenvolvimento.
- Possibilidade de analisar o projeto considerando seu contexto real.
- Redução de tarefas repetitivas e apoio à implementação de funcionalidades.
- Padronização das orientações fornecidas ao agente.
- Maior rastreabilidade das alterações por meio de Issues e Pull Requests.
- Possibilidade de ampliar gradualmente a autonomia do agente.

### Negativas e limitações

- Dependência inicial de serviços externos de modelos de linguagem.
- Limitações de desempenho e capacidade associadas ao modelo gratuito escolhido.
- Necessidade de revisão humana das respostas e implementações.
- Possível consumo adicional de recursos e tempo durante a utilização.
- Necessidade de manutenção das instruções e configurações do agente conforme a evolução do projeto.

### Riscos e cuidados

- O agente poderá propor soluções incompatíveis com os padrões do projeto caso não receba contexto e instruções adequados.
- Alterações automatizadas poderão introduzir erros ou regressões.
- Informações sensíveis não deverão ser compartilhadas com o provedor de IA.
- A autonomia deverá ser ampliada somente após avaliação e autorização.

## Referências

- Issue #32 — Formalizar adoção e configuração de agente de IA no desenvolvimento do CasaHub.
- Documentação oficial do Cline: https://docs.cline.bot/
- OpenRouter: https://openrouter.ai/