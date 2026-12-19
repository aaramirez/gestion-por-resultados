---
titulo: "Descubrir valor antes de construir y desarrollar capacidades, no aplicaciones"
curso: "Gestión por resultados con IA"
posicion: "Capítulo 10 de 16"
url: https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Descubrir valor antes de construir y desarrollar capacidades, no aplicaciones

*Del martes 15 al viernes 18 de junio de 2027, Sebastián Prieto y Camila Rojas pasan cuatro días mirando cómo los 20 compradores de Alimentos Ejemplo comparan cotizaciones a mano. Salen con una línea base (1,5 horas por solicitud, unas 400 solicitudes al mes) y con tres propuestas que compiten: un asistente integrado al ERP, una aplicación independiente y un cambio de procedimiento sin software. Este capítulo enseña qué entra y qué sale de la fábrica de descubrimiento, cómo se evalúan alternativas y reutilización antes de construir, cómo se vincula cada capacidad a un resultado, por qué la adopción y la medición se diseñan desde el principio, por qué contar líneas de código no mide valor y cómo se revisa una iniciativa con nueve preguntas. Harás dos laboratorios y una práctica en Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html.

El martes 15 de junio de 2027, **Sebastián Prieto**, gerente de compras de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), recibe una noticia con dos caras. El comité de dirección decidió empezar el modelo por resultados con un solo proceso, el suyo (capítulo [3](https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html)). Y la meta del material, de 13,50 a 12,15 dólares por caja a diciembre, ahora tiene que dejar de ser una cifra en una presentación y convertirse en trabajo.

Ya hay tres ideas circulando. El área de tecnología de la información (TI, *Information Technology*) tiene un prototipo de asistente de inteligencia artificial (IA, *Artificial Intelligence*) que compara cotizaciones. Un proveedor de software ofrece una aplicación aparte. Y una compradora comentó, medio en broma, que el problema se arreglaría con «una plantilla que todos llenemos igual». Sebastián podría elegir una y firmar. En cambio, hace lo que el modelo pide: **no construir nada hasta descubrir**. Esta semana, con **Camila Rojas**, gerente de control de gestión, abre la fábrica de descubrimiento sobre su propio proceso. Al cierre del viernes 18, la empresa sabrá cuánto cuesta hoy comparar cotizaciones, a qué resultado se conecta ese costo y cuál de las tres ideas llega primero.

Todos los datos de este curso son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar, y la historia (de junio a octubre de 2027) es ficción. Los productos que se nombran son ejemplos públicos del mercado a diciembre de 2026, no recomendaciones.

## La fábrica de descubrimiento: entradas, salidas y criterio de aceptación

> **Imagínalo así.** Un médico antes de recetar. Si llegas al consultorio diciendo «necesito antibióticos», un buen médico no escribe la receta: pregunta desde cuándo, mide la fiebre, pide un examen y revisa si hay otra causa. Recién con ese diagnóstico decide entre reposo, un medicamento o una cirugía. Receta sin diagnóstico es producir una actividad; diagnóstico antes de receta es descubrir. Y a veces el diagnóstico concluye que no hace falta nada, y eso también es un buen resultado.

La **fábrica de descubrimiento** (*Discovery Factory*) es la función que hace ese diagnóstico en una empresa. Su propósito es **identificar problemas y oportunidades reales** y entregarlos listos para decidir sobre ellos. Se la describe por lo que recibe, lo que entrega y cómo se sabe que cumplió:

- **Entradas**: los objetivos estratégicos de la empresa, los datos de los procesos, lo que observan los empleados, las incidencias, las restricciones y las propuestas de mejora (como las tres ideas de Sebastián).
- **Salidas**: una **oportunidad validada**, su **línea base** (*baseline*, cómo está hoy lo que se quiere cambiar), una **hipótesis de valor** (qué cambiaría y cuánto, escrito como suposición que hay que comprobar), el **dueño del proceso** y un **contrato preliminar de resultado**, es decir, el borrador de lo que el capítulo [4](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html) formaliza.
- **Criterio de aceptación**: la oportunidad pasa a la fábrica de decisión solo si se cumplen cuatro cosas. Existe una **necesidad real** (alguien la padece y se puede mostrar). Se **evaluaron alternativas sin tecnología**. La oportunidad es **compatible con las prioridades** (se conecta con un objetivo de la cartera). Y hay una **forma razonable de verificar** si funcionó.

