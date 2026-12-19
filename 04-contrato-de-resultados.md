---
titulo: "El contrato de resultados: qué se logra, cómo se verifica y qué se puede hacer solo"
curso: "Gestión por resultados con IA"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El contrato de resultados: qué se logra, cómo se verifica y qué se puede hacer solo

*El jueves 15 de julio de 2027, día 15 del piloto, Sebastián Prieto, gerente de compras de Alimentos Ejemplo, acepta por escrito un resultado: bajar el costo de material de 13,50 a 12,15 dólares por caja. Camila Rojas, de control de gestión, pasó dos semanas convirtiendo la meta que la junta aprobó en marzo en una página que dice qué se logra, hasta dónde se puede llegar, qué puede hacer el equipo sin pedir permiso y cómo se probará el resultado. Este capítulo recorre esa página campo por campo, la escribe en YAML y la valida con un script de Python, y termina con la forma de ordenar varios contratos cuando no caben todos a la vez. Harás dos laboratorios y una práctica.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html.

El jueves 15 de julio de 2027 es el día 15 del piloto de noventa días de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados de un país latinoamericano (la historia, como todas las cifras del curso, es **sintética**: está inventada para enseñar). **Camila Rojas**, gerente de control de gestión, le pone delante a **Sebastián Prieto**, gerente de compras, una página. La meta que está en ella no es nueva: Sebastián la propuso en enero y la junta la aprobó en marzo. Bajar el costo del material **10 %**, de **13,50 a 12,15 USD por caja** a diciembre de 2027, vale unos **US$2,7 millones** de EBITDA a volumen constante. Lo nuevo es todo lo demás que la página dice alrededor de la meta.

