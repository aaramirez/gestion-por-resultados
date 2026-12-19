---
titulo: "La fábrica de mejora y los indicadores del propio modelo"
curso: "Gestión por resultados con IA"
posicion: "Capítulo 13 de 16"
url: https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La fábrica de mejora y los indicadores del propio modelo

*El viernes 27 de agosto de 2027, el día 58 del piloto, sale la corrección del asistente de cotizaciones y Camila Rojas, de control de gestión, no cierra el asunto: hace tres preguntas. ¿Qué cambiamos exactamente? ¿Cómo sabremos que funcionó? ¿Quién decide si se queda? Este capítulo enseña la fábrica de mejora: el ciclo de seis pasos con el que se corrige un proceso, un producto o un agente, la regla de que un agente nunca cambia sus propias restricciones, los indicadores que dicen si el propio modelo de gestión funciona, cómo reportarlos con sus denominadores y cómo medir sin convertir la medición en vigilancia. Harás dos laboratorios y una práctica con Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html.

**Camila Rojas** es la gerente de control de gestión de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados de un país latinoamericano. Es el viernes 27 de agosto de 2027, el día 58 del piloto de noventa días, y acaba de salir la corrección del asistente de cotizaciones. Siete días antes, el límite de errores de comparación (2 %) se había vulnerado: la semana del 16 al 22 de agosto tuvo **6 % de errores, 9 de 150 comparaciones**, por unidades distintas (kilos contra sacos de 25 kg en las harinas; rollos contra metros en el film de empaque). **Sebastián Prieto** aprobó la decisión DEC-COM-002, **Diana Cuevas** cargó el catálogo de unidades equivalentes y la plataforma ya ajustó la versión. El incendio está apagado.

Camila abre una hoja en blanco y escribe tres preguntas. La primera es qué se cambió exactamente. La segunda, cómo se sabrá que funcionó, con qué cifra y en cuánto tiempo. La tercera, quién decide si el cambio se queda o se revierte. Sabe que corregir es la mitad del trabajo: la otra mitad es **aprender**, es decir, dejar escrito qué pasó y cómo se detecta antes la próxima vez. Y sabe algo más: ella también mide cosas, como cuánto se tardó la empresa en entender, decidir y actuar, y esas cifras dicen si el modelo de gestión funciona. Este capítulo es la respuesta a sus tres preguntas y a esa cuarta.

Esta es una historia de ficción ambientada entre junio y octubre de 2027, y todos los datos son **sintéticos**. El modelo que se presenta es una propuesta: los nombres de las fábricas y de los indicadores son convenciones del modelo, no normas. De los capítulos anteriores usamos cuatro cosas: el contrato OUT-COM-001 con sus límites ([capítulo 4](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html)), la excepción y su flujo ([capítulo 6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html)), el embudo de adopción y la penetración del flujo ([capítulo 11](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html)) y los beneficios ([capítulo 12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html)).

## El ciclo: medir, detectar, formular una hipótesis, probar, verificar y adoptar o revertir

Piensa en la receta de las **galletas de avena** (P01) de la planta de Alimentos Ejemplo. Un día un lote sale demasiado dulce. Nadie cambia la receta en todas las líneas esa misma tarde. Se mide el azúcar del lote, se compara con el estándar, se sospecha de una causa (el proveedor cambió la miel), se prepara **un lote de prueba** con el ajuste, se verifica contra el estándar y solo entonces se cambia la receta de todas las líneas, o se vuelve a la anterior. Hay un último paso que se olvida: anotar qué se probó y qué se decidió, para que el próximo turno no repita el experimento.

