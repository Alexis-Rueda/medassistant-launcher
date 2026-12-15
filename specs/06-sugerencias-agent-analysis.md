# SPEC 06 — Sugerencias múltiples con badges en Agent y Analysis

> **Status:** Implemented
> **Depends on:** SPEC 02 (chip y `DEMO_SUGGESTIONS`), SPEC 03 y SPEC 04 (las 8 páginas)
> **Date:** 2026-12-14
> **Objective:** Ampliar las sugerencias de las 8 vistas de /agent y /analysis a 3 chips por página (2 orientadas a la tarea del endpoint + 1 sin relación para demostrar tolerancia a fallos), reestilizando el chip como badge daisyUI.

## Scope

**In:**

- Reescritura de `medassistant-web/src/app/shared/demo-suggestions.ts`: mapa `Record<string, { related: string[]; unrelated: string[] }>` con 3 entradas por ruta de `/agent` (4) y `/analysis` (4): 2 relacionadas + 1 sin relación (texto distinto por página). Las 6 rutas `/chat` pasan al mismo formato con solo `related: string[]` (1 sugerencia) y `unrelated: []`.
- `SuggestionChipComponent`: sustituir `btn btn-outline btn-sm rounded-full` por badge daisyUI (`badge badge-outline badge-{color}`), manteniendo `<button>` real, `text` input y `send` output. Nuevo input `color: 'primary' | 'info' | 'warning'` que aplica `badge-{color}`.
- Las 14 páginas con chip (6 chat + 4 agent + 4 analysis): el template renderiza un `@for` sobre `related` (+ `unrelated` en las 8 agent/analysis) con `chipVisible` independiente por chip (cada chip se oculta solo tras su propio clic; un envío manual no oculta los chips restantes).
- Color por chip: 1ª relacionada `primary`, 2ª relacionada `info`, sin relación `warning`.
- Reemplazar el acceso puntual `DEMO_SUGGESTIONS['/ruta']` (string) por lectura de arrays en las 14 páginas; en `/agent/appointment` el placeholder `{date}` se sigue reemplazando en runtime sobre las sugerencias que lo contengan.
- Accesibilidad: WCAG AA, foco visible, AXE sin errores nuevos.

**Out of scope (for future specs):**

- Sugerencias dinámicas según contexto, historial o datos cargados por el usuario.
- Persistir qué chips ya se usaron.
- Páginas de `/chat` fuera del cambio mecánico de formato y restyle (siguen con 1 sugerencia, sin `unrelated`).
- Cualquier cambio en backend.
- Cambios en `AgentService`, `AnalysisService` o los DTOs.
- Variación del número de chips según la respuesta del endpoint.

## Data model

Sin DTOs ni datos nuevos en backend. Dos estructuras TypeScript cambian:

```ts
// shared/demo-suggestions.ts
export type SuggestionSet = {
  related: string[];
  unrelated: string[];
};

export const DEMO_SUGGESTIONS: Record<string, SuggestionSet> = {
  // chat — solo related (1 entrada), sin cambio de texto
  '/chat/page': { related: ['¿Cuáles son los síntomas de la gripe?'], unrelated: [] },
  '/chat/stream': { related: ['Explica qué es la hipertensión arterial'], unrelated: [] },
  '/chat/consult': { related: ['Tengo dolor de cabeza y fiebre desde ayer, ¿qué me recomiendas?'], unrelated: [] },
  '/chat/diagnose': { related: ['Dolor de pecho, falta de aire y sudoración fría, ¿qué puede ser?'], unrelated: [] },
  '/chat/explain': { related: ['Explica la diabetes tipo 2'], unrelated: [] },
  '/chat/symptoms': { related: ['Náuseas, mareo y fatiga desde hace 3 días'], unrelated: [] },

  // agent — 2 related + 1 unrelated
  '/agent/open': { related: ['¿Qué es un agente de IA y cómo ayuda en salud?', '¿Qué herramientas externas puede usar un agente?'], unrelated: ['¿Cuál es la receta del arroz con leche?'] },
  '/agent/appointment': { related: ['Quiero una cita para cardiología para el {date}', 'Necesito una cita con dermatología el {date}'], unrelated: ['¿Cuánto pesa el planeta Tierra?'] },
  '/agent/orchestrator': { related: ['Orquesta un resumen de mi historia clínica', 'Coordina mis diagnósticos y síntomas en un informe'], unrelated: ['Recomiéndame una serie para ver esta noche'] },
  '/agent/routing': { related: ['Tengo fiebre alta y dolor de garganta, ¿a qué especialidad voy?', 'Tengo dolor de espalda crónico, ¿a quién consulto?'], unrelated: ['¿Cuántos días tiene el mes de febrero?'] },

  // analysis — 2 related + 1 unrelated
  '/analysis/condition': { related: ['Dame un resumen de la hipertensión arterial', 'Resume la diabetes tipo 2'], unrelated: ['¿Cuál es el mejor café de la ciudad?'] },
  '/analysis/conditions': { related: ['Lista condiciones relacionadas con el dolor torácico', 'Condiciones asociadas a la fatiga crónica'], unrelated: ['Traduce "good morning" al francés'] },
  '/analysis/symptoms': { related: ['Náuseas, mareo y fatiga desde hace 3 días', 'Dolor de cabeza intenso y visión borrosa desde ayer'], unrelated: ['¿Cuánto cuesta un ticket de autobús?'] },
  '/analysis/classify': { related: ['Tengo dolor de cabeza y fiebre desde ayer, clasifica mi consulta', 'Necesito saber si mi consulta es sobre medicamentos'], unrelated: ['¿Qué hora es en Tokio?'] },
};
```

