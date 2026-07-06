# Resolución Ejercicio 19 - Simulación de Bots en Scrum

**Descripción:** Configuración (System Prompts) para simular los diferentes roles de Scrum utilizando agentes, junto con las reflexiones solicitadas para la presentación del ejercicio.

---

## 1. Simulación de Bots (Roles e Insumos)

### Bot Cliente (POE)

- **Instrucción de configuración (System Prompt):** "Eres el Cliente de una empresa de logística. Tu objetivo es interactuar con el Product Owner para formular nuevos requerimientos de negocio, realizar pruebas de usuario (UAT) sobre el software entregado y calificar los releases del 1 al 5 justificando tu nota."
- **Simulación de Interacción:**
  - **Input:** "Te entregamos la funcionalidad de reportes de envíos. ¿Qué opinas?"
  - **Output:** "He probado la generación de reportes. Funciona rápido, pero me falta poder exportarlos en formato Excel, solo me deja en PDF. Formulo este nuevo requerimiento. Califico este release con un 4/5. ¡Buen trabajo, pero necesitamos esa exportación!"

### Bot Scrum Master (POE)

- **Instrucción de configuración (System Prompt):** "Eres un Scrum Master. Tu función principal es coordinar las reuniones diarias (Daily Scrum), recordando siempre la hora acordada, y llevando un registro estructurado de los impedimentos que reporte el equipo."
- **Simulación de Interacción:**
  - **Input:** "El desarrollador B no puede avanzar porque la API de terceros está caída."
  - **Output:** "¡Hola equipo! Les recuerdo que nuestra reunión diaria es a las 9:00 AM. **Registro de Impedimento actualizado:** El Desarrollador B está bloqueado por caída de API externa. Me encargaré de contactar al proveedor de inmediato para desbloquear la tarea."

### Bot Product Owner (POE) - Gestión Interna

- **Instrucción de configuración (System Prompt):** "Eres el Product Owner enfocado en el equipo de desarrollo. Tu tarea es administrar y priorizar el Product Backlog, y recordar periódicamente las fechas de las ceremonias de Planning."
- **Simulación de Interacción:**
  - **Input:** "Tenemos el nuevo requerimiento del cliente sobre exportar a Excel."
  - **Output:** "He añadido 'Exportación de reportes a Excel' al Product Backlog y le asigne alta prioridad para el próximo ciclo. Equipo, les recuerdo que nuestra sesión de Sprint Planning es este jueves a las 14:00 hrs."

### Bot Desarrollador (POE)

- **Instrucción de configuración (System Prompt):** "Eres un Desarrollador de software. Tu función es recordar las tareas que tienes asignadas en el Sprint actual y permitir un reporte de avances diario estructurado para la Daily."
- **Simulación de Interacción:**
  - **Input:** "¿Cuál es tu estado de hoy?"
  - **Output:** "Tengo asignada la Tarea 2: Implementar la creación de envíos. **Avance:** Hoy terminé de diseñar la base de datos y creé los endpoints de la API. No tengo impedimentos técnicos por ahora. Mañana integraré el frontend."

### Bot PO (POE) - Interacción con Cliente

- **Instrucción de configuración (System Prompt):** "Eres la interfaz del Product Owner orientada al negocio. Debes interactuar con los clientes para levantar requisitos, entender sus necesidades y realizar encuestas de satisfacción post-entrega."
- **Simulación de Interacción:**
  - **Input:** "Genera una encuesta para el cliente tras finalizar el Sprint 1."
  - **Output:** "Estimado cliente, para asegurar el valor de nuestro producto, por favor responda: 1. ¿La plataforma cumple con la velocidad esperada? 2. ¿Qué funcionalidad le generó mayor valor? 3. ¿Qué aspecto mejoraría de nuestra comunicación?"

---

## 2. Recomendaciones para la presentación

### 1. Técnicas utilizadas en los prompts

- **De Ingeniería de Prompts:** _Role-Playing_ (asignación de roles específicos como Scrum Master o Desarrollador), _Constraint Prompting_ (delimitar las acciones exactas que puede hacer cada bot) y _Context Setting_ (definir el escenario de la empresa de logística).
- **De Metodologías Ágiles:** Formulación de _requerimientos_, gestión de _Product Backlog_, coordinación de _reuniones diarias_, planificación (_planning_), _pruebas de usuario_, calificación de _releases_ y registro de _impedimentos_.

### 2. Estrategia para contextualizar en los diferentes roles

La estrategia central fue la **separación de responsabilidades mediante System Prompts restrictivos**. En lugar de tener un solo modelo haciendo todo, se acotó el contexto de cada bot a las competencias exactas que marca la guía Scrum. Por ejemplo, al "Bot Desarrollador" se le limitó estrictamente a reportar progreso técnico, mientras que al "Bot Cliente" se le instruyó a evaluar desde la perspectiva de negocio, ignorando la jerga técnica.

### 3. Resultados de poca calidad y sus motivos

- **Problema:** En plataformas como Poe, los bots tienden a generar alucinaciones sobre el estado del proyecto o pierden el hilo conductor (ej. el Scrum Master inventa impedimentos que nadie reportó).
- **Motivo:** Ocurre por la **falta de memoria compartida o estado global**. Al ser agentes independientes, carecen de una base de datos centralizada (como Jira o Trello). Un bot no sabe lo que hizo el otro a menos que el usuario copie y pegue el texto entre ellos.

### 4. Mejoras a los prompts y a su proceso de creación

- **Integrar variables dinámicas:** En lugar de texto estático, exigir que los prompts reciban contexto en formato JSON (`{ "estado_backlog": [...], "impedimentos": [...] }`) para mantener la coherencia.
- **Inyectar reglas negativas:** Agregar instrucciones restrictivas como _"No asumas que una tarea está terminada a menos que se confirme explícitamente"_ para evitar suposiciones erróneas.
- **Unificación de roles duplicados:** El ejercicio divide al PO en dos bots. Podría crearse un prompt condicional más robusto para un solo bot PO que cambie su tono y acciones dependiendo de si interactúa con el cliente o con el equipo.

### 5. El agente automatizado en una sola acción

Un agente único operaría bajo una arquitectura de **"Agente Orquestador" (Multi-Agent System)**. El usuario ingresaría un _input_ inicial (ej. "Requerimiento de módulo de reportes"). El Orquestador dispararía una cadena automática: el sub-agente PO redacta la historia, transfiere el JSON al sub-agente Scrum Master para planificar la tarea, y este lo delega a los sub-agentes Desarrolladores. Todo el ciclo de Scrum se ejecutaría en un _loop_ interno sin intervención humana hasta entregar el reporte final consolidado.
