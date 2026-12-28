# Feature Specification: Reserva de Canchas de Pádel

**Feature Branch**: `001-reserva-canchas`

**Created**: 2026-12-27

**Status**: Draft

**Input**: User description: "Autenticación de usuarios con correo y contraseña; exploración de 5 canchas
fijas con disponibilidad por fecha en bloques de 1 hora; creación de reservas con prevención de
colisiones; panel Mis Reservas con reservas futuras, historial y cancelación. Sin pagos, panel de
administrador, notificaciones externas, reservas de más de 1 hora ni matchmaking."

## Clarifications

### Session 2026-12-28

- Q: ¿Cuántas reservas activas puede tener un usuario al mismo tiempo? → A: Máximo 1 reserva activa; para
  reservar otra debe esperar a que termine su bloque o cancelarla antes de que inicie.
- Q: ¿Cuánto tiempo permanece abierta la sesión antes de tener que volver a iniciarla? → A: Vence tras 30
  minutos sin actividad.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Registro e inicio de sesión (Priority: P1)

Una persona crea una cuenta con su correo electrónico y contraseña, e inicia sesión para acceder a la
disponibilidad y a las reservas.

**Why this priority**: Todo flujo de reserva exige una sesión activa; sin ella no se puede usar nada más.

**Independent Test**: Registrar una cuenta, cerrar sesión, volver a iniciarla y comprobar que las
pantallas protegidas solo son accesibles con sesión activa.

**Acceptance Scenarios**:

1. **Given** una persona sin cuenta, **When** se registra con un correo válido no registrado y una
   contraseña válida, **Then** la cuenta se crea y puede iniciar sesión.
2. **Given** un correo ya registrado, **When** alguien intenta registrarse con él, **Then** el sistema
   rechaza el registro con un mensaje claro.
3. **Given** un usuario registrado, **When** ingresa credenciales correctas, **Then** accede a la
   exploración de canchas.
4. **Given** un usuario registrado, **When** ingresa credenciales incorrectas, **Then** el sistema
   rechaza el acceso sin indicar si falló el correo o la contraseña.
5. **Given** una persona sin sesión activa, **When** intenta ver la disponibilidad o reservar,
   **Then** el sistema se lo impide y le pide iniciar sesión.
6. **Given** un usuario con 30 minutos sin actividad, **When** intenta cualquier acción protegida,
   **Then** el sistema la rechaza y le pide iniciar sesión de nuevo.
7. **Given** un usuario con sesión activa, **When** realiza una acción antes de cumplir 30 minutos sin
   actividad, **Then** la sesión continúa y el plazo se reinicia.

---

### User Story 2 - Consultar disponibilidad (Priority: P1)

Un usuario con sesión activa elige una de las 5 canchas y una fecha en el calendario, y ve qué bloques
de 1 hora están disponibles o reservados.

**Why this priority**: El usuario necesita conocer los horarios libres para poder reservar.

**Independent Test**: Con reservas existentes conocidas, elegir cancha y fecha y comprobar que los 24
bloques muestran el estado correcto.

**Acceptance Scenarios**:

1. **Given** un usuario con sesión activa, **When** abre la exploración, **Then** ve exactamente las 5
   canchas: Cancha Laureles, Cancha El Poblado, Cancha Belén, Cancha Robledo y Cancha Envigado.
2. **Given** una cancha elegida, **When** selecciona una fecha, **Then** ve 24 bloques de 1 hora, de
   00:00 a 24:00.
3. **Given** una cancha con el bloque 14:00 a 15:00 reservado, **When** el usuario consulta esa fecha,
   **Then** ese bloque aparece como "Reservado" y los bloques futuros libres como "Disponible".
4. **Given** la fecha de hoy, **When** el usuario ve la grilla, **Then** los bloques ya iniciados no se
   pueden seleccionar.

---

### User Story 3 - Crear una reserva (Priority: P1)

Un usuario selecciona un bloque disponible y confirma la reserva. El sistema vuelve a validar la
disponibilidad antes de registrarla.

