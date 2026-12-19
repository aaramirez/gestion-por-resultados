---
titulo: "Progreso, estado y pronóstico de un resultado"
curso: "Gestión por resultados con IA"
posicion: "Capítulo 05 de 16"
url: https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Progreso, estado y pronóstico de un resultado

*El martes 28 de septiembre de 2027, día 90 del piloto, Camila Rojas prepara los tres datos que Ricardo Benavides verá en su brief: el costo de material va en 13,05 dólares por caja, es decir, el 33,3 % del camino hacia la meta; para esa fecha el contrato esperaba el 51,9 %, y el pronóstico a diciembre es 12,70, con la meta de 12,15 fuera del intervalo. El estado resultante es «En riesgo». Este capítulo enseña a calcular el progreso de un resultado que sube y de uno que baja, por qué un 60 % puede estar bien o mal según la fecha, cuáles son los seis estados con que se reporta, cómo se pronostica con su incertidumbre, qué hay que comparar con cuidado y cuándo la respuesta correcta es «no disponible». Harás dos laboratorios y una práctica en Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html.

El martes 28 de septiembre de 2027 es el día 90 del piloto de **Alimentos Ejemplo**, el fabricante ficticio de alimentos envasados cuyas cifras, como todas las del curso, son **sintéticas**. A primera hora, **Camila Rojas**, gerente de control de gestión, abre el registro de resultados para preparar el brief que **Ricardo Benavides**, el director general, leerá esa semana. En el contrato OUT-COM-001 (el del [capítulo 4](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html)), la meta es bajar el costo de material de **13,50 a 12,15 USD por caja** a diciembre. Septiembre dice **13,05**.

Ricardo le preguntará si van bien, y Camila sabe que «bajó 3,3 %» no responde. Necesita tres datos que se calculan de forma distinta: **cuánto del camino** se ha recorrido (el progreso), **si ese avance es el que tocaba a esta fecha** (la trayectoria) y **hacia dónde va** (el pronóstico). Con ellos, el sistema dice una palabra, el **estado**, y las demás reglas del modelo (qué se escala, a quién, cuándo) cuelgan de esa palabra. Un detalle de honestidad: el cierre contable llega nueve días hábiles después del fin de cada mes, así que el 13,05 de este martes es una lectura **preliminar**; la sección 7 explica cómo se trata.

## El progreso para un resultado creciente y para uno decreciente

Imagina que viajas de una ciudad a otra. Cuando alguien pregunta «¿cuánto llevas?», no importa si vas hacia el norte o hacia el sur: dices qué fracción del camino total has recorrido. Si son 400 km y llevas 100, llevas la cuarta parte. El **progreso** (*progress*) de un resultado es exactamente eso: la fracción del camino entre la **línea base** (*baseline*, el punto de partida) y la **meta** (*target*) que ya se recorrió.

En palabras, para cualquier resultado:

> progreso = (lo que cambió desde la base) ÷ (lo que había que cambiar en total)

Con símbolos, y dependiendo de hacia dónde mejora el resultado:

- **Resultado decreciente** (mejora al bajar, como un costo): progreso = (base − actual) ÷ (base − meta).
- **Resultado creciente** (mejora al subir, como un nivel de servicio): progreso = (actual − base) ÷ (meta − base).

Las dos son la misma fórmula con los signos consistentes: el numerador es «cuánto avancé» y el denominador, «cuánto tenía que avanzar», los dos medidos en el sentido en que el resultado mejora. Con los datos de Alimentos Ejemplo:

- **Costo de material por caja (decreciente).** Base 13,50, meta 12,15, actual 13,05. Hay que bajar 13,50 − 12,15 = 1,35 y se bajó 13,50 − 13,05 = 0,45. Progreso = 0,45 ÷ 1,35 = **33,3 %**.
- **OTIF de la empresa (creciente).** La meta de Federico Lagos, el director de operaciones, es subir el OTIF (*On Time In Full*, el porcentaje de pedidos entregados a tiempo y completos) de 88 % a 95 %. Si hoy estuviera en 91 % (un valor de ejemplo), el progreso sería (91 − 88) ÷ (95 − 88) = 3 ÷ 7 = **42,9 %**.

