# Quickstart: Reserva de Canchas de Pádel

**Date**: 2026-12-28 | **Plan**: [plan.md](./plan.md) | **API**: [contracts/api.md](./contracts/api.md)

Guía para comprobar la funcionalidad completa una vez implementada. Los comandos se ejecutan desde la raíz
del proyecto y definen los scripts que la implementación debe ofrecer.

## Requisitos

- Node.js 22.12 o superior y npm.

## Puesta en marcha

```bash
npm install
npm run dev:backend    # http://localhost:3000, crea db/padel.db si no existe
npm run dev:frontend   # en otra terminal: http://localhost:5173
```

## Comprobaciones automáticas

```bash
npm run typecheck
npm test
npm run build
```

Resultado esperado: las tres terminan sin errores. `npm test` debe cubrir:

| Prueba | Resultado esperado | Criterio |
|---|---|---|
| 50 usuarios reservan a la vez el mismo bloque | 1 respuesta 201, 49 `SLOT_TAKEN` y 1 fila vigente | SC-001 |
| Un usuario reserva a la vez dos bloques distintos | 1 respuesta 201 y 1 `ACTIVE_RESERVATION_EXISTS` | FR-013 |
| Insertar un duplicado directamente en la base de datos | Lo rechaza el índice único | FR-011 |
| Actividad a los 29:59 y a los 30:00 minutos | La primera continúa; la segunda responde 401 | FR-003 |
| Consultar `/auth/me` durante la inactividad | No prolonga la sesión | FR-003 |
| Cada ruta protegida sin sesión | 401 | SC-005 |
| Cancelar una reserva ajena | 404 y la reserva se mantiene | SC-005 |
| Reservar o cancelar un bloque recién iniciado | `SLOT_IN_PAST` o `RESERVATION_STARTED` | FR-012, FR-015 |
| Reservar tras terminar el bloque activo | 201 | FR-013 |
| Fallo interno provocado | 500 con mensaje amigable, sin detalles técnicos | FR-017 |

## Recorrido manual

Usa dos navegadores, o una ventana normal y otra privada, con los usuarios A y B.

1. **Registro (US1)**: registra a A y a B. Repite el correo de A y prueba una contraseña de 7 caracteres:
   ambos intentos muestran un mensaje claro. Inicia sesión con los dos.
2. **Exploración (US2)**: aparecen las 5 canchas. Con la fecha de hoy hay 24 bloques y los ya iniciados no
   se pueden elegir.
3. **Colisión (US3)**: A y B abren Cancha Belén, mañana. A reserva 14:00 – 15:00. B, sin recargar, intenta
   el mismo bloque y ve "La cancha ya fue reservada en este horario"; su grilla se actualiza.
4. **Límite (US3)**: A intenta reservar otro bloque y se le explica que ya tiene una reserva activa.
5. **Panel (US4)**: A ve su reserva en futuras. Abre la cancelación y no confirma: se mantiene. Confirma:
   desaparece, y B ya puede reservar ese bloque.
6. **Lista vacía**: A ve un mensaje de que no tiene reservas.
7. **Sesión**: A cierra sesión y ya no accede a las canchas ni a su panel.
8. **Fallo inesperado**: detén el backend y actúa como B: aparece un mensaje amigable.

Durante el recorrido, comprueba que registrarse e iniciar sesión toma menos de 2 minutos (SC-003),
reservar menos de 1 minuto (SC-002) y la grilla menos de 2 segundos (SC-004).
