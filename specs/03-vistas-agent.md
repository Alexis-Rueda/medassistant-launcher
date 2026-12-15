# SPEC 03 — Implementación de las vistas de Agent

> **Status:** Implemented
> **Depends on:** SPEC 02
> **Date:** 2026-12-11
> **Objective:** Implementar las cuatro páginas de /agent (open, appointment, orchestrator, routing) consumiendo los endpoints existentes de AgentController, con chip de sugerencia, SSE en orchestrator y fecha de cita simulada a +2 días calculada en el frontend.

## Scope

**In:**

- Consumir los endpoints existentes de `AgentController` desde un nuevo servicio `AgentService` en `medassistant-web/src/app/agent/agent.service.ts`.
- Integración real en las 4 páginas stub: `open-page`, `appointment-page`, `orchestrator-page`, `routing-page`.
- Patrón de chat en las 4: `TextMessageBox` + `ChatMessageComponent`/`MyMessageComponent` + `TypingLoader`, con signals (`messages`, `isLoading`).
- Chip de sugerencia reutilizando `SuggestionChipComponent` y ampliando `shared/demo-suggestions.ts` con las 4 rutas (`/agent/open`, `/agent/appointment`, `/agent/orchestrator`, `/agent/routing`).
- Fecha de cita simulada a +2 días: el prompt de sugerencia de `/agent/appointment` lleva un placeholder `{date}` que la página reemplaza en runtime por `LocalDate.now().plusDays(2)` en formato `yyyy-MM-dd`.
- Botones "Confirmar" y "Cancelar" en `/agent/appointment`, visibles solo tras la respuesta de la cadena de reserva; llaman a `POST .../appointment/confirm` y `POST .../appointment/cancel`.
- Streaming SSE en `/agent/orchestrator` contra `POST .../orchestrator/progress` (`text/event-stream`), mostrando los chunks según llegan.
- Modelo desde variable de entorno: añadir `model: string` a `environment.template.ts`, `environment.ts` y `environment.development.ts`; reemplazar los 6 `model: 'gemini'` hardcodeados de las páginas de chat por `environment.model`; usarlo también en las 4 páginas agent.
- Manejo de errores en las 4 páginas nuevas: callback de error que pone `isLoading=false`, reactiva el input y muestra un mensaje de error en la conversación.
- Accesibilidad: WCAG AA, foco visible, AXE sin errores nuevos.

**Out of scope (for future specs):**

- Páginas de `/analysis` (SPEC 04 futuro).
- Cualquier cambio en el backend.
- Páginas de chat existentes más allá del cambio de `model: 'gemini'` por `environment.model`.
- Endpoints `documents` y `mcp`.
- Confirmar/cancelar con selección de turno propio (hoy el backend decide el turno en la cadena).
- Persistencia del estado de chat entre sesiones.

## Data model

No hay DTOs nuevos: los 4 endpoints de agent devuelven texto plano (`String`), así que no se necesitan interfaces TypeScript de respuesta. Solo se añaden tres cosas:

```ts
// environments/environment.ts (y .development.ts, .template.ts)
export const environment = {
  // ...existentes
  model: 'gemini',
};

// shared/demo-suggestions.ts — entradas nuevas
export const DEMO_SUGGESTIONS: Record<string, string> = {
  // ...existentes (SPEC 02)
  '/agent/open': '...',
  '/agent/appointment': 'Quiero agendar una cita para el {date}',
  '/agent/orchestrator': '...',
  '/agent/routing': '...',
};
```

```ts
// appointment-page: estado propio
readonly showActions = signal(false); // botones confirmar/cancelar tras la cadena
```

Convención:

- El placeholder `{date}` se reemplaza en `appointment-page` antes de enviar: `suggestion.replace('{date}', datePlusTwo)` con `datePlusTwo = format(LocalDate.now().plusDays(2), 'yyyy-MM-dd')` calculado en el frontend.
- `AgentService` sigue el patrón de `ChatService`: `API_URL = environment.apiUrl + '/v1'`, métodos por endpoint, modelo desde `environment.model`.
- No hay persistencia: al recargar la página el chat vuelve a vacío y el chip reaparece.

## Implementation plan

1. Añadir `model: string` a `environment.template.ts`, `environment.ts` y `environment.development.ts`. Reemplazar los 6 `model: 'gemini'` de las páginas de chat (`chat-page`, `chat-stream-page`, `consult-page`, `diagnose-page`, `explain-page`, `symptoms-page`) por `environment.model`. Verificación: `pnpm build` pasa y las 6 páginas siguen enviando el modelo correcto.
2. Crear `agent/agent.service.ts` con `open()`, `routing()`, `orchestrator()` (SSE, mismo patrón de streaming que `ChatService.sentChatStreamMessage`), `appointment()`, `confirm()`, `cancel()`. Paso ejecutable: el archivo compila y no afecta a ninguna página todavía.
3. Ampliar `shared/demo-suggestions.ts` con las 4 entradas agent (la de appointment con `{date}`). Verificación: `pnpm build` pasa.
4. Integrar `open-page`: chat con `AgentService.open()`, chip de sugerencia, loading y manejo de errores. Verificación manual: `pnpm start` → `/agent/open` → escribir mensaje y pulsar chip → respuesta del agente.
5. Integrar `routing-page` con el mismo patrón (`AgentService.routing()`). Verificación manual por página.
6. Integrar `orchestrator-page` con SSE (`AgentService.orchestrator()`), mostrando los chunks según llegan con `TypingLoader` activo hasta el cierre del stream. Verificación: el progreso aparece incrementalmente.
7. Integrar `appointment-page`: chat con `AgentService.appointment()` reemplazando `{date}` por +2 días, y tras la respuesta mostrar botones "Confirmar"/"Cancelar" que llaman a `confirm()`/`cancel()` y muestran su respuesta en el chat. Ocultar los botones tras pulsar cualquiera de los dos. Verificación manual: reserva → botones visibles → confirmar → mensaje de éxito del backend.
8. Verificación final: `pnpm build`, `pnpm test`, AXE sin errores nuevos en las 4 rutas agent.

