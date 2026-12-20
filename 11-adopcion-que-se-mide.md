---
titulo: "La fábrica de adopción: el embudo, el presupuesto de cambio y la deuda de adopción"
curso: "Gestión por resultados con IA"
posicion: "Capítulo 11 de 16"
url: https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La fábrica de adopción: el embudo, el presupuesto de cambio y la deuda de adopción

*El lunes 2 de agosto de 2027, el asistente de cotizaciones queda abierto para cuatro compradores de Alimentos Ejemplo. Sebastián Prieto y Julieta Olmedo se preguntan cuándo podrán decir que «se adoptó». Este capítulo responde con medidas y no con accesos: cómo se expande por etapas, cuándo se detiene la expansión, cuántos cambios aguanta un equipo, qué es el embudo de adopción, cómo se propaga con embajadores y por qué los casos reales del proceso dicen más que las cuentas con acceso. Harás tres laboratorios y una práctica con Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html.

El **lunes 2 de agosto de 2027**, día 33 del piloto, **Sebastián Prieto**, gerente de compras de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), recibe un aviso corto: el asistente de cotizaciones ya está activo para cuatro de sus veinte compradores. La integración con el **ERP** (*Enterprise Resource Planning*, el sistema donde se gestionan compras, inventario y contabilidad) funciona, los permisos están puestos, la capacitación se dio la semana anterior. **Julieta Olmedo**, la gerenta de personas, está sentada a su lado. «¿Ya está adoptado?», pregunta Sebastián. Julieta contesta con otra pregunta: «¿Adoptado según quién y medido cómo?».

Esa pregunta es el capítulo. En el [capítulo 10](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html) se decidió qué construir y en el [capítulo 4](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html) se fijó el contrato OUT-COM-001. Aquí vamos del software que existe al trabajo que cambia. Todos los datos son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar, y la historia (junio a octubre de 2027) es ficción. Los nombres de las fábricas, como el de la de adopción, son convenciones de un modelo propuesto (el [capítulo 3](https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html) lo explica), no normas universales.

## Los componentes: instalar no es cocinar con la cocina nueva

Un restaurante compra una cocina industrial moderna. El lunes la instalan, el martes la inauguran con un brindis y el miércoles los cocineros siguen usando la vieja, porque conocen sus fuegos, porque la nueva todavía tiene el horno mal calibrado y porque nadie les dijo qué plato dejaba de hacerse en la vieja. Al final del mes, el dueño tiene una cocina «implantada» y un restaurante que cocina igual que antes. Lo que le importa no es cuántas veces se encendió el horno nuevo: es **qué parte de los platos del menú salió de él, bien hechos**.

Con la **IA** (inteligencia artificial, *AI*, *Artificial Intelligence*) pasa igual y a mayor velocidad. En el capítulo 1 vimos que producir una capacidad es cada vez más barato y absorberla no. La **fábrica de adopción** (*Adoption Factory*) existe para cerrar esa distancia: toma una **capacidad** (*capability*), algo que la empresa ya puede hacer (por ejemplo, comparar cotizaciones con ayuda de un asistente), y la convierte en una mejora que está **dentro del proceso**. Su propósito, su resultado exigido y su señal de aceptación, en la forma del modelo:

- **Propósito:** que la capacidad se incorpore al trabajo real.
- **Resultado exigido:** una mejora integrada al proceso, no un curso dictado ni un acceso concedido.
- **Señal de aceptación:** uso correcto, penetración suficiente y calidad dentro de los límites, medidos sobre casos reales.

