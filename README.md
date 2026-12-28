# Lalouise — gestão sanitária de alimentos

O Lalouise foi concebido para automatizar o cálculo de vencimento e manter o histórico
de manipulação e movimentação dos alimentos em restaurantes orientais. A proposta é
reduzir o retrabalho da etiquetagem manual, sem perder a possibilidade de consultar o
histórico quando uma etiqueta física for perdida ou rasurada.

> **Estado atual:** o repositório contém a base documental, uma API Spring Boot sem
> endpoints HTTP e uma aplicação Angular inicial com renderização no servidor (SSR).
> As funcionalidades do produto descritas abaixo ainda não foram implementadas.

## Decisões de domínio

- **O catálogo é global, mas a operação é por restaurante.** Produtos, categorias e
  tipos de armazenamento são compartilhados. Supervisores e colaboradores atuam
  no restaurante ao qual pertencem; consultores acompanham todos os restaurantes.
- **Configuração de validade e validade emitida são coisas diferentes.** O produto
  associa cada tipo de armazenamento à sua duração de validade, sem criar uma
  entidade de domínio por prazo. A etiqueta guarda o prazo aplicado e o vencimento
  calculado, de modo que mudanças no catálogo só afetem emissões futuras.
  [Decisão sobre prazos de validade](docs/adr/0001-prazos-de-validade-no-produto.md).
- **O lote agrupa as etiquetas; os eventos explicam o que aconteceu.** Uma
  movimentação emite outra etiqueta no mesmo lote e o evento identifica a origem e o
  destino. Se a movimentação resultar em um vencimento posterior ao da etiqueta de
  origem, ela é bloqueada. Assim, o lote mantém a continuidade do histórico sem
  exigir que as etiquetas formem uma cadeia no cadastro.
  [Decisão sobre rastreabilidade](docs/adr/0002-rastreabilidade-por-lote-e-eventos.md).
- **O servidor controla a recuperação de senha.** A solicitação local registra
  expiração, uso e revogação e guarda somente o resumo do token, não o token original.
  Isso permite revogar o link ou consumi-lo uma única vez.
  [Decisão sobre recuperação de senha](docs/adr/0003-recuperacao-de-senha-com-solicitacao-local.md).

## Arquitetura técnica

O monorepo reúne duas aplicações com builds independentes:

- **[API](api/) — Java e Spring Boot.** A organização prevista é por funcionalidade.
  O pacote `domain` usa a mesma entidade para o domínio e o mapeamento JPA.
  O `service` concentra os casos de uso, define os DTOs e é o único responsável por
  carregar entidades e validar ou alterar seus vínculos. O `controller` recebe a
  requisição e delega ao serviço, reutilizando seus DTOs como contrato.
- **[UI](ui/) — Angular e TypeScript.** A base usa componentes standalone,
  renderização no servidor e hidratação no cliente. A organização prevista também é
  por funcionalidade: as regras e ações ficam junto do fluxo que as usa, e o
  `shared` global fica reservado a layouts genéricos.

Para persistência, a arquitetura prevê PostgreSQL com migrações versionadas pelo
Flyway. H2 está previsto para testes rápidos de persistência, enquanto os testes de
integração com Testcontainers devem verificar as migrações e o comportamento no
PostgreSQL real. Essa infraestrutura ainda não foi implementada.

## Onde aprofundar

| Documento | O que consultar |
| --- | --- |
| [PRD](docs/prd.md) | Problema da etiquetagem manual, objetivos, público-alvo e indicadores de sucesso. |
| [Requisitos](docs/requisitos.md) | Casos de uso, requisitos funcionais e não funcionais, regras de negócio e questões em aberto. |
| [Modelo de domínio](docs/entidades.md) | Entidades, atributos e vínculos entre contas, restaurantes, catálogos, lotes e etiquetas. |
| [Glossário](GLOSSARY.md) | Vocabulário usado no domínio e nas especificações. |
| [ADRs](docs/adr/) | Alternativas consideradas e consequências das decisões técnicas. |
| [Constituição](.specify/memory/constitution.md) | Princípios de arquitetura, testes, aprovação e governança. |

## Direitos autorais

O código original do Lalouise é proprietário e não é distribuído sob uma licença de
código aberto. Consulte o [aviso de direitos reservados](LICENSE).
