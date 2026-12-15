# SPEC 05 — Dashboard de resumen en la home

> **Status:** Implemented
> **Depends on:** Ninguna (no consume specs anteriores)
> **Date:** 2026-12-12
> **Objective:** Exponer `GET /v1/dashboard/summary` en el backend y construir la home con saludo (nombre y rol), 4 tarjetas de conteo, próximas citas y fechas con disponibilidad.

## Scope

**In:**

- Nuevo `DashboardController` en `medassistant-backend` con `GET /api/v1/dashboard/summary` (requiere rol PATIENT o ADMIN, igual que el resto de `/api/v1/**`).
- `DashboardService` (interfaz + `DashboardServiceImpl`) que orquesta los conteos y las consultas.
- Queries nuevas en repositorios existentes: `PatientRepository.count()`, `DoctorRepository.count()`, count/`SELECT DISTINCT` de `Doctor.specialty`, count de citas reservadas, citas futuras reservadas (top 5) y fechas con al menos 1 slot libre en los próximos 14 días.
- DTO de respuesta `DashboardSummary` en `dto/`: `{ patientsCount, doctorsCount, specialties: { count, names }, appointmentsCount, upcomingAppointments[], availableDates[] }`.
- Servicio frontend `DashboardService` en `medassistant-web/src/app/home/dashboard.service.ts` con un único `getSummary()`.
- Interfaces TS del DTO en `shared/interfaces/dashboard.interface.ts`.
- Reescritura de `home-page` (ts/html): saludo «Hola, {nombre} — {rol}» desde Keycloak, 4 stat cards, card «Próximas citas» (top 5: doctor, especialidad, fecha, hora), card «Fechas disponibles» (chips), estados vacíos, loading y manejo de errores.
- Accesibilidad: WCAG AA, foco visible, AXE sin errores nuevos.

**Out of scope (for future specs):**

- Filtro por rol (paciente ve solo sus datos). Hoy todos ven el mismo resumen.
- Acciones aceptar/cancelar desde la home (siguen solo en el chat de citas).
- Calendario mensual o navegación desde los chips de fecha.
- Filtro de disponibilidad por especialidad.
- Paginado de citas.
- Cualquier otro cambio en backend fuera de `dashboard`.
- Persistencia: el summary se recalcula en cada carga de la home.

## Data model

Backend — único DTO de respuesta (record):

```java
// dto/DashboardSummary.java
public record DashboardSummary(
    long patientsCount,
    long doctorsCount,
    SpecialtySummary specialties,   // record { long count; List<String> names; }
    long appointmentsCount,
    List<UpcomingAppointment> upcomingAppointments, // top 5, asc por date+startTime
    List<String> availableDates                    // yyyy-MM-dd, próximos 14 días
) {}

// dto/UpcomingAppointment.java
public record UpcomingAppointment(
    String doctorName,     // firstName + " " + lastName
    String specialty,
    LocalDate date,
    LocalTime startTime
) {}
```

Queries nuevas (en repositorios existentes):

```java
// PatientRepository / DoctorRepository — JpaRepository ya aporta count()

// DoctorRepository
@Query("SELECT DISTINCT d.specialty FROM Doctor d ORDER BY d.specialty")
List<String> findDistinctSpecialties();

// AppointmentRepository — reservadas = available = false
long countByAvailableFalse();
List<Appointment> findByAvailableFalseAndDateGreaterThanEqualOrderByDateStartTime(LocalDate from, Pageable top5);

// Fechas con al menos 1 slot libre (available = true) en ventana [hoy, hoy+14]
@Query("SELECT DISTINCT a.date FROM Appointment a WHERE a.available = true AND a.date >= :from AND a.date <= :to ORDER BY a.date")
List<LocalDate> findAvailableDates(LocalDate from, LocalDate to);
```

Frontend — interfaces TS que reflejan el DTO:

