# API Contract: Reserva de Canchas de Pádel

**Date**: 2026-12-28 | **Plan**: [../plan.md](../plan.md) | **Modelo**: [../data-model.md](../data-model.md)

- Base: `/api`. Cuerpos en JSON.
- Sesión: cookie `session` (`HttpOnly`, `SameSite=Lax`, `Path=/`).
- "Protegido" significa que exige sesión activa, reinicia sus 30 minutos y, sin ella, responde
  401 `UNAUTHENTICATED`.

## Resumen

| Método y ruta | Protegido | Requisitos |
|---|---|---|
| `POST /auth/register` | No | FR-001, FR-002 |
| `POST /auth/login` | No | FR-003 |
| `POST /auth/logout` | No | FR-003 |
| `GET /auth/me` | Exige sesión, pero no reinicia el plazo | FR-003, FR-004 |
| `GET /courts` y `GET /courts/:courtId/availability` | Sí | FR-006 a FR-009 |
| `GET /reservations` y `POST /reservations` | Sí | FR-010 a FR-014 |
| `POST /reservations/:id/cancel` | Sí | FR-005, FR-015, FR-016 |

## Errores

```json
{ "error": { "code": "SLOT_TAKEN", "message": "La cancha ya fue reservada en este horario" } }
```

| HTTP | `code` | `message` |
|---|---|---|
| 400 | `INVALID_REQUEST` | Revisa los datos e inténtalo de nuevo |
| 400 | `INVALID_EMAIL` | Ingresa un correo electrónico válido |
| 400 | `INVALID_PASSWORD` | La contraseña debe tener al menos 8 caracteres |
| 400 | `SLOT_IN_PAST` | Este horario ya inició o pasó. Elige otro |
| 401 | `INVALID_CREDENTIALS` | Correo o contraseña incorrectos |
| 401 | `UNAUTHENTICATED` | Inicia sesión para continuar |
| 404 | `NOT_FOUND` | No encontramos lo que buscas |
| 409 | `EMAIL_TAKEN` | Este correo ya está registrado |
| 409 | `ACTIVE_RESERVATION_EXISTS` | Ya tienes una reserva activa. Espera a que termine o cancélala antes de que inicie |
| 409 | `SLOT_TAKEN` | La cancha ya fue reservada en este horario |
| 409 | `RESERVATION_STARTED` | Esta reserva ya inició y no se puede cancelar |
| 500 | `INTERNAL_ERROR` | Algo salió mal. Inténtalo de nuevo |

El detalle técnico de un 500 se registra solo en el servidor. Un JSON mal formado responde
400 `INVALID_REQUEST`.

## Autenticación

### `POST /auth/register`

Cuerpo: `{ "email": "ana@example.com", "password": "secreta123" }`

- **201**: `{ "user": { "id": 1, "email": "ana@example.com" } }`. No inicia sesión.
- **400** `INVALID_REQUEST`, `INVALID_EMAIL`, `INVALID_PASSWORD`; **409** `EMAIL_TAKEN`.

### `POST /auth/login`

Cuerpo igual al de registro.

- **200**: `{ "user": { "id": 1, "email": "ana@example.com" } }` y la cookie `session`.
- **400** `INVALID_REQUEST`; **401** `INVALID_CREDENTIALS`, idéntico si falla el correo o la contraseña.

### `POST /auth/logout`

- **204**: elimina la sesión y la cookie. También responde 204 si no había sesión.

### `GET /auth/me`

- **200**: `{ "user": { "id": 1, "email": "ana@example.com" } }`; **401** `UNAUTHENTICATED`.

## Canchas

### `GET /courts`

- **200**: `{ "courts": [{ "id": 1, "name": "Cancha Laureles" }], "today": "2026-12-28" }`, siempre con las
  5 canchas. `today` es la fecha de Medellín, usada como valor inicial del calendario.

### `GET /courts/:courtId/availability?date=AAAA-MM-DD`

- **200**: `slots` tiene siempre 24 elementos, ordenados de 0 a 23.

```json
{
  "court": { "id": 1, "name": "Cancha Laureles" },
  "date": "2026-12-28",
  "slots": [{ "hour": 0, "status": "past" }, { "hour": 1, "status": "reserved" }]
}
```

- `status`: `available`, `reserved` o `past`. No se informa quién reservó.
- **400** `INVALID_REQUEST` si la fecha falta o no existe; **404** `NOT_FOUND` si la cancha no existe.

## Reservas

Formato `Reservation`:

```json
{ "id": 7, "courtName": "Cancha Belén", "date": "2026-12-29", "hour": 14, "cancellable": true }
```

### `GET /reservations`

- **200**: `{ "upcoming": [Reservation], "history": [Reservation] }`, solo del usuario de la sesión.
- `upcoming` va de la más próxima a la más lejana e incluye la que está en curso, con
  `cancellable: false`. `history` va de la más reciente a la más antigua. Las canceladas no aparecen.

### `POST /reservations`

Cuerpo: `{ "courtId": 3, "date": "2026-12-29", "hour": 14 }`

- **201**: `{ "reservation": Reservation }`
- Errores, en orden de evaluación: **400** `INVALID_REQUEST`, **404** `NOT_FOUND` (cancha),
  **400** `SLOT_IN_PAST`, **409** `ACTIVE_RESERVATION_EXISTS`, **409** `SLOT_TAKEN`.

### `POST /reservations/:id/cancel`

Sin cuerpo.

- **204**: cancelada; el bloque queda libre de inmediato.
- **404** `NOT_FOUND` si no existe, ya se canceló o es de otro usuario; **409** `RESERVATION_STARTED`.

## Comportamiento esperado de la interfaz

- Muestra siempre `error.message`. Si no hay respuesta del servidor, usa el mensaje de `INTERNAL_ERROR`.
- Ante `UNAUTHENTICATED` vuelve al inicio de sesión y muestra el mensaje.
- Ante `SLOT_TAKEN` o `SLOT_IN_PAST` recarga la grilla.
- Pide confirmación antes de reservar y de cancelar, y desactiva el botón mientras se envía.
- Muestra los bloques como `14:00 – 15:00`; el último, como `23:00 – 24:00`.
- Distingue los estados con texto además de color: "Disponible", "Reservado" y "Pasado".
