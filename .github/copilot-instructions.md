# Copilot instructions

## Project context

- `docs/prd.md` is the product source of truth. It describes a sanitary food-management system centered on food labels, expiration, handling/movement history, restaurants, users, and notifications.
- `api/` and `ui/` are separate application roots with separate build and test commands. The API is currently only a Spring Boot bootstrap (`ApiApplication`); it has no HTTP controllers or domain implementation yet. Treat the PRD as intended behavior, not as evidence that those features already exist.
- `ui/` is an Angular standalone application with routing, server-side rendering, and client hydration. Keep new UI code compatible with SSR; avoid browser-only globals during server rendering.
- `.specify/memory/constitution.md` still contains template placeholders. Do not treat them as adopted project rules. For feature work, use the installed `/speckit-*` skills and ground specifications in `docs/prd.md`.

## Build and test

Run commands from the corresponding application directory:

| Area | Build / run | Tests |
| --- | --- | --- |
| API (`api/`) | `./gradlew build`; run the current Spring Boot bootstrap with `./gradlew bootRun` | `./gradlew test`; single test: `./gradlew test --tests 'br.com.matheusfragadev.lalouise.api.ApiApplicationTests.contextLoads'` |
| UI (`ui/`) | `npm run build`; development server: `npm run start` | `npm test`; single spec: `npm test -- --include src/app/app.spec.ts` |

The API uses Java 25, Gradle, and JUnit 5. The UI test target uses Vitest. No lint script or lint target is configured.

## Code conventions

- Keep Angular components standalone and use the existing `app` root selector. Route definitions belong in `ui/src/app/app.routes.ts`; application-wide providers belong in `app.config.ts`, with server-specific setup in `app.config.server.ts`.
- Preserve the UI's strict TypeScript and Angular template checks configured in `ui/tsconfig.json`.
- Keep Angular component tests in adjacent `*.spec.ts` files and run them with the Vitest-backed Angular test target.
- Place backend Java code under the existing `br.com.matheusfragadev.lalouise.api` package hierarchy. Existing backend tests use JUnit 5 with Spring's `@SpringBootTest`.
