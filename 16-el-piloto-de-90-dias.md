---
titulo: "El piloto de noventa días: compras de punta a punta"
curso: "Gestión por resultados con IA"
posicion: "Capítulo 16 de 16"
url: https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El piloto de noventa días: compras de punta a punta

*El martes 28 de septiembre de 2027, día 90 del piloto, Camila Rojas pone sobre la mesa nueve criterios de aceptación y una pregunta para el comité del 12 de octubre: ¿Alimentos Ejemplo amplía el asistente de cotizaciones a los 20 compradores, lo ajusta o lo detiene? Este capítulo reúne todo el curso en un solo caso: los ocho pasos de compras, la excepción que casi lo frena, las fases del plan, el producto mínimo de seis piezas, lo que se deja fuera a propósito, los nueve criterios y la decisión que sostiene la evidencia, los riesgos del modelo y los diez principios que no se negocian. Harás dos laboratorios y una práctica con Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html.

El martes 28 de septiembre de 2027 es el día 90 del piloto de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados de un país latinoamericano. Tres meses antes, el lunes 7 de junio, **Ricardo Benavides**, el director general, había pedido, en plena era de la IA (inteligencia artificial), «dejar de recibir informes de cincuenta páginas», y le había encargado a **Camila Rojas**, de control de gestión, un modelo por resultados. Hoy Camila no trae un informe (los datos salen del ERP, *Enterprise Resource Planning*, el sistema donde se llevan las compras, el inventario y la contabilidad, y del BI, *Business Intelligence*, la inteligencia de negocios de la empresa): trae una hoja con nueve filas y una pregunta con fecha. El martes 12 de octubre, en el comité de desempeño, Ricardo decidirá si el asistente de cotizaciones pasa de 10 a los 20 compradores de Sebastián Prieto.

La historia ocurre en 2027, y como hoy es diciembre de 2026, es **ficción**: las personas, las cifras y las fechas son inventadas para enseñar, y lo que se dice de métodos y herramientas lleva su fuente. Este es el último capítulo y no enseña un concepto nuevo: junta los quince anteriores en un recorrido de punta a punta. Cada paso enlaza al capítulo que lo explica a fondo. Un aviso conocido: los nombres del modelo (las seis fábricas, el contrato de resultados, el objeto de decisión) son **convenciones de una propuesta**, no normas universales.

## El caso de compras: ocho pasos, de descubrir a mejorar

> **Imagínalo así.** Un ensayo general de teatro. Antes del estreno, la compañía no compra el teatro ni contrata a todo el elenco: monta la obra completa, de principio a fin, con un público pequeño, y mira qué falla. Con el ensayo se aprende si la obra funciona, no si es perfecta. El piloto de compras es ese ensayo del modelo de gestión por resultados: un solo proceso, con todas las piezas funcionando, con un público acotado y con un final en el que alguien decide si se estrena.

El caso integral de compras tiene ocho pasos. Cada uno lo hace una fábrica del modelo, y cada uno deja una evidencia:

*Diagrama: **Los ocho pasos del caso de compras.** En dos filas de cuatro: descubrir (fábrica de descubrimiento), decidir, construir, adoptar, ejecutar, medir, validar y mejorar. Cada caja trae la fábrica o el equipo responsable y la evidencia que deja: 1,5 horas por solicitud como línea base, DEC-COM-001 aprobada el 25 de junio, el asistente integrado al ERP, 4 y luego 10 compradores, comparaciones con traza, 13,05 USD por caja y estado «En riesgo», la validación de Valeria el 8 de octubre y un catálogo de unidades que baja los errores de 6 % a 1,0 %.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html#16-diagrama-2))