Dos cuidados. Primero, **el progreso no es el cambio porcentual**. El costo bajó 3,3 % respecto de la base (0,45 ÷ 13,50), pero la meta era bajar 10 %; el progreso compara los dos cambios: 3,3 % ÷ 10 % = 33,3 %. Un «−3,3 %» a solas parece poco o mucho según no se sepa a qué se compara. Segundo, **el progreso se mide contra la meta de su propio resultado**: el 33,3 % del costo de material y el 42,9 % del OTIF no se suman ni se promedian entre sí, porque cada uno es una fracción de un camino distinto.

*Diagrama: **El progreso, en una recta.** Arriba, el costo de material por caja, que baja: base 13,50, meta 12,15 y valor actual 13,05, que está al 33,3 % del camino. Abajo, el OTIF de la empresa, que sube: base 88, meta 95 y un valor de ejemplo de 91, al 42,9 %. A los lados de cada recta, en rojo, valores fuera de la escala: un costo de 13,60 da −7,4 % y uno de 12,00 da 111,1 %; un OTIF de 86 da −28,6 % y uno de 97, 128,6 %. Esos valores no se recortan. Debajo de cada recta, la fórmula con los números.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html#05-diagrama-1))

## Cuando la meta es igual a la base, y por qué no se recorta el dato a 0–100 %

**Cuando la meta es igual a la base.** Si base y meta coinciden, el denominador (cuánto había que cambiar) es cero, y no se puede dividir por cero: el progreso **no está definido**. Pasa con los resultados de «mantener»: por ejemplo, un resultado que dijera «mantener el OTIF en 88 % mientras se cambia de operador logístico» (un caso imaginario). No hay camino que recorrer, y por eso un porcentaje de avance no tiene sentido. Esos resultados se juzgan de otra manera: con una **banda aceptable** (el valor debe estar entre dos límites) y con el mismo vocabulario de estados, sin porcentaje de avance. El validador del capítulo 4 rechaza un contrato de «mejorar» cuya meta sea igual a su base, justamente para que no entre una división por cero al sistema.

**Por qué no se recorta a 0–100 %.** Es tentador forzar el progreso a ese rango, porque «un porcentaje no puede pasar de 100». Pero al recortarlo se pierde información que importa:

- Un progreso **negativo** significa que el resultado se está **alejando** de la meta. Si el costo sube a 13,60, el progreso es (13,50 − 13,60) ÷ 1,35 = **−7,4 %**. Mostrarlo como 0 % esconde la señal más útil: que va para atrás.
- Un progreso **superior a 100 %** significa que se **pasó de la meta**. Si el costo baja a 12,00, el progreso es **111,1 %**. Puede ser una buena noticia, o una señal de que la meta estaba floja, o de que el dato tiene un error; en los tres casos conviene verlo.

La regla es: **el dato que se guarda y se analiza conserva su valor real; solo el dibujo de la barra se detiene en 0 y en 100 %**. Para la pantalla, una barra que no se sale de su caja es razonable; pero junto a ella va el número, sin recortar.

> **Laboratorio interactivo: Calculadora de progreso**
>
> Elige un resultado que baja (el costo de material) o uno que sube (el OTIF) y mueve la línea base, la meta y el valor actual. Mira el progreso real y la barra, que se detiene en 0 y 100 %. Prueba cuatro cosas: un valor que se aleja de la meta (progreso negativo), uno que la pasa, una meta igual a la base y la casilla «No hay observación del periodo».
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html#05-lab-1

## La trayectoria esperada: hitos de resultado que no son lineales

El 33,3 % de septiembre, ¿es mucho o es poco? Depende de **dónde se esperaba estar**. La **trayectoria esperada** (*expected trajectory*) del contrato es la respuesta: una lista de hitos con fecha. En OUT-COM-001 son 13,45 al 30 de junio, 12,80 al 30 de septiembre y 12,15 al 31 de diciembre. No es una recta, porque los contratos anuales de harinas entran en vigor en julio: antes casi nada puede moverse, y después el costo baja más rápido.

Entre dos hitos se interpola en línea recta, mes a mes (una convención de este curso; otras empresas usan días). Así, el valor esperado al 31 de agosto es 13,45 − (0,65 ÷ 3) × 2 ≈ **13,02** (13,0167 sin redondear), y su progreso esperado, (13,50 − 13,0167) ÷ 1,35 = **35,8 %**. Antes de junio, el contrato no fija hitos; para la tabla se interpola entre la línea base y el hito de junio. Los demás valores salen igual:

| Mes | Costo real | Progreso real | Progreso esperado | Brecha |
|---|---|---|---|---|
| Abril | 13,48 | 1,5 % | 2,5 % | −1,0 pp |
| Mayo | 13,46 | 3,0 % | 3,1 % | −0,1 pp |
| Junio | 13,42 | 5,9 % | 3,7 % | +2,2 pp |
| Julio | 13,28 | 16,3 % | 19,8 % | −3,5 pp |
| Agosto | 13,16 | 25,2 % | 35,8 % | −10,6 pp |
| Septiembre | 13,05 (prelim.) | 33,3 % | 51,9 % | −18,5 pp |

El 13,05 de septiembre es una lectura **preliminar** (la contabilidad cierra el mes el 13 de octubre); por eso la fila lo dice, y más adelante se explica cómo se muestra el estado calculado con ella. «pp» quiere decir **puntos porcentuales**: la diferencia entre dos porcentajes (25,2 % contra 35,8 % son 10,6 pp, no «10,6 %»). La tabla cuenta la historia del piloto. Hasta junio, el costo iba casi donde se esperaba. Desde julio, cuando debía acelerar, la brecha crece cada mes.

Ahora fíjate en lo que cambia si se usara una **recta** de enero a diciembre. Con una recta, a septiembre se esperaría el 75 % y el 33,3 % real parecería un fracaso de 41,7 pp. Con los hitos del contrato, la brecha es de 18,5 pp: sigue siendo mala, pero es la medida correcta del retraso. Por eso la trayectoria forma parte del contrato y se acuerda al principio: una trayectoria elegida después, para parecer en camino, sería hacer trampa con la regla. Esta comparación entre lo planificado y lo real a cada fecha es la misma idea de una técnica clásica de la gestión de proyectos, el **valor ganado** (*earned value management*), que compara el avance real con el **valor planificado** a esa fecha ([explicación general en Wikipedia](https://en.wikipedia.org/wiki/Earned_value_management)).

*Diagrama: **Tres líneas para el mismo costo.** En el eje vertical, el costo de material por caja de 12,00 a 13,60; en el horizontal, de diciembre de 2026 a diciembre de 2027. La recta punteada baja parejo de 13,50 a 12,15. La trayectoria esperada del contrato, en azul, es casi plana hasta junio (13,45), baja a 12,80 en septiembre y llega a 12,15 en diciembre. La línea negra son los valores reales de abril a septiembre (13,48, 13,46, 13,42, 13,28, 13,16 y 13,05). En septiembre, el real queda 0,25 por encima de la trayectoria.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html#05-diagrama-2))

## Los seis estados: en curso, en riesgo, desviado, bloqueado, evidencia insuficiente y alcanzado

Del progreso, la trayectoria y el resto de las señales, el sistema saca un **estado** (*status*): una palabra que dice qué atención pide el resultado. El modelo del curso usa seis. Como pasa con un semáforo, el color ayuda, pero **cada estado se escribe con texto**: a quien no distingue los colores, a quien imprime en blanco y negro y a quien lo lee un lector de pantalla, el color no le dice nada.

| Estado | Cuándo | Qué se hace |
|---|---|---|
| **En curso** | La trayectoria y los límites son aceptables | Seguir; la evidencia está disponible a pedido |
| **En riesgo** | El pronóstico no alcanza la meta o el retraso frente a la trayectoria es relevante | Diagnóstico, alternativas y quizá escalamiento |
| **Desviado** | Un límite se vulneró o hay un incumplimiento material | Contener y escalar según el contrato |
| **Bloqueado** | Una dependencia o una autorización impide avanzar | Pedir la decisión a quien corresponde |
| **Evidencia insuficiente** | Los datos están desactualizados, incompletos o se contradicen | No afirmar nada; corregir y validar |
| **Alcanzado** | La meta está verificada y los límites se cumplen | Aceptar y vigilar la sostenibilidad |

Estas condiciones son **orientativas**: cada empresa fija las suyas en el contrato (por ejemplo, cuántos puntos de retraso son «relevantes»). En este curso, para tener algo concreto, un retraso relevante es **más de 10 pp** frente a la trayectoria, y el orden en que el sistema pregunta es el de la figura: primero, ¿los datos están al día? (si no, no se puede afirmar nada, ni bueno ni malo); después, ¿la meta ya se alcanzó y verificó?; después, ¿se vulneró un límite? (un límite vulnerado manda, aunque el progreso vaya bien); después, ¿algo impide avanzar?; y por último, ¿va en camino de fallar? Si ninguna respuesta es «sí», el resultado está **en curso**. Aplicado a septiembre: datos preliminares pero presentes, meta no alcanzada, límites cumplidos, sin bloqueos, brecha de 18,5 pp y pronóstico que no alcanza la meta: **«En riesgo»**.

*Diagrama: **En qué orden se decide el estado.** Cinco preguntas encadenadas de arriba abajo; a la derecha de cada una, el estado que resulta si la respuesta es sí y qué se hace. ¿Faltan datos o están desactualizados? Evidencia insuficiente. ¿La meta está verificada y los límites se cumplen? Alcanzado. ¿Algún límite se vulneró? Desviado. ¿Una dependencia o una autorización impide avanzar? Bloqueado. ¿El pronóstico no alcanza la meta o la brecha pasa la tolerancia? En riesgo. Si todas son no, En curso. Cada estado va con texto, no solo con color.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html#05-diagrama-3))

**El mismo resultado puede cambiar de estado en días.** Del viernes 20 al viernes 27 de agosto, el estado del costo de material fue **«Desviado»**, no por la meta, sino por un límite: la semana del 16 al 22 de agosto el **error de comparación** del asistente llegó a 6 % (9 de 150 comparaciones) contra un límite de 2 %. Al corregirse el problema, el estado volvió a «En riesgo», porque el retraso frente a la trayectoria seguía ahí. El estado cambió con el límite, y la meta no tuvo nada que ver. La historia completa (la causa, la decisión DEC-COM-002 del lunes 23 y la corrección del viernes 27) se cuenta en los capítulos [6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html) y [16](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html).

*Diagrama: **El estado del resultado durante la excepción del piloto.** Una cinta de tiempo del 16 de agosto al 11 de septiembre: «En riesgo» hasta el 19, «Desviado» del 20 al 27 y «En riesgo» de nuevo desde el 28. Debajo, tres hitos: el viernes 20 (día 51) se detecta la excepción y la plataforma suspende la ampliación; el lunes 23 (día 54) Sebastián aprueba DEC-COM-002; el viernes 27 (día 58) sale la corrección con el catálogo de unidades equivalentes. Abajo, los errores de comparación: 6 % en la semana del 16 al 22 de agosto y 1,0 % en septiembre, con límite de 2 %.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html#05-diagrama-5))

> **Laboratorio interactivo: ¿En riesgo o en curso?**
>
> El mismo 60 % de progreso, en cuatro situaciones. Parte de septiembre con la trayectoria del contrato y observa el estado. Después cambia, de a una cosa por vez: el mes de lectura (pasa a octubre y noviembre), la trayectoria (de los hitos del contrato a la línea recta), el pronóstico y su incertidumbre, y las casillas de límite vulnerado, dependencia que bloquea y dato que no ha cerrado. Anota qué cambia de estado y por qué.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html#05-lab-2

## El pronóstico con su incertidumbre (las proyecciones a fondo están en «Tableros de indicadores»)

El progreso dice dónde se está; la trayectoria, dónde se debería estar; el **pronóstico** (*forecast*) dice **hacia dónde se va** si las cosas siguen como van. Una línea que se prolonga es un pronóstico simple. Las últimas tres bajas mensuales del costo fueron 0,14 (julio), 0,12 (agosto) y 0,11 (septiembre), en promedio unos 0,12 por mes: tres meses más a ese ritmo llevarían de 13,05 a unos 12,69 en diciembre. El pronóstico oficial del tablero, hecho a fines de septiembre, es **12,70**.

Una cifra sola, sin embargo, aparenta una certeza que no tiene. Por eso el pronóstico se informa con un **intervalo** (*interval*): la banda donde se espera que caiga el valor con una probabilidad dicha de antemano. El del 80 % va de **12,45 a 12,95**: se espera que en ocho de cada diez casos parecidos el costo de diciembre quede entre esos dos valores. La meta, **12,15, queda fuera**, por debajo del extremo más optimista. Ese es el criterio de «En riesgo» que usa el contrato: no basta con que el centro del pronóstico quede lejos de la meta; la meta tiene que quedar fuera de lo razonablemente posible.

Para llegar, el costo tendría que bajar de 13,05 a 12,15 en tres meses: **0,30 por mes**, más del doble del ritmo de los últimos tres meses. La brecha entre el pronóstico y la meta es de 0,55 USD por caja, un 4,1 % del costo, que a razón de US$0,27 M de EBITDA por cada 1 % de material son unos **US$1,1 millones** de los 2,7 que la meta prometía, a volumen constante. Eso es lo que Ricardo necesita saber, y lo que la palabra «En riesgo» le resume.

Cómo se construye un intervalo, por qué se abre cuanto más lejos se mira y cómo no engañarse con él se explica en [«Tableros de indicadores»](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html), que es el dueño de ese tema. Aquí hay que quedarse con tres ideas. **El pronóstico se rehace cada mes**, y el intervalo se cierra a medida que llegan datos. **Un pronóstico es tan bueno como sus supuestos**: no incluye lo que el método no vio (una crisis de proveedores, un salto del dólar). Y **el contrato lo usa en una regla de escalamiento**: si la meta queda fuera del intervalo dos meses seguidos, el caso va al comité de desempeño. Si el pronóstico de octubre vuelve a dejarla fuera, serán dos lecturas seguidas.

*Diagrama: **El pronóstico de fines de septiembre.** Los valores reales de junio a septiembre (13,42, 13,28, 13,16 y 13,05), la trayectoria esperada punteada (hitos de 12,80 en septiembre y 12,15 en diciembre) y, desde septiembre, el pronóstico a 12,70 con su banda del 80 % (12,45 a 12,95) que se abre hacia diciembre. La meta de 12,15 queda fuera de la banda, por debajo. Un recuadro resume: hay que bajar 0,30 por mes y el ritmo reciente es 0,12; estado, «En riesgo (preliminar)»: el 13,05 de septiembre todavía no tiene cierre contable.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html#05-diagrama-4))

### Práctica (en la terminal): Calcular progreso, brecha y estado con un script de Python

Vas a calcular el progreso real y el esperado de cada mes del piloto y el estado de septiembre con una regla simple. No necesita bibliotecas: solo Python 3 ([guía de instalación y entornos](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)). Guarda este script como `progreso.py`:

```
BASE, META = 13.50, 12.15

# Valores reales mensuales (USD por caja) y la trayectoria esperada del contrato
REAL = {"abr": 13.48, "may": 13.46, "jun": 13.42, "jul": 13.28, "ago": 13.16, "sep": 13.05}
HITOS = {"jun": 13.45, "sep": 12.80, "dic": 12.15}     # valores de fin de mes
MESES = ["ene", "feb", "mar", "abr", "may", "jun", "jul", "ago", "sep", "oct", "nov", "dic"]

def progreso(base, meta, actual):
    """(base - actual) / (base - meta): sirve igual si el resultado sube o baja."""
    if actual is None:
        return None                      # sin observación: no disponible
    if base == meta:
        return None                      # el progreso no está definido
    return (base - actual) / (base - meta)

def esperado(mes):
    """Valor esperado al cierre de un mes, interpolando entre hitos por meses."""
    puntos = [(MESES.index("dic") - 12, BASE)] + [(MESES.index(m), v) for m, v in HITOS.items()]
    i = MESES.index(mes)
    for (m0, v0), (m1, v1) in zip(puntos, puntos[1:]):
        if m0 <= i <= m1:
            return v0 + (v1 - v0) * (i - m0) / (m1 - m0)

def pct(x):
    return "n/d" if x is None else f"{x * 100:.1f} %".replace(".", ",")

print("mes   real   progreso   esperado   brecha")
for mes, real in REAL.items():
    p = progreso(BASE, META, real)
    e = progreso(BASE, META, esperado(mes))
    brecha = (p - e) * 100
    print(f"{mes}   {real:.2f}   {pct(p):>8}   {pct(e):>8}   {brecha:+.1f} pp".replace(".", ","))

# Casos límite
print()
print("Meta igual a la base:", pct(progreso(13.50, 13.50, 13.20)))
print("Sin dato del mes:    ", pct(progreso(BASE, META, None)))
print("Costo sube a 13,60:  ", pct(progreso(BASE, META, 13.60)))
print("Costo baja a 12,00:  ", pct(progreso(BASE, META, 12.00)))
print("OTIF 88 -> 95, hoy 91:", pct(progreso(88, 95, 91)))

# Estado según una regla simple (orientativa)
def estado(prog, esp, pron, mitad_banda, limite_vulnerado=False, dato_viejo=False):
    if dato_viejo:
        return "Evidencia insuficiente"
    if prog is not None and prog >= 1 and not limite_vulnerado:
        return "Alcanzado"
    if limite_vulnerado:
        return "Desviado"
    if pron - mitad_banda > META:           # ni el mejor extremo del 80 % llega a la meta
        return "En riesgo"
    if prog is not None and esp - prog > 0.10:
        return "En riesgo"
    return "En curso"

print()
p = progreso(BASE, META, REAL["sep"])
e = progreso(BASE, META, esperado("sep"))
print("Septiembre, pronóstico 12,70 ± 0,25:", estado(p, e, 12.70, 0.25))
print("Igual, con 6 % de errores (límite 2 %):", estado(p, e, 12.70, 0.25, limite_vulnerado=True))
print("Igual, con el pronóstico en 12,30 ± 0,25:", estado(p, e, 12.30, 0.25))
```

```
# Windows
python progreso.py

# macOS y Linux
python3 progreso.py
```

1. Compara la tabla que imprime con la de la sección de la trayectoria: debe dar 33,3 % de progreso y 51,9 % esperado en septiembre, con −18,5 pp de brecha. La coma decimal la pone el script con `.replace`.
2. Mira los cinco casos límite: la meta igual a la base y la falta de dato dan `n/d`; el costo de 13,60 da −7,4 % y el de 12,00 da 111,1 %.
3. Cambia `HITOS` para que septiembre sea `13.05` (una trayectoria elegida «a posteriori») y vuelve a ejecutar. ¿Qué pasa con la brecha de septiembre y con el estado?
4. Cambia el pronóstico de la tercera línea de estado a `12.30` y mira por qué sigue en «En riesgo».

**Qué observar:** las dos primeras líneas de estado dan «En riesgo» y «Desviado»: el mismo progreso, el mismo mes, y lo único que cambia es que un límite se vulneró. La tercera sigue en «En riesgo» aunque la meta ya cabe en el intervalo (12,30 − 0,25 = 12,05), porque la brecha de 18,5 pp con la trayectoria supera la tolerancia de 10 pp: son dos señales independientes. En el paso 3, la brecha de septiembre baja a cero, y julio y agosto pasan a ir «adelantados», sin que el costo haya mejorado (el estado sigue en «En riesgo» solo porque el pronóstico aún no alcanza la meta): por eso la trayectoria se acuerda en el contrato y no después.

## Comparar solo lo comparable: alcance, periodo, moneda y mezcla

Un progreso del 33,3 % es una comparación: 13,05 contra 13,50. Pero esa comparación solo vale si los dos números **se pueden poner uno al lado del otro**. Cuatro cosas hay que revisar antes.

- **El alcance.** ¿Las mismas cajas equivalentes y las mismas categorías? La excepción del piloto vino de ahí (kilos contra sacos de 25 kg, rollos contra metros) y se cuenta completa en el [capítulo 6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html).
- **El periodo.** La base, 13,50, es el promedio de **todo 2026**; septiembre es **un solo mes**. Si el costo tiene **estacionalidad** (*seasonality*: patrones que se repiten cada año, como más compras antes de una temporada), comparar un mes con un promedio anual puede dar una brecha que no existe. Por eso cada mes se compara con su hito de la trayectoria, y no con la base.
- **La moneda.** Los resultados del contrato están en dólares, pero una parte del material se paga en pesos: el tipo de cambio fue 1.155 pesos por dólar en julio, 1.160 en agosto y 1.165 en septiembre. Cuando el peso vale menos, el mismo material cuesta menos dólares sin que nadie compre mejor. De la baja de 0,45 USD por caja, unos 0,05 son efecto del tipo de cambio.
- **La mezcla.** Si se compra proporcionalmente más de los insumos baratos, el costo por caja baja sin que nadie negocie un mejor precio. Unos 0,08 de la baja son mezcla de productos.

Estas dos últimas cifras (0,05 y 0,08) salen del **puente del costo** que arma Valeria Saavedra, la directora financiera, y que se detalla en el [capítulo 12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html). La idea es general: antes de decir que algo mejoró, se separan los cambios que no dependen del trabajo hecho. El [capítulo 11 de «Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/11-precio-volumen-mezcla-y-varianza.html) explica a fondo cómo se separan precio, volumen y mezcla.

*Diagrama: **Cuatro preguntas antes de comparar dos números.** Alcance: ¿mismas cajas equivalentes y categorías? (la trampa del piloto: kilos contra sacos de 25 kg, rollos contra metros). Periodo: ¿un mes contra un promedio anual? (la base 13,50 es el promedio de 2026). Moneda: ¿en la misma moneda? (el tipo de cambio explica 0,05 de la baja de 0,45). Mezcla: ¿se compró lo mismo? (la mezcla de productos explica 0,08). Cada tarjeta trae su remedio.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html#05-diagrama-6))

## Sin observaciones evaluables, «no disponible», nunca 0 % ni 100 %

Cuando no hay con qué calcular, la respuesta correcta es **«no disponible»**. No un cero, y mucho menos un cien. Hay tres casos que se confunden con facilidad:

1. **El dato todavía no existe.** El costo de un mes se conoce cuando cierra la contabilidad, nueve días hábiles después del fin del mes. Hasta entonces, para ese mes, la regla estricta dice que el estado es «Evidencia insuficiente». En el día 90, Alimentos Ejemplo se aparta de ella **por decisión explícita** y muestra **«En riesgo (preliminar)»**: calcula el estado con el 13,05 de septiembre, lo rotula «preliminar» con la fecha del cierre (el 13 de octubre) y no lo presenta como definitivo. El porqué: Ricardo decide el 12 de octubre, antes del cierre, y un estado «Evidencia insuficiente» no le diría que la meta de diciembre está fuera del pronóstico, que es lo que la lectura preliminar ya muestra. Cuando la contabilidad cierre, el rótulo se quita y, si la cifra cambia, el estado se recalcula. Una lectura preliminar sin rótulo es el origen de muchas discusiones («¿ese número es el bueno?»).
2. **No hay casos que medir.** Imagina una semana en la que nadie hizo comparaciones con el asistente. Su tasa de errores es 0 de 0 comparaciones. Si se muestra **0 %**, parece una semana perfecta, y el límite del 2 % «se cumple» sin haberse probado. Si se muestra 100 %, parece un desastre. La respuesta correcta es «no disponible» y, al lado, el denominador (0 comparaciones). Informar siempre el **denominador** (cuántos casos hay detrás de un porcentaje) evita esta confusión; el [capítulo 13](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html) lo hace regla para todos los indicadores del modelo.
3. **La meta es igual a la base.** La fórmula no se puede evaluar, y lo que se informa es la banda, como se vio en la sección 2.

La razón de fondo es de honestidad: 0 % y 100 % son afirmaciones («nadie avanzó», «todo se logró»), y «no disponible» es la forma de decir «no lo sé todavía». En una base de datos, ese estado se llama valor nulo y se distingue de un cero ([explicación en Wikipedia](https://en.wikipedia.org/wiki/Null_%28SQL%29)): el sistema debe guardarlo como nulo y no reemplazarlo por 0.

> **En la práctica.** La fórmula del progreso es corta, pero hay que escribirla con sus protecciones. En una **hoja de cálculo**: `=SI(base=meta; "No definido"; (base-actual)/(base-meta))`. En **Power BI** (una herramienta de BI, *Business Intelligence*; a diciembre de 2026, solo como ejemplo del mercado), la función `DIVIDE` del lenguaje DAX (*Data Analysis Expressions*) devuelve un valor en blanco cuando el denominador es cero, justo lo que se quiere ([documentación](https://learn.microsoft.com/en-us/dax/divide-function-dax)). En **SQL**, `(base - actual) * 1.0 / NULLIF(base - meta, 0)` devuelve nulo cuando la meta es igual a la base, y el nulo se propaga sin convertirse en 0. Para el pronóstico, la hoja de cálculo trae `FORECAST.ETS` y `FORECAST.ETS.CONFINT` ([referencia](https://support.microsoft.com/en-us/office/forecasting-functions-reference-897a2fe9-6595-4680-a0b0-93e0308d5f6e)), y las herramientas de BI dibujan la banda. Camila no calcula esto a mano cada mes: **Tomás Quintero**, el analista de BI, lo construye una vez sobre el tablero existente, y el estado se recalcula con cada observación nueva (el evento `kpi.observed` del [capítulo 15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html)).

La idea clave: **El estado depende de la trayectoria, el pronóstico y la calidad de la evidencia, no solo del porcentaje.**

### Pruébate

- **¿Cuál es el progreso del costo de material con base 13,50, meta 12,15 y valor actual 13,05?**
  Respuesta: (13,50 − 13,05) ÷ (13,50 − 12,15) = 0,45 ÷ 1,35 = 33,3 %.
- **¿Por qué se usa la misma fórmula, con los signos cambiados, para un resultado que baja y para uno que sube?**
  Respuesta: Porque en los dos casos se mide qué fracción del camino entre la base y la meta se recorrió, en el sentido en que el resultado mejora.
- **¿Por qué no se recorta el progreso a 0–100 %?**
  Respuesta: Porque un valor negativo dice que el resultado se aleja de la meta y uno superior a 100 % dice que se pasó (o que el dato tiene un error). Solo la barra se detiene en 0 y 100; el dato real se conserva.
- **Un resultado está en 60 % de progreso. ¿Está en riesgo?**
  Respuesta: Depende de la fecha y de la trayectoria. Si en septiembre se esperaba 51,9 %, va adelantado; si en noviembre se esperaba cerca de 84 %, va atrasado. Además cuentan el pronóstico y los límites.
- **¿Qué estado tiene un resultado con la meta casi alcanzada pero con un límite vulnerado?**
  Respuesta: «Desviado»: un límite vulnerado manda sobre el progreso.
- **La meta de 12,15 queda fuera del intervalo del 80 % del pronóstico (12,45 a 12,95). ¿Qué estado resulta y por qué?**
  Respuesta: «En riesgo»: ni el extremo más optimista de lo que se espera razonablemente llega a la meta.
- **Una semana sin comparaciones, ¿cuál es la tasa de error?**
  Respuesta: No disponible (0 de 0): no es 0 %, que parecería perfecta, ni 100 %. Se informa también el denominador.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el valor ganado (*earned value*) y cómo se calculan sus índices de desempeño del cronograma y del costo?
   Pista: busca «earned value management SPI CPI».
2. ¿Qué es la estacionalidad en una serie de tiempo y cómo se separa de la tendencia?
   Pista: busca «descomposición estacional STL».
3. ¿Qué es un valor nulo en una base de datos y en qué se diferencia de un cero o de un texto vacío?
   Pista: busca «NULL SQL tres valores de verdad».
4. ¿Por qué cambia el costo en dólares de un insumo comprado en pesos cuando cambia el tipo de cambio?
   Pista: busca «efecto del tipo de cambio en costos».
5. ¿Qué significa que un intervalo sea «del 80 %» y por qué no es lo mismo que «80 % seguro»?
   Pista: busca «prediction interval vs confidence interval».

### Para saber más

- [Tableros de indicadores: intervalos y escenarios](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html) · curso
- [Tableros de indicadores: avance y ritmo](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html) · curso
- [Hyndman y Athanasopoulos: intervalos de predicción](https://otexts.com/fpp3/prediction-intervals.html) · lectura
- [Gestión del valor ganado](https://en.wikipedia.org/wiki/Earned_value_management) · lectura
- [Microsoft: la función DIVIDE de DAX](https://learn.microsoft.com/en-us/dax/divide-function-dax) · documentación
- [Microsoft: funciones de pronóstico de Excel](https://support.microsoft.com/en-us/office/forecasting-functions-reference-897a2fe9-6595-4680-a0b0-93e0308d5f6e) · documentación
