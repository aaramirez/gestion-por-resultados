---
titulo: "La decisión como objeto: alternativas, autoridad y resultado observado"
curso: "Gestión por resultados con IA"
posicion: "Capítulo 07 de 16"
url: https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La decisión como objeto: alternativas, autoridad y resultado observado

*El lunes 21 de junio de 2027, Sebastián Prieto redacta con Camila Rojas la decisión de autorizar un piloto de IA en compras, y el viernes 25 Ricardo Benavides la aprueba en cuatro días. Lo que queda registrado esa semana (la pregunta, cuatro alternativas, los riesgos, la evidencia y los responsables) es lo que permitirá, tres meses después, saber si decidieron bien. Este capítulo enseña qué es un objeto de decisión, cómo recorre su ciclo de vida, por qué se guardan las alternativas descartadas, por qué una decisión no es buena solo porque el resultado salió bien, cómo se ve la bandeja de decisiones de un director y qué tiempos se miden. Harás dos laboratorios y una práctica con Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html.

El lunes 21 de junio de 2027, **Sebastián Prieto**, gerente de compras de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), tiene una idea clara y un problema: quiere probar un asistente de **inteligencia artificial** (IA, *Artificial Intelligence*) que compare cotizaciones, y alguien tiene que autorizarlo. En el pasado habría escrito un correo y esperado una respuesta de pasillo. Esta vez se sienta con **Camila Rojas**, gerente de control de gestión, y llenan juntos una ficha: la pregunta, cuatro alternativas, una recomendación, los riesgos, lo que se da por cierto, la evidencia que falta y quién decide y quién ejecuta.

El viernes 25, **Ricardo Benavides**, el director general y patrocinador del piloto, la aprueba. **Cuatro días** desde la propuesta. Tres meses después, cuando el piloto termina, esa misma ficha se vuelve a abrir para responder una pregunta incómoda: ¿se decidió bien?

Los hechos del capítulo son **ficción** pensada para enseñar: la empresa, las personas, las fechas (la historia ocurre entre junio y octubre de 2027) y las cifras son inventadas. Lo que se dice de autores y métodos lleva su fuente. De otros capítulos usamos la excepción del piloto, que ya vimos nacer en el capítulo [6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html), y el contrato OUT-COM-001 del capítulo [4](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html).

## De la información a la acción: el propósito de la fábrica de decisiones

Una receta médica es un buen modelo de lo que sigue. La receta no es una conversación: dice cuál fue el diagnóstico, qué se recetó, a qué dosis, quién la firmó y cuándo volver al control. Si el paciente empeora, el médico puede mirarla y preguntarse si el diagnóstico estaba bien, si había otro tratamiento y si se siguió como se indicó. Una decisión de empresa merece lo mismo.

En el modelo que presenta este curso, la **fábrica de decisiones** (*Decision Factory*) es la parte que convierte información en acción. Su propósito no es producir más documentos, sino que una persona con la autoridad correcta pueda **comprender, decidir y ejecutar**, y que después se pueda comprobar qué pasó. Los nombres de las fábricas y del *objeto de decisión* son **convenciones de esta propuesta**, no normas universales, aunque casi todo lo que hay detrás tiene antecedentes públicos que se citan a lo largo del capítulo. El mapa completo de las seis fábricas está en el capítulo [3](https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html).

Su problema de partida es un problema de las empresas de hoy. Muchas decisiones importantes se toman en una reunión, se anotan en un acta que nadie vuelve a leer y no tienen quien las verifique. Cuando algo sale mal, la discusión es sobre quién dijo qué. Cuando sale bien, nadie sabe a qué se debió. Convertir la decisión en un **objeto** (un registro con campos fijos, un dueño, un estado y un historial) permite tres cosas:

- **Decidir con menos fricción:** quien decide lee una ficha corta con lo esencial, no un informe.
- **Rendir cuentas:** queda escrito qué se supuso, qué se descartó y quién decidió.
- **Aprender:** se puede comparar lo que se esperaba con lo que pasó, y mejorar la forma de decidir.

*Diagrama: **Una decisión es un recorrido, no un momento.** Seis pasos con el ejemplo de la excepción del piloto: 23 avisos de cinco fuentes; una excepción (errores de 6 % contra un límite de 2 %); el objeto de decisión DEC-COM-002; la decisión de Sebastián el lunes 23 de agosto; la acción (el catálogo de unidades, el viernes 27); y la verificación (errores de 1,0 % en septiembre). El objeto de decisión une los pasos 2 a 6.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html#07-diagrama-1))

