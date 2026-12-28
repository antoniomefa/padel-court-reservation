# Implementation Plan: Reserva de Canchas de Pádel

**Branch**: `001-reserva-canchas` | **Date**: 2026-12-28 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/001-reserva-canchas/spec.md`

## Summary

Aplicación web para registrarse, consultar la disponibilidad de 5 canchas fijas en bloques de 1 hora,
reservar un bloque y gestionar las reservas propias.

Una SPA en React consume una API JSON en Express que guarda los datos en SQLite. La regla crítica (cero
colisiones) se protege dos veces: validación previa dentro de una transacción de escritura, e índice
único parcial en la base de datos. El máximo de 1 reserva activa por usuario se valida en esa misma
transacción. Las decisiones y sus alternativas están en [research.md](./research.md).

## Technical Context

**Language/Version**: TypeScript 7.1 en modo `strict`, sobre Node.js 22 (22.12 o superior)

**Primary Dependencies**: Backend: Express 5.3, better-sqlite3 13.2. Frontend: React 19.3, Vite 8.4,
Tailwind CSS 4.3

**Storage**: SQLite local en `db/padel.db`, con SQL puro y sin ORM

**Testing**: Vitest 5.1 contra la API real por HTTP, con una base de datos temporal por archivo de
pruebas y reloj inyectable. La interfaz se valida con [quickstart.md](./quickstart.md)

**Target Platform**: Ejecución local; navegadores de escritorio y móviles actuales

**Project Type**: Aplicación web (frontend + backend)

**Performance Goals**: Disponibilidad visible en menos de 2 s en el 95 % de las consultas (SC-004)

**Constraints**: Cero reservas duplicadas con 50 intentos simultáneos (SC-001); sesión de 30 minutos sin
actividad; hora de Medellín (UTC-5) en todos los cálculos, sin depender del reloj del navegador

**Scale/Scope**: 5 canchas, 24 bloques por día, 3 vistas, 8 endpoints, 1 proceso de backend

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principio | Antes de Phase 0 | Después de Phase 1 | Evidencia en el diseño |
|---|---|---|---|
| I. Cero colisiones | PASS | PASS | Transacción `IMMEDIATE` que valida y luego inserta, más índice único parcial; 5 canchas sembradas sin endpoints de edición; bloques de 0 a 23 |
| II. Autenticación | PASS | PASS | `requireSession` protege canchas, disponibilidad y reservas; responde 401 |
| III. Simplicidad | PASS | PASS | `/frontend`, `/backend` y `/db`; solo funciones; sin router, ORM ni librería de estado |
| IV. Errores | PASS | PASS | Formato de error único con mensaje en español; 400, 401 y 409, más 404 y 500 donde corresponden |
| V. Cero código sombra | PASS | PASS | Cada endpoint remite a un requisito; lo no especificado queda descartado en `research.md` |

Sin violaciones. Los códigos 404 y 500 no aparecen en el Principio IV, pero cumplen su regla general de
usar códigos semánticos.

## Project Structure

### Documentation (this feature)

```text
specs/001-reserva-canchas/
├── spec.md
├── plan.md              # Este archivo
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   └── api.md           # Phase 1
├── checklists/
│   └── requirements.md
└── tasks.md             # Phase 2: lo crea /speckit-tasks
```

### Source Code (repository root)

```text
package.json             # Workspaces y scripts comunes
.gitignore               # node_modules, dist y db/padel.db*

db/
└── schema.sql           # Tablas, índices y las 5 canchas (padel.db se genera aquí)

backend/
├── package.json
├── tsconfig.json
├── src/
│   ├── server.ts        # Abre la base de datos y escucha
│   ├── app.ts           # createApp(db, now): middlewares, rutas y manejo de errores
│   ├── db.ts            # openDb(path): conexión, PRAGMA y schema.sql
│   ├── time.ts          # Fecha y hora de Medellín; estado temporal de un bloque
│   ├── errors.ts        # Códigos, estados HTTP y mensajes
│   ├── auth.ts          # Contraseñas, sesiones, requireSession y rutas de autenticación
│   ├── courts.ts        # Canchas y disponibilidad
│   └── reservations.ts  # Crear, listar y cancelar
└── tests/
    ├── auth.test.ts
    ├── courts.test.ts
    ├── reservations.test.ts
    └── concurrency.test.ts

frontend/
├── package.json
├── tsconfig.json
├── vite.config.ts       # React, Tailwind y proxy de /api al backend
├── index.html
└── src/
    ├── main.tsx
    ├── index.css
    ├── App.tsx          # Sesión y vista actual
    ├── api.ts           # fetch tipado y traducción de errores
    ├── types.ts
    └── components/
        ├── AuthForm.tsx
        ├── CourtExplorer.tsx
        ├── SlotGrid.tsx
        ├── ConfirmDialog.tsx
        └── MyReservations.tsx
```

**Structure Decision**: Se usan las tres carpetas que fija la constitución. Cada módulo del backend reúne
sus rutas y su SQL; no hay capas de servicios ni repositorios. `createApp(db, now)` recibe la base de
datos y el reloj para poder probar vencimientos y bloques pasados sin esperas reales.

## Orden de Implementación Sugerido

1. **Base**: workspaces, `schema.sql`, `db.ts`, `time.ts`, `errors.ts` y `app.ts`.
2. **US1**: registro, sesión y `AuthForm`.
3. **US2**: canchas, disponibilidad y grilla.
4. **US3**: creación de reservas y pruebas de concurrencia.
5. **US4**: panel y cancelación.
6. **Cierre**: recorrido completo de [quickstart.md](./quickstart.md).

## Complexity Tracking

Sin violaciones que justificar.
