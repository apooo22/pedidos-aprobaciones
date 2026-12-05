# Feature Specification: Crear y enviar pedido a aprobación

**Feature Branch**: `001-crear-enviar-pedido`

**Created**: 2026-11-21

**Status**: Draft

**Input**: User description: "Como SOLICITANTE quiero crear un pedido (orden de compra o de servicio) y enviarlo a aprobación, para que mi solicitud siga el flujo establecido por la organización. El solicitante crea un pedido en estado BORRADOR con: tipo (compra o servicio), descripción/justificación, centro de costo, una o más líneas (concepto, cantidad, precio unitario) y moneda. El importe total se calcula a partir de las líneas. Mientras está en BORRADOR puede consultarlo, editarlo y guardarlo tantas veces como quiera; nadie más puede modificarlo. Al enviarlo, el sistema valida que esté completo; si es válido pasa a ENVIADO y luego a EN_APROBACION, quedando asignado al flujo de aprobación que corresponda por monto, centro de costo y jerarquía. Una vez enviado ya no puede editarse. El solicitante puede listar sus propios pedidos y ver su estado actual. Un envío repetido por error no debe generar pedidos ni envíos duplicados. Fuera de alcance: decidir aprobaciones (002), configurar flujos (003), cancelar (004) y auditoría (005)."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Crear y editar un pedido en borrador (Priority: P1)

Un SOLICITANTE registra una nueva necesidad de compra o de servicio. Indica el tipo de pedido,
una descripción o justificación, el centro de costo al que se imputa, la moneda y una o más
líneas (concepto, cantidad y precio unitario). El sistema guarda el pedido en estado `BORRADOR`
y calcula el importe de cada línea y el importe total. El solicitante puede volver a él cuantas
veces quiera para completarlo o corregirlo antes de enviarlo.

**Why this priority**: es la puerta de entrada de todo el sistema; sin pedidos no hay nada que
aprobar. Por sí sola ya aporta valor: el solicitante puede preparar su solicitud con calma y
sin perder información.

**Independent Test**: se puede probar por completo creando un pedido, cerrándolo, volviendo a
abrirlo, modificando líneas y comprobando que los datos y los importes calculados se conservan.

**Acceptance Scenarios**:

1. **Given** un SOLICITANTE autenticado, **When** crea un pedido de tipo compra con descripción,
   centro de costo, moneda y dos líneas, **Then** el pedido queda en estado `BORRADOR`, con un
   identificador único, el solicitante como propietario, y el importe total igual a la suma de
   cantidad × precio unitario de cada línea.
2. **Given** un pedido en `BORRADOR` propiedad del solicitante, **When** agrega, modifica o
   elimina líneas y guarda, **Then** los cambios se conservan y el importe total se recalcula.
3. **Given** un SOLICITANTE, **When** guarda un pedido parcialmente completo (por ejemplo, sin
   líneas), **Then** el sistema lo acepta como `BORRADOR` e indica qué datos faltan para poder
   enviarlo.
4. **Given** un pedido en `BORRADOR` de otro solicitante, **When** un usuario distinto del
   propietario intenta consultarlo o modificarlo, **Then** el sistema lo impide y el pedido no
   cambia.

---

### User Story 2 - Enviar el pedido a aprobación (Priority: P1)

Cuando el pedido está completo, el SOLICITANTE lo envía. El sistema verifica que cumpla todas
las reglas de completitud; si las cumple, el pedido pasa a `ENVIADO` y, a continuación, a
`EN_APROBACION`, quedando asociado al flujo de aprobación que corresponda según su importe, su
centro de costo y la jerarquía organizacional del solicitante. Desde ese momento el pedido ya
no puede editarse.

**Why this priority**: es el objetivo de negocio de la feature: que la solicitud entre en el
circuito formal de aprobación de la organización.

**Independent Test**: se puede probar creando un pedido completo, enviándolo y comprobando su
nuevo estado, el flujo de aprobación asignado y que ya no admite cambios.

