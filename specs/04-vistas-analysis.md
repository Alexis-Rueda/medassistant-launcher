# SPEC 04 — Implementación de las vistas de Analysis

> **Status:** Implemented
> **Depends on:** SPEC 03
> **Date:** 2026-12-11
> **Objective:** Implementar las cuatro páginas de /analysis (condition, conditions, symptoms, classify) consumiendo los endpoints existentes de AnalysisController, mostrando cada respuesta como tarjeta estructurada del DTO en lugar de burbuja de texto.

## Scope

**In:**

- Consumir los endpoints existentes de `AnalysisController` desde un nuevo servicio `AnalysisService` en `medassistant-web/src/app/analysis/analysis.service.ts`.
- Interfaces TypeScript para los DTOs de respuesta (`ConditionSummary`, `SymptomAnalysis`, `QueryClassification`) en `shared/interfaces/analysis.interface.ts`.
- Componentes de tarjeta standalone en `analysis/components/`: `ConditionCardComponent` (reutilizada por `condition` y `conditions`), `SymptomAnalysisCardComponent`, `ClassificationCardComponent`.
- Integración real en las 4 páginas stub: `condition-page`, `conditions-page`, `symptoms-page`, `classify-page`.
- Patrón de entrada igual al chat: `TextMessageBox` + burbuja `MyMessageComponent` para el usuario + `TypingLoader` + signals (`isLoading`), pero la respuesta del LLM se renderiza como **tarjeta del DTO, sin burbuja de texto**.
- Chip de sugerencia reutilizando `SuggestionChipComponent` y ampliando `shared/demo-suggestions.ts` con las 4 rutas (`/analysis/condition`, `/analysis/conditions`, `/analysis/symptoms`, `/analysis/classify`).
- Modelo desde `environment.model` (ya introducido en SPEC 03) en las 4 páginas.
- Manejo de errores en las 4 páginas: callback de error que pone `isLoading=false`, reactiva el input y muestra un mensaje de error en la conversación.
- Fix del bug de rutas: en `analysis.routes.ts` el wildcard `**` redirige a `login`, ruta hija inexistente; se redirige a `condition`.
- Accesibilidad: WCAG AA, foco visible, tarjetas con semántica HTML, AXE sin errores nuevos.

**Out of scope (for future specs):**

- Páginas de `/agent` (SPEC 03, ya aprobado).
- Cualquier cambio en el backend (los DTOs ya existen tal cual).
- Endpoints `documents` y `mcp`.
- Persistencia del chat o de los resultados entre sesiones.
- Paginado o filtrado del listado de `conditions`.
- Exportar o compartir las tarjetas generadas.

## Data model

Nuevas interfaces TypeScript que reflejan exactamente los records del backend (`dto/analysis/`):

```ts
// shared/interfaces/analysis.interface.ts
export type Severity = 'MILD' | 'MODERATE' | 'SEVERE';  // enum Severity del backend
export type Urgency = 'LOW' | 'MEDIUM' | 'HIGH' | 'EMERGENCY';  // enum Urgency del backend
export type QueryType = string;                     // enum QueryType del backend

export interface ConditionSummary {
  conditionName: string;
  description: string;
  commonSymptoms: string;                          // el backend envía un texto único, no una lista
  severity: Severity;
  whenToSeeDoctor: string;
}

export interface PossibleCondition {
  name: string;
  description: string;
  severity: Severity;
}

export interface SymptomAnalysis {
  identifiedSymptoms: string[];
  possibleConditions: PossibleCondition[];
  urgencyLevel: Urgency;
  recommendation: string;
}

export interface QueryClassification {
  type: QueryType;
  reason: string;
}
```

```ts
// analysis/analysis.service.ts — métodos (el servicio lee environment.model internamente)
condition(prompt): Observable<ConditionSummary>
conditions(prompt): Observable<ConditionSummary[]>
symptoms(prompt): Observable<SymptomAnalysis>
classify(prompt): Observable<QueryClassification>
```

Convención:

- `model` siempre desde `environment.model`.
- El estado de cada página es `messages` (solo mensajes del usuario y errores), `isLoading` y `result` (`signal<T | null>`); la tarjeta se renderiza desde `result()`.
- No hay persistencia: al recargar la página el chat y la tarjeta desaparecen.
- Si el backend devuelve una lista vacía en `conditions`, se muestra un mensaje "No se encontraron condiciones" dentro del espacio de la tarjeta.

## Implementation plan

