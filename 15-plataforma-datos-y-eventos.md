---
titulo: "La plataforma compartida, el modelo de datos y los eventos"
curso: "Gestión por resultados con IA"
posicion: "Capítulo 15 de 16"
url: https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La plataforma compartida, el modelo de datos y los eventos

*El viernes 23 de julio de 2027, día 23 del piloto, Ricardo Sandoval, jefe de TI de Alimentos Ejemplo, teme que Camila Rojas le pida comprar «una plataforma de resultados». Lo que ella necesita es más modesto y más difícil: ponerse de acuerdo en qué capas tiene la plataforma, qué cosas se registran con qué código y qué hechos se avisan entre sistemas. Este capítulo recorre las nueve capas, las once entidades que conectan un objetivo con un beneficio y con la ejecución de un agente, las reglas para que un ahorro no se cuente dos veces, el historial que no se sobrescribe, los eventos con su contrato mínimo y una lista de herramientas candidatas, solo como ejemplos. Harás dos laboratorios y una práctica con SQLite.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html.

El viernes 23 de julio de 2027 es el día 23 del piloto de noventa días de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados de un país latinoamericano (la fase B, la de visibilidad, termina el día 30). **Ricardo Sandoval**, jefe de TI (tecnología de la información), entra a la reunión con una duda escrita en el cuaderno: «¿me van a pedir una plataforma nueva?». **Camila Rojas**, de control de gestión, le muestra el contrato OUT-COM-001 que Sebastián aceptó hace una semana y una hoja de cálculo donde lleva, a mano, el avance. **Gabriela Ferreyra**, jefa de datos y gobierno, quiere saber qué datos se mueven y quién los autoriza. **Tomás Quintero**, de inteligencia de negocios (BI, *Business Intelligence*), pregunta dónde va a vivir el tablero.

Nadie sale de esa reunión con una compra. Salen con tres acuerdos: qué **capas** debe tener la plataforma (y cuáles ya existen), qué **cosas** se registran, con qué código y cómo se relacionan, y qué **hechos** se avisan entre los sistemas. Este capítulo cuenta esos acuerdos, uno por sección. Como en todo el curso, la empresa, las personas y las cifras son sintéticas. Lo que se dice de herramientas y estándares lleva su enlace.

