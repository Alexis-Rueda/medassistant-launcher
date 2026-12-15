# AGENTS.md

Two independent projects, each with its own git repo (commits must be made per project; the root dir is not a repo):

- `medassistant-backend/` — Spring Boot 4.1.1 (Java 21, Spring AI 2.0.1, Lombok)
- `medassistant-web/` — Angular 22 + pnpm

## Backend (`medassistant-backend/`)

Commands (Windows: `mvnw.cmd`, POSIX: `./mvnw`):

- Run: `mvnw.cmd spring-boot:run` (port 8080)
- Verify: `mvnw.cmd -q compile` → `mvnw.cmd test`
- Single test: `mvnw.cmd test -Dtest=MedassistantApplicationTests`
- No lint/format tooling configured.

Setup:

- Infra first: `docker compose up -d` → Postgres app `:5434`, Keycloak `:8099` (DB `:5433`), Chroma `:8098`.
- Import `medassistant-realm.json` (project root) into Keycloak; frontend client id is `medassitant-client` (typo is real).
- Default profile startup additionally needs `GOOGLE_AI_API_KEY` (Gemini chat + embedding beans fail without an api-key) and `GITHUB_TOKEN` (MCP stdio config has `${GITHUB_TOKEN}`). MCP stdio entries in `application.yaml` hardcode Windows paths (`C:\Program Files\nodejs\...`, `C:\Users\PC\go\bin\engram.exe`) — fix or disable on other machines. The `aws` profile disables MCP clients.
- Profiles: default (Gemini + Ollama + Chroma), `gemini`, `ollama` (needs local Ollama `:11434`), `aws` (production: Gemini + pgvector, `schema-aws.sql`, used by the Dockerfile). Profile-specific beans use `@Profile("aws")` / `@Profile("!aws")` pairs (`ClientResolver*`, `AssistantConfig`).
- Dev DB is `ddl-auto: create-drop`; `DataLoader` reseeds doctors/appointments/patients on every start. Chat memory tables are recreated too (`initialize-schema: always`).

Conventions:

- Layering: `controller` → `service` (interface + `*Impl`) → `repository`; AI glue in `config/`, `agent/`, `tools/`.
- Prompts live in `src/main/resources/prompts/*.st` (Spring AI prompt templates), loaded as classpath resources.
- Tests: only a `@SpringBootTest` context-load test — it requires the full stack above to pass.
- User-facing strings/comments are in Spanish.

## Frontend (`medassistant-web/`)

- Package manager is **pnpm** (`packageManager: pnpm@12.8.1`); never use npm/yarn.
- Commands: `pnpm start` (dev server :4200, proxies `/api` → `localhost:8080` and strips the cookie header — auth is Bearer token via keycloak-angular), `pnpm build` (typecheck happens here; no separate typecheck script), `pnpm test` (Vitest via `@angular/build:unit-test`).
  - One-shot run / single file: `pnpm ng test --watch=false --include src/app/app.spec.ts`
- No linter; formatting only via Prettier config (`.prettierrc`, printWidth 100, singleQuote): `pnpm exec prettier --write .`
- `src/environments/*` is gitignored except `environment.template.ts` — a fresh clone has no `environment.ts`, so build/serve fails until you copy the template (or `environment.development.ts`). Values: Keycloak url/realm/clientId, `apiUrl: '/api'`.
- Path aliases (tsconfig): `@shared/*`, `@auth/*`, `@environments/*`.
- Auth: Keycloak with `check-sso` + silent SSO (`public/assets/silent-check-sso.html`); routes guarded by `canActivateAuthRole` with `data.role` (`PATIENT`/`ADMIN`), matching backend `SecurityConfig` (`/api/v1/**` requires those roles).
- Keycloak demo user (realm `medassistant`, dev only): `gabriel` / `password123` (role `PATIENT`).
- Frontend style rules: follow `medassistant-web/AGENTS.md` (signals, native control flow, `input()`/`output()`, no `ngClass`/`ngStyle`, WCAG AA/axe).
