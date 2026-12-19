---
titulo: "La fábrica de valor: beneficios comprobados, atribuidos y sin doble conteo"
curso: "Gestión por resultados con IA"
posicion: "Capítulo 12 de 16"
url: https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La fábrica de valor: beneficios comprobados, atribuidos y sin doble conteo

*El viernes 8 de octubre de 2027, Valeria Saavedra revisa uno por uno los beneficios que compras quiere contar del piloto. Sebastián Prieto reclama que el asistente ahorró todo: 19.200 dólares. Valeria encuentra 9.600 que sí se pueden afirmar, 224 horas que no son plata y una proyección que todavía es una promesa. Este capítulo explica los seis tipos de beneficio, las fórmulas de capacidad liberada, retorno y brecha de valor, cómo se atribuye y cómo se registra cada uno para no contarlo dos veces. Harás dos laboratorios y una práctica con Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html.

El **viernes 8 de octubre de 2027**, **Valeria Saavedra**, directora financiera (**CFO**, *Chief Financial Officer*) de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), tiene sobre la mesa tres hojas. Son los beneficios del piloto del asistente de cotizaciones que **Sebastián Prieto**, gerente de compras, quiere dejar escritos antes del comité de desempeño del martes 12. La primera dice «El asistente ahorró US$19.200». La segunda, «Los compradores ganaron 224 horas». La tercera, «Con los 20 compradores serán US$126.000 al año». Valeria no discute que el piloto fue bueno. Pregunta de cada hoja: ¿de qué tipo de beneficio hablamos, quién lo comprobó y no se está contando ya en otro lado?

Los capítulos anteriores llevaron el piloto hasta aquí: el [capítulo 11](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html) mostró la adopción (7 de 10 compradores la incorporaron, 62 % de los casos pasó bien por el asistente) y el [capítulo 4](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html) dejó dicho que Camila Rojas **verifica el resultado** y Valeria **valida los beneficios**. Estos son dos actos distintos: el costo de material puede bajar, y se verifica, sin que se sepa todavía cuánto de esa baja es mérito del asistente. Todos los datos son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar, y la historia es ficción. Los nombres de las fábricas, como la de valor, son convenciones de un modelo propuesto, no normas universales.

## Seis tipos de beneficio, y por qué no se suman: el auto nuevo

Un hogar cambia el auto viejo por uno que consume menos. Al cabo de un año, la familia cuenta seis cosas distintas. La factura de gasolina bajó: es dinero que ya no sale de la cuenta. El taller dejó de cobrarles una reparación grande que habrían pagado con el auto viejo: el gasto no bajó, **no ocurrió**, y solo se sabe que se evitó porque se compara con un futuro que no pasó. El padre llega a casa media hora antes cada día: tiempo libre, que vale algo pero que no se deposita en ninguna cuenta mientras nadie lo use. La madre, con ese auto, aceptó un trabajo más lejano y gana más: ingreso nuevo, que viene con costos nuevos. Pagaron el auto al contado y tienen menos efectivo: eso es caja, no gasto. Y el auto nuevo tiene frenos mejores: un riesgo menor, que se nota recién cuando no hay accidente.

