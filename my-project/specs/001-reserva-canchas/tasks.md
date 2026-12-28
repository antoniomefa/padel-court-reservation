# Tasks: Reserva de Canchas de Pádel

**Input**: Documentos de diseño en `specs/001-reserva-canchas/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md),
[data-model.md](./data-model.md), [contracts/api.md](./contracts/api.md), [quickstart.md](./quickstart.md)

**Tests**: Incluidos, porque `plan.md` y `quickstart.md` los exigen. Cubren la API; la interfaz se valida con
el recorrido manual de `quickstart.md`.

**Organization**: Las tareas se agrupan por historia de usuario para entregar y probar cada incremento.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Puede hacerse en paralelo (archivos distintos, sin depender de tareas incompletas)
- **[Story]**: Historia a la que pertenece (US1 a US4)
- Las rutas de archivo parten de la raíz del repositorio
- `data-model.md` es la fuente de las reglas de cada campo; las tareas las citan como `tabla.campo`

---

## Phase 1: Setup

**Purpose**: Crear los workspaces y sus herramientas

- [ ] T001 Crear `package.json` (privado, workspaces `backend` y `frontend`, `engines.node` >= 22.12) con los scripts `dev:backend`, `dev:frontend`, `typecheck`, `test` y `build` de `quickstart.md`, y `.gitignore` con `node_modules`, `dist` y `db/padel.db*`
- [ ] T002 [P] Crear `backend/package.json` (módulos ES; Express y better-sqlite3; TypeScript, Vitest, tsx y tipos como desarrollo, con las versiones de `plan.md`) y `backend/tsconfig.json` (`strict`, `noEmit`, incluye `src` y `tests`); `dev` ejecuta `src/server.ts` con tsx, por lo que el backend no necesita `build`
- [ ] T003 [P] Crear `frontend/package.json` (React, Vite, Tailwind CSS y `@tailwindcss/vite`, con las versiones de `plan.md`), `frontend/tsconfig.json` (`strict`), `frontend/vite.config.ts` (plugins de React y Tailwind, proxy de `/api` a `http://localhost:3000`), `frontend/index.html` (`lang="es"`) y `frontend/src/index.css` (importa Tailwind)
- [ ] T004 Ejecutar `npm install` en la raíz para generar `package-lock.json` y comprobar que las versiones instaladas coinciden con `plan.md` (depende de T001, T002 y T003)

---

## Phase 2: Foundational

**Purpose**: Base que necesitan todas las historias

**⚠️ CRITICAL**: Ninguna historia puede empezar hasta terminar esta fase

