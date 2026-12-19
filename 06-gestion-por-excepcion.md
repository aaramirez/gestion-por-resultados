---
titulo: "Gestión por excepción: atención proporcional al impacto"
curso: "Gestión por resultados con IA"
posicion: "Capítulo 06 de 16"
url: https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Gestión por excepción: atención proporcional al impacto

*El lunes 23 de agosto de 2027, Camila Rojas abre la lista de avisos de la semana anterior: 23 avisos de cinco fuentes sobre el piloto de compras. Ricardo Benavides no recibió ninguno, y ninguno pedía su decisión. Este capítulo enseña por qué, qué hace que una diferencia merezca la atención de alguien, cómo fluye una excepción desde la medición hasta la corrección o la decisión, cómo se fijan la materialidad y los umbrales, cómo se deduplican los avisos, a quién se escala y en cuánto tiempo, qué casos siguen el protocolo de incidentes aunque no cuesten dinero y cómo evitar que ahorrar atención se convierta en esconder información. Harás dos laboratorios y una práctica con Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html.

El lunes 23 de agosto de 2027, a las ocho de la mañana, **Camila Rojas**, gerente de control de gestión de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), abre la lista de avisos que el piloto de compras generó entre el lunes 16 y el domingo 22: **23 avisos** de cinco fuentes: el **ERP** (*Enterprise Resource Planning*, el sistema donde la empresa registra compras, inventario y contabilidad), el **BI** (*Business Intelligence*, las herramientas de análisis y tableros), los correos de las áreas, el tablero y el asistente de **inteligencia artificial** (IA, *Artificial Intelligence*). Si **Ricardo Benavides**, el director general, los hubiera recibido uno por uno, habría dedicado la mañana a leerlos. No recibió ninguno.

Camila los agrupa y encuentra **6 problemas distintos**. **Dos** piden una decisión: una de unidades de medida, que le toca a **Sebastián Prieto**, gerente de compras, y una de despacho, que le toca a **Federico Lagos**, director de operaciones. **Ninguna** pide la decisión de Ricardo. Esa misma mañana Sebastián aprueba la suya. Ricardo la verá resumida en su *brief* (el resumen para decidir) del viernes, sin un aviso aparte.

Los hechos del capítulo son **ficción** pensada para enseñar: la empresa, las personas, las fechas (la historia ocurre entre junio y octubre de 2027) y las cifras son inventadas. Lo que se dice de autores, métodos y productos lleva su fuente. Del capítulo [5](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html) usamos los seis estados de un resultado y el pronóstico; del [4](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html), los límites y las reglas de escalamiento del contrato OUT-COM-001.

## Una excepción no es cualquier diferencia: impacto, riesgo, falta de autoridad o incertidumbre

Piensa en la sala de urgencias de un hospital. La enfermera de triaje no llama al director del hospital por cada paciente: clasifica. Un esguince espera; un infarto pasa de inmediato; un caso que necesita un especialista que ella no es se deriva. Atender a todos con la misma urgencia agotaría al personal y dejaría esperando a quien más lo necesita.