**Acceptance Scenarios**:

1. **Given** un pedido en `BORRADOR` completo y válido, **When** su propietario lo envía,
   **Then** el pedido pasa a `ENVIADO` y luego a `EN_APROBACION`, con el flujo de aprobación
   correspondiente asignado.
2. **Given** un pedido en `BORRADOR` incompleto o inválido, **When** su propietario lo envía,
   **Then** el sistema rechaza el envío, el pedido permanece en `BORRADOR` y se informa al
   solicitante de todos los motivos a la vez.
3. **Given** un pedido en `EN_APROBACION`, **When** su propietario intenta modificarlo,
   **Then** el sistema lo impide e informa que un pedido enviado no puede editarse.
4. **Given** un pedido ya enviado, **When** el solicitante repite el envío por error (doble
   clic, reintento, pérdida de conexión), **Then** no se crea un segundo envío ni un pedido
   duplicado y el solicitante obtiene el mismo resultado que en el primer envío.
5. **Given** un pedido en `BORRADOR` válido para el que no existe ningún flujo de aprobación
   aplicable, **When** su propietario lo envía, **Then** [NEEDS CLARIFICATION: ¿se rechaza el
   envío y el pedido sigue en `BORRADOR`, o el pedido queda en `ENVIADO` a la espera de que un
   administrador configure un flujo?].
6. **Given** cualquier cambio de estado del pedido (creación en `BORRADOR`, `ENVIADO`,
   `EN_APROBACION`), **When** se produce, **Then** queda registrado quién lo hizo, cuándo, el
   estado anterior y el nuevo.

---

### User Story 3 - Consultar mis pedidos y su estado (Priority: P2)

El SOLICITANTE ve un listado de sus propios pedidos con su estado actual, importe total, centro
de costo y fecha, y puede abrir cualquiera de ellos para ver su detalle completo.

**Why this priority**: da visibilidad y reduce consultas manuales ("¿en qué va mi pedido?"),
pero el núcleo de valor (crear y enviar) funciona sin él.

**Independent Test**: se puede probar con un solicitante que tiene pedidos en distintos estados,
comprobando que el listado muestra solo los suyos, con el estado correcto, y que puede filtrarlos
y recorrerlos por páginas.

**Acceptance Scenarios**:

1. **Given** un SOLICITANTE con pedidos en `BORRADOR` y en `EN_APROBACION`, **When** consulta
   sus pedidos, **Then** ve todos los suyos, cada uno con su estado actual, y ninguno de otros
   solicitantes.
2. **Given** un SOLICITANTE con muchos pedidos, **When** consulta el listado, **Then** los
   resultados se presentan por páginas, ordenados por defecto del más reciente al más antiguo,
   y puede filtrar por estado.
3. **Given** un pedido propio, **When** el solicitante abre su detalle, **Then** ve todos sus
   datos, líneas, importes, estado actual y el historial de cambios de estado.

---

### Edge Cases

- Línea con cantidad cero o negativa, o con precio unitario negativo: se rechaza la línea.
- Precio unitario cero (artículo sin coste): se admite, pero el pedido debe tener importe total
  mayor que cero para poder enviarse.
- Importes con más decimales de los que admite la moneda: se rechazan; no se redondean en
  silencio.
- Pedido sin líneas, sin descripción, sin centro de costo o sin moneda: puede guardarse como
  borrador, pero no enviarse.
- Centro de costo inexistente o inactivo: el envío se rechaza.
- El solicitante edita el borrador en dos ventanas a la vez: el segundo guardado no debe
  sobrescribir sin aviso los cambios del primero.
- El solicitante envía el pedido mientras tiene una edición sin guardar abierta en otra ventana:
  la edición posterior se rechaza porque el pedido ya no está en `BORRADOR`.
- Un usuario con rol distinto de SOLICITANTE (por ejemplo, AUDITOR) intenta crear un pedido: se
  le deniega.