- [ ] T005 [P] Crear `db/schema.sql`, ejecutable varias veces sin error, con las 4 tablas, los 2 índices de `reservations` y las 5 canchas. Reglas en `data-model.md`: `users.id`, `users.email`, `users.password_hash`, `users.created_at`; `sessions.token_hash`, `sessions.user_id`, `sessions.last_activity_at`; `courts.id`, `courts.name`; `reservations.id`, `reservations.user_id`, `reservations.court_id`, `reservations.date`, `reservations.hour`, `reservations.created_at`, `reservations.cancelled_at`
- [ ] T006 [P] Crear `backend/src/time.ts` con funciones puras que reciben el instante en ms: fecha y hora de Medellín (UTC-5 fijo), comparación de un bloque `(date, hour)` con el momento actual (futuro, en curso o terminado) y validación de fecha real según `data-model.md` `reservations.date`
- [ ] T007 [P] Crear `backend/src/errors.ts` con la tabla completa de códigos, estados HTTP y mensajes de `contracts/api.md`, una función que crea un error de aplicación a partir de su código (sin clases propias) y el middleware que responde `{ error: { code, message } }`: JSON mal formado → 400 `INVALID_REQUEST`; error desconocido → 500 `INTERNAL_ERROR` con el detalle solo en el registro del servidor
- [ ] T008 Crear `backend/src/db.ts` con `openDb(path)`: abre la conexión, activa `foreign_keys` y ejecuta `db/schema.sql`, cuya ruta se resuelve desde el módulo y no desde el directorio actual (depende de T005)
- [ ] T009 Crear `backend/src/app.ts` con `createApp(db, now)`: lector de JSON, punto de montaje de rutas en `/api`, 404 `NOT_FOUND` para rutas desconocidas y middleware de errores al final (depende de T007)
- [ ] T010 Crear `backend/src/server.ts`: abre `db/padel.db` (ruta resuelta desde el módulo), llama a `createApp(db, Date.now)` y escucha en el puerto 3000 (depende de T008 y T009)
- [ ] T011 Crear `backend/tests/helpers.ts`: inicia la aplicación en un puerto libre con una base de datos temporal y un reloj modificable, ofrece un cliente `fetch` que conserva la cookie de cada usuario, una función para registrar e iniciar sesión, y una limpieza que cierra el servidor y borra los archivos (depende de T008 y T009)
- [ ] T012 [P] Crear `frontend/src/types.ts` con `User`, `Court`, `Slot`, `SlotStatus`, `Availability`, `Reservation` y `ApiError`, según las respuestas de `contracts/api.md`
- [ ] T013 Crear `frontend/src/api.ts` con una función `fetch` tipada que interpreta 204, convierte `{ error }` en un `ApiError` y usa el mensaje de `INTERNAL_ERROR` si no hay respuesta o esta no es JSON válido (depende de T012)

**Checkpoint**: El backend arranca, crea `db/padel.db` con 5 canchas y responde 404 en formato JSON

---

## Phase 3: User Story 1 - Registro e inicio de sesión (Priority: P1)

**Goal**: Crear una cuenta, iniciar y cerrar sesión, y proteger el acceso

**Independent Test**: Registrar una cuenta, iniciar sesión, ver la lista de canchas, cerrar sesión y
comprobar que la lista ya no es accesible

**Nota**: `GET /api/courts` se implementa aquí porque es el destino tras iniciar sesión y la primera ruta
protegida; sin ella no se pueden probar los escenarios 3, 5, 6 y 7.

### Tests for User Story 1 ⚠️

> Escribir primero y comprobar que fallan antes de implementar

- [ ] T014 [US1] Crear `backend/tests/auth.test.ts` con: registro correcto, que no inicia sesión; correo inválido, repetido y repetido con otras mayúsculas o espacios; contraseña de 7 y de 8 caracteres; cuerpo inválido y JSON mal formado; respuesta idéntica si falla el correo o la contraseña; atributos de la cookie; cierre de sesión con y sin sesión; `GET /api/courts` sin sesión → 401; actividad a los 29:59 (continúa y reinicia el plazo) y a los 30:00 (401); `/api/auth/me` no prolonga la sesión; fallo interno provocado → 500 sin detalles técnicos

### Implementation for User Story 1

