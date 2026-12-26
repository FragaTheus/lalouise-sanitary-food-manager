# Lalouise Copilot instructions

Lalouise helps restaurants label food, calculate expiration, trace handling and
movements, and monitor alerts. The [PRD](../docs/prd.md) defines product scope and
the [requirements](../docs/requisitos.md) define functional and non-functional
requirements and business rules; neither describes shipped behavior. The
[glossary](../GLOSSARY.md) defines domain terms and the [entities](../docs/entidades.md)
the domain model. Check the affected code and tests first: the [API](../api/)
starts as a Spring Boot bootstrap and the [UI](../ui/) as an Angular SSR shell.
Both applications share one Git root but have separate build roots.

## Route the request

Apply the common rules below **with or without a specification**. For routine
work, use the relevant sections directly. Open the [constitution](../.specify/memory/constitution.md)
for Spec Kit work, governance changes or conflicts.

| Request | Read and do |
| --- | --- |
| New feature or expanded scope | Match a [PRD use case](../docs/prd.md#casos-de-uso) and its [requirements](../docs/requisitos.md), align any scope or requirement change, then follow [Spec Kit](#spec-kit). |
| Fix within existing scope | Check the applicable spec, tests and reproduction. Use [RED and approval](#tests-and-approval); no new spec required. |
| Pure refactor | Identify consumers and the behavior to preserve. Use [green characterization tests](#tests-and-approval); no new spec required. |
| Documentation or technical maintenance | Check the affected sources and validate the changed files. Use `chore/*` only without behavior changes or code refactoring. No new spec required. |
| PR or release | Check [branch routing](#branches-and-pull-requests) and the evidence required for that stage. |
| Normative change or conflict | Consult [governance](../.specify/memory/constitution.md#governance). Stop conflicting work until resolved. Use `/speckit-constitution` for amendments. |

Update affected documentation in the same PR. Reclassify a chore as a fix or
refactor if it changes behavior or restructures code. Route any scope expansion
as a feature. Clarify undefined behavior with the owner rather than guessing.

## Spec Kit

Use the [project skills](skills/) from the repository root. For an existing feature,
verify that the selected `specs/<feature>/spec.md` exists and matches the request.
Check the active directory override or local `.specify/feature.json` before resuming;
stop on a stale or ambiguous selection. The feature directory is independent of Git.

1. `/speckit-specify`: link the PRD use case and the RF, RN and RNF it covers, and
   explicitly request tests. Define flow-specific rules such as expiration after a
   transfer, restaurant access or alert triggers in the spec, not the PRD or the
   requirements. Use `/speckit-clarify` for open
   decisions and `/speckit-checklist` for a focused requirements review.
2. Review the spec before `/speckit-plan`. Put implementation choices in the plan.
   Review the plan before `/speckit-tasks`. Use the resolved [local templates](../.specify/templates/overrides/)
   for all three artifacts, even when upstream examples make tests optional.
3. Check coverage and dependencies before `/speckit-implement`; use `/speckit-analyze`
   for cross-artifact checks. Require explicit test and approval tasks for every
   test set. Stop at each approval even when running a full workflow.
4. After implementation, use `/speckit-converge` to identify remaining work when needed.

## Common rules

The following sections are normative. Changes to obligations require the
[amendment process](../.specify/memory/constitution.md#governance), including
versioning and explicit project owner approval. Editorial edits use a regular PR.

### API architecture

Under `br.com.matheusfragadev.lalouise.api`, organize each feature into three packages:

- `domain`: the JPA entity is the domain entity. Keep mappings here. Coupling to
  JPA and Lombok is deliberate; keep a single model.
- `service`: implement use cases and own input/output DTOs. **Only services**
  load the entities involved, validate relationships and create, replace or remove
  links. For example, resolve and validate a restaurant before assigning it to a
  label. Never delegate this to controllers, DTOs, converters or entities.
- `controller`: accept requests, call the service and reuse its DTOs as the contract.

Reserve API `shared` for cross-cutting concerns such as security and exception handling.

### UI architecture

Group standalone Angular components by feature. Global `shared` contains only
generic layouts and content slots. Keep actions, rules and flows in the feature;
use its own `shared` for internal reuse. Local components fill the layouts.

Preserve SSR, client hydration and [strict type and template checks](../ui/tsconfig.json).
Keep browser-only globals out of server execution. The [root selector](../ui/src/app/app.ts)
is `app-root`; `app` is the [prefix](../ui/angular.json). Put routes in
[app.routes.ts](../ui/src/app/app.routes.ts), application providers in
[app.config.ts](../ui/src/app/app.config.ts) and server-specific configuration in
[app.config.server.ts](../ui/src/app/app.config.server.ts) and
[app.routes.server.ts](../ui/src/app/app.routes.server.ts). Keep Vitest specs adjacent as `*.spec.ts`.

### Environment and persistence

Treat these as requirements; verify the actual setup before relying on it.
Use Docker Compose with separate Angular, Spring Boot and PostgreSQL containers.
Version schema changes with Flyway. Use H2 for fast persistence tests. For real
integration tests, run Flyway against temporary PostgreSQL via Testcontainers,
independent of Compose. H2 success does not establish PostgreSQL compatibility.

### Tests and approval

For **each** feature or fix test set, including work outside Spec Kit:

1. **RED:** write and run tests first. Show the project owner the cases, expected
   results and observed failure. Setup failures do not prove missing behavior.
2. **Stop:** wait for explicit owner approval of that set before writing production
   code. Spec, plan and checklist reviews do not count as test approval.
3. **GREEN:** implement only what makes the tests pass and report the result.
4. **Refactor:** preserve behavior, rerun affected tests and keep them green.

For pure refactoring, present passing characterization tests and obtain the same
approval before changing code. Do not fabricate a failure. For chores, validate
the affected files (e.g. links and resolved templates for documentation).

### Validation commands

Run from the affected application root. Use targeted tests during development.

| Root | Run | Full tests and build |
| --- | --- | --- |
| [API](../api/build.gradle) | `./gradlew bootRun` | `./gradlew test` then `./gradlew build` |
| [UI](../ui/package.json) | `npm run start` | `npm test -- --watch=false` then `npm run build` |

- API (Java 25, JUnit Platform): `./gradlew test --tests 'br.com.matheusfragadev.lalouise.api.ApiApplicationTests.contextLoads'`
- UI (Angular, Vitest): `npm test -- --watch=false --include src/app/app.spec.ts`

### Branches and pull requests

| Work | Branch from | Return by PR to |
| --- | --- | --- |
| `chore/*` - documentation and technical maintenance | `main` | `main` (bypass `QA`) |
| `feature/*` - new functionality | `QA` | `QA` |
| `fix/*` - defects | `QA` | `QA` |
| `refac/*` - behavior-preserving refactors | `QA` | `QA` |

Review each PR against the applicable rules, spec, approvals and evidence.
Never push directly to `main` or `QA`. Promote application changes only by PR
from `QA` to `main`. Record chore-specific validation in the PR to `main`.
Before merging into `QA`, record passing full tests and builds for each affected
application in the PR. For database changes, also show successful Flyway migration
on PostgreSQL.

### QA and release

For each feature, record four separate approvals in the promotion PR. Identify
the version tested in `QA`, the main flow and an applicable error or boundary
case from the spec, with expected and observed results and evidence for each.

1. **Isolated:** test each service's logic with JUnit and Mockito. Test Angular
   logic and components in isolation with Vitest before black-box checks.
2. **Integration:** test each service's collaboration with mocked dependencies
   using JUnit and Mockito. Separately verify real PostgreSQL and Flyway via
   Testcontainers. Never mock the interaction under test.
3. **Black-box:** check layout and behavior on phone, tablet and desktop.
   Include affected screens and consuming components.
4. **E2E:** record all four modes separately: browser UI with a mocked API;
   HTTP API with mocked external dependencies; scripted real API and PostgreSQL
   in Compose without UI; browser with real UI, API and PostgreSQL in Compose.
   These modes satisfy only the E2E category.

Only after all tests pass and all four categories are approved may the project
owner personally validate the feature in `QA`. Require explicit manual acceptance
in the promotion PR before merging to `main`. A failure, missing evidence or
pending approval blocks its stage. After a fix, repeat affected checks and record
the new results before manual validation.