La conexión con el capítulo [6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html) es directa. Allí vimos cuándo una excepción pide una decisión y por qué la mayoría de los avisos no la piden. Este capítulo trata lo que pasa **después de ese «sí»**: cómo se escribe, quién la decide y cómo se comprueba.

## El objeto de decisión: pregunta, alternativas, recomendación, riesgos, supuestos, evidencia requerida y responsables

Un **objeto de decisión** (*Decision Object*) es el registro de una decisión: sus campos describen todo lo que hace falta para decidirla y para verificarla después. Es una idea cercana a los **registros de decisiones de arquitectura** (*Architecture Decision Records*, ADR) que los equipos de software usan desde hace años para guardar el contexto, la decisión y sus consecuencias en un documento corto ([descripción general](https://adr.github.io/); el texto que popularizó la práctica es de Michael Nygard, [«Documenting Architecture Decisions», 2011](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)). El objeto de decisión lleva la misma idea fuera de la tecnología y le agrega la autoridad, la evidencia y el seguimiento.

Estos son los campos de **DEC-COM-001**, la decisión de Sebastián, en YAML (un formato de texto para datos con sangrías, legible por personas y por programas), con valores simplificados:

```
id: DEC-COM-001
resultado: OUT-COM-001
pregunta: Autorizar el piloto de comparación asistida de cotizaciones
estado: aprobada
propone: Sebastián Prieto
aprueba: Ricardo Benavides          # patrocinador del piloto
ejecuta: Sebastián Prieto
alternativas:
  - nombre: Mantener el proceso actual
    descarte: Cada solicitud sigue costando 1,5 horas y la comparación depende de una planilla
  - nombre: Integrar la asistencia en el flujo de compras del ERP
    descarte: null
  - nombre: Crear una aplicación independiente
    descarte: Obliga a copiar datos y a gestionar otro acceso; tarda más en llegar al flujo
  - nombre: Cambiar solo el procedimiento
    descarte: Reduce errores de formato pero no el tiempo de comparación
recomendacion: Integrar la asistencia en el flujo de compras del ERP
riesgos:
  - Comparaciones incorrectas por datos heterogéneos
  - Acceso a información comercial sensible
  - Dependencia de la integración con el ERP
supuestos:
  - Hay acceso autorizado a las cotizaciones históricas
  - El responsable del proceso acepta el piloto
evidencia_requerida:
  - Línea base de costo y de tiempo
  - Evaluación de calidad y de seguridad
presupuesto:
  total: 24000
  partidas: {modelo_y_licencias: 4000, integracion_erp: 14000, capacitacion: 6000}
fechas: {propuesta: 2027-06-21, aprobada: 2027-06-25, ejecucion: 2027-07-01, revision: 2027-09-28}
```

El **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales) es el sistema donde la empresa registra compras, inventario y contabilidad. Cada campo cumple una función:

- **Pregunta:** una sola, que se responde con sí, no o «con cambios». Si hace falta responder dos cosas, son dos decisiones.
- **Alternativas:** las opciones reales, incluida «no hacer nada». Una decisión con una sola alternativa es una firma, no una decisión.
- **Recomendación y razón:** lo que se aconseja. Quien decide puede discrepar, pero tendrá que anotar por qué.
- **Riesgos materiales:** lo que puede salir mal y debe vigilarse. En DEC-COM-001, el primero fue «comparaciones incorrectas por datos heterogéneos». Dos meses después, la excepción del piloto (kilos contra sacos, rollos contra metros) fue una forma concreta de ese riesgo: estaba escrito, y por eso la plataforma sabía qué límite vigilar.
- **Supuestos:** lo que se da por cierto. Si el acceso a las cotizaciones históricas no estaba autorizado (algo que autoriza **Gabriela Ferreyra**, jefa de datos y gobierno), la decisión debía revisarse.
- **Evidencia requerida:** lo que hay que ver antes de decidir o de dar por buena la decisión.
- **Responsables:** quien propone, quien aprueba y quien ejecuta. La autoridad no se supone: se escribe. En compras, un comprador aprueba órdenes hasta US$5.000, Sebastián hasta US$50.000, **Valeria Saavedra** (directora financiera) hasta US$250.000 y, por encima, Ricardo.

El presupuesto de US$24.000 se reparte así: uso del modelo y licencias, US$4.000; integración con el ERP, US$14.000; capacitación y acompañamiento, US$6.000.

### Práctica (en la terminal): Revisar objetos de decisión con un script de Python

Vas a escribir un revisor que lee dos decisiones en YAML (la DEC-COM-001 completa y otra, incompleta, a propósito), comprueba lo que un objeto de decisión debe tener y calcula el tiempo hasta la decisión y hasta la acción. Necesitas Python 3 (el entorno virtual se explica en [«Programación en Python»](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)). Los datos son sintéticos y salen del propio script.

```
# Windows
py -m venv venv-decisiones
venv-decisiones\Scripts\activate
python -m pip install pyyaml

# macOS y Linux
python3 -m venv venv-decisiones
source venv-decisiones/bin/activate
python3 -m pip install pyyaml
```

Guarda este script como `validar_decision.py`:

```
import re
import yaml

DECISIONES = """
- id: DEC-COM-001
  resultado: OUT-COM-001
  pregunta: Autorizar el piloto de comparación asistida de cotizaciones
  estado: aprobada
  propone: Sebastián Prieto
  aprueba: Ricardo Benavides
  ejecuta: Sebastián Prieto
  alternativas:
    - nombre: Mantener el proceso actual
      descarte: Cada solicitud sigue costando 1,5 horas y la comparación depende de una planilla
    - nombre: Integrar la asistencia en el flujo de compras del ERP
      descarte: null
    - nombre: Crear una aplicación independiente
      descarte: Obliga a copiar datos y a gestionar otro acceso; tarda más en llegar al flujo
    - nombre: Cambiar solo el procedimiento
      descarte: Reduce errores de formato pero no el tiempo de comparación
  recomendacion: Integrar la asistencia en el flujo de compras del ERP
  riesgos:
    - Comparaciones incorrectas por datos heterogéneos
    - Acceso a información comercial sensible
    - Dependencia de la integración con el ERP
  supuestos:
    - Hay acceso autorizado a las cotizaciones históricas
    - El responsable del proceso acepta el piloto
  evidencia_requerida:
    - Línea base de costo y de tiempo
    - Evaluación de calidad y de seguridad
  presupuesto:
    total: 24000
    partidas: {modelo_y_licencias: 4000, integracion_erp: 14000, capacitacion: 6000}
  fechas: {propuesta: 2027-06-21, aprobada: 2027-06-25, ejecucion: 2027-07-01, revision: 2027-09-28}

- id: DEC-COM-099
  resultado: OUT-COM-001
  pregunta: Comprar una partida urgente
  estado: aprobada
  propone: Una compradora
  aprueba: Sebastián Prieto
  alternativas:
    - nombre: Comprar ahora
      descarte: null
  recomendacion: Comprar hoy
  riesgos: []
  presupuesto:
    total: 9000
    partidas: {compra: 8000}
  fechas: {propuesta: 2027-08-10, aprobada: 2027-08-09}
"""

OBLIGATORIOS = ["id", "resultado", "pregunta", "estado", "propone", "aprueba", "ejecuta",
                "alternativas", "recomendacion", "riesgos", "supuestos", "evidencia_requerida", "fechas"]

def revisar(d):
    fallas = []
    for campo in OBLIGATORIOS:
        if not d.get(campo):
            fallas.append(f"falta el campo «{campo}»")
    if not re.fullmatch(r"DEC-[A-Z]{3}-\d{3}", str(d.get("id", ""))):
        fallas.append("el identificador no tiene la forma DEC-AAA-000")
    alts = d.get("alternativas") or []
    if len(alts) < 2:
        fallas.append("hay menos de dos alternativas reales")
    nombres = [a["nombre"] for a in alts]
    if d.get("recomendacion") not in nombres:
        fallas.append("la recomendación no es ninguna de las alternativas")
    if d.get("estado") != "propuesta":
        for a in alts:
            if a["nombre"] != d.get("recomendacion") and not a.get("descarte"):
                fallas.append(f"la alternativa «{a['nombre']}» no explica por qué se descartó")
    pres = d.get("presupuesto")
    if pres and sum(pres["partidas"].values()) != pres["total"]:
        fallas.append(f"las partidas suman {sum(pres['partidas'].values())} y el total dice {pres['total']}")
    f = d.get("fechas") or {}
    if f.get("propuesta") and f.get("aprobada") and f["aprobada"] < f["propuesta"]:
        fallas.append("se aprobó antes de proponerse")
    return fallas

for d in yaml.safe_load(DECISIONES):
    fallas = revisar(d)
    print(f"{d['id']}: {d['pregunta']}")
    if fallas:
        print(f"  NO ESTÁ LISTA: {len(fallas)} problema(s)")
        for x in fallas:
            print("   -", x)
    else:
        f = d["fechas"]
        print("  Completa")
        print("  Tiempo hasta la decisión:", (f["aprobada"] - f["propuesta"]).days, "días")
        print("  Tiempo hasta la acción:  ", (f["ejecucion"] - f["aprobada"]).days, "días")
```

```
# Windows
python validar_decision.py

# macOS y Linux
python3 validar_decision.py
```

1. Compara lo que imprime con el capítulo: DEC-COM-001 debe salir «Completa», con 4 días hasta la decisión y 6 hasta la acción.
2. Mira los nueve problemas de DEC-COM-099 y corrige uno a uno el YAML hasta que salga «Completa»: agrega un ejecutor, riesgos, supuestos y evidencia requerida; agrega una segunda alternativa real y explica el descarte de la que no se recomienda; haz que la recomendación («Comprar hoy») coincida con el nombre de una alternativa («Comprar ahora»); corrige las partidas (8.000) para que sumen el total (9.000); y pon la fecha de aprobación después de la de propuesta.
3. Borra `descarte` de una alternativa de DEC-COM-001 y vuelve a ejecutar.

**Qué observar:** el revisor no juzga si la decisión es buena; comprueba que tiene lo necesario para juzgarla. DEC-COM-099 es una compra urgente sin riesgos, sin una segunda alternativa y aprobada antes de proponerse: el tipo de decisión que no se puede verificar después. Un registro incompleto ya es una excepción de gestión, y por eso la revisión puede correr sola, antes de que la decisión llegue a quien decide.

**Con qué se hace.** Un objeto de decisión puede empezar en una hoja de cálculo o un formulario, vivir en una base de datos del registro de resultados y recorrer su ciclo con un motor de flujos de trabajo como Camunda o Temporal (ejemplos públicos del mercado a diciembre de 2026; [Camunda](https://camunda.com/), [Temporal](https://temporal.io/)). Lo esencial es que los campos sean los mismos para todas las decisiones. La lista completa de herramientas está en el capítulo [15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html).

## El ciclo de vida: propuesta, revisión, aprobación, rechazo o delegación, ejecución y verificación

Una decisión cambia de **estado** como un pedido que sigue su camino. El modelo propone cinco momentos:

1. **Propuesta:** alguien la redacta con los campos de la sección anterior.
2. **Revisión:** quien corresponde comprueba que esté completa y que la evidencia alcance.
3. **Aprobación, rechazo o delegación:** quien tiene la autoridad decide. **Delegar** es decidir quién decide: la decisión pasa a otra persona, con condiciones escritas.
4. **Ejecución:** se hace lo decidido, con un responsable de ejecución.
5. **Verificación:** se comprueba lo que pasó, contra lo que se esperaba.

Cada cambio de estado queda en el registro con su fecha y su persona; de ahí salen los tiempos de la última sección.

*Diagrama: **El ciclo de vida de una decisión.** Propuesta y revisión; luego tres salidas (aprobada, rechazada, delegada); la aprobada pasa a ejecución y esta a verificación, que registra el resultado observado. La rechazada se archiva con sus alternativas y su porqué; la delegada vuelve con condiciones. Abajo, las fechas de DEC-COM-001: propuesta el lunes 21 de junio, aprobada el viernes 25, ejecución desde el jueves 1 de julio y verificación el martes 28 de septiembre.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html#07-diagrama-3))

El piloto de compras tiene tres decisiones registradas, cada una con su camino:

| Decisión | Pregunta | Quién decide | Qué pasó |
|---|---|---|---|
| **DEC-COM-001** | Autorizar el piloto de comparación asistida de cotizaciones | Ricardo, como patrocinador | Propuesta el lunes 21 de junio; aprobada el viernes 25; ejecución desde el 1 de julio |
| **DEC-COM-002** | Normalizar las unidades y pausar la ampliación | Sebastián, dentro de su autoridad | Propuesta el viernes 20 de agosto; aprobada el lunes 23; corrección el viernes 27 |
| **DEC-COM-003** | Ampliar el asistente a los 20 compradores | Ricardo, en el comité de desempeño | Decisión el martes 12 de octubre: ampliar con condiciones (capítulo [16](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html)) |

Mira la segunda fila. DEC-COM-002 **no llegó a Ricardo** como un aviso aparte: estaba dentro de la autoridad de Sebastián, que la aprobó con el mismo objeto y el mismo ciclo. Ricardo la vio resumida en su *brief* (el resumen para decidir) semanal. Una decisión pequeña recorre las mismas etapas que una grande; lo que cambia es **quién** la decide.

Dos detalles evitan errores comunes:

- **Rechazar también es decidir** y queda registrado, con el porqué. Una decisión rechazada que no se registra reaparece en tres meses como si fuera nueva.
- **La verificación no es opcional.** Una decisión «ejecutada» no está cerrada: se cierra cuando alguien compara lo observado con lo esperado. DEC-COM-001 se verifica el martes 28 de septiembre, el día 90 del piloto.

## Registrar las alternativas descartadas y el porqué

Las alternativas que no se eligieron parecen un adorno, pero valen más que la elegida. Dicen qué se consideró, bajo qué razones se descartó y qué tendría que cambiar para volver a considerarla. Los ADR de software lo llaman registrar el **contexto** y las **consecuencias**; aquí es lo mismo: no se archiva solo lo que se hizo, sino lo que se decidió no hacer.

Las cuatro alternativas de DEC-COM-001:

| Alternativa | Qué se decidió | Por qué |
|---|---|---|
| Mantener el proceso actual | Descartada | Cada solicitud sigue costando 1,5 horas y la comparación depende de una planilla |
| Integrar la asistencia en el flujo de compras del ERP | **Elegida** (recomendada) | Reduce la fricción: el comprador no cambia de herramienta, y permite medir el efecto en el mismo flujo |
| Crear una aplicación independiente | Descartada | Obliga a copiar datos, a gestionar otro acceso y tarda más en llegar al flujo de trabajo |
| Cambiar solo el procedimiento | Descartada como única medida | Reduce los errores de formato, pero no el tiempo de comparación; sigue disponible como complemento sin presupuesto |

*Diagrama: **Anatomía de DEC-COM-001.** Ocho filas con el campo, lo que dice en esta decisión y para qué sirve: pregunta, alternativas, recomendación, riesgos, supuestos, evidencia, responsables, y presupuesto con fechas. Los nombres de los campos son una convención de este modelo.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html#07-diagrama-2))

Registrar las alternativas descartadas cumple cuatro propósitos concretos:

- **Evita discutir de nuevo lo mismo.** Si alguien propone una aplicación independiente en octubre, la respuesta está escrita.
- **Obliga a pensar en alternativas.** Cuando hay que escribir el porqué de cada una, se descubre cuáles eran de paja.
- **Sirve para auditar.** Si algo sale mal, quien revisa puede ver qué se sabía al decidir.
- **Permite reabrir con criterio.** Si cambia un supuesto (el costo de la integración, una norma), se sabe qué alternativa merece otra mirada.

La misma regla se aplicó a DEC-COM-002. Sus alternativas fueron tres: seguir con la ampliación y corregir sobre la marcha (descartada: habría seguido vulnerando el límite de errores), retirar el asistente (descartada: se perdería el beneficio que el piloto buscaba, cuando el problema tenía arreglo) y normalizar las unidades y pausar la ampliación (elegida). Cada descarte lleva su razón escrita: es la diferencia entre una decisión y una corazonada.

## Una decisión no es buena por estar aprobada: calidad antes (*ex ante*) y después (*ex post*), reportadas por separado

Es fácil juzgar una decisión por cómo salió. Si el resultado fue bueno, la decisión fue buena; si fue malo, mala. Pero eso mezcla dos cosas distintas: la **calidad de la decisión** (*decision quality*), que depende de lo que se sabía y de cómo se razonó **al decidir**, y el **resultado**, que además de la decisión depende del azar y de lo que nadie podía saber. Una apuesta racional con 70 % de éxito pierde tres de cada diez veces, y no por eso estaba mal tomada.

Distinguirlo tiene una tradición larga. Ronald A. Howard dio nombre al **análisis de decisiones** (*decision analysis*) en 1966 ([resumen y fuentes](https://en.wikipedia.org/wiki/Decision_analysis)), y Carl Spetzler, Hannah Winter y Jennifer Meyer lo ordenan para la empresa en *Decision Quality* (Wiley, 2016; [ficha del libro](https://www.wiley.com/en-us/Decision+Quality%3A+Value+Creation+from+Better+Business+Decisions-p-9781119144670)), con seis requisitos de una buena decisión ([resumen](https://en.wikipedia.org/wiki/Decision_quality)). Annie Duke trata la misma tensión, decidir bien con información incompleta, en *Thinking in Bets* (2018; [sitio de la autora](https://www.annieduke.com/books/)). La adaptación de este curso usa los seis requisitos como lista de revisión **antes** de decidir:

1. **Un marco útil:** se decidió la pregunta correcta.
2. **Alternativas reales y distintas:** más de una, y con diferencias de fondo.
3. **Información relevante y confiable:** lo que hace falta, con su fuente.
4. **Valores y compromisos claros:** qué se gana, qué se arriesga y qué se está dispuesto a perder.
5. **Razonamiento sólido** sobre esa información.
6. **Compromiso de acción:** quien debe ejecutar lo asume.

Esa es la **calidad *ex ante*** (*ex ante*, antes del hecho): se mide con lo que se sabía. La **calidad *ex post*** (*ex post*, después del hecho) mira lo que ocurrió: el resultado observado, comparado con el esperado, y el aprendizaje. El modelo pide **reportarlas por separado**, y de ahí salen cuatro casos:

- **Bien fundada y buen resultado (mérito):** DEC-COM-002. Cumplía los seis elementos y los errores bajaron de 6 % a 1,0 %.
- **Bien fundada y mal resultado (mala suerte):** una compradora fija por doce meses el precio del azúcar con tres cotizaciones y supuestos escritos, y tres meses después el mercado baja 8 %. Es un caso imaginario. La decisión no estaba mal: había un 30 % de que saliera así.
- **Mal fundada y buen resultado (suerte):** una compra urgente sin pedir las tres cotizaciones, y el precio resulta 3 % bajo el de lista. Imaginario también. Es la casilla más peligrosa, porque premia saltarse la política.
- **Mal fundada y mal resultado (error confirmado):** ampliar el asistente a los 20 compradores el 30 de agosto sin revisar los errores. No ocurrió: el límite del contrato suspendió la ampliación antes.

*Diagrama: **Calidad antes y resultado después.** Un cuadro de dos por dos: filas, bien o mal fundada (calidad *ex ante*); columnas, resultado bueno o malo (*ex post*). Mérito (DEC-COM-002), mala suerte (precio del azúcar, imaginario), suerte (compra urgente sin cotizaciones, imaginaria) y error confirmado (ampliar sin revisar, que no ocurrió).* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html#07-diagrama-5))

Esto cambia cómo se premia y se aprende. Si solo se mira el resultado, la empresa castiga las buenas decisiones con mala suerte, premia las malas con buena suerte y, con el tiempo, **enseña a no arriesgar o a ocultar los riesgos**. Con la calidad separada, la pregunta después de un mal resultado es otra: ¿qué sabíamos?, ¿alguna de las seis condiciones fallaba?, ¿qué haríamos distinto con lo que sabemos hoy?

> **Laboratorio interactivo: Suerte o buen juicio**
>
> Elige una de cuatro decisiones de Alimentos Ejemplo. Antes de ver el resultado, mira cuántos de los seis elementos de calidad cumple y qué probabilidad de buen resultado se estimaba. Pulsa «Ver lo que pasó» para ubicarla en el cuadro, y «Repetir la decisión 20 veces» para ver, en varias tandas, cuánto varía el resultado de una misma decisión.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html#07-lab-2

## La bandeja de decisiones: antigüedad, materialidad y vencimiento

La **bandeja de decisiones** (*decision inbox*, *decision backlog*) es la lista de decisiones que esperan a una persona. No es una lista de tareas ni un buzón de correo: cada elemento es un objeto de decisión con su ficha. La de Ricardo Benavides tiene que servir para algo concreto: que lo que **solo él puede decidir** se vea, se pueda ordenar y no se pierda.

Para ordenarla, el modelo propone tres datos de cada decisión:

- **Antigüedad:** cuántos días lleva esperando desde que se propuso. Una decisión que envejece cuesta, aunque nadie lo vea.
- **Materialidad:** cuánto está en juego (dinero, riesgo, meta). Es lo que hace que una decisión importe más que otra.
- **Vencimiento:** hasta cuándo es útil decidir. Decidir tarde puede equivaler a no decidir.

El viernes 24 de septiembre de 2027, la bandeja de Ricardo tiene cuatro decisiones pendientes y una cerrada (datos sintéticos del laboratorio):

| Decisión | Qué se pide | Antigüedad | Materialidad | Vence |
|---|---|---|---|---|
| DEC-FIN-001 | Cubrir el 50 % de las compras en pesos de seis meses (Valeria) | 18 días | US$0,3 M de exposición | vie 1 oct |
| DEC-OPE-001 | Lanzar la tercera receta de la Línea Balance en lote piloto (Federico con Marcela) | 11 días | US$1,2 M de ventas anuales | vie 15 oct |
| DEC-VEN-001 | Firmar con un distribuidor del país vecino (Marcela) | 4 días | US$0,8 M de ventas anuales | vie 29 oct |
| DEC-COM-003 | Ampliar el asistente a los 20 compradores (Sebastián) | 4 días | US$126.000 al año (proyección, evidencia pendiente) | mar 12 oct |
| DEC-COM-001 | Autorizar el piloto (cerrada: ejemplo del ciclo completo) |  |  |  |

Cada orden sube una decisión distinta: por vencimiento, la cobertura cambiaria; por materialidad, la receta; por antigüedad, también la cobertura. Por eso la bandeja **muestra los tres** y no inventa un puntaje único que esconda lo que se sacrificó. DEC-COM-003 aparece sin poder decidirse todavía: le faltan el brief del día 90 (martes 28 de septiembre) y la validación de Finanzas (viernes 8 de octubre). Una bandeja honesta también dice cuándo una decisión **aún no está lista**, y la acción correcta es pedir esa evidencia, no aprobar a ciegas.

*Diagrama: **La misma bandeja en tres órdenes.** Tres columnas con las cuatro decisiones pendientes del viernes 24 de septiembre: por vencimiento (cobertura, asistente, receta, distribuidor), por materialidad (receta, distribuidor, cobertura, asistente) y por antigüedad (cobertura, receta, distribuidor, asistente). Ningún orden coincide con otro.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html#07-diagrama-4))

> **Laboratorio interactivo: Bandeja de Ricardo**
>
> La bandeja de decisiones del viernes 24 de septiembre de 2027. Cambia el orden (vencimiento, materialidad, antigüedad), abre una decisión, mira sus alternativas, su riesgo y su evidencia, y elige: aprobar una alternativa, rechazar, delegar con condiciones o pedir la evidencia que falta. Mira qué cambia en la lectura y en la lista, y qué pasa si apruebas algo con la evidencia incompleta.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html#07-lab-1

## Tiempo hasta la decisión y tiempo hasta la acción

Una decisión se puede medir con dos relojes:

- **Tiempo hasta la decisión** (*time to decision*): desde que la propuesta está completa hasta que quien tiene la autoridad decide. DEC-COM-001 tardó **4 días**; DEC-COM-002, **3 días** corridos desde que se detectó la excepción, **un día hábil**.
- **Tiempo hasta la acción** (*time to action*): desde la decisión hasta que lo decidido tiene efecto visible. DEC-COM-001 tardó **6 días** en llegar al día 1 del piloto (1 de julio); DEC-COM-002, **4 días** hasta que la corrección salió el viernes 27 de agosto.

*Diagrama: **Dos relojes en dos decisiones.** DEC-COM-001: 4 días desde la propuesta del lunes 21 de junio hasta la aprobación del viernes 25, y 6 días hasta el piloto, el jueves 1 de julio. DEC-COM-002: 3 días desde la detección del viernes 20 de agosto hasta la aprobación del lunes 23, y 4 días hasta la corrección del viernes 27.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html#07-diagrama-6))

Los dos relojes revelan cuellos de botella distintos. Un tiempo largo **hasta la decisión** suele decir que la información llega mal (propuestas sin evidencia, que vuelven), o que la autoridad está mal asignada (decisiones pequeñas que suben demasiado). Un tiempo largo **hasta la acción** suele decir que la ejecución depende de otros equipos o de una integración. Medirlos por separado permite saber cuál arreglar. Y se miden **por tipo de decisión**: un promedio de la empresa mezcla cobertura cambiaria con una receta nueva.

Tres advertencias:

- **Más rápido no es mejor.** Un tiempo corto con una calidad baja es una firma rápida. Los tiempos se leen junto a la calidad *ex ante* y al resultado, nunca solos; es la lección de la ley de Goodhart que vimos en el capítulo [6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html).
- **El reloj empieza cuando la decisión está completa.** Si se cuenta desde que alguien tuvo la idea, se mide la lentitud de redactar, no la de decidir.
- **Una decisión que vence sin decidirse es una decisión tomada por omisión.** La bandeja debe mostrarlas antes de que venzan.

Estos dos tiempos son parte de los indicadores del propio modelo de gestión, que el capítulo [13](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html) reúne junto al tiempo hasta la comprensión. La tabla de decisiones con tiempos se arma sola si el registro guarda la fecha de cada cambio de estado; el capítulo [15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html) cuenta cómo se guardan los eventos de decisión (`decision.approved`) para calcularlos.

> **En la práctica.** En el piloto de compras, Camila guarda cada decisión como un objeto en el registro de resultados, con los campos de este capítulo, y cada cambio de estado deja un evento con fecha. Sobre el **BI** (*Business Intelligence*, las herramientas de análisis y tableros) que ya existe, Tomás Quintero arma una vista que cuenta decisiones por estado, la antigüedad de las pendientes y los dos tiempos por tipo. En el comité de desempeño, el segundo martes de cada mes, Camila revisa tres cosas: qué decisiones vencieron sin decidirse, cuáles tuvieron una calidad *ex ante* baja y cuáles ya pueden verificarse. El 28 de septiembre se verifica DEC-COM-001: se compara lo que se supuso (línea base de 1,5 horas por solicitud, acceso autorizado, riesgo de datos heterogéneos) con lo observado, y el resultado de esa comparación, buena o mala, entra al registro como aprendizaje y no como culpa.

La idea clave: **Toda excepción material termina en una decisión registrada, con alternativas, autoridad y resultado observado.**

### Pruébate

- **¿Qué campos tiene un objeto de decisión?**
  Respuesta: La pregunta, las alternativas, la recomendación, los riesgos materiales, los supuestos, la evidencia requerida y los responsables (quien propone, quien aprueba y quien ejecuta), más el presupuesto y las fechas.
- **¿Por qué se registran las alternativas descartadas?**
  Respuesta: Para no discutir lo mismo de nuevo, para obligar a pensar en opciones reales, para poder auditar qué se sabía al decidir y para saber qué alternativa reabrir si cambia un supuesto.
- **DEC-COM-002 no llegó a Ricardo como aviso aparte. ¿Por qué?**
  Respuesta: Porque estaba dentro de la autoridad de Sebastián, que la aprobó. Recorrió el mismo ciclo que una decisión grande; lo que cambia es quién decide. Ricardo la vio resumida en su brief semanal.
- **¿Qué diferencia hay entre la calidad *ex ante* y el resultado *ex post* de una decisión?**
  Respuesta: La calidad *ex ante* se mide con lo que se sabía y cómo se razonó al decidir. El resultado *ex post* es lo que ocurrió, que además depende del azar. Se reportan por separado.
- **Una decisión bien fundada sale mal. ¿Qué pregunta corresponde hacer?**
  Respuesta: Si alguno de los seis elementos de calidad fallaba (marco, alternativas, información, valores, razonamiento o compromiso) y si había una probabilidad razonable de que saliera así. No «quién se equivocó».
- **¿Qué miden el tiempo hasta la decisión y el tiempo hasta la acción?**
  Respuesta: El primero, los días desde que la propuesta está completa hasta que decide quien tiene la autoridad; el segundo, los días desde la decisión hasta que tiene efecto visible. DEC-COM-001: 4 y 6 días.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una matriz RACI y en qué se parece y en qué se distingue de los tres roles de un objeto de decisión (propone, aprueba, ejecuta)?
   Pista: busca «matriz RACI responsable aprobador consultado informado».
2. ¿Qué es un sesgo de resultado (*outcome bias*) y qué experimentos lo mostraron?
   Pista: busca «outcome bias Baron Hershey».
3. ¿Qué es un diario de decisiones y cómo se usa para evaluar la calidad de las propias decisiones con el tiempo?
   Pista: busca «decision journal».
4. ¿Qué es el estándar DMN (*Decision Model and Notation*) y para qué sirve?
   Pista: busca «DMN decision tables OMG».
5. ¿Qué son los costos hundidos y cómo afectan la decisión de detener un proyecto?
   Pista: busca «sunk cost fallacy».

### Para saber más

- [Documenting Architecture Decisions, de Michael Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) · lectura
- [Architecture Decision Records](https://adr.github.io/) · sitio de referencia
- [Decision Quality (Spetzler, Winter y Meyer, 2016)](https://www.wiley.com/en-us/Decision+Quality%3A+Value+Creation+from+Better+Business+Decisions-p-9781119144670) · libro
- [Decision analysis (Wikipedia)](https://en.wikipedia.org/wiki/Decision_analysis) · lectura
- [Annie Duke: Thinking in Bets](https://www.annieduke.com/books/) · libro
- [Gestión por excepción (capítulo 6 de este curso)](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html) · curso
- [Definir objetivos: el ciclo de objetivos](https://aaramirez.github.io/definicion-de-objetivos/13-el-ciclo-de-objetivos.html) · curso
