### **Ejercicio 12: Aplicación de los 7 principios Lean al cursado**

**a) Aplicación de los principios Lean al proceso de estudio:**

**1. Eliminar desperdicios (Eliminate Waste)**

- _Mis ejemplos:_ 1. Dejar de resumir textos completos a mano y usar mapas mentales para ahorrar tiempo. 2. Evitar redes sociales y distracciones usando la técnica Pomodoro (bloques de 25 min). 3. No asistir a grupos de estudio sin una agenda o temas previos definidos.
- _Ejemplo general:_ No imprimir cientos de páginas de apuntes si solo se va a leer un capítulo específico (desperdicio de material y dinero).

**2. Amplificar el aprendizaje (Amplify Learning)**

- _Mis ejemplos:_ 1. Realizar exámenes de prueba y trabajos prácticos en lugar de solo leer teoría pasivamente. 2. Consultar dudas con los profesores el mismo día que surgen, sin acumularlas. 3. Explicar los temas complejos en voz alta como si estuviera dando una clase.
- _Ejemplo general:_ Armar repositorios compartidos (ej. Google Drive o GitHub) donde los alumnos suban resoluciones y debatan distintos enfoques.

**3. Decidir lo más tarde posible (Decide as Late as Possible)**

- _Mis ejemplos:_ 1. No elegir el tema del Trabajo Final hasta haber cursado las materias troncales y tener un panorama claro. 2. Esperar a la primera clase para comprar libros o licencias, confirmando si realmente son obligatorios. 3. Mantener opciones de materias electivas abiertas hasta ver los horarios definitivos del cuatrimestre.
- _Ejemplo general:_ No especializarse (ej. elegir ser dev frontend o backend) en el primer año de la carrera; explorar todo primero.

**4. Entregar lo más rápido posible (Deliver as Fast as Possible)**

- _Mis ejemplos:_ 1. Entregar borradores de los TPs a los profesores con anticipación para recibir _feedback_ temprano. 2. Rendir los exámenes finales en los primeros llamados disponibles para no olvidar los temas. 3. Estudiar un tema por día en ciclos cortos en lugar de hacer maratones antes del parcial.
- _Ejemplo general:_ Dividir un TP anual en entregas quincenales para corregir el rumbo rápidamente si hay errores.

**5. Empoderar al equipo (Empower the Team)**

- _Mis ejemplos:_ 1. En los TPs grupales, confiar en la división de tareas y no microgestionar a mis compañeros. 2. Establecer fechas límite internas de mutuo acuerdo para no estresarnos a fin de mes. 3. Rotar el rol de "líder" o coordinador en cada nuevo trabajo práctico.
- _Ejemplo general:_ Fomentar grupos de WhatsApp/Discord donde los estudiantes se auto-organicen para pasarse apuntes sin depender del centro de estudiantes.

**6. Construir con integridad (Build Integrity In)**

- _Mis ejemplos:_ 1. Hacer apuntes prolijos y con referencias desde el día 1, para no tener que reescribirlos en época de finales. 2. Usar control de versiones (Git) para los TPs de programación y evitar perder código. 3. Validar siempre que los temas que estudio coinciden con el programa oficial de la materia.
- _Ejemplo general:_ Citar correctamente las fuentes en los ensayos académicos desde el borrador para evitar plagio accidental.

**7. Optimizar el todo (See the Whole)**

- _Mis ejemplos:_ 1. Balancear las horas de estudio entre todas las materias para no promocionar una y reprobar otra por falta de tiempo. 2. Planificar el calendario del semestre completo (parciales, entregas) en un tablero visual (Trello/Notion). 3. Alinear el esfuerzo académico con el descanso y la vida personal para evitar el _burnout_.
- _Ejemplo general:_ Entender la carrera como un proceso integral de formación profesional y no como una simple acumulación de exámenes aprobados.

**b) Tabla de relación de principios Lean (Generada por LLM)**

| Principio Lean                   | Se relaciona fuertemente con... | Razón de la sinergia en el estudio                                                                          |
| :------------------------------- | :------------------------------ | :---------------------------------------------------------------------------------------------------------- |
| **Eliminar Desperdicios**        | Entregar Rápido                 | Al quitar tareas inútiles (ej. copiar textual), se llega más rápido a la meta de aprender y entregar TPs.   |
| **Amplificar el Aprendizaje**    | Construir con Integridad        | Obtener _feedback_ constante asegura que los apuntes y conocimientos adquiridos sean sólidos desde la base. |
| **Decidir lo más tarde posible** | Optimizar el Todo               | Retrasar decisiones irreversibles permite ver el panorama completo (el "todo") antes de comprometerse.      |
| **Empoderar al Equipo**          | Amplificar el Aprendizaje       | Un grupo de estudio autónomo y motivado comparte conocimientos, multiplicando el aprendizaje individual.    |

