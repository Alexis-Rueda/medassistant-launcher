# SPEC 09 — Documentación README principal y de submódulos

> **Status:** Implemented
> **Depends on:** SPEC 08 (el flujo docker documentado es el del compose global)
> **Date:** 2026-12-16
> **Objective:** Reescribir los 3 READMEs (raíz, backend, frontend) en español para que un dev nuevo levante el proyecto con docker siguiendo el README raíz.

## Scope

**In:**

- `README.md` (raíz): reescribir la sección «Puesta en marcha» con el flujo docker del SPEC 08 como método principal (`docker compose up -d --build` desde la raíz), y el flujo manual actual como «Desarrollo local sin Docker». Mantener el diagrama ASCII de arquitectura tal cual. Tabla maestra única de comandos (docker + local). Tabla de specs actualizada con 08 y 09. Español.
- `medassistant-backend/README.md`: reescribir completo (hoy es un stub de 1 línea en UTF-16) — stack, estructura de capas (`controller`/`service`/`repository`/`config`/`agent`/`tools`), comandos `mvnw`, perfiles Spring, env vars obligatorias, MCP/Windows, infra propia (`medassistant-backend/docker-compose.yml`) y flujo global del 08. Convertir a UTF-8. Español.
- `medassistant-web/README.md`: reemplazar el default de Angular CLI completo — rutas y vistas (`/agent`, `/analysis`, `/chat`), auth Keycloak (SSO, `medassitant-client`), comandos `pnpm`, `environment.ts`/template, Dockerfile nginx del 08, convenciones del proyecto (señales, AXE/WCAG). Español.
- Verificación: ejecutar los comandos documentados en el flujo docker y revisar que los links internos (`git-submodules.md`, `AGENTS.md`, specs) no estén rotos.

**Out of scope (for future specs):**

- `AGENTS.md` (raíz y submódulo) — es para agentes, no para humanos del equipo.
- `git-submodules.md` — ya documenta el flujo de submódulos; solo se enlaza.
- Diagrama ASCII de arquitectura del raíz (queda como visión de alto nivel, sin containers).
- Documentación de API (OpenAPI/Swagger), changelogs o `docs/` del frontend.
- READMEs de otros archivos (`.vscode`, `docs/` de Angular).
- Traducciones al inglés.

## Data model

Esta feature no introduce estructuras de datos. Son documentos markdown; no hay entidades, DTOs ni configuración nueva.

## Implementation plan

1. **README raíz:** reescribir «Puesta en marcha» (docker primero, manual después), consolidar tabla maestra de comandos y actualizar la tabla de specs con 08 y 09. Verificación: links internos resuelven; comandos docker ejecutados tal cual documentados.
2. **README backend:** reescribir completo en UTF-8 (stack, capas, comandos, perfiles, env vars, MCP/Windows, infra propia + global). Verificación: los comandos `mvnw` documentados ya están probados en el spec 08; grep de links.
3. **README frontend:** reemplazar el default de Angular CLI (rutas, auth, comandos `pnpm`, `environment.ts`, docker nginx, convenciones). Verificación: comandos `pnpm` documentados coinciden con `package.json`.
4. **Verificación integral:** recorrer el README raíz completo como un dev nuevo (flujo docker desde clone limpio), comprobar que los 3 READMEs no se contradicen (mismos puertos, mismas env vars, mismos comandos) y que todos los links relativos existen.

## Acceptance criteria

- [ ] `README.md` (raíz) documenta el flujo docker del SPEC 08 como método principal con `docker compose up -d --build` desde la raíz.
- [ ] El flujo manual actual (mvnw + pnpm) sigue documentado como «Desarrollo local sin Docker».
- [ ] El README raíz tiene una sola tabla maestra de comandos (docker + local) sin tablas duplicadas.
- [ ] La tabla de specs del raíz incluye 08 y 09 con su estado.
- [ ] El diagrama ASCII del raíz no cambió.
- [ ] `medassistant-backend/README.md` tiene más de 1 línea, documenta stack, capas, comandos, perfiles y env vars, y está en UTF-8 (se abre sin errores de codificación).
- [ ] `medassistant-web/README.md` ya no contiene el default de Angular CLI (`ng generate`, `ng e2e`) y documenta rutas, auth Keycloak, comandos `pnpm` y convenciones del proyecto.
- [ ] Los 3 READMEs están en español.
- [ ] Los 3 READMEs usan los mismos puertos (4200, 8080, 8099, 8098, 5434, 5433), las mismas env vars obligatorias y los mismos comandos docker.
- [ ] Todos los links relativos de los 3 READMEs (`git-submodules.md`, `AGENTS.md`, `specs/*`, otros READMEs) apuntan a archivos existentes.
- [ ] El flujo docker documentado en el README raíz funciona en un clone limpio (pasos ejecutados tal cual, según el SPEC 08).
- [ ] Ningún archivo fuera de los 3 READMEs fue modificado.