- El listado de un solicitante sin pedidos muestra un estado vacío claro, no un error.

## Requirements *(mandatory)*

### Functional Requirements

**Creación y edición**

- **FR-001**: El sistema DEBE permitir a un usuario con rol SOLICITANTE crear un pedido, que
  nace en estado `BORRADOR` y cuyo propietario es ese solicitante.
- **FR-002**: Un pedido DEBE contener: tipo (`COMPRA` o `SERVICIO`), descripción/justificación,
  centro de costo, moneda y una o más líneas; cada línea con concepto, cantidad y precio
  unitario.
- **FR-003**: El sistema DEBE calcular el importe de cada línea (cantidad × precio unitario) y
  el importe total del pedido (suma de las líneas), siempre en la moneda del pedido y sin
  pérdida de precisión.
- **FR-004**: Todas las líneas de un pedido DEBEN expresarse en la moneda del pedido.
- **FR-005**: El sistema DEBE permitir guardar un `BORRADOR` incompleto e indicar qué datos
  faltan para poder enviarlo.
- **FR-006**: Solo el propietario DEBE poder consultar y modificar sus pedidos en esta feature;
  cualquier intento de otro usuario DEBE rechazarse sin revelar los datos del pedido.
- **FR-007**: El sistema DEBE permitir editar un pedido únicamente mientras está en `BORRADOR`.
- **FR-008**: El sistema DEBE detectar ediciones simultáneas sobre el mismo borrador y DEBE
  impedir que una sobrescriba a otra sin aviso.
- **FR-009**: El solicitante solo DEBE poder imputar pedidos a centros de costo
  [NEEDS CLARIFICATION: ¿a cualquier centro de costo activo de la organización, o solo a los
  centros de costo a los que está asociado el solicitante?].

**Envío a aprobación**

- **FR-010**: El sistema DEBE permitir al propietario enviar un pedido en `BORRADOR`.
- **FR-011**: Al enviar, el sistema DEBE validar que: todos los campos obligatorios estén
  informados, exista al menos una línea, cada línea tenga cantidad mayor que cero y precio
  unitario mayor o igual que cero, el importe total sea mayor que cero y el centro de costo
  exista y esté activo.
- **FR-012**: Si la validación falla, el pedido DEBE permanecer en `BORRADOR` y el sistema DEBE
  informar todos los incumplimientos en una sola respuesta.
- **FR-013**: Si la validación es correcta, el pedido DEBE pasar a `ENVIADO` y después a
  `EN_APROBACION`, quedando asociado al flujo de aprobación aplicable según importe, centro de
  costo y jerarquía organizacional del solicitante.
- **FR-014**: El sistema DEBE rechazar cualquier transición de estado no permitida (por ejemplo,
  enviar un pedido que no está en `BORRADOR`) con un mensaje de negocio claro.
- **FR-015**: Un envío repetido del mismo pedido (reintento o error del usuario) NO DEBE
  generar un segundo envío, un pedido duplicado ni un segundo flujo de aprobación; DEBE
  devolver el mismo resultado que el envío original.
- **FR-016**: Una creación repetida por error (mismo intento de creación reenviado) NO DEBE
  generar pedidos duplicados.
- **FR-017**: El comportamiento cuando no existe un flujo de aprobación aplicable DEBE ser el
  definido en el escenario 5 de la User Story 2.

**Consulta**

- **FR-018**: El solicitante DEBE poder listar sus propios pedidos con estado actual, tipo,
  importe total, moneda, centro de costo y fecha de creación y de envío.
- **FR-019**: El listado DEBE presentarse por páginas, admitir ordenación (por defecto, del más
  reciente al más antiguo) y filtrado por estado.
- **FR-020**: El solicitante DEBE poder ver el detalle completo de un pedido propio, incluido su
  historial de cambios de estado.

**Trazabilidad**

