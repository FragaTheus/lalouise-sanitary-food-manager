# Lalouise — gestão sanitária de alimentos

O Lalouise ajuda restaurantes a etiquetar alimentos, calcular o vencimento, rastrear a
manipulação e a movimentação dos alimentos etiquetados e acompanhar os avisos de
vencimento. O produto é desenvolvido para a Lalouise Consultoria Sanitária, especialista
em restaurantes orientais.

> **Estado atual (v0.1.0):** esta versão entrega a base documental do produto. A API e a
> UI são apenas o esqueleto gerado (bootstrap do Spring Boot e shell Angular com SSR) e
> nenhuma funcionalidade do PRD está implementada. Os documentos descrevem o
> comportamento pretendido, não o entregue.

## Documentação

| Documento | Conteúdo |
| --- | --- |
| [PRD](docs/prd.md) | Visão, problema, público-alvo, escopo e casos de uso UC-01 a UC-09. |
| [Requisitos](docs/requisitos.md) | Requisitos funcionais (RF), regras de negócio (RN) e requisitos não funcionais (RNF), sem decisões técnicas. |
| [Entidades](docs/entidades.md) | Modelo de domínio: contas e acesso, catálogos globais, restaurantes, etiquetagem e rastreabilidade. |
| [Glossário](GLOSSARY.md) | Linguagem do domínio usada nos documentos, nas especificações e no código. |
| [ADRs](docs/adr/) | Decisões de modelagem: prazos de validade no produto, rastreabilidade por lote e eventos, recuperação de senha. |
| [Divergências](docs/divergencias.md) | Lacunas e conflitos entre os documentos que aguardam decisão do responsável. |
| [Constituição](.specify/memory/constitution.md) | Princípios e governança do projeto. |
| [Instruções do Copilot](.github/copilot-instructions.md) | Regras normativas comuns: arquitetura, ambiente, testes e aprovação, branches, QA e release. |

## Domínio

Resumo dos requisitos; os identificadores remetem a [requisitos.md](docs/requisitos.md).

- **Perfis:** o consultor atua em todos os restaurantes e nos catálogos; supervisor e
  colaborador pertencem a um único restaurante (RN-001, RN-002).
- **Catálogo global:** produtos, categorias e tipos de armazenamento são compartilhados
  por todos os restaurantes. Cada produto tem no máximo um prazo de validade por tipo de
  armazenamento (RN-004, RN-005).
- **Etiquetagem:** o vencimento é a data e a hora da emissão somadas ao prazo aplicável.
  Todas as cópias de uma emissão compartilham etiqueta, lote e vencimento (RN-008, RN-010).
- **Movimentação:** emite uma nova etiqueta no mesmo lote e é bloqueada se o vencimento
  resultante for posterior ao da origem (RN-013, RN-014).
- **Rastreabilidade:** cada evento de manipulação, emissão, reimpressão ou movimentação
  registra o lote, o responsável, a data e a hora (RN-015).
- **Vencimentos:** o supervisor é avisado três, dois e um dia antes do vencimento, até a
  confirmação de consumo ou descarte (RN-019, RN-020).

As decisões ainda abertas estão em [divergências](docs/divergencias.md).

## Arquitetura

Monorepo com duas aplicações independentes, cada uma com a própria raiz de build:

```text
.
├── api/          API Spring Boot (Gradle)
├── ui/           Aplicação Angular com SSR (npm)
├── docs/         PRD, requisitos, entidades, ADRs e divergências
├── GLOSSARY.md   Glossário do domínio
├── .github/      Instruções do Copilot e skills do Spec Kit
└── .specify/     Constituição, templates e scripts do Spec Kit
```

### API

| Item | Configuração |
| --- | --- |
| Linguagem | Java 25 (toolchain do Gradle) |
| Framework | Spring Boot 4.2.1 com `spring-boot-starter` |
| Build | Gradle 9.9.4 pelo wrapper |
| Testes | JUnit Platform com `spring-boot-starter-test` |
| Pacote raiz | `br.com.matheusfragadev.lalouise.api` |

Hoje a API contém apenas [`ApiApplication`](api/src/main/java/br/com/matheusfragadev/lalouise/api/ApiApplication.java)
e o teste de carregamento do contexto. Sem um starter web, a aplicação inicia e encerra
sem expor endpoints HTTP.

Cada funcionalidade será um módulo com três pacotes:

- `domain`: a entidade JPA é a entidade de domínio, com mapeamentos e Lombok.
- `service`: casos de uso e DTOs de entrada e saída. Somente o serviço carrega as
  entidades envolvidas e cria, valida, substitui ou remove os vínculos entre elas.
- `controller`: recebe a requisição, chama o serviço e reutiliza os DTOs dele.

O pacote `shared` fica reservado a responsabilidades transversais, como segurança e
tratamento de exceções.

### UI

| Item | Configuração |
| --- | --- |
| Framework | Angular 21.2 com componentes standalone |
| Renderização | SSR com Express 5 e hidratação no cliente com *event replay*; rotas pré-renderizadas |
| Estilo | Tailwind CSS 4 via PostCSS |
| Testes | Vitest 4 com jsdom, executado pelo `ng test` |
| Tipagem | TypeScript 5.9 com `strict` e `strictTemplates` |

O seletor raiz é `app-root` e o prefixo de componentes é `app`. As rotas ficam em
[app.routes.ts](ui/src/app/app.routes.ts), os providers em [app.config.ts](ui/src/app/app.config.ts)
e a configuração do servidor em [app.config.server.ts](ui/src/app/app.config.server.ts)
e [app.routes.server.ts](ui/src/app/app.routes.server.ts). Os componentes serão agrupados
por funcionalidade; o `shared` global conterá apenas layouts genéricos.

### Infraestrutura planejada

Exigida pelas instruções do projeto, mas ainda não configurada no repositório:

- Docker Compose com contêineres separados para a UI, a API e o PostgreSQL.
- Flyway para versionar o esquema do banco.
- H2 para testes rápidos de persistência e Testcontainers com PostgreSQL temporário para
  os testes de integração real.

## Pré-requisitos

- JDK 25.
- Node.js `^20.19.0`, `^22.12.0` ou `>=24.0.0` (exigência do Angular 21) e npm 11.6.0.

## Execução e testes

Os comandos são executados na raiz de cada aplicação.

### API

```bash
cd api
./gradlew bootRun   # executa a aplicação
./gradlew test      # executa os testes
./gradlew build     # compila, testa e empacota
```

### UI

```bash
cd ui
npm ci                       # instala as dependências do package-lock.json
npm run start                # servidor de desenvolvimento em http://localhost:4200
npm test -- --watch=false    # testes unitários com Vitest
npm run build                # build de navegador e servidor em dist/ui
npm run serve:ssr:ui         # serve o build SSR em http://localhost:4000 (ou na porta $PORT)
```

## Fluxo de desenvolvimento

### Especificação

Novas funcionalidades partem de um caso de uso do PRD e dos requisitos que ele cobre e
seguem o [Spec Kit](.github/skills/) a partir da raiz do repositório:
`/speckit-specify`, `/speckit-clarify`, `/speckit-plan`, `/speckit-tasks`,
`/speckit-analyze`, `/speckit-implement` e `/speckit-converge`. Os
[templates locais](.specify/templates/overrides/) tornam os testes obrigatórios e exigem
tarefas de aprovação para cada conjunto de testes. Correções, refatorações e manutenção
sem ampliação de escopo dispensam nova especificação.

### Testes e aprovação

Cada conjunto de testes segue o ciclo RED, aprovação explícita do responsável pelo
projeto, GREEN e refatoração. Nenhum código de produção é escrito antes da aprovação.
Detalhes em [Tests and approval](.github/copilot-instructions.md#tests-and-approval).

### Branches

| Trabalho | Parte de | Retorna por PR para |
| --- | --- | --- |
| `chore/*` — documentação e manutenção técnica | `main` | `main` |
| `feature/*` — nova funcionalidade | `QA` | `QA` |
| `fix/*` — correção de defeito | `QA` | `QA` |
| `refac/*` — refatoração sem mudança de comportamento | `QA` | `QA` |

Não há push direto em `main` nem em `QA`. As mudanças de aplicação chegam a `main`
somente por PR a partir de `QA`, depois das quatro categorias de QA (isolados,
integração, caixa-preta e E2E) e da homologação manual do responsável. Detalhes em
[QA and release](.github/copilot-instructions.md#qa-and-release).

## Versões

| Versão | Conteúdo |
| --- | --- |
| v0.1.0 | Base documental: PRD 2.0, requisitos 1.0, entidades, glossário, ADRs 0001 a 0003, registro de divergências, constituição 2.0.0, instruções do Copilot e templates locais do Spec Kit. |

As versões dos artefatos `api` (`0.0.1-SNAPSHOT`) e `ui` (`0.0.0`) ainda não
acompanham as versões do repositório.