Una advertencia que vale para todo el capítulo: los nombres de las capas, de las entidades y de los eventos son **convenciones de este modelo**, una propuesta para ordenar la discusión, no normas universales. Lo que sí es estándar, como el formato público de los eventos (CloudEvents) o los controles de integridad de una base de datos, se señala cuando aparece. El [capítulo 3](https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html) resume el modelo operativo completo, con sus seis fábricas, y el [capítulo 14](https://aaramirez.github.io/gestion-por-resultados/14-agentes-y-autonomia.html) explica a los agentes que usan esta plataforma.

## Las nueve capas: un edificio que ya tiene pisos y servicios

> **Imagínalo así.** Un edificio de oficinas. En los pisos se trabaja: en uno está la recepción que ve el público, en otro las oficinas de coordinación, en otro el archivo. Pero hay servicios que atraviesan todos los pisos: las credenciales que abren las puertas, los medidores y las cámaras que dicen qué ocurre, las cañerías por donde circula lo que todos necesitan. Cuando una empresa quiere abrir una oficina nueva, no construye otro edificio: la instala en un piso libre y se conecta a esos servicios. La plataforma compartida de la gestión por resultados es ese edificio.

La **plataforma de IA compartida** (*Enterprise AI Platform*; IA es inteligencia artificial) es el conjunto de servicios que usan todas las fábricas del modelo y los agentes que trabajan para ellas: guarda los contratos, recibe los datos, mueve los flujos, controla los permisos y deja trazas. La propuesta no es un producto único, ni seis aplicaciones nuevas obligatorias: puede empezar con piezas que la empresa ya tiene y crecer hacia servicios compartidos. Tiene nueve capas:

- **Experiencia** (*experience*): lo que ve y toca la gerencia, como el espacio del ejecutivo, la bandeja de decisiones y la consulta conversacional ([capítulo 9](https://aaramirez.github.io/gestion-por-resultados/09-espacio-del-ejecutivo.html)).
- **Gestión** (*management*): los registros donde viven los contratos de resultados, los indicadores, las decisiones y las capacidades.
- **Orquestación** (*orchestration*): los flujos que encadenan pasos, llaman a los agentes, piden aprobaciones y reintentan lo que falla.
- **Conocimiento** (*knowledge*): las fuentes autorizadas que los agentes pueden consultar, con sus versiones y metadatos.
- **Integración** (*integration*): los conectores y las APIs (*Application Programming Interface*, interfaz para que un programa hable con otro) hacia el ERP (*Enterprise Resource Planning*, el sistema donde se llevan las compras, el inventario y la contabilidad), el BI, el correo y las planillas.
- **Identidad y seguridad** (*identity and security*): quién es cada persona o servicio, qué puede hacer, dónde se guardan los secretos y quién queda registrado en la auditoría.
- **Modelos** (*models*): la puerta única a los modelos de IA aprobados, con cuotas y políticas.
- **Observabilidad** (*observability*): las trazas, las métricas, los costos y las evaluaciones que dicen qué hizo cada agente y cuánto costó.
- **Datos** (*data*): la calidad, el linaje (de dónde viene cada cifra), los contratos de datos, la clasificación y la retención.

*Diagrama: **Las nueve capas de la plataforma.** Una fila por capa, de la experiencia (arriba) a los datos (abajo). La columna central dice qué hace la capa; la derecha, qué existe ya en Alimentos Ejemplo para empezar: vistas sobre el BI de Tomás, el registro de Camila en una hoja, el flujo de compras del ERP, las cotizaciones históricas que autoriza Gabriela, el directorio de usuarios, un modelo aprobado por TI y el ERP conciliado con contabilidad. Las capas de identidad, observabilidad y datos (resaltadas en amarillo) atraviesan a todas las demás.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html#15-diagrama-1))

Mira la columna derecha de la figura: casi todo ya existe. Esa es la primera regla de la plataforma, la misma que el modelo aplica a todo: **reutilizar antes de construir**. Ricardo Sandoval no necesita comprar una plataforma; necesita saber qué capas están cubiertas, cuáles están a medias (la observabilidad, por ejemplo, hoy son registros del ERP y habrá que agregarle trazas) y cuáles faltan (el registro de resultados, que hoy es una hoja).

Cada capa tiene un responsable. En el piloto, Ricardo Sandoval responde por la disponibilidad de la plataforma y del asistente; Gabriela Ferreyra autoriza las fuentes de datos, entre ellas el ERP y las cotizaciones históricas a las que el asistente podrá acceder; Tomás Quintero arma las vistas sobre el BI existente. Del lado del diseño, este curso solo da el panorama. La arquitectura de referencia de una plataforma de agentes, con sus componentes y sus decisiones, está a fondo en [«Plataforma agéntica empresarial»](https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html); la puerta a los modelos, en [su capítulo 5](https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html), y la seguridad, en [su capítulo 17](https://aaramirez.github.io/plataforma-agentica-empresarial/17-seguridad.html).

## Las entidades: once carpetas con el mismo código

> **Imagínalo así.** Un archivador de oficina bien llevado. Cada carpeta tiene una etiqueta con un código, y cada hoja dentro de la carpeta repite el código de la carpeta a la que pertenece. Si alguien pregunta «¿de dónde salió este ahorro?», no se busca por memoria: se sigue la cadena de códigos, de la hoja a la carpeta, de la carpeta al cajón y del cajón al objetivo. Un modelo de datos es ese archivador: unas carpetas (las entidades) y unas reglas para que los códigos las conecten.

Una **entidad** (*entity*) es una clase de cosa que la plataforma registra, con sus datos esenciales y sus relaciones. El modelo propone once, las suficientes para ir de la estrategia a la evidencia y volver:

| Entidad | Qué guarda | Ejemplo del piloto |
|---|---|---|
| **Objetivo** (*Objective*) | Código, dueño, horizonte, prioridad; agrupa resultados | `OBJ-2027-MAT`, de la cartera de Daniela Ortiz |
| **Resultado** (*Outcome*) | El contrato, su estado, sus límites y sus versiones | `OUT-COM-001`, dueño Sebastián Prieto |
| **Indicador** (indicador clave de desempeño, *KPI*, *Key Performance Indicator*) | Definición, fuente, unidad y frecuencia | `KPI.PROCUREMENT.MATERIAL_UNIT_COST` |
| **Observación** (*Observation*) | Un valor del indicador, con fecha, periodo, fuente y calidad | 13,05 de septiembre, preliminar |
| **Iniciativa** (*Initiative*) | Hipótesis, costo, responsable y dependencias | `INI-COM-003`, el asistente, US$24.000 |
| **Capacidad** (*Capability*) | Producto, versión, dueño y usuarios elegibles | `CAP-COM-001`, versión 1, 20 elegibles |
| **Decisión** (*Decision*) | Pregunta, alternativas, autoridad y justificación | `DEC-COM-002`, unidades y pausa |
| **Acción** (*Action*) | Responsable, plazo, estado y evidencia | `ACT-COM-001`, cargar el catálogo de unidades |
| **Beneficio** (*Benefit*) | Tipo, valor, atribución, costos y validación | `BEN-COM-001`, US$9.600 |
| **Excepción** (*Exception*) | Severidad, impacto, causa y escalamiento | `EXC-COM-001`, errores de 6 % |
| **Ejecución de agente** (*AgentRun*) | Qué agente, qué versión, con qué permisos, con qué traza y evaluación | `RUN-000214`, el asistente v1 |

Los códigos de la forma `OUT-COM-001` o `DEC-COM-002` son los del contrato del [capítulo 4](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html) y de las decisiones del [capítulo 7](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html); los demás (`INI`, `CAP`, `ACT`, `EXC`, `RUN`) siguen la misma forma, con el área y un número. Las relaciones son las que ves en la figura: un objetivo **agrupa** resultados; un resultado **se mide** con un indicador, que **recibe** observaciones; una iniciativa **contribuye** a un resultado y una capacidad la **habilita**; una excepción **afecta** a un resultado y **se resuelve** en una decisión, que **se implementa** en acciones; un beneficio **verifica** el valor de un resultado; y una capacidad **corre como** ejecuciones de agente que **apoyan** las acciones.

*Diagrama: **Las once entidades y sus relaciones.** Cada caja trae el nombre de la entidad y un código del piloto. Las flechas dicen cómo se conectan: de arriba a la derecha (objetivo, resultado, indicador, observación) baja la cadena de medición; a la izquierda, la cadena de la excepción, la decisión y la acción; en el centro, la iniciativa con su capacidad y su beneficio; y abajo, la ejecución de agente. Las dos cajas de la derecha recuerdan las reglas de las secciones siguientes.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html#15-diagrama-2))

> **Laboratorio interactivo: Modelo de datos navegable**
>
> Parte del objetivo OBJ-2027-MAT y sigue sus relaciones hasta un beneficio validado y la ejecución de agente que lo apoyó. Usa «Siguiente paso» para recorrer el camino de seis eslabones, o pulsa cualquier entidad para ver sus datos y sus relaciones directas. Con «Valeria valida» cambia el estado del beneficio y mira qué dice la ficha antes y después del 8 de octubre. Observa también cuántas relaciones tiene el resultado: es el centro del modelo.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html#15-lab-1

Para qué sirve tanta disciplina lo ves con una pregunta de Ricardo Benavides: «¿de dónde sale ese ahorro de US$9.600?». Con los códigos, la respuesta se recorre sola: el beneficio `BEN-COM-001` verifica el resultado `OUT-COM-001`, lo generó la iniciativa `INI-COM-003`, que se apoya en la capacidad `CAP-COM-001`, que corrió como ejecuciones de agente con su traza; y el resultado pertenece al objetivo `OBJ-2027-MAT`. Esa es la **trazabilidad** (*traceability*) de punta a punta que da nombre al patrón del capítulo.

## Muchas iniciativas para muchos resultados: reglas de atribución

Una iniciativa rara vez toca un solo resultado, y un resultado rara vez depende de una sola iniciativa. El contrato del material recibe aportes de los contratos de harinas, del empaque liviano y del asistente; y el ahorro de harinas puede interesarle también al resultado de producción, que mide la merma. En el modelo de datos eso es una relación de **muchos a muchos** (*many-to-many*). Si no se pone una regla, ocurre lo que ya viste en el [capítulo 1](https://aaramirez.github.io/gestion-por-resultados/01-producir-no-es-lograr.html): cada dueño cuenta el beneficio completo como suyo y la suma de lo «ahorrado» supera lo que de verdad ocurrió. A eso se le llama **doble conteo** (*double counting*).

La plataforma impide el doble conteo con una **regla de atribución** (*attribution rule*): una tabla intermedia que, para cada beneficio, dice a qué resultados se atribuye y en qué porcentaje. Las reglas son pocas:

1. **Cada beneficio suma 100 %.** Si una parte va al resultado de compras, el resto debe ir a otro o quedar sin atribuir; nunca puede sumar más de 100 %.
2. **Un beneficio tiene un solo dueño y un solo validador.** Quien lo reclama no es quien lo valida; en el piloto, Valeria Saavedra valida y Camila Rojas verifica el resultado.
3. **El valor se cuenta una vez, y las demás referencias van con 0 %.** El resultado de producción puede mencionar el ahorro de harinas como contexto, pero no lo suma.
4. **Si la atribución no se puede establecer, se declara.** Lo que se tiene es una asociación, no un efecto causal, y así se registra ([capítulo 12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html) trae los métodos y sus límites).
5. **La regla es del sistema, no de la buena voluntad.** La base de datos rechaza o marca un beneficio cuya atribución pase de 100 %.

*Diagrama: **Dos reglas que protegen el historial y el valor.** Arriba a la izquierda, sin regla: el ahorro de harinas de US$1,35 M al año lo reclaman Compras y Producción al 100 % cada uno y suma 200 %, un doble conteo. Arriba a la derecha, con regla: Compras cuenta el valor al 100 % y Producción lo menciona al 0 %, como referencia. Abajo, el historial: la versión 1 del contrato, vigente desde el 15 de julio de 2027, nunca se sobrescribe; si cambiara la meta se agregaría una versión 2 y la primera seguiría consultable.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html#15-diagrama-3))

Este es el mismo caso de las harinas que en [«Árboles de valor»](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html) reclaman compras y producción: allá se ve cómo el motor evita duplicar beneficios dentro de un árbol, y aquí se ve la tabla que lo hace posible. En el puente del costo de septiembre, el ahorro de harinas (−0,20 USD por caja) pertenece a la iniciativa de harinas, firmada en junio, antes del piloto; el asistente aporta −0,03. Sin una regla, el asistente habría podido «reclamar» todo el −0,45.

### Práctica (en la terminal): Armar un registro de resultados mínimo con SQLite y consultar el estado de cada uno

Vas a crear, en la memoria de tu computador, una base de datos con cinco tablas (objetivos, resultados, observaciones, pronóstico y beneficios, más la tabla de atribución), a cargar los datos sintéticos del piloto y a preguntarle el estado de cada resultado. Necesitas Python 3; SQLite viene incluido y no hay que instalar nada más. El entorno virtual se explica en [«Programación en Python»](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html), y SQLite, en [«Bases de datos»](https://aaramirez.github.io/bases-de-datos/temario.html). Un comando por línea; el script está debajo.

```
# Windows
py -m venv venv-registro
venv-registro\Scripts\activate

# macOS y Linux
python3 -m venv venv-registro
source venv-registro/bin/activate
```

Guarda este script como `registro_resultados.py`:

```
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("PRAGMA foreign_keys = ON")
db.executescript("""
CREATE TABLE objetivo (
    id TEXT PRIMARY KEY, nombre TEXT NOT NULL, dueno TEXT NOT NULL);
CREATE TABLE resultado (
    id TEXT PRIMARY KEY,
    objetivo_id TEXT NOT NULL REFERENCES objetivo(id),
    nombre TEXT NOT NULL, dueno TEXT NOT NULL,
    base REAL NOT NULL, meta REAL NOT NULL);
CREATE TABLE observacion (
    id INTEGER PRIMARY KEY,
    resultado_id TEXT NOT NULL REFERENCES resultado(id),
    periodo TEXT NOT NULL, valor REAL NOT NULL,
    conciliada INTEGER NOT NULL CHECK (conciliada IN (0, 1)));
CREATE TABLE pronostico (
    resultado_id TEXT PRIMARY KEY REFERENCES resultado(id),
    central REAL NOT NULL, bajo REAL NOT NULL, alto REAL NOT NULL);
CREATE TABLE beneficio (
    id TEXT PRIMARY KEY, tipo TEXT NOT NULL, valor_usd REAL NOT NULL,
    validado_por TEXT);
CREATE TABLE atribucion (
    beneficio_id TEXT NOT NULL REFERENCES beneficio(id),
    resultado_id TEXT NOT NULL REFERENCES resultado(id),
    porcentaje REAL NOT NULL CHECK (porcentaje >= 0 AND porcentaje <= 100),
    PRIMARY KEY (beneficio_id, resultado_id));
""")

db.execute("INSERT INTO objetivo VALUES ('OBJ-2027-MAT', 'Bajar el costo del material sin perder calidad', 'Daniela Ortiz')")
db.executemany("INSERT INTO resultado VALUES (?,?,?,?,?,?)", [
    ("OUT-COM-001", "OBJ-2027-MAT", "Bajar el costo de material por caja", "Sebastián Prieto", 13.50, 12.15),
    ("OUT-PRO-001", "OBJ-2027-MAT", "Bajar la merma en planta", "El jefe de producción", 3.0, 2.0),
])
db.executemany("INSERT INTO observacion (resultado_id, periodo, valor, conciliada) VALUES (?,?,?,?)", [
    ("OUT-COM-001", "2027-04", 13.48, 1), ("OUT-COM-001", "2027-05", 13.46, 1),
    ("OUT-COM-001", "2027-06", 13.42, 1), ("OUT-COM-001", "2027-07", 13.28, 1),
    ("OUT-COM-001", "2027-08", 13.16, 1), ("OUT-COM-001", "2027-09", 13.05, 0),
])
db.execute("INSERT INTO pronostico VALUES ('OUT-COM-001', 12.70, 12.45, 12.95)")
db.executemany("INSERT INTO beneficio VALUES (?,?,?,?)", [
    ("BEN-COM-001", "ahorro contable", 9600, None),
    ("BEN-COM-002", "capacidad liberada", 5600, None),
])
db.executemany("INSERT INTO atribucion VALUES (?,?,?)", [
    ("BEN-COM-001", "OUT-COM-001", 100), ("BEN-COM-002", "OUT-COM-001", 100)])

# Estado de cada resultado: reglas simples (el capítulo 5 explica las de verdad)
print("RESULTADOS")
for r in db.execute("SELECT id, nombre, base, meta FROM resultado ORDER BY id").fetchall():
    rid, nombre, base, meta = r
    ult = db.execute("SELECT periodo, valor, conciliada FROM observacion WHERE resultado_id=? ORDER BY periodo DESC LIMIT 1", (rid,)).fetchone()
    if ult is None:
        print(f"{rid}: evidencia insuficiente (sin observaciones)")
        continue
    periodo, valor, conc = ult
    progreso = (base - valor) / (base - meta) * 100
    pron = db.execute("SELECT central, bajo, alto FROM pronostico WHERE resultado_id=?", (rid,)).fetchone()
    if valor <= meta:
        estado = "alcanzado"
    elif pron and pron[1] <= meta <= pron[2]:
        estado = "en curso"
    elif pron:
        estado = "en riesgo"
    else:
        estado = "evidencia insuficiente"
    marca = "conciliada" if conc else "preliminar"
    print(f"{rid}: {nombre} | {periodo} = {valor:.2f} ({marca}) | progreso {progreso:.1f} % | estado: {estado}")

# Regla contra el doble conteo: la atribución de cada beneficio no pasa de 100 %
print("\nATRIBUCION")
for b, total in db.execute("SELECT beneficio_id, SUM(porcentaje) FROM atribucion GROUP BY beneficio_id"):
    print(f"{b}: {total:.0f} % atribuido", "OK" if total <= 100 else "DOBLE CONTEO")

# Compras y producción reclaman el mismo ahorro de harinas: se detecta
db.execute("INSERT INTO beneficio VALUES ('BEN-HAR-001', 'ahorro contable', 1350000, NULL)")
db.executemany("INSERT INTO atribucion VALUES (?,?,?)", [
    ("BEN-HAR-001", "OUT-COM-001", 100), ("BEN-HAR-001", "OUT-PRO-001", 100)])
print("\nDespués de que compras y producción reclaman las harinas:")
for b, total in db.execute("SELECT beneficio_id, SUM(porcentaje) FROM atribucion GROUP BY beneficio_id HAVING SUM(porcentaje) > 100"):
    print(f"{b}: {total:.0f} % atribuido -> DOBLE CONTEO, no se puede validar")

print("\nBENEFICIOS SIN VALIDAR")
for b, tipo, valor in db.execute("SELECT id, tipo, valor_usd FROM beneficio WHERE validado_por IS NULL ORDER BY id"):
    print(f"{b} | {tipo} | US$ {valor:,.0f}".replace(",", "."))

# La clave foránea protege el historial: no se puede borrar un resultado con observaciones
try:
    db.execute("DELETE FROM resultado WHERE id = 'OUT-COM-001'")
except sqlite3.IntegrityError as e:
    print("\nNo se puede borrar el resultado con observaciones:", e)
```

```
# Windows
python registro_resultados.py

# macOS y Linux
python3 registro_resultados.py
```

1. Compara lo que imprime con la salida de abajo.
2. Agrega, antes de la consulta de estados, una observación del segundo resultado con `db.execute("INSERT INTO observacion (resultado_id, periodo, valor, conciliada) VALUES ('OUT-PRO-001', '2027-10', 2.8, 1)")` y vuelve a ejecutar: ahora muestra su progreso, pero sigue sin un estado firme, porque no tiene pronóstico.
3. Cambia el 100 de la atribución de `BEN-HAR-001` a `OUT-PRO-001` por 0 (una mención sin valor) y vuelve a ejecutar: el aviso de doble conteo desaparece.

```
RESULTADOS
OUT-COM-001: Bajar el costo de material por caja | 2027-09 = 13.05 (preliminar) | progreso 33.3 % | estado: en riesgo
OUT-PRO-001: evidencia insuficiente (sin observaciones)

ATRIBUCION
BEN-COM-001: 100 % atribuido OK
BEN-COM-002: 100 % atribuido OK

Después de que compras y producción reclaman las harinas:
BEN-HAR-001: 200 % atribuido -> DOBLE CONTEO, no se puede validar

BENEFICIOS SIN VALIDAR
BEN-COM-001 | ahorro contable | US$ 9.600
BEN-COM-002 | capacidad liberada | US$ 5.600
BEN-HAR-001 | ahorro contable | US$ 1.350.000

No se puede borrar el resultado con observaciones: FOREIGN KEY constraint failed
```

**Qué observar:** el estado de `OUT-COM-001` sale «en riesgo» porque su meta (12,15) cae fuera del intervalo del pronóstico (12,45 a 12,95), y el progreso es 33,3 %: (13,50 − 13,05) ÷ 1,35. El segundo resultado no tiene observaciones y por eso dice «evidencia insuficiente», nunca 0 %. La consulta de atribución encuentra el doble conteo sin que nadie lo mire. Y la última línea muestra la clave foránea: la base se niega a borrar un resultado que tiene historia (SQLite no la aplica a menos que la actives con `PRAGMA foreign_keys = ON`, como hace el script; [documentación](https://www.sqlite.org/foreignkeys.html)). Las reglas de estado del script son una versión mínima; las de verdad, con los seis estados, están en el [capítulo 5](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html).

## Un historial que no se sobrescribe: metas, definiciones y líneas base

Hay un error silencioso que arruina cualquier registro de resultados: **corregir el pasado para que se vea mejor**. Si la meta del material pasa de 12,15 a 12,50 y el sistema sobrescribe la anterior, el informe de agosto «cambia» solo, y el avance de ayer deja de coincidir con el de hoy. Nadie sabrá qué se prometió ni cuándo. Por eso la plataforma trata los datos de gestión como un libro contable: se agrega, no se borra.

Concretamente, tres cosas no se sobrescriben nunca:

- **La meta.** Cada versión del contrato guarda su meta, su fecha de vigencia y el motivo. La meta de 12,15 que la junta aprobó en marzo de 2027 quedó en el contrato OUT-COM-001 versión 1, vigente desde el 15 de julio, cuando Sebastián lo aceptó. Si en un comité futuro alguien propone cambiarla, nace la versión 2 con su fecha y la 1 sigue ahí, para que el avance se mida contra lo que regía en cada momento.
- **La definición del indicador.** Si el costo de material por caja pasa a incluir fletes, eso es un cambio de definición: se versiona, y los valores anteriores se marcan como calculados con la definición antigua, porque no son comparables ([«Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/10-calidad-del-dato.html) trata la calidad del dato).
- **La línea base.** El 13,50 del año 2026 se cambia solo con un re-establecimiento declarado de la línea base, con razón y fecha, y con el aviso de que el avance cambia por ese motivo y no por el desempeño.

El mismo principio sirve para los datos que llegan tarde o se corrigen. El valor de septiembre, 13,05, es una lectura preliminar hasta que cierra la contabilidad, unos nueve días hábiles después; cuando llegue el dato conciliado, no reemplaza al preliminar: se agrega como una observación nueva, marcada como conciliada, y la preliminar queda en la historia con su fecha. Este patrón, que distingue **cuándo ocurrió algo** de **cuándo lo supimos**, se llama historia *bitemporal* y lo explica Martin Fowler en su artículo [«Bitemporal History»](https://martinfowler.com/articles/bitemporal-history.html). No hace falta aplicarlo con todo rigor en el piloto; sí conviene guardar la fecha en que cada cosa se registró.

## Los eventos: la plataforma se entera cuando algo pasa

> **Imagínalo así.** El timbre de una casa. Quien lo toca no sabe quién va a abrir: puede ser el que está en la cocina o el que está en el patio. Solo avisa un hecho («llegó alguien»), y cada habitante decide qué hace con eso. Si alguien tuviera que ir de puerta en puerta preguntando «¿llegó algo?» cada cinco minutos, la casa viviría pendiente de nada. Un **evento** funciona como el timbre: un sistema avisa que algo ocurrió y los que están interesados reaccionan.

Un **evento** (*event*) es el aviso de un hecho que ya ocurrió, escrito en pasado y con un nombre estable: `kpi.observed` («indicador observado»), `exception.detected` («excepción detectada»). No pide nada: un evento es distinto de una orden. Quien lo emite (el productor) no sabe quién lo recibe, y eso permite agregar un consumidor nuevo sin tocar al que ya existe. Los nombres siguen la forma `entidad.hecho_en_pasado`. Los ocho del modelo, con el uso que tuvieron en el piloto:

| Evento | Cuándo ocurrió en el piloto | Quién reacciona |
|---|---|---|
| `outcome.created` / `outcome.revised` | 15 de julio: Sebastián acepta el contrato OUT-COM-001 | Orquestación, catálogo, gobierno |
| `kpi.observed` | Cada mes, al conciliar el costo; el 28 de septiembre, 13,05 preliminar | Motor de resultados, calidad del dato |
| `exception.detected` | Día 51 (20 de agosto): errores de 6 % contra el límite de 2 % | Fábrica de decisiones, responsable |
| `decision.approved` | Día 54 (23 de agosto): Sebastián aprueba DEC-COM-002 | Ejecución, auditoría |
| `capability.released` | Día 33 (2 de agosto): el asistente llega al primer grupo de 4 compradores | Fábrica de adopción, soporte |
| `adoption.threshold_reached` | Cuando un grupo supera el umbral de uso acordado (por ejemplo, 50 % de penetración del flujo) | Dueño del proceso, fábrica de valor |
| `benefit.validated` | 8 de octubre: Valeria valida los beneficios | Gestión de resultados, finanzas |
| `outcome.verified` | Cuando se verifica un resultado, con su periodo de observación | Dirección, fábrica de mejora |

El orden importa tanto como el nombre. Fíjate en la excepción: `exception.detected` llega a la fábrica de decisiones, que abre el objeto de decisión DEC-COM-002, y al responsable, que recibe **un** aviso; después, `decision.approved` llega a la ejecución, que abre la acción de cargar el catálogo de unidades, y a la auditoría, que deja registrado quién aprobó. Es la gestión por excepción del [capítulo 6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html) convertida en cañerías: un problema, un aviso, un responsable.

Esas cañerías tienen un centro: el **bus de eventos** (*event bus*), un servicio compartido al que cada sistema entrega los eventos que produce y del que cada interesado recoge los que le importan, sin que los sistemas se conozcan entre sí. Es como el buzón de un edificio: quien reparte deja la carta una vez y cada vecino retira la suya.

*Diagrama: **El bus de eventos.** A la izquierda, cuatro productores (el ERP conciliado, el motor de excepciones, el flujo de aprobación y el registro de beneficios) emiten un evento cada uno. Al centro, el bus entrega con orden por entidad, entrega «al menos una vez», reintenta hasta tres veces y exige que cada consumidor procese una sola vez cada identificador. Lo que falla tres veces se aparta en una cola de fallidos y se avisa a una persona. A la derecha, los consumidores y lo que hace cada uno.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html#15-diagrama-4))

> **Laboratorio interactivo: Bus de eventos**
>
> Elige un evento (empieza por `benefit.validated`) y pulsa «Disparar el evento»: mira qué componentes reaccionan, en qué orden y qué hizo cada uno. Marca después «El evento llega dos veces» con la idempotencia apagada: el beneficio se cuenta doble. Vuelve a encenderla y compara. Por último elige una falla del primer consumidor y mira cuándo se recupera y cuándo el evento termina en la cola de fallidos.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html#15-lab-2

## El contrato mínimo de un evento, la idempotencia y los reintentos

Para que un evento sirva a cualquier consumidor, todos los productores deben llenar los mismos campos. El modelo propone nueve, el **contrato mínimo de un evento**:

- `event_id`: identificador único del evento.
- `event_type`: qué pasó, con el nombre estable.
- `schema_version`: la versión de la forma del `payload`, para que cambiarla no rompa a los consumidores.
- `occurred_at`: cuándo ocurrió, no cuándo llegó.
- `producer`: quién lo emitió.
- `correlation_id`: une los eventos de un mismo caso (la excepción, su decisión y su acción comparten uno).
- `entity_id`: a qué entidad se refiere.
- `classification`: qué tan sensible es, lo que define permisos y retención.
- `payload`: los datos mínimos del hecho.

```
{
  "event_id": "evt-0928-07",
  "event_type": "kpi.observed",
  "schema_version": 1,
  "occurred_at": "2027-09-28T17:05:00Z",
  "producer": "erp-costos",
  "correlation_id": "cor-mat-0928",
  "entity_id": "KPI.PROCUREMENT.MATERIAL_UNIT_COST",
  "classification": "interno",
  "payload": { "periodo": "2027-09", "valor": 13.05, "conciliada": false }
}
```

(JSON es un formato de texto para intercambiar datos; en él el decimal va con punto, porque así lo escriben los programas.) No hay que inventarlo todo: existe una especificación pública para describir eventos de forma común, **CloudEvents**, un proyecto de la Cloud Native Computing Foundation que su sitio da por graduado desde enero de 2024 ([sitio oficial](https://cloudevents.io)), con campos equivalentes (identificador, fuente, tipo y versión de la especificación). El contrato del curso es una versión pensada para los resultados, y conviene alinearlo con un estándar como ese si la empresa ya usa uno.

*Diagrama: **El contrato mínimo de un evento.** Nueve filas, una por campo: a la izquierda el nombre, al centro el valor que tendría el evento de «indicador observado» de septiembre de 2027 y a la derecha para qué sirve. El `event_id` evita procesar dos veces; el `correlation_id` une lo que pertenece al mismo caso; la `classification` decide quién puede ver el evento y por cuánto tiempo se guarda.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html#15-diagrama-5))

Dos propiedades hacen que este sistema sea confiable aunque las redes y los programas fallen.

**Idempotencia** (*idempotency*) significa que procesar el mismo evento dos veces deja el mismo resultado que procesarlo una. Piensa en el botón del ascensor: apretarlo dos veces no hace llegar dos ascensores. Importa porque casi todos los buses entregan «**al menos una vez**»: ante la duda, repiten, y un mensaje puede llegar duplicado. Un consumidor que suma beneficios sin cuidado, ante `benefit.validated` duplicado, registra US$19.200 en lugar de US$9.600: un doble conteo causado por la cañería, no por el negocio. La receta usual es guardar los `event_id` ya procesados e ignorar los repetidos; el laboratorio la reproduce. Servicios públicos muy usados documentan el mismo patrón para sus interfaces ([ejemplo: solicitudes idempotentes de Stripe](https://docs.stripe.com/api/idempotent_requests)).

**Reintentos acotados** (*bounded retries*): si un consumidor falla, se vuelve a intentar un número fijo de veces, con una espera que crece, y no indefinidamente. El modelo usa tres intentos. Si el tercero falla, el evento se aparta en una **cola de fallidos** (*dead-letter queue*) y una persona recibe el aviso. Reintentar sin tope tapa los problemas y puede saturar al sistema que ya anda mal; el artículo [«Timeouts, retries, and backoff with jitter»](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) explica cómo lo hace Amazon Web Services (AWS).

Quedan tres controles del contrato. El **orden** solo se garantiza cuando importa (los eventos de una misma entidad, no los de todas). Los **permisos** dicen quién puede publicar y quién puede leer cada tipo de evento. Y la **retención** dice por cuánto tiempo se guarda cada uno. Un detalle de privacidad: los eventos no deben llevar información sensible que el consumidor no necesite. Para saber que un consumidor falla, hace falta además vigilarlo: las fallas del bus son una señal más de la capa de observabilidad. Sobre protección de datos personales de empleados hay un curso aparte: [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/temario.html).

## Candidatos del mercado: ejemplos, no recomendaciones

Una vez claras las capas, las entidades y los eventos, la pregunta de Ricardo Sandoval cambia de «¿qué compro?» a «¿qué pieza cubre qué capa, y cuál ya tengo?». Estas son herramientas que se encuentran con frecuencia en cada capa **a diciembre de 2026**. Son ejemplos públicos del mercado, no una selección validada ni una comparación actualizada; el modelo, como propuesta, no escoge una.

| Capa o función | Ejemplos públicos |
|---|---|
| Experiencia y lectura, en el entorno que ya existe | La suite de oficina y el BI de la empresa; por ejemplo, [Microsoft Power BI](https://learn.microsoft.com/en-us/power-bi/fundamentals/power-bi-overview) con Teams |
| Catálogo de capacidades | [Backstage](https://backstage.io), un catálogo de software, u otro catálogo simple |
| Orquestación de flujos | [Temporal](https://temporal.io), [Camunda](https://camunda.com), [n8n](https://n8n.io) |
| Orquestación de agentes | [Strands Agents](https://strandsagents.com), [LangGraph](https://www.langchain.com/langgraph) (a fondo en [«Frameworks de agentes»](https://aaramirez.github.io/frameworks-de-agentes/05-strands.html) y [su capítulo 6](https://aaramirez.github.io/frameworks-de-agentes/06-langgraph.html)) |
| Activación gradual (*feature flags*) | [OpenFeature](https://openfeature.dev), una especificación abierta, con plataformas como [Unleash](https://www.getunleash.io) |
| Observabilidad | [OpenTelemetry](https://opentelemetry.io) y [Grafana](https://grafana.com) |
| Analítica de adopción | [PostHog](https://posthog.com) u otra herramienta de analítica de producto |
| Identidad | [Keycloak](https://www.keycloak.org), [Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/whatis) |
| Puerta a los modelos | [LiteLLM](https://www.litellm.ai) como una posible puerta, junto con las de los proveedores de nube |
| Linaje de datos | [OpenLineage](https://openlineage.io), un marco abierto para recoger linaje |
| Formato de eventos | [CloudEvents](https://cloudevents.io) |

Antes de escoger cualquiera hay que revisar lo que ninguna tabla dice: la **licencia**, la **versión** y su ritmo de cambios, la **seguridad**, la **residencia de los datos** (en qué país quedan), el **soporte**, la **interoperabilidad** con lo que ya existe y el **costo de salir** si luego hay que cambiar. Cada pieza nueva, además, es un cambio más para el equipo de TI: pesa en el presupuesto de cambio que verás en el [capítulo 11](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html). Y la elección de una pieza no es un paso previo al piloto: es el resultado de lo que el piloto enseñe.

> **En la práctica.** En el piloto, Ricardo Sandoval y Tomás Quintero reutilizan lo que hay. Las vistas del tablero y de la bandeja se arman sobre el BI existente; el flujo de aprobación de órdenes de compra sigue en el ERP; las observaciones del costo llegan del ERP ya conciliado con contabilidad; el registro de resultados, que era la hoja de Camila, pasa a una base de datos pequeña con las tablas de este capítulo; y los eventos son pocos y sencillos: `outcome.created`, `kpi.observed`, `exception.detected`, `decision.approved` y `benefit.validated`. No se compra un motor de flujos ni una puerta de modelos para el piloto, porque con un asistente y un solo proceso no hacen falta. Si el escalamiento de los meses 4 a 6 suma procesos y agentes, entonces se evalúa con el cuadro de arriba. Esa es la forma de empezar por el mínimo sistema capaz de verificar valor, el principio que cierra el [capítulo 16](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html).

La idea clave: **Trazabilidad de punta a punta: de la estrategia a la decisión, la capacidad y la evidencia.**

### Pruébate

- **¿Por qué la plataforma compartida no es «un producto que hay que comprar»?**
  Respuesta: Porque son nueve capas, y muchas ya existen (el ERP, el BI, el directorio de usuarios, las fuentes de datos). Se reutiliza lo que hay, se completa lo que falta y se agregan piezas solo cuando el uso lo pide.
- **¿Qué cadena de entidades responde «de dónde sale este ahorro de US$9.600»?**
  Respuesta: El beneficio `BEN-COM-001` verifica el resultado `OUT-COM-001`; lo generó la iniciativa `INI-COM-003`, apoyada en la capacidad `CAP-COM-001`, que corrió como ejecuciones de agente; y el resultado pertenece al objetivo `OBJ-2027-MAT`.
- **¿Qué regla evita que compras y producción cuenten dos veces el ahorro de harinas?**
  Respuesta: La atribución de cada beneficio suma 100 %: uno lo cuenta (100 %) y el otro lo menciona con 0 %. La base de datos detecta una suma mayor.
- **¿Por qué no se sobrescribe la meta cuando cambia?**
  Respuesta: Porque se perdería qué se prometió y cuándo, y el avance pasado dejaría de coincidir. Cada cambio crea una versión nueva con su fecha y su motivo; la anterior sigue consultable.
- **¿Qué es la idempotencia y por qué importa con los eventos?**
  Respuesta: Procesar un evento dos veces deja el mismo efecto que procesarlo una. Importa porque el bus puede entregar copias duplicadas; sin ella, un `benefit.validated` repetido suma US$19.200 en lugar de US$9.600.
- **¿Qué pasa cuando un consumidor falla los tres intentos?**
  Respuesta: El evento se aparta en la cola de fallidos y una persona recibe el aviso. Reintentar sin límite escondería la falla.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre una cola de mensajes y un registro de eventos como el que usa Apache Kafka, y cuándo conviene cada uno?
   Pista: busca «message queue vs event log».
2. ¿Qué significa que un sistema ofrezca entrega «al menos una vez» y por qué la entrega «exactamente una vez» es tan difícil de garantizar?
   Pista: busca «at-least-once delivery exactly-once myth».
3. ¿Qué es el linaje de datos y cómo se registra de dónde viene cada cifra de un tablero?
   Pista: busca «data lineage» y «OpenLineage».
4. ¿En qué se diferencian el control de acceso por roles (RBAC, *Role-Based Access Control*) y por atributos (ABAC, *Attribute-Based Access Control*)?
   Pista: busca «RBAC vs ABAC».
5. ¿Qué es un contrato de datos (*data contract*) y quién lo firma?
   Pista: busca «data contract specification».

### Para saber más

- [CloudEvents: especificación para describir eventos](https://cloudevents.io) · estándar
- [SQLite: soporte de claves foráneas](https://www.sqlite.org/foreignkeys.html) · documentación
- [Martin Fowler: «Bitemporal History»](https://martinfowler.com/articles/bitemporal-history.html) · artículo
- [AWS: reintentos y espera con variación aleatoria](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) · artículo
- [Stripe: solicitudes idempotentes](https://docs.stripe.com/api/idempotent_requests) · documentación
- [OpenLineage: marco abierto de linaje de datos](https://openlineage.io) · proyecto
- [Plataforma agéntica empresarial: arquitectura de referencia](https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html) · curso
