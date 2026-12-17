# SPEC 08 — Docker Compose global para levantar todo el proyecto

> **Status:** Implemented
> **Depends on:** —
> **Date:** 2026-12-16
> **Objective:** Levantar infraestructura, backend y frontend en local con un solo `docker compose up` ejecutado desde la raíz del repositorio.

## Scope

**In:**

- `docker-compose.yml` en la raíz del repositorio (estándar, sin flags): incluye la infraestructura de `medassistant-backend/docker-compose.yml` y añade los servicios `backend` y `frontend`.
- `medassistant-backend/docker-compose.yml`: agregar `--import-realm` y volumen de lectura de `medassistant-realm.json` al servicio `keycloak` (importación automática del realm `medassistant`).
- Modificación de `medassistant-backend/Dockerfile`: quitar el `ENV SPRING_PROFILES_ACTIVE=aws` hardcodeado (la imagen deja de asumir un perfil; el perfil se inyecta desde cada entorno).
- Nuevo `medassistant-web/Dockerfile` multi-stage: `pnpm install` → `pnpm build` (con `environment.ts` generado por build args) → nginx que sirve estáticos y proxy `/api` hacia `backend:8080`.
- Nuevo `medassistant-web/nginx.conf` con el proxy de `/api` y `public/assets/silent-check-sso.html` servido por nginx.
- Overrides por env en el servicio `backend` del compose raíz: perfil `default`, MCP desactivado (`SPRING_AI_MCP_CLIENT_ENABLED=false`), datasource/chroma/issuer apuntando a los nombres de servicio de la red, `GOOGLE_AI_API_KEY` desde `.env`.
- Healthchecks y `depends_on` (postgres-app, postgres-keycloak, keycloak, backend) para un arranque sin carreras.
- `DocumentIngestionServiceImpl`: la ingestión en el store de Ollama no tumbe el arranque si Ollama no está disponible (try/catch + warning en `@PostConstruct` e `ingestNewDocument`); el perfil `default` no requiere Ollama corriendo.
- `McpDemoController`: condicionarlo con `@ConditionalOnProperty` a `spring.ai.mcp.client.enabled` (con MCP off el bean `ToolCallbackProvider` no existe y el controller rompe el arranque).
- `.env.example` en la raíz (commiteado, placeholders) y `.env` en la raíz (gitignored) con `GOOGLE_AI_API_KEY`, `GITHUB_TOKEN` y credenciales admin de Keycloak.
- Puertos: frontend `4200`, backend `8080`, keycloak `8099`, chroma `8098`, postgres `5434`/`5433` (los mismos de hoy).

**Out of scope (for future specs):**

- Documentación de READMEs (spec 09: `09-documentacion-readmes.md`).
- Ollama en el compose.
- HTTPS / reverse proxy de producción.
- Despliegue en la nube (el perfil `aws` y su `docker-compose.aws-test.yml` quedan intactos).
- Cambios en `application.yaml` o `application-aws.yml` (los overrides son solo por env en el compose).
- `medassistant-web/nginx.conf` con reescritura de rutas Angular (el `baseHref`/rutas se sirven tal cual; si hay deep-linking roto, es otro spec).
- Modificar `proxy.conf.js` o el dev server de Angular (el flujo local `pnpm start` sigue igual).

## Data model

Esta feature no introduce estructuras de datos nuevas ni toca entidades, DTOs, tablas ni TypeScript. Solo define un contrato de configuración:

```bash
# .env (raíz, gitignored) — variables del compose
GOOGLE_AI_API_KEY=           # requerida: sin ella el backend default no arranca
GITHUB_TOKEN=                # requerida por el yaml (placeholder ${GITHUB_TOKEN}); inerte con MCP off
KEYCLOAK_ADMIN=admin         # default: admin
KEYCLOAK_ADMIN_PASSWORD=admin  # default: admin (indicar en .env.example que el default es admin)
```

```dockerfile
# medassistant-web/Dockerfile — build args con defaults (los mismos valores del realm)
ARG KEYCLOAK_URL=http://localhost:8099
ARG KEYCLOAK_REALM=medassistant
ARG KEYCLOAK_CLIENT_ID=medassitant-client
```

