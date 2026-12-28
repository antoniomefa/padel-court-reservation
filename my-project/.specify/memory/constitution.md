<!--
Sync Impact Report (temporal: eliminar antes de hacer commit)
- Versión: plantilla sin versionar → 1.0.0 (ratificación inicial)
- Principios definidos (antes placeholders):
  I. Integridad del Dominio y Cero Colisiones
  II. Autenticación Obligatoria
  III. Simplicidad y Estructura Plana
  IV. Errores Amigables y HTTP Semántico
  V. Cero Código Sombra y Fuente de la Verdad
- Secciones añadidas: Naturaleza del Proyecto, Stack Tecnológico, Flujo de Trabajo SDD
- Secciones eliminadas: ninguna
- Placeholders diferidos: ninguno
- Por precisar en spec.md: duración de los bloques de reserva y horario de operación.
-->

# Sistema de Reservas de Pádel Constitution

## Naturaleza del Proyecto

Esta es una aplicación para la reserva de canchas de pádel. Su propósito es permitir a los usuarios
autenticarse y gestionar reservas de tiempo en espacios específicos.

## Core Principles

### I. Integridad del Dominio y Cero Colisiones (INMUTABLE)

- **Catálogo cerrado:** El sistema DEBE manejar únicamente estas 5 canchas fijas: Cancha Laureles,
  Cancha El Poblado, Cancha Belén, Cancha Robledo y Cancha Envigado.
- **Bloques de tiempo:** Las reservas DEBEN operar en formato de 24 horas.
- **Prevención de colisiones (double-booking):** NUNCA se debe escribir una reserva en la base de
  datos sin validar primero que la cancha seleccionada esté libre en ese horario.

**Justificación:** Evitar la doble reserva es la regla crítica del sistema; si falla, la aplicación
pierde su propósito.

### II. Autenticación Obligatoria (INMUTABLE)

- Todo flujo de reserva DEBE exigir un usuario con sesión activa.
- Toda petición de reserva sin sesión activa DEBE rechazarse con el código 401.

**Justificación:** Cada reserva debe pertenecer a un usuario identificado.

### III. Simplicidad y Estructura Plana

- El código DEBE organizarse en una estructura simple: `/frontend`, `/backend` y `/db`.
- NO se debe implementar "Clean Architecture" ni otros patrones complejos.
- Se DEBE priorizar la programación funcional y usar componentes funcionales con Hooks en React.
- NO se deben usar clases, salvo que sea obligatorio.
- Se DEBE usar `camelCase` para funciones y variables, y `PascalCase` para interfaces y tipos.

**Justificación:** El alcance es pequeño y cerrado; la sobreingeniería solo añade costo.

### IV. Errores Amigables y HTTP Semántico

- **UI:** NUNCA se deben exponer errores crudos ni *stack traces* al usuario final. Todo error
  técnico DEBE traducirse a un mensaje amigable, por ejemplo: "La cancha ya fue reservada en este
  horario".
- **Backend:** Siempre se DEBEN retornar códigos de estado HTTP semánticos: 400 para petición
  inválida, 401 para no autenticado y 409 para conflicto de reserva.

**Justificación:** El usuario necesita saber qué hacer, y el frontend necesita distinguir cada caso.

### V. Cero Código Sombra y Fuente de la Verdad

- El agente de IA DEBE construir estrictamente lo documentado en `spec.md`.
- NO se deben añadir características "por si acaso", como pasarelas de pago o perfiles complejos.
- Si una instrucción del usuario contradice esta constitución, o si se detecta una falla lógica, el
  agente DEBE detenerse, advertir del problema y solicitar la actualización de `spec.md` antes de
  tocar el código fuente.

**Justificación:** En Spec Driven Development, la especificación dirige el código y no al revés.

## Stack Tecnológico

- **Frontend / UI:** React, con Tailwind CSS para los estilos.
- **Backend:** Node.js con Express.
- **Base de datos:** SQLite local (archivo `padel.db`), con `better-sqlite3` o sentencias SQL puras.
  NO se deben usar ORMs pesados.
- **Lenguaje:** TypeScript en todo el stack.

## Flujo de Trabajo SDD

1. Toda funcionalidad DEBE estar documentada en `spec.md` antes de implementarse.
2. Todo plan DEBE verificarse contra los principios de esta constitución antes de escribir código.
3. Ante una contradicción o falla lógica, se DEBE aplicar el Principio V.

## Governance

- **Supremacía:** Esta constitución prevalece sobre cualquier otra práctica o documento del
  proyecto, incluido `spec.md`.
- **Enmiendas:** Todo cambio DEBE ser aprobado por el responsable del proyecto y registrarse en este
  archivo con su nueva versión y fecha.
- **Versionado semántico:** MAJOR para eliminar o redefinir principios de forma incompatible; MINOR
  para añadir principios o secciones, o ampliarlos sustancialmente; PATCH para aclaraciones y
  correcciones de redacción.
- **Cumplimiento:** Toda especificación, plan y revisión de código DEBE comprobar el cumplimiento de
  estos principios. Todo incumplimiento DEBE corregirse antes de continuar.

**Version**: 1.0.0 | **Ratified**: 2026-12-27 | **Last Amended**: 2026-12-27
