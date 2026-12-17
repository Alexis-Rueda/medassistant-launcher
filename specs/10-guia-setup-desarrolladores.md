# SPEC 10 — Guía de setup para desarrolladores nuevos

> **Status:** Implemented
> **Depends on:** SPEC 08 (el flujo docker documentado es el del compose global), SPEC 09 (los READMEs existentes)
> **Date:** 2026-12-16
> **Objective:** Crear `docs/setup.md` con la guía completa de puesta en marcha (API key de Gemini, Ollama opcional, credenciales Keycloak) y enlazarla desde el README raíz.

## Scope

**In:**

- Nuevo `docs/setup.md` (español) con la guía completa de puesta en marcha para un dev nuevo:
  - Requisitos previos (Docker, claves necesarias).
  - Clonado con submódulos.
  - Creación de `.env` y obtención de la API key de Google AI Studio: pasos numerados con enlace a https://aistudio.google.com/apikey, sin capturas.
  - Levantamiento con `docker compose up -d --build` desde la raíz (flujo del SPEC 08).
  - Verificación post-arranque: login con credenciales de prueba `gabriel`/`password123` (realm `medassistant`) y envío de un chat.
  - Desarrollo local sin Docker: importación manual del realm Keycloak, variables de entorno backend, `environment.ts` del frontend.
  - `GITHUB_TOKEN` y MCP: cuándo se necesita y cómo desactivarlo.
  - Ollama como **opcional**: instalación en Windows y Mac/Linux, cómo cambiar al perfil `ollama`, y qué cambia respecto al perfil `default`.
- `README.md` (raíz): añadir enlace a `docs/setup.md` en la sección de puesta en marcha, sin reescribir el flujo docker ya documentado en el SPEC 09.
- Verificación: recorrer `docs/setup.md` completo como un dev nuevo y comprobar que todos los links relativos existen.

**Out of scope (for future specs):**

- Reescribir el README raíz o los READMEs de los submódulos (SPEC 09 ya los definió).
- Cambios en `docker-compose.yml`, `.env.example`, `application.yaml` o cualquier archivo de configuración.
- Capturas de pantalla o vídeo en la guía.
- Traducciones al inglés.
- `AGENTS.md` y `git-submodules.md` — solo se enlazan desde la guía.
- Instalar Ollama en el compose o como servicio docker.

## Data model

Esta feature no introduce estructuras de datos. Son documentos markdown; no hay entidades, DTOs ni configuración nueva.

## Implementation plan

1. **Crear `docs/setup.md`:** guía en español con las secciones: requisitos previos → clonar con submódulos → `.env` + API key de Gemini (pasos numerados con enlace a Google AI Studio) → levantar docker → verificar (login `gabriel`/`password123`, chat) → desarrollo local (realm Keycloak manual, env vars backend, `environment.ts` frontend) → `GITHUB_TOKEN`/MCP opcional → Ollama opcional (instalación Windows y Mac/Linux + perfil `ollama`). Verificación: los comandos y puertos citados coinciden con el README raíz (4200, 8080, 8099, 8098, 5434, 5433).
2. **Enlazar desde el README raíz:** añadir referencia a [`docs/setup.md`](docs/setup.md) en «Puesta en marcha» (docker) y en «Desarrollo local sin Docker», sin duplicar su contenido. Verificación: el link relativo resuelve.
3. **Verificación integral:** recorrer `docs/setup.md` como un dev nuevo desde clone limpio, comprobar que todos los links relativos (`AGENTS.md`, `git-submodules.md`, READMEs, `.env.example`) existen y que la guía no se contradice con el README raíz (mismos puertos, mismas env vars, mismos comandos).

## Acceptance criteria