Convención:

- El backend en container corre el perfil `default` (MCP off), con env override de `SPRING_DATASOURCE_URL`, `SPRING_AI_VECTORSTORE_CHROMA_URL`, `SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI` y `..._JWK_SET_URI` hacia los nombres de servicio de la red del compose.
- `ISSUER_URI` sigue siendo `http://localhost:8099/realms/medassistant` (el claim del token que ve el navegador); las claves JWT se traen por `JWK_SET_URI` = `http://keycloak:8080/realms/medassistant/protocol/openid-connect/certs` (interno Keycloak es 8080; 8099 es solo el mapeo al host).

## Implementation plan

Cada paso se commitea en su propio repo (commits por proyecto, nunca en la raíz salvo archivos raíz).

1. **Backend — Dockerfile:** quitar `ENV SPRING_PROFILES_ACTIVE=aws` de `medassistant-backend/Dockerfile` (el perfil lo inyecta cada entorno). Verificación: `docker build -f medassistant-backend/Dockerfile medassistant-backend` compila la imagen.
2. **Backend — Keycloak auto-import:** en `medassistant-backend/docker-compose.yml`, servicio `keycloak`: `command: start-dev --import-realm` + volumen `./medassistant-realm.json:/opt/keycloak/data/import/medassistant-realm.json:ro`. Verificación: `docker compose up -d` en `medassistant-backend` → `curl` a la admin API (o UI `:8099`) confirma el realm `medassistant` listo sin importación manual.
3. **Frontend — nginx:** crear `medassistant-web/nginx.conf`: proxy `/api/` → `http://backend:8080`, servir estáticos y `/assets/silent-check-sso.html`. Verificación: incluida en el paso 4.
4. **Frontend — Dockerfile:** crear `medassistant-web/Dockerfile` multi-stage (node+pnpm: `pnpm install` → copiar template a `environment.ts` con `ARG KEYCLOAK_URL/REALM/CLIENT_ID` → `pnpm build`; stage final nginx copiando `dist/` + `nginx.conf`). Verificación: `docker build -f medassistant-web/Dockerfile medassistant-web` completa sin errores.
5. **Raíz — env:** crear `.env.example` (placeholders + comentarios indicando defaults admin/admin) y agregar `.env` al `.gitignore` de la raíz. Verificación: `docker compose config` falla por falta de `GOOGLE_AI_API_KEY` si no hay `.env` (se espera); con `.env` creado, `docker compose config` valida.
6. **Raíz — compose global:** crear `docker-compose.yml` en la raíz: `include: medassistant-backend/docker-compose.yml` + servicios `backend` (build desde el Dockerfile existente, env overrides de perfil/MCP/red, healthcheck, `depends_on` con `condition: service_healthy`) y `frontend` (build desde `medassistant-web`, puerto `4200:80`, `depends_on: backend`). Verificación: `docker compose up -d --build` desde la raíz levanta los 8 servicios.
7. **Verificación integral:** `docker compose up -d --build` en limpio (`down -v` primero) → abrir `http://localhost:4200`, login `gabriel`/`password123` vía SSO, enviar un chat y ver respuesta de Gemini. Verificación: criterios de aceptación completos.

## Acceptance criteria

Arranque:

- [ ] Desde un clone limpio con submódulos, crear `.env` desde `.env.example` con `GOOGLE_AI_API_KEY` válida y ejecutar `docker compose up -d --build` en la raíz levanta los 8 servicios (2 postgres, keycloak, chroma, backend, frontend) sin errores.
- [ ] El primer arranque importa el realm `medassistant` automáticamente (sin importación manual en la UI de Keycloak).
- [ ] `docker compose ps` muestra backend y frontend `healthy` (o `running` con healthcheck OK) tras el arranque; no hay restart en loop.
- [ ] Backend corre con perfil `default` y MCP desactivado (logs sin intentos de arrancar los stdio de Windows ni error por `GITHUB_TOKEN` ausente/inerte).

Funcional:

- [ ] `http://localhost:4200` sirve la app Angular (build de producción, sin error de consola por ambiente).
- [ ] Login con `gabriel`/`password123` completa el SSO (silent-check-sso funciona desde nginx).
- [ ] Enviando un mensaje en el chat se obtiene respuesta de Gemini (GOOGLE_AI_API_KEY fluja al backend).
- [ ] Las llamadas `/api` desde el navegador llegan al backend (proxy nginx → `backend:8080`, sin 404/502).
- [ ] El JWT emitido por Keycloak se valida en backend (issuer `localhost:8099`, claves traídas por `jwk-set-uri` al servicio keycloak).

No regresión:

- [ ] `docker compose up -d` dentro de `medassistant-backend` sigue funcionando por separado e importa el realm solo.
- [ ] El flujo local sin Docker (`mvnw spring-boot:run` + `pnpm start`) sigue funcionando igual (sin cambios en `application.yaml` ni `proxy.conf.js`).
- [ ] La imagen construida por el Dockerfile del backend ya no fuerza el perfil `aws` (grep sin `SPRING_PROFILES_ACTIVE` en el Dockerfile).
- [ ] `.env` no está commiteado; `.env.example` sí, con `GOOGLE_AI_API_KEY` y `GITHUB_TOKEN` como placeholders y defaults admin/admin documentados.
- [ ] `medassistant-backend/docker-compose.aws-test.yml` sin cambios.

Verificación por repo:

- [ ] `mvnw.cmd -q compile` y `mvnw.cmd test` pasan en backend.
- [ ] `pnpm build` y `pnpm test` pasan en frontend.
- [ ] `docker compose config` valida el compose raíz con el `.env` presente.

## Decisions taken and discarded

- **Yes:** dos specs (08 infraestructura docker, 09 documentación READMEs). Toca 4 áreas; los READMEs documentan comandos del compose, así que 09 depende de 08.
- **Yes:** un solo `docker compose up` desde la raíz levanta todo (infra + backend + frontend). Es lo que encaja con «simples pasos para el equipo».
- **Yes:** `include:` del compose de infra del backend. No duplica servicios; quien ya usa `medassistant-backend/docker-compose.yml` sigue igual.
- **Yes:** perfil `default` para el backend en container. El equipo ya necesita `GOOGLE_AI_API_KEY` igual; el perfil `aws` es de producción (pgvector, otro esquema).
- **Yes:** MCP desactivado solo por env (`SPRING_AI_MCP_CLIENT_ENABLED=false`) en el compose raíz. Las rutas MCP están hardcodeadas a Windows; no se toca `application.yaml` y el flujo local sin Docker queda intacto.
- **Yes:** reutilizar el `Dockerfile` del backend existente y quitarle el `ENV SPRING_PROFILES_ACTIVE=aws`. Una imagen, muchos entornos; el perfil siempre se inyecta desde fuera (compose, k8s, etc.).
- **Yes:** frontend nginx + build de producción. Más simple y rápido para el equipo que un dev server contenedorizado; el dev con `pnpm start` sigue disponible para quien desarrolla.
- **Yes:** puertos frontend `:4200` y backend `:8080`. El equipo ya usa esas URLs; cero confusión entre flujo docker y flujo local.
- **Yes:** auto-import del realm montando `medassistant-realm.json` en `/opt/keycloak/data/import`. Un `up` deja el realm listo; el archivo es la fuente de verdad y no solo sirve para pruebas.
- **Yes:** healthchecks + `depends_on condition: service_healthy` (postgres×2, keycloak, backend). Sin ellos el primer `up` falla por carreras.
- **Yes:** ingestión de Ollama tolerante a fallos en el perfil `default`. `DocumentIngestionServiceImpl.ingest()` ingiere en ambos stores; sin Ollama el `@PostConstruct` devolvía `Connection refused` y el backend no arrancaba. Con try/catch el arranque no depende de Ollama (la collection `medassistant_ollama` queda vacía hasta la próxima ingestión). Requisito de que un usuario nuevo solo con la API key de Gemini levante la app.
- **Yes:** `McpDemoController` condicionado a `spring.ai.mcp.client.enabled=true`. Con MCP off no existe el bean `ToolCallbackProvider` que el controller inyecta; sin la anotación el arranque falla. La demo MCP desaparece cuando está desactivada, coherente con el estado.
- **Yes:** `.env.example` commiteado + `.env` gitignored. Los defaults admin/admin quedan documentados en el ejemplo.
- **Yes:** issuer y jwk-set-uri separados. El navegador ve tokens con issuer `http://localhost:8099/...`; el backend container no puede resolver `localhost:8099` hacia Keycloak — `JWK_SET_URI` apunta al servicio `keycloak` en la red, `ISSUER_URI` conserva el claim esperado.
- **No:** perfil `aws` en el compose global. Usa pgvector/`schema-aws.sql` y apunta a otra infraestructura; sería confundir entornos.
- **No:** editar `application.yaml` para desactivar MCP o cambiar URLs. Rompería el flujo local sin Docker; todo es override por env.
- **No:** dev server de Angular en container. Duplica el flujo de desarrollo sin aportar a «levantar el proyecto».
- **No:** Ollama en el compose. Es un modelo local opcional; su inclusión tendría su propio spec.
- **No:** HTTPS ni despliegue en la nube. Fuera del objetivo «local en simples pasos».
- **No:** mover o renombrar el compose de infra del backend. El `include` lo conserva donde está.