## Decisions taken and discarded

- **Yes:** dos specs (08 infraestructura docker, 09 documentación). Toca 4 áreas; los READMEs documentan comandos del compose, así que 09 depende de 08.
- **Yes:** solo los 3 READMEs. `git-submodules.md` ya cumple su función y `AGENTS.md` es para agentes, no para humanos del equipo.
- **Yes:** el README raíz es onboarding rápido (docker-first: «clona y levanta»); los submódulos son referencia detallada de su proyecto.
- **Yes:** tabla maestra única de comandos en el raíz; cada submódulo solo documenta sus propios comandos. Evita triplicar la misma tabla.
- **Yes:** flujo docker como método principal en el raíz, manual como alternativa. El objetivo es que otro dev levante el proyecto desde docker siguiendo el README global.
- **Yes:** reescribir el README del backend completo en UTF-8. El stub actual (1 línea, UTF-16) no documenta nada y el encoding lo marcaba como binario.
- **Yes:** reemplazar el default de Angular CLI completo en el frontend. `ng generate`/`ng e2e` no aportan al proyecto; las convenciones reales viven en `AGENTS.md` y se resumen aquí para humanos.
- **Yes:** mantener el diagrama ASCII tal cual. Es visión de alto nivel (arquitectura), no de despliegue; meter containers lo confundiría con el flujo de ejecución.
- **Yes:** estados en la tabla de specs (igual que hoy). Transparencia del estado real de cada spec.
- **Yes:** verificar ejecutando los comandos documentados. Una doc que no se probó es doc que miente.
- **No:** traducir al inglés. El resto del repo (specs, AGENTS, strings de UI) ya está en español; dos idiomas sin necesidad es deuda.
- **No:** documentar la API con OpenAPI/Swagger. Es otra feature con su propio spec si algún día se necesita.
- **No:** incluir changelogs. No hay flujo de releases; la tabla de specs cumple esa función.
- **No:** tocar `AGENTS.md` o `git-submodules.md`. Fuera de alcance explícito; solo se enlazan.

## Risks

| Risk | Mitigation |
| --- | --- |
| README raíz documenta comandos del 08 que aún no están implementados (spec 08 en Draft) | 09 depende de 08: se implementa después. Si 08 cambia en implementación, ajustar la doc en el mismo paso. |
| Los 3 READMEs divergen (puertos o env vars distintos entre documentos) | Criterio de aceptación explícito: mismos puertos, mismas env vars, mismos comandos en los 3. Verificación cruzada en el paso 4. |
| Links rotos a specs o guías al reescribir | Verificación de links relativos en el paso 4; grep de rutas relativas. |
| Backend README en UTF-16 se reescribe mal (mojibake) | Escribir el archivo completo en UTF-8 desde cero (no editar el binario); verificar abriéndolo después. |
| El flujo docker del README falla si el SPEC 08 no está implementado | Orden de ejecución: 08 primero, 09 después. `Depends on` lo hace explícito. |
| Doc demasiado larga y el dev nuevo no lee el README completo | Onboarding en las primeras secciones (docker en 3 pasos arriba del todo); la referencia queda debajo. |

## What is **not** in este spec

- `AGENTS.md` (raíz y submódulo).
- `git-submodules.md`.
- Diagrama ASCII de arquitectura del raíz.
- Documentación de API (OpenAPI/Swagger), changelogs o `docs/` del frontend.
- READMEs de otros archivos (`.vscode`, `docs/` de Angular).
- Traducciones al inglés.

Cada uno, si algún día aterriza, va en su propio spec.