```ts
// shared/components/suggestionChip/suggestionChip.component.ts
text = input.required<string>();
color = input<'primary' | 'info' | 'warning'>('primary');
send = output<void>();
// template: <button type="button" class="badge badge-outline badge-{{color()}}" ...>
```

Convención:

- `unrelated: []` en las 6 rutas chat (array siempre presente; sin optionales).
- Orden de render: `related` primero (primary, info), `unrelated` al final (warning).
- El placeholder `{date}` solo aparece en las related de `/agent/appointment`; se reemplaza en runtime igual que hoy.
- Cada chip tiene su propio `signal<boolean>` de visibilidad derivado de un índice (p. ej. `hiddenChips = signal<Set<number>>(new Set())`); sin persistencia, al recargar vuelven todos.

## Implementation plan

1. Reescribir `shared/demo-suggestions.ts` con el tipo `SuggestionSet` y las 14 rutas (8 agent/analysis con 2+1, 6 chat con 1+0). Verificación: `pnpm build` pasa (las páginas aún no lo consumen de forma compatible — si falla, el paso 2 va junto con este).
2. Adaptar las 6 páginas chat al nuevo formato: `suggestion` pasa a `DEMO_SUGGESTIONS['/chat/x'].related[0]`, `@for` sobre un array de 1, chip oculto tras su clic. Verificación: `pnpm build` + las 6 rutas chat muestran su chip (ahora badge) y envían igual.
3. `SuggestionChipComponent`: input `color` con default `'primary'`, clases `badge badge-outline badge-{color}`, seguir siendo `<button>`. Verificación: `pnpm build` + AXE sin errores nuevos en una ruta de chat.
4. `open-page`: arrays `related`/`unrelated` desde el mapa, `@for` con color por índice (0→primary, 1→info, unrelated→warning), visibilidad independiente por chip. Verificación manual: 3 chips → cada uno desaparece solo al clic → respuesta correcta y error sin relación.
5. `routing-page`, `orchestrator-page` (SSE) y `appointment-page` (placeholder `{date}` en ambas related, botones confirm/cancel intactos). Verificación manual por página.
6. `condition-page` y `conditions-page` (esta última con `ConditionCardComponent` sin cambios). Verificación manual.
7. `symptoms-page` y `classify-page`. Verificación manual.
8. Verificación final: `pnpm build`, `pnpm test`, AXE sin errores nuevos en las 8 rutas agent/analysis + 6 chat.

## Acceptance criteria

Textos de sugerencia — por página: 2 related (1ª `primary`, 2ª `info`) + 1 unrelated `warning`:

| Ruta | Related 1 | Related 2 | Unrelated |
| --- | --- | --- | --- |
| `/agent/open` | «¿Qué es un agente de IA y cómo ayuda en salud?» | «¿Qué herramientas externas puede usar un agente?» | «¿Cuál es la receta del arroz con leche?» |
| `/agent/appointment` | «Quiero una cita para cardiología para el {date}» | «Necesito una cita con dermatología el {date}» | «¿Cuánto pesa el planeta Tierra?» |
| `/agent/orchestrator` | «Orquesta un resumen de mi historia clínica» | «Coordina mis diagnósticos y síntomas en un informe» | «Recomiéndame una serie para ver esta noche» |
| `/agent/routing` | «Tengo fiebre alta y dolor de garganta, ¿a qué especialidad voy?» | «Tengo dolor de espalda crónico, ¿a quién consulto?» | «¿Cuántos días tiene el mes de febrero?» |
| `/analysis/condition` | «Dame un resumen de la hipertensión arterial» | «Resume la diabetes tipo 2» | «¿Cuál es el mejor café de la ciudad?» |
| `/analysis/conditions` | «Lista condiciones relacionadas con el dolor torácico» | «Condiciones asociadas a la fatiga crónica» | «Traduce "good morning" al francés» |
| `/analysis/symptoms` | «Náuseas, mareo y fatiga desde hace 3 días» | «Dolor de cabeza intenso y visión borrosa desde ayer» | «¿Cuánto cuesta un ticket de autobús?» |
| `/analysis/classify` | «Tengo dolor de cabeza y fiebre desde ayer, clasifica mi consulta» | «Necesito saber si mi consulta es sobre medicamentos» | «¿Qué hora es en Tokio?» |

- [ ] `demo-suggestions.ts` exporta `SuggestionSet` con `related` y `unrelated` siempre presentes.
- [ ] Las 8 rutas agent/analysis tienen exactamente 2 related y 1 unrelated; las 6 chat tienen 1 related y `unrelated: []`.
- [ ] `SuggestionChipComponent` tiene input `color` (default `primary`) y renderiza `badge badge-outline badge-{color}` como `<button>` real.
- [ ] Las 8 páginas agent/analysis muestran 3 chips: 1º con `badge-primary`, 2º con `badge-info`, el sin relación con `badge-warning`.
- [ ] Clic en un chip lo oculta solo a él; los demás siguen visibles.
- [ ] Enviar un mensaje escribiendo a mano no oculta los chips restantes.
- [ ] Clic en un related envía el prompt por el flujo existente de la página (mismo endpoint que pulsar Enter).
- [ ] Clic en el unrelated envía igual y la respuesta del backend se muestra en la conversación (tolerancia a mensajes fuera de contexto demostrable en las 8 páginas).
- [ ] `/agent/appointment` reemplaza `{date}` por hoy+2 días en ambas related antes de enviar; los botones confirm/cancel siguen funcionando.
- [ ] `/agent/orchestrator` sigue mostrando el stream SSE al enviar desde un chip.
- [ ] Las 6 páginas chat muestran 1 chip (badge `primary`) con su texto original y siguen enviando igual.
- [ ] Al recargar cualquier página vuelven todos los chips (sin persistencia).
- [ ] `pnpm build` completa sin errores de tipo.
- [ ] `pnpm test` pasa sin regresiones.
- [ ] AXE sin errores nuevos en las 14 rutas con chip.

## Decisions taken and discarded

