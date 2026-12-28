# Research: Reserva de Canchas de Pádel

**Date**: 2026-12-28 | **Plan**: [plan.md](./plan.md)

La constitución ya fija React, Tailwind, Express, SQLite y TypeScript. Aquí se resuelve lo que dejaba
abierto. Lo marcado como **Comprobado** se ejecutó en un proyecto temporal con Node 22.22.3.

## 1. Prevención de colisiones (FR-011, SC-001)

- **Decision**: Transacción `BEGIN IMMEDIATE` que valida y después inserta, más un índice único parcial
  sobre cancha, fecha y hora, limitado a las reservas no canceladas.
- **Rationale**: La validación previa cumple el Principio I y permite dar un mensaje preciso. El índice
  impide el duplicado aunque falle el código. Al ser parcial, cancelar libera el bloque de inmediato.
- **Comprobado**: Un duplicado desde otra conexión falla con `SQLITE_CONSTRAINT_UNIQUE`, y el bloque se
  puede volver a reservar tras cancelar.
- **Alternatives considered**: Solo validar antes de insertar (sin garantía en la base de datos); solo el
  índice (incumple la validación previa); bloqueos en memoria (se pierden al reiniciar).

## 2. Máximo 1 reserva activa (FR-013)

- **Decision**: Comprobarlo dentro de la misma transacción `IMMEDIATE`.
- **Rationale**: "Activa" depende de la hora actual, y un índice de SQLite no puede usarla. `IMMEDIATE`
  toma el bloqueo de escritura antes de leer, así que dos solicitudes no pueden ver ambas "sin reserva".
- **Comprobado**: Con una transacción `IMMEDIATE` abierta, otra conexión no puede iniciar la suya.
- **Alternatives considered**: Columna `is_active` con índice único (exige una tarea que la actualice al
  terminar cada bloque).

## 3. Orden de validación al reservar

- **Decision**: Datos válidos → bloque no iniciado → usuario sin reserva activa → bloque libre.
- **Rationale**: Quien ya tiene una reserva activa recibe siempre ese motivo, como pide el escenario 5 de
  US3. También evita que un doble clic diga que "otro" tomó el bloque que el usuario acaba de reservar.
- **Alternatives considered**: Comprobar primero el bloque (mensaje confuso en el doble clic).

## 4. Sesiones (FR-003, FR-004)

- **Decision**: Token aleatorio de 32 bytes en una cookie `HttpOnly`, `SameSite=Lax`. La base de datos
  guarda su hash SHA-256 y la última actividad. Cada petición protegida válida reinicia el plazo.
- **Rationale**: Permite vencer por inactividad y cerrar sesión de verdad. JavaScript no puede leer la
  cookie, y una copia de la base de datos no revela tokens utilizables.
- **Detalle**: `GET /api/auth/me` solo informa si hay sesión y no reinicia el plazo. El frontend no hace
  consultas periódicas, porque mantendrían viva la sesión sin acciones del usuario.
- **Alternatives considered**: JWT (difícil de revocar y de vencer por inactividad); `express-session`
  (dependencia y almacén adicionales para una sola tabla).

## 5. Contraseñas (FR-001, FR-002)

- **Decision**: `scrypt` de `node:crypto`, asíncrono, con sal aleatoria por usuario y comparación con
  `timingSafeEqual`.
- **Rationale**: Es un algoritmo adecuado para contraseñas y no añade dependencias. Si el correo no
  existe se calcula igualmente un hash, para que el tiempo de respuesta tampoco lo delate.
- **Alternatives considered**: `argon2` y `bcrypt` (válidos, pero añaden una dependencia).

## 6. Fechas y horas

- **Decision**: Guardar `date` como `AAAA-MM-DD` y `hour` como entero de 0 a 23, ambos en hora de
  Medellín. El backend obtiene la hora actual restando 5 horas a UTC.
- **Rationale**: Colombia no tiene horario de verano, así que el desfase es fijo. Comparar
  `(date, hour)` con el momento actual basta para saber si un bloque pasó, está en curso o es futuro.
- **Comprobado**: SQLite compara correctamente pares `(fecha, hora)` entre días distintos.
- **Alternatives considered**: Guardar instantes UTC (conversiones en cada consulta); usar la hora del
  navegador (incorrecta fuera de Colombia y manipulable).

## 7. Frontend

- **Decision**: Vite, estado con Hooks, una vista elegida en `App.tsx` y calendario con
  `<input type="date">`.
- **Rationale**: Son 3 vistas. El calendario nativo es accesible y funciona en móviles. El proxy de Vite
  mantiene un solo origen, por lo que no hace falta configurar CORS.
- **Comprobado**: Vite 8, React 19 y Tailwind 4 compilan juntos con el plugin `@tailwindcss/vite`.
- **Alternatives considered**: React Router, Redux o TanStack Query, y librerías de calendario (más
  dependencias de las que el alcance necesita).

## 8. Validación y errores (FR-017)

- **Decision**: Funciones de validación propias y un único middleware de errores con el formato
  `{ error: { code, message } }`.
- **Rationale**: Solo hay 3 cuerpos de petición. Express 5 envía al middleware los errores de funciones
  asíncronas, así que todo fallo inesperado termina en un mensaje amigable.
- **Comprobado**: Un error lanzado en una ruta asíncrona llega al middleware.
- **Alternatives considered**: Zod (útil con más formularios).

## 9. Pruebas

- **Decision**: Vitest y `fetch` contra la aplicación escuchando en un puerto libre, con una base de datos
  temporal por archivo y reloj inyectado.
- **Rationale**: Ejercita HTTP, cookies y SQLite reales, incluidos los 50 intentos simultáneos, y permite
  que los archivos de prueba se ejecuten en paralelo.
- **Alternatives considered**: Simular la base de datos (no probaría la regla crítica); Playwright (se
  puede añadir si la interfaz crece).

## Descartado por no estar en `spec.md` (Principio V)

Límite de intentos de inicio de sesión, verificación de correo, recuperación de contraseña, roles,
paginación del historial y despliegue en producción. Antes de publicar la aplicación en internet habría
que especificar al menos el límite de intentos, HTTPS y la cookie `Secure`.