La adopción es un tema antiguo. Everett Rogers, en *Diffusion of Innovations* (1962), mostró que una novedad no se «difunde» de golpe: se propaga con el tiempo por un sistema social, y cada persona la toma o la deja a su ritmo ([resumen de la teoría](https://en.wikipedia.org/wiki/Diffusion_of_innovations)). Lo que agrega la IA es que la novedad llega en semanas, no en años, y llega muchas a la vez. Los pasos prácticos para adoptar la IA (priorizar, hacer el caso de negocio, cuidar a las personas, escalar los pilotos) son el tema de otro curso: [«IA en la empresa»](https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html). Este capítulo es dueño de otra cosa: **cómo se gestiona y se mide la adopción como un resultado**.

Para lograrlo, la fábrica de adopción se apoya en piezas que casi siempre ya existen en alguna forma. El modelo propone doce responsabilidades; aquí vemos las seis que se necesitan para empezar, cada una con su pregunta y con su herramienta.

*Diagrama: **Los seis componentes de la fábrica de adopción.** Seis cajas en dos filas con la pregunta que contesta cada una y, debajo, el ejemplo de compras. Primera fila: inteligencia de procesos (¿cómo se trabaja de verdad?: las cotizaciones se comparan a mano en una planilla), catálogo de capacidades (¿qué hay disponible?: el asistente de cotizaciones, con su versión y su responsable) e impacto del cambio (¿a quién cambia?: 20 compradores y la auditora interna, por la política de tres cotizaciones). Segunda fila: asistencia dentro del flujo (¿cómo se ayuda en el momento?: una guía en la pantalla de la solicitud), gestión de funciones (¿cómo se habilita por grupos?: cuatro compradores, luego diez) y analítica de adopción (¿qué pasa con el uso?: el embudo y la penetración del flujo). Una flecha lleva el resultado de la analítica de vuelta a la inteligencia de procesos.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html#11-diagrama-1))

Cada componente, con lo que hace en Alimentos Ejemplo:

- **Inteligencia de procesos** (*process intelligence*, entender cómo se trabaja de verdad). Antes de cambiar un flujo hay que verlo como es y no como dice el manual. En compras, el trabajo real es una planilla donde cada comprador pega cotizaciones y calcula a mano. Las técnicas se llaman **minería de procesos** (*process mining*): reconstruyen el flujo a partir de los registros de los sistemas ([explicación](https://en.wikipedia.org/wiki/Process_mining)). Con una planilla no hay registros, y por eso el descubrimiento del capítulo 10 fue con entrevistas y con una muestra de solicitudes.
- **Catálogo de capacidades** (*capability registry*). Una lista de lo que la empresa puede usar: el asistente, sus versiones, quién responde por él, para qué proceso sirve y en qué estado está. Evita que los once pilotos de IA que ya había en la empresa sean once cosas que nadie encuentra. Un catálogo de software como Backstage cumple ese papel en muchas empresas de tecnología ([sitio](https://backstage.io)); en una empresa como Alimentos Ejemplo puede empezar en una hoja de cálculo compartida.
- **Impacto del cambio** (*change impact*). Qué roles, procesos y controles toca una capacidad. El asistente cambia el trabajo de los compradores, pero también la evidencia que revisa la auditora interna (la política exige tres cotizaciones por encima de US$5.000) y la tarea de Diana Cuevas con el catálogo de unidades. Un análisis de impacto que solo cuenta a los usuarios deja a los demás por sorpresa.
- **Asistencia dentro del flujo** (*in-flow assistance*). La ayuda que aparece donde se trabaja: una guía en la pantalla de la solicitud de compra y no un manual de 40 páginas en una carpeta. Las llamadas plataformas de adopción digital la ofrecen como producto (por ejemplo [Pendo](https://www.pendo.io) o [WalkMe](https://www.walkme.com), a diciembre de 2026, solo como ejemplos del mercado); en el piloto de compras, la integración con el ERP trae las guías.
- **Gestión de funciones** (*feature management*). La capacidad de encender y apagar una función por grupos, sin reinstalar nada. Se la conoce como **activación gradual** (*feature flags*, *progressive rollout*). Martin Fowler la describe como «interruptores de funciones» en una nota muy citada ([Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)); hay estándares abiertos como [OpenFeature](https://openfeature.dev) y productos como [Unleash](https://www.getunleash.io). Es lo que permite el despliegue por etapas de la sección siguiente y, sobre todo, **volver atrás**.
- **Analítica de adopción** (*adoption analytics*). Los datos de uso significativo, de retención, de abandono y de fricción. Herramientas de analítica de producto como [PostHog](https://posthog.com) la hacen en software; en el piloto de compras sale del propio registro de solicitudes del ERP. Lo que importa es qué se mide, y eso ocupa las tres secciones finales.

El modelo agrega otras piezas (gestión del conocimiento, un coach de adopción con IA, seguimiento del valor, retiro de capacidades). La lista completa de herramientas del mercado está en el [capítulo 15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html); no hace falta comprar nada de esto para empezar.

## Despliegue técnico no es adopción: las etapas del 5, 20, 50 y 100 %

Hay dos cosas distintas que se confunden:

- El **despliegue técnico**: el software corre, está integrado, tiene permisos y no se cae.
- La **habilitación de las personas**: saben cuándo usarlo, confían en él, tienen su proceso rediseñado y alguien las acompaña.

La primera se puede lograr en un fin de semana; la segunda lleva semanas y no se compra. El modelo las separa a propósito: un proyecto puede estar «terminado» técnicamente y no haber empezado en adopción.

La expansión se hace **por etapas**. La secuencia clásica del modelo es validación técnica, piloto del 5 %, expansión al 20 %, al 50 % y generalización. Esos porcentajes se ajustan al tamaño del equipo, y en Alimentos Ejemplo se ajustan mucho: el 5 % de 20 compradores es **un** comprador, y con uno solo una falla se confunde con un mal día. Por eso el piloto usa **grupos con nombre**:

| Etapa | Cuándo | Quiénes | Qué se exige antes de pasar a la siguiente |
|---|---|---|---|
| Validación técnica | días 31 y 32 | equipo de tecnología y de compras | integración con el ERP, permisos y reversión probados |
| Grupo 1 | lunes 2 de agosto (día 33) | 4 compradores (20 %) | calidad dentro del límite, uso correcto, soporte que responde |
| Grupo 2 | lunes 16 de agosto (día 47) | 10 compradores (50 %) | las mismas cuatro condiciones, sin incidentes materiales |
| Generalización | prevista el lunes 30 de agosto (día 61) | los 20 compradores | **quedó en pausa** (se decide el 12 de octubre) |

Cada puerta pide cinco evidencias, las del modelo: **calidad** de lo que produce, **uso correcto**, **soporte** que alcanza, **capacidad de reversión** (poder apagarlo) y **ausencia de incidentes materiales**. Una puerta no es una reunión de aprobación: es una lista de comprobaciones que un agente o una persona pueden hacer con datos. La **línea base** (*baseline*) del [capítulo 10](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html) (1,5 horas por solicitud, 400 solicitudes al mes) es la vara contra la que se mide cada etapa.

*Diagrama: **Despliegue por etapas del asistente de cotizaciones.** Una escalera de cuatro peldaños con la fecha y el día del piloto: validación técnica (días 31 y 32), grupo 1 con 4 compradores o 20 % (lunes 2 de agosto, día 33), grupo 2 con 10 compradores o 50 % (lunes 16 de agosto, día 47) y generalización a los 20 (prevista el lunes 30 de agosto, día 61). Entre el segundo y el cuarto peldaño, una barrera roja: el viernes 20 de agosto (día 51) los errores de comparación suben a 6 % contra un límite de 2 %, el estado del resultado pasa a «Desviado» y la ampliación se suspende. Debajo de cada peldaño, la puerta que se revisó antes de entrar.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html#11-diagrama-2))

## Detener la expansión cuando fallan los límites

La regla del modelo es corta: **la expansión se detiene si los límites (*guardrails*) fallan**. Un límite es una condición del contrato de resultados que no se negocia contra la meta: en OUT-COM-001, los errores de comparación del asistente no pueden pasar de 2 %. La idea de fondo es que un resultado que mejora a costa de un límite roto no está mejorando.

En la semana del 16 al 22 de agosto (días 47 a 53), el segundo grupo de compradores entra al asistente y el uso sube. También suben los errores: **6 % (9 de 150 comparaciones)**, contra el límite de 2 %. El viernes 20 de agosto (día 51) el sistema detecta la desviación, el estado del resultado pasa a «Desviado» y la plataforma **suspende la ampliación** según la política que ya existía, sin esperar a que alguien lo pida. Esa semana, la generalización a 20 compradores, prevista para el 30 de agosto, queda en pausa. El análisis de la causa (kilos contra sacos de 25 kg en las harinas, rollos contra metros en el film de empaque), la decisión DEC-COM-002 de Sebastián y la corrección de Diana Cuevas son parte de la excepción del piloto: los [capítulos 6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html) y [16](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html) la cuentan completa. Aquí interesa lo que muestra de la adopción:

- **Subir el uso no es subir la adopción.** La penetración creció esa semana y los errores también. Si la única señal fuera el uso, la semana habría sido la mejor del piloto.
- **Pausar la ampliación no es apagar el asistente.** Los grupos ya habilitados siguen trabajando mientras la causa se corrige; lo que se frena es sumar gente. La activación gradual permite además apagarlo por grupo en minutos si el límite fuera de seguridad o de datos, que tienen su propio protocolo de incidentes.
- **La pausa tiene condiciones para levantarse.** El 12 de octubre, Ricardo Benavides decide DEC-COM-003, «ampliar con condiciones»: errores por debajo de 2 % cuatro semanas seguidas y validación trimestral de Valeria Saavedra. No se levanta por cansancio ni por calendario.

Una advertencia del modelo conviene guardarla: el presupuesto de cambio de la próxima sección **no se usa para retrasar correcciones críticas**. Corregir lo que está roto no cuenta como «un cambio más».

## El presupuesto de cambio y la saturación de cada equipo

Un equipo tiene una capacidad limitada de absorber cambios a la vez. Cada cambio, aunque sea bueno, exige aprender, ajustar la rutina y soportar un periodo de menos eficiencia. Si llegan muchos a la vez, no se adopta ninguno: se aprende a medias todos. A esa situación la llamamos **saturación del cambio** (*change saturation*), y la herramienta del modelo para evitarla es el **presupuesto de cambio** (*change budget*): un número máximo de cambios simultáneos por equipo, medido en puntos.

Cada cambio pesa según tres cosas: cuánto cambia el trabajo diario, de cuántas otras áreas depende y qué tan grave es un error. Un cambio pequeño y aislado pesa 1; uno que cambia la rutina de todos los días y toca dinero, 3. Los puntos son un acuerdo, no una ciencia: lo que importa es que se escriban y que valgan igual para todos los cambios.

En Alimentos Ejemplo, Sebastián y Julieta acuerdan un presupuesto de **10 puntos por trimestre** para compras. En el tercer trimestre ya hay **6 comprometidos**: el nuevo procedimiento de cobertura cambiaria (3) y un curso de negociación (3). El asistente pesa 3, así que el trimestre queda en **9 de 10**, un 90 %. Entonces llega una petición del área de tecnología: sacar en agosto la nueva versión del portal de proveedores, otros 3 puntos. Con ella el trimestre llegaría a **12 de 10, un 120 %**. Julieta propone pasarla al cuarto trimestre y el comité de dirección la acepta. Nadie dijo que el portal no sirviera: se dijo que ese trimestre los compradores no tenían cabida para otro cambio.

*Diagrama: **El presupuesto de cambio de compras en el tercer trimestre.** Una barra horizontal con el límite de 10 puntos. Cuatro segmentos: cobertura cambiaria (3), curso de negociación (3), asistente de cotizaciones (3) y, punteado, la nueva versión del portal de proveedores (3). Los tres primeros suman 9 de 10 (90 %, «Dentro del presupuesto»); con el cuarto serían 12 de 10 (120 %, «Saturado»). Una flecha mueve el portal al cuarto trimestre.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html#11-diagrama-3))

> **Laboratorio interactivo: Saturación del equipo de compras**
>
> Agrega cambios al calendario del equipo de compras y mira cuándo la carga supera la capacidad de absorción. Cada cambio pesa 3 puntos y puedes asignarlo al tercer o al cuarto trimestre; mueve también el presupuesto de cada trimestre. Prueba primero los cuatro cambios en el tercer trimestre (12 de 10), después pasa el portal al cuarto y mira cómo queda cada uno.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html#11-lab-1

Tres precisiones sobre el presupuesto de cambio:

- **Es del equipo, no de una persona.** Mide la carga sobre compras como grupo. Es una decisión de Julieta con Sebastián, y no sirve para vigilar a cada comprador.
- **Se ajusta con la experiencia.** Si en el cuarto trimestre se comprueba que el asistente costó menos de 3 puntos (porque se integró bien al ERP), el siguiente cambio se valora con esa evidencia.
- **Las correcciones críticas no pasan por él.** Una falla de seguridad o de datos se atiende de inmediato.

## El embudo de adopción: de «conoce» a «muestra beneficio»

Un **embudo de adopción** (*adoption funnel*) es una cadena de etapas por las que pasa un usuario, desde que conoce la capacidad hasta que le saca provecho. En cada etapa se pierde gente. Lo útil es **saber en cuál**. El embudo del modelo tiene cinco etapas:

1. **Conoce.** Sabe que existe, para qué sirve y cuándo usarlo (asistió a la sesión y puede explicarlo).
2. **Usa.** Resolvió al menos un caso real con ella.
3. **Mantiene el uso.** Sigue usándola semana tras semana, no solo la primera vez. En el piloto: la usó en tres de las últimas cuatro semanas.
4. **Lo incorpora al flujo.** Es su manera normal de trabajar: al menos la mitad de sus casos elegibles pasan por ella, bien hechos.
5. **Muestra beneficio.** Para ese comprador, su propio resultado mejora contra su línea base, con evidencia.

Esas definiciones son las del piloto, y cada equipo escribe las suyas. Lo que no se puede es dejarlas sin escribir: una etapa sin definición es una opinión. En el modelo, el ejemplo ilustrativo es de 1.000 empleados elegibles, de los que 900 conocen la capacidad y solo 350 muestran beneficio. En el piloto, con 10 compradores habilitados al día 90, el embudo es:

| Etapa | Compradores | Sobre los habilitados | Sobre la etapa anterior |
|---|---|---|---|
| Conoce | 10 | 100 % |  |
| Usa | 10 | 100 % | 100 % |
| Mantiene el uso | 8 | 80 % | 80 % |
| Lo incorpora al flujo | 7 | 70 % | 87,5 % |
| Muestra beneficio comprobado | 5 | 50 % | 71,4 % |

*Diagrama: **El embudo de adopción de los 10 compradores habilitados al día 90.** Cinco barras horizontales que se angostan: conocen 10 (100 %), lo usaron 10 (100 %), mantienen el uso 8 (80 %), lo incorporaron al flujo 7 (70 %) y muestran beneficio comprobado 5 (50 %). A la derecha de cada barra, cuántos compradores se pierden en el paso. Una nota destaca que los accesos (el 100 % de la primera barra) no dicen nada de la última.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html#11-diagrama-4))

Lectura honesta: la capacitación funcionó (los diez conocen y los diez lo usaron), y el problema empieza después. Se pierden **dos** compradores entre «usa» y «mantiene el uso», **uno** más antes de incorporarlo al flujo y **dos** más antes de mostrar beneficio. Si se mide solo hasta «usa», se reporta un éxito del 100 %; medida hasta el final, la adopción efectiva es la mitad. Es la diferencia entre **activación y beneficio** que subraya el modelo.

Dos cuidados para que el embudo no engañe:

- **Una cohorte, una fecha.** Cada etapa se cuenta sobre los mismos compradores y al mismo corte (aquí, el día 90). Sumar etapas medidas en fechas distintas da un embudo que parece mejor de lo que es.
- **Las etapas son secuenciales, pero el reloj no.** Alguien puede «mostrar beneficio» sin ser un usuario ejemplar, y alguien «incorpora» antes de que su beneficio pueda medirse. Se cuenta cuándo se cumplió cada condición, y no solo si se cumplió.

> **Laboratorio interactivo: Embudo de adopción del asistente de compras**
>
> Mueve la tasa de cada etapa del asistente de cotizaciones, que es el porcentaje de los compradores de la etapa anterior que pasa a la siguiente, y mira cuántos compradores llegan a un beneficio comprobado. Parte del embudo del día 90 (10, 10, 8, 7, 5) y prueba qué pasa si subes los compradores habilitados a 20, o si la capacitación solo logra que conozcan y usen y nadie lo incorpora al flujo.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html#11-lab-2

## Cómo se propaga: embajadores, la curva de Bass y el contagio en la red

El embudo dice dónde se pierde gente, no **a qué velocidad** avanza la adopción. Con veinte compradores basta con acompañar a cada uno, pero Ricardo pregunta por los **1.000 empleados**: ¿conviene formar **embajadores** (*champions*), personas que adoptan primero y ayudan a sus colegas? ¿Cuántos y dónde? Julieta responde con dos modelos sencillos e ilustrativos.

**La curva de Bass.** Frank Bass publicó en 1969, para pronosticar la venta de productos nuevos, el **modelo de difusión de Bass** (*Bass diffusion model*, [explicación](https://en.wikipedia.org/wiki/Bass_diffusion_model)). Cada mes, quien todavía no la usa empieza por dos vías:

- **Influencia externa** (*coefficient of innovation*, el coeficiente p): capacitación y comunicación, iguales para todos.
- **Imitación** (*coefficient of imitation*, el coeficiente q): ver a colegas usándola con éxito; crece con la fracción que ya la usa.

```
nuevos adoptantes del mes = (p + q · A/N) · (N − A)
```

A es cuántos ya la usan y N, el total. Los embajadores son el valor inicial de A: encienden la imitación desde el primer mes. Sale una **curva en S** (*S-curve*): arranque lento, aceleración y saturación. Con N = 1.000 y p = 0,01, estos son los meses hasta que la mitad de la empresa la usa:

| Embajadores al inicio | q = 0,4 (acompañan de verdad) | q = 0,2 (solo cuentan su experiencia) |
|---|---|---|
| 0 | 11 meses | 16 meses |
| 10 | 10 meses | 15 meses |
| 50 | 7 meses | 12 meses |
| 100 | 6 meses | 10 meses |

La semilla acorta el arranque: 50 embajadores ahorran unos cuatro meses. Y **la calidad pesa más que la cantidad**: 50 que acompañan (q = 0,4) llegan antes que 100 que solo cuentan su experiencia (q = 0,2). Julieta pide para ellos tiempo protegido y casos reales.

**El contagio en la red.** Bass supone que todos se cruzan con todos; en una empresa, cada uno se mira en su equipo. Los **modelos de umbral** (*threshold models*) de Mark Granovetter (1978, [explicación](https://en.wikipedia.org/wiki/Threshold_model)) suponen que alguien adopta cuando una fracción de sus contactos ya lo hizo. Damon Centola mostró en un experimento (*Science*, 2010) que un comportamiento costoso, como cambiar la forma de trabajar, es un **contagio complejo** (*complex contagion*, [explicación](https://en.wikipedia.org/wiki/Complex_contagion)): necesita el refuerzo de varios contactos. Un rumor se contagia con uno; un hábito, no.

Lo contraintuitivo: con un embajador por área, cada persona ve a uno solo, no alcanza su umbral y la adopción se estanca. Varios **en los mismos equipos** hacen que esos equipos adopten completos y que la adopción salte a los vecinos. Concentrar rinde más que repartir.

> **Laboratorio interactivo: Embajadores: la curva de Bass y la red de equipos**
>
> Primera pestaña: mueve los embajadores, p y q, y compara la curva en S con la de la empresa sin embajadores. Segunda: pon 10 embajadores en 10 equipos de 10 personas, repartidos o concentrados, y avanza ronda por ronda. Con umbral del 20 %, prueba «Repartidos» y luego «Concentrados»; después baja el umbral a 10 %.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html#11-lab-3

## Penetración del flujo y dependencia del flujo anterior

El embudo cuenta **personas**. Pero el beneficio no sale de las personas: sale de los **casos** del proceso que pasan por la nueva forma de trabajar. Un comprador puede «incorporarlo al flujo» y aun así resolver solo la mitad de sus solicitudes con el asistente. Para medir el trabajo y no a las personas, el modelo usa dos cifras complementarias:

- **Penetración del flujo** (*workflow penetration*): de los casos elegibles del proceso, qué fracción se hizo **correctamente** con la capacidad.
- **Dependencia del flujo anterior** (*legacy dependency*): de esos mismos casos, qué fracción se resolvió todavía por el camino de siempre.

La palabra importante es «correctamente»: un caso que pasó por el asistente pero tuvo que rehacerse no cuenta como penetración. Y «elegibles» es otra: el denominador son las solicitudes de las categorías del piloto (empaque e insumos secos) de los compradores habilitados, no todas las compras de la empresa. Si el denominador es difuso, la cifra se infla sola.

En septiembre, el registro de compras de los 10 compradores habilitados tiene **200 casos elegibles**:

| Camino del caso | Casos | Sobre el total | Cómo se llama |
|---|---|---|---|
| Hecho correctamente con el asistente | 124 | 62 % | penetración del flujo |
| Con el asistente, pero sin pasar la revisión | 16 | 8 % | uso con rehacer |
| Por la planilla de siempre | 60 | 30 % | dependencia del flujo anterior |

*Diagrama: **Los 200 casos elegibles de septiembre.** Una barra única partida en tres tramos proporcionales: 124 casos hechos correctamente con el asistente (62 %, penetración del flujo), 16 con el asistente pero sin pasar la revisión (8 %) y 60 por la planilla de siempre (30 %, dependencia del flujo anterior). Debajo, una segunda lectura: el 70 % de los casos (140) pasó por el asistente, pero solo 124 de esos 140 (88,6 %) pasaron la revisión.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html#11-diagrama-5))

Tres cosas que se leen ahí y que el embudo no mostraba:

1. **70 % de los compradores lo incorporó, pero 62 % de los casos se hizo bien con él.** No son contradicciones: la primera cifra cuenta personas, la segunda cuenta casos, y un comprador que «lo incorporó» puede mandar a la planilla un caso difícil.
2. **El 8 % de uso con rehacer es una señal de calidad.** De 140 casos que pasaron por el asistente, 16 no pasaron la revisión. Sin esa columna, el uso se infla con casos que hay que repetir.
3. **El 30 % de dependencia es la deuda de adopción visible.** Son 60 casos de un mes donde el beneficio no se obtuvo. Con la línea base del piloto (1,5 horas por solicitud con el método anterior, 0,7 con el asistente), cada uno son 0,8 horas más de lo necesario: unas **48 horas** en septiembre. Es una ilustración del tamaño, no un beneficio que se pueda contar (el capítulo 12 explica por qué).

Cuando la penetración supera un **umbral** (*threshold*) acordado (por ejemplo, 60 %) el modelo emite el evento `adoption.threshold_reached`, que avisa al responsable del proceso y a la fábrica de valor: a partir de ahí tiene sentido empezar a atribuir beneficios, y no antes. Un beneficio medido con penetración baja es un beneficio de pocos casos.

### Práctica (en la terminal): Calcula la penetración del flujo y la dependencia del flujo anterior sobre un registro sintético de compras

Vas a generar un registro de 200 casos de septiembre de los 10 compradores habilitados, calcular las dos medidas de la empresa y mirar, comprador por comprador, quién incorporó el asistente al flujo. El script usa solo la biblioteca estándar de Python 3, así que no hace falta instalar nada. Guarda esto como `penetracion.py`:

```
import csv
import random
from collections import Counter, defaultdict

random.seed(11)

# 1. Registro sintético de septiembre: 10 compradores habilitados, 20 casos elegibles cada uno.
#    Cada fila de AVANCE es (hechos bien con el asistente, con el asistente pero sin pasar la revisión, por la planilla).
AVANCE = {
    "comprador_01": (18, 1, 1), "comprador_02": (17, 1, 2), "comprador_03": (16, 2, 2),
    "comprador_04": (16, 1, 3), "comprador_05": (15, 2, 3), "comprador_06": (14, 1, 5),
    "comprador_07": (12, 2, 6), "comprador_08": (7, 3, 10), "comprador_09": (6, 2, 12),
    "comprador_10": (3, 1, 16),
}
VIAS = ("asistente_correcto", "asistente_rechazado", "planilla")

filas = []
for comprador, cuentas in AVANCE.items():
    for via, n in zip(VIAS, cuentas):
        filas += [{"comprador": comprador, "via": via} for _ in range(n)]
random.shuffle(filas)
with open("registro_compras.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.DictWriter(f, fieldnames=["caso", "comprador", "via"])
    w.writeheader()
    for i, fila in enumerate(filas, 1):
        w.writerow({"caso": f"SOL-{i:03d}", **fila})

# 2. Leer el registro y calcular las dos medidas de la empresa
with open("registro_compras.csv", encoding="utf-8") as f:
    casos = list(csv.DictReader(f))
total = len(casos)
por_via = Counter(c["via"] for c in casos)
usan = por_via["asistente_correcto"] + por_via["asistente_rechazado"]

print(f"Casos elegibles de septiembre: {total}")
print(f"Penetración del flujo (hechos bien con el asistente): {por_via['asistente_correcto']} de {total} = {por_via['asistente_correcto'] / total:.1%}")
print(f"Con el asistente pero sin pasar la revisión: {por_via['asistente_rechazado']} de {total} = {por_via['asistente_rechazado'] / total:.1%}")
print(f"Dependencia del flujo anterior (planilla): {por_via['planilla']} de {total} = {por_via['planilla'] / total:.1%}")
print(f"De los {usan} casos que pasaron por el asistente, pasaron la revisión: {por_via['asistente_correcto'] / usan:.1%}")

# 3. Por comprador: quién incorporó el asistente al flujo y quién sigue en la planilla
por_comprador = defaultdict(Counter)
for c in casos:
    por_comprador[c["comprador"]][c["via"]] += 1

print("\ncomprador      penetración  dependencia  estado")
incorporan = 0
for nombre in sorted(por_comprador):
    v = por_comprador[nombre]
    n = sum(v.values())
    pen = v["asistente_correcto"] / n
    dep = v["planilla"] / n
    if pen >= 0.5:
        estado = "lo incorporó al flujo"
        incorporan += 1
    elif dep >= 0.5:
        estado = "sigue en la planilla"
    else:
        estado = "uso parcial"
    print(f"{nombre}   {pen:>10.0%}  {dep:>11.0%}  {estado}")
print(f"\nCompradores que lo incorporaron al flujo (penetración de 50 % o más): {incorporan} de {len(por_comprador)}")
```

```
# Windows
python penetracion.py

# macOS y Linux
python3 penetracion.py
```

1. Compara las cuatro primeras líneas con la tabla del capítulo: 124 casos (62,0 %), 16 (8,0 %), 60 (30,0 %) y 88,6 % de revisiones aprobadas entre los que usaron el asistente. Python escribe el decimal con punto.
2. Mira la tabla por comprador. Cambia el umbral `0.5` de la línea `if pen >= 0.5` a `0.6` y vuelve a ejecutar.
3. Abre `registro_compras.csv` en una hoja de cálculo y cuenta con un filtro los casos de `comprador_10`.

**Qué observar:** con el umbral en 50 %, siete compradores incorporaron el asistente al flujo (los mismos 7 del embudo), y tres siguen en la planilla; con 60 %, siguen siendo siete, pero el último queda en el borde. La empresa tiene 62 % de penetración y 30 % de dependencia, y eso esconde que tres compradores concentran 38 de los 60 casos de planilla. Y la tabla sirve para decidir **a quién acompañar**, no para evaluar a cada comprador, y por eso en el registro solo hay nombres de código.

Una advertencia sobre lo que se mide: la tabla por comprador es sensible. El modelo mide la adopción **por equipo, por proceso y por caso**; medirla para calificar a cada persona cambia la conducta (se usa la herramienta para salir bien en el reporte, no para trabajar mejor) y abre problemas de privacidad y de relaciones laborales. Julieta fija una regla en el piloto: los resultados por comprador los ve el propio comprador, su jefe y la persona que lo acompaña, con el único fin de dar ayuda, y no se usan en evaluaciones de desempeño. El tema de la vigilancia de empleados se trata en [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/temario.html) y vuelve en los [capítulos 13](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html) y [14](https://aaramirez.github.io/gestion-por-resultados/14-agentes-y-autonomia.html).

## La deuda de adopción y los agentes que acompañan

El [capítulo 1](https://aaramirez.github.io/gestion-por-resultados/01-producir-no-es-lograr.html) nombró la **deuda de adopción** (*adoption debt*): capacidades que ya existen, pero cuyo beneficio no llega porque no se conectaron al sistema de trabajo, nadie confía en ellas, el proceso sigue igual o casi no se usan. Con las medidas de este capítulo se vuelve un número que se puede reportar. El modelo propone medirla cada mes, con dos partes que se reportan **por separado**:

- **Qué capacidades están fuera de plazo.** Cada capacidad publicada tiene un plazo de adopción acordado, y la deuda es la lista de las que lo pasaron sin alcanzar su penetración.
- **La brecha de valor** (*value gap*) **asociada.** Cuánto beneficio ya prometido se deja de obtener por esa falta de adopción (el capítulo 12 define la brecha de valor).

Para el asistente, a fines de septiembre: el embudo muestra dos compradores perdidos antes de «mantiene el uso», la penetración es 62 % y los 60 casos de planilla son la deuda concreta. El resto de los once pilotos de IA que Ricardo encontró en junio entran al catálogo de capacidades con su responsable, su proceso y su plazo; los que no tengan ninguno de los tres se retiran o se rediseñan. La deuda de adopción no se paga con más accesos ni con más cursos: se paga con rediseño del proceso (por ejemplo, que la planilla deje de ser el camino por defecto) y con acompañamiento.

El acompañamiento lo pueden apoyar **agentes de adopción** (*adoption agents*): un analista de procesos, un agente de cambio, uno de entrenamiento, un acompañante en la tarea, uno que monitorea la adopción, uno de mejora continua y uno de realización de valor. Preparan diagnósticos, contenidos dentro del flujo y alertas («tres compradores llevan dos semanas en la planilla»). Tienen un límite claro: **lo que toca el puesto de alguien, sus condiciones de trabajo o un proceso crítico lo resuelve una persona con autoridad, y el agente solo propone**. Un agente puede proponerle a Julieta que reprograme una capacitación; no decide qué pasa con el puesto de nadie. Los agentes se tratan a fondo en el [capítulo 14](https://aaramirez.github.io/gestion-por-resultados/14-agentes-y-autonomia.html).

> **Un caso real.** Un operador de servicios de la región compró licencias de un asistente de IA para todo su personal de oficina y reportó, al cierre del trimestre, «98 % de adopción» porque casi todos tenían la cuenta activa. Cuando la gerencia de operaciones midió cuántos de los procesos acordados pasaban por el asistente, la cifra fue la de una de cada cuatro solicitudes. Rediseñó dos de ellos (la plantilla del informe semanal y la respuesta tipo a reclamos) para que el asistente fuera el camino por defecto, redujo los cursos generales a sesiones de veinte minutos sobre casos propios y reportó desde entonces dos números por proceso: personas que lo usan y casos que lo usan. Ninguna de las dos cifras era 98 %. Es un caso genérico: ilustra el patrón más repetido, que confunde cuentas con casos.

> **En la práctica.** Alimentos Ejemplo no compra una plataforma de adopción para el piloto. La activación gradual se hace con un control del ERP que habilita el asistente por grupos de compradores; el registro de solicitudes del ERP, el mismo que alimenta el tablero de Tomás Quintero, da las 200 filas de septiembre; el catálogo de capacidades es una hoja compartida con cinco columnas (capacidad, responsable, proceso, versión y estado); y el presupuesto de cambio de compras vive en una fila del calendario trimestral de Julieta. Cuando la empresa tenga más capacidades en producción, cada pieza puede migrar a una herramienta del mercado sin cambiar las reglas. La lista de candidatas, a diciembre de 2026, está en el [capítulo 15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html); los pasos para llevar un piloto a escala, en [«IA en la empresa»](https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html).

La idea clave: **Una capacidad está adoptada cuando los casos reales del proceso pasan por ella correctamente, no cuando hay accesos.**

### Pruébate

- **¿Qué diferencia hay entre despliegue técnico y adopción?**
  Respuesta: El despliegue técnico es que el software corre, está integrado y tiene permisos; la adopción es que los casos reales del proceso pasan por él, bien hechos. Lo primero puede lograrse en un fin de semana y lo segundo lleva semanas.
- **¿Por qué el piloto de compras usa grupos con nombre (4 y 10 compradores) y no un piloto del 5 %?**
  Respuesta: Porque el 5 % de 20 compradores es uno solo, y con uno una falla se confunde con un mal día. Se usan grupos de 4 (20 %) y de 10 (50 %) antes de generalizar a los 20.
- **¿Qué pasó con la expansión cuando los errores de comparación llegaron a 6 % y el límite era 2 %?**
  Respuesta: El estado pasó a «Desviado» y la plataforma suspendió la ampliación según la política; la generalización a 20, prevista para el día 61, quedó en pausa. Los grupos ya habilitados siguieron trabajando mientras se corregía la causa.
- **Compras tiene 6 puntos comprometidos y 10 de presupuesto. El asistente pesa 3 y el portal de proveedores, 3. ¿Qué carga resulta y qué se decide?**
  Respuesta: Con el asistente son 9 de 10 (90 %); con el portal serían 12 de 10 (120 %). El portal pasa al cuarto trimestre.
- **En el embudo del día 90, ¿cuántos compradores llegan a «beneficio comprobado» y cuánto pierde cada etapa?**
  Respuesta: Cinco de diez (50 %): se pierden 2 entre «usa» y «mantiene el uso», 1 antes de «lo incorpora al flujo» y 2 antes de «muestra beneficio».
- **¿Por qué 70 % de los compradores lo incorporó al flujo y la penetración del flujo es 62 %?**
  Respuesta: Porque una cifra cuenta personas y la otra, casos. Un comprador que lo incorporó puede resolver con la planilla los casos difíciles, y además 16 de los 200 casos pasaron por el asistente sin aprobar la revisión.
- **En el modelo de Bass, ¿qué rinde más: 100 embajadores que solo cuentan su experiencia (q = 0,2) o 50 que acompañan (q = 0,4)?**
  Respuesta: Los 50 que acompañan: la mitad llega en 7 meses, contra 10.
- **¿Por qué conviene concentrar a los embajadores en algunos equipos en lugar de poner uno por área?**
  Respuesta: Porque cambiar la forma de trabajar es un contagio complejo: hay que ver a varios contactos usándolo. Repartidos, nadie alcanza su umbral; concentrados, sus equipos adoptan y la adopción salta a los vecinos.
- **¿Qué decisiones no puede tomar un agente de adopción?**
  Respuesta: Las que afectan roles, condiciones laborales o procesos críticos: requieren supervisión y autoridad humana.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un despliegue canario (*canary release*) y en qué se parece a habilitar el asistente por grupos?
   Pista: busca «canary release».
2. ¿Qué es la retención en la analítica de producto y cómo se calcula por cohortes?
   Pista: busca «cohort retention analysis».
3. ¿Por qué un piloto observado de cerca puede dar mejores resultados que el trabajo normal (el efecto Hawthorne) y cómo se corrige al medir la adopción?
   Pista: busca «Hawthorne effect».
4. ¿Qué dice la teoría de la difusión de innovaciones sobre innovadores, mayoría temprana y rezagados, y qué implica para elegir los primeros usuarios?
   Pista: busca «Rogers adopter categories».
5. ¿Qué es un registro de eventos y qué se puede reconstruir de un proceso a partir de él?
   Pista: busca «event log process mining».
6. ¿Qué es un análisis de impacto del cambio (*change impact assessment*) y qué técnicas usan los equipos de gestión del cambio para hacerlo?
   Pista: busca «change impact assessment».

### Para saber más

- [Difusión de innovaciones (Everett Rogers, 1962)](https://en.wikipedia.org/wiki/Diffusion_of_innovations) · lectura
- [Modelo de difusión de Bass](https://en.wikipedia.org/wiki/Bass_diffusion_model) · lectura
- [Contagio complejo](https://en.wikipedia.org/wiki/Complex_contagion) · lectura
- [Feature Toggles, por Martin Fowler](https://martinfowler.com/articles/feature-toggles.html) · artículo
- [OpenFeature: estándar abierto para activación gradual](https://openfeature.dev) · documentación
- [Unleash: gestión de funciones de código abierto](https://www.getunleash.io) · producto
- [Minería de procesos](https://en.wikipedia.org/wiki/Process_mining) · lectura
- [IA en la empresa: pilotos que escalan](https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html) · curso
- [IA en la empresa: personas y cambio](https://aaramirez.github.io/adopcion-de-ia/10-personas-y-cambio.html) · curso