## Acceptance criteria

Textos de sugerencia (una por página):

| Ruta | Sugerencia |
| --- | --- |
| `/agent/open` | «¿Qué es un agente de IA y cómo ayuda en salud?» |
| `/agent/appointment` | «Quiero agendar una cita para el {date}» (fecha = hoy + 2 días) |
| `/agent/orchestrator` | «Orquesta un resumen de mi historia clínica» |
| `/agent/routing` | «Tengo fiebre alta y dolor de garganta, ¿a qué especialidad voy?» |

- [ ] `environment.template.ts`, `environment.ts` y `environment.development.ts` incluyen `model`.
- [ ] Ninguna página envía `model: 'gemini'` hardcodeado (grep sin resultados en `src/`).
- [ ] Existe `agent/agent.service.ts` con los 6 métodos (open, routing, orchestrator, appointment, confirm, cancel).
- [ ] Las 4 páginas muestran chat funcional con respuesta del backend correspondiente.
- [ ] Las 4 páginas muestran el chip de sugerencia y lo ocultan tras el clic.
- [ ] `/agent/appointment` envía el prompt con la fecha de hoy + 2 días en formato `yyyy-MM-dd`.
- [ ] Los botones "Confirmar"/"Cancelar" aparecen solo tras la respuesta de la cadena y desaparecen tras pulsar uno.
- [ ] `confirm` y `cancel` muestran la respuesta del backend en el chat.
- [ ] `/agent/orchestrator` muestra los chunks SSE incrementalmente.
- [ ] Un fallo de red en cualquiera de las 4 páginas reactiva el input, pone `isLoading=false` y muestra un mensaje de error.
- [ ] `pnpm build` completa sin errores de tipo.
- [ ] `pnpm test` pasa sin regresiones.
- [ ] AXE sin errores nuevos en las 4 rutas.

## Decisions

- **Yes:** dividir en SPEC 03 (agent) y SPEC 04 (analysis). Dos módulos independientes; un solo spec tendría 8 páginas y un plan de 15+ pasos.
- **Yes:** patrón chat para las 4 páginas agent. Sus endpoints devuelven texto plano; no hay DTO que merezca tarjetas estructuradas.
- **Yes:** fecha +2 días calculada en el frontend vía placeholder `{date}`. El usuario exigió cero cambios en backend; el prompt de sugerencia se arma en runtime.
- **Yes:** botones confirmar/cancelar solo tras la respuesta de la cadena. Evita que el presentador confirme sin reserva pendiente.
- **Yes:** SSE en orchestrator contra `/orchestrator/progress`. Es el valor diferencial de la vista en la demo.
- **Yes:** `model` en variable de entorno, aplicado a todas las apariciones (6 páginas chat + 4 agent). Un solo sitio para cambiar de modelo.
- **Yes:** manejo de errores desde el inicio en las páginas nuevas. Las páginas de chat existentes dejan `isLoading` colgado en fallo; no se replica ese defecto.
- **No:** cambios en backend (fecha forzada en `AppointmentChainServiceImpl`). Descartado por requisito explícito del usuario.
- **No:** interfaces TypeScript de respuesta. Los endpoints devuelven `String`, no hay estructura que tipar.
- **No:** selección manual de turno en appointment. El backend ya decide el turno en la cadena; añadir selección sería otro spec.
- **No:** persistencia del chat entre sesiones. La demo no lo necesita.

## Risks

| Risk | Mitigation |
| --- | --- |
| `EventSource` no soporta POST; el SSE de orchestrator es POST | Reutilizar el patrón de streaming de `ChatService.sentChatStreamMessage` (HttpClient con `observe: 'events'`), ya probado en `chat-stream-page`. |
| Backend no encuentra turnos para hoy+2 (agenda sin datos ese día) | `DataLoader` siembra turnos desde `LocalDate.now()` con `plusDays(day)`, así que +2 siempre tiene datos en dev. |
| El presentador pulsa "Confirmar" sin reserva pendiente | El backend responde «No tenés ningún turno pendiente»; se muestra en el chat. Los botones solo aparecen tras una cadena exitosa. |
| Placeholder `{date}` sin reemplazar llega al backend | El reemplazo vive en un solo método de `appointment-page`; se verifica con la prueba manual del paso 7. |

## What is **not** in this spec

- Páginas de `/analysis` (SPEC 04 futuro).
- Cualquier cambio en el backend.
- Endpoints `documents` y `mcp`.
- Selección de turno propio en appointment.
- Persistencia del chat.
- Cambios en las páginas de chat más allá de `model: 'gemini'` → `environment.model`.