```ts
// shared/interfaces/dashboard.interface.ts
export interface UpcomingAppointment {
  doctorName: string;
  specialty: string;
  date: string;      // yyyy-MM-dd
  startTime: string; // HH:mm:ss
}

export interface DashboardSummary {
  patientsCount: number;
  doctorsCount: number;
  specialties: { count: number; names: string[] };
  appointmentsCount: number;
  upcomingAppointments: UpcomingAppointment[];
  availableDates: string[];
}
```

Convención:

- Fechas como string ISO en el JSON; sin parsear a `Date` en el frontend (solo se muestran).
- Saludo desde Keycloak: nombre de `loadUserProfile()` (fallback `preferred_username`), rol = primer `realm_role` de `['PATIENT','ADMIN']` presente en el token.
- Sin persistencia: un signal `summary = signal<DashboardSummary | null>` en `home-page`, vacío al montar, se llena con la respuesta.
- Estados: `isLoading`, `error`, y vacío por sección (`upcomingAppointments.length === 0`, `availableDates.length === 0`).

## Implementation plan

1. `DoctorRepository.findDistinctSpecialties()` + `AppointmentRepository` (count reservadas, top 5 futuras, fechas disponibles). Verificación: `mvnw.cmd -q compile`.
2. Records `DashboardSummary`, `SpecialtySummary`, `UpcomingAppointment` en `dto/`. Verificación: `mvnw.cmd -q compile`.
3. `DashboardService` + `DashboardServiceImpl`: junta conteos, join doctor→nombre+especialidad, ventana de fechas (hoy a hoy+14). Verificación: `mvnw.cmd -q compile`.
4. `DashboardController` (`GET /api/v1/dashboard/summary`). Verificación manual: `mvnw.cmd spring-boot:run` + `curl` con token → JSON con los 6 campos.
5. `shared/interfaces/dashboard.interface.ts`. Verificación: `pnpm build` pasa.
6. `home/dashboard.service.ts` con `getSummary()` (patrón `ChatService`, `environment.apiUrl`). Verificación: `pnpm build` pasa.
7. `home-page` con saludo Keycloak (nombre + rol filtrado PATIENT/ADMIN). Verificación manual: home muestra «Hola, Ana — Paciente».
8. Stat cards (4 conteos) con loading y error. Verificación manual: números visibles; cortar backend → mensaje de error.
9. Card «Próximas citas» (top 5) + estado vacío. Verificación manual.
10. Card «Fechas disponibles» (chips) + estado vacío. Verificación manual.
11. Verificación final: `mvnw.cmd test`, `pnpm build`, `pnpm test`, AXE sin errores nuevos en `/home`.

## Acceptance criteria

- [x] `GET /api/v1/dashboard/summary` responde 200 con token PATIENT o ADMIN y 401/403 sin él.
- [x] La respuesta incluye `patientsCount`, `doctorsCount`, `specialties.count`, `specialties.names`, `appointmentsCount`, `upcomingAppointments` y `availableDates`.
- [x] `appointmentsCount` cuenta solo citas reservadas (`available = false`).
- [x] `upcomingAppointments` tiene máximo 5 elementos, reservados, con `date >= hoy`, ordenados asc por fecha/hora.
- [x] Cada elemento de `upcomingAppointments` trae `doctorName`, `specialty`, `date` y `startTime`.
- [x] `availableDates` contiene solo fechas con al menos 1 slot libre, dentro de la ventana [hoy, hoy+14], ordenadas asc.
- [x] La home muestra «Hola, {nombre} — {rol}» con rol `PATIENT` o `ADMIN` (el primero presente en el token).
- [x] La home muestra 4 stat cards con los conteos correctos (coinciden con el JSON del endpoint).
- [x] La card «Próximas citas» muestra hasta 5 filas con doctor, especialidad, fecha y hora.
- [x] Con 0 citas reservadas se muestra «No hay citas reservadas».
- [x] Con 0 fechas disponibles se muestra «Sin disponibilidad en los próximos 14 días».
- [x] La home hace un solo `GET` al montar (un solo request visible en la pestaña Network).
- [x] Un fallo de red muestra mensaje de error y no deja loading colgado.
- [x] `mvnw.cmd test` pasa sin regresiones.
- [x] `pnpm build` completa sin errores de tipo.
- [x] `pnpm test` pasa sin regresiones.
- [x] AXE sin errores nuevos en `/home`.

