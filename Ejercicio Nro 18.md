# Resolución Ejercicio 18 - Scrum con IA

[cite_start]**Descripción:** Simulación de las diferentes etapas y actividades de Scrum en un proyecto de desarrollo de una aplicación web para una logística, utilizando prompts encadenados[cite: 3, 4, 6].

---

## [cite_start]1. Prompt 1: Definición del Product Backlog [cite: 8]

**Prompt desarrollado:**

- **Contexto:** Actúa como un Product Owner experto en metodologías ágiles.
- **Instrucción:** Analiza los requerimientos iniciales proporcionados por el cliente para una aplicación de logística y transfórmalos en un Product Backlog inicial. Escribe las historias de usuario con un enfoque de alta prioridad.
- **Input:** Requerimientos iniciales:
  - Registro y autenticación de usuarios.
  - Creación y seguimiento de envíos.
  - Generación de reportes de estado de envíos.
  - Integración con sistemas de terceros para rastreo de envíos.
- **Output:** Entrégame el resultado en una lista numerada con historias de usuario siguiendo la estructura: "Como [rol], puedo [acción]".

**Resultado de la aplicación (Salida):**
[cite_start]Product Backlog inicial con las siguientes historias de usuario prioritarias[cite: 34]:

1. [cite_start]Como usuario, puedo registrarme e iniciar sesión en la aplicación[cite: 35].
2. [cite_start]Como usuario, puedo crear un nuevo envío y seguir su estado[cite: 36].
3. [cite_start]Como usuario, puedo generar reportes de estado de mis envíos[cite: 37].

**Técnicas utilizadas:** \* _Role Prompting_ (Actuar como Product Owner).

- _Formatting directive_ (Solicitar lista numerada y estructura específica).
- _Zero-Shot Prompting_ (Se le pide la tarea directa sin ejemplos previos).

---

## [cite_start]2. Prompt 2: Planificación del Sprint [cite: 38]

**Prompt desarrollado:**

- **Contexto:** Actúa como un Scrum Master facilitando una reunión de Sprint Planning.
- **Instrucción:** Toma las historias de usuario del Product Backlog, divídelas en tareas de desarrollo técnico y asigna cada tarea a un miembro del equipo de desarrollo (Desarrollador A, B, C y D).
- **Input:** [Salida del Prompt 1]
  1. Como usuario, puedo registrarme e iniciar sesión en la aplicación.
  2. Como usuario, puedo crear un nuevo envío y seguir su estado.
  3. Como usuario, puedo generar reportes de estado de mis envíos.
     (Y la integración implícita con sistemas de terceros).
- **Output:** Entrégame un Plan del Sprint utilizando viñetas (bullet points) que especifique la tarea a realizar y el responsable entre paréntesis.

**Resultado de la aplicación (Salida):**
[cite_start]Plan del Sprint con las siguientes tareas y responsables[cite: 40]:

- Tarea 1: Desarrollar la funcionalidad de registro e inicio de sesión. (Desarrollador A) [cite_start][cite: 41]
- Tarea 2: Implementar la funcionalidad de creación y seguimiento de envíos. (Desarrollador B) [cite_start][cite: 42]
- Tarea 3: Diseñar e implementar la generación de reportes de estado de envíos. (Desarrollador C) [cite_start][cite: 43]
- Tarea 4: Integrar la aplicación con los sistemas de terceros para rastreo de envíos. (Desarrollador D) [cite_start][cite: 44]

**Técnicas utilizadas:**

- _Context Chaining_ (Uso de la salida anterior como entrada).
- _Role Prompting_ (Actuar como Scrum Master).
- _Constraint Prompting_ (Limitar la asignación explícitamente a los desarrolladores A, B, C y D).

---

## [cite_start]3. Prompt 3: Ejecución del Sprint [cite: 45]

**Prompt desarrollado:**

- **Contexto:** Actúa como un Equipo de Desarrollo de software al final de su iteración.
- **Instrucción:** Simula la ejecución de las tareas planificadas en el Sprint y documenta las funcionalidades que se han completado con éxito.
- **Input:** [Salida del Prompt 2]
  Plan del Sprint (Tareas 1 a 4 asignadas a Desarrolladores A, B, C y D).