- [ ] T015 [US1] Crear en `backend/src/auth.ts` las funciones de contraseñas (scrypt asíncrono, según `research.md` §5 y `data-model.md` `users.password_hash`) y de sesiones (`research.md` §4): crear, buscar, renovar y eliminar, según `data-model.md` `sessions.token_hash`, `sessions.user_id` y `sessions.last_activity_at`; y `requireSession`, que elimina la sesión vencida, responde 401 `UNAUTHENTICATED` y reinicia el plazo si está activa
- [ ] T016 [US1] Añadir en `backend/src/auth.ts` las rutas `POST /auth/register`, `POST /auth/login`, `POST /auth/logout` y `GET /auth/me` de `contracts/api.md`, normalizando y validando el correo según `data-model.md` `users.email` y la contraseña según la validación de `users` en `data-model.md`; el conflicto del índice único responde `EMAIL_TAKEN`, y el inicio de sesión calcula un hash aunque el correo no exista (depende de T015)
- [ ] T017 [US1] Crear `backend/src/courts.ts` con `GET /courts` protegido por `requireSession`, que devuelve `data-model.md` `courts.id` y `courts.name` de las 5 canchas y `today` en hora de Medellín (depende de T015)
- [ ] T018 [US1] Montar las rutas de autenticación y de canchas en `backend/src/app.ts` y comprobar que `backend/tests/auth.test.ts` pasa (depende de T016 y T017)
- [ ] T019 [P] [US1] Crear `frontend/src/components/AuthForm.tsx`: alterna entre registro e inicio de sesión, muestra `error.message`, desactiva el botón mientras envía y, tras registrarse, pasa al inicio de sesión con un aviso de cuenta creada
- [ ] T020 [P] [US1] Crear `frontend/src/components/CourtExplorer.tsx`, que carga `GET /api/courts` y lista las 5 canchas, con estados de carga y de error
- [ ] T021 [US1] Crear `frontend/src/App.tsx` y `frontend/src/main.tsx`: consulta `/api/auth/me` una sola vez al cargar (sin mostrar error si no hay sesión), muestra `AuthForm` o `CourtExplorer`, permite cerrar sesión y ofrece a las vistas un manejador que, ante `UNAUTHENTICATED`, vuelve al inicio de sesión con el mensaje (depende de T019 y T020)

**Checkpoint**: US1 funciona y se puede probar por sí sola

---

## Phase 4: User Story 2 - Consultar disponibilidad (Priority: P1)

**Goal**: Ver los 24 bloques de una cancha y fecha con su estado

**Independent Test**: Con reservas insertadas directamente en la base de datos, elegir cancha y fecha y
comprobar el estado de los 24 bloques

### Tests for User Story 2 ⚠️

- [ ] T022 [US2] Crear `backend/tests/courts.test.ts`, insertando reservas por SQL, con: las 5 canchas exactas y `today` cerca de la medianoche de Medellín; 24 bloques ordenados de 0 a 23; `available`, `reserved` y `past`; un bloque iniciado y reservado sigue como `reserved`; una reserva cancelada deja el bloque `available`; la respuesta no revela quién reservó; fecha ausente o inexistente (`2026-02-30`) → 400; cancha inexistente → 404; sin sesión → 401

### Implementation for User Story 2

- [ ] T023 [US2] Añadir `GET /courts/:courtId/availability` en `backend/src/courts.ts` según `contracts/api.md` y "Estado de un bloque en la grilla" de `data-model.md`, contando solo las reservas vigentes según `data-model.md` `reservations.cancelled_at`; comprobar que `backend/tests/courts.test.ts` pasa (depende de T022)
- [ ] T024 [P] [US2] Crear `frontend/src/components/SlotGrid.tsx`: recibe los 24 bloques, los muestra como `14:00 – 15:00` (el último, `23:00 – 24:00`), distingue "Disponible", "Reservado" y "Pasado" con texto además de color, y solo permite seleccionar los disponibles
- [ ] T025 [US2] Ampliar `frontend/src/components/CourtExplorer.tsx` con la selección de cancha, el calendario `<input type="date">` iniciado en `today` y la carga de la grilla al cambiar cualquiera de los dos, descartando las respuestas de selecciones anteriores (depende de T023 y T024)

**Checkpoint**: US1 y US2 funcionan; la grilla muestra estados correctos

---

## Phase 5: User Story 3 - Crear una reserva (Priority: P1) 🎯 MVP

**Goal**: Reservar un bloque disponible sin colisiones y con máximo 1 reserva activa por usuario

**Independent Test**: Reservar un bloque libre y lanzar solicitudes simultáneas sobre un mismo bloque,
comprobando que solo una lo obtiene

### Tests for User Story 3 ⚠️

