# Medassistant

Demo médica construida con **Spring AI** (backend) y **Angular** (frontend). Un asistente conversacional con chat, agentes con tools, análisis de documentos y dashboard, protegido con Keycloak.

Este repositorio raíz orquesta dos proyectos como **git submodules** más las specs del flujo de trabajo spec-driven.

**¿Nuevo en el proyecto?** Empieza por la guía completa de puesta en marcha: [`docs/setup.md`](docs/setup.md). El resto de este README es referencia rápida.

## Stack

| Capa     | Tecnología                                                                        |
| -------- | --------------------------------------------------------------------------------- |
| Backend  | Java 21, Spring Boot 4.1.1, Spring AI 2.0.1, Lombok                               |
| Frontend | Angular 22 (standalone, signals), pnpm 12, Vitest                                 |
| Auth     | Keycloak 26.2.5 (realm `medassistant`)                                            |
| Datos    | PostgreSQL 17 (app + Keycloak), Chroma (embeddings)                               |
| IA       | Gemini (default/`gemini`), Ollama (local), AWS (producción)                       |
| Infra    | Docker Compose (global en la raíz + infra del backend), Dockerfile (perfil `aws`) |

## Estructura del repositorio

```
medassistant/
├── medassistant-backend/   # submodule — Spring Boot (github.com/Alexis-Rueda/medassistant)
├── medassistant-web/       # submodule — Angular (github.com/Alexis-Rueda/medassistant-web)
├── specs/                  # specs aprobadas/implementadas (01–09)
├── docker-compose.yml      # compose global: infra + backend + frontend
├── .env.example            # template de variables para docker compose
├── AGENTS.md               # instrucciones de ambos proyectos
├── git-submodules.md       # guía de uso de los submodules
└── README.md               # este archivo
```

Cada submódulo tiene su propio README y su propio repo git: los commits se hacen **por proyecto**, nunca en la raíz a menos que cambien submódulos/config.

## Arquitectura

```
                        ┌─────────────────────────────────────┐
                        │         medassistant-web            │
                        │   Angular 22 · pnpm · signals       │
                        │   /home  /agent  /analysis  /demo   │
                        │   Keycloak SSO (check-sso)          │
                        └────────────────┬────────────────────┘
                                         │ Bearer token · /api
                                         ▼
                        ┌─────────────────────────────────────┐
                        │        medassistant-backend         │
                        │  Spring Boot 4.1.1 · Spring AI 2.0.1│
                        │                                     │
                        │  controller: Chat · Agent ·         │
                        │  Analysis · Dashboard · Document ·  │
                        │  McpDemo                            │
                        │  agent/orchestrator · tools         │
                        │  (citas, doctores, pacientes,       │
                        │   fármacos)                         │
                        └───────┬──────────────┬──────────────┘
                                │              │
              ┌─────────────────┼──────────────┼──────────────────┐
              ▼                 ▼              ▼                  ▼
      Postgres (app)     Postgres (Keycloak)  Chroma         Gemini / Ollama
        :5434                :5433           :8098             (IA)
```

**Flujo de la demo:** el usuario se autentica en Keycloak → el frontend envía `Bearer` token a `/api` → el backend resuelve el usuario y orquesta el asistente con Spring AI (`ChatClient`, tools, RAG sobre Chroma, memoria de conversación).

## Requisitos

- Docker + Docker Compose (método principal)
- Para desarrollo local sin Docker: Java 21 + Maven wrapper (incluido), Node.js + pnpm (`corepack enable`)
- `GOOGLE_AI_API_KEY` (Gemini) y `GITHUB_TOKEN` (MCP GitHub, solo flujo local con MCP)

## Puesta en marcha

### Método principal: Docker

Levanta infraestructura, backend y frontend con un solo comando desde la raíz. Guía completa paso a paso en [`docs/setup.md`](docs/setup.md).