Sebastián la lee con el lápiz en la mano. Quiere saber qué le están pidiendo exactamente, qué puede decidir él solo, qué pasa si el rechazo de materia prima sube y cómo se va a saber, dentro de un año, si el resultado fue suyo. Esa página es el **contrato de resultados** (*Outcome Contract*) y es la pieza con la que el modelo del curso delega: la gerencia fija el resultado y sus límites; el equipo, con sus personas y sus agentes, decide el cómo. Del contexto de ese modelo ya hablaron el [capítulo 2](https://aaramirez.github.io/gestion-por-resultados/02-el-resultado-como-unidad.html) (qué es un resultado) y el [capítulo 3](https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html) (la gestión de resultados y las fábricas).

## Qué fija el contrato y qué deja libre: el qué, el porqué y los límites, no la secuencia de tareas

Imagina que tomas un taxi. Le dices tres cosas: adónde vas, cuánto estás dispuesto a pagar como máximo y que quieres llegar sano. No le dices por qué calles ir. Si te lo pidiera todo con detalle, no necesitarías un taxista, y si cambia la ruta porque hay una obra, tampoco tienes que enterarte. Pero hay cosas que sí le exiges: que no se pase del tope, que respete los semáforos y que te avise si algo le impide llegar. El contrato de resultados funciona igual.

Un **contrato de resultados** (*Outcome Contract*) es un acuerdo interno, escrito y versionado, que dice qué debe conseguirse, por qué, dentro de qué límites y cómo se verificará, y que nombra a una persona responsable. No es un contrato legal con un tercero ni un contrato laboral, y no sirve para evaluar a nadie: es la forma de dejar claro lo que se delega. **Esta es una propuesta de gestión, no una norma universal:** el nombre «contrato de resultados» y sus campos son convenciones del modelo del curso. Lo que hay detrás tiene antecedentes serios, como la **gestión basada en resultados** (*results-based management*) de los organismos de desarrollo, que organiza el trabajo en torno a resultados esperados y no a actividades (por ejemplo, el manual del Grupo de las Naciones Unidas para el Desarrollo (UNDG, *United Nations Development Group*) de 2011, [en la página de la Organización Internacional del Trabajo](https://www.ilo.org/resource/undg-results-based-management-handbook-2011)).

Lo que el contrato **fija**:

- **El qué**: el resultado, su meta y su fecha.
- **El porqué**: el objetivo superior del que cuelga.
- **Los límites**: lo que no se puede degradar para lograr la meta.
- **Quién responde**: el **dueño del resultado** (*outcome owner*), una persona, y quién verifica.
- **Cómo se probará**: el método y la evidencia.

Lo que **deja libre**: la secuencia de tareas, la herramienta o el procedimiento que se use, cómo se reparte el trabajo entre personas y agentes y el ritmo del equipo. A un contrato que dice «primero haz A y después B» le sobra una letra: es un plan de proyecto con otro nombre. Aquí manda lo contrario: Sebastián puede lograr la meta con un asistente que compara cotizaciones, con una plantilla única de cotización o con una renegociación, y el contrato no cambia. Eso es lo que hace posible la **autonomía acotada** (*bounded autonomy*) de la que habla la cuarta sección.

*Diagrama: **Lo que fija y lo que deja libre.** A la izquierda, en azul, las cinco cosas que el contrato fija, con los datos del contrato OUT-COM-001: el qué (de 13,50 a 12,15 USD por caja), el porqué (el objetivo OBJ-2027-MAT), los límites, quién responde y cómo se prueba. A la derecha, en verde, lo que deja libre: la secuencia de tareas, la herramienta, el reparto del trabajo entre personas y agentes y el ritmo del equipo. Abajo, la analogía del taxi: destino, tope y llegar sano; la ruta, de quien conduce.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html#04-diagrama-1))

## Los campos: objetivo superior, resultado, dueño, línea base, meta, trayectoria, indicador y fuente

Un contrato tiene catorce campos. No hay que memorizarlos: cada uno contesta una pregunta que alguien haría tarde o temprano, y si falta, se hace en el peor momento (cuando el resultado ya va mal). La tabla los resume con el contrato de Sebastián, que se llama **OUT-COM-001** (OUT por *outcome*, COM por compras).

| Campo | La pregunta que contesta | En OUT-COM-001 |
|---|---|---|
| Identificador y versión | ¿De cuál versión hablamos? | OUT-COM-001, versión 1 |
| Objetivo superior | ¿Para qué existe? | OBJ-2027-MAT: bajar el costo del material sin perder calidad |
| Resultado | ¿Qué cambia, de forma verificable? | Bajar el costo de material por caja |
| Dueño | ¿Quién responde? | Sebastián Prieto |
| Línea base y periodo | ¿De dónde se parte? | 13,50 USD por caja, año 2026 |
| Meta y fecha | ¿Hasta dónde y para cuándo? | 12,15 al 31 de diciembre de 2027 |
| Trayectoria esperada | ¿Por dónde debería ir? | 13,45 (jun), 12,80 (sep), 12,15 (dic) |
| Indicador y fuente | ¿Cómo se mide y de dónde sale el número? | `KPI.PROCUREMENT.MATERIAL_UNIT_COST`, ERP (*Enterprise Resource Planning*) conciliado |
| Límites | ¿Qué no se puede degradar? | Seis límites (sección siguiente) |
| Dependencias | ¿Qué necesita de otros? | Iniciativas de harinas y de empaque; acceso a cotizaciones |
| Autonomía | ¿Qué se hace sin permiso? | Analizar, simular, recomendar |
| Escalamiento | ¿Cuándo y a quién se avisa? | Tres reglas con plazos |
| Verificación | ¿Cómo se prueba? | Puente del costo y grupo de comparación |
| Sostenibilidad | ¿Se mantiene? | Tres meses de observación |

Cuatro de ellos merecen una mirada más lenta.

**El objetivo superior.** Todo contrato cuelga de un objetivo de la cartera de la empresa, que lleva **Daniela Ortiz**, jefa de planificación estratégica. Un resultado que no sirve a ningún objetivo es una actividad con buena prensa. El objetivo `OBJ-2027-MAT` explica además la segunda mitad de la frase, «sin perder calidad», que se vuelve límite.

**El dueño.** Es una persona, no un área: «Compras» no responde, Sebastián sí. Puede haber muchos que ejecuten (veinte compradores, agentes, el área de tecnología de la información), pero el dueño es uno, y es quien acepta el contrato. Por qué un único dueño y cómo se reparte lo compartido se explica en [«Definir objetivos»](https://aaramirez.github.io/definicion-de-objetivos/11-equipo-individual-compartido.html).

**La línea base y la meta.** La **línea base** (*baseline*) es el punto de partida con su periodo; la **meta** (*target*) es el valor y la fecha a los que se quiere llegar. La base de 13,50 es el costo de material por caja de todo el año 2026, **no** el de mayo: sin el periodo, dos personas elegirían dos bases y discutirían el avance. Cómo se fijan metas y umbrales sin hacer daño está en [«Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/09-metas-y-umbrales.html).

**La trayectoria esperada.** La **trayectoria esperada** (*expected trajectory*) son hitos de resultado en el tiempo, que **no tienen por qué ser una recta**. Los contratos anuales de harinas entran en vigor en julio, así que el costo no puede bajar a ritmo parejo: 13,45 al 30 de junio (casi nada ha cambiado), 12,80 al 30 de septiembre y 12,15 al 31 de diciembre. El hito de septiembre es, además, el resultado clave del trimestre en los objetivos de Compras (sección 8). La trayectoria es lo que permite decir si un 60 % de avance es bueno o malo: el [capítulo 5](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html) lo usa de punta a punta.

**El indicador y la fuente.** El resultado se mide con un indicador de nombre estable, `KPI.PROCUREMENT.MATERIAL_UNIT_COST`, el mismo identificador del árbol de indicadores de [«Árboles de valor»](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html). Es el costo de material por caja, en USD, mensual, decreciente. La fuente es el **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales: el sistema donde la empresa registra compras, inventario y contabilidad) **conciliado con contabilidad**. El contrato apunta al indicador por su identificador: la ficha completa del indicador (fórmula, calidad del dato, responsable) vive en su propio lugar (sección 8).

*Diagrama: **El contrato OUT-COM-001 anotado.** Cinco bloques de arriba abajo: quién (dueño, quien verifica, quien valida los beneficios), qué (objetivo, resultado, indicador, base, meta y trayectoria), dentro de qué (límites y dependencias), qué se puede hacer solo (autonomía y escalamiento) y cómo se prueba (verificación y sostenibilidad). A la izquierda, el nombre de cada bloque y los campos que reúne; a la derecha, lo que dice el contrato.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html#04-diagrama-2))

> **Laboratorio interactivo: Editor de contratos**
>
> Completa el contrato de Sebastián. Cada uno de los diez campos tiene tres opciones: vacío, un valor vago (el que suele aparecer en un primer borrador) o un valor preciso (el de OUT-COM-001). Parte del «Borrador del 1 de julio» y precisa los campos hasta que el laboratorio diga que se puede verificar. Después compara con «Contrato aceptado el 15 de julio» y mira qué se puede hacer con un contrato verificable pero todavía incompleto: ¿qué campos hacen falta para gestionar y cuáles, solo para verificar?
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html#04-lab-1

## Los límites (*guardrails*): calidad, riesgo, seguridad, presupuesto y servicio

Bajar el costo del material es fácil si se acepta comprar peor: con materia prima de menor calidad el costo por caja cae mañana y el rechazo en recepción sube pasado mañana. Por eso el contrato nombra, junto a la meta, los **límites** (*guardrails*): condiciones que **no pueden degradarse** para lograrla. Un límite no es otra meta que se compensa con la primera: si se cruza, el resultado está mal aunque el indicador principal vaya bien.

OUT-COM-001 tiene seis límites, que cubren cuatro de los cinco tipos del título (calidad, riesgo, presupuesto y servicio) y agregan uno contable:

- **Calidad**: el rechazo de materia prima en recepción no pasa de **1,5 %** (hoy está en 1,2 %).
- **Servicio**: el **OTIF** (*On Time In Full*, entregado a tiempo y completo: el porcentaje de pedidos que llegan en fecha y con todo lo pedido) de la empresa no baja de **88 %**. Ese indicador es de Federico Lagos, director de operaciones; Sebastián no lo gestiona, pero no puede degradarlo.
- **Calidad de la comparación**: los errores de comparación del asistente de inteligencia artificial (IA, *AI*) no pasan de **2 %**.
- **Riesgo y control**: **100 %** de cumplimiento de la política de compras (tres cotizaciones por encima de US$5.000, y **segregación de funciones**: quien pide una compra no es quien la aprueba).
- **Presupuesto**: el piloto no gasta más de **US$24.000**.
- **Contabilidad**: **ningún beneficio se cuenta dos veces**.

La seguridad aparece de otra manera: un incidente de seguridad o de datos no es una desviación del costo y sigue su propio protocolo (se ve en la sección siguiente y en el [capítulo 6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html)).

Tres reglas para escribir buenos límites. Primero, cada uno lleva **un valor y una unidad**: «cuidar la calidad» no es un límite, «rechazo ≤ 1,5 %» sí. Segundo, cada uno tiene una fuente y alguien que lo mide, porque un límite que nadie observa no existe. Tercero, **cruzar uno cambia el estado del resultado a «Desviado»** (capítulo 5) y activa el escalamiento, aunque la meta vaya bien. Cuántos avisos genera cada límite y a partir de qué valor se considera excepción es asunto del capítulo 6.

*Diagrama: **Los seis límites del contrato.** Una fila por límite, con su tipo, su valor y una nota. Calidad: rechazo de materia prima hasta 1,5 % (hoy 1,2 %). Servicio: OTIF de la empresa de 88 % o más. Calidad de la IA: errores de comparación de hasta 2 %. Control: cumplimiento de la política de compras del 100 %. Presupuesto: hasta US$24.000. Contabilidad: ningún beneficio contado dos veces. Abajo: si se cruza un límite, el estado pasa a «Desviado», se avisa a Sebastián en un día hábil y la ampliación se suspende.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html#04-diagrama-3))

## Autonomía y escalamiento: lo que se hace sin pedir permiso, lo que pide aprobación y a quién se escala

Los límites dicen hasta dónde se puede llegar; la **autonomía** dice qué se puede hacer sin preguntar. El contrato de Sebastián reparte las acciones en dos grupos:

- **Sin pedir permiso**: analizar datos, simular escenarios y preparar recomendaciones. Son acciones que no comprometen dinero, no cambian nada en el mundo real y se pueden deshacer.
- **Con aprobación**: cambiar contratos, comprometer gasto y dar de alta proveedores. Cada una exige la firma de quien tiene autoridad para esa acción y ese monto.

Esta autonomía no depende de si quien actúa es una persona o un agente de IA: depende de la **acción**. El [capítulo 14](https://aaramirez.github.io/gestion-por-resultados/14-agentes-y-autonomia.html) la detalla por niveles (de A0 a A4) y por monto, contexto y reversibilidad; aquí basta la regla del contrato: lo que no está en la lista «sin permiso» pide aprobación.

El **escalamiento** (*escalation*) es el aviso a quien tiene la autoridad para decidir lo que el equipo no puede. No es una acusación: es la forma de que una decisión llegue a tiempo a quien le toca. Cada regla de escalamiento tiene tres partes: **cuándo** (la condición), **a quién** y **en cuánto tiempo**. Las del contrato son tres:

| Cuándo | A quién | Plazo |
|---|---|---|
| Un límite se vulnera | Sebastián Prieto | 1 día hábil |
| La meta queda fuera del intervalo del pronóstico dos meses seguidos | Comité de desempeño (lo coordina Camila) | Siguiente comité mensual |
| Incidente de seguridad o de datos | Protocolo de incidentes | De inmediato, aunque el costo no se desvíe |

La segunda regla usa el pronóstico con su intervalo, que se explica en el capítulo 5. La tercera no depende de la meta: un incidente de seguridad se atiende aunque el costo del material esté perfecto. El **comité de desempeño** de Alimentos Ejemplo se reúne el segundo martes de cada mes, con Camila.

*Diagrama: **Autonomía y escalamiento.** Arriba, dos columnas: lo que el equipo hace sin permiso (analizar datos, simular escenarios, preparar recomendaciones) y lo que pide aprobación (cambiar contratos, comprometer gasto, dar de alta proveedores), con una nota sobre quién aprueba. Abajo, las tres reglas de escalamiento: cada condición, con una flecha hacia el destinatario y el plazo.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html#04-diagrama-4))

## Verificación y sostenibilidad: método de atribución, evidencia y periodo de observación

Quien dice «el resultado se logró» no es quien lo verifica. El contrato nombra los tres elementos de la comprobación:

- **El método de atribución.** La **atribución** (*attribution*) es decidir cuánto de un cambio se debe a una intervención concreta. Si el costo baja 0,45 USD por caja, ¿cuánto es del asistente, cuánto de los contratos de harinas, cuánto del dólar? OUT-COM-001 usa dos métodos: un **puente del costo**, que descompone la baja en causas (lo arma la directora financiera, Valeria Saavedra, y se ve en el [capítulo 12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html)), y un **grupo de comparación** (*comparison group*), compradores que no usan el asistente en las mismas categorías y fechas, para estimar la parte que le corresponde. El diseño de comparaciones, con sus trampas, se explica en [«Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html).
- **La evidencia.** Qué datos se aceptan: observaciones del indicador conciliadas con contabilidad, no cifras de una planilla personal.
- **La aceptación.** **Camila verifica el resultado**: comprueba que el indicador, de su fuente, muestra lo que el contrato pide. **Valeria valida cada beneficio** antes de contarlo. Son dos revisiones distintas con dos responsables: que el costo bajó no es lo mismo que decir cuánto vale el asistente. Esa idea de validar los beneficios tiene antecedentes en la **gestión de beneficios** (*benefits realization management*), una práctica de la gestión de proyectos y programas de la que hay guías del PMI y de otras organizaciones ([resumen en Wikipedia](https://en.wikipedia.org/wiki/Benefits_realisation_management)).

La **sostenibilidad** completa la verificación. Un costo que baja una vez y vuelve a subir al mes siguiente no es un resultado. Por eso el contrato fija un periodo de observación posterior al logro: **tres meses** después de alcanzar la meta, para comprobar que se mantiene sin esfuerzo extraordinario. Solo entonces se cierra el contrato.

*Diagrama: **Verificar un resultado es contestar tres preguntas distintas.** Tres columnas: ¿bajó el costo? (el indicador del ERP conciliado con contabilidad; verifica Camila), ¿por qué bajó? (el puente del costo; lo arma Valeria) y ¿cuánto es del asistente? (el grupo de comparación; lo valida Valeria). Debajo, la línea de sostenibilidad: meta alcanzada, tres meses de observación y resultado sostenido.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html#04-diagrama-5))

## El contrato del material en YAML: de 13,50 a 12,15 dólares por caja

Un contrato que vive en un documento de texto libre es difícil de validar, de comparar entre versiones y de leer por un programa. Por eso se escribe en **YAML** (*YAML Ain't Markup Language*), un formato de texto pensado para que lo lean personas y programas ([especificación](https://yaml.org/spec/1.2.2/)): cada campo es una línea `nombre: valor`, las listas llevan guiones y la sangría marca qué cuelga de qué. Las claves van en español, para que las lea quien no programa; el modelo no exige ese idioma.

Este es OUT-COM-001, versión 1, aceptado el jueves 15 de julio de 2027. Los datos son los de Alimentos Ejemplo y son sintéticos:

```
contrato: OUT-COM-001
version: 1
aceptado: 2027-07-15
objetivo_superior: OBJ-2027-MAT          # Bajar el costo del material sin perder calidad
resultado: Bajar el costo de material por caja
dueno: Sebastián Prieto, gerente de compras
verifica: Camila Rojas, gerente de control de gestión
valida_beneficios: Valeria Saavedra, directora financiera

indicador:
  id: KPI.PROCUREMENT.MATERIAL_UNIT_COST
  nombre: Costo de material por caja
  unidad: USD por caja
  direccion: decreciente
  frecuencia: mensual
  fuente: ERP conciliado con contabilidad

linea_base:
  valor: 13.50
  periodo: año 2026
meta:
  valor: 12.15
  fecha: 2027-12-31

trayectoria:
  - {fecha: 2027-06-30, valor: 13.45}
  - {fecha: 2027-09-30, valor: 12.80}
  - {fecha: 2027-12-31, valor: 12.15}

dependencias:
  - Iniciativa de harinas (contratos anuales)
  - Iniciativa de empaque liviano
  - Acceso autorizado del asistente a las cotizaciones históricas

limites:
  - {id: L1, tipo: calidad,     descripcion: Rechazo de materia prima en recepción, operador: "<=", valor: 1.5, unidad: "%"}
  - {id: L2, tipo: servicio,    descripcion: OTIF de la empresa,                    operador: ">=", valor: 88,  unidad: "%"}
  - {id: L3, tipo: calidad,     descripcion: Errores de comparación del asistente,  operador: "<=", valor: 2,   unidad: "%"}
  - {id: L4, tipo: control,     descripcion: Cumplimiento de la política de compras, operador: "==", valor: 100, unidad: "%"}
  - {id: L5, tipo: presupuesto, descripcion: Presupuesto del piloto,                operador: "<=", valor: 24000, unidad: USD}
  - {id: L6, tipo: contable,    descripcion: Beneficios contados dos veces,         operador: "==", valor: 0,   unidad: casos}

autonomia:
  sin_permiso: [analizar datos, simular escenarios, preparar recomendaciones]
  con_aprobacion: [cambiar contratos, comprometer gasto, dar de alta proveedores]

escalamiento:
  - {cuando: Un límite se vulnera, a: Sebastián Prieto, plazo: 1 día hábil}
  - {cuando: La meta queda fuera del intervalo del pronóstico dos meses seguidos, a: Comité de desempeño, plazo: siguiente comité mensual}
  - {cuando: Incidente de seguridad o de datos, a: Protocolo de incidentes, plazo: de inmediato}

verificacion:
  metodo: Puente del costo (Valeria) y grupo de comparación para la parte del asistente
  evidencia: Observaciones del indicador conciliadas con contabilidad
  sostenibilidad: Tres meses de observación después de alcanzar la meta
```

Algunas lecturas rápidas. Los decimales llevan punto porque YAML lo exige; en la página, la coma. Los límites usan un operador (`<=`, `>=`, `==`) y un valor, así que un programa puede compararlos sin interpretar frases. Un cambio, como mover la meta o agregar un límite, **no sobrescribe** el contrato: genera una versión 2 con su fecha, y la versión 1 se conserva. Por eso un historial de cambios de metas y líneas base es el primer requisito de un registro de resultados (lo trata el [capítulo 15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html)).

### Práctica (en la terminal): Validar un contrato de resultados con un esquema que exige dueño, línea base, fuente y límites

Vas a escribir un validador de contratos en Python con la biblioteca PyYAML ([documentación](https://pyyaml.org/wiki/PyYAMLDocumentation)), a pasarle OUT-COM-001 y a ver qué dice cuando le quitas campos. Necesitas Python 3 (el entorno virtual se explica en [«Programación en Python»](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)). Primero, un comando por línea:

```
# Windows
py -m venv venv-contratos
venv-contratos\Scripts\activate
python -m pip install pyyaml

# macOS y Linux
python3 -m venv venv-contratos
source venv-contratos/bin/activate
python3 -m pip install pyyaml
```

Guarda el bloque YAML de arriba como `OUT-COM-001.yml` (copia desde `contrato:` hasta la última línea) y este script como `validar_contrato.py`, en la misma carpeta:

```
import sys
from datetime import date

import yaml

OPERADORES = {"<=", ">=", "==", "<", ">"}
DIRECCIONES = {"creciente", "decreciente"}

def vacio(valor):
    return valor is None or valor == "" or valor == [] or valor == {}

def revisar(c):
    errores, avisos = [], []

    # 1. Campos obligatorios de primer nivel
    for campo in ["contrato", "version", "objetivo_superior", "resultado", "dueno",
                  "verifica", "indicador", "linea_base", "meta", "trayectoria",
                  "limites", "autonomia", "escalamiento", "verificacion"]:
        if vacio(c.get(campo)):
            errores.append(f"falta el campo «{campo}»")

    # 2. El indicador: de dónde sale el número
    ind = c.get("indicador") or {}
    for campo in ["id", "unidad", "direccion", "frecuencia", "fuente"]:
        if vacio(ind.get(campo)):
            errores.append(f"indicador: falta «{campo}»")
    if ind.get("direccion") not in DIRECCIONES | {None}:
        errores.append("indicador: «direccion» debe ser creciente o decreciente")

    # 3. Línea base, meta y sentido de la mejora
    base = (c.get("linea_base") or {}).get("valor")
    meta = (c.get("meta") or {}).get("valor")
    if base is None:
        errores.append("linea_base: falta el valor")
    if (c.get("linea_base") or {}).get("periodo") is None:
        errores.append("linea_base: falta el periodo")
    if meta is None:
        errores.append("meta: falta el valor")
    if (c.get("meta") or {}).get("fecha") is None:
        errores.append("meta: falta la fecha")
    if base is not None and meta is not None:
        if base == meta:
            errores.append("la meta es igual a la línea base: el progreso no se puede calcular")
        else:
            sentido = "decreciente" if meta < base else "creciente"
            if ind.get("direccion") and ind["direccion"] != sentido:
                errores.append(f"la dirección dice {ind['direccion']} pero base y meta indican {sentido}")

    # 4. Trayectoria: fechas crecientes, valores entre la base y la meta, termina en la meta
    tray = c.get("trayectoria") or []
    anterior = None
    for hito in tray:
        f, v = hito.get("fecha"), hito.get("valor")
        if not isinstance(f, date) or v is None:
            errores.append(f"trayectoria: hito incompleto {hito}")
            continue
        if anterior and f <= anterior:
            errores.append(f"trayectoria: la fecha {f} no es posterior a la anterior")
        anterior = f
        if base is not None and meta is not None and not min(base, meta) <= v <= max(base, meta):
            errores.append(f"trayectoria: el valor {v} del {f} queda fuera de la base y la meta")
    if tray and meta is not None and tray[-1].get("valor") != meta:
        errores.append("trayectoria: el último hito no coincide con la meta")

    # 5. Límites: cada uno con tipo, operador, valor y unidad
    ids = set()
    for lim in c.get("limites") or []:
        etiqueta = lim.get("id", "?")
        if etiqueta in ids:
            errores.append(f"límite {etiqueta}: id repetido")
        ids.add(etiqueta)
        if lim.get("operador") not in OPERADORES:
            errores.append(f"límite {etiqueta}: operador inválido")
        for campo in ["tipo", "descripcion", "valor", "unidad"]:
            if vacio(lim.get(campo)):
                errores.append(f"límite {etiqueta}: falta «{campo}»")

    # 6. Autonomía y escalamiento
    aut = c.get("autonomia") or {}
    for campo in ["sin_permiso", "con_aprobacion"]:
        if vacio(aut.get(campo)):
            errores.append(f"autonomia: falta «{campo}»")
    for esc in c.get("escalamiento") or []:
        for campo in ["cuando", "a", "plazo"]:
            if vacio(esc.get(campo)):
                errores.append(f"escalamiento: falta «{campo}» en {esc}")

    # 7. Verificación
    ver = c.get("verificacion") or {}
    for campo in ["metodo", "evidencia"]:
        if vacio(ver.get(campo)):
            errores.append(f"verificacion: falta «{campo}»")
    if vacio(ver.get("sostenibilidad")):
        avisos.append("verificacion: sin periodo de sostenibilidad")
    if vacio(c.get("dependencias")):
        avisos.append("sin dependencias declaradas")
    return errores, avisos

if __name__ == "__main__":
    total = 0
    for ruta in sys.argv[1:]:
        with open(ruta, encoding="utf-8") as f:
            contrato = yaml.safe_load(f)
        errores, avisos = revisar(contrato)
        estado = "VERIFICABLE" if not errores else "NO VERIFICABLE"
        print(f"{ruta}: {estado} ({len(errores)} errores, {len(avisos)} avisos)")
        for e in errores:
            print("  error:", e)
        for a in avisos:
            print("  aviso:", a)
        total += len(errores)
    sys.exit(1 if total else 0)
```

```
# Windows
python validar_contrato.py OUT-COM-001.yml

# macOS y Linux
python3 validar_contrato.py OUT-COM-001.yml
```

1. Con el contrato completo debe imprimir `OUT-COM-001.yml: VERIFICABLE (0 errores, 0 avisos)`.
2. Borra del archivo las líneas `dueno:`, ` fuente:` (la del indicador) y ` sostenibilidad:` y vuelve a ejecutar. Dice `NO VERIFICABLE (2 errores, 1 avisos)`: falta el campo «dueno», falta la «fuente» del indicador y hay un aviso por el periodo de sostenibilidad.
3. Restaura el archivo y cambia la meta a `valor: 14.00`. Dice `NO VERIFICABLE (5 errores, 0 avisos)`: la dirección dice «decreciente» pero base y meta indican «creciente», y los tres hitos de la trayectoria y su último valor ya no encajan.
4. Agrega un límite sin `valor` y mira el error.

**Qué observar:** el script no sabe nada de compras: solo comprueba que el contrato tenga lo necesario para poder gestionarlo y que sus partes no se contradigan. Los errores de los pasos 2 y 3 son los mismos que el laboratorio del editor mostraba con campos vacíos o vagos. Eso es lo que hace un registro de resultados con cada contrato que entra: rechaza el que no se puede verificar antes de que empiece el trabajo, no después. En herramientas de producción, la misma idea se escribe como un **esquema** ([JSON Schema](https://json-schema.org/understanding-json-schema/) es el más usado) en lugar de un script a mano.

## Priorizar contratos con un puntaje multicriterio y por qué la ley y la seguridad son condiciones, no puntos

Alimentos Ejemplo no tiene un solo contrato posible: la cartera de objetivos de Daniela tiene más candidatos que equipos para atenderlos. ¿Cuál va primero? Se puede decidir a gritos o se puede decidir con un método que cualquiera pueda revisar. El método más simple es un **puntaje multicriterio** (*multi-criteria scoring*), también llamado suma ponderada (*weighted sum*), que hace parte de una familia más amplia, el análisis de decisiones multicriterio ([manual del gobierno del Reino Unido](https://www.gov.uk/government/publications/multi-criteria-analysis-manual-for-making-government-policy)). En palabras:

1. Se eligen los criterios que importan: aquí, **valor esperado, urgencia, viabilidad, confianza en la evidencia y capacidad de adopción** (cuánto cambio puede absorber el equipo que lo ejecutaría; el [capítulo 11](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html) lo detalla).
2. Se acuerda un **peso** para cada criterio, y los pesos suman 100 %. Se acuerdan **antes de mirar los resultados**: si se ajustan después hasta que gane el candidato favorito, el método solo decora la decisión.
3. Cada contrato recibe un puntaje de 1 a 5 en cada criterio, todos en la misma escala y con el mismo sentido: más es siempre mejor. Para el riesgo o el esfuerzo, donde más es peor, el puntaje se invierte.
4. La **prioridad** de cada contrato es la suma de cada peso por su puntaje.

Con unos pesos de ejemplo (valor 30 %, urgencia 20 %, viabilidad 20 %, confianza 15 % y adopción 15 %) y seis candidatos sintéticos de la cartera, esto sale así:

| Contrato candidato | Valor | Urgencia | Viabilidad | Confianza | Adopción | Prioridad |
|---|---|---|---|---|---|---|
| Costo de material por caja (OUT-COM-001) | 5 | 4 | 4 | 4 | 3 | **4,15** |
| Cobertura cambiaria al 50 % | 4 | 5 | 3 | 3 | 3 | **3,70** |
| OTIF de la empresa: 88 → 95 % | 4 | 4 | 3 | 3 | 4 | **3,65** |
| Cierre contable: de 9 a 5 días hábiles | 2 | 3 | 4 | 4 | 4 | **3,20** |
| Distribuidor del país vecino | 5 | 3 | 2 | 2 | 2 | 3,10 (no elegible) |
| Tercera receta de la Línea Balance | 3 | 2 | 3 | 2 | 4 | **2,80** |

Las cifras son ilustrativas: los puntajes los acuerda cada empresa. Fíjate en la fila del distribuidor del país vecino, que lleva Marcela. Tiene el valor más alto de la cartera (5), pero una condición legal aún no se cumple (un ejemplo ilustrativo). Aquí entra la regla más importante del método: **la ley, la seguridad y la calidad son condiciones de elegibilidad** (*eligibility conditions*), no puntos. Un contrato que incumple una de ellas no compite: se corrige primero. Si se tratara el incumplimiento como un punto menos, un valor muy alto lo compensaría y el contrato subiría en el orden aunque no se pueda ejecutar. Con todo el peso puesto en el valor, el distribuidor empata en el primer lugar con el costo de material y, con un punto menos por esa condición pendiente, todavía queda empatado con la cobertura cambiaria y el OTIF, por encima del cierre contable y de la receta. Eso es lo que el laboratorio permite probar.

Dos advertencias. La primera: este puntaje **ordena una cartera, no descompone un resultado financiero**. Sumar «valor 30 %» no significa que el contrato aporte el 30 % del EBITDA; la relación entre un indicador y el EBITDA es otra cuenta y está en [«Árboles de valor»](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html). La segunda: el puntaje no decide solo. Es una ayuda para conversar: si dos contratos quedan a una décima, la diferencia no es información.

*Diagrama: **Cómo se priorizan los contratos.** La cartera pasa primero por una compuerta de elegibilidad (ley, seguridad y calidad: sí o no). Los que no pasan no compiten y se corrigen primero. Los que pasan reciben un puntaje con cinco criterios y pesos que suman 100 % (a la derecha, pesos de ejemplo: valor 30, urgencia 20, viabilidad 20, confianza 15 y adopción 15). De ahí sale el orden de la cartera. Abajo, la fórmula: prioridad igual a la suma de cada peso por su puntaje.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html#04-diagrama-6))

> **Laboratorio interactivo: Prioriza la cartera**
>
> Mueve los pesos de valor, urgencia, viabilidad, confianza y capacidad de adopción y mira cómo cambia el orden de la cartera. Las condiciones de elegibilidad (ley, seguridad, calidad) están aparte: marca o desmarca el cumplimiento de cada contrato y mira dónde cae. Prueba «Solo el valor» y después activa el «modo equivocado», que resta un punto en lugar de excluir, para ver cuándo un incumplimiento se cuela entre los primeros.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html#04-lab-2

## La ficha de cada indicador y el vínculo con los OKR

Dos cosas que el contrato **no** hace, porque tienen su propio lugar.

**La ficha del indicador.** El contrato dice qué indicador usa (`KPI.PROCUREMENT.MATERIAL_UNIT_COST`) y de dónde sale, pero no copia su definición. La **ficha técnica** del indicador (nombre, fórmula, unidad, fuente, frecuencia, responsable, tratamiento de faltantes y reglas de calidad del dato) es un documento propio, con sus 21 campos, y se explica a fondo en [«Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/03-la-ficha-tecnica.html). La razón es práctica: el mismo indicador puede aparecer en tres contratos y en un tablero, y su definición debe cambiar en un solo sitio. El contrato lo cita por su identificador.

**Los OKR.** Los **OKR** (*Objectives and Key Results*, objetivos y resultados clave) son la herramienta de muchas empresas para fijar ambiciones trimestrales ([«Definir objetivos»](https://aaramirez.github.io/definicion-de-objetivos/06-okr.html) los trata a fondo, con su ciclo en el [capítulo 13](https://aaramirez.github.io/definicion-de-objetivos/13-el-ciclo-de-objetivos.html)). Conviven con el contrato, pero no son lo mismo. El contrato **delega un resultado anual con límites, autonomía y verificación**; un OKR **fija una ambición del trimestre** y se puntúa al cierre. En Alimentos Ejemplo, el OKR de Compras del tercer trimestre de 2027 es bajar el costo de material de 13,50 a **12,80**, que es justamente el hito de septiembre de la trayectoria. Más adelante, al cierre del T3 (se cuenta en el [capítulo 5](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html)), el costo tendrá una **lectura preliminar** de **13,05** al día 90, antes de que la contabilidad cierre el 13 de octubre: con ella, el puntaje del OKR saldría (13,50 − 13,05) ÷ (13,50 − 12,80) = 0,45 ÷ 0,70 ≈ **0,64**. Ese mismo dato preliminar, medido contra la meta del año, sería un avance del **33,3 %**. Dos porcentajes correctos para dos preguntas distintas (¿cumplió el trimestre?, ¿cuánto del año va?), y por eso no se mezclan. El contrato es el que dice cuál mide el éxito del resultado.

> **En la práctica.** El contrato de Sebastián no necesita una herramienta nueva para existir. Un archivo YAML en un repositorio con **control de versiones** (por ejemplo, Git) da historial, revisión y autoría gratis: cada cambio de meta o de límite queda con fecha y autor. Camila puede validarlo con un script como el de la práctica cada vez que alguien propone un cambio. El indicador sale del ERP y llega al tablero de **Tomás Quintero**, el analista de inteligencia de negocios, con las herramientas de BI (*Business Intelligence*, inteligencia de negocios) que la empresa ya tiene. Cuando haya decenas de contratos, hace falta un **registro de resultados** consultable, y ahí entran los catálogos de componentes (Backstage, por ejemplo, es un portal de código abierto que se usa para catalogar servicios; [sitio](https://backstage.io/), a diciembre de 2026 y solo como ejemplo del mercado). El [capítulo 15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html) es el dueño de esa lista; el [capítulo 16](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html) muestra el mínimo con que se empieza.

La idea clave: **Un resultado se delega con su meta, sus límites y su forma de verificarlo; el cómo queda libre.**

### Pruébate

- **¿Qué fija un contrato de resultados y qué deja libre?**
  Respuesta: Fija el qué (resultado, meta y fecha), el porqué (objetivo superior), los límites, quién responde y cómo se verificará. Deja libre la secuencia de tareas, la herramienta, el reparto del trabajo y el ritmo del equipo.
- **¿Por qué la línea base de OUT-COM-001 lleva el periodo «año 2026»?**
  Respuesta: Porque sin el periodo dos personas elegirían bases distintas (mayo, el último trimestre) y discutirían el avance. 13,50 USD por caja es el promedio de todo 2026.
- **¿En qué se diferencia un límite de una segunda meta?**
  Respuesta: Una segunda meta se puede compensar con la primera; un límite no. Si el rechazo pasa de 1,5 %, el resultado está mal aunque el costo baje, y el estado pasa a «Desviado».
- **¿Qué puede hacer el equipo de Sebastián sin pedir permiso y qué necesita aprobación?**
  Respuesta: Sin permiso, analizar datos, simular escenarios y preparar recomendaciones. Con aprobación, cambiar contratos, comprometer gasto y dar de alta proveedores.
- **¿Quién verifica el resultado y quién valida los beneficios?**
  Respuesta: Camila verifica que el indicador muestre lo que el contrato pide; Valeria valida cada beneficio antes de contarlo. Son dos revisiones separadas.
- **Un contrato tiene el valor más alto de la cartera pero incumple una condición legal. ¿Se le baja un punto o se lo saca?**
  Respuesta: Se lo saca de la competencia hasta que cumpla. Si fuera un punto menos, un valor muy alto lo compensaría y subiría en el orden aunque no se pueda ejecutar.
- **El OKR del tercer trimestre dice 12,80 y la lectura preliminar al día 90 (aún sin el cierre contable) es 13,05: puntaje 0,64. ¿Por qué el avance preliminar del resultado anual es 33,3 %?**
  Respuesta: Porque el OKR mide el camino del trimestre (0,45 de 0,70) y el contrato mide el camino de todo el año (0,45 de 1,35). Son dos preguntas distintas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el control de versiones y por qué un archivo de texto con historial sirve mejor que un documento compartido para guardar contratos?
   Pista: busca «qué es Git control de versiones».
2. ¿Qué es la segregación de funciones en el control interno y por qué las compras la exigen?
   Pista: busca «segregation of duties procurement».
3. ¿Qué es el método de diferencias en diferencias y cómo ayuda a estimar el efecto de una herramienta cuando no hay un experimento?
   Pista: busca «difference in differences».
4. ¿Qué otros métodos de análisis de decisiones multicriterio existen además de la suma ponderada?
   Pista: busca «AHP analytic hierarchy process».
5. ¿Qué es un esquema de validación como JSON Schema y qué ventaja tiene sobre un script escrito a mano?
   Pista: busca «JSON Schema validation YAML».

### Para saber más

- [Manual de gestión basada en resultados del UNDG, 2011](https://www.ilo.org/resource/undg-results-based-management-handbook-2011) · manual
- [Multi-criteria analysis: a manual (gobierno del Reino Unido)](https://www.gov.uk/government/publications/multi-criteria-analysis-manual-for-making-government-policy) · manual
- [Especificación de YAML 1.2.2](https://yaml.org/spec/1.2.2/) · especificación
- [Documentación de PyYAML](https://pyyaml.org/wiki/PyYAMLDocumentation) · documentación
- [Definir objetivos: OKR](https://aaramirez.github.io/definicion-de-objetivos/06-okr.html) · curso
- [Definir indicadores: la ficha técnica](https://aaramirez.github.io/definicion-de-indicadores/03-la-ficha-tecnica.html) · curso