- [x] Existe `docs/setup.md` en español.
- [x] La guía incluye pasos numerados para obtener la API key de Google AI Studio con enlace a https://aistudio.google.com/apikey, sin capturas.
- [x] La guía documenta Ollama como opcional, con instalación para Windows y Mac/Linux y el cambio al perfil `ollama`.
- [x] La guía documenta las credenciales de prueba `gabriel`/`password123` (realm `medassistant`) para verificar el login.
- [x] La guía cubre desarrollo local sin Docker (realm manual, env vars backend, `environment.ts` frontend) y `GITHUB_TOKEN`/MCP.
- [x] `README.md` (raíz) enlaza a `docs/setup.md` desde la sección de puesta en marcha.
- [x] El README raíz no fue reescrito (solo se añade el enlace).
- [x] Todos los links relativos de `docs/setup.md` y del enlace nuevo en el README apuntan a archivos existentes.
- [x] Puertos, env vars y comandos de `docs/setup.md` coinciden con los del README raíz (4200, 8080, 8099, 8098, 5434, 5433).
- [x] Ningún archivo de configuración (`docker-compose.yml`, `.env.example`, `application.yaml`) fue modificado.
- [x] Ningún README de submódulo fue modificado.

## Decisions taken and discarded

- **Yes:** doc dedicado `docs/setup.md` en vez de alargar el README raíz. El README ya tiene ~240 líneas del SPEC 09; meter Gemini + Ollama + local lo haría ilegible.
- **Yes:** README raíz solo enlaza. Sigue siendo el onboarding rápido (docker en 3 pasos); el detalle vive en la guía.
- **Yes:** pasos numerados con enlace a Google AI Studio, sin capturas. Las capturas se desactualizan; el enlace siempre apunta a la UI vigente.
- **Yes:** Ollama como opcional. El perfil `default` funciona solo con Gemini (SPEC 08 hizo la ingestión tolerante a fallos); presentarlo como requisito asustaría sin necesidad.
- **Yes:** credenciales `gabriel`/`password123` en la guía. Son el único usuario de prueba del realm; sin ellas el dev nuevo no puede verificar el login.
- **Yes:** secciones en orden de ejecución (requisitos → clone → env → docker → verificar → local → opcional). El dev sigue la guía linealmente de arriba a abajo.
- **No:** capturas de pantalla. Se desactualizan con cada cambio de UI; costo alto de mantenimiento.
- **No:** reescribir los READMEs del SPEC 09. Ya documentan su material; duplicar contenido crea divergencia.
- **No:** Ollama en el compose. Es modelo local opcional; su inclusión tendría su propio spec (decisión ya tomada en el 08).
- **No:** traducir al inglés. Todo el material del repo está en español.
- **No:** tocar `AGENTS.md` o `git-submodules.md`. Fuera de alcance; solo se enlazan.

## Risks

| Risk | Mitigation |
| --- | --- |
| `docs/setup.md` diverge del README raíz (puertos o comandos distintos) | Criterio de aceptación: mismos puertos, env vars y comandos en ambos. Verificación cruzada en el paso 3. |
| Links rotos al crear la carpeta `docs/` | Verificación de links relativos en el paso 3. |
| Guía demasiado larga y el dev nuevo no la lee completa | Orden lineal por ejecución; lo obligatorio (docker + Gemini) arriba, lo opcional (Ollama, MCP) abajo. |
| Instrucciones de Google AI Studio cambian de UI | Enlace directo a https://aistudio.google.com/apikey; pasos genéricos (crear proyecto → generar key → copiar) sin asumir labels exactos de la UI. |
| El dev instala Ollama esperando que sea requisito y se confunde | Sección marcada explícitamente como opcional, con nota de que el perfil `default` no lo necesita. |

## What is **not** en este spec

- Reescribir README raíz o READMEs de submódulos (SPEC 09).
- Capturas de pantalla o vídeo.
- Cambios en `docker-compose.yml`, `.env.example`, `application.yaml` u otra configuración.
- Ollama en el compose.
- Traducciones al inglés.
- `AGENTS.md` y `git-submodules.md` (solo se enlazan).

Cada uno, si algún día aterriza, va en su propio spec.