- [ ] T026 [P] [US3] Crear `backend/tests/reservations.test.ts` con: reserva correcta → 201 y bloque `reserved`; bloque ocupado → `SLOT_TAKEN`; bloque en curso o pasado → `SLOT_IN_PAST`; segunda reserva en otra cancha y fecha → `ACTIVE_RESERVATION_EXISTS`, también mientras la primera está en curso; reserva tras terminar el bloque activo y tras cancelarlo por SQL → 201; cuerpos inválidos (hora 24, -1, decimal o texto; fecha inexistente) → 400; cancha inexistente → 404; orden de errores del contrato; sin sesión → 401
- [ ] T027 [P] [US3] Crear `backend/tests/concurrency.test.ts` con: 50 usuarios sobre el mismo bloque → 1 respuesta 201, 49 `SLOT_TAKEN` y 1 fila vigente; un usuario sobre dos bloques distintos a la vez → 1 respuesta 201 y 1 `ACTIVE_RESERVATION_EXISTS`; duplicado insertado por SQL → lo rechaza el índice único

### Implementation for User Story 3

- [ ] T028 [US3] Crear `backend/src/reservations.ts` con `POST /reservations` protegido: valida el cuerpo según `data-model.md` `reservations.court_id`, `reservations.date` y `reservations.hour`, y ejecuta la operación "Crear" de `data-model.md` en una transacción `IMMEDIATE`, leyendo `now()` dentro de ella y traduciendo el fallo del índice único a `SLOT_TAKEN` (depende de T026 y T027)
- [ ] T029 [US3] Montar las rutas de reservas en `backend/src/app.ts` y comprobar que `backend/tests/reservations.test.ts` y `backend/tests/concurrency.test.ts` pasan (depende de T028)
- [ ] T030 [P] [US3] Crear `frontend/src/components/ConfirmDialog.tsx`, reutilizable y accesible con teclado: recibe título, detalle, texto del botón, error y estado de envío, y desactiva la confirmación mientras se envía
- [ ] T031 [US3] Integrar la reserva en `frontend/src/components/CourtExplorer.tsx`: al elegir un bloque abre `ConfirmDialog` con cancha, fecha y hora; al confirmar crea la reserva, muestra el resultado y recarga la grilla; ante `SLOT_TAKEN` o `SLOT_IN_PAST` muestra el mensaje y también la recarga (depende de T029 y T030)

**Checkpoint**: MVP completo: registrarse, consultar y reservar sin colisiones

---

## Phase 6: User Story 4 - Gestionar Mis Reservas (Priority: P2)

**Goal**: Consultar las reservas futuras y el historial, y cancelar una reserva futura

**Independent Test**: Con reservas futuras y pasadas insertadas en la base de datos, comprobar ambas listas
y cancelar una futura

### Tests for User Story 4 ⚠️

- [ ] T032 [US4] Ampliar `backend/tests/reservations.test.ts` con: separación y orden de `upcoming` e `history`; la reserva en curso aparece en `upcoming` con `cancellable: false`; las canceladas y las ajenas no aparecen; listas vacías; cancelar → 204, bloque `available` y nueva reserva posible; cancelar una ajena, inexistente o ya cancelada → 404 sin cambios; cancelar una recién iniciada → `RESERVATION_STARTED`; ambas rutas sin sesión → 401

### Implementation for User Story 4

- [ ] T033 [US4] Añadir `GET /reservations` en `backend/src/reservations.ts`, filtrado por `data-model.md` `reservations.user_id` y clasificado según la tabla "Estados" de `data-model.md` (depende de T032)
- [ ] T034 [US4] Añadir `POST /reservations/:id/cancel` en `backend/src/reservations.ts` con la operación "Cancelar" de `data-model.md`, que guarda `data-model.md` `reservations.cancelled_at`; comprobar que `backend/tests/reservations.test.ts` pasa (depende de T033)
- [ ] T035 [P] [US4] Crear `frontend/src/components/MyReservations.tsx`: listas de futuras e historial con cancha, fecha y hora; mensaje de lista vacía; botón de cancelar solo si `cancellable`, con `ConfirmDialog`; tras cancelar o recibir un error, muestra el resultado y recarga las listas
- [ ] T036 [US4] Añadir en `frontend/src/App.tsx` la navegación entre exploración y "Mis Reservas" (depende de T034 y T035)