**1. Clona con submódulos** (ver [Git submodules](#git-submodules)).

**2. Crea el archivo `.env`:**

```bash
cp .env.example .env
# completar GOOGLE_AI_API_KEY (obligatoria)
```

**3. Levanta todo:**

```bash
docker compose up -d --build
```

Abre `http://localhost:4200` e inicia sesión con el usuario de prueba. El realm `medassistant` se importa automáticamente en Keycloak (sin importación manual).

| Servicio            | Puerto |
| ------------------- | ------ |
| Frontend (nginx)    | `4200` |
| Backend             | `8080` |
| Keycloak            | `8099` |
| Chroma              | `8098` |
| Postgres (app)      | `5434` |
| Postgres (Keycloak) | `5433` |

Estado y logs:

```bash
docker compose ps
docker compose logs -f backend
docker compose down          # parar
docker compose down -v       # parar y borrar volumes (regenera datos y realm)
```

**Reinicio limpio (primera verificación):** si Keycloak ya tiene un volume con datos previos, el realm no se reimporta; usa `docker compose down -v` antes del primer `up`.

**Usuario de prueba (solo desarrollo):**

| Usuario   | Contraseña    | Rol                              |
| --------- | ------------- | -------------------------------- |
| `gabriel` | `password123` | `PATIENT` (realm `medassistant`) |

### Desarrollo local sin Docker

Alternativa para desarrollar con hot-reload (sin containers de app). Detalle completo en [`docs/setup.md`](docs/setup.md).

**1. Infraestructura:**

```bash
cd medassistant-backend
docker compose up -d
```

Importa `medassistant-backend/medassistant-realm.json` en Keycloak (`:8099`, realm `medassistant`). Cliente del frontend: `medassitant-client` (el typo es real).

**2. Backend** (`:8080`):

```bash
cd medassistant-backend
mvnw.cmd spring-boot:run        # Windows — POSIX: ./mvnw spring-boot:run
```

- Variables de entorno: `GOOGLE_AI_API_KEY`, `GITHUB_TOKEN`
- El perfil default crea el schema (`ddl-auto: create-drop`) y reseedea datos con `DataLoader` en cada arranque
- Los MCP stdio de `application.yaml` rutean rutas Windows; en otras máquinas ajustar o deshabilitar

Verificación:

```bash
mvnw.cmd -q compile
mvnw.cmd test
```

**3. Frontend** (`:4200`, proxy `/api` → `:8080`):

```bash
cd medassistant-web
cp src/environments/environment.template.ts src/environments/environment.ts
# completar keycloak.url, keycloak.realm, keycloak.clientId
pnpm install
pnpm start
```

`src/environments/*` está gitignored (solo existe el template).

Detalle de cada proyecto en [`medassistant-backend/README.md`](medassistant-backend/README.md) y [`medassistant-web/README.md`](medassistant-web/README.md).

## Comandos

Tabla maestra de comandos (docker + local). Cada submódulo documenta solo sus propios comandos en su README.

| Contexto         | Comando                                             | Descripción                               |
| ---------------- | --------------------------------------------------- | ----------------------------------------- |
| raíz             | `docker compose up -d --build`                      | Levanta todo (infra + backend + frontend) |
| raíz             | `docker compose ps`                                 | Estado de los servicios                   |
| raíz             | `docker compose logs -f backend`                    | Logs del backend                          |
| raíz             | `docker compose down`                               | Para los servicios                        |
| raíz             | `docker compose down -v`                            | Para y borra volumes (reset total)        |
| raíz             | `cp .env.example .env`                              | Crea el archivo de variables              |
| backend (docker) | `docker compose up -d` (en `medassistant-backend/`) | Solo infraestructura                      |
| backend (local)  | `mvnw.cmd spring-boot:run`                          | Servidor dev `:8080`                      |
| backend (local)  | `mvnw.cmd -q compile`                               | Compila                                   |
| backend (local)  | `mvnw.cmd test`                                     | Tests (context-load)                      |
| frontend (local) | `pnpm install`                                      | Dependencias                              |
| frontend (local) | `pnpm start`                                        | Dev server `:4200`                        |
| frontend (local) | `pnpm build`                                        | Build + typecheck                         |
| frontend (local) | `pnpm test`                                         | Vitest                                    |
| frontend (local) | `pnpm exec prettier --write .`                      | Formato (no hay linter)                   |

## Perfiles Spring Boot

| Perfil   | Modelos               | Persistencia                                         |
| -------- | --------------------- | ---------------------------------------------------- |
| default  | Gemini + Ollama       | Chroma + Postgres                                    |
| `gemini` | Gemini                | Chroma + Postgres                                    |
| `ollama` | Ollama local `:11434` | Chroma + Postgres                                    |
| `aws`    | Gemini                | pgvector (`schema-aws.sql`), usado por el Dockerfile |

En el compose global el backend corre con el perfil `default` y MCP desactivado (`SPRING_AI_MCP_CLIENT_ENABLED=false`).

## Git submodules

Clonar con submódulos:

```bash
git clone --recurse-submodules https://github.com/<user>/medassistant.git
```

Si ya clonaste sin ellos:

```bash
git submodule update --init --recursive
```

Actualizar referencias a los últimos commits de sus ramas:

```bash
git submodule update --remote
```

**Orden importante:** primero actualizar y hacer `push` en el submódulo, después en el repositorio raíz. Al revés se pierden las referencias y hay que resolver conflictos. Detalle completo en [`git-submodules.md`](git-submodules.md).

## Specs

Flujo spec-driven en [`specs/`](specs/): se aprueba el `.md` antes de implementar (`/spec-impl` crea la rama `spec-NN-slug`).

| Spec                                         | Título                                                   | Estado      |
| -------------------------------------------- | -------------------------------------------------------- | ----------- |
| [01](specs/01-presentacion-spring-ai.md)     | Presentación web de Spring AI para la demo               | Approved    |
| [02](specs/02-sugerencias-chat-demo.md)      | Sugerencias de chat por vista para la demo               | Implemented |
| [03](specs/03-vistas-agent.md)               | Implementación de las vistas de Agent                    | Implemented |
| [04](specs/04-vistas-analysis.md)            | Implementación de las vistas de Analysis                 | Implemented |
| [05](specs/05-dashboard-home.md)             | Dashboard de resumen en la home                          | Implemented |
| [06](specs/06-sugerencias-agent-analysis.md) | Sugerencias múltiples con badges en Agent y Analysis     | Implemented |
| [07](specs/07-conversacion-por-vista.md)     | Conversación persistente por vista en /agent y /analysis | Implemented |
| [08](specs/08-docker-compose-global.md)      | Docker Compose global para levantar todo el proyecto     | Implemented |
| [09](specs/09-documentacion-readmes.md) | Documentación README principal y de submódulos | Implemented |

## Guías del proyecto

- [`AGENTS.md`](AGENTS.md) — convenciones, comandos y reglas de ambos proyectos
- [`medassistant-backend/README.md`](medassistant-backend/README.md) — detalle del backend
- [`medassistant-web/README.md`](medassistant-web/README.md) — detalle del frontend (Angular)
- [`git-submodules.md`](git-submodules.md) — flujo completo de submodules