- **Output:** Entrégame una lista en viñetas detallando el "Incremento de software funcional" logrado, indicando únicamente las funcionalidades implementadas en el sistema.

**Resultado de la aplicación (Salida):**
[cite_start]Incremento de software funcional con las siguientes funcionalidades implementadas[cite: 47]:

- [cite_start]Registro e inicio de sesión de usuarios[cite: 48].
- [cite_start]Creación y seguimiento de envíos[cite: 49].
- [cite_start]Generación de reportes de estado de envíos[cite: 50].
- [cite_start]Integración con sistemas de terceros para rastreo de envíos[cite: 51].

**Técnicas utilizadas:**

- _Scenario Simulation_ (Simular la ejecución del trabajo y el paso del tiempo).
- _Context Chaining_ (Encadenamiento lógico).

---

## [cite_start]4. Prompt 4: Revisión del Sprint [cite: 52]

**Prompt desarrollado:**

- **Contexto:** Actúa simultáneamente como el Cliente de la logística y el Product Owner en una Sprint Review.
- **Instrucción:** Evalúa el incremento de software funcional entregado. Redacta la satisfacción del cliente agregando una sugerencia de nueva funcionalidad (notificaciones) y extrae dos lecciones aprendidas técnicas o de proceso para el equipo.
- **Input:** [Salida del Prompt 3]
  Incremento de software funcional (Registro, Creación/seguimiento, Reportes, Integración).
- **Output:** Entrégame el resultado dividido en dos categorías exactas: "Retroalimentación del cliente" y "Lecciones aprendidas", separadas por viñetas.

**Resultado de la aplicación (Salida):**

- [cite_start]Retroalimentación del cliente: El cliente está satisfecho con las funcionalidades implementadas y sugiere agregar la opción de enviar notificaciones a los clientes sobre el estado de sus envíos[cite: 56, 57].
- [cite_start]Lecciones aprendidas: Mejorar la comunicación con el equipo de desarrollo para tener una mejor comprensión de los requerimientos del cliente[cite: 58, 59]. [cite_start]Implementar pruebas más exhaustivas antes de la entrega[cite: 59].

**Técnicas utilizadas:**

- _Multi-Role Playing_ (Tomar el papel del cliente y del dueño del producto para generar el feedback).
- _Guided Output Prompting_ (Forzar la inclusión de un elemento específico, en este caso las notificaciones y problemas de comunicación/pruebas).

---

## [cite_start]5. Prompt 5: Retrospectiva del Sprint [cite: 60]

**Prompt desarrollado:**

- **Contexto:** Actúa como un Agile Coach facilitando una Sprint Retrospective.
- **Instrucción:** Analiza la retroalimentación del cliente y las lecciones aprendidas del Sprint pasado. A partir de esa información, define un plan de acción y mejora continua para el siguiente ciclo.
- **Input:** [Salida del Prompt 4]
  Retroalimentación (Satisfacción y sugerencia de notificaciones) y Lecciones aprendidas (Mejorar comunicación y pruebas).
- **Output:** Entrégame un "Plan de mejora para el siguiente Sprint" redactado en 3 viñetas concretas y accionables.

**Resultado de la aplicación (Salida):**
[cite_start]Plan de mejora para el siguiente Sprint[cite: 62]:

- [cite_start]Mejorar la coordinación entre los miembros del equipo de desarrollo[cite: 63].
- [cite_start]Implementar un proceso más eficiente para la estimación y asignación de tareas[cite: 64].
- [cite_start]Incorporar la funcionalidad de envío de notificaciones a los clientes sobre el estado de sus envíos en el próximo Sprint[cite: 65].

**Técnicas utilizadas:**

- _Action-Driven Prompting_ (Enfocar el modelo en generar soluciones a partir de problemas previos).
- _Context Chaining_ (Cierre del ciclo usando los datos de la Review).
