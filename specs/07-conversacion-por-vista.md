# SPEC 07 — Conversación persistente por vista en /agent y /analysis

> **Status:** Implemented
> **Depends on:** SPEC 03 y SPEC 04 (las 8 páginas), SPEC 06 (chips con `hiddenChips`)
> **Date:** 2026-12-15
> **Objective:** Persistir en sessionStorage la conversación y los chips de las 8 vistas de /agent y /analysis, y aislar la memoria del backend por vista con `conversationId = userId + ":ruta"`.

## Scope

**In:**

- Frontend: nuevo módulo `shared/conversation-storage.ts` en `medassistant-web/src/app/shared/` con `load(sub, ruta)`, `save(sub, ruta, state)` y `clear(sub, ruta)` sobre `sessionStorage`, clave `medassistant:conv:{sub}:{ruta}`, estado `{ messages: Message[], hiddenChips: number[] }` y tope de 50 mensajes al guardar.
- Las 8 páginas (4 de `agent/pages/` + 4 de `analysis/pages/`): al construir, restaurar `messages` y `hiddenChips` desde el storage; guardar tras cada cambio de ambos signals.
- Botón «Limpiar conversación» en las 8 páginas: borra la clave de sessionStorage y resetea `messages` a `[]` y `hiddenChips` a `Set` vacío. Solo frontend.
- Backend: `conversationId` por vista (`userId + ":ruta"`) en los puntos que ya usan `ChatMemory`: `AnalysisServiceImpl` (4 métodos: `/analysis/condition`, `/analysis/conditions`, `/analysis/symptoms`, `/analysis/classify`) y `RoutingWorkflowServiceimpl` (`/agent/routing`).
- Accesibilidad: WCAG AA, foco visible, AXE sin errores nuevos.

**Out of scope (for future specs):**

- Añadir `ChatMemory` a `/agent/open`, `/agent/appointment` y `/agent/orchestrator` (hoy stateless en backend).
- Endpoint `DELETE` para limpiar la memoria del backend. «Limpiar conversación» borra solo el frontend; el backend conserva su ventana de mensajes.
- Persistir `showActions` de `/agent/appointment` ni `isLoading`.
- Las 6 vistas de `/chat` (siguen con su estado actual; además están comentadas en los routes).
- `localStorage`, IndexedDB o sincronización entre pestañas/usuarios.
- Cambios en DTOs, controllers o prompts del backend.
- Cambios en `MessageWindowChatMemory` (su ventana ya existe en `MemoryConfig`).

## Data model

Frontend — estado persistido (nuevo módulo `shared/conversation-storage.ts`):

```ts
// Clave: `medassistant:conv:${sub}:${ruta}`  (sub = tokenParsed.sub de Keycloak)
type StoredConversation = {
  messages: Message[];      // interface existente en shared/interfaces/message.interface.ts
  hiddenChips: number[];    // índices de chips ocultos (hoy: Set<number> en las páginas)
};

// API
load(sub: string, route: string): StoredConversation | null;
save(sub: string, route: string, state: StoredConversation): void;  // trunca a últimos 50 mensajes
clear(sub: string, route: string): void;
```

Backend — `conversationId` por vista (cambia el string pasado a `ChatMemory.CONVERSATION_ID`; el tipo sigue siendo `String`):

| Servicio / método | conversationId |
| --- | --- |
| `AnalysisServiceImpl.summarizeCondition` | `{userId}:/analysis/condition` |
| `AnalysisServiceImpl.listRelatedConditions` | `{userId}:/analysis/conditions` |
| `AnalysisServiceImpl.analyzeSymptoms` | `{userId}:/analysis/symptoms` |
| `AnalysisServiceImpl.classifyQuery` | `{userId}:/analysis/classify` |
| `RoutingWorkflowServiceimpl.routeQuery` (los 4 advisors) | `{userId}:/agent/routing` |

Sin cambios en entidades, tablas, DTOs ni repositorios.

Convención:

- `sub` se lee de `keycloak.tokenParsed?.sub` en cada página (patrón ya usado en `home-page` con `tokenParsed`).
- Las rutas en la clave son las mismas de Angular (`/agent/open`, `/analysis/condition`, …).
- `hiddenChips` se serializa como array de números (un `Set` no es JSON-friendly).
- Al cargar, `hiddenChips` vacío = array `[]`; chip no usado = índice ausente.
- `isLoading` y `showActions` nunca se persisten.
- Si `sessionStorage` lanza (modo privado), `load` devuelve `null` y `save` es no-op: la página funciona en memoria como hoy.

## Implementation plan

1. Backend: cambiar los 4 `CONVERSATION_ID` de `AnalysisServiceImpl` a `userId + ":/analysis/..."` según la tabla. Verificación: `mvnw.cmd -q compile`.
2. Backend: cambiar los 4 `CONVERSATION_ID` de `RoutingWorkflowServiceimpl` (`routeQuery`) a `userId + ":/agent/routing"`. Verificación: `mvnw.cmd -q compile` + `mvnw.cmd test`.
3. Frontend: crear `shared/conversation-storage.ts` con `StoredConversation`, `load`, `save` (truncado a 50) y `clear`, con try/catch sobre `sessionStorage`. Verificación: `pnpm build` pasa.
4. Piloto en `agent/pages/open-page`: restaurar al construir, guardado tras cada cambio de `messages` y `hiddenChips`, botón «Limpiar conversación» en su HTML. Verificación manual: enviar 2 mensajes, navegar a otra vista y volver → conversación y chips ocultos restaurados; recargar → igual; botón → todo vacío.
5. Replicar el patrón del paso 4 en `routing-page` y `appointment-page` (sin persistir `showActions`) y en `orchestrator-page` (mensajes del SSE guardados al completar). Verificación manual por página.
6. Replicar en las 4 páginas de `analysis/pages/`. Verificación manual.
7. Verificación final: `mvnw.cmd test`, `pnpm build`, `pnpm test`, AXE sin errores nuevos en las 8 rutas.

## Acceptance criteria

Backend:

- [ ] `AnalysisServiceImpl` usa `conversationId` con sufijo de ruta en sus 4 métodos (`{userId}:/analysis/condition|conditions|symptoms|classify`).
- [ ] `RoutingWorkflowServiceimpl.routeQuery` usa `{userId}:/agent/routing` en sus 4 `.param(ChatMemory.CONVERSATION_ID, …)`.
- [ ] `/agent/open`, `/agent/appointment` y `/agent/orchestrator` no tienen `ChatMemory` añadido (siguen stateless).
- [ ] `mvnw.cmd test` pasa sin regresiones.

Frontend — persistencia (8 vistas: 4 agent + 4 analysis):

- [ ] Existe `shared/conversation-storage.ts` con `load`, `save` y `clear` sobre la clave `medassistant:conv:{sub}:{ruta}`.
- [ ] `save` trunca a los últimos 50 mensajes.
- [ ] En cada una de las 8 vistas: enviar mensajes, navegar fuera y volver → la conversación se restaura completa.
- [ ] Recargar la pestaña en cada una de las 8 vistas → la conversación se restaura (sessionStorage sobrevive recarga).
- [ ] Chips usados (`hiddenChips`) no reaparecen tras volver o recargar en ninguna de las 8 vistas.
- [ ] Las 6 vistas de `/chat` no escriben ni leen `sessionStorage`.
- [ ] `showActions` de `/agent/appointment` no se persiste: tras volver/recargar no hay botones Confirmar/Cancelar; vuelven tras la respuesta en vivo.
- [ ] Botón «Limpiar conversación» visible en las 8 vistas, con aria-label.
- [ ] Tras pulsarlo: `messages` vacío, chips visibles de nuevo y clave eliminada de sessionStorage.
- [ ] Otra clave de vista en sessionStorage no se borra al limpiar la actual (aislamiento por vista).
- [ ] Fallo de `sessionStorage` (modo privado simulado) → la vista funciona en memoria sin errores en consola.

Verificación general:

- [ ] `pnpm build` completa sin errores de tipo.
- [ ] `pnpm test` pasa sin regresiones.
- [ ] AXE sin errores nuevos en las 8 rutas.