## Risks

| Risk | Mitigation |
| --- | --- |
| Backend no arranca: `issuer-uri` apunta a `localhost:8099` y el container no lo resuelve | Override de `JWK_SET_URI` hacia `http://keycloak:8080/.../certs` (puerto interno); `ISSUER_URI` conserva el claim del token. Verificación del login SSO en el paso 7. |
| `${GITHUB_TOKEN}` sin resolver rompe el binding de propiedades aunque MCP esté off | MCP off hace que no se creen los beans de stdio connections; si igual falla, setear `GITHUB_TOKEN=` vacío en `.env.example`. |
| Carrera backend ↔ keycloak en el primer `up` | Healthcheck en keycloak (endpoint de admin) + `depends_on: service_healthy`; idem postgres×2. |
| `GOOGLE_AI_API_KEY` ausente → el backend default no arranca (beans de Gemini fallan) | `docker compose config` valida la variable; documentado como obligatoria en `.env.example`. |
| Sin Ollama, la ingestión del `@PostConstruct` falla (`Connection refused localhost:11434`) y el backend no arranca | try/catch en `DocumentIngestionServiceImpl` (ingestión Ollama tolerante); warning en logs. |
| MCP off → `McpDemoController` no encuentra el bean `ToolCallbackProvider` y el backend no arranca | `@ConditionalOnProperty` en el controller: sin MCP no se registra. |
| Realm importado solo la primera vez (volumen de keycloak ya existente con datos previos) | `docker compose down -v` en la primera verificación regenera volumes; documentar en el spec 09 (READMEs). |
| Build de frontend rompe porque `environment.ts` no existe (está gitignored) | El Dockerfile copia `environment.template.ts` → `environment.ts` con los build args antes de `pnpm build`. |
| nginx no encuentra rutas Angular con deep-linking (recargar en `/agent/open`) | El `baseHref` por defecto es `/`; si hay 404 en recarga, agregar try_files al `nginx.conf` en el mismo spec (aceptado como parte del paso 3). |
| Imagen backend reutilizada con perfil equivocado en otro entorno | El Dockerfile ya no fija perfil; cada entorno lo inyecta. Riesgo eliminado por diseño. |

## What is **not** in this spec

- Documentación de READMEs — spec 09 (`09-documentacion-readmes.md`).
- Ollama en el compose.
- HTTPS o reverse proxy de producción.
- Despliegue en la nube (perfil `aws`, `docker-compose.aws-test.yml` intactos).
- Cambios en `application.yaml` o `application-aws.yml`.
- Dev server de Angular en container; `proxy.conf.js` y el flujo `pnpm start` sin cambios.
- Modificar el realm `medassistant-realm.json` o el cliente `medassitant-client`.

Cada uno, si algún día aterriza, va en su propio spec.