## Deviations

1. `AppointmentRepository.findUpcomingReserved` se implementó con `@Query ... ORDER BY a.date, a.startTime` en vez del derived method `findByAvailableFalseAndDateGreaterThanEqualOrderByDateStartTime` del plan: Spring Data lo rechaza con `PropertyReferenceException` porque `dateStartTime` no es una propiedad (son dos columnas separadas). Mismo orden y misma semántica.
2. El saludo muestra el rol en español («Paciente»/«Administrador») en lugar del literal `PATIENT`/`ADMIN`. Aprobado por el usuario al revisar el paso 7.
3. Corrección fuera de scope aprobada: `application.yaml:42` — path MCP filesystem (`C:\...\medassistant\src\...` → `medassistant-backend\src\main\resources\prompts`), causante de `ENOENT` al iniciar los MCP stdio.

## Decisions

- **Yes:** un solo endpoint `GET /v1/dashboard/summary`. La home lo consume de una; 4 round-trips no aportan.
- **Yes:** `specialties` como `{ count, names[] }`. Mismo query sirve para el número y para mostrar los nombres.
- **Yes:** próximas citas = reservadas (`available = false`) y `date >= hoy`. Una cita libre no es cita.
- **Yes:** top 5 de próximas citas. Límite suficiente para la demo; más filas ensucian la card.
- **Yes:** «citas» del contador grande = solo reservadas. Coherente con la card de próximas citas.
- **Yes:** fechas disponibles dentro del summary, ventana de 14 días, sin filtro de especialidad. Una llamada, indicador grueso; el detalle por especialidad ya vive en el chat de citas.
- **Yes:** chips de fecha en solo lectura. Cero librerías de calendario, WCAG fácil; navegación a otra pantalla sería otro spec.
- **Yes:** saludo con nombre y rol desde Keycloak en este spec. Es home, un signal más, sin backend nuevo.
- **Yes:** rol = primer `realm_role` de `['PATIENT','ADMIN']` del token. Evita exponer roles internos de Keycloak.
- **Yes:** sin filtro por rol en los datos. Demo con datos ficticios de `DataLoader`; filtrar es otro spec.
- **No:** endpoint por entidad (4 endpoints separados). Redondas de más para una pantalla.
- **No:** entidad `Specialty`. El modelo vive como `String` en `Doctor`; crear entidad rompería `DataLoader` y búsquedas existentes.
- **No:** botones aceptar/cancelar en la home. Duplicarían la lógica del chat de citas (SPEC 03).
- **No:** calendario mensual. Overkill para un indicador de disponibilidad; chips bastan.
- **No:** persistencia del summary. Se recalcula en cada carga; la demo no cachea.

## Risks

| Risk | Mitigation |
| --- | --- |
| Ventana de 14 días sin datos (agenda vacía) | `DataLoader` siembra turnos desde `LocalDate.now()` con `plusDays`, así que siempre hay fechas en dev. Estado vacío explícito igualmente. |
| `loadUserProfile()` falla o tarda | Fallback a `preferred_username` del token; el saludo nunca queda vacío. |
| Token sin roles PATIENT/ADMIN | El guard ya redirige a login antes de llegar a la home; el saludo asume rol válido. |
| Top 5 oculta citas posteriores | Card dice «Próximas citas» y muestra máximo 5; no hay paginado por diseño (fuera de scope). |

## What is **not** in this spec

- Filtro por rol de los datos mostrados.
- Acciones aceptar/cancelar desde la home.
- Calendario mensual o navegación desde los chips.
- Disponibilidad filtrada por especialidad.
- Paginado de citas.
- Cambios en backend fuera de `dashboard`.
- Persistencia del summary.