## Decisions taken and discarded

- **Yes:** persistir en `sessionStorage`. Sobrevive recarga, se cierra con la pestaña (la demo no arrastra historial entre sesiones) y cabe de sobra (<5MB).
- **No:** `localStorage`. Persistencia permanente no pedida; contaminaría el historial entre demos y usuarios.
- **No:** servicio en memoria (signal en un servicio root). No sobrevive recarga de página.
- **Yes:** clave `medassistant:conv:{sub}:{ruta}` con `sub`. Aísla por usuario y por vista; `sub` es estable y no requiere `loadUserProfile()`.
- **Yes:** persistir también `hiddenChips`. Si no, al volver aparecen los chips junto a una conversación ya iniciada (estado incoherente).
- **No:** persistir `showActions`. Evita reabrir Confirmar/Cancelar tras recargar después de una reserva hecha.
- **No:** persistir `isLoading`. Estado transitorio; una recarga a mitad de request deja la vista limpia.
- **Yes:** truncar a 50 mensajes al guardar. Evita crecimiento indefinido de sessionStorage en sesiones largas de demo.
- **Yes:** `conversationId = userId + ":ruta"` construido en backend, solo donde ya existe `ChatMemory` (analysis×4 + routing). Un punto de construcción, las rutas quedan junto a cada endpoint; el resto de vistas no gana memoria backend en este spec.
- **No:** enviar `conversationId` desde el frontend. Obligaría a tocar los DTOs de request y a confiar en el id del cliente (spoofing entre vistas).
- **No:** añadir `ChatMemory` a `/agent/open`, `/agent/appointment` y `/agent/orchestrator`. Añadir memoria al flujo de reserva (`PendingBookingStore`) y al SSE del orquestador es riesgo aparte; cada uno sería su propio spec.
- **No:** endpoint `DELETE` de memoria backend. «Limpiar conversación» es solo visual; la ventana del backend ya descarta mensajes viejos por su tamaño.
- **No:** incluir `/chat` en el spec. Las 6 vistas están comentadas en los routes (WIP del usuario) y su cambio sería mecánico aparte.
- **Yes:** módulo único `conversation-storage.ts` con 3 funciones. DRY entre 8 páginas; sin clase ni dependencias.
- **Yes:** try/catch en load/save/clear. Modo privado/cookie-bloqueado no debe romper la vista.

## Risks

| Risk | Mitigation |
| --- | --- |
| Dos pestañas del mismo usuario escriben la misma clave | sessionStorage es por pestaña: cada pestaña tiene su propio almacen; sin carrera. |
| `tokenParsed.sub` ausente (token expirado al restaurar) | Si `sub` es `undefined`, `load`/`save` son no-op: la vista funciona en memoria como hoy. |
| `sessionStorage` lleno o bloqueado (modo privado) | try/catch en las 3 funciones; degradación a estado en memoria, sin error en consola. |
| Backend recuerda mensajes que el usuario «limpió» | Decisión explícita (solo frontend); documentado en Decisions. La ventana `MessageWindowChatMemory` acota el crecimiento. |
| Restaurar `hiddenChips` con índices de una versión anterior de chips | Índices fuera de rango se ignoran al renderizar (`@for` no los usa); no rompe. |
| Truncado a 50 corta la conversación a mitad de turno visible | Solo afecta al guardar; la vista en vivo muestra todo. Aceptado para la demo. |
| `/agent/orchestrator` SSE: persistir a mitad de stream | Se guarda tras completar el stream (igual que hoy se añade el mensaje final), no por chunk. |

## What is **not** in this spec

- Añadir `ChatMemory` a `/agent/open`, `/agent/appointment` y `/agent/orchestrator`.
- Endpoint para limpiar la memoria del backend.
- Persistir `showActions` o `isLoading`.
- Las 6 vistas de `/chat`.
- `localStorage`, IndexedDB o sync entre pestañas.
- Cambios en DTOs, controllers, prompts o entidades del backend.
- Cambios en `MessageWindowChatMemory` o `MemoryConfig`.

Cada uno, si algún día aterriza, va en su propio spec.
