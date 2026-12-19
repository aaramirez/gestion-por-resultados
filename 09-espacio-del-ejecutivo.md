---
titulo: "El espacio del ejecutivo y la cadencia gerencial"
curso: "Gestión por resultados con IA"
posicion: "Capítulo 09 de 16"
url: https://aaramirez.github.io/gestion-por-resultados/09-espacio-del-ejecutivo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El espacio del ejecutivo y la cadencia gerencial

*El lunes 4 de octubre de 2027, a las 8:10, Ricardo Benavides abre una sola pantalla y ve cómo va el costo del material (−3,3 %, lectura preliminar), qué decisión lo espera el martes 12 y qué excepción ya está corregida. En junio dedicaba 14 horas semanales a seguir resultados con ocho reuniones y cinco informes; ahora son 5. Este capítulo explica cómo se arma esa pantalla (el espacio del ejecutivo), por qué muestra resultados y no aplicaciones, cómo se navega desde un indicador hasta su causa, su decisión y su evidencia, qué le agrega la fecha, la cobertura y la calidad del dato, y qué cadencia reemplaza las reuniones y los informes que no deciden nada. Harás dos laboratorios y una práctica con Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-por-resultados/09-espacio-del-ejecutivo.html.

Es el **lunes 4 de octubre de 2027**, ocho y diez de la mañana. **Ricardo Benavides**, director general de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), prepara el comité de desempeño del martes 12, donde decidirá si el asistente de cotizaciones se amplía a los 20 compradores. Abre una sola pantalla, su **espacio del ejecutivo** (*Executive Workspace*), y en unos segundos ve tres cosas: el resultado del costo del material (13,05 dólares por caja, preliminar hasta el cierre contable, −3,3 %, en riesgo), una decisión pendiente con su nombre y su fecha, y un cambio material, los errores de comparación del asistente, que bajaron a 1,0 %.

En junio no era así. Ricardo dedicaba **14 horas por semana** a seguir los resultados de la empresa, repartidas en 13 bloques: 8 reuniones de seguimiento (9 horas) y 5 informes (5 horas). Hoy dedica **5**. No dejó de enterarse de nada: lo que desapareció es lo que no tenía una decisión pendiente. Este capítulo muestra la pantalla que lo hace posible y la cadencia que la acompaña.

Los datos son **sintéticos**: la empresa, las personas, las fechas de 2027 y las cifras son inventadas para enseñar. Hoy es diciembre de 2026 y la historia todavía no ocurre. El espacio del ejecutivo es una **convención de un modelo propuesto**; sus piezas tienen antecedentes públicos (los cuadros de mando de la gestión, la visualización de datos) y se nombran donde corresponde.

## Resultados, no un catálogo de aplicaciones ni una lista de tareas

> **Imagínalo así.** La aplicación de tu banco. Cuando la abres no ves una lista de los treinta sistemas que tiene el banco por dentro (tarjetas, créditos, transferencias, inversiones). Ves tu saldo, lo que vence pronto, lo que te pide tu firma y un aviso si algo se salió de lo normal. Y si quieres saber de dónde salió un cargo, tocas el cargo y ves el detalle. La aplicación está organizada por lo que te importa a ti, no por cómo está construido el banco. Un espacio del ejecutivo es lo mismo con los resultados de la empresa.

Hay tres maneras de organizar la pantalla de la gerencia:

- **Un catálogo de aplicaciones.** Un botón por cada sistema: el ERP (*Enterprise Resource Planning*, el sistema de gestión de la empresa), el BI (*Business Intelligence*, inteligencia de negocios), el correo, el tablero, el asistente de compras y los pilotos de IA (inteligencia artificial, *AI*). Para saber cómo va el costo del material, el lector tiene que saber en qué aplicación está. En la empresa de Ricardo había **11 pilotos de IA** abiertos en junio; con este diseño, la pantalla tendría once botones más.
- **Una lista de tareas.** «Revisar el informe de mayo», «Aprobar el piloto», «Reunión de seguimiento», «Contestar 140 avisos». Todo parece urgente y nada dice si el costo del material está bajando. Es un panel de **actividades** (el tema del capítulo [2](https://aaramirez.github.io/gestion-por-resultados/02-el-resultado-como-unidad.html)).
- **Resultados y decisiones.** La pantalla organizada por lo que la gerencia gestiona: los resultados con su estado, las decisiones que esperan a esa persona y las excepciones. Es la que propone el modelo.

*Diagrama: **Tres maneras de organizar la pantalla.** A la izquierda, un catálogo de aplicaciones (un botón por sistema): hay que saber dónde mirar antes de saber cómo vamos. En el centro, una lista de tareas: todo parece urgente y nada dice si el costo baja. A la derecha, resultados y decisiones: el costo del material con su estado, una decisión que le toca al ejecutivo y una excepción, cada fila abierta hacia su causa, su decisión y su evidencia. Abajo, la regla: la primera pantalla pregunta qué resultado y qué decisión; las aplicaciones y las tareas quedan un clic más abajo.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/09-espacio-del-ejecutivo.html#09-diagrama-1))

Las aplicaciones y las tareas no desaparecen: siguen donde siempre, un clic más abajo, para quienes las usan para trabajar. Lo que cambia es la **puerta de entrada** de la gerencia. La pregunta que contesta la primera pantalla es «¿cómo vamos y qué decido?», no «¿qué sistema abro?».

## Las funciones mínimas: portafolio de resultados, bandeja de decisiones, excepciones, navegación hasta la evidencia y consulta conversacional

El modelo propone cinco funciones mínimas. Con ellas, el espacio de Ricardo cabe en una pantalla:

1. **Portafolio de resultados.** Una fila por resultado (por ejemplo, el OTIF, *On Time In Full*, pedidos completos y a tiempo): meta, valor actual, pronóstico y estado, con el dueño y la fecha de actualización. Se filtra por responsabilidad (los de Ricardo, los de Sebastián), por estrategia (los que cuelgan de un objetivo de la cartera) y por período. El estado se escribe con palabras además del color: en curso, en riesgo, desviado, bloqueado, evidencia insuficiente o alcanzado ([capítulo 5](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html)).
2. **Bandeja de decisiones.** Lo que espera una decisión de esta persona, con su recomendación, sus alternativas, su evidencia y su vencimiento ([capítulo 7](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html)). En la pantalla de Ricardo hay una: DEC-COM-003, ampliar o no el asistente.
3. **Excepciones y cambios materiales.** Lo que cruzó un **umbral** (*threshold*), ya **deduplicado** (*deduplicated*, sin avisos repetidos): un problema, un aviso ([capítulo 6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html)). Aquí aparece «errores de comparación: 1,0 % en septiembre, límite 2 %», porque fue un límite vulnerado en agosto y quedó corregido.
4. **Navegación hasta la evidencia.** Cada fila se abre hacia sus causas, sus decisiones, sus actividades y los datos que la sostienen (la sección siguiente).
5. **Consulta conversacional.** Un cuadro donde Ricardo escribe «¿por qué bajó menos el costo en agosto que en julio?» y recibe una respuesta con sus fuentes. El asistente que contesta lee solo lo que el usuario puede ver; cita el registro de observaciones, la ficha del indicador o el puente del costo; y si no encuentra la respuesta en una fuente autorizada, dice que no la tiene, en lugar de inventarla. Quién autoriza las fuentes lo decide Gabriela Ferreyra, la jefa de datos y gobierno ([«Plataforma agéntica empresarial», seguridad](https://aaramirez.github.io/plataforma-agentica-empresarial/17-seguridad.html)).

Además, el espacio guarda el **seguimiento** de las decisiones tomadas, de los beneficios y de los límites, con el historial de cambios de meta, y ofrece **vistas de detalle** para los equipos que ejecutan. La gerencia no ve todo eso a la vez: lo tiene disponible, no impuesto.

*Diagrama: **El espacio del ejecutivo de Ricardo.** Una pantalla con cinco zonas numeradas: 1, portafolio de resultados (costo de material 13,05, preliminar, contra 12,15, OTIF 90 % contra 95 %, quiebre de stock 3,4 % contra 2,0 %, cada uno con su pronóstico y su estado escrito); 2, requiere mi decisión (DEC-COM-003, el 12 de octubre); 3, cambios materiales; 4, navegación (indicador, causas, decisiones, evidencia y actividades); 5, consulta conversacional con fuentes. En el pie, la fecha de actualización, la cobertura y la calidad. Los valores de OTIF y de quiebre de stock son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/09-espacio-del-ejecutivo.html#09-diagrama-2))

Cada rol ve el mismo espacio con otro filtro. Sebastián ve primero sus resultados y sus excepciones; Valeria Saavedra, los beneficios por validar; Camila Rojas, la salud del conjunto. No son tres sistemas: son tres vistas de la misma base de conocimiento que explica el capítulo [8](https://aaramirez.github.io/gestion-por-resultados/08-informacion-en-capas.html). Por eso nadie llega a una reunión con una cifra distinta.

## Del indicador superior a las causas, las decisiones, la evidencia y las actividades

El portafolio muestra «Costo de material −3,3 %». Ricardo no lo cree ni lo descree: lo abre. Es la regla que Ben Shneiderman formuló en 1996 para la visualización de datos: primero el panorama, después acercar y filtrar, y el detalle cuando se pide ([*overview first, zoom and filter, then details-on-demand*](https://www.cs.umd.edu/~ben/papers/Shneiderman1996eyes.pdf)). En el espacio de Ricardo son cuatro pasos hacia abajo desde el indicador:

1. **Causas.** ¿Por qué bajó? El puente del costo de septiembre, de 13,50 a 13,05 (preliminar), tiene cinco partes: los contratos de harinas firmados en junio (−0,20), la baja de precios de mercado de empaque e insumos secos (−0,09), la mezcla de productos (−0,08), el tipo de cambio (−0,05) y el asistente (−0,03). El asistente, que es la estrella del piloto, es la parte más chica.
2. **Decisiones.** ¿Qué se decidió y qué falta decidir? DEC-COM-001 (autorizar el piloto, aprobada el 25 de junio), DEC-COM-002 (normalizar unidades y pausar la ampliación, aprobada por Sebastián el 23 de agosto) y DEC-COM-003 (la ampliación, pendiente para el 12 de octubre).
3. **Evidencia.** ¿Cómo sé que es cierto? La ficha del indicador y las observaciones mensuales, el precio comparable del grupo piloto (−4,0 %) contra el de comparación (−2,0 %) y los errores de comparación (6 % en agosto, 1,0 % en septiembre).
4. **Actividades.** ¿Qué se está haciendo? El catálogo de unidades equivalentes que armó Diana Cuevas, la calificación de proveedores alternativos de harinas y la capacitación y el acompañamiento de los compradores.

*Diagrama: **Del indicador a las actividades.** Cinco cajas en fila con la pregunta que responde cada una: indicador (¿cómo vamos?), causas (¿por qué?), decisiones (¿qué se decidió?), evidencia (¿cómo lo sé?) y actividades (¿qué se hace?), con los datos de compras. Arriba, la regla de Shneiderman: el panorama, el acercar y filtrar, y el detalle a pedido. Abajo, la nota sobre el tipo de relación de cada paso y la meta de diseño: tres clics o menos.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/09-espacio-del-ejecutivo.html#09-diagrama-3))

Dos detalles de la navegación importan más de lo que parece. El primero es que cada paso dice **qué tipo de relación** hay con el de arriba. Las cinco partes del puente suman exactamente 0,45: es una relación de fórmula. En cambio, el efecto del asistente (−0,03) es una causa **estimada** con un método de **atribución** (*attribution*, repartir el mérito entre las causas) y confianza media. Mezclarlas es el error que el curso de [«Árboles de valor»](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html) llama no descomponer con cuidado: no todo indicador se suma al resultado de arriba.

El segundo es que **la evidencia abre el dato crudo**. Ricardo puede comprobar el −3,3 % en lugar de creer a quien se lo dice. Y hay un caso que lo muestra: en la reunión de resultados de septiembre, una diapositiva de Compras decía «−6 %». No era un error: medía el ahorro negociado, la rebaja contra la primera cotización de cada compra, que es otra base y otro alcance. El resultado de la empresa es el costo por caja contra el año base 2026 (13,50 a 13,05, −3,3 %), y esa es la cifra que la junta aprobó como meta. El espacio muestra la segunda y deja la primera a un clic, con su explicación. Cuál es la cifra que sirve para decidir es una definición del contrato de resultados, no una discusión de la reunión ([capítulo 4](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html)).

El laboratorio recorre exactamente ese camino. Al terminar, cuenta los clics: la meta de diseño es llegar a la evidencia en tres o menos.

> **Laboratorio interactivo: El espacio de Ricardo**
>
> Parte de «costo de material −3,3 %» y navega hasta una causa, la decisión pendiente y la evidencia. Activa la casilla de la diapositiva de Compras (−6 %) para ver por qué no coincide con el resultado de la empresa, y la de la región Sur sin datos para ver qué hace el espacio cuando la cobertura es parcial. Fíjate en la fecha, la cobertura y la calidad de cada resultado.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/09-espacio-del-ejecutivo.html#09-lab-1

## Mostrar fecha de actualización, cobertura y calidad del dato

Una cifra sin fecha no se puede usar. Si «13,05» es de ayer, de la semana pasada o del mes anterior, cambia lo que Ricardo decide. Por eso cada tarjeta del espacio muestra, además del valor y el estado, tres datos de confianza:

- **Fecha de actualización:** cuándo se calculó (y, si es distinta, a qué fecha corresponde el dato).
- **Cobertura:** qué parte de la empresa o de los casos entra en la cifra (3 de 3 regiones, 18 de 20 compradores, 100 % de los pedidos).
- **Calidad:** si el dato está conciliado, si es preliminar, si tiene un problema conocido.

En la tarjeta del costo de material, esas líneas dicen: actualizado el 4 de octubre a las 8:10; cobertura, 3 de 3 regiones; y «septiembre preliminar hasta el cierre contable», porque el costo mensual se confirma cuando la contabilidad cierra el mes, unos nueve días hábiles después. Mientras no cierre, el último mes se marca preliminar y el mes en curso, octubre, aparece como «evidencia insuficiente»: no hay observaciones suficientes para calcular un estado.

*Diagrama: **La tarjeta de un resultado.** La tarjeta del costo de material con cuatro llamadas numeradas: valor y comparación contra la base y la meta (13,05 preliminar, −3,3 %, meta 12,15), estado escrito con texto y color (en riesgo, con su pronóstico de 12,70 y el intervalo al 80 %), fecha de actualización (4 de octubre, 8:10) y cobertura y calidad (3 de 3 regiones, septiembre preliminar, fuente ERP conciliado). A la derecha, una segunda tarjeta de ejemplo de otro día (OTIF) con estado «evidencia insuficiente» porque la región Sur no reporta hace tres días. Abajo, las reglas de la tarjeta.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/09-espacio-del-ejecutivo.html#09-diagrama-4))

Una salvaguarda protege contra el error más común: **antes de escribir «en riesgo» o «todo bien», la tarjeta necesita tres cosas por escrito**: el camino esperado hasta la meta (la trayectoria), cuánto puede apartarse de él sin dar alarma (la tolerancia) y hacia dónde va según los datos (el pronóstico). En el costo de material, el pronóstico de 12,70, con intervalo de 12,45 a 12,95, deja fuera la meta de 12,15, y por eso la tarjeta dice «en riesgo». Sin esas tres piezas, el color es una opinión. Si falta cobertura o el dato no es confiable, el estado correcto es «evidencia insuficiente», y la tarjeta no se pinta de verde para tranquilizar. Cómo se calcula el estado lo explica el capítulo [5](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html); la calidad del dato y la señal contra el ruido tienen su lugar en [«Tableros de indicadores»](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html).

## La cadencia: por evento, semanal, mensual y trimestral

Un espacio del ejecutivo que está siempre disponible no reemplaza el ritmo con que la gerencia mira los resultados. La **cadencia** (*cadence*) es ese ritmo: cada cuánto se revisa qué, con qué formato y con qué propósito. El modelo propone cuatro:

| Ritmo | Para qué sirve | Cómo se hace | Cómo se ve en Alimentos Ejemplo |
|---|---|---|---|
| Cuando ocurre algo material | Atender de inmediato lo que no puede esperar | Un aviso que ya trae la decisión armada | Los errores por unidades del 20 de agosto: Sebastián decidió con su propia autoridad |
| Cada semana | Mirar qué se desvió, qué está trabado y qué decisiones esperan | Un brief de 5 minutos | El brief que Ricardo recibe el viernes |
| Cada mes | Confirmar resultados, beneficios y la cartera de iniciativas | Un comité con la evidencia a mano | El comité del martes 12 de octubre, con Camila |
| Cada trimestre | Revisar objetivos, recursos y cuánto cambio cabe | Una revisión estratégica | El cierre del T3 define el presupuesto de cambio del T4 |

*Diagrama: **Cuatro ritmos.** Cuatro filas: por evento material (resolver una excepción urgente; aviso y objeto de decisión; ejemplo, los errores por unidades), semanal (desviaciones, bloqueos y decisiones; brief de 5 minutos; el viernes a Ricardo), mensual (resultados, beneficios y cartera; comité de desempeño; el 12 de octubre) y trimestral (objetivos, recursos y capacidad de cambio; revisión estratégica; el cierre del T3). Abajo: la cadencia es configurable y conserva lo que tiene una función clara.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/09-espacio-del-ejecutivo.html#09-diagrama-5))

Dos aclaraciones sobre la primera fila. Que haya una cadencia «por evento» no significa que Ricardo reciba todos los avisos: significa que lo que supera la autoridad de quien lo recibe, o la **materialidad** (*materiality*, qué tan grande debe ser algo para merecer la atención de ese rol) de su rol, le llega sin esperar al viernes. La excepción de las unidades se resolvió **sin un aviso aparte a Ricardo**: Sebastián la decidió dentro de su autoridad (DEC-COM-002) y Ricardo la vio en su brief semanal, con la línea del límite vulnerado y su corrección. Un incidente de seguridad o de datos, en cambio, sigue su protocolo y se comunica de inmediato, haya o no desviación del costo ([capítulo 6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html)).

La segunda es que la cadencia es **configurable**: cada empresa, y a veces cada resultado, ajusta los ritmos. Un resultado crítico con una meta cercana puede pasar a revisión semanal en el comité; uno estable, a mensual. En el mensual y el trimestral, el ciclo de objetivos (los OKR (*Objectives and Key Results*, objetivos y resultados clave), la revisión de metas y el comité) tiene su propia cadencia, que se detalla en [«Definir objetivos»](https://aaramirez.github.io/definicion-de-objetivos/13-el-ciclo-de-objetivos.html). Este curso no la repite: la toma como el calendario donde caen las decisiones del espacio.

## Eliminar las reuniones e informes que no tienen una decisión pendiente

Una cadencia nueva solo libera tiempo si se **quita** algo de la vieja. Camila y Ricardo revisaron su agenda de seguimiento de junio con una regla: se conserva lo que tiene una decisión pendiente o una función clara de cumplimiento, de coordinación o de aprendizaje; se quita lo demás.

Estas son las 14 horas de junio, en 13 bloques y en horas promedio por semana (las reuniones mensuales se reparten entre las semanas). Los bloques son 8 reuniones, que suman 9 horas, y 5 informes, que suman 5 horas. De ellos se conservan 5 bloques (5 horas) y se quitan 8 (9 horas):

| Se conserva (5 bloques, 5 h) | Tipo | Por qué |
|---|---|---|
| Comité de dirección semanal, 2 h | reunión | Decide lo que llega a la bandeja |
| Cierre mensual con finanzas, 1 h | reunión | Cumplimiento: cierre y validación de beneficios |
| Comité de desempeño, 0,5 h | reunión | La decisión mensual (ahora, DEC-COM-003) |
| Informes reglamentarios y de cumplimiento, 1 h | informe | Una obligación con plazo y formato fijados |
| Resumen semanal de la dirección, 0,5 h | informe | Se convierte en el brief |

| Se quita (8 bloques, 9 h) | Tipo | Por qué |
|---|---|---|
| Seguimiento de compras, 1,5 h | reunión | El estado está en el registro de resultados |
| Estado de los pilotos de IA, 1,5 h | reunión | Once pilotos abiertos y ninguno pide una decisión de Ricardo |
| Comité de ventas, 1 h | reunión | Su dueña decide dentro de su autoridad |
| Revisión de operaciones, 1 h | reunión | Su dueño decide dentro de su autoridad |
| Coordinación de proyectos, 0,5 h | reunión | Sin decisión pendiente |
| Informe mensual de gestión de 52 páginas, 2 h | informe | No pedía una sola decisión; lo reemplaza el brief |
| Reportes semanales de las áreas por correo, 1 h | informe | Repiten lo que ya muestra el espacio |
| Avisos sueltos del ERP, el BI y los asistentes, 0,5 h | informe | Los avisos se consolidan |

Las 9 horas que se quitan no son solo de reuniones: son 5,5 horas de reuniones y 3,5 de informes y avisos.

*Diagrama: **De 14 a 5 horas.** La agenda semanal de seguimiento de Ricardo en junio, en trece bloques que suman 14 horas (8 reuniones de 9 horas y 5 informes de 5 horas), y la de octubre, con los cinco bloques que se conservan (5 horas). Abajo, a la izquierda, lo que se conserva y por qué (comité de dirección 2 h, cierre con finanzas 1 h, informes reglamentarios 1 h, comité de desempeño 0,5 h, resumen semanal 0,5 h), y a la derecha los ocho bloques que se quitan, 9 horas (5,5 de reuniones y 3,5 de informes), porque no tenían una decisión pendiente.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/09-espacio-del-ejecutivo.html#09-diagrama-6))

Tres cuidados para que la regla no se vuelva un atajo:

- **No es esconder.** Lo que se quita de la agenda sigue disponible en el espacio. Ricardo puede abrir el estado de los pilotos de IA cuando quiera; lo que deja de hacer es dedicarle una hora a la semana a un estado que no cambia. «Disponible, no impuesto.»
- **No es dejar de oír.** Las revisiones de coordinación y de aprendizaje que tienen una función clara se mantienen, y también el contacto directo con la operación (las visitas a planta, las conversaciones con compradores), que ninguna pantalla reemplaza. Esa es una decisión que se toma a propósito, no una consecuencia.
- **Las horas liberadas no son un ahorro.** Las 9 horas por semana de Ricardo, unas 414 al año (46 semanas efectivas), son tiempo disponible de su agenda. Nadie deja de cobrar. El tiempo vale si se usa en algo que importa: es el mismo criterio con que el capítulo [12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html) distingue la **capacidad liberada** (*freed capacity*) del **ahorro contable** (*hard savings*).

La literatura de administración lleva años advirtiendo que las reuniones se acumulan sin que nadie las quite ([ejemplo: «Stop the Meeting Madness», *Harvard Business Review*, 2017](https://hbr.org/2017/07/stop-the-meeting-madness)). Lo que aquí se agrega es una regla simple para quitarlas: pregunta qué decisión espera, y si no hay respuesta, reemplázala por el brief. Y se mide: el tiempo de atención de la gerencia es uno de los indicadores del propio modelo ([capítulo 13](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html)).

> **Laboratorio interactivo: Agenda gerencial**
>
> Parte de la agenda de Ricardo en junio (14 horas por semana, en 13 bloques) y quita las reuniones y los informes que no tienen una decisión pendiente. Cada línea dice qué se decide ahí y a qué función responde. Mira cuántas horas libera la semana, si quitaste algo que tenía una obligación y si dejaste algo que no la tenía; compara después con la agenda de 5 horas que propone el modelo.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/09-espacio-del-ejecutivo.html#09-lab-2

## Construirlo sobre lo que ya existe (el tablero a fondo está en «Tableros de indicadores»)

El error más caro sería comprar una plataforma nueva para que Ricardo vea tres números. El espacio del ejecutivo del piloto no es un producto nuevo: se arma con lo que Alimentos Ejemplo ya tiene.

- **Los datos** vienen del ERP, conciliados con contabilidad, y de los registros del modelo (resultados, decisiones y beneficios).
- **La pantalla** son vistas del BI existente. **Tomás Quintero**, el analista de BI, ya había construido el tablero «Compras · material» de Sebastián ([«Tableros de indicadores»](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html)). El espacio de Ricardo es ese tablero más el portafolio, la bandeja y el brief. Las herramientas de BI traen la navegación hacia el detalle: por ejemplo, la función de «drillthrough» de Power BI, que abre una página de detalle desde un dato ([documentación](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-drillthrough)), o los vínculos entre tableros de Grafana ([guía de buenas prácticas](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/best-practices/)). Son ejemplos del mercado, a diciembre de 2026, no recomendaciones.
- **La consulta conversacional** es un asistente de IA con acceso a las fuentes autorizadas y con la obligación de citar. Se agrega después, cuando la base de conocimiento ([capítulo 8](https://aaramirez.github.io/gestion-por-resultados/08-informacion-en-capas.html)) ya funciona.

El plan del piloto lo respeta: la fase B, visibilidad (del 16 al 30 de julio de 2027), pone el registro de resultados, la ficha del indicador, el tablero y la bandeja, y el espacio de Ricardo son esas piezas en una sola pantalla. La plataforma compartida, con sus capas de identidad, datos y eventos, llega después, solo si el piloto lo justifica ([capítulo 15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html) y [capítulo 16](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html)). El tablero en sí, con sus principios de diseño, se explica en [«Tableros de indicadores»](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html).

Para ver que no hace falta mucho, la práctica arma un espacio mínimo con Python y una página HTML, sin servidores ni bases de datos.

### Práctica (en la terminal): Arma un espacio del ejecutivo mínimo con Python y un archivo de datos

Vas a escribir los resultados de Alimentos Ejemplo en un archivo YAML (*YAML Ain't Markup Language*, un formato de texto para datos) y a generar con Python una página HTML que muestra la decisión pendiente arriba, el portafolio con su progreso y, al abrir cada resultado, sus causas, decisiones, evidencia y actividades. Es la versión más pequeña del espacio. Necesitas Python 3 (los entornos virtuales se explican en [«Programación en Python»](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)). Los datos son sintéticos.

**Paso 1.** Guarda estos datos como `resultados.yml`, en una carpeta nueva:

```
actualizado: "4 oct 2027, 08:10"
cobertura: "3 de 3 regiones"
decisiones_pendientes:
  - id: DEC-COM-003
    pregunta: Ampliar o no el asistente de cotizaciones a los 20 compradores
    decide: Ricardo Benavides
    fecha: "martes 12 de octubre"
resultados:
  - id: OUT-COM-001
    nombre: Costo de material por caja (USD)
    dueno: Sebastián Prieto
    base: 13.50
    meta: 12.15
    actual: 13.05
    pronostico: 12.70
    intervalo_80: [12.45, 12.95]
    estado: En riesgo
    calidad: septiembre preliminar hasta el cierre contable
    causas:
      - Contratos de harinas firmados en junio, -0,20
      - Baja de precios de empaque e insumos secos, -0,09
      - Mezcla de productos, -0,08
      - Tipo de cambio, -0,05
      - Asistente de cotizaciones (estimación), -0,03
    decisiones:
      - DEC-COM-001 Autorizar el piloto (cerrada)
      - DEC-COM-002 Normalizar unidades y pausar la ampliación (cerrada)
      - DEC-COM-003 Ampliar o no el asistente (pendiente, 12 de octubre)
    evidencia:
      - "Observaciones mensuales: abril 13,48 a septiembre 13,05 (preliminar)"
      - "Precio del grupo piloto -4,0 % contra -2,0 % del grupo de comparación"
      - "Errores de comparación: 6 % en agosto, 1,0 % en septiembre (límite 2 %)"
    actividades:
      - Catálogo de unidades equivalentes
      - Calificar proveedores alternativos de harinas
      - Capacitación y acompañamiento
  - id: OUT-OPE-001
    nombre: OTIF de la empresa (%)
    dueno: Federico Lagos
    base: 88
    meta: 95
    actual: 90
    pronostico: 93
    intervalo_80: [91, 95]
    estado: En riesgo
    calidad: conciliado
  - id: OUT-OPE-002
    nombre: Quiebre de stock (% de líneas pedidas)
    dueno: Federico Lagos
    base: 4.0
    meta: 2.0
    actual: 3.4
    pronostico: 2.1
    intervalo_80: [1.8, 2.5]
    estado: En curso
    calidad: conciliado
```

**Paso 2.** Guarda este script como `generar_espacio.py`, en la misma carpeta:

```
import html
import yaml

with open("resultados.yml", encoding="utf-8") as f:
    datos = yaml.safe_load(f)

def coma(x, decimales=2):
    """Número con coma decimal; los enteros salen sin decimales."""
    if float(x) == int(x):
        return str(int(x))
    return f"{x:.{decimales}f}".replace(".", ",")

def progreso(r):
    """(base - actual) / (base - meta): sirve para resultados que suben y que bajan."""
    return (r["base"] - r["actual"]) / (r["base"] - r["meta"])

def lista(titulo, items):
    if not items:
        return ""
    lis = "".join(f"<li>{html.escape(i)}</li>" for i in items)
    return f"<h4>{titulo}</h4><ul>{lis}</ul>"

partes = []
for d in datos["decisiones_pendientes"]:
    partes.append(
        f"<section class='dec'><h2>Requiere mi decisión</h2><p><b>{html.escape(d['id'])}</b> · "
        f"{html.escape(d['pregunta'])}. Decide {html.escape(d['decide'])} el {html.escape(d['fecha'])}.</p></section>"
    )

partes.append("<h2>Portafolio de resultados</h2>")
for r in datos["resultados"]:
    p = progreso(r) * 100
    var = (r["actual"] - r["base"]) / r["base"] * 100
    lo, hi = r["intervalo_80"]
    cuerpo = (
        f"<p>Dueño: {html.escape(r['dueno'])}. Base {coma(r['base'])}, actual {coma(r['actual'])} "
        f"({coma(var, 1)} % frente a la base), meta {coma(r['meta'])}. Progreso: {coma(p, 1)} %.</p>"
        f"<p>Pronóstico: {coma(r['pronostico'])} (intervalo al 80 %: {coma(lo)} a {coma(hi)}). "
        f"Calidad del dato: {html.escape(r['calidad'])}.</p>"
        + lista("Causas", r.get("causas"))
        + lista("Decisiones", r.get("decisiones"))
        + lista("Evidencia", r.get("evidencia"))
        + lista("Actividades", r.get("actividades"))
    )
    partes.append(
        f"<details><summary><b>{html.escape(r['nombre'])}</b> · {coma(r['actual'])} · "
        f"<span class='estado'>{html.escape(r['estado'])}</span></summary>{cuerpo}</details>"
    )
    print(f"{r['id']}: progreso {coma(p, 1)} %, variacion {coma(var, 1)} %, estado {r['estado']}")

pie = f"Actualizado: {datos['actualizado']} · Cobertura: {datos['cobertura']}"
pagina = f"""<!DOCTYPE html>
<html lang="es"><head><meta charset="utf-8"><title>Espacio del ejecutivo</title>
<style>
body{{font:16px/1.5 system-ui,sans-serif;max-width:640px;margin:2rem auto;padding:0 1rem;color:#172036}}
details{{border:1px solid #d2d9e6;border-radius:8px;padding:.5rem .8rem;margin:.5rem 0}}
.dec{{border-left:5px solid #d4492f;padding-left:1rem;background:#fde7e1}}
.estado{{border:1px solid currentColor;border-radius:99px;padding:0 .5rem;font-size:.85rem}}
footer{{color:#56607a;font-size:.85rem;margin-top:1.5rem}}
</style></head><body>
<h1>Alimentos Ejemplo · Ricardo Benavides</h1>
{''.join(partes)}
<footer>{html.escape(pie)}</footer>
</body></html>"""

with open("espacio.html", "w", encoding="utf-8") as f:
    f.write(pagina)
print(f"Escrito espacio.html: {len(datos['resultados'])} resultados, "
      f"{len(datos['decisiones_pendientes'])} decision pendiente")
```

**Paso 3.** Crea un entorno virtual, instala la biblioteca para leer YAML y ejecuta el script:

```
# Windows
py -m venv venv-espacio
venv-espacio\Scripts\activate
python -m pip install pyyaml
python generar_espacio.py

# macOS y Linux
python3 -m venv venv-espacio
source venv-espacio/bin/activate
python -m pip install pyyaml
python generar_espacio.py
```

**Paso 4.** Abre la página que se generó:

```
# Windows
start espacio.html

# macOS
open espacio.html

# Linux
xdg-open espacio.html
```

**Paso 5.** Abre `resultados.yml`, cambia el valor `actual` del OTIF de 90 a 92, vuelve a ejecutar `python generar_espacio.py` y recarga la página.

**Qué observar:** el script imprime tres líneas con el progreso de cada resultado: 33,3 % para el costo de material (la misma cifra del capítulo 5: 13,50 a 13,05 sobre una distancia de 1,35), 28,6 % para el OTIF y 30,0 % para el quiebre de stock. Al abrir `espacio.html`, la decisión pendiente está arriba, cada resultado se despliega con un clic (la exposición progresiva, *progressive disclosure*, del capítulo 8, con una sola etiqueta de HTML) y el pie lleva la fecha y la cobertura. Al cambiar el OTIF a 92, su progreso sube a 57,1 %: la página se regenera desde los datos, no se edita a mano. Fíjate en lo que **falta** para ser un espacio de verdad: el estado se escribió a mano en el archivo en lugar de calcularse, no hay permisos por usuario ni historial. Esas piezas son las que la plataforma del capítulo 15 agrega.

> **En la práctica.** En el piloto de compras, Tomás Quintero publica el espacio de Ricardo como una página del BI existente. Los datos entran cada noche desde el ERP y desde los registros de resultados y de decisiones; el brief del viernes se genera de la misma base y llega por correo con el enlace a esa página. La región, el período y el escenario son filtros de la misma vista, y cada resultado enlaza a su ficha del indicador y al contrato. Sobre un tablero con ritmo y proyección, el curso [«Artefactos interactivos en Claude»](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html) muestra cómo se arma uno con una herramienta de IA. Lo que no se compra para esto es otra aplicación: se reutiliza la que ya se usa para el tablero.

La idea clave: **La gerencia ve lo que importa e interviene cuando corresponde; el resto está disponible, no impuesto.**

### Pruébate

- **¿Qué pregunta contesta la primera pantalla de un espacio del ejecutivo y qué pregunta no contesta?**
  Respuesta: Contesta «¿cómo vamos y qué decido?», organizada por resultados, decisiones y excepciones. No contesta «¿qué aplicación abro?» ni «¿qué tareas tengo?»: esas quedan un clic más abajo.
- **¿Cuáles son las cinco funciones mínimas del espacio del ejecutivo?**
  Respuesta: Portafolio de resultados, bandeja de decisiones, excepciones y cambios materiales, navegación hasta la evidencia y consulta conversacional con fuentes verificables.
- **El portafolio de Ricardo muestra «Costo de material −3,3 %» y una diapositiva de Compras decía «−6 %». ¿Por qué no coinciden?**
  Respuesta: Miden cosas distintas: el −6 % es el ahorro negociado contra la primera cotización de cada compra; el −3,3 % es el costo por caja contra la base de 2026 (13,50 a 13,05), la cifra de la meta. Otra base y otro alcance.
- **¿Qué tres datos de confianza lleva cada tarjeta, además del valor y el estado?**
  Respuesta: La fecha de actualización, la cobertura (qué parte de la empresa o de los casos entra) y la calidad del dato (conciliado, preliminar o con un problema conocido).
- **La región Sur no reporta datos hace tres días. ¿Qué estado muestra el OTIF?**
  Respuesta: «Evidencia insuficiente»: no se calcula un estado ni se pinta de verde. Sin cobertura completa no hay base para decir que va bien.
- **¿Por qué se quita una reunión que no tiene decisión pendiente y se conserva el cierre mensual con finanzas?**
  Respuesta: Porque la regla conserva lo que tiene una decisión pendiente o una función clara de cumplimiento, de coordinación o de aprendizaje. El cierre y la validación de beneficios son cumplimiento.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un cuadro de mando integral (*Balanced Scorecard*) y en qué se parece y en qué se diferencia de un espacio por resultados?
   Pista: busca «Kaplan Norton balanced scorecard».
2. ¿Qué es la «conciliación» contable de una cifra y por qué una cifra preliminar puede cambiar al cerrar el mes?
   Pista: busca «conciliación contable cierre mensual».
3. ¿Qué es un intervalo de pronóstico (*forecast interval*) y qué significa que sea «al 80 %»?
   Pista: busca «prediction interval 80% explained».
4. ¿Qué es la «gerencia por recorrido» (*gemba walk*) y por qué algunas empresas insisten en ver la operación con sus propios ojos?
   Pista: busca «gemba walk».
5. ¿Qué dimensiones suele medir la calidad de un dato (por ejemplo, completitud, exactitud y oportunidad) y cómo se resume en una nota?
   Pista: busca «data quality dimensions».

### Para saber más

- [Shneiderman: The Eyes Have It, 1996](https://www.cs.umd.edu/~ben/papers/Shneiderman1996eyes.pdf) · artículo
- [Nielsen Norman Group: Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/) · artículo
- [Microsoft: drillthrough en Power BI](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-drillthrough) · documentación
- [Grafana: buenas prácticas de tableros](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/best-practices/) · documentación
- [Harvard Business Review: Stop the Meeting Madness](https://hbr.org/2017/07/stop-the-meeting-madness) · artículo
- [Tableros de indicadores: principios de diseño](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html) · curso
- [Definir objetivos: el ciclo de objetivos](https://aaramirez.github.io/definicion-de-objetivos/13-el-ciclo-de-objetivos.html) · curso