El descubrimiento no es un invento de este modelo. El servicio digital del gobierno británico lo practica con ese nombre y lo describe en su manual público: es la fase en que se aprende sobre el problema **antes** de comprometerse a construir, y su manual dice sin rodeos que no se debe empezar a construir durante ella. Termina con una decisión (seguir o no seguir) basada en si un servicio viable facilitaría lo que los usuarios necesitan y si vale la pena el costo, y su manual aclara que detenerse al final del descubrimiento no es un fracaso si la investigación lo respalda. También da un orden de magnitud: de 4 a 8 semanas para problemas nuevos ([*How the discovery phase works*, GOV.UK Service Manual](https://www.gov.uk/service-manual/agile-delivery/how-the-discovery-phase-works)). El descubrimiento de compras dura cuatro días porque el proceso es pequeño, lo conoce su dueño y el dato está en el ERP (*Enterprise Resource Planning*, el sistema donde la empresa compra, vende y contabiliza); la duración la fija el problema, no una regla.

El descubrimiento también tiene una advertencia: puede terminar en «no». Un descubrimiento que siempre concluye que hay que construir lo que se pidió no es un descubrimiento, es una aprobación con otro nombre.

*Diagrama: **La fábrica de descubrimiento.** De izquierda a derecha, tres columnas. A la izquierda, las entradas: objetivos de la cartera, datos del proceso, observaciones de los compradores, incidencias y propuestas (la plantilla, el asistente de TI, la aplicación del proveedor). En el centro, la fábrica con cuatro actividades: entender cómo se hace hoy, medir la línea base, evaluar alternativas (incluida no usar tecnología) y buscar qué se puede reutilizar. A la derecha, las salidas: oportunidad validada, línea base, hipótesis de valor, dueño y contrato preliminar. Debajo, la puerta: cuatro condiciones de aceptación (necesidad real, alternativas evaluadas, compatible con prioridades, forma de verificar) y dos salidas posibles, «pasa a decisión» o «se detiene, y se registra por qué».* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html#10-diagrama-1))

## Evaluar alternativas sin tecnología y buscar qué se puede reutilizar

La pregunta que el descubrimiento trae a la mesa es incómoda para quien llegó con una solución: ¿**hay manera de lograr el resultado sin desarrollar nada?** Una escalera de preguntas ordena la búsqueda, de lo más barato y rápido a lo más caro:

1. **¿Se puede dejar de hacer?** Quizá una parte del trabajo no sirve a ningún resultado (un reporte que nadie lee; el capítulo [9](https://aaramirez.github.io/gestion-por-resultados/09-espacio-del-ejecutivo.html) lo trata con las reuniones).
2. **¿Se resuelve cambiando el procedimiento?** Una regla, un formato, una fecha de corte, un cambio en quién hace qué.
3. **¿Se resuelve con algo que ya tenemos?** Una función del ERP sin activar, una herramienta de la suite de oficina, una capacidad que otro equipo ya construyó.
4. **¿Se resuelve configurando o comprando algo estándar?** Un producto del mercado que hace lo que se necesita sin desarrollo propio.
5. **Solo entonces: ¿hay que construir?** Y, si se construye, lo más cerca posible del flujo donde ya se trabaja.

La escalera no dice que construir sea malo, sino que **cada escalón se gana el derecho de pasar al siguiente**: si el escalón 2 resuelve el problema, no se necesita el 5. Sobre la reutilización, el servicio digital británico, otra vez, tiene una exigencia pública parecida: sus equipos deben apoyarse en estándares abiertos y en componentes y patrones comunes antes de crear los propios ([punto 13 del Service Standard](https://www.gov.uk/service-manual/service-standard/point-13-use-common-standards-components-patterns)). En una empresa, la reutilización se busca en un **catálogo de capacidades**: una lista viva de las herramientas, agentes y servicios que ya existen, con su dueño y quién puede usarlos (el capítulo [15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html) detalla cómo se arma). Si no existe, una hoja compartida cumple la función. El curso «[IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/05-priorizar.html)» es el dueño de cómo priorizar los casos de IA; este capítulo se ocupa de cuál es la primera pregunta.

*Diagrama: **La escalera de alternativas.** Cinco escalones, del más bajo al más alto, con una pregunta en cada uno: dejar de hacerlo, cambiar el procedimiento, reutilizar lo que ya existe, configurar o comprar algo estándar y construir. A la derecha de cada escalón, una flecha de salida hacia «resultado logrado: se detiene aquí» y a la izquierda una flecha hacia arriba con «no alcanza». Debajo, tres cajas con las propuestas de compras sobre los escalones que ocupan: la plantilla única de cotización (escalón 2), el asistente integrado al ERP (escalones 3 y 5, porque reutiliza el ERP y le agrega una capacidad) y la aplicación independiente (escalón 5).* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html#10-diagrama-2))

## La oportunidad de compras: comparar cotizaciones a mano y su línea base

Del martes al viernes, Sebastián y Camila hacen tres cosas con el proceso de compras. Primero, **lo miran trabajar**: se sientan al lado de compradores y ven cómo, para cada **solicitud** (el pedido de un área que necesita materia prima, empaque o insumos), el comprador pide cotizaciones a proveedores, las recibe por correo y en documentos distintos, las copia una por una a una planilla y las compara con los precios históricos. La política de compras exige tres cotizaciones por encima de US$5.000. Cuando hay prisa, el comprador compara menos columnas de las que debería.

Segundo, **miden**. El número de solicitudes sale del ERP; el tiempo por solicitud sale de una muestra que los compradores anotaron durante la semana. El resultado es la línea base del proceso:

| Dato | Valor | De dónde sale |
|---|---|---|
| Compradores que comparan a mano | 20 | área de compras |
| Tiempo por solicitud | 1,5 horas | muestra de registros de los compradores |
| Solicitudes por mes | unas 400 | ERP |
| Solicitudes del trimestre marzo–mayo | 1.200 | ERP: marzo, abril y mayo cerrados (400 al mes), el último trimestre completo al momento del descubrimiento |
| Horas al mes en comparar | unas 600 | 400 × 1,5 |
| Horas por comprador y semana | unas 7,5 | 600 ÷ 20 ÷ 4 semanas |

La **línea base** es lo primero que el descubrimiento debe entregar, por una razón sencilla: **solo se puede medir antes de que cambie algo**. Si se mide después del piloto, ya no hay nada contra qué comparar. Y debe definirse con alcance y periodo claros: son 1.200 solicitudes del trimestre marzo–mayo de 2027 (el último trimestre cerrado cuando se hizo el descubrimiento), no «el volumen de compras» en general.

Tercero, **conectan la oportunidad con un resultado**. Y aquí hay una distinción que decide todo lo demás. El tiempo de comparación (1,5 horas) es un **resultado operacional**: mide el proceso. El resultado que el contrato de resultados exige es otro, el **costo del material por caja**. El enlace entre ambos es una hipótesis, no un hecho, y el descubrimiento la escribe con sus dos ramas:

- **Hipótesis 1, capacidad**: si comparar cuesta menos horas, los compradores liberan tiempo. El tiempo liberado **no es ahorro**, es capacidad: solo se vuelve beneficio si se usa en algo (calificar más proveedores, por ejemplo).
- **Hipótesis 2, precio**: si la comparación es más completa y más rápida, los compradores encuentran mejores precios. Esa rama sí podría bajar el costo del material, y se comprobaría comparando el precio de lo comprado contra una referencia.

Ninguna de las dos está probada. Por eso se llaman hipótesis, y el capítulo [12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html) explica cómo se verifican y por qué la capacidad liberada no se suma al ahorro. Se anotan también las dependencias: **Gabriela Ferreyra**, jefa de datos y gobierno, tiene que autorizar la fuente (el ERP) y el acceso del asistente a las cotizaciones históricas, o ninguna de las propuestas funciona.

*Diagrama: **Cómo se compara hoy una cotización.** Un flujo de cinco pasos, de izquierda a derecha: la solicitud de un área, el pedido de cotizaciones a los proveedores, las respuestas por correo en formatos distintos, la copia a mano a la planilla y la comparación con los precios históricos, hasta elegir el proveedor y emitir la orden. Debajo, una barra de tiempo de 1,5 horas dividida en cuatro tramos (pedir, recibir, copiar a la planilla, comparar) con la nota «el tramo de copiar y comparar es donde la prisa recorta columnas». A la derecha, la línea base en tres cifras grandes: 20 compradores, unas 400 solicitudes al mes y 1.200 en el trimestre marzo–mayo.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html#10-diagrama-3))

### Práctica (en la terminal): Calcula una línea base con una muestra y mira cuánto se equivoca

*Esta práctica tiene código corto; si no programas, lee el párrafo y salta a «Qué observar».* Vas a guardar un script de Python que simula, con datos sintéticos y semilla fija, el registro de 1.200 solicitudes del trimestre y calcula la línea base: horas por solicitud, volumen por mes y cuánto cambia el promedio si solo se mide una muestra de 40. No necesita instalar bibliotecas: solo Python 3. Comprueba que lo tienes:

```
# Windows
py --version

# macOS y Linux
python3 --version
```

Guarda esto como `linea_base.py`:

```
import random
import statistics as st

random.seed(2027)

MESES = ["marzo", "abril", "mayo"]
COMPRADORES = [f"C{i:02d}" for i in range(1, 21)]
# cada comprador tiene su propio ritmo (algunos comparan más rápido que otros)
ritmo = {c: random.uniform(0.8, 1.2) for c in COMPRADORES}

registro = []  # (mes, comprador, horas)
for mes in MESES:
    for _ in range(400):  # unas 400 solicitudes por mes en total
        c = random.choice(COMPRADORES)
        horas = max(0.3, random.gauss(1.5 * ritmo[c], 0.45))
        registro.append((mes, c, horas))

horas = [h for _, _, h in registro]
media = st.mean(horas)
print("Solicitudes del trimestre:", len(registro))
for mes in MESES:
    hm = [h for m, _, h in registro if m == mes]
    print(f"  {mes}: {len(hm)} solicitudes, {st.mean(hm):.2f} h por solicitud, {sum(hm):.0f} h en el mes")
print(f"Horas por solicitud (todas): media {media:.2f}, mediana {st.median(horas):.2f}")
print(f"Horas del trimestre: {sum(horas):.0f}")
print(f"Horas por comprador y semana: {sum(horas) / 20 / 13:.1f} (13 semanas)")

# ¿Cuánto cambia la línea base si solo se mide una muestra?
muestra = random.sample(horas, 40)
mm = st.mean(muestra)
error = 1.96 * st.stdev(muestra) / len(muestra) ** 0.5
print(f"Muestra de 40 solicitudes: {mm:.2f} h, con un margen de ±{error:.2f} h")
print("Rango de la media por comprador:",
      f"{min(st.mean([h for _, c, h in registro if c == k]) for k in COMPRADORES):.2f} a",
      f"{max(st.mean([h for _, c, h in registro if c == k]) for k in COMPRADORES):.2f} h")
```

Ejecútalo:

```
# Windows
py linea_base.py

# macOS y Linux
python3 linea_base.py
```

**Qué observar:** debería imprimir 1.200 solicitudes (400 por mes), una media de 1,48 horas por solicitud (mediana 1,46; marzo, abril y mayo dan entre 1,47 y 1,49), 1.772 horas en el trimestre y 6,8 horas por comprador y semana (Python escribe los decimales con punto). La muestra de 40 da 1,43 horas con un margen de ±0,15: **con pocas solicitudes, la línea base es una banda y no un punto**, y por eso conviene medir con registro completo y no con una estimación al ojo. La media por comprador va de 1,19 a 1,79 horas: el promedio esconde que unos compradores son mucho más rápidos que otros, una razón para decidir de antemano qué se comparará con qué. Los números de esta simulación son parecidos, no idénticos, a los de la línea base del texto (1,5 horas y unas 600 horas al mes): los datos son inventados, y el ejercicio es ver el método.

## La fábrica de software: cada capacidad vinculada a un resultado

Con la línea base, la oportunidad se evalúa y llegan las tres propuestas a la mesa. Se comparan con los mismos criterios, entre ellos lo que reutilizan y qué puede salir mal:

| Propuesta | Qué es | Qué reutiliza | Riesgo principal |
|---|---|---|---|
| **Asistente integrado al ERP** | Una capacidad dentro del flujo de compras del ERP que reúne las cotizaciones, las compara y recomienda | El ERP, sus datos y su flujo; el prototipo de TI | Comparaciones incorrectas con datos heterogéneos; dependencia de la integración |
| **Aplicación independiente** | Una pantalla aparte donde el comprador carga las cotizaciones | Poco; es un producto nuevo | Otro acceso que mantener y otro lugar donde copiar datos |
| **Cambiar el procedimiento** | Plantilla única de cotización y un formato común, sin software | Las herramientas que ya usan | Alcanza para ordenar, pero no para comparar más rápido |

El laboratorio de esta sección las evalúa con supuestos explícitos. La que recomienda el descubrimiento es la primera, y el lunes 21 de junio Sebastián la propone formalmente como **DEC-COM-001**, con las otras tres alternativas a la vista (el capítulo [7](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html) la desarrolla). Aquí interesa lo que pasa al entrar a la fábrica de software.

La **fábrica de software** (*Software Factory*) construye y mantiene **capacidades**, no aplicaciones sueltas. Una **capacidad** (*capability*) es algo que la empresa puede hacer ahora y antes no podía: «comparar cotizaciones en el flujo de compras» es una capacidad; «la aplicación X» es una de las formas en que se la entrega. La diferencia importa porque las aplicaciones se acumulan (el capítulo [1](https://aaramirez.github.io/gestion-por-resultados/01-producir-no-es-lograr.html) lo llama deuda de adopción) y las capacidades se gestionan. La regla de esta fábrica es corta: **cada capacidad se vincula a uno o más resultados**, y la fábrica evita duplicaciones, mantiene compatibilidad con los procesos, los datos y los sistemas de registro, y se hace cargo del ciclo completo: requerimientos, diseño, construcción, pruebas, seguridad, despliegue técnico, observabilidad, mantenimiento y retiro.

El vínculo se escribe antes de construir. El del asistente queda así: la capacidad «comparación asistida de cotizaciones» contribuye al resultado «Bajar el costo de material por caja» (contrato `OUT-COM-001`, cuyo dueño es Sebastián), medido por el indicador `KPI.PROCUREMENT.MATERIAL_UNIT_COST`, y además tiene un segundo efecto que se mide aparte, el tiempo por solicitud. Si una capacidad no se puede atar a un resultado, es una señal para volver al descubrimiento, no para construir con más ganas.

La **señal de aceptación** de esta fábrica, la puerta de salida, se compone de: funcionalidad validada; integración con el entorno donde ya se trabaja; identidad y permisos (quién puede ver las cotizaciones); recuperación ante fallas; telemetría; documentación proporcional; un responsable de operación; y un plan de transición. El **responsable tecnológico** del asistente es **Ricardo Sandoval**, jefe de TI (siempre con el apellido, para no confundirlo con el director general): el dueño del producto y de su disponibilidad. El presupuesto del piloto es de US$24.000: uso del modelo y licencias, 4.000; integración con el ERP, 14.000; capacitación y acompañamiento, 6.000. La fábrica de software con agentes se explica a fondo en el curso «[Fábricas de software](https://aaramirez.github.io/fabricas-de-software/01-de-generar-codigo-a-fabricar.html)».

*Diagrama: **De la capacidad al resultado.** Una cadena vertical de cuatro niveles unidos por flechas. Arriba, el objetivo superior de la cartera (OBJ-2027-MAT, «Bajar el costo del material sin perder calidad»). Debajo, el resultado con su dueño (bajar el costo de material por caja; Sebastián Prieto) y su indicador (KPI.PROCUREMENT.MATERIAL_UNIT_COST, de 13,50 a 12,15 dólares por caja). Luego, la capacidad (comparación asistida de cotizaciones, dentro del flujo de compras del ERP; Ricardo Sandoval, responsable tecnológico). Abajo, el producto concreto y su ciclo de vida: construir, probar, desplegar, observar, mantener, retirar. A la derecha, una franja con los requisitos que nacen en el diseño (adopción y medición, ver sección siguiente) y la señal de aceptación en ocho elementos.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html#10-diagrama-4))

## Adopción y medición desde el diseño

Un asistente que funciona perfecto en las pruebas y que nadie usa no logra nada. Por eso los requisitos de **adopción** y de **medición** entran a la fábrica de software **desde el primer día de diseño** y no como una capa agregada al final (la adopción se desarrolla en el capítulo [11](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html)). Concretamente, el diseño del asistente de compras incluye:

- **Un lugar en el flujo.** Se integra donde el comprador ya trabaja (el ERP) y no en una pantalla aparte. Esta es la razón de fondo por la que la aplicación independiente pierde: pedirle al comprador que abra otra herramienta y copie datos agrega un paso en vez de quitarlo.
- **Una definición de «caso».** Para saber después cuántas solicitudes pasan por el asistente, hay que decidir **ya** qué cuenta como caso elegible (una solicitud de las categorías del piloto) y qué cuenta como caso bien hecho. Si se define con los datos en la mano, es tarde y es fácil acomodar.
- **Telemetría mínima.** El asistente registra, sin datos personales innecesarios, cuántas comparaciones hace, cuántas se aceptan, cuántas se corrigen y cuántas tienen un error. Herramientas como [OpenTelemetry](https://opentelemetry.io) estandarizan cómo se registra; el capítulo [15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html) explica la plataforma.
- **Activación gradual.** Poder encender la capacidad para un grupo de compradores y apagarla si algo falla (*feature flags*, con proyectos como [OpenFeature](https://openfeature.dev)). Es lo que permite el despliegue por etapas del piloto, y la reversión.
- **Límites que se miden.** Los límites del contrato (errores de comparación bajo 2 %, rechazo de materia prima bajo 1,5 %, cumplimiento de la política de compras) necesitan una fuente de datos que alguien haya conectado antes del lanzamiento.
- **Agregación y minimización.** Lo que se mide es el uso del proceso, no la productividad de cada persona. Medir a compradores individuales con telemetría del asistente es vigilancia, no gestión; el capítulo [13](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html) y el curso «[Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html)» tratan los límites.

Todo esto cuesta poco si se decide en el diseño y mucho si hay que agregarlo después. Hay un antecedente conocido en el mundo del diseño de servicios: el manual del servicio digital británico, el mismo de antes, exige definir qué significa el éxito y cómo se medirá, y publicar los datos de desempeño ([punto 10 del Service Standard](https://www.gov.uk/service-manual/service-standard/point-10-define-success-publish-performance-data)). El modelo hace lo mismo, con una condición propia: la medición se define **antes** de construir.

## Por qué líneas de código, commits o funciones no miden valor

Cuando una fábrica de software produce más rápido gracias a la IA, la tentación es medirla por lo que se ve fácil: líneas de código escritas, **commits** (cada vez que se guarda un cambio en el control de versiones), funciones entregadas o tickets cerrados. Son números fáciles de sacar y casi nunca dicen si el resultado cambió.

Un ejemplo hipotético para ver por qué. Dos equipos construyen el mismo asistente de comparación. El primero entrega 40 funciones y miles de líneas; los compradores usan dos. El segundo entrega seis funciones y pocas líneas, y los compradores usan cinco. El primer equipo «produjo» más; el segundo **logró** más. Y una buena solución suele tener menos código que una mala: refactorizar quita líneas, y con asistentes de IA que generan código en segundos, el volumen se vuelve todavía más fácil de inflar. Martin Fowler, un autor de referencia en ingeniería de software, lo plantea hace años: la productividad de una fábrica de software no se puede medir razonablemente por su producción, porque la producción es difícil de cuantificar y las medidas más usadas (líneas de código, puntos de función) son malos sustitutos del valor de negocio entregado ([*CannotMeasureProductivity*](https://martinfowler.com/bliki/CannotMeasureProductivity.html)).

Eso no significa que esos números sean inútiles: sirven como **diagnóstico** y para gestionar la **capacidad técnica** del equipo (cuánto cambio absorbe un sistema, dónde se acumula la deuda técnica, si el ritmo de entrega es estable). Lo que no sirven es como **prueba de valor**. La regla del modelo es la misma de todo el curso: una actividad es un medio. El valor de una fábrica de software se ve en cuántos casos reales del proceso pasan correctamente por lo que construyó y en el resultado que se mueve. Cómo se miden de verdad la productividad y la calidad de una fábrica con agentes, y qué no hay que medir, están en «[Indicadores de una fábrica de software en la era de la IA](https://aaramirez.github.io/indicadores-fabrica-de-software/02-lo-que-no-hay-que-medir.html)» y en su capítulo sobre la [productividad aparente y real](https://aaramirez.github.io/indicadores-fabrica-de-software/08-productividad-aparente-y-real.html).

*Diagrama: **Lo que se cuenta y lo que importa.** Una escalera de seis peldaños, de abajo hacia arriba, con la etiqueta de qué tan cerca está cada uno del valor. Abajo, lo fácil de contar: commits y líneas de código; funciones entregadas; aplicaciones disponibles. Arriba, lo que importa: casos reales del proceso que pasan correctamente por la capacidad; horas por solicitud; costo del material por caja. Los tres de abajo están marcados «diagnóstico», los tres de arriba «resultado». Una flecha punteada con el texto «se pueden mover sin que suba el siguiente peldaño» une los de abajo con los de arriba.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html#10-diagrama-5))

## La plantilla de revisión de una iniciativa

Todo lo anterior se resume en una lista que se aplica a cualquier propuesta antes de que pase a construcción: **nueve preguntas**. Camila las usa con cada iniciativa que llega al registro de resultados, y las preguntas son un instrumento: no se llenan para cumplir, sino para detectar qué falta.

1. **¿Qué resultado tiene que moverse y a quién beneficia?**
2. **¿Desde qué punto de partida se mide y cómo se comprobará que se llegó a la meta?**
3. **¿Qué otras salidas hay, entre ellas resolverlo sin escribir software?**
4. **¿Qué de lo que ya tenemos se puede aprovechar?**
5. **¿De qué manera quedará metido en el trabajo de todos los días?**
6. **¿Qué puede salir mal, qué límites hay y cuánto cuesta?**
7. **¿Qué tiene que resolver la gerencia hoy?**
8. **¿Qué puede hacerse sin pedir permiso y qué necesita una firma?**
9. **¿Qué prueba mostrará si conviene crecer, ajustar o parar?**

Las preguntas siguen la secuencia del propio capítulo: las tres primeras son del descubrimiento (resultado, línea base y alternativas), la cuarta y la quinta pertenecen a la reutilización y a la adopción, la sexta recoge riesgos y costos, y las tres últimas llevan a la decisión de la gerencia, a la autonomía de los agentes (capítulo [14](https://aaramirez.github.io/gestion-por-resultados/14-agentes-y-autonomia.html)) y a la verificación del valor. Cuatro de ellas funcionan como **condiciones**: sin respuesta a la 1, la 2, la 3 y la 9, la iniciativa no está lista para construirse; y una restricción legal o de seguridad (pregunta 6) bloquea aunque el beneficio sea alto. Las otras cinco admiten un «a medias» siempre que haya un plan para completarlas.

El asistente de compras llega a la revisión con respuestas, que son el contenido de DEC-COM-001: el resultado es el costo del material por caja, la línea base es la del descubrimiento, las alternativas son las cuatro de la decisión, se reutiliza el ERP, se integra en el flujo de compras, el riesgo principal son las comparaciones incorrectas por datos heterogéneos y el acceso a información comercial sensible, la gerencia debe decidir si autoriza un piloto de US$24.000, las acciones delegables son analizar y recomendar y las que piden aprobación son cambiar contratos y comprometer gasto, y la evidencia para ampliar, corregir o detener es la verificación del día 90. El viernes 25 de junio, **Ricardo Benavides**, como patrocinador, aprueba la decisión: cuatro días desde que Sebastián la propuso.

*Diagrama: **Las nueve preguntas en tres bloques.** Nueve casillas numeradas agrupadas en tres franjas. «Valor» (1 resultado y para quién, 2 línea base y verificación, 9 evidencia para ampliar, corregir o detener). «Alternativas y ejecución» (3 alternativas sin software, 4 qué se reutiliza, 5 cómo se incorpora al flujo). «Riesgo y autoridad» (6 riesgos, restricciones y costos, 7 qué decide la gerencia, 8 qué se delega y qué se aprueba). Las casillas 1, 2, 3 y 9 llevan un candado: son condiciones. La 6 lleva una nota: una restricción legal o de seguridad bloquea. Al final, tres salidas: pasa a construcción, pasa con condiciones, vuelve a descubrimiento.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html#10-diagrama-6))

> **Laboratorio interactivo: Construir, reutilizar o cambiar el procedimiento**
>
> Evalúa las tres propuestas de Alimentos Ejemplo con supuestos que puedes mover: cuántas semanas pasaron desde el inicio, qué porcentaje de compradores usa el asistente y si el ERP permite integrarlo o si la plantilla es obligatoria. Mira cuál libera más horas, cuál recupera antes su costo y cuál llega primero. Las cifras son ilustrativas y sintéticas.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html#10-lab-1

> **Laboratorio interactivo: Revisión de una iniciativa**
>
> Responde las nueve preguntas de una propuesta (empieza con el asistente de compras o con otra propuesta de ejemplo) como «Sí, con evidencia», «A medias» o «No», y mira si la iniciativa pasa a construcción, pasa con condiciones o vuelve a descubrimiento. Cambia una respuesta de las cuatro condiciones y mira cómo cambia el veredicto.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html#10-lab-2

Un detalle de lo que el descubrimiento deja anotado, aunque no gane: la plantilla única de cotización. La compradora que la propuso tenía razón en algo, que parte de la lentitud viene de que cada proveedor responde en un formato distinto. La idea no se pierde: queda en el acta como un cambio de procedimiento complementario, de costo bajo, que no compite con el asistente sino que puede acompañarlo.

> **En la práctica.** Un descubrimiento de cuatro días cabe en una hoja. Camila usa una sola página por oportunidad, con seis renglones: el resultado a que se conecta, la línea base (con su periodo y su fuente), la hipótesis de valor escrita como hipótesis, las alternativas que se evaluaron (con la que no usa software siempre presente), lo que se puede reutilizar y quién es el dueño. Si algún renglón queda con un «luego lo vemos», la oportunidad no pasa a decisión. Es lo más barato que puede hacerse: una hoja de descubrimiento incompleta cuesta una conversación; un asistente construido sobre una oportunidad incompleta cuesta US$24.000 y tres meses.

La idea clave: **Antes de construir, demostrar la necesidad, la línea base, el dueño y la forma de verificar.**

### Pruébate

- **¿Qué entra, qué sale y cómo se acepta en la fábrica de descubrimiento?**
  Respuesta: Entran objetivos, datos de procesos, observaciones, incidencias, restricciones y propuestas. Salen una oportunidad validada, su línea base, una hipótesis de valor, el dueño y un contrato preliminar. Se acepta con necesidad real, alternativas sin tecnología evaluadas, compatibilidad con las prioridades y una forma razonable de verificar.
- **¿Por qué la línea base se mide antes de construir?**
  Respuesta: Porque solo se puede medir antes de que algo cambie: después ya no hay contra qué comparar el efecto de lo construido.
- **Si comparar cotizaciones tarda 1,5 horas y hay unas 400 solicitudes al mes, ¿cuántas horas al mes son y qué significan?**
  Respuesta: Unas 600 horas al mes (400 × 1,5). Son capacidad que podría liberarse, no un ahorro contable: solo se vuelven beneficio si se usan en algo o si cambian un gasto.
- **¿Por qué el tiempo por solicitud no es el resultado del contrato de compras?**
  Respuesta: Porque es un resultado operacional del proceso; el resultado del contrato es el costo del material por caja, y el enlace entre ambos es una hipótesis que hay que comprobar.
- **¿Qué diferencia hay entre una capacidad y una aplicación?**
  Respuesta: Una capacidad es algo que la empresa puede hacer y antes no podía (comparar cotizaciones en el flujo de compras); una aplicación es una de las formas de entregarla. Las capacidades se vinculan a resultados y se gestionan; las aplicaciones sueltas se acumulan.
- **¿Por qué contar commits o líneas de código no mide valor?**
  Respuesta: Porque se pueden mover sin que cambie ningún resultado, y una buena solución suele tener menos código. Sirven para diagnóstico y para gestionar la capacidad técnica, no para probar valor.
- **¿Qué cuatro respuestas de la plantilla son condiciones para pasar a construcción?**
  Respuesta: El resultado y para quién (1), la línea base y cómo se verificará (2), las alternativas, incluida la de no desarrollar software (3) y la evidencia para ampliar, corregir o detener (9).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un prototipo y en qué se diferencia de un producto mínimo viable (*MVP*, *Minimum Viable Product*) y de un piloto?
   Pista: busca «prototype vs MVP vs pilot».
2. ¿Qué es la deuda técnica y por qué un equipo puede entregar muchas funciones y aun así volverse más lento?
   Pista: busca «technical debt Ward Cunningham».
3. ¿Qué es OpenTelemetry y qué tipos de señales (trazas, métricas y registros) estandariza?
   Pista: busca «OpenTelemetry signals traces metrics logs».
4. ¿Qué son los puntos de función (*function points*) y por qué se inventaron?
   Pista: busca «function point analysis Albrecht».
5. ¿Qué es el muestreo estadístico y por qué una muestra de 40 da un margen de error y no un valor exacto?
   Pista: busca «margen de error muestra tamaño de muestra».

### Para saber más

- [GOV.UK Service Manual: How the discovery phase works](https://www.gov.uk/service-manual/agile-delivery/how-the-discovery-phase-works) · lectura sobre el descubrimiento en servicios públicos
- [GOV.UK Service Standard, punto 13: usar estándares y componentes comunes](https://www.gov.uk/service-manual/service-standard/point-13-use-common-standards-components-patterns) · lectura sobre reutilización
- [Martin Fowler: CannotMeasureProductivity](https://martinfowler.com/bliki/CannotMeasureProductivity.html) · lectura sobre medir una fábrica de software
- [Curso «Fábricas de software»: de generar código a fabricar](https://aaramirez.github.io/fabricas-de-software/01-de-generar-codigo-a-fabricar.html) · de la misma biblioteca
- [Curso «Indicadores de una fábrica de software»: lo que no hay que medir](https://aaramirez.github.io/indicadores-fabrica-de-software/02-lo-que-no-hay-que-medir.html) · de la misma biblioteca