Una empresa que adopta **IA** (inteligencia artificial, *AI*) reporta cosas de esas seis clases, mezcladas en la misma frase, y si no las separa suma peras con tiempo. La **fábrica de valor** (*Value Factory*) del modelo es la que se ocupa de eso: su propósito es demostrar los beneficios, su resultado exigido es un beneficio verificado y su señal de aceptación es que **lo valida quien responde por él** (en finanzas, Valeria). El tema tiene un antecedente público serio, la **gestión de beneficios** (*benefits realization management*), que se popularizó en el Reino Unido desde 1995 y entró en las guías de programas del gobierno británico (*Managing Successful Programmes*, **MSP**) ([resumen](https://en.wikipedia.org/wiki/Benefits_realisation_management), [guía MSP](https://www.axelos.com/certifications/propath/managing-successful-programmes-msp)). Lo que este curso agrega es ponerla al servicio de un resultado con un contrato.

El modelo clasifica los beneficios en **seis tipos** y para cada uno pide una evidencia y recomienda una precaución:

| Tipo | Qué es | Evidencia que pide | Precaución |
|---|---|---|---|
| **Ahorro contable** (*hard savings*) | gasto que bajó y se ve en la contabilidad | la cuenta de gasto muestra una baja comprobada | descontar lo que se explica por el volumen o por factores externos |
| **Costo evitado** (*cost avoidance*) | gasto que se habría producido y no ocurrió | un escenario alternativo creíble de lo que habría pasado | no tratarlo como dinero que dejó de salir |
| **Capacidad liberada** (*freed capacity*) | horas disponibles para otros usos | tiempos medidos antes y después de la mejora | horas libres no son puestos eliminados |
| **Ingreso incremental** | ventas atribuibles a la mejora | ventas, y el margen que dejan, que se puedan asignar a la mejora | una venta todavía no es ganancia |
| **Capital de trabajo** | inventario o cuentas por cobrar y pagar que bajan | saldos antes y después | libera caja, pero no mueve el **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*: la ganancia operativa antes de intereses, impuestos, depreciación y amortización) |
| **Riesgo y calidad** | menos errores, incidentes o pérdidas | cuánta exposición había y con qué frecuencia ocurría | confirmar la exposición y no contarla dos veces |

En Alimentos Ejemplo, el piloto produjo tres cosas de tres tipos. Compras adjudicó con el asistente US$480.000 en las categorías del piloto y su precio comparable mejoró contra el grupo de comparación: **ahorro contable** (`BEN-COM-001`). Siete compradores liberaron 224 horas: **capacidad liberada** (`BEN-COM-002`). Los errores de comparación bajaron de 6 % a 1,0 %: **riesgo y calidad**, que se informa pero no se convierte en dólares sin evidencia de exposición. Y hay una proyección anual que todavía no es de ningún tipo realizado: es un compromiso (`BEN-COM-003`).

*Diagrama: **Los seis tipos de beneficio y qué se puede contar.** Seis tarjetas en dos filas, cada una con el tipo, la evidencia que pide y su ejemplo en compras. Ahorro contable (el gasto bajó: US$9.600 atribuibles), costo evitado (no ocurrió: solo con contrafactual), capacidad liberada (224 horas: no es nómina), ingreso incremental (ventas, no beneficio), capital de trabajo (caja, no EBITDA) y riesgo y calidad (errores de 6 % a 1,0 %). Una franja marca en verde el único tipo que hoy se contabiliza como ahorro realizado (el primero) y en gris los demás: se informan por separado.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html#12-diagrama-1))

> **Laboratorio interactivo: Clasificador de beneficios**
>
> Lleva cada beneficio anunciado por compras a su tipo y mira cuál se puede contar como ahorro y cuál no. Hay ocho frases, la mayoría con los números del piloto. Elige el tipo de cada una y lee la explicación; abajo verás cuánto se cuenta hoy como ahorro contable realizado, contra lo que decían las frases.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html#12-lab-1

Cada tipo habla de un bolsillo distinto. Por eso **no se suman entre sí**: 9.600 dólares de ahorro más 224 horas más una proyección de 126.000 dólares no dan «US$135.600 de beneficio». Dan tres líneas del registro, con tres grados de certeza, y la gerencia las lee por separado.

## Horas ahorradas no son nómina reducida

El tipo más malentendido es la capacidad liberada. Un comprador que antes tardaba 1,5 horas por solicitud y ahora tarda 0,7 ganó 0,8 horas. Si hace unas 5 solicitudes por semana con el asistente, son 4 horas semanales. Con **7 compradores** que lo incorporaron al flujo y **8 semanas** de uso, el piloto liberó:

7 compradores × 4 horas por semana × 8 semanas = **224 horas**.

A US$25 por hora, el **valor equivalente** de esas horas es de **US$5.600**. «Equivalente» es la palabra importante: es lo que costaría comprar esas horas, no lo que la empresa dejó de gastar. Nadie en compras dejó de cobrar: todos los compradores siguen en la nómina, con el mismo sueldo. Las horas liberadas no bajan ni una línea del estado de resultados.

Eso no las vuelve inútiles. Una hora liberada tiene tres destinos posibles, y el beneficio depende de cuál:

1. **Se vuelve ahorro contable**, porque la empresa deja de pagar algo: horas extra que ya no se pagan, una vacante que no se cubre, un contrato externo que no se renueva. Aquí sí baja el gasto, y se registra como ahorro con su propia evidencia.
2. **Se redirige a trabajo de más valor.** Es el caso de compras: las horas van a calificar proveedores alternativos de harinas (de 2 a 5 proveedores calificados). Su beneficio es otro (menos riesgo de quiebre, más poder de negociación) y se mide con otra evidencia, no con las horas.
3. **Se diluye.** La tarea se estira, las reuniones crecen, nadie sabe en qué se fueron. Es el destino por defecto si nadie decide el uso.

*Diagrama: **De las horas liberadas a lo que se puede contar.** A la izquierda, 224 horas (7 compradores × 4 horas por semana × 8 semanas). Una flecha las multiplica por US$25 la hora y da un valor equivalente de US$5.600, marcado «no es ahorro». De ahí salen tres caminos: se vuelve ahorro contable (horas extra eliminadas, una vacante sin cubrir), se redirige a trabajo de más valor (calificar proveedores alternativos de harinas, de 2 a 5, el camino real del piloto) o se diluye. Solo el primer camino llega al estado de resultados.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html#12-diagrama-2))

La conclusión práctica es decidir **antes** a dónde van las horas, y registrarlo. Un estudio público de 5.179 agentes de atención al cliente muestra cómo se mide bien (ver el caso real al final): problemas resueltos por hora, con una introducción escalonada que permitió comparar, y no «horas que cree ahorrar cada persona». Y el efecto no fue parejo: para quién se libera la capacidad cambia el beneficio ([Brynjolfsson, Li y Raymond, *Generative AI at Work*, NBER, 2023](https://www.nber.org/papers/w31161)).

> **Laboratorio interactivo: Capacidad liberada contra ahorro real**
>
> Mueve los empleados elegibles, la adopción y las horas ahorradas y compara el valor equivalente con el ahorro real. Arranca con el ejemplo grande (200 empleados elegibles, 40 % de adopción, 5 horas por semana, 46 semanas efectivas y US$40 la hora), que da 18.400 horas y US$736.000 de valor equivalente, o con el piloto de compras (224 horas, US$5.600). Después mueve el deslizador de «horas que terminan en menos gasto» y mira cuándo el valor equivalente empieza a parecerse a un ahorro.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html#12-lab-2

El ejemplo grande del laboratorio no es de Alimentos Ejemplo: sirve para ver el tamaño del malentendido. Una capacidad de toda la empresa con **200 empleados elegibles × 40 % de adopción × 5 horas por semana × 46 semanas efectivas = 18.400 horas**; a US$40 la hora, **US$736.000** de valor equivalente. Suena a mucho y puede ser verdad, pero **no es EBITDA**: es lo que costarían esas horas si hubiera que comprarlas. Se usan 46 semanas porque un año tiene 52, pero se descuentan vacaciones, feriados y semanas en las que la capacidad no aplica; con 52 el resultado subiría 13 % (20.800 horas, US$832.000) y estaría contando semanas en que nadie trabaja.

## Las fórmulas: capacidad liberada, valor equivalente, beneficio neto atribuible, retorno y brecha de valor

Primero con palabras, después con símbolos. Todas son **orientativas**: cada empresa ajusta sus definiciones, pero debe escribirlas.

**1. Capacidad liberada.** Las horas que quedan libres en un periodo: empleados elegibles × adopción efectiva × horas netas ahorradas por semana × semanas efectivas. «Netas» quiere decir lo ahorrado menos lo que cuesta revisar y corregir el trabajo de la IA; y «adopción efectiva» es la penetración del capítulo 11, no los accesos. Piloto: 7 × 100 % × 4 × 8 = 224 horas.

**2. Valor equivalente de la capacidad.** Las horas liberadas por el costo horario pertinente (lo que cuesta una hora de esas personas, con sus cargas). Piloto: 224 × 25 = US$5.600. Se informa siempre con la frase «no es ahorro».

**3. Beneficio neto atribuible.** Los beneficios atribuibles y compatibles (del mismo tipo, en dólares y verificados) menos los costos incrementales del periodo. En el piloto, los costos incrementales fueron **US$24.000**: uso del modelo y licencias 4.000, integración con el **ERP** (*Enterprise Resource Planning*, el sistema de gestión de la empresa) 14.000, capacitación y acompañamiento 6.000. El beneficio atribuible fue **US$9.600** (la sección 4 explica de dónde sale). Resultado: 9.600 − 24.000 = **−US$14.400**.

**4. Retorno de la inversión** (*ROI*, *Return on Investment*). La ganancia neta como fracción de lo invertido: (beneficios monetizados atribuibles − costos incrementales) ÷ costos incrementales, cuando los costos son positivos y los periodos son comparables ([definición general](https://en.wikipedia.org/wiki/Return_on_investment)). Piloto: (9.600 − 24.000) ÷ 24.000 = **−60 %**.

**5. Brecha de valor** (*value gap*). El beneficio comprometido y ajustado, menos el realizado y verificable. Lo pendiente de evidencia se clasifica aparte, no se descuenta de la brecha ni se cuenta como realizado.

Una cuenta aparte: la **proyección anual con los 20 compradores**. En las categorías del piloto, la empresa compra unos US$9 millones al año. Si el asistente participa en el 70 % de ese volumen y su efecto sigue siendo 2,0 puntos porcentuales: 9.000.000 × 70 % × 2,0 % = **US$126.000 al año**, contra un costo recurrente de **US$30.000 al año**. Es una **estimación**, no un beneficio realizado; va al registro como beneficio **comprometido** (`BEN-COM-003`) y la brecha de valor se medirá contra él. Es sensible: con la penetración medida en septiembre (62 %), sería US$111.600; con 62 % y un efecto de 1,0 punto, US$55.800. Quien lee «126.000» debe leer también esos supuestos.

El piloto **no se paga en 90 días**, y se dice así: el retorno del periodo es −60 %. No es una mala noticia ni una buena: es una medida honesta de algo que tuvo costos iniciales (integración y capacitación, 20.000 de los 24.000) y beneficios todavía parciales. Lo comprobado es el **efecto por compra** (2,0 puntos porcentuales); lo que va a pasar en un año con 20 compradores es una proyección, y la decisión del martes 12 se toma sabiendo cuál es cuál.

## Línea base, grupos comparables, estacionalidad y cambios concurrentes

Para decir cuánto ahorró el asistente hay que saber **cuánto habría gastado la empresa sin él**. Eso no se observa: se estima. Hay cuatro maneras de estimarlo, de la más débil a la más fuerte:

- **Antes y después**, contra la **línea base** (*baseline*): se compara el periodo del piloto con el anterior. Es lo más fácil y lo más engañoso, porque todo lo demás también cambió.
- **Contra una referencia**: el precio de cada compra contra su precio de referencia (histórico o de lista), lo que sirve para ordenar compras distintas.
- **Contra un grupo de comparación** (*comparison group*): un grupo parecido que no recibió el cambio, en las mismas fechas y categorías.
- **Con un experimento** en el que la asignación se sortea. Es lo más fuerte y no siempre se puede; el curso [«Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html) lo enseña a fondo.

En el piloto se usaron la segunda y la tercera juntas. Las compras adjudicadas con el asistente en el periodo del piloto (días 33 a 90) sumaron **US$480.000** en las categorías de empaque e insumos secos. Su precio comparable, contra la referencia, fue **4,0 % menor**. Pero los compradores que **no** tenían el asistente, comprando las mismas categorías en las mismas fechas, también lograron **2,0 % menos**: el mercado de empaque e insumos secos estaba bajando y cualquier comprador se beneficiaba. La parte del descuento que habría ocurrido igual no es mérito del asistente. Lo atribuible es la diferencia:

4,0 % − 2,0 % = **2,0 puntos porcentuales** × 480.000 = **US$9.600**.

Sebastián, que prefiere la cuenta simple, reclama el 4,0 % completo: 480.000 × 4,0 % = **US$19.200**. La mitad de su cifra la habría conseguido igual cualquier comprador. La idea de comparar el cambio de un grupo tratado con el de uno no tratado se conoce en la literatura como **diferencias en diferencias** (*difference in differences*) ([explicación](https://en.wikipedia.org/wiki/Difference_in_differences)); aquí es una versión sencilla.

*Diagrama: **Atribuir es restar lo que habría pasado igual.** Dos barras de precio comparable contra la referencia: el grupo piloto (compras con el asistente) con −4,0 % y el grupo de comparación (compradores sin el asistente, mismas categorías y fechas) con −2,0 %. Un recuadro marca la diferencia, 2,0 puntos porcentuales, y la traduce en dólares sobre US$480.000: US$9.600 atribuibles contra los US$19.200 que reclamaba compras. Una nota dice «Confianza media, método cuasiexperimental».* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html#12-diagrama-3))

Cuatro amenazas a la comparación, que Valeria revisa antes de aceptar la cifra:

- **Estacionalidad.** Si el piloto coincide con una temporada en que los precios suben o bajan, el efecto se confunde con ella. Por eso el grupo de comparación debe ser de **las mismas fechas**.
- **Cambios concurrentes.** Durante el piloto se hicieron otras cosas: los contratos de harinas, un nuevo procedimiento de cobertura cambiaria, la variación del tipo de cambio. Hay que registrarlos y verificar que no afecten a un grupo más que a otro.
- **Mezcla.** Si el grupo piloto compra otros productos que el de comparación, los precios no son comparables. El precio comparable «contra la referencia» busca neutralizarlo. El análisis de precio, volumen y mezcla está a fondo en [«Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/11-precio-volumen-mezcla-y-varianza.html).
- **Elección propia.** Los compradores no fueron asignados al azar: quizá usaron el asistente justo los más ordenados, o en las compras más fáciles. Por eso la confianza es **media** y no alta: es un método cuasiexperimental, no un experimento.

## Cuando no se puede atribuir: declarar asociación y sus límites

A veces no hay grupo de comparación ni experimento posible. Entonces se hace lo más honesto: no se atribuye, se **declara una asociación** y se dicen sus límites. Es una frase de tres partes: qué se observó, por qué no se puede atribuir y qué se hace con ello.

El caso típico en Alimentos Ejemplo: **el costo de material bajó de 13,50 a 13,05 dólares por caja** entre 2026 y septiembre de 2027 (13,05 es una lectura **preliminar** al 8 de octubre: la contabilidad cierra el miércoles 13). Se observa, y el contrato lo verificará con ese cierre. Pero no hay un grupo de empresas parecidas sin piloto, no hay experimento y en la misma ventana ocurrieron otras cuatro cosas además del asistente. Lo que se puede decir con honestidad es: «el costo bajó 0,45 por caja mientras se ejecutaba el piloto; no se puede atribuir al asistente porque coincidieron contratos de harinas, el tipo de cambio, un cambio de mezcla y una baja de precios de mercado». Eso es una **asociación**. Se registra como tal, con confianza baja, y **no se suma** al total de beneficios del asistente.

En el registro, la confianza tiene tres niveles que conviene escribir:

- **Alta:** experimento controlado o grupo comparable con pocas amenazas.
- **Media:** método cuasiexperimental con amenazas conocidas y anotadas (el caso de `BEN-COM-001`).
- **Baja:** asociación, proyección o estimación (el caso de `BEN-COM-003`).

La diferencia entre correlación y causalidad, y la paradoja de Simpson, que a veces invierte una conclusión al mezclar grupos, tienen su capítulo en [«Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html); el árbol de indicadores y la atribución entre iniciativas, en [«Árboles de valor»](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html).

## El registro de beneficios: tipo, periodo, método, confianza, dueño, verificador y regla contra duplicados

Un beneficio que no está en un registro no existe, y uno que está en dos registros se cuenta dos veces. El **registro de beneficios** (*benefits register*) es la tabla donde cada beneficio tiene los mismos campos:

- **ID** y el **resultado** al que sirve (aquí, OUT-COM-001).
- **Tipo** (de los seis) y **periodo** que cubre.
- **Fuente** de los datos (el ERP conciliado con contabilidad) y **método** de atribución.
- **Confianza** (alta, media o baja) y **estado** (comprometido, pendiente de evidencia, validado o rechazado).
- **Dueño** (quien responde por el beneficio) y **verificador** (quien lo valida).
- **Costos asociados** y **regla contra duplicados**.

El registro del piloto, en la forma de un archivo **YAML** (*YAML Ain't Markup Language*, un formato de texto para listas de datos):

```
- id: BEN-COM-001
  resultado: OUT-COM-001
  tipo: ahorro contable
  periodo: "días 33 a 90 del piloto"
  valor_usd: 9600
  metodo: grupo de comparación (2,0 pp sobre 480.000)
  confianza: media
  estado: validado
  dueño: Sebastián Prieto
  verificador: Valeria Saavedra
- id: BEN-COM-002
  resultado: OUT-COM-001
  tipo: capacidad liberada
  periodo: "días 33 a 90 del piloto"
  valor_horas: 224
  valor_equivalente_usd: 5600   # no es ahorro
  confianza: media
  estado: validado
  destino_de_las_horas: calificar proveedores alternativos de harinas
- id: BEN-COM-003
  resultado: OUT-COM-001
  tipo: ahorro contable
  periodo: "12 meses con los 20 compradores"
  valor_usd: 126000
  confianza: baja
  estado: comprometido      # estimación, no realizado
  costo_recurrente_usd: 30000
```

*Diagrama: **El registro de beneficios del piloto.** Tres tarjetas con sus campos. BEN-COM-001: ahorro contable de US$9.600, confianza media, validado por Valeria Saavedra. BEN-COM-002: capacidad liberada de 224 horas (US$5.600 equivalentes, que no son ahorro), validado, con las horas destinadas a calificar proveedores de harinas. BEN-COM-003: proyección de US$126.000 al año contra US$30.000 de costo recurrente, confianza baja, estado comprometido. Una columna lateral muestra la regla contra duplicados: el ahorro de harinas queda en el registro de la iniciativa de harinas.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html#12-diagrama-4))

La **regla contra duplicados** (*double counting*, **doble conteo**) es la más importante del registro: un mismo ahorro tiene **un solo dueño y un solo tipo**. El ahorro de los contratos de harinas, 1,35 M al año, es de la iniciativa de harinas: Sebastián no puede sumarlo al asistente, aunque haya ocurrido en su área y durante el piloto. En «Árboles de valor» se ve el mismo problema desde el otro lado: el ahorro de harinas lo reclaman compras y producción, y el motor del árbol lo deja en un solo lugar ([capítulo 21](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html)). El registro también dispara eventos: cuando Valeria valida un beneficio, se emite `benefit.validated`; cuando Camila verifica el resultado, `outcome.verified`. Los eventos son tema del [capítulo 15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html).

### Práctica (en la terminal): Calcula los beneficios del piloto y prueba la regla contra duplicados

Vas a reproducir las cuentas de este capítulo (ahorro atribuible, retorno, capacidad liberada, proyección y brecha de valor) y a probar un registro de beneficios que rechaza lo que está incompleto o duplicado. El script usa solo la biblioteca estándar de Python 3: no hace falta instalar nada. Guarda esto como `beneficios.py`:

```
# Beneficios del piloto de compras: fórmulas y registro con regla contra duplicados

def usd(x):
    """Dólares con punto de miles: usd(-14400) -> -US$14.400"""
    return ("-" if x < 0 else "") + "US$" + f"{abs(x):,.0f}".replace(",", ".")

COMPRAS = 480_000          # compras adjudicadas con el asistente, días 33 a 90, en US$
PRECIO_PILOTO = 0.040      # precio comparable contra la referencia, grupo piloto
PRECIO_COMPARACION = 0.020 # lo mismo para compradores sin el asistente (mismas categorías y fechas)
COSTO_PILOTO = 24_000      # costos incrementales del piloto en US$

reclamado = COMPRAS * PRECIO_PILOTO
atribuible = COMPRAS * (PRECIO_PILOTO - PRECIO_COMPARACION)
neto = atribuible - COSTO_PILOTO
retorno = neto / COSTO_PILOTO
print(f"Ahorro que reclama el dueño del proceso (4,0 %): {usd(reclamado)}")
print(f"Ahorro atribuible (2,0 pp contra el grupo de comparación): {usd(atribuible)}")
print(f"Beneficio neto atribuible del periodo: {usd(neto)}")
print(f"Retorno (ROI) del periodo: {retorno:.0%}")

# Capacidad liberada y valor equivalente
compradores, horas_semana, semanas, costo_hora = 7, 4, 8, 25
horas = compradores * horas_semana * semanas
print(f"\nCapacidad liberada: {horas} horas; valor equivalente: {usd(horas * costo_hora)} (no es ahorro)")

# Proyección anual con los 20 compradores: estimación, no beneficio realizado
categorias, penetracion, efecto, recurrente = 9_000_000, 0.70, 0.02, 30_000
proyeccion = categorias * penetracion * efecto
print(f"\nProyección anual: {usd(proyeccion)}; costo recurrente: {usd(recurrente)}; neto proyectado: {usd(proyeccion - recurrente)}")

# Registro de beneficios
REGISTRO = [
    {"id": "BEN-COM-001", "tipo": "ahorro contable", "valor": atribuible, "estado": "validado",
     "metodo": "grupo de comparación", "confianza": "media", "dueno": "Sebastián Prieto",
     "verificador": "Valeria Saavedra", "fuente": "compras-piloto"},
    {"id": "BEN-COM-002", "tipo": "capacidad liberada", "valor": horas, "estado": "validado",
     "metodo": "registro de tiempos", "confianza": "media", "dueno": "Sebastián Prieto",
     "verificador": "Valeria Saavedra", "fuente": "tiempos-comparacion"},
    {"id": "BEN-COM-003", "tipo": "ahorro contable", "valor": proyeccion, "estado": "comprometido",
     "metodo": "proyección", "confianza": "baja", "dueno": "Sebastián Prieto",
     "verificador": "Valeria Saavedra", "fuente": "compras-piloto"},
]
OBLIGATORIOS = ["id", "tipo", "valor", "estado", "metodo", "confianza", "dueno", "verificador", "fuente"]

# Ahorros que ya tienen dueño en el registro de otra iniciativa
OTROS_REGISTROS = {"contratos-harinas": "la iniciativa de harinas"}

def registrar(beneficio):
    faltan = [c for c in OBLIGATORIOS if not beneficio.get(c)]
    if faltan:
        return f"{beneficio.get('id', '?')}: rechazado, faltan {', '.join(faltan)}"
    if beneficio["fuente"] in OTROS_REGISTROS:
        return f"{beneficio['id']}: rechazado, el ahorro ya es de {OTROS_REGISTROS[beneficio['fuente']]}"
    for b in REGISTRO:
        if b["fuente"] == beneficio["fuente"] and b["tipo"] == beneficio["tipo"] and b["estado"] == "validado":
            return f"{beneficio['id']}: rechazado, duplica a {b['id']} (misma fuente y mismo tipo)"
    REGISTRO.append(beneficio)
    return f"{beneficio['id']}: registrado"

print("\nIntentos de prueba (ids BEN-PRUEBA-n, no son beneficios reales)")
print(registrar({"id": "BEN-PRUEBA-1", "tipo": "ahorro contable", "valor": reclamado, "estado": "validado",
                 "metodo": "diferencia simple", "confianza": "media", "dueno": "Sebastián Prieto",
                 "verificador": "Valeria Saavedra", "fuente": "compras-piloto"}))
print(registrar({"id": "BEN-PRUEBA-2", "tipo": "ahorro contable", "valor": 1_350_000, "estado": "validado",
                 "metodo": "comparación con el contrato anterior", "confianza": "alta", "dueno": "Sebastián Prieto",
                 "verificador": "Valeria Saavedra", "fuente": "contratos-harinas"}))
print(registrar({"id": "BEN-PRUEBA-3", "tipo": "ahorro contable", "valor": 5_000, "estado": "validado",
                 "metodo": "", "confianza": "media", "dueno": "Sebastián Prieto",
                 "verificador": "", "fuente": "empaque-liviano"}))

verificado = 0
brecha = proyeccion / 4 - verificado
print(f"\nSi se amplía: compromiso de un trimestre {usd(proyeccion / 4)}, verificado {usd(verificado)}, brecha {usd(brecha)} (pendiente de evidencia)")
```

```
# Windows
python beneficios.py

# macOS y Linux
python3 beneficios.py
```

1. Compara las cuatro primeras líneas con el capítulo: US$19.200 (lo que reclama compras), US$9.600 (el atribuible), −US$14.400 de beneficio neto y −60 % de retorno.
2. Cambia `PRECIO_COMPARACION` de `0.020` a `0.035` y vuelve a ejecutar. Después a `0.010`.
3. Cambia `penetracion` de `0.70` a `0.62` en la proyección y mira el neto proyectado.

**Qué observar:** el ahorro atribuible depende por completo del grupo de comparación: con 3,5 % en el grupo de comparación, el asistente explica solo 0,5 puntos (US$2.400); con 1,0 %, explica 3,0 puntos (US$14.400), que todavía no cubren los US$24.000 de costo. Las mismas compras, la misma cifra bruta de 4,0 %, tres respuestas distintas. Los tres intentos usan ids de prueba (`BEN-PRUEBA-1` a `-3`): no existen en el registro real, donde el ahorro de harinas es `BEN-HAR-001`, de su iniciativa. Fíjate también en que las horas (224) y los dólares (US$5.600) salen en una línea aparte, que la proyección y el beneficio realizado no se suman y que las tres cuentas de registro se rechazan por razones distintas: duplicado, ahorro de otra iniciativa y campos faltantes.

## Valeria valida: la diferencia de 13,50 a 13,05 no es automáticamente ahorro del asistente

Queda la tercera hoja, la que más tienta: el costo de material por caja pasó de 13,50 a **13,05** (−0,45 por caja, −3,3 %), una cifra **preliminar** hasta el cierre contable del miércoles 13 de octubre. Sebastián, dueño del resultado y también dueño del proceso, tiende a contarlo como suyo, y el asistente nació en su gerencia. Valeria arma el **puente del costo** (*cost bridge*): una descomposición de la diferencia entre dos cifras en las causas que la explican, que suma exactamente la diferencia.

| Causa | Efecto en el costo por caja (USD) | Qué es | ¿Es beneficio del asistente? |
|---|---|---|---|
| Contratos de harinas firmados en junio, antes del piloto | −0,20 | ahorro de la iniciativa de harinas | No: es de esa iniciativa |
| Mezcla de productos | −0,08 | cambió qué se vende, no qué cuesta cada cosa | No: no es una mejora de gestión |
| Tipo de cambio | −0,05 | la parte del material que se paga en pesos vale menos en dólares | No: es un efecto externo y reversible |
| Baja de precios de mercado (empaque e insumos secos) | −0,09 | el mercado bajó para todos | No: es externo |
| **Asistente de cotizaciones** | **−0,03** | efecto por compra del piloto | **Sí, atribuible** |
| **Total** | **−0,45** | de 13,50 a 13,05 (preliminar) |  |

*Diagrama: **El puente del costo de material: de 13,50 a 13,05 dólares por caja (13,05 preliminar).** Un gráfico de cascada con siete columnas: costo de 2026 (13,50), contratos de harinas (−0,20), mezcla de productos (−0,08), tipo de cambio (−0,05), baja de precios de mercado (−0,09), asistente (−0,03) y costo de septiembre de 2027 (13,05, preliminar hasta el cierre del 13 de octubre). La barra del asistente va destacada y es una fracción pequeña del total: 0,03 de 0,45, el 6,7 % de la baja.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html#12-diagrama-5))

Dos lecturas, las dos importantes:

- **El resultado avanzó, y eso se verificará.** El costo de material bajó 3,3 % según la lectura preliminar del 8 de octubre. Camila emitirá `outcome.verified` contra la contabilidad cuando esta cierre, el miércoles 13 de octubre; antes de esa fecha el evento no puede ocurrir y queda **pendiente**. Es una buena noticia para el contrato OUT-COM-001, aunque el pronóstico a diciembre (12,70) siga por encima de la meta de 12,15.
- **El asistente explica 0,03 de los 0,45, un 6,7 %.** La cifra encaja con la del piloto: 0,03 dólares por caja sobre unas 167.000 cajas al mes (2 millones al año) son unos US$5.000 mensuales, del mismo orden que los US$9.600 en poco menos de dos meses que midió el grupo de comparación. Son dos métodos distintos (el puente y la comparación por compra) que dan el mismo orden de magnitud, y eso da confianza.

El valor de Valeria en esta mesa no es decir «no»: es **ordenar**. Su validación se apoya en el efecto por compra (2,0 puntos porcentuales contra el grupo de comparación), que no depende del cierre contable; el 13,05 sigue preliminar y no entra en lo que valida. De las tres hojas, valida la primera por 9.600 (no 19.200), valida la segunda como capacidad liberada y le agrega a la tarjeta la frase «no es ahorro», y deja la tercera como beneficio comprometido de confianza baja. Si se amplía el asistente, el compromiso trimestral con los 20 compradores es **US$31.500** (126.000 ÷ 4); mientras no haya evidencia, el verificado es cero y la **brecha de valor** es de 31.500, clasificada como «pendiente de evidencia». Esa cifra incómoda es la que el comité ve cada trimestre. El martes 12, Ricardo Benavides decide con ella sobre la mesa: ampliar con condiciones, y revisar a fines de trimestre.

El **brief de 30 segundos** del [capítulo 8](https://aaramirez.github.io/gestion-por-resultados/08-informacion-en-capas.html) lo dice en una línea: «el asistente explica 2,0 pp en las compras donde se usó (US$9.600 en el piloto); la validación de Finanzas llega el 8 de octubre». Si el brief cita el costo, lo rotula «13,05 (preliminar hasta el cierre del 13 de octubre)». Una frase breve, y detrás los cuatro cuadros de este capítulo.

> **Un caso real.** Un estudio público siguió a 5.179 agentes de atención al cliente que recibieron, de forma escalonada, un asistente conversacional basado en IA. En lugar de preguntarles cuánto tiempo creían ahorrar, los investigadores midieron los problemas resueltos por hora, con grupos que aún no tenían la herramienta como comparación. El promedio subió 14 %: 34 % entre quienes tenían menos experiencia y casi nada entre los más expertos. La lección para una empresa es doble. Primero, hay beneficios medibles y se miden con una comparación, no con una encuesta de percepción. Segundo, el beneficio no es uniforme: el mismo asistente rinde distinto según quién lo use, y por eso el registro anota **para quién** y **en qué proceso** se obtuvo el beneficio. Fuente: [NBER, *Generative AI at Work*](https://www.nber.org/papers/w31161).

> **En la práctica.** En Alimentos Ejemplo, el registro de beneficios es una hoja que Valeria controla, con un menú de tipos y de estados; el puente del costo lo arma Tomás Quintero en la herramienta de inteligencia de negocios (**BI**, *Business Intelligence*) como un gráfico de cascada sobre los mismos datos del tablero de resultados, y la conciliación del ahorro de las compras usa el ERP y el cierre contable (9 días hábiles). Cuando haya más beneficios, el registro puede vivir en una base de datos con los eventos `benefit.validated` y `outcome.verified` como los dispara la plataforma ([capítulo 15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html)). Lo que ninguna herramienta reemplaza es la persona que firma que el beneficio es real. Para la parte de proyecciones con su intervalo, ver [«Tableros de indicadores»](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html).

La idea clave: **Un beneficio se cuenta cuando está verificado, atribuido y validado por quien responde por él.**

### Pruébate

- **Nombra los seis tipos de beneficio y di cuál de ellos se contabiliza como ahorro realizado hoy en el piloto.**
  Respuesta: Ahorro contable, costo evitado, capacidad liberada, ingreso incremental, capital de trabajo y riesgo y calidad. Hoy solo el ahorro contable (`BEN-COM-001`, US$9.600) se cuenta como ahorro realizado.
- **El asistente liberó 224 horas. ¿Cuánto valen y por qué no son ahorro?**
  Respuesta: A US$25 la hora, US$5.600 de valor equivalente. No son ahorro porque nadie dejó de cobrar: la empresa sigue pagando las mismas horas, que van a calificar proveedores de harinas.
- **¿Cómo se pasa de 4,0 % de descuento a 2,0 puntos atribuibles?**
  Respuesta: Restando lo que habría pasado igual: los compradores sin el asistente, en las mismas categorías y fechas, lograron 2,0 %. Los 2,0 puntos restantes sobre US$480.000 son US$9.600.
- **¿Por qué el retorno del piloto es −60 %?**
  Respuesta: Porque el beneficio neto atribuible es 9.600 − 24.000 = −14.400, y −14.400 ÷ 24.000 = −60 %. Los costos de integración y capacitación (20.000 de 24.000) son iniciales y el beneficio anual todavía es una proyección.
- **Del descenso de 0,45 dólares por caja, ¿cuánto explica el asistente?**
  Respuesta: 0,03 (el 6,7 %). El resto son los contratos de harinas (−0,20), la mezcla de productos (−0,08), el tipo de cambio (−0,05) y la baja de precios de mercado (−0,09).
- **¿Qué es la regla contra duplicados y qué hace con el ahorro de los contratos de harinas?**
  Respuesta: Un mismo ahorro tiene un solo dueño y un solo tipo. El ahorro de harinas queda en el registro de la iniciativa de harinas y no se suma al del asistente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el valor presente neto (*net present value*) y por qué se descuentan los flujos de varios años antes de sumarlos?
   Pista: busca «net present value».
2. ¿Qué es un intervalo de confianza y cómo se comunica la incertidumbre de una cifra como los US$9.600 sin dar una falsa precisión?
   Pista: busca «confidence interval explained».
3. ¿Qué es el supuesto de tendencias paralelas (*parallel trends*) y por qué el método de diferencias en diferencias lo necesita?
   Pista: busca «parallel trends assumption difference in differences».
4. ¿Qué son los costos hundidos y por qué no deberían decidir si se amplía un piloto?
   Pista: busca «sunk cost fallacy».
5. ¿Qué es el periodo de recuperación (*payback period*) de una inversión y en qué se diferencia del retorno?
   Pista: busca «payback period».
6. ¿Qué es el costo total de propiedad (*total cost of ownership*) de una herramienta de software y qué costos recurrentes se olvidan al calcularlo?
   Pista: busca «total cost of ownership software».

### Para saber más

- [Brynjolfsson, Li y Raymond: Generative AI at Work (NBER, 2023)](https://www.nber.org/papers/w31161) · estudio
- [Gestión de beneficios (benefits realisation management)](https://en.wikipedia.org/wiki/Benefits_realisation_management) · lectura
- [Managing Successful Programmes (MSP)](https://www.axelos.com/certifications/propath/managing-successful-programmes-msp) · guía
- [Diferencias en diferencias](https://en.wikipedia.org/wiki/Difference_in_differences) · lectura
- [Retorno de la inversión](https://en.wikipedia.org/wiki/Return_on_investment) · lectura
- [Árboles de valor: oportunidades e iniciativas](https://aaramirez.github.io/arboles-de-valor/21-oportunidades-e-iniciativas.html) · curso
- [Analítica de negocio: experimentos A/B](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html) · curso
- [IA en la empresa: medir](https://aaramirez.github.io/adopcion-de-ia/12-medir.html) · curso
