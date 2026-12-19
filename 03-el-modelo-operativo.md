---
titulo: "El modelo operativo: la gestión de resultados, seis fábricas y una plataforma"
curso: "Gestión por resultados con IA"
posicion: "Capítulo 03 de 16"
url: https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El modelo operativo: la gestión de resultados, seis fábricas y una plataforma

*En la semana del 14 de junio de 2027, Camila Rojas y Daniela Ortiz presentan al comité de dirección de Alimentos Ejemplo el modelo con que Ricardo Benavides quiere dejar de leer informes de cincuenta páginas: una capa de gestión de resultados, seis fábricas y una plataforma compartida. Ricardo hace una sola pregunta que decide el resto: «¿cuántas plataformas hay que comprar?». Este capítulo enseña el modelo, qué entrega y qué debe aceptar cada fábrica, por qué no es una cadena rígida, cómo un problema se resuelve a veces sin software, qué riesgo corre cada fábrica de volverse un silo y por qué se empieza por un solo proceso con lo que ya existe. Harás dos laboratorios y una práctica en una hoja de cálculo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html.

Es la semana del 14 de junio de 2027. El lunes 7, **Ricardo Benavides**, director general de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), pidió dejar de recibir informes de cincuenta páginas y le encargó a **Camila Rojas**, gerente de control de gestión, un modelo por resultados. El martes 8, Camila ordenó los «logros» del informe de compras en actividades, entregables, capacidades, resultados e impactos (capítulo [2](https://aaramirez.github.io/gestion-por-resultados/02-el-resultado-como-unidad.html)). Esta semana lleva la propuesta completa al comité de dirección, junto con **Daniela Ortiz**, jefa de planificación estratégica y dueña de la cartera de objetivos 2027.

En la sala están Ricardo, **Valeria Saavedra** (directora financiera), **Sebastián Prieto** (gerente de compras), **Federico Lagos** (director de operaciones) y **Ricardo Sandoval**, el jefe de tecnología de la información (TI, *Information Technology*). Camila muestra un diagrama con una capa de gestión, seis fábricas y una plataforma. Ricardo Benavides lo mira un momento y pregunta: «¿Cuántas plataformas hay que comprar para esto?». Ricardo Sandoval contesta que, con 11 pilotos de inteligencia artificial (IA, *Artificial Intelligence*) abiertos, la empresa ya tiene demasiadas cosas «nuevas» y poca claridad sobre cuáles sirven. La respuesta de Camila es el hilo de este capítulo: **ninguna, todavía**. Primero se elige un proceso, se usa lo que ya existe y se prueba si el modelo da resultados.

Todos los datos de este curso son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar, y la historia (de junio a octubre de 2027) es ficción. Una advertencia que vale para todo el capítulo: el modelo es **una propuesta**. Los nombres de las seis fábricas, del **contrato de resultados** (*Outcome Contract*) y del objeto de decisión son **convenciones** de esa propuesta, útiles para ordenar el trabajo, no normas universales ni estándares de una industria. Lo que sí tiene antecedentes públicos se nombra y se enlaza donde corresponde.

## La gestión de resultados de la empresa: prioriza, contrata, asigna, vigila, escala y valida

> **Imagínalo así.** La torre de control de un aeropuerto. La torre no vuela ningún avión, no carga combustible ni repara motores: de eso se ocupan las aerolíneas, los equipos de tierra y los talleres, cada uno con su jefe y sus herramientas. Lo que hace la torre es otra cosa: **decide el orden** en que despegan y aterrizan los aviones (prioriza), **autoriza cada vuelo** con un plan que dice a dónde va y bajo qué condiciones (contrata), **asigna** pistas y turnos, **vigila** todos los vuelos a la vez, **avisa** al responsable cuando algo se sale del plan (escala) y **comprueba** que el avión aterrizó donde debía. Si la torre empezara a pilotar, el aeropuerto se detendría. Si no existiera, cada equipo optimizaría lo suyo y los aviones chocarían en el aire.

La **gestión de resultados de la empresa** (*Enterprise Outcome Management*) es esa torre: una **capa directiva** que se coloca encima de las áreas y de los equipos que producen cosas (software, informes, compras, despachos) y se ocupa de seis verbos:

1. **Prioriza**: decide qué resultados importan más y en qué orden se atienden, con los criterios del capítulo [4](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html).
2. **Contrata**: formaliza cada resultado en un **contrato de resultados** con dueño, **meta** (*target*), **límites** (*guardrails*) y forma de verificarlo.
3. **Asigna**: da a cada resultado un **dueño del resultado** (*outcome owner*), una persona, y le asocia las iniciativas y los recursos.
4. **Vigila**: compara lo que se observa con la **trayectoria esperada** (*expected trajectory*) y pronostica si se llegará (capítulo [5](https://aaramirez.github.io/gestion-por-resultados/05-progreso-estado-y-pronostico.html)).
5. **Escala** (*escalation*, escalamiento): cuando algo se sale del plan o necesita una autoridad que el responsable no tiene, crea una decisión y se la lleva a quien corresponde (capítulos [6](https://aaramirez.github.io/gestion-por-resultados/06-gestion-por-excepcion.html) y [7](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html)).
6. **Valida**: comprueba que el cambio ocurrió y que es atribuible a lo que se hizo (capítulo [12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html)).

Dos cosas que **no** hace. No ejecuta las tareas: eso es de las áreas, las personas y los agentes, con la autonomía que el contrato les da. Y no reemplaza la estrategia: la recibe. En Alimentos Ejemplo la estrategia ya existe en la cartera de objetivos 2027 de Daniela, y los indicadores ya cuelgan del árbol de valor que se construyó en el curso «[Árboles de valor](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)». La capa de gestión de resultados conecta una cosa con la otra y se asegura de que alguien responda por cada resultado.

Hay un antecedente público serio de esta idea. La **gestión basada en resultados** (*results-based management*) es un enfoque que los organismos de desarrollo y cooperación usan desde hace décadas para dirigir programas por los resultados que logran y no por las actividades que realizan; el Grupo de las Naciones Unidas para el Desarrollo (UNDG, *United Nations Development Group*) publicó en 2011 un manual para armonizar sus conceptos ([resumen en Wikipedia](https://en.wikipedia.org/wiki/Results-based_management)). El modelo de este curso comparte esa convicción y agrega una parte nueva: qué hacer cuando buena parte del trabajo lo producen agentes de IA, que aceleran lo que se produce pero no lo que se adopta, se entiende ni se decide (capítulo [1](https://aaramirez.github.io/gestion-por-resultados/01-producir-no-es-lograr.html)).

*Diagrama: **El mapa del modelo.** De arriba abajo: la estrategia y el árbol de indicadores de Alimentos Ejemplo (la cartera de Daniela) alimentan la capa de gestión de resultados, que prioriza, contrata, asigna, vigila, escala y valida. A su derecha, el espacio del ejecutivo es su ventana: lo que Ricardo ve. Debajo de la capa de gestión, seis fábricas en dos filas: descubrimiento, decisión y software; adopción, valor y mejora. Una franja ancha al fondo, la plataforma de IA compartida, sirve a las seis con identidad, modelos, datos, eventos y observabilidad. Una flecha de vuelta lleva lo aprendido de la fábrica de mejora a la capa de gestión.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html#03-diagrama-1))

## Las seis fábricas: propósito, resultado exigido y señal de aceptación de cada una

Cada **fábrica** (*factory*) es una función de la empresa con un propósito, un resultado que debe entregar y una **señal de aceptación**: la evidencia con que se sabe que cumplió. La palabra «fábrica» no quiere decir un edificio ni un equipo nuevo, sino un conjunto de capacidades, personas, procesos y herramientas que ya existen en parte y que la propuesta ordena bajo un nombre. En compras, cada una se ve así:

| Fábrica | Para qué existe | Debe entregar | Se acepta cuando hay | En compras |
|---|---|---|---|---|
| **Descubrimiento** (*Discovery Factory*) | Detectar dónde duele y dónde hay una oportunidad real | Un problema comprobado, acotado y atado a la meta de la empresa | Una medición del punto de partida o **línea base** (*baseline*), una apuesta de valor que se pueda refutar y una persona responsable | 20 compradores comparan cotizaciones a mano; dicen que tardan unas 1,5 horas por solicitud (por medir) |
| **Decisión** (*Decision Factory*) | Convertir la información en acción | Un sí o un no razonado, a tiempo y con constancia escrita | Opciones comparadas, riesgos a la vista, quién tenía la autoridad y lo resuelto por escrito | La decisión de autorizar el piloto |
| **Software** (*Software Factory*) | Construir y sostener capacidades | Una herramienta que funciona, cuida los datos y alguien puede mantener | Pruebas superadas, conexión real con los sistemas de la empresa y un criterio de «listo» acordado de antemano | El asistente de comparación, dentro del ERP (*Enterprise Resource Planning*, el sistema donde se compra, se vende y se contabiliza) |
| **Adopción** (*Adoption Factory*) | Lograr que la capacidad se use en el trabajo diario | Una forma de trabajar que de verdad cambió | Se usa bien, alcanza a buena parte de los casos y la calidad no baja | Compradores que lo usan en casos reales, por grupos |
| **Valor** (*Value Factory*) | Comprobar los beneficios | Un beneficio real, atribuible a lo que se hizo y que dure | Pruebas del cambio y el visto bueno de quien responde por la cifra | Valeria valida cada beneficio antes de contarlo |
| **Mejora** (*Improvement Factory*) | Aprender de lo ocurrido | Un sistema que aprende de cada ciclo | Un cambio ya probado y lo que pasó después de hacerlo | Corregir lo que el piloto enseña |

Tres precisiones sobre la tabla. Primera: **la señal de aceptación es de la fábrica, pero el éxito es del resultado**. Que el equipo de software entregue un asistente con pruebas aprobadas es la señal de que su trabajo está aceptado; que el costo del material baje es el resultado, y nadie lo declara por haber aceptado un entregable. Segunda: lo que cada fábrica entrega es un insumo de la siguiente, y la aceptación es la **puerta** entre ellas: una oportunidad sin línea base no pasa a decisión, y una capacidad sin criterio de aceptación no pasa a adopción. Tercera: cada fábrica se desarrolla a fondo en su capítulo. El descubrimiento y el software, en el [10](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html); la decisión, en el [7](https://aaramirez.github.io/gestion-por-resultados/07-objetos-de-decision.html) y el [8](https://aaramirez.github.io/gestion-por-resultados/08-informacion-en-capas.html); la adopción, en el [11](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html); el valor, en el [12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html), y la mejora, en el [13](https://aaramirez.github.io/gestion-por-resultados/13-aprender-y-mejorar.html). Aquí solo se las pone en su lugar.

*Diagrama: **Las seis fábricas, una por una.** Seis tarjetas en dos filas de tres. Cada una dice su nombre, para qué existe, qué debe entregar y la señal con que se acepta: descubrimiento (oportunidad validada; línea base, hipótesis de valor y dueño), decisión (decisión trazable; alternativas, riesgos y autoridad), software (capacidad operable; pruebas e integración), adopción (mejora integrada al proceso; uso correcto y penetración), valor (beneficio atribuible; evidencia y validación) y mejora (cambio evaluado; resultado posterior). Al pie de cada tarjeta, el caso de compras en cuatro palabras.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html#03-diagrama-2))

> **Laboratorio interactivo: Recorre las fábricas**
>
> Sigue la oportunidad de compras de Alimentos Ejemplo de la primera a la última fábrica con el botón «Siguiente» o haciendo clic en cada una. Verás qué entrega y qué debe aceptar cada fábrica, con las fechas del piloto. Después marca «La señal de aceptación falla» y mira a dónde vuelve el trabajo en lugar de avanzar.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html#03-lab-1

## No es una cadena rígida: decidir, adoptar, medir y mejorar empiezan desde el descubrimiento

El diagrama de la capa de gestión, con las fábricas en fila, induce a un error: creer que es una cadena. Primero se descubre, después se decide, luego se construye, después se adopta, y recién al final se mide el valor. Si se trabajara así, se llegaría al valor con un asistente construido, un presupuesto gastado y ninguna línea base con que compararlo.

Un modelo mejor es el de **seis funciones que participan desde el principio**, cada una con más peso en un momento distinto. Basta preguntar qué le toca a cada fábrica **el primer día**, cuando solo hay una sospecha de que comparar cotizaciones consume demasiado tiempo:

- **Decisión**: ¿quién tiene la autoridad para aprobar un piloto, con qué alternativas delante? Si nadie la tiene, el descubrimiento se queda en un informe más.
- **Software**: ¿se podría resolver reutilizando algo? Una persona de tecnología en la conversación del primer día evita construir lo que ya existe.
- **Adopción**: ¿cómo se hace hoy el trabajo y quién tendría que cambiarlo? Un asistente que nadie incorpora al flujo no sirve, aunque funcione.
- **Valor**: ¿cómo se verificará, con qué línea base? Esa línea base **solo se puede medir antes** de que cambie algo.
- **Mejora**: ¿qué se va a aprender y quién lo anotará?

La regla práctica: **las preguntas de la última fábrica se hacen en la primera**. Por eso las plantillas de los capítulos [10](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html) y [16](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html) piden la línea base, el dueño y la forma de verificar desde el descubrimiento. Y el orden de trabajo tampoco es de una sola pasada: cuando el piloto de compras tenga un problema (en agosto lo tendrá), el trabajo no «retrocede» a una fábrica anterior, sino que la capa de gestión llama a la fábrica que corresponde, en este caso la de decisión y la de mejora, sin esperar a que otra termine.

*Diagrama: **Cadena rígida contra funciones desde el primer día.** A la izquierda, la cadena que no se quiere: seis cajas en fila, descubrimiento, decisión, software, adopción, valor y mejora, con una flecha de cada una a la siguiente y el valor al final. A la derecha, el modelo propuesto: una matriz de seis filas (las fábricas) por cuatro momentos (descubrir, decidir, construir, operar). Todas las filas tienen algo que hacer en todos los momentos, con círculos de tres tamaños: pequeño si solo preguntan, mediano si preparan y grande si lideran. La fila de valor tiene un círculo mediano ya en «descubrir», porque ahí se mide la línea base.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html#03-diagrama-3))

## Un problema que se resuelve cambiando un procedimiento, sin desarrollar software

La pregunta «¿qué construimos?» es la equivocada para empezar. La correcta es «¿qué resultado queremos y cuál es la manera más barata y rápida de lograrlo?». A veces la respuesta es un cambio de procedimiento. Un ejemplo **hipotético** para ver la idea sin adelantar el caso de compras: el cierre contable de Alimentos Ejemplo tarda hoy 9 días hábiles y Valeria quiere 5. Alguien propone un sistema de IA que concilie facturas. Antes de construirlo, la fábrica de descubrimiento mira dónde se van los días. Supongamos que descubre que tres áreas entregan sus facturas el sexto día porque nadie les puso una fecha de corte. En ese caso, **una fecha de corte, comunicada y respetada, corta el cierre** sin una línea de código.

Eso no vuelve inútil al software: a veces la causa sí es la falta de una herramienta. Lo que muestra es el orden. **Las alternativas sin tecnología se evalúan primero**, con el mismo rigor que las otras, porque son las más baratas, las más rápidas y las que menos cambian la vida de las personas. Y si hay que construir, se busca antes **qué existe y se puede reutilizar**: una función del ERP que no se usa, una capacidad que otro equipo ya construyó, una plantilla.

El caso de compras es así: entre las tres propuestas que llegan en el descubrimiento hay una que consiste solo en cambiar el procedimiento (una plantilla única de cotización). No gana, pero se evalúa en serio, y el capítulo [10](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html) muestra cómo. Para los pasos de una empresa que decide cómo priorizar y adoptar IA, el curso «[IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/05-priorizar.html)» es el dueño del tema; este curso se ocupa de cómo se gestiona por resultados mientras tanto.

*Diagrama: **Dos caminos al mismo resultado.** Un ejemplo hipotético: el cierre contable de 9 a 5 días hábiles. Arriba, el camino de construir: un sistema de IA para conciliar facturas, meses de desarrollo y adopción, con el cierre en 9 días hasta que esté listo. Abajo, el camino de cambiar el procedimiento: una fecha de corte para las áreas que entregan tarde, que empieza a funcionar en el siguiente cierre. Entre los dos, la pregunta que decide: «¿qué causa los días perdidos?», con una flecha a cada lado según la respuesta (falta de una regla o falta de una herramienta).* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html#03-diagrama-4))

## La plataforma de IA compartida y el espacio del ejecutivo

Las seis fábricas tienen en común una lista de necesidades técnicas: saber quién es cada usuario y qué puede hacer, llamar a modelos de lenguaje con límites de gasto, leer datos con calidad conocida, dejar registro de lo que hicieron y avisar a otros cuando algo ocurre. Si cada fábrica resolviera eso por su cuenta, habría seis versiones de lo mismo. La **plataforma de IA compartida** (*Enterprise AI Platform*) es ese conjunto de servicios comunes: identidad y permisos, acceso a modelos, datos y su calidad, eventos (avisos entre sistemas), observabilidad (ver qué hace cada pieza, cuánto cuesta y si falla) y el registro de resultados. No es un producto único ni una aplicación nueva para las personas: es lo que está **debajo**. El capítulo [15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html) detalla sus capas, y el curso «[Plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html)» las construye a fondo.

Lo que está **encima**, para la gerencia, es el **espacio del ejecutivo** (*Executive Workspace*): la interfaz por la que Ricardo ve resultados, desviaciones y decisiones, en lugar de un catálogo de aplicaciones y una lista de tareas. Es la ventana de la capa de gestión (capítulo [9](https://aaramirez.github.io/gestion-por-resultados/09-espacio-del-ejecutivo.html)).

**Con qué se hace hoy.** La plataforma no empieza de cero. Cada capa suele apoyarse en piezas que la empresa ya tiene o en componentes abiertos, siempre como **ejemplos públicos del mercado a diciembre de 2026**, no como recomendación:

- **Para la experiencia y el trabajo diario**, el ERP, la suite de oficina de la empresa (Microsoft 365 o Google Workspace) y la herramienta de inteligencia de negocios (BI, *Business Intelligence*) que ya alimenta los tableros.
- **Para el catálogo de capacidades**, desde una hoja compartida hasta un portal como [Backstage](https://backstage.io).
- **Para los flujos de trabajo y las aprobaciones**, motores como [Temporal](https://temporal.io) o [n8n](https://n8n.io).
- **Para encender una capacidad por grupos y ver qué pasa**, la activación gradual (*feature flags*) con herramientas como [OpenFeature](https://openfeature.dev), y para la observabilidad, [OpenTelemetry](https://opentelemetry.io).

La lista completa, con sus criterios de elección, es del capítulo [15](https://aaramirez.github.io/gestion-por-resultados/15-plataforma-datos-y-eventos.html). Lo que importa ahora es la dirección: **primero se usa lo que existe**, y solo se agrega lo que el resultado exige.

*Diagrama: **Arriba, la ventana; abajo, los servicios.** Tres niveles. Arriba, el espacio del ejecutivo, con tres cosas que muestra: resultados, desviaciones y decisiones. En el medio, la capa de gestión de resultados y las seis fábricas. Abajo, la plataforma, con seis servicios en recuadros: identidad y permisos, modelos, datos, eventos, observabilidad y registro de resultados. En la columna derecha, «lo que ya existe en Alimentos Ejemplo»: el ERP, el BI de Tomás, la suite de oficina y el árbol de valor, cada uno con una línea que lo une al servicio que cubre.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html#03-diagrama-5))

## El riesgo de que cada fábrica optimice su propia métrica y se vuelva un silo

Cada fábrica tiene su propio indicador natural, y ahí está el problema. Al equipo de software le gusta contar aplicaciones entregadas; a adopción, cuentas activadas; a decisión, decisiones aprobadas por semana; a valor, beneficios declarados. Cada número, por separado, se puede mejorar. Pero un indicador que pasa a ser una meta deja de ser un buen indicador: es la **ley de Goodhart** (*Goodhart's law*). El economista británico Charles Goodhart formuló en 1975, a propósito de la política monetaria, que una regularidad estadística tiende a desaparecer cuando se la usa para controlar; la versión que circula hoy, «cuando una medida se convierte en un objetivo, deja de ser una buena medida», es de la antropóloga Marilyn Strathern (1997) ([resumen en Wikipedia](https://en.wikipedia.org/wiki/Goodhart%27s_law)). El curso «[Definir objetivos](https://aaramirez.github.io/definicion-de-objetivos/03-cuando-las-metas-hacen-dano.html)» trata ese tema con las metas.

Un **silo** (*silo*) es una parte de la organización que optimiza lo suyo sin mirar el resto. Con seis fábricas, hay seis oportunidades de caer en él, y cada una produce un efecto distinto sobre el resultado:

- Descubrimiento persigue **oportunidades registradas**: la cola de decisiones se llena de ideas sin dueño.
- Decisión persigue **decisiones por semana**: se aprueba rápido y sin alternativas registradas.
- Software persigue **aplicaciones entregadas**: llegan más herramientas de las que el equipo puede incorporar.
- Adopción persigue **cuentas activadas**: se cuentan accesos, no casos reales del proceso.
- Valor persigue **beneficios declarados**: sube el total y se cuenta dos veces lo mismo (en el piloto, Sebastián tenderá a atribuir al asistente todo el ahorro que ve).
- Mejora persigue **cambios hechos**: el equipo vive en cambio permanente y se satura.

La defensa del modelo es la que ya está en el diseño: **ninguna fábrica se declara exitosa por su propia métrica**. Cada una responde ante el **resultado** del contrato (el costo del material por caja, por ejemplo), que tiene un dueño y se verifica de forma independiente. Las métricas de cada fábrica siguen existiendo, pero como diagnóstico: sirven para saber por qué el resultado se mueve o no, no para declarar éxito.

*Diagrama: **Seis indicadores que suben y un resultado que no.** Dos paneles. A la izquierda, «cada fábrica por lo suyo»: seis barras que crecen (oportunidades registradas, decisiones por semana, aplicaciones entregadas, cuentas activadas, beneficios declarados, cambios hechos) y, a su derecha, tres señales de alarma en rojo: la bandeja de decisiones llena, la penetración del flujo (*workflow penetration*) baja y un beneficio declarado que duplica al validable (las cifras de ese ejemplo, 19.200 dólares declarados contra 9.600 validables, se verán más adelante, al cierre de septiembre, en el [capítulo 12](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html)). A la derecha, «todas responden al resultado»: las mismas seis fábricas con barras moderadas, y un solo indicador al centro, el costo del material por caja, que baja hacia la meta.* ([ver el diagrama](https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html#03-diagrama-6))

> **Laboratorio interactivo: Silos**
>
> Cada fábrica tiene un deslizador de «presión por su propia métrica». Súbelos y mira cómo suben sus indicadores y qué pasa con la bandeja de decisiones de Ricardo, con la penetración real del flujo de compras y con el beneficio que se puede afirmar. Prueba después con los botones: todas al máximo y todas respondiendo al resultado.
>
> Se usa en la página: https://aaramirez.github.io/gestion-por-resultados/03-el-modelo-operativo.html#03-lab-2

## Empezar por un proceso y reutilizar lo que existe, no construir seis plataformas

Al terminar la presentación, Ricardo Benavides vuelve a su pregunta inicial y el comité la contesta con una decisión: **empezar por un solo proceso, compras, y reutilizar lo que existe**. Los argumentos que pesan son cuatro, y valen para elegir cualquier proceso piloto:

1. **Ya hay un resultado con dueño y meta.** La meta del material (de 13,50 a 12,15 dólares por caja a diciembre de 2027) la propuso Sebastián en enero y la aprobó la junta en marzo. No hay que inventar un objetivo para probar el modelo.
2. **Ya hay un indicador y un árbol.** El costo de material por caja está en el árbol de valor y sale del ERP conciliado con contabilidad.
3. **El proceso es medible y de tamaño manejable.** Veinte compradores y, según ellos, unas 400 solicitudes al mes (una cifra por medir: el descubrimiento del [capítulo 10](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html) lo hace del 15 al 18 de junio, con una línea base de marzo a mayo).
4. **Hay un dolor visible que no depende del software.** Comparar cotizaciones a mano, en una planilla, es lento, y si se hace con prisa se hace mal.

Y lo que se reutiliza es casi todo: el ERP como fuente y como lugar donde vive el flujo de compras; el tablero de **Tomás Quintero**, el analista de BI, como base de las vistas; el árbol de indicadores del curso de árboles de valor; la suite de oficina para las primeras versiones del registro; y las personas, que seguirán con su trabajo y no con una herramienta aparte. Lo único nuevo es la **capa de gestión**: un registro de resultados, un tablero por resultado y una bandeja de decisiones, con las seis fábricas como funciones que se activan según se necesitan. El capítulo [16](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html) llama a eso «el producto mínimo» y enumera lo que **no** entra al principio.

La resolución del comité tiene dos consecuencias inmediatas. Camila convierte la meta del material en un contrato de resultados (capítulo [4](https://aaramirez.github.io/gestion-por-resultados/04-contrato-de-resultados.html)), y Sebastián, como dueño, abre con su equipo el descubrimiento de los días 15 a 18 de junio (capítulo [10](https://aaramirez.github.io/gestion-por-resultados/10-descubrir-antes-de-construir.html)). Las demás áreas esperan: no porque no importen, sino porque probar el modelo en un solo proceso permite saber qué funciona antes de extenderlo.

### Práctica (en el navegador): Ubica los pilotos de IA de tu área en las seis fábricas

Usa la hoja de cálculo que tengas (Excel, Google Sheets o LibreOffice Calc). No uses datos confidenciales de tu empresa: si no tienes pilotos a mano, usa estos tres ejemplos inventados: «un asistente que resume correos de ventas», «un agente que concilia facturas» y «un chatbot para consultar el reglamento interno».

1. Crea una tabla con una fila por piloto y estas columnas: nombre, resultado que debe cambiar, dueño, línea base y fábrica donde hoy está.
2. Para cada piloto, completa lo que se pide **sin inventar**: si no sabes cuál es el resultado, el dueño o la línea base, escribe «no hay».
3. Agrega una columna con la señal de aceptación de la fábrica en que está (por ejemplo, para software: «pruebas e integración») y otra que diga si esa señal se cumple (sí, no, no sé).
4. Cuenta cuántas celdas dicen «no hay» o «no sé».

**Qué observar:** en la mayoría de los pilotos hay muchas más celdas vacías en «dueño» y «línea base» que en «nombre». Es la brecha entre producir y lograr del capítulo [1](https://aaramirez.github.io/gestion-por-resultados/01-producir-no-es-lograr.html): se sabe qué se construyó, pero no qué debía cambiar. Las filas con más celdas vacías son las que la capa de gestión no podría contratar todavía.

> **En la práctica.** Antes de aprobar un piloto nuevo, Camila hace una sola pregunta, la misma que le hizo a Sebastián: «¿qué número va a cambiar, quién responde por él y cuál es hoy?». Si el área no puede contestar las tres cosas, el piloto vuelve a la fábrica de descubrimiento, no a la de software. No es burocracia: es la manera de que las seis fábricas trabajen para el mismo resultado.

La idea clave: **Las fábricas sirven al resultado; ninguna se declara exitosa por su propia métrica.**

### Pruébate

- **¿Qué hace la capa de gestión de resultados y qué no hace?**
  Respuesta: Prioriza, contrata, asigna, vigila, escala y valida los resultados. No ejecuta las tareas (eso es de las áreas y los agentes) ni reemplaza la estrategia: la recibe.
- **¿Qué es la señal de aceptación de una fábrica y por qué no basta para declarar éxito?**
  Respuesta: Es la evidencia de que la fábrica cumplió su parte (por ejemplo, pruebas aprobadas). El éxito es del resultado de negocio, que se verifica aparte.
- **¿Por qué el modelo no es una cadena rígida?**
  Respuesta: Porque las preguntas de las últimas fábricas (cómo se adoptará, cómo se medirá, quién decide) se hacen desde el descubrimiento, y un problema llama a la fábrica que corresponde sin esperar el turno.
- **¿Qué se evalúa antes de construir software?**
  Respuesta: Las alternativas sin tecnología (como cambiar un procedimiento) y lo que ya existe y se puede reutilizar.
- **¿Qué es la plataforma de IA compartida y qué es el espacio del ejecutivo?**
  Respuesta: La plataforma son los servicios comunes que están debajo de las fábricas (identidad, modelos, datos, eventos, observabilidad). El espacio del ejecutivo es la interfaz de arriba, organizada por resultados, desviaciones y decisiones.
- **Si «aplicaciones entregadas» sube y la penetración del flujo baja, ¿qué riesgo se está viendo?**
  Respuesta: Un silo: la fábrica de software optimiza su métrica a costa del resultado de la empresa (ley de Goodhart).
- **¿Por qué el comité eligió compras para empezar?**
  Respuesta: Porque ya tenía un resultado con dueño y meta, un indicador en el árbol, un proceso medible de tamaño manejable y un dolor visible.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un sistema de registro (*system of record*) y por qué el ERP suele serlo para compras?
   Pista: busca «system of record vs system of engagement».
2. ¿Qué es una API (*Application Programming Interface*) y qué permite hacer entre el ERP y otras herramientas?
   Pista: busca «qué es una API explicado para negocios».
3. ¿Qué escribió Marilyn Strathern en 1997 sobre las auditorías en las universidades británicas y cómo llegó su frase a ser la «ley de Goodhart»?
   Pista: busca «Strathern 1997 improving ratings audit in the British university system».
4. ¿Qué dice el manual de gestión basada en resultados del Grupo de las Naciones Unidas para el Desarrollo sobre la diferencia entre producto, resultado e impacto?
   Pista: busca «UNDG results-based management handbook outputs outcomes impact».
5. ¿Qué es la inteligencia de negocios (BI) y en qué se diferencia de un ERP?
   Pista: busca «ERP vs BI diferencia».

### Para saber más

- [Wikipedia: Results-based management](https://en.wikipedia.org/wiki/Results-based_management) · lectura sobre el antecedente público de la gestión por resultados
- [Wikipedia: Goodhart's law](https://en.wikipedia.org/wiki/Goodhart%27s_law) · lectura sobre el riesgo de los silos
- [Backstage](https://backstage.io) · portal de catálogo de capacidades de código abierto, ejemplo del mercado
- [OpenFeature](https://openfeature.dev) · estándar abierto de activación gradual, ejemplo del mercado
- [Curso «Árboles de valor»: del tablero al árbol](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) · de la misma biblioteca
- [Curso «Plataforma agéntica empresarial»: arquitectura de referencia](https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html) · de la misma biblioteca