1. Fix de rutas: cambiar el redirect `**` de `analysis.routes.ts` de `login` a `condition`. Verificación: `pnpm start` → navegar a `/analysis/xyz` → aterriza en `/analysis/condition`.
2. Crear `shared/interfaces/analysis.interface.ts` con los 4 tipos. Paso ejecutable: el archivo compila y no afecta a nada todavía.
3. Crear `analysis/analysis.service.ts` con los 4 métodos (patrón de `ChatService`). Verificación: `pnpm build` pasa.
4. Ampliar `shared/demo-suggestions.ts` con las 4 entradas analysis. Verificación: `pnpm build` pasa.
5. Crear `ConditionCardComponent` (standalone, input `condition: ConditionSummary`) con secciones: nombre, descripción, síntomas comunes (lista), severidad (badge) y cuándo ver al médico. Verificación: `pnpm build` pasa.
6. Integrar `condition-page`: chat de entrada + chip + `AgentService.condition()` → `result` → `ConditionCardComponent`. Verificación manual: `/analysis/condition` → chip o texto → tarjeta visible y sin burbuja de respuesta.
7. Integrar `conditions-page` reutilizando `ConditionCardComponent` en un `@for` sobre el array. Verificación manual: se renderiza una tarjeta por condición.
8. Crear `SymptomAnalysisCardComponent` e integrar `symptoms-page` (síntomas identificados, condiciones posibles con badge de severidad, nivel de urgencia, recomendación). Verificación manual.
9. Crear `ClassificationCardComponent` e integrar `classify-page` (tipo de consulta + motivo). Verificación manual.
10. Verificación final: `pnpm build`, `pnpm test`, AXE sin errores nuevos en las 4 rutas analysis.

## Acceptance criteria

Textos de sugerencia (una por página):

| Ruta | Sugerencia |
| --- | --- |
| `/analysis/condition` | «Dame un resumen de la hipertensión arterial» |
| `/analysis/conditions` | «Lista condiciones relacionadas con el dolor torácico» |
| `/analysis/symptoms` | «Náuseas, mareo y fatiga desde hace 3 días» |
| `/analysis/classify` | «Tengo dolor de cabeza y fiebre desde ayer, clasifica mi consulta» |

- [ ] Navegar a una ruta analysis inexistente redirige a `/analysis/condition` (no a `login`).
- [ ] Existe `shared/interfaces/analysis.interface.ts` con `ConditionSummary`, `SymptomAnalysis`, `QueryClassification` y `PossibleCondition`.
- [ ] Existe `analysis/analysis.service.ts` con los 4 métodos usando `environment.model`.
- [ ] Ninguna página analysis envía `model: 'gemini'` hardcodeado.
- [ ] Las 4 páginas muestran el chip de sugerencia y lo ocultan tras el clic.
- [ ] La respuesta de `condition` se muestra como tarjeta con nombre, descripción, síntomas, severidad y cuándo ver al médico, sin burbuja de texto del LLM.
- [ ] La respuesta de `conditions` renderiza una `ConditionCardComponent` por cada elemento del array.
- [ ] La respuesta de `symptoms` muestra síntomas identificados, condiciones posibles, nivel de urgencia y recomendación en una tarjeta.
- [ ] La respuesta de `classify` muestra tipo y motivo en una tarjeta.
- [ ] Un fallo de red reactiva el input, pone `isLoading=false` y muestra un mensaje de error.
- [ ] `pnpm build` completa sin errores de tipo.
- [ ] `pnpm test` pasa sin regresiones.
- [ ] AXE sin errores nuevos en las 4 rutas.

## Decisions

- **Yes:** SPEC 04 separado de SPEC 03. Módulo distinto con DTOs propios; mantener specs pequeños y verificables.
- **Yes:** tarjeta del DTO sin burbuja de texto. El usuario lo decidió explícitamente; el DTO ya trae todo el contenido y una burbuja lo duplicaría.
- **Yes:** `ConditionCardComponent` compartida entre `condition` y `conditions`. Mismo DTO, misma visualización — DRY.
- **Yes:** interfaces TS que reflejan los records del backend. Dan autocompletado y fallan en build si el backend cambia un campo.
- **Yes:** fix del redirect `**` → `condition` dentro de este spec. La ruta rota afecta a este módulo y es un cambio de una línea.
- **Yes:** `result` como signal separado de `messages`. La tarjeta no es un mensaje de chat: separar evita casts y hace legible el template.
- **No:** burbuja de texto además de la tarjeta. Información duplicada y ruido visual en la demo.
- **No:** cambios en backend para ajustar DTOs. Los DTOs existentes son suficientes.
- **No:** paginado en `conditions`. La demo trabaja con listas cortas.
- **No:** persistencia de resultados. Al recargar se vuelve a consultar.

## Risks

| Risk | Mitigation |
| --- | --- |
| El backend cambia un campo de un DTO y la tarjeta rompe en silencio | Interfaces TS en `shared/interfaces/analysis.interface.ts`: el cambio rompe `pnpm build`, no la demo en vivo. |
| `conditions` devuelve lista vacía | Mensaje explícito "No se encontraron condiciones" dentro del espacio de la tarjeta. |
| Enums del backend (`Severity`, `Urgency`, `QueryType`) no coinciden con los valores tipados | Se declaran como uniones de los valores actuales; si aparece un valor desconocido, el badge usa una clase por defecto. |
| Fix del redirect cambia comportamiento que alguien asumía | El redirect anterior apuntaba a una ruta inexistente; solo puede mejorar. Se verifica en el paso 1. |

## What is **not** in this spec

- Páginas de `/agent` (SPEC 03).
- Cualquier cambio en el backend.
- Endpoints `documents` y `mcp`.
- Paginado ni filtrado de `conditions`.
- Persistencia de resultados o chat.
- Exportar/compartir tarjetas.
