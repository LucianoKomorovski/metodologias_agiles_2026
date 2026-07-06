### **Ejercicio 17: Integración de Metodologías Ágiles**

**Contexto del Caso:** Transición de una empresa de desarrollo de software desde un modelo tradicional (cascada) hacia metodologías ágiles, enfrentando el escepticismo del equipo.

---

#### **1. Identificación de los problemas**

El escepticismo del equipo y la fricción en la transición se deben principalmente a los siguientes factores clásicos del cambio de paradigma:

- **Miedo a la falta de estructura:** En cascada, el equipo está acostumbrado a tener requerimientos cerrados y documentación exhaustiva antes de escribir una línea de código. Ágil promueve la adaptación constante, lo que puede generar incertidumbre.
- **Silos de conocimiento vs. Equipos multidisciplinarios:** En metodologías tradicionales, los roles están muy divididos (analista, desarrollador, tester). En Ágil, se espera un equipo colaborativo (cross-functional), lo que saca a los miembros de su zona de confort.
- **Microgestión vs. Autoorganización:** Los equipos de cascada suelen esperar órdenes de un Project Manager. Ágil exige que el equipo se autoorganice y tome decisiones, lo cual requiere un cambio de mentalidad (mindset).
- **Falta de capacitación:** El rechazo suele nacer del desconocimiento. Si se exige trabajar en "Sprints" sin explicar el _por qué_ y el _cómo_, el equipo lo verá como una carga burocrática más.

#### **2. Propuesta de solución**

Para mitigar el rechazo, no se debe imponer un marco ágil puro de la noche a la mañana. La propuesta es una **transición gradual utilizando Scrumban (Scrum + Kanban)**.

- **Por qué Scrumban:** Mantendrá algunas ceremonias estructuradas de Scrum (que darán seguridad al equipo, como las planificaciones y retrospectivas), pero utilizará el tablero visual de Kanban para mapear el flujo de trabajo actual sin alterarlo bruscamente.
- Se designará a un **Agile Coach** o Scrum Master experimentado para que guíe al equipo, resuelva dudas y proteja a los desarrolladores de la presión externa durante los primeros meses.

#### **3. Plan de implementación**

El plan se dividirá en 4 fases progresivas para asegurar una adopción orgánica:

- **Fase 1: Capacitación y Alineación (Semanas 1-2)**
  - Realizar talleres introductorios sobre el Manifiesto Ágil, Scrum y Kanban.
  - Definir los nuevos roles (Scrum Master, Product Owner, Developers) asegurando que cada persona entienda sus responsabilidades.
- **Fase 2: Proyecto Piloto (Meses 1-2)**
  - Seleccionar un proyecto de riesgo bajo/medio o un módulo específico para probar la metodología.
  - Implementar un tablero Kanban físico o digital (Jira/Trello/Odoo) para visibilizar el trabajo en curso (WIP).
  - Introducir gradualmente las ceremonias: primero las _Daily Stand-ups_ (15 min) y luego las _Retrospectivas_ quincenales.
- **Fase 3: Ajuste y Refinamiento (Mes 3)**
  - Analizar los resultados del piloto en las retrospectivas.
  - Ajustar los límites de Trabajo en Curso (WIP limits) y mejorar la redacción de las Historias de Usuario.
  - Comenzar a implementar prácticas de XP (Extreme Programming) como Integración Continua o Test Automatizados para mejorar la calidad técnica.
- **Fase 4: Escalado al resto de la empresa (Mes 4 en adelante)**
  - Utilizar a los miembros del proyecto piloto como "embajadores ágiles" para evangelizar y ayudar a otros equipos a hacer la transición.

#### **4. Métricas de éxito**

Para evaluar objetivamente si la adopción de metodologías ágiles está funcionando, se medirán los siguientes KPIs:

1. **Lead Time y Cycle Time:** Medir el tiempo desde que el cliente hace una solicitud hasta que se entrega (Lead), y el tiempo que el equipo pasa activamente trabajando en ella (Cycle). Se espera que estos tiempos se reduzcan.
2. **Velocidad del Equipo (Team Velocity):** Cantidad de Puntos de Historia (Story Points) completados por Sprint. Debería estabilizarse y volverse predecible luego de los primeros 3 Sprints.
3. **Tasa de Defectos en Producción (Escapes):** Cantidad de bugs reportados por los usuarios post-lanzamiento. Si las prácticas ágiles (como TDD o Code Review) funcionan, esta métrica debe disminuir drásticamente.
4. **Satisfacción del Equipo (eNPS - Employee Net Promoter Score):** Realizar encuestas anónimas en las retrospectivas para medir la moral del equipo. Un equipo autoorganizado y sin microgestión debería mostrar una mayor satisfacción laboral en comparación a su época trabajando en cascada.
