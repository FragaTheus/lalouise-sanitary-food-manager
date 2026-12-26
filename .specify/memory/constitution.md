# Lalouise Constitution

## Core Principles

### I. Produto orientado pelo PRD e pelos requisitos

O [PRD](../../docs/prd.md) define os objetivos e o escopo macro do produto. Os
[requisitos](../../docs/requisitos.md) definem os requisitos funcionais, não funcionais
e as regras de negócio. A especificação de cada funcionalidade deve vincular suas regras
e critérios de aceite a um caso de uso do PRD e aos requisitos que cobre. Nenhum dos dois
substitui a especificação nem comprova o que já foi entregue.

### II. Monólito modular por funcionalidade

Cada funcionalidade da API deve manter suas regras e contratos no módulo responsável.
O compartilhamento entre módulos se limita a responsabilidades transversais.

### III. Relacionamentos exclusivos do serviço

O serviço é o único responsável pelos vínculos entre entidades. Assim, todos os pontos
de entrada aplicam a mesma validação de negócio.

### IV. Frontend por funcionalidade e escopo de reúso

O comportamento de uma funcionalidade deve permanecer local. O reúso de estrutura
visual entre funcionalidades deve preservar a independência de seus fluxos.

### V. TDD com aprovação explícita

O responsável pelo projeto deve aprovar o comportamento demonstrado pelos testes antes
da mudança de produção. Essa aprovação e a homologação da entrega são decisões distintas.

## Fluxo de especificação

Para novas funcionalidades ou ampliação de escopo, usar o Spec Kit a partir da raiz.
As únicas skills previstas pelo projeto são as do [Spec Kit](../../.github/skills/).

1. Identificar o caso de uso e os requisitos de origem. Se o escopo macro mudar, alinhar
   o PRD; se um requisito ou regra de negócio mudar, alinhar os requisitos. Ambos antes
   da implementação.
2. Especificar o comportamento observável, incluindo o fluxo principal e cenários de
   erro ou limite. Esclarecer decisões do fluxo com o responsável, por exemplo, como
   uma movimentação afeta a validade da etiqueta. Exigir testes e revisar a especificação.
3. Registrar as decisões técnicas no plano e verificar a conformidade com os princípios
   e as regras delegadas. Revisar o plano antes de gerar as tarefas.
4. Conferir a cobertura dos requisitos e as dependências entre testes, aprovações,
   implementação e verificações de entrega. Resolver divergências antes de implementar.

Correções, refatorações e manutenção sem ampliação de escopo dispensam uma nova
especificação. Respeitar a existente quando aplicável. Atualizar a documentação afetada
no mesmo PR em ambos os fluxos.

## Regras delegadas

As seguintes seções das instruções do Copilot são a fonte normativa dos procedimentos
comuns, com ou sem especificação. Nos artefatos do Spec Kit, referenciar a seção
aplicável e registrar apenas as decisões e evidências próprias da funcionalidade:

- [Arquitetura da API](../../.github/copilot-instructions.md#api-architecture)
  e [da UI](../../.github/copilot-instructions.md#ui-architecture).
- [Ambiente e persistência](../../.github/copilot-instructions.md#environment-and-persistence).
- [Testes e aprovação](../../.github/copilot-instructions.md#tests-and-approval)
  e [comandos de validação](../../.github/copilot-instructions.md#validation-commands).
- [Branches e PRs](../../.github/copilot-instructions.md#branches-and-pull-requests)
  e [QA e homologação](../../.github/copilot-instructions.md#qa-and-release).

## Governance

Esta constituição prevalece sobre práticas conflitantes. Em cada PR, verificar os
princípios, as regras delegadas, a especificação aplicável, as aprovações e as evidências
exigidas para a etapa. Resolver conflitos antes do merge por ajuste da proposta ou
emenda aprovada.

Toda mudança normativa, inclusive nas seções delegadas, exige emenda por PR com
justificativa, regras afetadas, impacto, transição necessária e aprovação explícita do
responsável pelo projeto. Ajustes puramente editoriais nas instruções seguem PR comum.
Para emendas, preservar a data de ratificação, atualizar a data da última alteração e
aplicar versionamento semântico:

- **MAJOR:** remoção ou redefinição incompatível de princípio ou regra de governança.
- **MINOR:** novo princípio, nova seção ou ampliação material compatível.
- **PATCH:** esclarecimento, correção de redação ou ajuste sem mudança de obrigação.

**Version**: 2.0.0 | **Ratified**: 2026-12-23 | **Last Amended**: 2026-12-26