**Checkpoint**: Las 4 historias funcionan

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Validación final

- [ ] T037 Ejecutar `npm run typecheck`, `npm test` y `npm run build` desde la raíz, comprobar que cada fila de "Comprobaciones automáticas" de `specs/001-reserva-canchas/quickstart.md` tiene su prueba y corregir lo que falle
- [ ] T038 Completar el recorrido manual de `specs/001-reserva-canchas/quickstart.md`, en escritorio y en ancho móvil, midiendo SC-002, SC-003 y SC-004, y corregir lo que falle (depende de T037)
- [ ] T039 Revisar `backend/src/`, `frontend/src/` y `db/schema.sql` contra `.specify/memory/constitution.md` y `specs/001-reserva-canchas/spec.md`: sin clases propias, sin funciones no especificadas y sin errores técnicos visibles (depende de T038)

---

## Dependencies & Execution Order

### Entre fases

```text
Setup → Foundational → US1 → US2 → US3 (MVP) → US4 → Polish
```

- **US1**: solo depende de Foundational.
- **US2**: necesita `requireSession`, `courts.ts` y `CourtExplorer.tsx` de US1.
- **US3**: el backend solo necesita US1, salvo la comprobación del bloque `reserved` en T026, que usa la
  disponibilidad de US2 (T023). La interfaz necesita la grilla de US2.
- **US4**: amplía `reservations.ts` y sus pruebas, y reutiliza `ConfirmDialog.tsx`; todos son de US3.

Las historias se prueban por separado, pero comparten archivos, así que conviene hacerlas en orden.

### Dentro de cada historia

- Las pruebas se escriben primero y deben fallar.
- El backend va antes que la integración en la interfaz.

---

## Parallel Opportunities

| Fase | En paralelo |
|---|---|
| Setup | T002 y T003 |
| Foundational | T005, T006, T007 y T012 |
| US1 | T019 y T020, a la vez que el backend (T014 a T018) |
| US2 | T024, a la vez que T022 y T023 |
| US3 | T026 y T027; T030, a la vez que el backend (T028 y T029) |
| US4 | T035, a la vez que el backend (T032 a T034) |

### Ejemplo: User Story 1

```text
Backend:  T014 → T015 → T016 → T017 → T018
Interfaz: T019 y T020 en paralelo
Unión:    T021
```

### Ejemplo: User Story 2

```text
Backend:  T022 → T023
Interfaz: T024
Unión:    T025
```

### Ejemplo: User Story 3

```text
Pruebas:  T026 y T027 en paralelo
Backend:  T028 → T029
Interfaz: T030
Unión:    T031
```

### Ejemplo: User Story 4

```text
Backend:  T032 → T033 → T034
Interfaz: T035
Unión:    T036
```

---

## Implementation Strategy

### MVP: US1, US2 y US3

Las tres son P1 y solo juntas permiten reservar una cancha; US1 por sí sola no entrega ese valor.

1. Completar Setup y Foundational.
2. Completar US1, US2 y US3, validando cada checkpoint.
3. **Detenerse y validar**: ejecutar las pruebas y los pasos 1 a 4 del recorrido manual de `quickstart.md`.

### Entrega incremental

1. Añadir US4 y validar los pasos 5 y 6 del recorrido.
2. Cerrar con Polish.

## Notes

- Hacer un commit por tarea o grupo lógico.
- Si una tarea contradice `spec.md` o la constitución, detenerse y avisar antes de escribir código
  (Principio V).
