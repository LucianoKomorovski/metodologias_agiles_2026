### **Ejercicio 13: Cuestionario sobre Extreme Programming (XP)**

**1. ¿Qué es Extreme Programming (XP) y cuál es su objetivo principal dentro de las metodologías ágiles?**
Extreme Programming (XP) es un marco de desarrollo ágil de software que se centra fuertemente en la excelencia técnica y en la satisfacción del cliente. Su objetivo principal es mejorar la calidad del software y la capacidad de respuesta ante los cambios en los requisitos del cliente, promoviendo entregas frecuentes en ciclos de desarrollo cortos. También busca mejorar la calidad de vida del equipo de desarrollo, evitando el exceso de horas extra y el desgaste.

**2. ¿Cuáles son los cinco valores principales de XP? Explicá brevemente cada uno.**

- **Comunicación:** Fomentar el diálogo constante (cara a cara preferentemente) entre desarrolladores, clientes y gerentes para evitar malentendidos.
- **Simplicidad:** Hacer "lo más simple que pueda funcionar". Desarrollar solo lo que se necesita hoy, sin sobre-diseñar para el futuro.
- **Feedback (Retroalimentación):** Obtener respuestas rápidas sobre el software a través de pruebas automatizadas continuas y entregas frecuentes al cliente.
- **Coraje (Valentía):** Tener la disposición para decir la verdad sobre el progreso, refactorizar código cuando sea necesario y descartar trabajo que no sirve.
- **Respeto:** Valorar a cada miembro del equipo, confiar en su trabajo y no realizar cambios que rompan la compilación o las pruebas de los demás.

**3. ¿Por qué XP considera que las pruebas son un elemento fundamental del desarrollo de software?**
Porque las pruebas automatizadas proporcionan una red de seguridad. En XP, el código está en constante cambio y refactorización. Las pruebas garantizan que los cambios introducidos hoy no rompan las funcionalidades que ya funcionaban ayer. Sin pruebas, el equipo tendría miedo de modificar el código, lo que estancaría el proyecto.

**4. ¿Qué es Test Driven Development (TDD) y cómo se relaciona con XP?**
Test Driven Development (Desarrollo Guiado por Pruebas) es una práctica central en XP. Consiste en escribir la prueba automatizada _antes_ de escribir el código de producción. El ciclo es: escribir un test que falla, escribir el código mínimo para que pase, y luego refactorizar para limpiarlo. Se relaciona con XP porque garantiza el valor de "Feedback" constante y asegura que el 100% del código tenga cobertura de pruebas.

**5. ¿En qué consiste la práctica de Pair Programming? Mencioná dos ventajas y una posible dificultad.**
Consiste en que dos programadores trabajen juntos en una misma computadora. Uno escribe el código (Driver) y el otro revisa, piensa estratégicamente y busca posibles errores (Navigator).

- **Ventajas:** Produce código de mucha mayor calidad (con menos bugs) y facilita la transferencia de conocimiento entre miembros del equipo (ej. un Senior con un Junior).
- **Dificultad:** Puede resultar agotador socialmente o generar fricciones si hay choque de personalidades o egos entre los programadores.

**6. ¿Qué son las historias de usuario en XP y por qué se prefieren frente a una especificación extensa de requisitos?**
Las historias de usuario son descripciones breves de una funcionalidad escritas desde la perspectiva del cliente o usuario final (ej. "Como cliente, quiero ver mi historial para repetir compras").
Se prefieren a las especificaciones extensas porque los documentos largos suelen quedar obsoletos rápido y limitan el diálogo. Las historias de usuario, en cambio, actúan como una "promesa de conversación": fomentan la comunicación directa con el cliente para aclarar los detalles justo antes de empezar a programar.

**7. ¿Qué significa Continuous Integration en XP y qué beneficios aporta al equipo de desarrollo?**
La Integración Continua significa que los desarrolladores integran sus cambios de código en un repositorio central compartido varias veces al día. Cada integración desencadena una compilación y la ejecución automática de todas las pruebas.

- **Beneficios:** Evita el temido "infierno de la integración" (donde unir el trabajo de varias semanas de distintos devs genera caos), detecta errores de compatibilidad casi al instante y asegura que siempre haya una versión del software lista y funcionando.

**8. ¿Cómo se aplica el concepto de Weekly Cycle en un proyecto desarrollado con XP?**
El ciclo semanal (Weekly Cycle) es el ritmo de planificación de XP. Al principio de cada semana, el equipo y el cliente se reúnen. Se revisa el progreso de la semana anterior y el cliente elige qué historias de usuario aportan más valor para ser desarrolladas en esta nueva semana. Al finalizar el viernes, el equipo debe tener un software funcionando (con esas historias implementadas) listo para ser evaluado.

**9. En XP se plantea que se fija el tiempo, el costo y la calidad, y se negocia el alcance. ¿Qué significa esta idea? Explicalo con un ejemplo.**
En la gestión tradicional, si hay un retraso, se suele patear la fecha de entrega, pedir más presupuesto o bajar la calidad del código. XP da vuelta esto: la fecha límite, el presupuesto y la excelencia técnica son inamovibles. Si el equipo no llega, lo único que se recorta es el _alcance_ (la cantidad de funcionalidades).

- **Ejemplo:** Imaginate que estamos haciendo un sitio web para el Hot Sale y la fecha de lanzamiento (tiempo) no se puede cambiar. Si el equipo se retrasa, no bajamos la calidad (para que no se caiga la página) ni contratamos a 10 devs más a última hora (costo). Lo que hacemos es negociar el alcance con el cliente: postergamos la funcionalidad de "Recomendaciones personalizadas" para el mes siguiente, pero aseguramos que el carrito de compras y el pago funcionen perfecto para la fecha clave.

**10. Elegí tres prácticas de XP y explicá cómo podrían aplicarse en un proyecto real de desarrollo de software.**
_Proyecto elegido: Desarrollo de una aplicación bancaria para transferencias._

- **TDD (Desarrollo Guiado por Pruebas):** Antes de programar la lógica de la transferencia, el desarrollador escribe un test que verifica que "el saldo de la cuenta origen descuente $1000 y el destino sume $1000". Al programarlo así, el banco se asegura de que no existan errores matemáticos fatales al mover dinero.
- **Continuous Integration (Integración Continua):** Como hay varios equipos tocando la app (uno hace login, otro tarjetas, otro transferencias), cada dev sube su código a GitHub 3 veces por día. Un servidor (como Jenkins o GitHub Actions) corre todos los tests y avisa al instante si el equipo de "tarjetas" rompió por error el módulo de "login".
- **Cliente In Situ:** El banco asigna a un Analista Funcional experto en finanzas para que trabaje en la misma oficina (o canal de Slack/Discord) que los programadores. Si el dev tiene una duda sobre cómo aplicar un impuesto a una transferencia, el analista se la responde en el momento, sin tener que esperar 3 días por un mail.