La **gestión por excepción** (*management by exception*) aplica esa lógica a una empresa: se supervisa todo, pero solo se interviene donde hay algo fuera de lo normal. No es una idea de la era de la IA. La atribuyen a Frederick W. Taylor, que la discutió en *Shop Management* (1903) ([resumen y fuentes](https://en.wikipedia.org/wiki/Management_by_exception)). Lo nuevo es que hoy los datos y los agentes permiten supervisar todo a bajo costo, y por eso el problema ya no es ver, sino decidir **qué merece la atención de una persona**.

Una **excepción** (*exception*) no es cualquier diferencia entre lo esperado y lo observado. Es una situación que pide una actuación adicional por al menos una de cuatro razones:

- **Impacto:** mueve de forma material la meta o el dinero. El costo del material que llega a 13,05 USD por caja cuando se esperaba 12,80 es de este tipo.
- **Riesgo:** vulnera un límite de calidad, seguridad, presupuesto o servicio. Los errores de comparación del asistente en 6 % contra un límite de 2 %.
- **Falta de autoridad:** quien lo ve no puede corregirlo solo. Dar de alta un proveedor alternativo de harinas necesita una aprobación humana.
- **Incertidumbre:** falta evidencia para saber si hay un problema. El costo de agosto no se conoce hasta que cierra la contabilidad, nueve días hábiles después.

Una diferencia que no cumple ninguna de las cuatro **no es una excepción**: se registra, queda disponible bajo demanda y nadie recibe un aviso. Que el rechazo de materia prima en recepción suba de 1,2 % a 1,3 % es una diferencia; mientras el límite sea 1,5 % y el impacto sea pequeño, no es una excepción.

*Diagrama: **Qué convierte una diferencia en excepción.** Arriba, una diferencia entre lo esperado y lo observado. Debajo, cuatro preguntas (impacto, riesgo, falta de autoridad, incertidumbre), cada una con su ejemplo del piloto de compras. Si ninguna se cumple, abajo: se registra y no se avisa a nadie. Se lee de arriba abajo; basta con que una de las cuatro se cumpla.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html#06-diagrama-1))

Dos aclaraciones evitan malentendidos. Primero, la excepción **no es el estado «Desviado»**: «Desviado» es uno de los seis estados de un resultado (capítulo 5); una excepción puede aparecer con un resultado «En riesgo», «Bloqueado» o con «Evidencia insuficiente». Segundo, esto no es «gestionar por sorpresa»: el resultado se mide todo el tiempo y la evidencia está siempre disponible. Lo que cambia es **quién recibe un aviso y cuándo**.

## El flujo: medir y pronosticar, analizar causa y alternativas, corregir dentro de la autoridad o crear una decisión

Una excepción sigue siempre el mismo camino, que el modelo expresa en siete pasos:

1. **Medir y pronosticar.** La plataforma compara cada observación con la trayectoria esperada y con los límites, y recalcula el pronóstico (capítulo [5](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html)).
2. **¿Hay desvío material o riesgo?** Si no, continúa y registra. Si sí, hay una excepción.
3. **Analizar causa y alternativas.** Un agente o una persona busca por qué ocurrió y qué opciones hay.
4. **¿La acción está autorizada y controlada?** Si lo que hay que hacer cae dentro de lo que el contrato permite sin pedir permiso, se hace.
5. **Si no está autorizada, crear un objeto de decisión** con la pregunta, las alternativas y la recomendación (el capítulo [7](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html) explica qué es y cómo se gestiona).
6. **El responsable decide**, con su autoridad.
7. **Corregir y verificar**, y volver a medir.

*Diagrama: **El flujo de una excepción.** Los pasos del 1 al 7, con los dos puntos de decisión en rombo: «¿Desvío material o riesgo?» y «¿Acción autorizada y controlada?». A la derecha, la rama sin excepción (continuar y registrar) y la rama sin autoridad (objeto de decisión y responsable que decide). A la izquierda, la flecha de vuelta a medir. Abajo, el recorrido de la excepción del piloto, con los números de los pasos.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html#06-diagrama-2))

Así ocurrió en el piloto. Desde el lunes 16 de agosto (día 47), con 10 compradores usando el asistente, el uso subió, y los **errores de comparación** subieron más: 9 de 150 comparaciones, **6 %**, contra un límite de **2 %**. El **viernes 20 de agosto (día 51)** la plataforma lo detectó y emitió el evento `exception.detected` (los eventos los explica el capítulo [15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html)). Tres cosas pasaron enseguida:

- El resultado pasó a **«Desviado»** por un límite vulnerado, no por la meta.
- La plataforma **suspendió la ampliación** del asistente, como manda la política: eso estaba autorizado sin pedir permiso.
- Un análisis encontró la causa: **unidades distintas**. En las harinas se comparaban kilos contra sacos de 25 kg, y en el film de empaque, rollos contra metros. La corrección propuesta era normalizar las unidades.

Corregir las unidades implicaba cambiar un procedimiento y pausar un plan aprobado, algo fuera de lo que el asistente puede hacer solo. Así que se creó el objeto de decisión **DEC-COM-002** «Normalizar las unidades y pausar la ampliación». Sebastián, que tiene la autoridad, la aprobó el lunes 23; **Diana Cuevas**, analista de datos maestros, cargó el catálogo de unidades equivalentes, y la corrección salió el viernes 27 (día 58). En septiembre los errores bajaron a **1,0 %**.

El flujo también cubre los falsos avisos: si en el paso 2 no hay desvío material, lo único que ocurre es un registro. Esa es la mayor parte del trabajo del modelo, y nadie la ve.

### Práctica (en la terminal): Detectar excepciones en Python sobre una serie sintética

Vas a escribir un detector corto que lee los umbrales de un bloque YAML (un formato de texto para datos, con sangrías), revisa el costo mensual del material contra su trayectoria, calcula un pronóstico simple a diciembre y revisa los errores semanales del asistente contra su límite. Necesitas Python 3 (el entorno virtual se explica en [«Programación en Python»](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)). Los datos son sintéticos y salen del propio script.

```
# Windows
py -m venv venv-excepciones
venv-excepciones\Scripts\activate
python -m pip install pyyaml

# macOS y Linux
python3 -m venv venv-excepciones
source venv-excepciones/bin/activate
python3 -m pip install pyyaml
```

Guarda este script como `detectar_excepciones.py`:

```
import yaml

CONFIG = """
resultado: Bajar el costo de material por caja
indicador: KPI.PROCUREMENT.MATERIAL_UNIT_COST
meta: 12.15
fecha_meta: 2027-12-31
tolerancia_trayectoria_pct: 1.0     # desvío tolerado contra la trayectoria esperada
ancho_intervalo: 0.25               # medio ancho del intervalo del pronóstico (80 %)
trayectoria:                        # hitos esperados (no lineales)
  2027-06: 13.45
  2027-09: 12.80
  2027-12: 12.15
limites:
  errores_comparacion_max_pct: 2.0
"""

# Observaciones mensuales del costo de material (USD por caja)
COSTO = {"2027-04": 13.48, "2027-05": 13.46, "2027-06": 13.42,
         "2027-07": 13.28, "2027-08": 13.16, "2027-09": 13.05}

# Semanas del asistente: (lunes de la semana, comparaciones, errores)
SEMANAS = [("2027-08-02", 80, 1), ("2027-08-09", 90, 1), ("2027-08-16", 150, 9),
           ("2027-08-23", 160, 5), ("2027-08-30", 170, 3), ("2027-09-06", 170, 2),
           ("2027-09-13", 160, 1), ("2027-09-20", 170, 2)]

cfg = yaml.safe_load(CONFIG)
meta, tol = cfg["meta"], cfg["tolerancia_trayectoria_pct"]
valores = list(COSTO.values())

# Trayectoria esperada interpolada entre hitos (por mes)
hitos = {k: v for k, v in cfg["trayectoria"].items()}
orden = sorted(hitos)
def idx(m):
    a, b = m.split("-"); return int(a) * 12 + int(b)
def esperada(m):
    for h0, h1 in zip(orden, orden[1:]):
        if idx(h0) <= idx(m) <= idx(h1):
            f = (idx(m) - idx(h0)) / (idx(h1) - idx(h0))
            return hitos[h0] + f * (hitos[h1] - hitos[h0])

print("== Costo de material contra la trayectoria ==")
for m, v in COSTO.items():
    e = esperada(m)
    if e is None:
        continue
    desv = (v - e) / e * 100
    marca = "EXCEPCION" if desv > tol else "ok"
    print(f"{m}: real {v:.2f}  esperado {e:.2f}  desvío {desv:+.1f} %  {marca}")

# Pronóstico a diciembre: pendiente de los últimos 3 meses, extendida 3 meses
u = valores[-3:]
pend = (u[-1] - u[0]) / 2
pron = u[-1] + pend * 3
lo, hi = pron - cfg["ancho_intervalo"], pron + cfg["ancho_intervalo"]
print(f"\n== Pronóstico a diciembre ==\n{pron:.3f}  (intervalo {lo:.3f} a {hi:.3f})")
if meta < lo:
    print("EXCEPCION (En riesgo): la meta", meta, "queda fuera del intervalo")
else:
    print("ok: la meta está dentro del intervalo")

# Límite de errores del asistente
lim = cfg["limites"]["errores_comparacion_max_pct"]
print("\n== Errores de comparación por semana ==")
for lunes, n, e in SEMANAS:
    p = e / n * 100
    estado = "EXCEPCION (Desviado): límite vulnerado" if p > lim else "ok"
    print(f"{lunes}: {e:>2} de {n:>3} = {p:4.1f} %  {estado}")
```

```
# Windows
python detectar_excepciones.py

# macOS y Linux
python3 detectar_excepciones.py
```

1. Compara lo que imprime con el capítulo: el costo de agosto debe salir con desvío de +1,1 % y el de septiembre con +2,0 %; el pronóstico, cerca de 12,705 con intervalo de 12,455 a 12,955; y la semana del 16 de agosto, 9 de 150 = 6,0 %.
2. Cambia `tolerancia_trayectoria_pct` de 1.0 a 2.5 y vuelve a ejecutar.
3. Cambia `ancho_intervalo` de 0.25 a 0.70 y vuelve a ejecutar.

**Qué observar:** con la tolerancia de 1,0 %, agosto y septiembre son excepciones; con 2,5 %, ninguna. El pronóstico simple coincide con el del capítulo 5 (12,70) pero este script no calcula el intervalo, lo toma del YAML: con un ancho de 0,70, la meta de 12,15 entra en el intervalo y la excepción de «En riesgo» desaparece. Los errores semanales muestran la excepción del piloto: las semanas del 16 y del 23 de agosto quedan sobre el 2 % (6,0 % y 3,1 %) y, desde la del 30 de agosto, hay cuatro seguidas por debajo. Los umbrales cambian lo que se ve, así que viven en una configuración revisada por personas, no escondidos en el código.

## Materialidad y umbrales por resultado

Dos palabras gobiernan quién recibe un aviso. La **materialidad** (*materiality*) es el tamaño a partir del cual una diferencia importa para la decisión que se toma. Es un concepto de la auditoría financiera: un auditor no revisa cada centavo, sino lo que, de estar mal, cambiaría la lectura de los estados financieros ([explicación general](https://en.wikipedia.org/wiki/Materiality_%28auditing%29)). Un **umbral** (*threshold*) es la regla concreta que enciende un aviso: «desvío de más de 1 % contra la trayectoria», «errores sobre 2 %».

La materialidad responde «¿esto importa?» y el umbral responde «¿cuándo avisamos?». Se fijan **por resultado**, no una vez para toda la empresa, porque cada resultado tiene su propio tamaño y su propio ruido. Un 1 % de desvío en el costo de material son US$0,27 millones de *EBITDA* (resultado antes de intereses, impuestos, depreciación y amortización) al año; un 1 % de desvío en las entregas completas y a tiempo (OTIF, *On Time In Full*) pesa otra cosa.

Distinguir tres tipos de regla evita errores:

| Tipo de regla | Qué es | Ejemplo en Alimentos Ejemplo | Se puede relajar |
|---|---|---|---|
| **Límite** (*guardrail*) | Una condición que no se puede cruzar sin escalar | Errores de comparación hasta 2 %; rechazo en recepción hasta 1,5 % | No sin una decisión |
| **Umbral de aviso** | El punto donde se avisa antes de llegar al límite | Aviso a 1,35 % de rechazo, el 90 % del límite | Sí, con revisión |
| **Tolerancia** | Desvío aceptado contra la trayectoria antes de abrir una excepción | 1,0 % contra la trayectoria del costo de material | Sí, con revisión |

Los **límites** y las **tolerancias** no se parecen. Una tolerancia es una regla de ruido: un resultado puede alejarse un poco de lo esperado sin pasar nada. Un límite es una condición del contrato: si se cruza, hay excepción aunque el resto vaya bien. Por eso en el laboratorio de esta sección hay una casilla que dice que un límite vulnerado siempre avisa.

Fijar un umbral es aceptar dos errores posibles. Si es muy bajo, llegan **avisos que no eran nada** (el ruido que cansa a los dueños y los enseña a no leer). Si es muy alto, algunos **problemas reales no avisan** (la excepción que se esconde). No existe un umbral que elimine los dos; se elige el que deja un error pequeño y conocido. En el capítulo sobre [señal o ruido](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html) de «Tableros de indicadores» se ve la misma tensión en un gráfico, y la forma de fijar metas y umbrales de un indicador está en [«Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/09-metas-y-umbrales.html).

Una referencia práctica para series que se vigilan todos los meses son las **cartas de control** (*control charts*) de la calidad industrial, que marcan una observación como anormal cuando sale de unos límites calculados con la variación habitual del proceso ([manual del NIST](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc31.htm)). La idea es la misma: el umbral sale de cuánto varía normalmente el resultado, no de una cifra elegida a ojo.

> **Laboratorio interactivo: Umbral de excepción**
>
> Un mes sintético de quince observaciones de cuatro resultados de Alimentos Ejemplo. Mueve la tolerancia de cada resultado y la materialidad para Ricardo, y mira cuántos avisos reciben los dueños, cuántos llegan a Ricardo y cuántos de los 7 problemas reales se escapan sin avisar. Prueba los botones «mitad» y «doble», y desactiva la casilla de límites para ver qué se pierde.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html#06-lab-1

Los números de partida del laboratorio dan 8 avisos a los dueños, 2 que llegan a Ricardo, ningún problema real escapado y 1 aviso sin problema. Con las tolerancias al doble quedan 3 avisos y se escapan 4 problemas reales; con un cuarto de las tolerancias de partida (un cálculo que muestra la figura, no los controles del laboratorio) llegarían 15 avisos, de los que 8 no eran nada. La figura resume esa curva.

*Diagrama: **Lo que cuesta cada tolerancia.** Para seis escalas de las tolerancias del laboratorio (de un cuarto a cuatro veces las de partida), dos barras: los avisos que no eran nada (a la izquierda, en gris) y los problemas reales que no avisan (a la derecha, de 7, en color de alerta). Con tolerancias bajas sobra ruido; con altas falta atención donde importa; a las de partida se ve el mejor compromiso de este ejemplo.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html#06-diagrama-6))

**Con qué se hace.** Las reglas de umbral viven en la herramienta que ya mide: en las herramientas de BI, como alertas sobre un indicador; en las plataformas de observabilidad, como Grafana, con sus reglas de alerta ([documentación](https://grafana.com/docs/grafana/latest/alerting/)); o en un script como el de la práctica. Lo importante es que el umbral esté **escrito y versionado** junto al contrato del resultado, para que un cambio de umbral sea una decisión visible y no un ajuste silencioso. (Productos nombrados solo como ejemplos públicos a diciembre de 2026; el capítulo [15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html) es el dueño de la lista de herramientas.)

## Deduplicar avisos: un problema, un aviso, un responsable

**Deduplicar** (*deduplicate*) un aviso es reconocer que varios avisos hablan del mismo problema y entregarlos como uno solo, con su cuenta y sus fuentes. Es la mitad del trabajo de la gestión por excepción, porque un problema real casi nunca genera un solo aviso: lo detecta el asistente, lo repite el BI, lo reflejan el tablero y el ERP, y alguien escribe un correo.

En la semana del 16 al 22 de agosto, los 23 avisos eran estos seis problemas:

| Problema | Avisos | Quién decide o actúa |
|---|---|---|
| Unidades distintas en las comparaciones | 9 | Decisión de Sebastián |
| Ventana de descarga ocupada en la recepción de empaque | 4 | Decisión de Federico |
| El tipo de cambio de agosto (1.160) mueve el costo en pesos | 3 | Nadie: dentro de lo esperado, se registra |
| Dato de agosto sin cerrar en contabilidad | 2 | Nadie: evidencia insuficiente hasta el cierre |
| Cotización vencida antes de adjudicar | 2 | La compradora, dentro de su autoridad |
| Rechazo en recepción cerca del límite (1,3 % de 1,5 %) | 3 | Nadie: dentro del límite, se vigila |

El orden de las reglas importa. **Quitar repetidos** (el mismo mensaje de la misma fuente) saca 4 de los 23 avisos y no resuelve el problema. **Agrupar por indicador** deja 8 grupos, porque el problema de unidades aparece a la vez en tres indicadores: errores de comparación, costo del material y cantidades de cotización. Solo **agrupar por causa** llega a 6, uno por problema real. Y existe un criterio tentador que da otro resultado: agrupar por fuente (por ejemplo, «todo lo del BI»). Reduce de golpe la lectura, pero cuatro de las cinco fuentes mezclan problemas distintos con responsables distintos, y se pierde quién debe actuar.

La regla es **un problema, un aviso, un responsable**. Deduplicar **no descarta** nada: cada grupo conserva sus avisos, sus fuentes y su evidencia, y se pueden ver bajo demanda. Cuando uno de esos avisos agrupados resulta ser de otro problema, se separa.

*Diagrama: **De 23 avisos a ninguna decisión para Ricardo.** Seis barras horizontales para la semana del 16 al 22 de agosto: 23 avisos de cinco fuentes; 19 al quitar repeticiones; 8 por indicador; 6 problemas por causa; 2 que piden decisión (unidades, de Sebastián; despacho, de Federico); 0 que piden la de Ricardo. Cada paso agrupa pero no descarta.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html#06-diagrama-3))

El antecedente más claro está en las operaciones de tecnología. El libro de ingeniería de confiabilidad de Google sostiene que los avisos deben poder accionarse y que un buen sistema de alertas deja pasar mucha señal y poco ruido ([capítulo sobre monitoreo](https://sre.google/sre-book/monitoring-distributed-systems/)). Las herramientas de alertas, como Alertmanager de Prometheus, agrupan alertas parecidas en una sola notificación y suprimen las que otra ya explica ([documentación](https://prometheus.io/docs/alerting/latest/alertmanager/)). El modelo lleva esa idea de los servidores a los resultados de negocio.

El **curador de información** (*Information Curator*) es el agente del modelo que hace este trabajo, con un límite: **preservar la evidencia y los desacuerdos relevantes**. Si dos fuentes se contradicen, no elige una en silencio. El capítulo [14](https://aaramirez.github.io/gestion-por-resultados/14-agentes-y-autonomia.html) trata los agentes.

> **Laboratorio interactivo: Un problema, cinco avisos**
>
> Los 23 avisos de la semana del 16 al 22 de agosto de Alimentos Ejemplo. Prueba cada criterio de agrupación, desde «uno por uno» hasta «misma causa y decisión pedida», y mira cuántos grupos hay que leer, cuáles mezclan problemas y cuántas decisiones quedan de verdad. Prueba también el criterio «misma fuente» y mira qué se pierde.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html#06-lab-2

## Escalar con tiempos de respuesta y a quién corresponde

Una excepción sin un destinatario y un plazo es un aviso que nadie atiende. El **escalamiento** (*escalation*) dice, para cada tipo de excepción, **a quién** va y **en cuánto tiempo** debe responder. Las reglas viven en el contrato del resultado (capítulo [4](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html)) y las de OUT-COM-001 son tres:

| Situación | A quién va | En cuánto tiempo |
|---|---|---|
| Un límite vulnerado | A Sebastián, dueño del resultado | 1 día hábil |
| La meta cae fuera del intervalo del pronóstico dos meses seguidos | Al comité mensual de desempeño, que coordina Camila (segundo martes de cada mes) | En el siguiente comité |
| Un incidente de seguridad o de datos | Al protocolo de incidentes, aunque no haya desviación del costo | El que fije el protocolo |

La regla del primer renglón se cumplió en el piloto: el viernes 20 de agosto se detectó el límite vulnerado y el lunes 23 Sebastián aprobó la corrección, **un día hábil** después. La del segundo renglón es la que vigila el estado «En riesgo» de septiembre (pronóstico de 12,70 con intervalo de 12,45 a 12,95, y la meta de 12,15 fuera de él): si el pronóstico sigue fuera del intervalo el mes siguiente, el caso va al comité. Cuando la excepción pasa de largo en el plazo, lo razonable es que **suba un nivel**; ese nivel hay que escribirlo en el contrato antes de que haga falta.

Quién decide una excepción depende de **cuánta autoridad** exige. En compras, las órdenes de compra las aprueba el comprador hasta US$5.000, Sebastián hasta US$50.000, Valeria Saavedra hasta US$250.000 y, por encima, Ricardo. Por eso DEC-COM-002 (normalizar unidades y pausar la ampliación, sin gasto) quedó con Sebastián y Ricardo no recibió un aviso: la lista de avisos no dice quién sabe más, sino **quién tiene la autoridad de decidir**.

*Diagrama: **La excepción del piloto, de la detección a la corrección.** Una línea de tiempo con seis hitos sin escala: lunes 16 de agosto sube el uso; viernes 20 se detecta, el resultado pasa a «Desviado» y se suspende la ampliación; lunes 23 Sebastián aprueba DEC-COM-002 (un día hábil después); viernes 27 sale la corrección; en septiembre los errores bajan a 1,0 %; el martes 12 de octubre Ricardo decide ampliar con condiciones. Debajo, la franja del estado: «Desviado» del 20 al 27 de agosto y «En riesgo» después.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html#06-diagrama-4))

Dos reglas hacen que el escalamiento funcione: que cada nivel **sepa que le toca** (un aviso agrupado a un responsable con nombre, no a una lista) y que el plazo **se mida**. El tiempo desde que se detecta una excepción hasta que alguien la decide es uno de los indicadores del propio modelo: el capítulo [7](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html) lo llama tiempo hasta la decisión.

## Seguridad, privacidad, cumplimiento y continuidad siguen los protocolos de incidentes aunque no haya desviación financiera

La gestión por excepción mide el **impacto en el resultado**. Pero algunas situaciones son graves aunque el costo del material no se mueva ni un centavo: una persona accede a datos que no le corresponden, un proveedor recibe una cotización de otro, un sistema deja de funcionar, se incumple una norma. Si el aviso solo se activara por el dinero, esas situaciones pasarían de largo.

Por eso el modelo separa dos carriles. La **excepción de gestión** se dispara por un desvío del resultado y la atiende el dueño del resultado. El **incidente** (*incident*) se dispara por el **tipo de evento**: seguridad, privacidad, cumplimiento o continuidad. Lo atiende un equipo de respuesta con su **protocolo de incidentes**, con sus propios plazos y obligaciones de aviso, sin importar el monto.

El contrato OUT-COM-001 lo escribe así: un incidente de seguridad o de datos va al protocolo de incidentes aunque no haya desviación del costo. Un ejemplo: si una compradora del piloto viera cotizaciones de una categoría que no le corresponde, el costo del material no cambiaría y ningún límite financiero se vulneraría; no habría excepción de gestión. Habría un **incidente de acceso a datos**, y el protocolo se activaría igual. El modelo no reemplaza el protocolo: se asegura de que **una cosa no tape la otra**.

*Diagrama: **Dos carriles que no se confunden.** A la izquierda, la excepción de gestión: la dispara un desvío del resultado, la atiende su dueño, con plazo de un día hábil, y termina en corrección o decisión. A la derecha, el incidente: lo dispara el tipo de evento, lo atiende el equipo de respuesta con su protocolo y termina en contención, aviso y lecciones. Abajo, el ejemplo de la compradora que ve cotizaciones que no le corresponden.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html#06-diagrama-5))

Los protocolos de incidentes son una práctica establecida y no los inventa este modelo. La guía del Instituto Nacional de Estándares y Tecnología de Estados Unidos (NIST) sobre respuesta a incidentes, en su revisión 3 de abril de 2025, es una referencia pública ([SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)); el cuidado de los datos personales de empleados, clientes y proveedores se trata en [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/temario.html). Cada empresa tiene los suyos y los exige su regulador. Este curso no los reemplaza ni los resume.

## No esconder información material para ahorrar atención

La gestión por excepción tiene un riesgo propio: **ahorrar atención puede convertirse en esconder información**. Cuatro formas conocidas:

- **El silencio como buena noticia.** Un umbral muy alto produce pocos avisos y una gerencia tranquila, mientras los problemas crecen. El laboratorio lo muestra: con tolerancias al doble, un tablero casi sin avisos esconde 4 de 7 problemas reales.
- **El interesado fija el umbral.** Si el dueño del resultado decide cuándo se avisa de su resultado, el umbral tiende a subir. Es la ley de Goodhart: cuando una medida se vuelve objetivo, deja de ser una buena medida ([explicación](https://en.wikipedia.org/wiki/Goodhart%27s_law)). Los umbrales se revisan por alguien distinto al dueño, en el caso de OUT-COM-001, por Camila.
- **La deriva pequeña y persistente.** Un desvío del 0,5 % cada mes nunca cruza una tolerancia del 1 %, pero en seis meses suma 3 %. La regla del modelo contra esto es mirar también el pronóstico: la meta fuera del intervalo dos meses seguidos escala aunque ningún mes aislado haya sido «material».
- **El resumen que omite lo desfavorable.** Un agente que arma el brief puede, por «claridad», dejar fuera lo incómodo. El capítulo [8](https://aaramirez.github.io/gestion-por-resultados/08-informacion-en-capas.html) fija el estándar: **lo material aparece aunque supere el presupuesto de lectura**.

Tres reglas del modelo lo evitan:

1. **Lo material siempre se muestra**, aunque obligue a superar el presupuesto de atención de quien lee. Los límites vulnerados y los incidentes no se negocian.
2. **Se agrupa, no se descarta.** Todo aviso queda en el registro, con su fuente, y se puede abrir.
3. **Se mide la excepción tardía.** Cada vez que un problema real se descubre sin haber avisado, se registra y se revisa el umbral. Una gestión por excepción sin esa revisión se desafina sola.

También hay una advertencia sobre la fatiga: en hospitales, las alertas de los sistemas clínicos que se ignoran por exceso son un problema documentado de seguridad del paciente ([primer de la AHRQ](https://psnet.ahrq.gov/primer/alert-fatigue)). El ruido no es un asunto de comodidad: hace que se pierda el aviso importante.

> **En la práctica.** En el piloto de compras, Camila fija los umbrales junto con Sebastián al firmar el contrato OUT-COM-001 y los guarda en el mismo registro: tolerancia del 1 % contra la trayectoria, límite de 2 % de errores, aviso al 90 % del límite de rechazo. Las reglas corren sobre el BI que ya existe (alertas sobre el indicador) y sobre la plataforma (la política que suspende la ampliación); las alertas pasan por un paso que agrupa por causa antes de llegar a las personas. Cada mes, en el comité de desempeño, Camila revisa tres números: cuántos avisos hubo, cuántos eran un problema real y cuántos problemas reales se descubrieron tarde. Si el último no es cero, se ajusta un umbral y se anota por qué. Ricardo ve el resultado en su brief semanal, no en una cadena de correos.

La idea clave: **Supervisar todo, intervenir solo donde hay impacto, riesgo o falta de autoridad.**

### Pruébate

- **¿Cuáles son las cuatro razones por las que una diferencia se vuelve excepción?**
  Respuesta: Impacto material, riesgo (un límite vulnerado), falta de autoridad de quien la ve y incertidumbre sobre si hay un problema. Si no se cumple ninguna, se registra sin avisar a nadie.
- **¿En qué se diferencian un límite y una tolerancia?**
  Respuesta: Una tolerancia es el desvío aceptado contra la trayectoria antes de abrir una excepción y se puede ajustar con revisión. Un límite es una condición del contrato: si se cruza hay excepción aunque el resto vaya bien, y no se relaja sin una decisión.
- **Los 23 avisos de la semana del 16 al 22 de agosto, ¿cuántos problemas eran y cuántos pedían una decisión?**
  Respuesta: Seis problemas, y dos pedían una decisión (unidades, de Sebastián; despacho, de Federico). Ninguna era de Ricardo.
- **¿Por qué agrupar los avisos por fuente es un mal criterio?**
  Respuesta: Porque una misma fuente mezcla problemas distintos con responsables distintos: se lee menos pero se pierde quién debe actuar. El criterio correcto es agrupar por causa.
- **¿Por qué un incidente de datos sigue su protocolo aunque el costo del material no cambie?**
  Respuesta: Porque el incidente se dispara por el tipo de evento, no por el dinero. La excepción de gestión mide el impacto en el resultado; los incidentes de seguridad, privacidad, cumplimiento y continuidad tienen su propio carril y sus propios plazos.
- **Si el laboratorio muestra pocos avisos con tolerancias muy altas, ¿es buena noticia?**
  Respuesta: No: puede significar que 4 de los 7 problemas reales no avisan. El silencio solo es buena noticia si se mide cuántos problemas reales se descubren sin haber avisado.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una carta de control de Shewhart y por qué usa límites a tres desviaciones estándar de la media?
   Pista: busca «Shewhart control chart three sigma limits».
2. ¿Qué es la fatiga de alertas y qué se ha medido sobre cuántas alertas se ignoran en un hospital o en un centro de operaciones?
   Pista: busca «alert fatigue override rates».
3. ¿Qué es la normalización de la desviación y qué tuvo que ver con el accidente del transbordador Challenger?
   Pista: busca «normalization of deviance Diane Vaughan».
4. ¿Cómo fija un auditor su materialidad de planificación y qué porcentaje de una referencia (ingresos, utilidad, activos) suele usar?
   Pista: busca «materialidad de planificación NIA 320».
5. ¿Qué son los falsos positivos y los falsos negativos de una prueba y por qué reducir uno suele aumentar el otro?
   Pista: busca «sensibilidad y especificidad».

### Para saber más

- [Gestión por excepción (Wikipedia)](https://en.wikipedia.org/wiki/Management_by_exception) · lectura
- [Google SRE: monitoreo de sistemas distribuidos](https://sre.google/sre-book/monitoring-distributed-systems/) · libro
- [Prometheus Alertmanager: agrupar y suprimir alertas](https://prometheus.io/docs/alerting/latest/alertmanager/) · documentación
- [NIST SP 800-61 Rev. 3: respuesta a incidentes](https://csrc.nist.gov/pubs/sp/800/61/r3/final) · guía
- [NIST: cartas de control](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc31.htm) · manual
- [Tableros de indicadores: señal o ruido](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html) · curso
- [Definir indicadores: metas y umbrales](https://aaramirez.github.io/definicion-de-indicadores/09-metas-y-umbrales.html) · curso