---

### **Ejercicio 12.2: Aplicación de la Metodología Lean con Odoo Project (LeanDev)**

_(Este documento sirve como el "Documento resumen" entregable, reflejando las configuraciones teóricas a implementar en la plataforma Odoo)._

**Parte 1: Diagnóstico Inicial del Proceso (5 Desperdicios detectados)**

1. **Espera:** Tareas atascadas en la etapa de Testing debido a la falta de capacidad (cuello de botella).
2. **Sobreproducción:** Desarrollo de funcionalidades (features) que el cliente no solicitó o no utiliza.
3. **Retrabajo (Defectos):** Recepción de bugs post-producción y funcionalidades que no cumplen los requisitos del cliente, requiriendo reprogramación.
4. **Talento no utilizado:** Programadores junior con tiempos muertos (ociosos) mientras los senior están sobrecargados.
5. **Procesamiento inapropiado:** Falta de pruebas automatizadas y validación temprana, obligando a hacer todo el testeo manual al final.

**Parte 2: Propuesta de Valor y Flujo en Odoo Kanban**

- **Definición de Etapas (Flujo de Valor):**
  1. Backlog (Pila de tareas)
  2. Revisión de Requisitos (Análisis)
  3. Desarrollo (To Do / In Progress)
  4. Code Review (Revisión de pares)
  5. Testing
  6. Listo / Done
- **WIP Limits (Trabajo en curso):** Se limitará la columna de "Testing" a un máximo de 3 tareas simultáneas y "Desarrollo" a 5 tareas, para obligar al equipo a cerrar ciclos antes de empezar nuevos.

**Parte 3 y 4: Mejora Continua (Ciclo PDCA sobre el Cuello de Botella)**

- **Plan (Planificar):** Se detectó que "Testing" es el cuello de botella. Se planifica limitar la entrada de nuevas tareas si Testing está saturado.
- **Do (Hacer):** En Odoo, se aplica el límite WIP en la columna Testing. Se etiqueta a los devs para que asistan en QA si hay bloqueo.
- **Check (Verificar):** En las Daily meetings se revisará si el flujo de tarjetas hacia "Listo" aumentó tras la medida.
- **Act (Actuar):** Estandarizar la política "No se programan nuevas features si Testing está en su límite WIP".

---

**Resolución de Casos de Uso (Configuración en Odoo)**

- **Caso 1: Retrabajo constante en entregas**
  - _Solución Odoo:_ Se agregó la columna **"Revisión de Requisitos"** antes de "Desarrollo". Toda tarea nueva ingresa allí y se le asigna un límite WIP de 2. Se creó la tarea "Detectar origen del retrabajo" etiquetada como `Mejora de Proceso`. El desarrollo no inicia hasta que el cliente valide el prototipo/requisito en un ticket.
- **Caso 2: Bloqueo en testing por sobrecarga**
  - _Solución Odoo:_ Se configuró visualmente la columna **"Testing" con un WIP de 3**. Se redactó una nota interna en el proyecto de Odoo indicando la política: "Si Testing llega a 3, los desarrolladores deben pausar la codificación de nuevas tareas y ayudar a probar y destrabar el QA".
- **Caso 3: Bugs recurrentes post-producción**
  - _Solución Odoo:_ Se creó la etapa **"Revisión de pares (Code Review)"** obligatoria antes de Testing. Se cargaron tareas plantilla llamadas "Tests automatizados básicos" con la etiqueta `Prevención de Errores` asignadas como subtareas en Odoo antes de poder mover la tarjeta a "Listo".
- **Caso 4: Features no utilizadas por el cliente**
  - _Solución Odoo:_ Se detectaron las historias de usuario sobredimensionadas. Se fragmentaron en tareas más pequeñas (entregas incrementales). Se automatizó en Odoo que, al pasar a la etapa de Testing, se dispare una subtarea obligatoria llamada "Agendar Demo con cliente" antes del pase a Producción.
- **Caso 5: Saturación del equipo senior**
  - _Solución Odoo:_ Se usaron los filtros de Odoo por "Asignado a" para balancear la carga visual. Se crearon tareas recurrentes etiquetadas como `Mentoría` asignando a un Senior y a un Junior simultáneamente (Pair Programming), permitiendo capacitar al Junior y delegarle tareas operativas más rápido en el futuro.