- **FR-021**: Cada cambio de estado de un pedido DEBE quedar registrado de forma permanente e
  inalterable con: actor, fecha y hora, estado anterior, estado nuevo y comentario (si lo hay).

### Key Entities *(include if feature involves data)*

- **Pedido**: solicitud de compra o de servicio. Atributos: identificador, tipo, descripción o
  justificación, solicitante (propietario), centro de costo, moneda, importe total, estado
  actual, fechas de creación, última modificación y envío, y el flujo de aprobación asignado
  tras el envío.
- **LineaPedido**: cada concepto solicitado dentro de un pedido. Atributos: concepto, cantidad,
  precio unitario e importe de la línea. Pertenece a un único pedido.
- **Importe**: cantidad monetaria exacta siempre acompañada de su moneda.
- **CentroCosto**: unidad organizacional a la que se imputa el gasto. Atributos: código, nombre,
  estado (activo o inactivo). Se usa aquí, pero se administra fuera de esta feature.
- **FlujoAprobacion**: circuito de aprobación que se asigna al pedido al enviarlo, según
  importe, centro de costo y jerarquía. En esta feature solo se selecciona y asigna; su
  configuración pertenece a la feature 003.
- **Solicitante**: usuario con rol SOLICITANTE, con una posición en la jerarquía organizacional
  que interviene en la selección del flujo.
- **RegistroCambioEstado**: anotación inmutable de cada transición: pedido, actor, fecha y hora,
  estado anterior, estado nuevo y comentario.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Un solicitante crea y envía un pedido de hasta 5 líneas en menos de 3 minutos.
- **SC-002**: El 95 % de los solicitantes envía su primer pedido con éxito al primer intento
  sin ayuda.
- **SC-003**: El 100 % de los pedidos enviados queda en `EN_APROBACION` con un flujo de
  aprobación asignado; ningún pedido queda en un estado intermedio sin explicación.
- **SC-004**: 0 pedidos o envíos duplicados por reintentos o doble envío en las pruebas de
  aceptación y en producción.
- **SC-005**: 0 casos en los que un usuario pueda ver o modificar pedidos de otro solicitante.
- **SC-006**: El 100 % de los cambios de estado tiene su registro de trazabilidad completo
  (actor, fecha y hora, estado anterior y nuevo).
- **SC-007**: El solicitante ve el estado actualizado de su pedido inmediatamente después de
  enviarlo y encuentra cualquier pedido propio en su listado en menos de 10 segundos.
- **SC-008**: Los importes totales coinciden al céntimo con la suma de las líneas en el 100 %
  de los pedidos.

## Assumptions

- Los usuarios ya están autenticados y tienen asignado su rol; la gestión de usuarios y roles
  está fuera de esta feature.
- Los centros de costo, la jerarquía organizacional y los flujos de aprobación ya existen (los
  flujos los configura la feature 003). Mientras la 003 no exista, se cuenta con al menos un
  flujo predefinido.
- El paso de `ENVIADO` a `EN_APROBACION` es automático e inmediato tras un envío válido; el
  solicitante no tiene que hacer nada más.
- Cada pedido usa una única moneda, elegida entre las monedas habilitadas por la organización.
  No hay conversión entre monedas en esta feature.
- No hay límite mínimo ni máximo de importe en esta feature, más allá de exigir un total mayor
  que cero. Los umbrales por importe los definen los flujos de aprobación.
- Los archivos adjuntos (cotizaciones, facturas) quedan fuera de esta feature.
- Descartar o cancelar un pedido, incluido un borrador, pertenece a la feature 004.
- Las decisiones de los aprobadores (aprobar, rechazar, devolver) pertenecen a la feature 002;
  la reedición de pedidos `DEVUELTO` se especificará cuando se cierre el TODO de transiciones
  de la constitución.
- La consulta de auditoría por parte del AUDITOR pertenece a la feature 005; esta feature solo
  garantiza que los registros de trazabilidad se generen.
- No se envían notificaciones (correo u otras) en esta feature.
