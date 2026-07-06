### **Ejercicio 15: Plan de Trabajo SCRUM e Historias de Usuario (Sistema de Galpones)**

Para abordar este ejercicio, simularemos un ciclo de trabajo ágil (un _Sprint_ corto adaptado al entorno universitario) cumpliendo con todas las fases del marco de trabajo SCRUM.

#### **Parte 1: Plan de Trabajo basado en SCRUM**

**1. Roles del Equipo (3 a 5 personas):**

- **Product Owner (PO):** Un integrante asume el rol de definir qué funcionalidades aportan más valor al cliente (la constructora de galpones) y valida que los criterios de aceptación sean correctos.
- **Scrum Master (SM):** Un integrante se encarga de facilitar el ejercicio, asegurar que se usen post-its (físicos o virtuales como Miro/Trello) y controlar los tiempos.
- **Developers (Equipo de Desarrollo):** El resto del equipo colabora activamente en la redacción clara y concisa de las historias de usuario.

**2. Eventos (El Sprint de la Clase):**

- **Sprint Planning (Planificación):** El equipo se reúne 15 minutos para seleccionar la temática exacta. Se define el _Sprint Goal_: "Tener 3 historias de usuario terminadas sobre presupuestos, seguimiento y reportes de galpones".
- **Sprint Execution (Desarrollo):** El equipo utiliza post-its para redactar las historias. Se discuten situaciones hipotéticas (ej. costos de chapa, vigas, mano de obra) para dar contexto a los requerimientos.
- **Sprint Review (Revisión):** Al finalizar, el equipo presenta sus historias al resto de la clase. El PO explica el contexto del sistema y se lee en voz alta cada criterio de aceptación. Se recibe retroalimentación constructiva de los demás grupos.
- **Sprint Retrospective (Retrospectiva):** El equipo debate brevemente qué salió bien (ej. "redactamos rápido") y qué mejorar (ej. "los criterios de aceptación fueron muy ambiguos al principio").

---

#### **Parte 2: Resolución Práctica (Entregable del Equipo)**

A continuación, se presentan las 3 historias de usuario generadas por el equipo, enfocadas en las características solicitadas (creación, seguimiento y reportes).

**Historia de Usuario 1: Creación de presupuesto detallado**

- **Título:** Generación de presupuesto inicial por etapas.
- **Descripción:** _COMO_ arquitecto responsable de la obra, _QUIERO_ poder crear un presupuesto detallado dividido por etapas de construcción (cimientos, estructura metálica, cerramientos) _PARA_ poder cotizarle al cliente el costo exacto del galpón de forma organizada.
- **Criterios de Aceptación:**
  1. El sistema debe permitir ingresar el costo de materiales y mano de obra por separado en cada etapa.
  2. El sistema debe calcular automáticamente el subtotal de cada etapa y el total general.
  3. No se debe permitir guardar un presupuesto si el valor total es igual o menor a $0.

**Historia de Usuario 2: Seguimiento del presupuesto durante la construcción**

- **Título:** Registro de gastos reales vs. proyectados.
- **Descripción:** _COMO_ jefe de obra, _QUIERO_ ir cargando los gastos reales a medida que avanza la construcción del galpón _PARA_ compararlos con el presupuesto inicial y detectar si nos estamos excediendo del límite.
- **Criterios de Aceptación:**
  1. El usuario debe poder asociar una factura o comprobante de gasto a una etapa específica del presupuesto original.
  2. El sistema debe mostrar una barra de progreso visual (verde/rojo) que indique el porcentaje del presupuesto consumido.
  3. Si el gasto real supera el proyectado en una etapa en más de un 10%, el sistema debe emitir una alerta visual.

**Historia de Usuario 3: Generación de informes**

- **Título:** Exportación de informe de cierre de obra.
- **Descripción:** _COMO_ gerente de la constructora, _QUIERO_ generar un informe final en formato PDF al terminar el galpón _PARA_ entregárselo al cliente y archivar el rendimiento económico del proyecto.
- **Criterios de Aceptación:**
  1. El informe debe incluir un resumen con: Presupuesto inicial, Gasto real total y Diferencia (ahorro o sobrecosto).
  2. Se debe poder descargar con un solo clic desde el panel principal del proyecto.
  3. El PDF debe incluir automáticamente el logo de la empresa constructora y la fecha de emisión.