**Why this priority**: Es el propósito central del sistema y contiene su regla crítica.

**Independent Test**: Reservar un bloque libre y luego hacer que dos usuarios confirmen el mismo bloque
a la vez, comprobando que solo uno lo obtiene.

**Acceptance Scenarios**:

1. **Given** un bloque disponible y un usuario que puede reservar, **When** lo selecciona y confirma,
   **Then** la reserva se crea y el bloque pasa a "Reservado".
2. **Given** un bloque que otro usuario tomó después de cargarse la grilla, **When** el usuario
   confirma, **Then** la reserva se rechaza con el mensaje "La cancha ya fue reservada en este horario".
3. **Given** dos usuarios que confirman el mismo bloque simultáneamente, **When** se procesan ambas
   solicitudes, **Then** solo una reserva se crea y la otra se rechaza.
4. **Given** un bloque que ya inició o pasó, **When** se intenta reservar, **Then** el sistema lo
   rechaza con un mensaje claro.
5. **Given** un usuario con 1 reserva activa (FR-013), **When** intenta crear otra en cualquier cancha,
   fecha u horario, **Then** el sistema la rechaza y le explica que ya tiene una reserva activa.
6. **Given** un usuario cuya reserva activa terminó o fue cancelada, **When** reserva un bloque
   disponible, **Then** la reserva se crea.

---

### User Story 4 - Gestionar Mis Reservas (Priority: P2)

Un usuario consulta sus reservas futuras y su historial, y puede cancelar una reserva futura.

**Why this priority**: Completa el ciclo de uso, pero la reserva ya aporta valor sin este panel.

**Independent Test**: Con un usuario que tiene reservas futuras y pasadas, comprobar ambas listas y
cancelar una reserva futura.

**Acceptance Scenarios**:

1. **Given** un usuario con reservas futuras y pasadas, **When** abre su panel, **Then** las ve
   separadas, cada una con nombre de la cancha, fecha y hora.
2. **Given** una reserva futura propia, **When** el usuario la selecciona y confirma la cancelación,
   **Then** deja de aparecer en sus reservas futuras y el bloque vuelve a estar "Disponible".
3. **Given** el aviso de confirmación de cancelación, **When** el usuario no confirma, **Then** la
   reserva se mantiene.
4. **Given** una reserva de otro usuario, **When** alguien intenta verla en su panel o cancelarla,
   **Then** el sistema lo impide.

### Edge Cases

- Si el bloque inicia mientras el usuario está confirmando, la reserva se rechaza por estar en el pasado.
- Si la sesión vence o se cierra antes de confirmar, no se crea la reserva y se pide iniciar sesión de nuevo.
- Si un usuario confirma dos veces seguidas, se crea como máximo una reserva para ese bloque.
- Si un usuario confirma a la vez dos bloques distintos, se crea como máximo una reserva.
- Si una reserva inicia mientras su panel está abierto, el sistema rechaza su cancelación.
- Si el usuario no tiene reservas, el panel muestra un mensaje de lista vacía.
- El bloque 23:00 a 24:00 pertenece a la fecha en que inicia.
- Ante un fallo inesperado, el usuario ve un mensaje amigable sin detalles técnicos.

## Requirements *(mandatory)*

### Functional Requirements

**Autenticación**

- **FR-001**: El sistema DEBE permitir registrarse con correo electrónico y contraseña.
- **FR-002**: El sistema DEBE rechazar correos con formato inválido o ya registrados, y contraseñas de
  menos de 8 caracteres.
- **FR-003**: Los usuarios DEBEN poder iniciar y cerrar sesión. La sesión DEBE vencer tras 30 minutos sin
  actividad; cada acción del usuario que consulta o modifica datos del sistema reinicia ese plazo.
- **FR-004**: El sistema DEBE exigir una sesión activa para ver la disponibilidad y para crear, ver o
  cancelar reservas.
