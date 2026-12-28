# Data Model: Reserva de Canchas de Pádel

**Date**: 2026-12-28 | **Plan**: [plan.md](./plan.md)

Los instantes (`*_at`) son milisegundos UTC. `date` y `hour` están en hora de Medellín (UTC-5). La conexión
activa `foreign_keys`.

## Relaciones

```text
users 1 ── 0..n sessions
users 1 ── 0..n reservations
courts 1 ── 0..n reservations
```

## `users`

| Campo | Tipo | Reglas |
|---|---|---|
| `id` | INTEGER | Clave primaria |
| `email` | TEXT | Obligatorio y único; sin espacios exteriores y en minúsculas |
| `password_hash` | TEXT | Obligatorio; sal y hash `scrypt`, nunca la contraseña |
| `created_at` | INTEGER | Obligatorio |

Validación: correo con formato válido y contraseña de 8 caracteres o más (FR-002).

## `sessions`

| Campo | Tipo | Reglas |
|---|---|---|
| `token_hash` | TEXT | Clave primaria; SHA-256 del token de la cookie |
| `user_id` | INTEGER | Obligatorio; referencia a `users` |
| `last_activity_at` | INTEGER | Obligatorio; se actualiza en cada petición protegida |

- **Activa**: han pasado menos de 30 minutos desde `last_activity_at`.
- **Vencida**: han pasado 30 minutos o más. Se rechaza y se elimina.
- **Cerrada**: la fila se elimina al cerrar sesión.

## `courts`

| Campo | Tipo | Reglas |
|---|---|---|
| `id` | INTEGER | Clave primaria |
| `name` | TEXT | Obligatorio y único |

Datos fijos, sembrados de forma repetible por `schema.sql`: 1 Cancha Laureles, 2 Cancha El Poblado,
3 Cancha Belén, 4 Cancha Robledo, 5 Cancha Envigado.

## `reservations`

| Campo | Tipo | Reglas |
|---|---|---|
| `id` | INTEGER | Clave primaria |
| `user_id` | INTEGER | Obligatorio; referencia a `users` |
| `court_id` | INTEGER | Obligatorio; referencia a `courts` |
| `date` | TEXT | Obligatorio; fecha real `AAAA-MM-DD` en que inicia el bloque |
| `hour` | INTEGER | Obligatorio; `CHECK (hour BETWEEN 0 AND 23)` |
| `created_at` | INTEGER | Obligatorio |
| `cancelled_at` | INTEGER | `NULL` si está vigente |

**Índices**

- `UNIQUE (court_id, date, hour) WHERE cancelled_at IS NULL`: una sola reserva vigente por bloque.
- `(user_id, date, hour)`: panel y comprobación de reserva activa.

**Estados**: solo se guarda la cancelación; el resto se calcula comparando `(date, hour)` con la fecha y
hora actuales `(D, H)`.

| Estado | Condición | ¿Activa? | ¿Cancelable? | Panel |
|---|---|---|---|---|
| Futura | vigente y `(date, hour) > (D, H)` | Sí | Sí | Futuras |
| En curso | vigente y `(date, hour) = (D, H)` | Sí | No | Futuras |
| Terminada | vigente y `(date, hour) < (D, H)` | No | No | Historial |
| Cancelada | `cancelled_at` no es `NULL` | No | No | No aparece |

```text
Futura ──inicia──> En curso ──termina──> Terminada
  └──cancela──> Cancelada
```

## Operaciones transaccionales

**Crear** (`IMMEDIATE`; "ahora" se lee dentro de la transacción):

1. Rechazar si el bloque no es futuro.
2. Rechazar si el usuario tiene una reserva futura o en curso.
3. Rechazar si la cancha ya tiene una reserva vigente en ese bloque.
4. Insertar. Si el índice único falla, responder igual que en el paso 3.

**Cancelar** (`IMMEDIATE`): buscar la reserva vigente por `id` y `user_id`, rechazar si ya inició y
guardar `cancelled_at`.

## Estado de un bloque en la grilla (calculado)

1. `reserved`: existe una reserva vigente, aunque el bloque ya haya iniciado.
2. `past`: no está reservado, pero ya inició.
3. `available`: libre y futuro. Es el único seleccionable.
