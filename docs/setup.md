# Guía de setup para desarrolladores nuevos

Puesta en marcha completa del proyecto desde un clone limpio. Sigue las secciones en orden: lo obligatorio (Docker + Gemini) arriba, lo opcional (MCP, Ollama) abajo.

Resumen rápido en el [README raíz](../README.md); el detalle vive aquí.

## 1. Requisitos previos

- **Docker + Docker Compose** — método principal (frontend, backend e infra en containers).
- **Clave de Google AI** (Gemini) — obligatoria; sin ella el backend no arranca.
- Solo si vas a desarrollar **sin Docker**: Java 21 + Maven wrapper (incluido), Node.js + pnpm (`corepack enable`).

## 2. Clonar con submódulos

```bash
git clone --recurse-submodules https://github.com/<user>/medassistant.git
cd medassistant
```

Si ya clonaste sin submódulos:

```bash
git submodule update --init --recursive
```

Flujo completo de submódulos en [`git-submodules.md`](../git-submodules.md).

## 3. Crear el `.env` y obtener la API key de Gemini

1. Abre [Google AI Studio — API keys](https://aistudio.google.com/apikey).
2. Inicia sesión con tu cuenta Google.
3. Crea un proyecto (o selecciona uno existente) y pulsa **Create API key**.
4. Copia la key generada (empieza por `AIza`).
5. Crea el archivo `.env` en la raíz y pega la key:

   ```bash
   cp .env.example .env
   ```

   Edita `.env` y completa:

   ```bash
   GOOGLE_AI_API_KEY=tu-key-aqui
   ```

   Variables opcionales (defaults `admin`/`admin`): `KEYCLOAK_ADMIN`, `KEYCLOAK_ADMIN_PASSWORD`.

Template completo en [`.env.example`](../.env.example).

## 4. Levantar todo con Docker

Desde la raíz del repositorio:

```bash
docker compose up -d --build
```

Estado y logs:

```bash
docker compose ps
docker compose logs -f backend
```

Puertos:

| Servicio            | Puerto |
| ------------------- | ------ |
| Frontend (nginx)    | `4200` |
| Backend             | `8080` |
| Keycloak            | `8099` |
| Chroma              | `8098` |
| Postgres (app)      | `5434` |
| Postgres (Keycloak) | `5433` |

El realm `medassistant` se importa automáticamente en Keycloak. Si Keycloak ya tiene un volume con datos previos, el realm no se reimporta: usa `docker compose down -v` antes del primer `up`.

Parar: `docker compose down` · Reset total: `docker compose down -v`.

## 5. Verificar el arranque

1. Abre `http://localhost:4200`.
2. Inicia sesión con el usuario de prueba:

   | Usuario   | Contraseña    | Rol                              |
   | --------- | ------------- | -------------------------------- |
   | `gabriel` | `password123` | `PATIENT` (realm `medassistant`) |

3. Envía un mensaje en el chat y comprueba que la respuesta llega (Gemini).

Si el login falla, revisa `docker compose logs -f keycloak` y `docker compose logs -f backend`.

## 6. Desarrollo local sin Docker

Alternativa con hot-reload para backend y frontend.

### 6.1 Infraestructura

```bash
cd medassistant-backend
docker compose up -d
```

### 6.2 Importar el realm Keycloak manualmente

En `http://localhost:8099` (admin, defaults `admin`/`admin`):

1. **Add realm** → importa [`medassistant-backend/medassistant-realm.json`](../medassistant-backend/medassistant-realm.json).
2. Cliente del frontend: `medassitant-client` (el typo es real).

### 6.3 Backend (`:8080`)

```bash
cd medassistant-backend
set GOOGLE_AI_API_KEY=tu-key-aqui      # Windows (PowerShell: $env:GOOGLE_AI_API_KEY="...")
export GOOGLE_AI_API_KEY=tu-key-aqui   # POSIX
mvnw.cmd spring-boot:run               # POSIX: ./mvnw spring-boot:run
```

- Variables de entorno: `GOOGLE_AI_API_KEY` (obligatoria), `GITHUB_TOKEN` (ver §7).
- El perfil `default` crea el schema (`ddl-auto: create-drop`) y reseedea datos con `DataLoader` en cada arranque.
- Verificación: `mvnw.cmd -q compile` y `mvnw.cmd test`.

### 6.4 Frontend (`:4200`, proxy `/api` → `:8080`)

```bash
cd medassistant-web
cp src/environments/environment.template.ts src/environments/environment.ts
# completar keycloak.url, keycloak.realm, keycloak.clientId
pnpm install
pnpm start
```

`src/environments/*` está gitignored (solo existe el template).

Detalle de cada proyecto en [`medassistant-backend/README.md`](../medassistant-backend/README.md) y [`medassistant-web/README.md`](../medassistant-web/README.md). Convenciones en [`AGENTS.md`](../AGENTS.md).

## 7. `GITHUB_TOKEN` y MCP (opcional)

Los clientes MCP (stdio) de `application.yaml` exponen tools extra (filesystem, GitHub, engram). Solo hacen falta en el **flujo local con MCP**; el compose global los desactiva (`SPRING_AI_MCP_CLIENT_ENABLED=false`).

- **Cuándo se necesita `GITHUB_TOKEN`:** solo si corres el backend local y quieres el tool de GitHub. Sin ella, `${GITHUB_TOKEN}` falla al arrancar.
- **Cómo desactivarlo:** no exportes `GITHUB_TOKEN` y arranca con

  ```bash
  mvnw.cmd spring-boot:run -Dspring-boot.run.arguments=--spring.ai.mcp.client.enabled=false
  ```

  o exporta `SPRING_AI_MCP_CLIENT_ENABLED=false`.
- Las entradas MCP de `application.yaml` tienen rutas Windows hardcodeadas (`C:\Program Files\nodejs\...`, `C:\Users\PC\go\bin\engram.exe`): en otras máquinas ajusta o deshabilita esas conexiones.

## 8. Ollama (opcional)

**No es requisito.** El perfil `default` funciona solo con Gemini; instala Ollama solo si quieres modelos locales.

### 8.1 Instalación

- **Windows:** descarga el instalador desde [https://ollama.com/download](https://ollama.com/download) o `winget install Ollama.Ollama`.
- **Mac / Linux:**

  ```bash
  curl -fsSL https://ollama.com/install.sh | sh   # Linux
  brew install ollama                             # macOS
  ```

### 8.2 Modelos

```bash
ollama pull gemma4:latest
ollama pull nomic-embed-text
```

Comprueba que el daemon responde en `http://localhost:11434`.

### 8.3 Cambiar al perfil `ollama`

```bash
cd medassistant-backend
mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=ollama   # POSIX: ./mvnw spring-boot:run -Dspring-boot.run.profiles=ollama
```

**Qué cambia respecto al perfil `default`:**

| Aspecto               | `default`                          | `ollama`                                     |
| --------------------- | ---------------------------------- | -------------------------------------------- |
| Chat / embeddings     | Gemini (API key obligatoria)       | Ollama local `:11434` (sin API key de Google)|
| Config                | `application.yaml`                 | añade `application-ollama.yml` (modelos, URL)|
| Vector store          | Colección `medassistant` (Gemini)  | Colección `medassistant_ollama` (nomic)      |
| Persistencia          | Chroma + Postgres                  | Chroma + Postgres (igual)                    |

La selección de modelo (`gemini` u `ollama`) se hace por request vía el resolver de clientes; con el perfil `ollama` activo, el modelo `ollama` usa tu daemon local. Requiere la infra (§6.1) levantada.

## Enlaces

- [README raíz](../README.md) — arquitectura, comandos y specs
- [`AGENTS.md`](../AGENTS.md) — convenciones de ambos proyectos
- [`git-submodules.md`](../git-submodules.md) — flujo de submódulos
- [`medassistant-backend/README.md`](../medassistant-backend/README.md) — detalle del backend
- [`medassistant-web/README.md`](../medassistant-web/README.md) — detalle del frontend