1. **Descubrir** ([capítulo 10](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html)). Del 15 al 18 de junio, el descubrimiento mide el proceso: los 20 compradores comparan cotizaciones a mano en una planilla, tardan **1,5 horas por solicitud** y atienden unas **400 solicitudes al mes** (1.200 en el trimestre de marzo a mayo de 2027: la línea base). Salen tres propuestas: un asistente integrado al ERP, una aplicación independiente y cambiar el procedimiento con una plantilla única de cotización, sin software.
2. **Decidir** ([capítulo 7](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html)). El lunes 21 de junio, Sebastián propone la decisión **DEC-COM-001**, «autorizar el piloto de comparación asistida de cotizaciones», con cuatro alternativas (mantener el proceso, integrar la asistencia en el flujo de compras del ERP, que es la recomendada, crear una aplicación independiente o cambiar solo el procedimiento) y un presupuesto de **US$24.000**: 4.000 de uso del modelo y licencias, 14.000 de integración con el ERP y 6.000 de capacitación y acompañamiento. El viernes 25, Ricardo la aprueba como patrocinador: cuatro días de tiempo hasta la decisión.
3. **Construir** ([capítulo 10](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html), y a fondo en [«Fábricas de software»](https://aaramirez.github.io/fabricas-de-software/01-de-generar-codigo-a-fabricar.html)). La fábrica de software entrega una capacidad, no una aplicación más: el asistente, integrado al flujo de compras del ERP, con un dueño de producto, Ricardo Sandoval.
4. **Adoptar** ([capítulo 11](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html)). El despliegue no es «a todos el lunes»: 4 compradores (20 %) desde el 2 de agosto y 10 (50 %) desde el 16 de agosto. Al día 90, de los 10 habilitados, 7 lo incorporaron al flujo.
5. **Ejecutar** ([capítulo 14](https://aaramirez.github.io/gestion-por-resultados/14-agentes-y-autonomia.html)). Compras y el asistente comparan cotizaciones con traza. El asistente consulta, compara, recomienda, prepara borradores y envía pedidos de cotización a proveedores ya homologados; no aprueba órdenes ni cambia contratos.
6. **Medir** ([capítulo 5](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html)). El costo de material baja de 13,50 a 13,16 en agosto y a **13,05** en septiembre (lectura preliminar hasta el cierre contable): un progreso de 33,3 % contra 51,9 % esperado, un pronóstico a diciembre de 12,70 con intervalo del 80 % de 12,45 a 12,95, y el estado «En riesgo».
7. **Validar** ([capítulo 12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html)). Valeria Saavedra valida cada beneficio antes de contarlo. De los 0,45 USD que bajó el costo por caja, el asistente explica 0,03: lo demás es de los contratos de harinas firmados en junio (−0,20), la mezcla de productos (−0,08), el tipo de cambio (−0,05) y los precios de mercado del empaque y los insumos secos (−0,09).
8. **Mejorar** ([capítulo 13](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html)). La excepción de agosto deja una lección que se vuelve proceso: el catálogo de unidades equivalentes.

Lo que el piloto comprobó, y lo que no, conviene decirlo sin adornos. Con el asistente se adjudicaron **US$480.000** en compras de las categorías del piloto durante los días 33 a 90; el precio comparable cayó **4,0 %** en el grupo piloto y **2,0 %** en un grupo de comparación de compradores sin el asistente, de modo que lo atribuible es **2,0 puntos porcentuales: US$9.600** de ahorro contable, con confianza media. Sebastián reclamaba 4,0 % (US$19.200: «el asistente ahorró todo»), pero la mitad de esa baja también ocurrió donde no había asistente. Contra los **US$24.000** del piloto, el beneficio neto del periodo es de −US$14.400 (un retorno de −60 %): el piloto no se paga en 90 días. La **capacidad liberada** son 224 horas (siete compradores, 4 horas por semana, 8 semanas), un valor equivalente de US$5.600 que **no es ahorro**, porque nadie dejó de cobrar; esas horas se usan en calificar proveedores alternativos de harinas, de 2 a 5. Y la proyección anual con los 20 compradores es una **estimación**, no un beneficio realizado: US$9 M de compras en estas categorías × 70 % de penetración × 2,0 % = US$126.000 al año, contra un costo recurrente de US$30.000. El [capítulo 12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html) desarrolla cada cuenta.

## La excepción del piloto: sube el uso y también los errores

En la semana del lunes 16 al domingo 22 de agosto (días 47 a 53) todo parecía ir bien por el lado equivocado: la **penetración del flujo** subió porque el grupo habilitado pasó de 4 a 10 compradores, y con ella subieron los **errores de comparación**. De 150 comparaciones, 9 eran erróneas: **6 %**, contra un límite de **2 %** fijado en el contrato. La causa era sencilla y muy humana: **unidades distintas**. En las harinas, una cotización venía en kilos y otra en sacos de 25 kg; en el film de empaque, una en rollos y otra en metros. El asistente comparaba el número como si fuera lo mismo.

*Diagrama: **La excepción, paso a paso.** A la izquierda, seis cajas en orden: en los días 47 a 53 sube el uso y los errores llegan a 6 % (9 de 150); el día 51 se detecta la excepción y el estado pasa a «Desviado»; la plataforma suspende la ampliación y propone la corrección; el día 54 Sebastián aprueba DEC-COM-002; el día 58 sale la corrección; en septiembre los errores bajan a 1,0 %. A la derecha, dos barras de errores (6,0 % en la semana de la excepción, 1,0 % en septiembre) contra el límite de 2 %.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html#16-diagrama-3))

Esto es lo que hizo la plataforma, y lo que no:

- **No declaró éxito por el aumento de uso.** El estado de un resultado no depende de cuántos usan la herramienta, sino de lo que ocurre con el resultado y sus límites. El viernes 20 de agosto (día 51) se emite `exception.detected` y el estado del resultado pasa a **«Desviado»** por un límite vulnerado (los eventos y el estado se explican en el [capítulo 15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html) y en el [capítulo 5](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html)).
- **Suspendió la ampliación**, como dice la política del contrato: sin que nadie tuviera que pedirlo, la generalización a 20 compradores, prevista para el 30 de agosto, quedó en pausa, y propuso la corrección (normalizar las unidades).
- **No inundó a nadie de avisos.** En esa misma semana, todos los canales (ERP, BI, correos de las áreas, tablero y asistentes) produjeron **23 avisos que eran 6 problemas distintos**; de ellos, dos pedían una decisión (la de unidades, de Sebastián, y una de despacho, de Federico Lagos) y **ninguno pedía una de Ricardo** ([capítulo 6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html)).
- **Escaló a quien correspondía.** El lunes 23 de agosto (día 54), Sebastián aprueba **DEC-COM-002**, «normalizar las unidades y pausar la ampliación». Está dentro de su autoridad: Ricardo no recibe un aviso aparte y lo ve en su brief semanal.
- **Cerró el ciclo.** Diana Cuevas, analista de datos maestros, carga el **catálogo de unidades equivalentes** y la corrección sale el viernes 27 de agosto (día 58). Del 20 al 27 de agosto el estado fue «Desviado»; al corregirse, volvió a «En riesgo». En septiembre, los errores bajan a **1,0 %**.

La excepción es el mejor argumento a favor del piloto: un error que en una empresa sin límites ni gestión por excepción habría seguido meses, aquí se detectó a los pocos días de empezar la semana crítica, se corrigió en una semana y quedó convertido en una mejora permanente. Con 10 compradores, el costo fue pequeño; con 20, habría sido mayor.

## Las fases: de la alineación a la optimización

El piloto va del **jueves 1 de julio (día 1) al martes 28 de septiembre de 2027 (día 90)**. Se divide en cuatro fases con un entregable y un criterio de avance cada una; después vienen otras dos, sujetas a lo que se decida. El horizonte de 90 días es una **hipótesis de planificación, no una promesa**: depende de que haya acceso a datos, responsables, recursos, riesgo aceptable e integraciones.

| Fase | Días y fechas | Qué entrega | Criterio para avanzar |
|---|---|---|---|
| **A. Alineación** | 1 a 15 (1–15 jul) | Proceso elegido, patrocinador, árbol parcial, contrato y línea base. El 15 de julio, Sebastián acepta OUT-COM-001 v1 | Hay dueño y datos autorizados |
| **B. Visibilidad** | 16 a 30 (16–30 jul) | Registro de resultados, ficha del indicador, tablero y bandeja de decisiones | Las cifras se reconcilian y se pueden rastrear |
| **C. Ejecución piloto** | 31 a 60 (31 jul–29 ago) | El asistente integrado, agentes acotados, el piloto y la telemetría | Calidad, seguridad y adopción aceptables |
| **D. Verificación** | 61 a 90 (30 ago–28 sep) | Comparación contra el grupo de comparación, beneficios, excepciones, lecciones y la propuesta de decisión | Evidencia suficiente, o un plan explícito para obtenerla |
| **E. Escalamiento** | Meses 4 a 6, si se decide | Más procesos y compradores, catálogo, eventos y reutilización | Valor comprobado y capacidad de absorción |
| **F. Optimización** | Del mes 7, orientativo | Mejora continua de procesos, agentes y cartera | Desempeño sostenido y revisión de riesgos |

El despliegue de la fase C es por etapas con nombre, no por porcentajes: con 20 compradores, «5 % del equipo» sería un solo comprador. Los días 31 y 32 son la validación técnica; el lunes 2 de agosto (día 33) empiezan 4 compradores (20 %); el lunes 16 (día 47), 10 (50 %); la generalización a los 20, prevista para el lunes 30 de agosto (día 61), queda en pausa por la excepción, y se decide el 12 de octubre.

*Diagrama: **Las fases del piloto en el calendario.** Una barra por fase (A a D) sobre los 90 días, con ocho hitos numerados: el contrato aceptado (15 de julio), los 4 y 10 compradores (2 y 16 de agosto), la excepción detectada (20 de agosto), DEC-COM-002 (23 de agosto), la corrección (27 de agosto), el brief del día 90 (28 de septiembre) y la decisión del 12 de octubre. Debajo, las fases E y F, con borde punteado porque dependen de esa decisión.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html#16-diagrama-1))

> **Laboratorio interactivo: El piloto semana a semana**
>
> Arrastra el día (o usa «Una semana más») y mira el estado del resultado, las excepciones, las decisiones y los beneficios validados. Detente en los días 47 a 51: los errores ya subieron pero la excepción aún no se detecta; en el 51 el estado cambia a «Desviado». Sigue hasta el día 59, cuando el estado vuelve a «En riesgo», y termina en el día 90. Fíjate en la última tarjeta: al día 90 hay beneficios propuestos, pero ninguno validado todavía.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html#16-lab-1

## El producto mínimo: seis piezas y un agente

El **producto mínimo viable** (*MVP*, *Minimum Viable Product*) es la versión más pequeña de algo que permite aprender si funciona; la expresión se popularizó en el mundo de las empresas nuevas, y su origen se atribuye a Frank Robinson, en 2001 ([resumen en Wikipedia](https://en.wikipedia.org/wiki/Minimum_viable_product)). Aquí el MVP no es una aplicación: es el **mínimo sistema capaz de verificar valor**. Tiene seis piezas:

1. **Registro de resultados**: donde viven el contrato OUT-COM-001, su dueño, su meta y sus límites ([capítulo 4](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html)).
2. **Diccionario de indicadores**: la ficha de cada indicador, con su fuente, su unidad y su frecuencia; el del costo de material es `KPI.PROCUREMENT.MATERIAL_UNIT_COST` (a fondo en [«Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/03-la-ficha-tecnica.html)).
3. **Ingesta de observaciones**: los valores mensuales que llegan del ERP ya conciliado con contabilidad, con su fecha y su calidad.
4. **Tablero de resultados**: el que arma Tomás Quintero sobre el BI existente, con estado, pronóstico, excepciones y evidencia insuficiente ([capítulo 9](https://aaramirez.github.io/gestion-por-resultados/09-espacio-del-ejecutivo.html)).
5. **Bandeja de decisiones**: cada excepción material convertida en una decisión con alternativas y autoridad ([capítulo 7](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html)).
6. **Registro de beneficios**: tipo, método, confianza, dueño y validador de cada beneficio ([capítulo 12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html)).

A ellas se suma **un agente de brief** con acceso de solo lectura, que escribe el resumen del resultado con el estándar del [capítulo 8](https://aaramirez.github.io/gestion-por-resultados/08-informacion-en-capas.html), y **un flujo de aprobación** para las decisiones. Se integra un proceso existente (compras) antes de construir un espacio del ejecutivo completo. La plataforma que sostiene estas piezas es la del [capítulo 15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html), y empieza con lo que ya existe.

## Lo que no entra al principio

La parte más difícil de un mínimo es lo que se deja afuera. Tres cosas quedan fuera a propósito:

- **Una red de agentes autónomos.** Con un asistente que llega hasta el nivel A3 (enviar pedidos de cotización a proveedores ya homologados, algo reversible que no compromete gasto), el piloto no necesita agentes que se coordinen y operen solos. La escalera de autonomía y por qué se sube de a un peldaño están en el [capítulo 14](https://aaramirez.github.io/gestion-por-resultados/14-agentes-y-autonomia.html).
- **Reemplazar el ERP.** El ERP es la fuente del costo y de las cotizaciones; el modelo lo integra y lo lee, no lo sustituye. Cambiar el ERP es otro proyecto, con otro riesgo.
- **Decisiones irreversibles automatizadas.** Aprobar órdenes, cambiar contratos o dar de alta proveedores sigue siendo humano, con la autoridad por monto: el comprador hasta US$5.000, Sebastián hasta US$50.000, Valeria hasta US$250.000 y, por encima, Ricardo Benavides.

Tampoco entran, al principio, ponderaciones financieras universales (un puntaje único que valga para toda la empresa) ni un catálogo exhaustivo de todas las capacidades de la empresa: ambos se construyen cuando hay más de un proceso que los necesite.

*Diagrama: **El producto mínimo del piloto.** A la izquierda, las seis piezas en dos columnas (registro de resultados, diccionario de indicadores, ingesta de observaciones, tablero de resultados, bandeja de decisiones y registro de beneficios), con una caja debajo para el agente de brief de solo lectura y el flujo de aprobación. A la derecha, con borde punteado, lo que no entra al principio: agentes autónomos en red, reemplazar el ERP y decisiones irreversibles automatizadas.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html#16-diagrama-4))

## Los nueve criterios de aceptación y la decisión de ampliar, ajustar o detener

El piloto no termina «cuando se acaba el tiempo»: termina con una decisión que se pueda sostener con evidencia. Para eso el modelo fija nueve criterios, escritos antes de empezar. Al día 90, así están:

| # | Criterio | Evidencia al día 90 | Estado |
|---|---|---|---|
| 1 | Cada resultado activo tiene dueño, línea base, meta, fuente, fecha y límites | OUT-COM-001 v1, aceptado el 15 de julio | Cumple |
| 2 | Los indicadores se reconcilian con sus fuentes y muestran su actualización | Reconciliado hasta agosto; septiembre (13,05) es preliminar | Parcial |
| 3 | El tablero distingue resultados, pronósticos, excepciones y evidencia insuficiente | Los seis estados y el pronóstico de 12,70 | Cumple |
| 4 | Una excepción genera una decisión trazable, sin avisos duplicados | DEC-COM-002; 23 avisos, 6 problemas | Cumple |
| 5 | La ejecución respeta permisos y límites; se prueban la reversión y el escalamiento | Ampliación suspendida al detectar; decisión en 1 día hábil | Cumple |
| 6 | La adopción se mide con casos reales del proceso, no con accesos | 124 de 200 casos (62 %); 60 en la planilla (30 %) | Cumple |
| 7 | El beneficio se valida o se declara explícitamente «no verificable todavía» | Propuestos; Valeria los valida el 8 de octubre | Parcial |
| 8 | El ejecutivo identifica situación, impacto y decisión sin leer la documentación | El brief de 30 segundos del día 90 | Cumple |
| 9 | Los resultados sustentan una decisión de ampliar, ajustar o detener | Siete cumplen y dos son parciales | Cumple |

*Diagrama: **Los nueve criterios al día 90.** Una cuadrícula de 3 por 3 con cada criterio y su estado, siempre con texto además del color: siete cumplen (en verde) y dos son parciales (en ocre): el criterio 2, porque septiembre es preliminar hasta el cierre contable, y el 7, porque Valeria valida el 8 de octubre. Debajo, la decisión que sostiene la evidencia: DEC-COM-003, ampliar con condiciones.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html#16-diagrama-5))

Los dos «parcial» tienen una explicación y una fecha: la contabilidad cierra septiembre unos nueve días hábiles después de terminado el mes, y Valeria valida el viernes 8 de octubre. No son fallas del piloto; son evidencia que todavía no llegó, y el criterio 7 pide exactamente eso: validar o declarar que aún no se puede.

La decisión se toma con una regla simple, que depende de qué tan graves sean las brechas. **Ampliar** si los nueve criterios se cumplen. **Ampliar con condiciones** si ninguno falla pero hay evidencia parcial: se avanza, y se fija qué hay que verificar. **Ajustar** si alguno no se cumple: se corrige y se vuelve a medir antes de ampliar. **Detener** si falla un criterio de control (el de la excepción o el de límites y permisos) o si fallan varios a la vez. Esta regla es una simplificación del curso; la empresa define la suya, siempre por escrito y antes de mirar los datos.

> **Laboratorio interactivo: ¿Ampliar, ajustar o detener?**
>
> Parte de la evidencia del día 90 (siete criterios cumplen y dos son parciales) y mira qué decisión la sostiene. Después cambia las cosas que podrían haber salido distinto: sube los errores de comparación por encima de 2 % y mira qué pasa con el criterio de límites; elige que Valeria rechace el beneficio; pulsa un criterio para cambiar su estado. Observa cuándo la decisión pasa de «ampliar con condiciones» a «ajustar» y a «detener».
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html#16-lab-2

El martes 12 de octubre, en el comité de desempeño, Ricardo Benavides decide **DEC-COM-003: ampliar con condiciones** a los 20 compradores. Las condiciones son dos: que los errores de comparación se mantengan por debajo de 2 % durante cuatro semanas seguidas con el grupo ampliado (en septiembre, con los 10 compradores, ya lo cumplían), y que Valeria Saavedra valide el beneficio en su revisión trimestral. Si los errores vuelven a pasar el límite, el mecanismo de la excepción vuelve a suspender la ampliación; no hace falta convencer a nadie.

### Práctica (en la terminal): Evaluar en Python los nueve criterios y la regla de decisión del día 90

Vas a ejecutar un script que calcula el promedio semanal de errores de comparación de una serie sintética, cuenta cuántas semanas seguidas quedaron por debajo del límite de 2 %, anota el estado de los nueve criterios y aplica la regla de decisión. Necesitas Python 3 y no hay que instalar nada. Crea su propio entorno virtual; se explica en [«Programación en Python»](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html). Un comando por línea.

```
# Windows
py -m venv venv-piloto
venv-piloto\Scripts\activate

# macOS y Linux
python3 -m venv venv-piloto
source venv-piloto/bin/activate
```

Guarda este script como `decision_dia_90.py`:

```
LIMITE = 2.0  # % de errores de comparación permitido

# Errores de comparación del asistente por semana de inicio: (errores, comparaciones)
SEMANAS = [
    ("2 ago", 1, 80),
    ("9 ago", 1, 90),
    ("16 ago", 9, 150),
    ("23 ago", 5, 160),
    ("30 ago", 3, 170),
    ("6 sep", 2, 170),
    ("13 sep", 1, 160),
    ("20 sep", 2, 170),
]

def pct(errores, total):
    return 100 * errores / total

def coma(x):
    return f"{x + 1e-9:.1f}".replace(".", ",")

# 1. Errores semanales
semanas = [pct(e, t) for _, e, t in SEMANAS]
print("Errores por semana (%):", ", ".join(coma(s) for s in semanas))
sep = SEMANAS[-3:]
print("Septiembre (semanas del 6, 13 y 20):", coma(pct(sum(e for _, e, _ in sep), sum(t for _, _, t in sep))), "%")

seguidas = 0
for s in reversed(semanas):
    if s < LIMITE:
        seguidas += 1
    else:
        break
print(f"Semanas seguidas por debajo del límite al día 90: {seguidas}")

# 2. Los nueve criterios al día 90: 0 cumple, 1 parcial, 2 no cumple
criterios = {
    1: ("Cada resultado, contratado", 0),
    2: ("Indicadores reconciliados", 1),      # septiembre es preliminar
    3: ("Tablero con evidencia", 0),
    4: ("Excepción convertida en decisión", 0),
    5: ("Permisos, límites y reversión", 0 if semanas[-1] < LIMITE else 2),
    6: ("Adopción por casos reales", 0),
    7: ("Beneficio validado", 1),             # Valeria valida el 8 de octubre
    8: ("Un brief que se entiende", 0),
    9: ("Evidencia para decidir", 0),
}
NOMBRE = {0: "cumple", 1: "parcial", 2: "no cumple"}
for k, (nombre, estado) in criterios.items():
    print(f"{k}. {nombre}: {NOMBRE[estado]}")

# 3. La regla de decisión
estados = [e for _, e in criterios.values()]
no, parcial = estados.count(2), estados.count(1)
if criterios[4][1] == 2 or criterios[5][1] == 2 or no >= 3:
    decision = "detener"
elif no > 0:
    decision = "ajustar"
elif parcial > 0:
    decision = "ampliar con condiciones"
else:
    decision = "ampliar"
print(f"\n{9 - no - parcial} cumplen, {parcial} parciales, {no} no cumplen -> {decision}")
```

```
# Windows
python decision_dia_90.py

# macOS y Linux
python3 decision_dia_90.py
```

1. Compara lo que imprime con la salida de abajo.
2. Cambia el estado del criterio 2 a `2` (no cumple) y vuelve a ejecutar.
3. En `SEMANAS`, cambia los errores de la última semana, `("20 sep", 2, 170)`, de `2` a `5` (2,9 %) y ejecuta de nuevo.

```
Errores por semana (%): 1,3, 1,1, 6,0, 3,1, 1,8, 1,2, 0,6, 1,2
Septiembre (semanas del 6, 13 y 20): 1,0 %
Semanas seguidas por debajo del límite al día 90: 4
1. Cada resultado, contratado: cumple
2. Indicadores reconciliados: parcial
3. Tablero con evidencia: cumple
4. Excepción convertida en decisión: cumple
5. Permisos, límites y reversión: cumple
6. Adopción por casos reales: cumple
7. Beneficio validado: parcial
8. Un brief que se entiende: cumple
9. Evidencia para decidir: cumple

7 cumplen, 2 parciales, 0 no cumplen -> ampliar con condiciones
```

**Qué observar:** los errores por semana muestran la excepción (6,0 % en la semana del 16 de agosto y 3,1 % en la siguiente) y la recuperación (1,8 % desde la semana del 30 de agosto y 1,0 % en septiembre); la última cuenta da cuatro semanas seguidas por debajo del límite. Con los siete criterios que cumplen y los dos parciales, la regla da «ampliar con condiciones», la decisión del 12 de octubre. En el paso 2, un criterio que no se cumple cambia la decisión a «ajustar». En el paso 3, si la última semana cerrara con 5 errores (2,9 %), el criterio de límites falla y la decisión pasa a «detener»: la regla no mira el entusiasmo del equipo, mira la evidencia. Los datos son sintéticos; la serie semanal es la misma del laboratorio y del capítulo 6.

## Los riesgos del modelo y cómo se mitigan

Un modelo de gestión también tiene riesgos, y el piloto es el momento de verlos pasar en pequeño. Estos son los diez del modelo, con lo que ya apareció en la historia:

| Riesgo | Cómo se presentó o se presentaría | Mitigación |
|---|---|---|
| Optimizar una métrica a costa del sistema | Un equipo mejora su cifra y empeora la de otro: la ley de Goodhart | Límites, indicadores balanceados y revisión de incentivos ([capítulo 3](https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html)) |
| Confundir correlación con valor atribuible | Sebastián cuenta como del asistente toda la baja de 4,0 % | Línea base, grupo de comparación y validación independiente ([capítulo 12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html)) |
| Automatizar decisiones fuera de autoridad | Un asistente aprueba una orden que no podía | Política por acción, aprobación por monto y auditoría ([capítulo 14](https://aaramirez.github.io/gestion-por-resultados/14-agentes-y-autonomia.html)) |
| Ocultar información crítica en un resumen | El brief de 30 segundos omite el límite vulnerado | Materialidad, fuentes y escalamiento obligatorio ([capítulo 8](https://aaramirez.github.io/gestion-por-resultados/08-informacion-en-capas.html)) |
| Datos deficientes o desactualizados | Septiembre solo es una lectura preliminar | Contratos de datos, estado «evidencia insuficiente» y conciliación |
| Sobrecarga de herramientas y cambios | El portal de proveedores de TI (tecnología de la información) llevaría la saturación del equipo al 120 % y pasa al T4 | Reutilizar, integrar y respetar el presupuesto de cambio ([capítulo 11](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html)) |
| Vigilancia excesiva | Medir a cada comprador en lugar de medir el proceso | Agregación y minimización; límites que fija la gerencia de personas ([capítulo 13](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html)) |
| Dependencia de agentes o proveedores | El asistente depende de un solo modelo o de una sola empresa | Interfaces estándar, evaluaciones y alternativas |
| Fábricas convertidas en silos | Cada fábrica se da por exitosa con su propia métrica | Un dueño del resultado que cruza las fábricas ([capítulo 3](https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html)) |
| Proliferación de indicadores | Cada área pide el suyo y nadie los retira | Elegir cada indicador por la decisión que sostiene y retirar el que no sirve |

El primero tiene nombre propio: la **ley de Goodhart** dice, en la formulación popular que Marilyn Strathern recogió en 1997, que cuando una medida se convierte en una meta deja de ser una buena medida; la idea original de Charles Goodhart es de 1975 y habla de política monetaria ([resumen y fuentes](https://en.wikipedia.org/wiki/Goodhart%27s_law)). Es la razón de que el modelo exija **límites** junto a cada meta, y de que el tema se trabaje en [«Definir objetivos»](https://aaramirez.github.io/definicion-de-objetivos/03-cuando-las-metas-hacen-dano.html).

## Los diez principios que no se negocian

Si hubiera que borrar todo lo demás, estos diez quedan. Cada uno resume un capítulo, y cada uno apareció en el piloto:

1. **Resultados antes que actividades.** Todo esfuerzo material se conecta con una necesidad o una obligación legítima ([capítulos 1 y 2](https://aaramirez.github.io/gestion-por-resultados/02-el-resultado-como-unidad.html)). El piloto no midió cuántos informes se hicieron, sino el costo por caja.
2. **Capacidades antes que aplicaciones.** Integrar y reutilizar antes de crear interfaces nuevas ([capítulo 10](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html)). El asistente vive dentro del flujo del ERP.
3. **Comprensión antes que documentos.** Información en capas y orientada a la decisión ([capítulo 8](https://aaramirez.github.io/gestion-por-resultados/08-informacion-en-capas.html)). De 52 páginas a un brief de 30 segundos.
4. **Adopción antes que expansión.** Se comprueba la incorporación al proceso antes de escalar ([capítulo 11](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html)). Por eso 4, luego 10, y la pausa.
5. **Evidencia antes que afirmaciones.** Se distingue la actividad, el uso, el resultado y el impacto ([capítulo 12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html)). 2,0 pp, no 4,0.
6. **Autonomía con responsabilidad.** Se delega el cómo, se conserva la autoridad y la rendición de cuentas ([capítulo 14](https://aaramirez.github.io/gestion-por-resultados/14-agentes-y-autonomia.html)).
7. **Gestión por excepción.** La atención es proporcional al impacto y al riesgo ([capítulo 6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html)). En junio Ricardo recibía 140 avisos por semana; en la semana de la excepción, ninguno de los 23 avisos pedía su decisión.
8. **Aprendizaje verificable.** Cada mejora se contrasta con resultados y límites ([capítulo 13](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html)). El catálogo de unidades.
9. **Gobernanza desde el diseño.** La seguridad, la privacidad, la calidad y la continuidad son condiciones de operación, no un paso final ([capítulos 14 y 15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html)).
10. **Simplicidad progresiva.** Se empieza por el mínimo sistema capaz de verificar valor, no por una plataforma completa. Es el principio de este capítulo.

> **En la práctica.** Si quieres repetir esto en tu empresa, no empieces por la herramienta. Elige **un proceso** con un resultado que importe y un dueño que quiera medirlo. Consigue un patrocinador con autoridad para decidir al final. Escribe el contrato (meta, base, límites y forma de verificar) antes de construir nada. Confirma qué datos hay y quién los autoriza. Y fija desde el principio cuándo, con qué evidencia y quién decide si se amplía, se ajusta o se detiene, porque un piloto sin esa fecha se vuelve un proyecto sin final. Si en 90 días no alcanzas a decidir, el plan que cuenta qué evidencia falta y cuándo llegará ya es un buen resultado. El resto del curso es la caja de herramientas para hacerlo bien, y los cursos enlazados en cada capítulo, para profundizar: [«IA en la empresa»](https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html) para los pasos de adopción y [«Árboles de valor»](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) para el árbol hasta el EBITDA.

La idea clave: **Empezar por el mínimo sistema capaz de verificar valor, no por una plataforma completa.**

### Pruébate

- **¿Cuáles son los ocho pasos del caso de compras?**
  Respuesta: Descubrir, decidir, construir, adoptar, ejecutar, medir, validar y mejorar. Cada uno lo hace una fábrica y deja una evidencia.
- **¿Por qué la plataforma no declaró éxito cuando subió el uso del asistente?**
  Respuesta: Porque el estado depende del resultado y de sus límites, no del uso: los errores de comparación llegaron a 6 % contra un límite de 2 %, el estado pasó a «Desviado» y la ampliación se suspendió.
- **¿Qué fue lo que causó la excepción y cómo se corrigió?**
  Respuesta: Unidades distintas en las cotizaciones (kilos contra sacos de 25 kg, rollos contra metros). Sebastián aprobó DEC-COM-002 y Diana Cuevas cargó el catálogo de unidades equivalentes; en septiembre los errores bajaron a 1,0 %.
- **¿Qué incluye el producto mínimo y qué queda fuera?**
  Respuesta: Seis piezas (registro de resultados, diccionario de indicadores, observaciones, tablero, bandeja de decisiones y registro de beneficios) y un agente de brief de solo lectura. Quedan fuera los agentes autónomos en red, reemplazar el ERP y las decisiones irreversibles automáticas.
- **Al día 90, siete criterios cumplen y dos son parciales. ¿Qué decisión sostiene la evidencia y con qué condiciones?**
  Respuesta: Ampliar con condiciones (DEC-COM-003, 12 de octubre): errores bajo 2 % cuatro semanas seguidas con el grupo ampliado y validación trimestral de Valeria.
- **¿Por qué el piloto no «se paga» en 90 días y aun así puede justificar ampliar?**
  Respuesta: Porque el beneficio neto del periodo es −US$14.400 (retorno de −60 %), pero lo comprobado es un efecto por compra de 2,0 pp que, proyectado con cautela a 20 compradores, supera el costo recurrente: es una estimación, no un beneficio realizado.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un piloto «escalable» y qué diferencia hay entre una prueba de concepto, un piloto y un despliegue?
   Pista: busca «proof of concept vs pilot vs rollout».
2. ¿Qué es un grupo de control y qué lo distingue de un grupo de comparación?
   Pista: busca «control group vs comparison group quasi-experiment».
3. ¿Qué es una revisión posterior a la acción (*after action review*) y cómo se podría usar al cierre de un piloto?
   Pista: busca «after action review» y «blameless postmortem».
4. ¿Qué quiere decir que un criterio de aceptación sea «medible» y cómo se escribe uno bien?
   Pista: busca «measurable acceptance criteria».
5. ¿Cómo se estima el costo total de propiedad (*TCO*) de una herramienta y por qué el costo recurrente importa más que el del piloto?
   Pista: busca «total cost of ownership software».

### Para saber más

- [Ley de Goodhart: origen y formulaciones](https://en.wikipedia.org/wiki/Goodhart%27s_law) · artículo
- [Producto mínimo viable](https://en.wikipedia.org/wiki/Minimum_viable_product) · artículo
- [IA en la empresa: pilotos que escalan](https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html) · curso
- [IA en la empresa: medir](https://aaramirez.github.io/adopcion-de-ia/12-medir.html) · curso
- [Fábricas de software: evaluar la fábrica](https://aaramirez.github.io/fabricas-de-software/21-evaluar-la-fabrica.html) · curso
- [Analítica de negocio: experimentos A/B](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html) · curso