Esa disciplina tiene antecedentes públicos serios. El **ciclo PDCA** (*Plan-Do-Check-Act*, o PDSA, *Plan-Do-Study-Act*, planear, hacer, estudiar, actuar) se atribuye a Walter Shewhart, de los Laboratorios Bell, que se lo transmitió a W. Edwards Deming; el Instituto Deming lo describe como un proceso sistemático para aprender y mejorar de manera continua un producto, un proceso o un servicio, y cuyo último paso incluye ampliar una prueba pequeña a una implementación mayor ([The W. Edwards Deming Institute](https://deming.org/explore/pdsa/)). El modelo de este curso toma esa idea y la adapta a la gestión por resultados con seis pasos. La **fábrica de mejora** (*Improvement Factory*) es el nombre que el modelo da a quien opera ese ciclo. Como todos los nombres de las fábricas, es una convención de la propuesta.

El ciclo, aplicado a la excepción del piloto:

1. **Medir.** El contrato fija qué se mide y cada cuánto: errores de comparación, por semana, sobre las comparaciones hechas. La semana del 16 al 22 de agosto: 9 de 150, **6,0 %**.
2. **Detectar.** Un número se vuelve señal cuando se compara con un límite. El 6,0 % contra el límite de 2 % del contrato es una excepción (la mecánica está en el [capítulo 6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html)). El viernes 20 de agosto, día 51, el estado pasa a «Desviado».
3. **Formular una hipótesis.** Una **hipótesis** (*hypothesis*) es una explicación de la causa que se puede equivocar. Se escribe antes de actuar. La del piloto: las comparaciones fallan porque las cotizaciones vienen en unidades distintas.
4. **Probar.** Un cambio pequeño, controlado y reversible, en el lugar menos riesgoso que permita aprender: aquí, repetir las comparaciones de la semana con el catálogo de unidades equivalentes antes de soltarlo a los compradores.
5. **Verificar.** Se comprueba con la misma medida del paso 1 y con **todos los límites**, no solo con el que falló: un cambio que baja los errores pero sube el rechazo de materia prima no mejora nada.
6. **Adoptar o revertir.** La regla se fija antes de probar: «los errores quedan por debajo de 2 % y los demás límites se cumplen». Si se cumple, se adopta y se sigue midiendo; si no, se revierte y se vuelve al paso 3. Cualquiera de las dos salidas se registra.

*Diagrama: **El ciclo de mejora en seis pasos.** Seis tarjetas en dos filas, con una flecha de la 1 a la 6 y de la 6 de vuelta a la 1, y en cada una lo que pasó en la excepción del piloto: se mide un 6 % (9 de 150), se detecta contra el límite de 2 %, se plantea la hipótesis de unidades distintas, se prueba el catálogo de unidades equivalentes, se verifica (1,0 % en septiembre) y se adopta la corrección. Si en el paso 6 la evidencia no alcanza, se revierte y se vuelve al paso 3.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html#13-diagrama-1))

En septiembre los errores bajaron a **1,0 %**, por debajo del límite, y la corrección se quedó. La regla de adopción se había escrito antes: nadie tuvo que decidir con el resultado a la vista si el 1,0 % «alcanzaba».

> **Laboratorio interactivo: Ciclo de mejora**
>
> Recorre los seis pasos con el aumento de errores de comparación del piloto. Elige la hipótesis (hay una que los datos sostienen y dos que no), después un cambio y dónde probarlo: reproducir la semana sin tocar a nadie, o aplicarlo directo a los diez compradores. Mira si el cambio pasa la verificación y decide si se adopta o se revierte. Prueba también el botón de subir el límite a 8 % «para que pase» y mira por qué el modelo lo rechaza.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html#13-lab-1

## Mejorar procesos, productos y agentes con el mismo ciclo (los agentes a fondo están en «Plataforma agéntica empresarial»)

El ciclo no es solo para el asistente. Se aplica a tres clases de objetos que una empresa mejora todo el tiempo, y lo único que cambia entre ellos es qué se mide, quién aprueba y qué se versiona.

- **Procesos.** Cómo se hace el trabajo. En compras, la plantilla única de cotización (la alternativa que se descartó para el piloto, la de cambiar el procedimiento sin software) es una mejora de proceso. Se mide el tiempo de ciclo, los errores y el costo por caja; la aprueba el dueño del proceso, Sebastián; y lo que se versiona es el procedimiento escrito.
- **Productos.** Las capacidades de software, como la integración de la comparación al **ERP** (*Enterprise Resource Planning*, el sistema donde la empresa registra compras, inventario y contabilidad). Se mide la disponibilidad y el uso real dentro del flujo; la aprueba el dueño del producto, **Ricardo Sandoval** (siempre con apellido, para no confundirlo con Ricardo Benavides), con el dueño del proceso; se versiona la versión con sus notas de cambio.
- **Agentes.** Un **agente** (*agent*) es un programa con un modelo de lenguaje que, dentro de límites fijados, elige pasos y usa herramientas. Aquí hay más cosas que versionar: las instrucciones, el modelo, las herramientas que puede usar, las políticas que lo gobiernan y las pruebas con que se evalúa. Se miden la precisión de las comparaciones, el uso correcto de las herramientas, el costo, el tiempo de respuesta, la seguridad y la contribución al resultado. Lo aprueba el responsable de la capacidad, con el dueño del resultado.

*Diagrama: **Tres objetos, un solo ciclo.** Una tabla con procesos, productos y agentes en columnas y, en filas, qué se mide, un cambio de ejemplo de compras, quién aprueba y qué se versiona. Debajo, la franja con el ciclo común: medir, hipótesis, probar, verificar, adoptar o revertir.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html#13-diagrama-2))

Mejorar un agente tiene una peculiaridad: su comportamiento cambia cuando cambia **cualquiera** de esas cinco piezas. Por eso lo habitual es mantener un **conjunto de evaluación** (*evaluation set*, un archivo de casos con la respuesta correcta conocida) y correrlo antes de promover cada versión, para detectar **regresiones** (*regressions*, cosas que funcionaban y dejaron de funcionar). En el piloto, las 9 comparaciones erradas de la semana del 16 al 22 de agosto pasan a ser nueve casos permanentes del conjunto: si una versión futura vuelve a equivocarse con ellas, se ve antes de que llegue a un comprador. Es la forma de que un error cueste una sola vez. El detalle de cómo se construyen esas evaluaciones y la mejora continua de una plataforma de agentes está en «Plataforma agéntica empresarial» ([evaluaciones como código](https://aaramirez.github.io/plataforma-agentica-empresarial/20-evaluaciones-como-codigo.html) y [mejora continua](https://aaramirez.github.io/plataforma-agentica-empresarial/21-mejora-continua.html)); aquí solo importa que el ciclo es el mismo.

Tampoco se prueba siempre igual. Un cambio de procedimiento se prueba con un equipo; un cambio de software, en un ambiente de prueba y con **activación gradual** (*feature flags*, *progressive rollout*: se enciende para un grupo pequeño y se amplía), como el despliegue por etapas del piloto; un cambio de agente, primero contra el conjunto de evaluación y después con un grupo. Lo que no cambia es el principio: probar donde equivocarse sea barato.

## Un agente nunca cambia sus propias restricciones ni sus criterios de éxito

Un agente de mejora puede hacer mucho: leer los registros, agrupar los errores por causa, proponer la hipótesis y hasta preparar la versión nueva. Pero hay tres cosas que no puede tocar: **sus propios límites, sus propios criterios de éxito y sus propios permisos**. Es la misma lógica por la que en una empresa quien ejecuta un gasto no aprueba su propio gasto, y por la que el auditor no audita su trabajo.

La razón es simple. Si el agente que propone el cambio también puede ajustar la valla que lo evalúa, cualquier cambio puede «pasar»: basta subir el límite de errores de 2 % a 8 %. No hace falta mala intención; un sistema que busca cumplir su meta y tiene acceso a la meta encontrará ese atajo. Por eso el modelo separa tres papeles:

- **Quien propone:** el agente de mejora (autonomía de recomendación o de preparación; los niveles se explican en el [capítulo 14](https://aaramirez.github.io/gestion-por-resultados/14-agentes-y-autonomia.html), el que sigue).
- **Quien verifica:** una evaluación con pruebas y límites que el agente no controla.
- **Quien aprueba:** una persona, el responsable de la capacidad, que lee la evidencia, promueve la versión o la revierte.

Los límites y los criterios de éxito viven en el contrato de resultados (OUT-COM-001) y solo cambian con una **nueva versión del contrato**, aprobada por su dueño y registrada. En el piloto eso significa que subir el límite de 2 % a otro valor es una decisión de Sebastián con Camila, no un ajuste de la plataforma.

*Diagrama: **Quién propone, quién verifica y quién aprueba.** Arriba, tres cajas unidas por flechas: el agente de mejora propone y prepara; la evaluación verifica con pruebas y límites; el responsable de la capacidad aprueba y promueve la versión o la revierte. Abajo, una zona punteada con tres cajas, sus límites, sus criterios de éxito y sus permisos, a la que el agente no llega (una flecha tachada) y que solo cambia con una nueva versión del contrato.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html#13-diagrama-3))

Hay un detalle más fino. Un agente puede *proponer* que se cambie un límite («los errores del 2 % son demasiado estrictos, ¿lo subimos?»). Eso es legítimo y se registra como propuesta con su evidencia. Lo que no puede es aplicarla ni presentarla de forma que parezca ya decidida.

## Los indicadores del modelo: logro y pronóstico de resultados, tiempo hasta la comprensión, la decisión y la acción

Hasta aquí medimos el resultado: el costo del material por caja. Pero el modelo también tiene que medirse a sí mismo. Si todos los resultados van bien, ¿es porque el modelo funciona o por suerte? Si van mal, ¿falla la estrategia o la forma de gestionarla? Para eso están los **indicadores del modelo**: números sobre la gestión, no sobre el negocio.

El primer grupo mira los resultados:

- **Logro de resultados** (*outcome attainment*): resultados verificados como alcanzados sobre resultados evaluables ya vencidos. Al día 90 del piloto hay un solo hito vencido, el del tercer trimestre (12,80 USD por caja), y no se alcanzó (13,05, lectura preliminar al día 90: la contabilidad cierra septiembre el 13 de octubre). El logro es **0 de 1**.
- **Progreso y pronóstico**, ya definidos en el [capítulo 5](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html): 33,3 % contra 51,9 % esperado (ambos sobre la lectura preliminar de 13,05 al día 90), y un pronóstico a diciembre de 12,70 con intervalo de 12,45 a 12,95, que deja la meta fuera: «En riesgo».

El segundo grupo es el que más cuesta ver: cuánto tarda la empresa en pasar de la señal a la corrección. Son tres tiempos encadenados:

- **Tiempo hasta la comprensión** (*time to insight*): de la señal material hasta una interpretación que se pueda usar. En la excepción, los errores empezaron el lunes 16 de agosto (día 47), cuando se amplió el uso a diez compradores, y el viernes 20 (día 51) ya se tenía la excepción con su causa probable: **4 días**.
- **Tiempo hasta la decisión** (*time to decision*): de que la decisión se requiere hasta que alguien con autoridad la resuelve. DEC-COM-002 se requirió el viernes 20 y la aprobó Sebastián el lunes 23: **3 días de calendario**, un día hábil, dentro del plazo de escalamiento del contrato para un límite vulnerado. Para DEC-COM-001 (autorizar el piloto) fueron 4 días, del lunes 21 al viernes 25 de junio.
- **Tiempo hasta la acción** (*time to action*): de la aprobación al inicio de la ejecución. DEC-COM-002: del lunes 23 al viernes 27, **4 días**. DEC-COM-001: del 25 de junio al 1 de julio, 6 días.

Sumados, de la señal a la corrección pasaron **11 días**, y el resultado estuvo en «Desviado» 7 (del 20 al 27). Con un informe mensual, el problema se habría visto recién en septiembre.

*Diagrama: **La excepción del piloto en el tiempo.** Un eje del lunes 16 al viernes 27 de agosto de 2027 (días 47 a 58) con cuatro hitos: se amplía a diez compradores; se detecta (6 % contra 2 %) y se suspende la ampliación; Sebastián aprueba DEC-COM-002; sale la corrección. Debajo, barras con comprender (4 días), decidir (3) y actuar (4), el total de 11 días y el tramo en «Desviado», 7 días.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html#13-diagrama-4))

Hay más indicadores de este grupo: la **bandeja de decisiones** (cuántas decisiones esperan y desde cuándo; al día 90 hay una, DEC-COM-003, recién planteada) y la **calidad de la decisión** (*decision quality*), que se evalúa antes y después y se reporta por separado (a fondo en el [capítulo 7](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html)). Un indicador de «tareas completadas» entra solo como diagnóstico, nunca como éxito: completar tareas no es lograr resultados.

> **Laboratorio interactivo: Tablero del modelo**
>
> Mueve los tres tiempos de la excepción (comprender, decidir y actuar) y mira qué indicador del modelo se enciende, cuántos días queda el resultado «Desviado» y cuál es el tramo más largo, que es donde está la mejora. Cambia también cómo se informa el logro de hitos, con su denominador o solo como porcentaje, y mira cómo un «0 %» sin contexto asusta más de lo que informa.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html#13-lab-2

## Adopción, valor realizado, saturación del cambio y cumplimiento de límites

El tercer grupo mira lo que pasa después de la decisión: si la capacidad se usa, si produce valor y si el equipo lo aguanta. Los cuatro vienen de capítulos anteriores, y aquí se juntan en el mismo tablero:

- **Adopción.** La **penetración del flujo** (*workflow penetration*) es la parte de los casos elegibles que se hacen correctamente con la capacidad: 124 de 200 en septiembre, **62 %**. La **dependencia del flujo anterior** (*legacy dependency*) es la parte que todavía pasa por la planilla de siempre: 60 de 200, **30 %**. Los 16 restantes (8 %) usaron el asistente pero no pasaron la revisión. El embudo, la fórmula y los casos están en el [capítulo 11](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html).
- **Valor realizado** (*realized value*): el beneficio verificado, por tipo, periodo y atribución. Al día 90, **US$9.600** de ahorro contable atribuible al asistente, pendiente de la validación de Valeria el 8 de octubre. El ahorro de septiembre en el costo por caja (13,50 a 13,05, preliminar) es otra cosa, y casi todo viene de otras causas ([capítulo 12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html)).
- **Saturación del cambio** (*change saturation*): la carga de cambios activos dividida por la capacidad de absorción del equipo. Compras tiene un presupuesto de 10 puntos por trimestre; en el T3 lleva 9 (6 de otros cambios y 3 del asistente): **90 %**. Si se hubiera sumado la nueva versión del portal de proveedores, 12 puntos, o **120 %**, y por eso se pasó al T4.
- **Cumplimiento de límites** (*guardrail compliance*): las observaciones que cumplen sobre las evaluables, y los incidentes críticos aparte. En el piloto, el límite que se vulneró fue el de errores, durante una semana; el rechazo de materia prima siguió en 1,2 %, por debajo de su límite de 1,5 %.

*Diagrama: **Los indicadores del modelo al día 90.** Cuatro tarjetas con los valores de Alimentos Ejemplo al 28 de septiembre de 2027: resultados (logro 0 de 1, progreso 33,3 % contra 51,9 %, pronóstico 12,70 en riesgo), información, decisión y acción (4 días para comprender, 4 y 3 para decidir, 6 y 4 para actuar, una decisión pendiente), adopción y valor (62 %, 30 %, 90 %, US$9.600 por validar) y cumplimiento de límites (errores 6 % y luego 1,0 % contra 2 %, rechazo 1,2 % contra 1,5 %).* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html#13-diagrama-5))

Un tablero del modelo no necesita sesenta indicadores. La regla del modelo es la de siempre: **cada indicador se elige por la decisión que cambia**, y los que no cambian ninguna se retiran. Una empresa que empieza con cuatro o cinco (logro, tiempo hasta la decisión, penetración del flujo, valor realizado y cumplimiento de límites) ya sabe más de su modelo que la mayoría.

## Reportar denominadores, cobertura y faltantes

Un porcentaje sin denominador es una invitación a la mala lectura. «Logro de hitos: 0 %» suena a desastre; «0 de 1» dice la verdad: hay un solo hito vencido y no se alcanzó. «Tiempo hasta la decisión: 3,5 días» parece una estadística; con «2 decisiones» al lado se entiende que es una anécdota. Por eso el modelo exige que cada indicador se reporte con cuatro cosas:

- el **denominador**: sobre cuántos casos se calculó;
- la **cobertura**: qué parte de lo que debía medirse se midió;
- los **faltantes**: qué casos no tienen dato y por qué;
- la **cohorte** o el periodo: de qué grupo y de qué fechas.

Y una regla para cuando no hay datos: si no hay observaciones evaluables, el indicador es **«no disponible»**, nunca 0 % ni 100 %. Es la misma regla del [capítulo 5](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html) para un resultado sin evidencia: un mes cuyo cierre contable aún no llega (9 días hábiles) es «evidencia insuficiente», no «0 de avance». Para los tamaños de muestra pequeños hay una segunda advertencia: con n = 2 no se calcula una tendencia ni un promedio que se compare entre trimestres. La comparación honesta se espera a tener más casos, y mientras tanto se muestran los casos uno por uno. La calidad del dato en general está en [«Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/10-calidad-del-dato.html) y la diferencia entre señal y ruido, en [«Tableros de indicadores»](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html).

### Práctica (en la terminal): Calcula los tiempos del modelo con denominadores a partir de un registro de decisiones

Vas a calcular el tiempo hasta la comprensión, la decisión y la acción de las tres decisiones del piloto a partir de un registro con fechas, a no calcular lo que no se puede y a reportar el logro de hitos con su denominador. Necesitas Python 3; el script no instala nada, usa solo la biblioteca estándar. El registro es sintético y viene dentro del propio script. Un comando por línea.

Guarda este script como `indicadores_modelo.py`:

```
import csv
import io
from datetime import date
from statistics import mean

CORTE = date(2027, 9, 28)  # día 90 del piloto

REGISTRO = """decision,senal,comprendida,requerida,aprobada,ejecutada
DEC-COM-001,,,2027-06-21,2027-06-25,2027-07-01
DEC-COM-002,2027-08-16,2027-08-20,2027-08-20,2027-08-23,2027-08-27
DEC-COM-003,,,2027-09-28,,
"""

def fecha(texto):
    return date.fromisoformat(texto) if texto else None

def dias(desde, hasta):
    """Días de calendario entre dos fechas; None si falta alguna o es posterior al corte."""
    if desde is None or hasta is None or hasta > CORTE:
        return None
    return (hasta - desde).days

filas = list(csv.DictReader(io.StringIO(REGISTRO)))
medidas = {"comprensión": [], "decisión": [], "acción": []}
for f in filas:
    d = {k: fecha(v) for k, v in f.items() if k != "decision"}
    pares = {
        "comprensión": (d["senal"], d["comprendida"]),
        "decisión": (d["requerida"], d["aprobada"]),
        "acción": (d["aprobada"], d["ejecutada"]),
    }
    for nombre, (a, b) in pares.items():
        valor = dias(a, b)
        if valor is not None:
            medidas[nombre].append(valor)
        print(f"{f['decision']}  {nombre:<12} {valor if valor is not None else 'sin dato'}")

print()
total = len(filas)
cerradas = len(medidas["decisión"])
print(f"Decisiones con tiempo de decisión medible: {cerradas} de {total}")
for nombre, valores in medidas.items():
    n = len(valores)
    if n == 0:
        print(f"Tiempo hasta la {nombre}: no disponible (n=0)")
    elif n < 3:
        print(f"Tiempo hasta la {nombre}: {valores} días (n={n}, muy pocos casos para un promedio)")
    else:
        print(f"Tiempo hasta la {nombre}: promedio {mean(valores):.1f} días (n={n})")

def logro(alcanzados, evaluables):
    if evaluables == 0:
        return "no disponible"
    return f"{alcanzados} de {evaluables} ({alcanzados / evaluables:.0%})"

print()
print("Logro de hitos vencidos al día 90:", logro(0, 1))
print("Logro con cero hitos vencidos:", logro(0, 0))
```

```
# Windows
py indicadores_modelo.py

# macOS y Linux
python3 indicadores_modelo.py
```

1. Compara lo que imprime con las cifras de este capítulo: 4 días hasta comprender en un caso, 4 y 3 días hasta decidir, 6 y 4 hasta actuar.
2. Cambia `CORTE` a `date(2027, 8, 21)` y vuelve a ejecutar: ¿qué decisiones dejan de contar y por qué?
3. Agrega una cuarta fila con una decisión aprobada pero sin fecha de ejecución y mira cómo queda su tiempo hasta la acción.

**Qué observar:** el script nunca promedia con menos de tres casos y escribe «sin dato» o «no disponible» donde falta la fecha. Con el corte del 21 de agosto, DEC-COM-002 pierde sus tiempos de decisión y de acción (todavía no ocurrían) y conserva el de comprensión; el denominador de decisiones medibles baja a 1 de 3. El logro sale «0 de 1 (0%)» con su denominador y, cuando no hay hitos vencidos, «no disponible» en lugar de 0 %.

## Medir sin vigilar: agregación y minimización

Medir el modelo es útil; medir a las personas puede ser dañino. **Julieta Olmedo**, la gerenta de personas, pone una condición desde el principio: el tablero del modelo puede decir cuánto tarda la empresa en decidir, pero no tiene por qué decir cuánto tarda cada comprador en abrir un correo. El modelo propone dos reglas simples.

**Agregación.** Se mide en el nivel que sirve para decidir y no en uno más fino. El nivel natural son los **casos**: una solicitud, una orden, una comparación. Un nivel útil son los **equipos** o roles, en grupos con un mínimo de personas (el modelo usa cinco como regla de trabajo, una convención que cada empresa ajusta con sus abogados y su gerencia de personas, para que un número no señale en la práctica a un individuo). El nivel que no se usa como indicador de gestión es la **persona**: un ranking de compradores por horas de uso del asistente, mensajes enviados o veces que abrió el brief. Ese ranking, además de invasivo, dañaría el indicador: si a los compradores se les premia por usar el asistente, lo usarán aunque no sirva, y la penetración sube mientras el resultado no se mueve. Es el mismo problema de las metas mal puestas que se trata en [«Definir objetivos»](https://aaramirez.github.io/definicion-de-objetivos/03-cuando-las-metas-hacen-dano.html) y en [«Indicadores de una fábrica de software en la era de la inteligencia artificial»](https://aaramirez.github.io/indicadores-fabrica-de-software/02-lo-que-no-hay-que-medir.html).

**Minimización.** Se guarda solo lo necesario, por el tiempo necesario y con acceso restringido. Para saber si el asistente se equivoca no hace falta guardar el texto completo de las conversaciones de cada comprador: basta guardar la comparación, su resultado y si pasó la revisión. La telemetría (*telemetry*, los datos de uso que genera el sistema) se reduce a lo que el indicador necesita, se define cuánto tiempo se conserva y quién puede verla. Qué datos de empleados se pueden recolectar y bajo qué condiciones depende de cada país y de cada contrato de trabajo, y es un tema de [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/temario.html), no de este curso.

*Diagrama: **Tres niveles de detalle al medir.** El caso (una solicitud, una orden) se mide: penetración del flujo, errores, tiempo por solicitud. El equipo se mide agregado y con un mínimo de personas: adopción y saturación del cambio. La persona no entra como indicador de gestión: nada de rankings de horas de uso. Debajo, la regla de minimizar: guardar solo lo necesario, por el tiempo necesario y con acceso restringido.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html#13-diagrama-6))

Una prueba que sirve para casi todo: antes de agregar un indicador, preguntar **qué decisión cambia** y **quién puede salir perjudicado si se lee mal**. Si la respuesta a la primera es «ninguna» o la segunda es «un empleado con nombre», el indicador no entra. Y los incidentes de seguridad, privacidad o cumplimiento siguen su propio protocolo aunque el tablero esté en verde: la minimización no es un permiso para dejar de investigarlos.

> **En la práctica.** Camila lleva el registro de mejoras en la misma herramienta donde ya lleva el registro de resultados: una hoja con una fila por ciclo (fecha, hipótesis, cambio, medida de verificación, regla de adopción, decisión y quién la tomó). Las medidas salen del tablero de inteligencia de negocios (BI, *Business Intelligence*) de Tomás Quintero y los límites, del contrato. Para un agente, el conjunto de evaluación vive junto al código o la configuración del asistente y se corre en cada versión; la trazabilidad de ejecuciones y tiempos se puede recoger con herramientas de observabilidad abiertas como [OpenTelemetry](https://opentelemetry.io/), siempre como ejemplo del mercado a diciembre de 2026 y no como recomendación. El capítulo 15 es el dueño de la lista de herramientas.

La idea clave: **El modelo de gestión también se mide y se mejora con evidencia.**

### Pruébate

- **¿Cuáles son los seis pasos del ciclo de mejora?**
  Respuesta: Medir, detectar, formular una hipótesis, probar, verificar y adoptar o revertir. La regla de adopción se fija antes de probar, y cualquiera de las dos salidas se registra.
- **¿Por qué se verifica con todos los límites y no solo con el que falló?**
  Respuesta: Porque un cambio puede bajar los errores y empeorar otro límite, como el rechazo de materia prima. Mejora solo si todo el contrato sigue cumpliéndose.
- **¿Por qué un agente no puede cambiar sus propios límites ni sus criterios de éxito?**
  Respuesta: Porque con acceso a la valla que lo evalúa, cualquier cambio puede «pasar» subiéndola. Propone y prepara; verifica una evaluación que no controla; aprueba una persona.
- **En la excepción del piloto, ¿cuánto tardó la empresa en comprender, decidir y actuar?**
  Respuesta: 4 días en comprender (del 16 al 20 de agosto), 3 en decidir (del 20 al 23) y 4 en actuar (del 23 al 27): 11 días de la señal a la corrección, con el resultado «Desviado» 7.
- **¿Qué significa «logro de hitos: 0 de 1» y por qué es mejor que «0 %»?**
  Respuesta: Que hay un solo hito vencido y no se alcanzó. El «0 %» sin denominador se lee como un fracaso total, y con un solo caso no hay tendencia.
- **¿Qué se hace cuando un indicador no tiene observaciones evaluables?**
  Respuesta: Se informa «no disponible», nunca 0 % ni 100 %, y se dice por qué faltan los datos.
- **¿Por qué no se hace un ranking de compradores por horas de uso del asistente?**
  Respuesta: Porque es vigilancia que no cambia ninguna decisión del modelo, y porque premiar el uso sube la penetración sin mover el resultado.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencias hay entre el ciclo PDCA, el DMAIC de Seis Sigma (definir, medir, analizar, mejorar y controlar) y el ciclo «construir, medir, aprender» de las empresas nuevas, y cuándo conviene cada uno?
   Pista: busca «PDCA vs DMAIC».
2. ¿Qué es una regresión en un conjunto de pruebas de software y cómo se evita en un agente?
   Pista: busca «regression testing agent evaluation set».
3. ¿Qué quiere decir *k-anonimato* y por qué un número sobre un grupo muy pequeño puede identificar a una persona?
   Pista: busca «k-anonymity small group reporting».
4. ¿Cómo se calcula un intervalo para un porcentaje con pocos casos, por ejemplo 0 de 1 o 3 de 20?
   Pista: busca «intervalo de Wilson proporción».
5. ¿Qué es una prueba A/B y en qué se parece al paso «probar» del ciclo?
   Pista: busca «experimentos A/B» o abre el capítulo 12 de «Analítica de datos para el negocio».

### Para saber más

- [Instituto Deming: el ciclo PDSA](https://deming.org/explore/pdsa/) · lectura
- [Plataforma agéntica empresarial: evaluaciones como código](https://aaramirez.github.io/plataforma-agentica-empresarial/20-evaluaciones-como-codigo.html) · curso
- [Plataforma agéntica empresarial: mejora continua](https://aaramirez.github.io/plataforma-agentica-empresarial/21-mejora-continua.html) · curso
- [Analítica de datos para el negocio: experimentos A/B](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html) · curso
- [Definir indicadores: calidad del dato](https://aaramirez.github.io/definicion-de-indicadores/10-calidad-del-dato.html) · curso
- [Protección de datos: temario](https://aaramirez.github.io/proteccion-de-datos/temario.html) · curso
- [OpenTelemetry](https://opentelemetry.io/) · proyecto abierto de observabilidad