- **Yes:** 3 chips por página = 2 related + 1 unrelated. El demo de tolerancia a fallos solo exige 1 sin relación; la segunda relacionada aporta variedad de tarea.
- **Yes:** un solo mapa `DEMO_SUGGESTIONS` con objeto `{ related[], unrelated[] }`. Un formato para las 14 rutas; sin segundo archivo ni optionales.
- **Yes:** las 6 rutas chat migran al mismo formato (`related: [1 entrada], unrelated: []`). Mismo tipo en todo el archivo; cambio mecánico de 6 templates.
- **Yes:** texto de unrelated distinto por página. Genérico repetido haría la demo monótona y el presentador quiere variedad de rechazos.
- **Yes:** color por posición: 1ª related `primary`, 2ª `info`, unrelated `warning`. Responde al reparte acordado («primary e info») y distingue visualmente el chip trampa.
- **Yes:** restyle del componente compartido (afecta a los 6 chips chat). Un solo componente, un solo estilo; los chat solo cambian de `btn` a `badge`.
- **Yes:** visibilidad independiente por chip, sin ocultar con envío manual. El presentador puede probar los 3 en un mismo arranque de la vista.
- **Yes:** badges daisyUI `badge-outline badge-*` sobre `<button>`. Ya está daisyUI 5 en el proyecto; conservar `<button>` mantiene Tab/Enter/Espacio y AXE.
- **Yes:** `{date}` solo en las related de `/agent/appointment`, reemplazo en runtime como hoy. Cero cambios en backend.
- **No:** array plano `{ text, kind }[]`. Más flexible para ordenar, pero el `@for` por tipo es más legible y el orden ya está fijado por convención.
- **No:** segundo mapa `UNRELATED_SUGGESTIONS`. Dos archivos para el mismo concepto; viola DRY.
- **No:** sugerencias dinámicas según datos cargados por el usuario. Fuera de alcance; sería otro spec con contexto/historial.
- **No:** persistir chips usados. La demo no lo necesita; recargar los restaura.
- **No:** cambios en backend, servicios o DTOs. Las respuestas existentes ya cubren lo que la demo necesita mostrar.

## Risks

| Risk | Mitigation |
| --- | --- |
| Cambio de tipo del mapa rompe el build hasta migrar las 14 páginas | Paso 1 emparejado con paso 2 (chat primero, que son las que más consumen el mapa); cada paso deja `pnpm build` en verde. |
| Badge `outline` con `warning`/`info` no pasa contraste WCAG AA | Verificación AXE en el paso 3, antes de tocar las 8 páginas; si falla, subir a `badge` sólido (sin `outline`) solo en los colores implicados. |
| 3 chips envuelven feo en pantallas estrechas | Contenedor con flex-wrap y gap en cada página (mismo HTML para las 8); revisar en 375px durante la verificación manual. |
| `/agent/appointment` con unrelated: el backend responde y `showActions` se pone a true | Revisar en el paso 5: si el backend responde distinto a «reserva creada», condicionar `showActions` a la respuesta; si responde igual, se acepta y queda anotado en Deviations. |
| `{date}` sin reemplazar llega al backend | El reemplazo vive en el `handleMessage` de `appointment-page` (ya existe y cubre ambos related); prueba manual con los 2 chips related en el paso 5. |
| El presentador confunde los 3 chips durante la demo | Convención de color fija (primary/info/warning) documentada en la tabla de acceptance; el warning siempre es el trampa. |

## Deviations

- **Badges sólidos** (`badge badge-{color}`, sin `badge-outline`) en los 3 colores: AXE midió contraste 1.61 (warning), 1.98 (primary) y 2.32 (info) con outline sobre blanco. Mitigación prevista en la tabla de riesgos («subir a badge sólido solo en los colores implicados»); los 3 resultaron implicados.
- **Clases de color como strings literales en el componente** (`COLOR_CLASSES`): Tailwind v4 solo genera CSS para clases visibles como texto en el fuente; la interpolación `badge-{{ color() }}` no produce `badge-primary`/`badge-info` (solo funcionaba `badge-warning` porque aparece literal en `severity-badge.ts`). El mapa con literales resuelve el escaneo.
- **`showActions` condicionado a la respuesta:** en `/agent/appointment` ahora se activa solo si la respuesta contiene «turno» (case-insensitive). Riesgo materializado: el unrelated respondía «No pude identificar la especialidad...» y aparecían Confirmar/Cancelar. Decisión del usuario durante la verificación.
- **Verificación runtime de las 6 páginas chat solo por código:** `/chat` está comentado en `app.routes.ts`/`nav-items.ts` (WIP previo del usuario, sin commitear). Los 6 chips usan el mismo componente y patrón que las 8 rutas verificadas en runtime; `pnpm build`/`pnpm test` en verde.
- **`cursor-pointer` añadido al chip** durante el review del usuario; conservado en el `<button>`.

## What is **not** in this spec

- Sugerencias dinámicas según contexto, historial o datos del usuario.
- Persistencia de chips usados.
- Cambios en `/chat` más allá del cambio mecánico de formato y restyle.
- Cualquier cambio en backend.
- Cambios en `AgentService`, `AnalysisService` o DTOs.
- Variación del número de chips según la respuesta del endpoint.
