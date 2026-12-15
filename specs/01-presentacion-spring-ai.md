# SPEC 01 — Presentación web de Spring AI para la demo

> **Status:** Approved
> **Depends on:** —
> **Date:** 2026-12-11
> **Objective:** Crear una presentación web de Spring AI en medassistant-web, aprobada previamente mediante un archivo .md, que abra la demo para el equipo.

## Scope

**In:**

- Archivo `medassistant-web/docs/presentacion-spring-ai.md` con el contenido completo de la presentación (redactado por el agente, aprobado por el usuario antes de construir nada).
- Ruta pública `/demo/presentation` en medassistant-web (sin guard de Keycloak).
- Componente Angular standalone con navegación por botones "anterior/siguiente" y teclado (flechas), un slide visible a la vez.
- Outline de ~12 slides: qué es Spring AI, conceptos clave (ChatClient, tools, RAG, memoria), system prompt y prompts por caso de uso, arquitectura de medassistant, beneficios, comparativa Spring AI vs resolverlo sin IA, comparativa Spring AI vs SDKs de cada proveedor, diferencia chat vs agent, tour de endpoints y guion de demo en vivo.
- Accesible: WCAG AA y checks AXE según AGENTS.md.

**Out of scope (for future specs):**

- Sugerencias de chat por vista (SPEC 02).
- Implementación de páginas stub de `agent`/`analysis` (SPEC 03 futuro).
- Endpoints `documents` y `mcp` (quedan fuera de cualquier spec de demo por ahora).
- Modificar backend.
- Login o protección de la ruta de presentación.
- Exportar a PPTX/PDF.

## Data model

La única estructura nueva es el listado de slides, viviendo en el componente de presentación:

```ts
interface Slide {
  id: number;
  title: string;
  body: string[]; // párrafos o viñetas
}
```

Convención:

- El estado de la presentación es un `signal<number>` con el índice del slide actual (`0..n-1`).
- El contenido completo (títulos y textos) se redacta primero en `docs/presentacion-spring-ai.md` y se transcribe a un array `SLIDES: Slide[]` dentro del componente.
- No hay persistencia: el índice de slide no se guarda entre sesiones.

## Implementation plan

1. Crear `medassistant-web/docs/presentacion-spring-ai.md` con el outline completo de slides. Paso ejecutable: el archivo se puede leer y revisar sin tocar la app.
2. Esperar aprobación explícita del `.md` por el usuario. Si hay correcciones, aplicarlas y volver a mostrar.
3. Crear el componente `demo/presentation` (standalone, signals) con el array `SLIDES` transcrito del `.md` y render del slide actual. Ruta `/demo/presentation` registrada en `app.routes.ts` sin guard. Verificación: `pnpm start` → navegar a la ruta → ver el slide 1.
4. Implementar navegación: botones anterior/siguiente y listener de teclado (flechas). Verificación: avanzar/retroceder sin recargar; no pasar de `0` ni de `n-1`.
5. Estilizar los slides (HTML/CSS propio del componente) siguiendo el diseño existente. Verificación: `pnpm build` pasa y la ruta se ve correctamente a pantalla completa.
6. Verificar accesibilidad: contraste AA, foco visible, AXE sin errores nuevos en la ruta. Verificación: `pnpm test` + inspección AXE.

## Acceptance criteria

- [ ] Existe `medassistant-web/docs/presentacion-spring-ai.md` con todos los slides aprobados por el usuario.
- [ ] La ruta `/demo/presentation` carga sin login (sin redirección a Keycloak).
- [ ] Se muestra un solo slide a la vez con título y cuerpo.
- [ ] El botón "anterior" está deshabilitado en el slide 1; el botón "siguiente" está deshabilitado en el último slide.
- [ ] Las teclas flecha izquierda/derecha navegan entre slides.
- [ ] `pnpm build` completa sin errores de tipo.
- [ ] `pnpm test` pasa sin regresiones.
- [ ] AXE sobre la ruta no reporta errores nuevos de contraste ni de ARIA.
- [ ] La presentación incluye los slides de comparativa "Spring AI vs sin IA" y "Spring AI vs SDKs de proveedor".

## Decisions

- **Yes:** dividir en SPEC 01 (presentación) y SPEC 02 (sugerencias). Toca áreas distintas; un solo spec sería demasiado grande.
- **No:** HTML/CSS/JS puro. Se eligió Angular para respetar AGENTS.md (signals, standalone) y reutilizar el layout de la app.
- **Yes:** ruta pública sin guard. La presentación se proyecta ante el equipo antes de entrar a la app; Keycloak solo estorbaría.
- **Yes:** aprobación del `.md` como paso del flujo de trabajo (no como ruta con botón). Evita construir slides que luego se descartan.
- **Yes:** un solo array `SLIDES` hardcodeado en el componente. No hay persistencia ni datos dinámicos en una presentación.
- **No:** exportar a PPTX/PDF. El navegador es el visor.
- **No:** implementar páginas stub `agent`/`analysis` ni endpoints `documents`/`mcp`. Quedan para specs futuros.

## Risks

| Risk | Mitigation |
| --- | --- |
| El usuario aprueba el `.md` pero luego quiere cambiar slides durante la implementación | Los slides salen de un único array `SLIDES`; cambiar texto no toca la lógica de navegación. |
| Keycloak intercepta la ruta pública | Registrar la ruta antes de cualquier `canActivate` global y verificar con la sesión cerrada. |
| Teclado choca con otros listeners | El listener se registra solo mientras la ruta está activa (`destroyRef` en el componente). |

## What is **not** in this spec

- Sugerencias de chat por vista (SPEC 02).
- Páginas stub `agent`/`analysis` y sus endpoints (SPEC 03 futuro).
- Endpoints `documents` y `mcp`.
- Cambios en el backend.
- Exportación a PPTX/PDF.