- **FR-005**: Los usuarios DEBEN poder gestionar únicamente sus propias reservas.

**Exploración**

- **FR-006**: El sistema DEBE listar únicamente Cancha Laureles, Cancha El Poblado, Cancha Belén,
  Cancha Robledo y Cancha Envigado.
- **FR-007**: Los usuarios DEBEN poder elegir una cancha y una fecha en un calendario.
- **FR-008**: El sistema DEBE mostrar, para la cancha y fecha elegidas, 24 bloques de 1 hora en formato
  de 24 horas.
- **FR-009**: El sistema DEBE distinguir claramente los bloques "Disponibles" de los "Reservados", y
  DEBE impedir la selección de bloques reservados o ya iniciados.

**Creación de reservas**

- **FR-010**: Los usuarios DEBEN poder seleccionar un bloque disponible y confirmar su reserva.
- **FR-011**: El sistema DEBE volver a validar la disponibilidad al confirmar y NUNCA debe registrar dos
  reservas vigentes para la misma cancha, fecha y bloque, ni siquiera ante solicitudes simultáneas.
- **FR-012**: Cada reserva DEBE cubrir exactamente un bloque entero de 1 hora que aún no haya iniciado.
- **FR-013**: El sistema DEBE permitir como máximo 1 reserva activa por usuario, incluso ante
  solicitudes simultáneas. Una reserva está activa desde que se crea hasta que termina su bloque
  o se cancela.

**Mis Reservas**

- **FR-014**: El sistema DEBE mostrar a cada usuario sus reservas futuras y su historial de reservas
  pasadas, con nombre de la cancha, fecha y hora.
- **FR-015**: Los usuarios DEBEN poder cancelar una reserva propia que no haya iniciado, previa
  confirmación.
- **FR-016**: Al cancelar una reserva, el sistema DEBE liberar su bloque de inmediato.

**Errores**

- **FR-017**: El sistema DEBE comunicar todo error con un mensaje comprensible, sin detalles técnicos.

### Fuera de Alcance

- Pasarela de pagos; el pago se maneja presencialmente en el club.
- Panel de administrador para agregar, editar o eliminar canchas.
- Notificaciones externas por correo, SMS o WhatsApp.
- Reservas de más de 1 hora continua en una sola acción.
- Matchmaking para buscar compañeros de juego y torneos.

### Key Entities

- **Usuario**: Persona registrada, identificada por un correo único y protegida por contraseña. Tiene
  cero o más reservas.
- **Cancha**: Uno de los 5 espacios fijos, identificado por su nombre.
- **Reserva**: Asignación de una cancha a un usuario en una fecha y un bloque de 1 hora. Puede estar
  vigente o cancelada.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Ninguna combinación de cancha, fecha y bloque tiene más de una reserva vigente, incluso con
  50 intentos simultáneos sobre el mismo bloque.
- **SC-002**: Un usuario con sesión activa puede completar una reserva en menos de 1 minuto.
- **SC-003**: Una persona nueva puede registrarse e iniciar sesión en menos de 2 minutos.
- **SC-004**: La disponibilidad de una cancha y fecha se muestra en menos de 2 segundos en el 95 % de las
  consultas.
- **SC-005**: El 100 % de los intentos sin sesión activa o sobre reservas ajenas son rechazados.
- **SC-006**: El 100 % de los rechazos de reserva muestran un motivo comprensible sin detalles técnicos.

## Assumptions

- Las canchas operan las 24 horas, todos los días.
- Todas las fechas y horas usan la zona horaria de Medellín, Colombia (UTC-5).
- Un bloque se considera pasado para reservar o cancelar en cuanto inicia.
- Una reserva en curso se muestra con las futuras y pasa al historial cuando termina su bloque.
- Las reservas canceladas no aparecen en el panel ni en el historial.
- No hay límite de antelación para reservar ni penalización por cancelar.
- La grilla no muestra quién hizo cada reserva.
- La verificación del correo y la recuperación de contraseña quedan fuera de esta iteración.
