# SPEC 02 — Sugerencias de chat por vista para la demo

> **Status:** Implemented
> **Depends on:** SPEC 01
> **Date:** 2026-12-11
> **Objective:** Añadir un chip con una sugerencia fija por cada una de las 6 páginas de chat que, al pulsarlo, envía el mensaje directamente y desaparece.

## Scope

**In:**

- Archivo compartido `medassistant-web/src/app/shared/demo-suggestions.ts` con un mapa ruta → texto de sugerencia.
- Un chip/botón debajo del cuadro de texto en las 6 páginas: `/chat/page`, `/chat/stream`, `/chat/consult`, `/chat/diagnose`, `/chat/explain`, `/chat/symptoms`.
- Al pulsar el chip: se envía el mensaje por el flujo existente de esa página (mismo `handleMessage`/servicio) y el chip desaparece.
- 6 cadenas de sugerencia propuestas en este spec, una por página, acorde al endpoint que consume.
- Accesibilidad: el chip es un `<button>` real, foco visible, contraste AA.

**Out of scope (for future specs):**

- Páginas stub `agent`/`analysis` (SPEC 03 futuro).
- Endpoints `documents` y `mcp`.
- Cambios en el backend o en `ChatService`.
- Sugerencias dinámicas según contexto/historial.
- Persistir si el chip ya fue usado.
- Presentación web (SPEC 01).

## Data model

Una sola estructura nueva: el mapa de sugerencias.

```ts
// shared/demo-suggestions.ts
export const DEMO_SUGGESTIONS: Record<string, string> = {
  '/chat/page': '...',
  '/chat/stream': '...',
  '/chat/consult': '...',
  '/chat/diagnose': '...',
  '/chat/explain': '...',
  '/chat/symptoms': '...',
};
```

Convención:

- Clave = ruta Angular exacta (sin dominio), valor = texto de la sugerencia.
- Cada página inyecta su texto con una constante `readonly suggestion` al inicio de la carga; el chip se oculta con un `signal<boolean>` que pasa a `false` tras el primer clic.
- No hay persistencia: al recargar la página el chip vuelve a aparecer.

## Implementation plan

1. Crear `shared/demo-suggestions.ts` con las 6 entradas del mapa. Paso ejecutable: el archivo compila y no afecta a ninguna página todavía.
2. Crear el componente `SuggestionChipComponent` (standalone, input `text`, output `send`) que renderiza un `<button>` y emite al hacer clic. Verificación: `pnpm build` pasa.
3. Integrar el chip en `explain-page`: añadir el chip sobre el `TextMessageBox`, conectar al `handleMessage` existente y ocultarlo tras el clic. Verificación: `pnpm start` → ir a `/chat/explain` → pulsar chip → mensaje enviado y chip desaparecido.
4. Repetir la integración en `symptoms-page`, `consult-page` y `diagnose-page` (mismo patrón síncrono). Verificación manual por página: chip envía y desaparece.
5. Integrar en `chat-page` (endpoint `POST /chat`). Verificación manual.
6. Integrar en `chat-stream-page`: el clic alimenta el mismo flujo SSE que `handleMessage`. Verificación: el chunk streaming aparece y el chip desaparece.
7. Verificación final: `pnpm build`, `pnpm test`, AXE sin errores nuevos en las 6 rutas.

## Acceptance criteria

Textos de sugerencia (una por página):

| Ruta | Sugerencia |
| --- | --- |
| `/chat/page` | «¿Cuáles son los síntomas de la gripe?» |
| `/chat/stream` | «Explica qué es la hipertensión arterial» |
| `/chat/consult` | «Tengo dolor de cabeza y fiebre desde ayer, ¿qué me recomiendas?» |
| `/chat/diagnose` | «Dolor de pecho, falta de aire y sudoración fría, ¿qué puede ser?» |
| `/chat/explain` | «Explica la diabetes tipo 2» |
| `/chat/symptoms` | «Náuseas, mareo y fatiga desde hace 3 días» |

- [ ] Existe `shared/demo-suggestions.ts` con las 6 rutas mapeadas a su texto.
- [ ] Las 6 páginas muestran el chip con su texto debajo del cuadro de entrada.
- [ ] Pulsar el chip envía el mensaje por el flujo existente de la página (mismo endpoint que pulsar Enter).
- [ ] Tras enviar, el chip desaparece hasta recargar la página.
- [ ] `chat-stream-page` muestra el streaming tras pulsar el chip.
- [ ] El chip es un `<button>` real, navegable con Tab y activable con Enter/Espacio.
- [ ] `pnpm build` completa sin errores de tipo.
- [ ] `pnpm test` pasa sin regresiones.
- [ ] AXE sin errores nuevos en las 6 rutas.

## Decisions

- **Yes:** mapa compartido `DEMO_SUGGESTIONS` en un archivo único. Localiza todas las cadenas en un solo sitio para corregirlas sin tocar componentes.
- **Yes:** chip desaparece tras el primer clic. Evita reenvíos accidentales durante la demo; recargar lo restaura.
- **Yes:** reutilizar `handleMessage`/flujo SSE existente. Cero cambios en `ChatService` ni en el backend.
- **No:** sugerencias en el placeholder del input. Menos visible y confunde con texto ya escrito.
- **No:** persistir el estado del chip. La demo no lo necesita y evita localStorage.
- **No:** sugerencias dinámicas según historial. Sería otro spec con lógica de contexto.

## Risks

| Risk | Mitigation |
| --- | --- |
| Chip envía sin confirmación y el presentador pulsa por error | Chip una sola vez visible y desaparece tras el clic; se restaura al recargar. |
| El texto sugerido cambia y hay que tocar 6 componentes | Vive solo en `demo-suggestions.ts`. |
| El flujo SSE de `chat-stream-page` no encaja con el mismo patrón de chip | Paso 6 del plan lo trata aparte, con verificación manual de streaming. |

## What is **not** in this spec

- Páginas stub `agent`/`analysis` (SPEC 03 futuro).
- Endpoints `documents` y `mcp`.
- Cambios en el backend o `ChatService`.
- Sugerencias dinámicas o persistencia del chip.
- Presentación web (SPEC 01).
