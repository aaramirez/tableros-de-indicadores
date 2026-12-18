---
titulo: "Para qué sirve un tablero y a quién le habla"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 01 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Para qué sirve un tablero y a quién le habla

*El lunes 2 de noviembre de 2026, Tomás Quintero, analista de inteligencia de negocios de Alimentos Ejemplo, abre su lista de pendientes y encuentra cinco pedidos que dicen lo mismo: «hazme un tablero». Pero el director general, la gerenta comercial, el director de operaciones, el gerente de compras y la gerente de control de gestión no quieren lo mismo, ni lo van a mirar con la misma frecuencia, ni van a decidir lo mismo con él. Este capítulo usa el tablero de un auto como modelo, enseña los cuatro tipos de tablero (estratégico, táctico, operativo y analítico), los errores que los arruinan, y termina con la lista de Tomás. Harás dos laboratorios y una práctica con un tablero público de Grafana.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html.

Es el lunes 2 de noviembre de 2026. **Tomás Quintero** es analista de inteligencia de negocios (BI, *Business Intelligence*) de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados de un país latinoamericano. Abre su lista de pendientes y encuentra cinco pedidos de tablero en una semana:

- **Ricardo Benavides**, director general, quiere «ver cómo va la empresa».
- **Marcela Bustos**, gerenta comercial, quiere «ver las ventas».
- **Federico Lagos**, director de operaciones, quiere «ver los despachos».
- **Camila Rojas**, gerente de control de gestión, quiere «poder meterse en los datos de ventas».
- **Sebastián Prieto**, gerente de compras, quiere «el costo del material».

Cinco pedidos, una sola palabra. Tomás podría abrir su herramienta, arrastrar todos los datos que tiene a una pantalla y llamarla «el tablero». Ya lo hizo una vez, hace dos años, y nadie lo miró. Esta vez decide hacer otra cosa antes de dibujar nada: **preguntarle a cada uno qué decisión toma con el tablero, cada cuánto la toma y quién más lo va a mirar**. Con esas tres respuestas se sabe qué tipo de tablero es cada uno, cuántos indicadores caben y con qué frecuencia se actualiza. Este capítulo enseña a hacer esas preguntas y a leer las respuestas. Al final, en la última sección, verás la lista de Tomás ya ordenada.

Todos los datos de este curso son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar. Las marcas de software son ejemplos públicos del mercado, no recomendaciones. Para situarte: Alimentos Ejemplo vende US$100 M al año (dos millones de cajas a US$50), tiene 1.000 empleados, 20 áreas y vende en tres regiones (Norte, Centro y Sur).

## El tablero del auto: velocidad, combustible y una luz que avisa, sin explicar el motor

> **Imagínalo así.** El tablero del auto. Cuando manejas no ves el motor: no ves la mezcla de aire y combustible, ni la temperatura de cada cilindro, ni la presión del aceite en cada instante. Ves tres o cuatro cosas: **qué tan rápido vas**, **cuánto combustible queda** y, si algo anda mal, **una luz que se enciende**. Con eso decides ahora mismo: frenar, cargar combustible, parar en el taller. Nadie te enseña el motor, y eso no es un defecto: el tablero está hecho para decidir mientras conduces, no para entender cómo funciona el auto. Y si algo falla, el mecánico no mira ese tablero: conecta un aparato al auto y explora datos que tú nunca verías.

Un **tablero** (*dashboard*) de una empresa hace lo mismo. Es una pantalla, o una hoja, que junta unos pocos **indicadores** (*indicators*: cifras que miden algo que importa) para que alguien decida sin tener que entender de dónde sale cada número. Stephen Few, un autor de referencia sobre su diseño, lo describe como una presentación de información en una sola pantalla que sirve para **vigilar** («monitor» es la palabra clave, dice) lo que pasa en una parte del negocio, con los datos clave que hay que seguir para mantener el control de lo que uno tiene a cargo; y apunta que la mayoría se mira una vez al día, porque mirarlos más seguido no sirve si la información no cambia tan rápido ([«Dashboard Design for Real-Time Situation Awareness»](https://www.perceptualedge.com/articles/Whitepapers/Dashboard_Design.pdf), Perceptual Edge; su libro *Information Dashboard Design* tiene segunda edición de 2013). El diseño se retoma en el [capítulo 10](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html). La palabra misma viene del auto: así lo recoge la [entrada de Wikipedia sobre *dashboard*](https://en.wikipedia.org/wiki/Dashboard_%28computing%29).

La analogía da cuatro reglas, que el resto del capítulo vuelve a usar:

- **Pocos instrumentos**: los que sirven para el viaje. Ningún auto trae cien relojes.
- **Cada instrumento tiene una respuesta**: la velocidad dice «cómo voy», el combustible dice «cuánto me falta» y la luz roja dice «hay que parar».
- **Se mira en el momento de decidir**: el tablero del auto se mira en segundos, mientras se conduce. Un tablero de empresa también tiene que poder leerse rápido.
- **Hay otro aparato para investigar**: el mecánico usa un lector de diagnóstico para explorar. En la empresa, ese es el tablero analítico, del que se habla más abajo.

*Diagrama: **El tablero del auto y el tablero de la empresa.** Dos columnas. A la izquierda, el auto: un velocímetro («qué tan rápido voy»), un indicador de combustible («cuánto me queda») y una luz que se enciende («algo anda mal»). A la derecha, la empresa: las ventas del mes contra la **meta** (*target*: la cifra que se quiere alcanzar; «cómo voy»), el ritmo necesario para llegar («cuánto me falta») y el **semáforo** (*RAG status*: un color con una palabra que resume si va bien) o la **alerta** (*alert*: un aviso que se enciende cuando algo se sale de lo habitual). Una franja inferior marca lo que ninguno de los dos muestra: el motor, es decir, el detalle de cada pedido y de cada tabla, que queda fuera del tablero a propósito.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html#01-diagrama-1))

## Una pregunta, una decisión: un tablero que no mueve ninguna decisión es decoración

Las respuestas de Tomás a sus cinco pedidos cambian cuando insiste en una pregunta: **¿qué vas a hacer distinto cuando mires esto?**

- Ricardo: «Si el margen o el OTIF (*On Time In Full*, pedidos completos a tiempo) se mueven, convoco al comité para ver qué pasa. Si no, no hago nada.» Hay decisión, y es mensual.
- Marcela: «Si el **avance** (*attainment*: lo vendido frente a lo que debería llevar a esa altura de la meta) semanal de un canal va atrasado, muevo a los vendedores o la promoción de esa semana.» Hay decisión, y es semanal.
- Federico: «Si hoy salieron menos cajas de las que tocaban, llamo al jefe del almacén antes de que cierre el turno.» Hay decisión, y es diaria.
- Camila: «No sé qué voy a descubrir; por eso quiero explorar.» No hay decisión fija: hay una pregunta que cambia.
- Sebastián: «Quiero ver si el costo del material por caja baja de los 13,50 dólares de hoy hacia los 12,15 que se propone alcanzar a diciembre de 2027.» Hay decisión, y es semanal o mensual.

La pregunta no es nueva: es la misma de «Definir indicadores», donde sirve para decidir si una cifra merece ser indicador («¿qué haría distinto alguien si sube y qué si baja?», [capítulo 1](https://aaramirez.github.io/definicion-de-indicadores/01-de-la-cifra-al-indicador.html)). Aquí se aplica un piso más arriba: no a cada indicador, sino a **cada tablero**.

Un tablero queda bien definido con cinco datos, que Tomás llama **la ficha del tablero**:

1. **Quién** lo mira (una persona o un rol, no «la empresa»).
2. **Qué pregunta** responde.
3. **Qué decisión** sostiene.
4. **Cada cuánto** se mira (y, por tanto, cada cuánto se actualiza).
5. **Cuántos indicadores** caben, que sale de lo anterior.

Si no se puede llenar la ficha, el tablero es **decoración**: se ve bien en una presentación, se aprueba con aplausos y a las dos semanas nadie lo abre. Y si la ficha cambia de quién a quién, el tablero es otro. Por eso la palabra «tablero» sin apellido no dice nada: hace falta saber de cuál se habla. Hay cuatro tipos.

*Diagrama: **De los datos que hay a la decisión que se toma.** Dos caminos. El camino de arriba, el que se evita, parte de los datos disponibles: de las tablas se hace un tablero con todo y de ahí sale «a ver quién lo usa», sin decisión al final. El camino de abajo, el que sigue Tomás, empieza por la persona que decide: de ella sale la pregunta, de la pregunta la decisión y la frecuencia con que se toma, y de ahí cuántos indicadores caben y de qué datos hacen falta; recién al final se dibuja el tablero.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html#01-diagrama-2))

## Estratégico: pocos indicadores, la mirada del director general, cada mes o trimestre

Un **tablero estratégico** (*strategic dashboard*) responde la pregunta «¿la empresa va hacia donde queremos?». Lo mira la dirección y el comité, **cada mes o cada trimestre**, y tiene **pocos indicadores**, unos 5 a 10, los que resumen la salud de todo el negocio. No cambia de un día para otro y su valor está en la **tendencia** (*trend*): lo que importa es si un indicador se mueve en una dirección durante varios meses, no cuánto vale hoy a las 3 de la tarde.

Para Ricardo, Tomás propone **siete indicadores**, con las cifras que usa todo el curso (en la maqueta se muestran con el cierre de noviembre):

| Indicador | Valor de la maqueta |
|---|---|
| Ventas del mes | US$8,30 M (noviembre de 2026) |
| Margen EBITDA | 20 % |
| OTIF (*On Time In Full*, pedidos completos a tiempo) | 88 % (3.er trimestre de 2026) |
| Reclamos por millón de cajas | 2.400 |
| NPS (*Net Promoter Score*) de cuentas clave | +18 |
| Clientes activos | 200.000 |
| Costo de material por caja | US$13,50 |

Hay una razón para cada uno. Las ventas y el margen son el resultado financiero. El OTIF, los reclamos y el NPS dicen cómo percibe el cliente a la empresa. Los clientes activos dicen si el negocio crece y el costo de material, si lo que se vende deja ganancia. Cómo se escogieron esos siete y cómo se definen es tema de «Definir indicadores»; aquí importa que **son pocos y cada uno es de un área distinta**. Cómo se conectan con el EBITDA (la ganancia antes de intereses, impuestos, depreciación y amortización, *Earnings Before Interest, Taxes, Depreciation and Amortization*) se enseña en «Árboles de valor» ([capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)).

Un tablero estratégico bien hecho se parece al informe de un médico en un chequeo anual: pocos valores, cada uno con su referencia y con la tendencia, para decidir si hace falta mirar más a fondo.

## Táctico y operativo: el gerente de área cada semana, la planta o el centro de atención en tiempo casi real

Entre la dirección y el piso de la planta hay dos escalones.

El **tablero táctico** (*tactical dashboard*) responde «¿mi área va al paso que necesita?». Lo mira un gerente de área, **cada semana**, para ajustar lo que está en su mano: dónde mover a los vendedores, qué promoción reforzar, qué pedido de compra adelantar. Tiene **más indicadores que el estratégico** (unos 10 a 15), porque cubre un área y no toda la empresa, y su pregunta central es de **ritmo**: si el área va a cumplir su meta del mes. Los capítulos 3 y 4 de este curso se dedican a eso. Es el tablero de Marcela (ventas por región, canal y producto, contra la meta), el de **Valeria Saavedra**, directora financiera, cuando pregunta si se llega al mes, y el de Sebastián con el costo de material.

El **tablero operativo** (*operational dashboard*) responde «¿qué pasa ahora y hay algo que atender?». Lo mira quien ejecuta, **todos los días o en tiempo casi real** (*near real time*): un jefe de almacén, una supervisora de planta, la jefa de la línea de atención. Tiene **pocos indicadores y muchas alertas**: cajas despachadas hoy contra las que tocaban, pedidos atrasados, quiebre de stock (productos que se agotan en el almacén), temperatura de la cadena de frío. Su gran valor es la luz que se enciende: el semáforo y la alerta, la contraparte de la luz roja del auto. Un tablero operativo de un centro de atención se explica en el [capítulo 11 de «Cómo funciona un call center»](https://aaramirez.github.io/call-center/11-metricas.html).

|  | Estratégico | Táctico | Operativo | Analítico |
|---|---|---|---|---|
| Quién | Dirección y comité | Gerente de área | Quien ejecuta (almacén, planta, atención) | Analista |
| Pregunta | ¿Hacia dónde va la empresa? | ¿Llega mi área a la meta? | ¿Qué pasa ahora? | ¿Por qué pasó? |
| Cada cuánto | Mes o trimestre | Semana | Día o tiempo casi real | Cuando hay una pregunta |
| Indicadores | Unos 5 a 10 | Unos 10 a 15 | Pocos, con alertas | Muchos, a pedido |
| Se actualiza | Con el cierre | Cada día o semana | Cada minuto o cada hora | Cuando se necesita |

Las cifras de la tabla son una guía de uso común y no una norma: la regla de fondo es que **la frecuencia de actualización la fija la frecuencia de la decisión**. Un tablero que se refresca cada minuto para alguien que decide cada mes gasta dinero y distrae; uno que se refresca cada noche para quien tiene que reaccionar en la hora llega tarde. El [capítulo 13](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html) enseña a elegir la **frescura del dato** (*data freshness*: qué tan reciente es la información que muestra el tablero).

*Diagrama: **Los cuatro tableros.** Una pirámide de tres pisos: arriba, el estratégico, con la dirección como lectora, unos 5 a 10 indicadores y frecuencia mensual o trimestral; en el medio, el táctico, con el gerente de área, unos 10 a 15 indicadores y frecuencia semanal; abajo, el operativo, con quien ejecuta, pocos indicadores con alertas y frecuencia diaria o en tiempo casi real. A la derecha, separado de la pirámide, el analítico: lo usa el analista y se abre cuando hay una pregunta, sin frecuencia fija. Cada piso lleva el ejemplo de Alimentos Ejemplo: Ricardo, Marcela, Federico y Camila.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html#01-diagrama-3))

> **Laboratorio interactivo: ¿Quién mira qué?**
>
> Elige un rol de Alimentos Ejemplo (director general, gerenta comercial, supervisora de planta o analista) y mira qué tipo de tablero le corresponde, cuántos indicadores y con qué frecuencia. Después cambia el tablero que le entregas: verás qué pasa cuando a Ricardo le llega el tablero de la planta o a la supervisora le llega el del comité.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html#01-lab-1

## Analítico: el tablero para explorar, filtrar y descubrir, que no se mira cada día

El **tablero analítico** (*analytical dashboard*) no responde una pregunta fija: ayuda a **encontrar** la pregunta o la respuesta. Tiene filtros (región, producto, canal, fecha), permite pasar de un resumen al detalle (la **profundización**, *drill down*) y puede tener muchos gráficos. Lo usa un analista, y **no se mira cada día**: se abre cuando aparece una pregunta, como «¿por qué bajaron las ventas del Sur?» o «¿qué productos caen cuando se acaba la promoción?».

Por eso el tablero analítico se diseña al revés que los otros. El estratégico y el operativo ahorran tiempo mostrando poco; el analítico da herramientas para buscar y espera que quien lo usa tenga tiempo y formación. Es el de Camila: «poder meterse en los datos de ventas». Y es, según vimos, el equivalente del lector de diagnóstico del mecánico.

Una regla práctica: **si un tablero analítico se lo das a un gerente que tiene tres minutos, lo abandona; si a un analista le das el tablero estratégico, se queda sin respuestas.** El mismo dato sirve para los cuatro tableros, pero cada tablero lo recorta distinto. Un tablero analítico bien hecho suele terminar en una pregunta con respuesta (se descubre que cuatro cadenas del Sur bajaron sus pedidos; así se resuelve un caso de «Analítica de datos para el negocio», [capítulo 14](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html)), y esa respuesta, si importa cada mes, sube a un tablero táctico o estratégico como un nuevo indicador. Ese es el camino de vuelta: lo que se descubre explorando se «promueve» a un tablero que se mira siempre.

### Práctica (en el navegador): Clasifica tres tableros públicos en Grafana Play

Grafana Play es la demostración pública de Grafana, una herramienta de tableros de código abierto. No pide registro y solo se mira: no cambies nada ni guardes nada. Ábrela en [play.grafana.org](https://play.grafana.org/dashboards) (está en inglés; el navegador puede traducirla). En la lista de tableros, abre estos tres, uno por pestaña:

1. [Banking Executive Overview](https://play.grafana.org/d/appenv-banking-exec-overview/banking-executive-overview) (de un banco ficticio).
2. [Business Metrics](https://play.grafana.org/d/000000110/business-metrics).
3. [Account Service](https://play.grafana.org/d/appenv-svc-account/account-service).

Para cada uno, antes de leer los títulos de los paneles, responde: **¿quién lo miraría y para qué?** Después clasifícalo como estratégico, táctico, operativo o analítico. Mira arriba a la derecha el intervalo de tiempo («Last 6 hours», por ejemplo) y la frecuencia de actualización (el ícono de refrescar, p. ej. «30s»).

**Qué observar:** qué te dice cada tablero sin que nadie lo explique y qué pregunta intenta responder. A diciembre de 2026, el primero se llama «Executive» pero tiene un intervalo de 6 horas y se refresca cada 30 segundos, lo que es más propio de un tablero operativo: el nombre y la frecuencia de actualización no siempre coinciden, y la frecuencia es la pista más honesta. Los tableros de demostración cambian con el tiempo; si alguno ya no está, elige otros de la misma lista y aplica la misma pregunta: ¿quién decide qué, y cada cuánto?

## Los errores clásicos: un tablero para todos, cien indicadores en una pantalla y números sin contexto

La mayoría de los tableros que nadie mira fallan por una de tres razones, y las tres son errores de **diseño de la pregunta**, no de colores o de herramienta.

**1. Un tablero para todos.** Es el que Tomás hizo hace dos años: una pantalla con ventas, margen, despachos, reclamos, costo de material y clientes, para que «cada uno vea lo suyo». Ricardo encuentra demasiado detalle, Federico encuentra poco (no se actualiza cada hora) y Camila no puede filtrar. **Cada lector necesita un tablero distinto**, aunque los datos sean los mismos. La solución no es una pantalla con pestañas para todos: es un tablero por decisión, que comparte las mismas definiciones de los indicadores.

**2. Cien indicadores en una pantalla.** Es la tentación de «ya que tenemos los datos, pongámoslos todos». La atención de quien mira es limitada: con cien cuadros, ninguno se lee, y lo importante se pierde entre lo irrelevante. Se vio en «Definir indicadores»: cada indicador tiene un costo de medirlo y de mirarlo (capítulo 1). En una pantalla, el costo es tiempo: el segundo laboratorio lo mide. El número de indicadores de un tablero no sale de lo que se puede medir sino de lo que se puede **decidir**.

**3. Números sin contexto.** «Ventas: US$8,30 M» no dice si es bueno. ¿Contra qué meta? ¿Contra el mes pasado? ¿Contra el mismo mes del año anterior? Un número sin comparación obliga al lector a hacer la cuenta de memoria, y casi nunca la hace. Este es el tema del capítulo 2.

Y cuatro más, de menor tamaño pero igual de frecuentes: colores sin significado fijo (el verde que en un gráfico es «bien» y en otro «Norte»), una cifra sin su fecha de corte, indicadores sin dueño (nadie responde por ellos) y un tablero que «cambia» cada vez que alguien lo toca sin avisar. La [lista de ocho preguntas del capítulo 12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html) los recoge para revisar un tablero ajeno.

*Diagrama: **Los tres errores clásicos.** Tres paneles. Primero, «un tablero para todos»: una pantalla con cuatro flechas hacia Ricardo, Marcela, Federico y Camila, y la queja de cada uno (demasiado detalle, poco foco, no se actualiza cada hora, no se puede filtrar). Segundo, «cien indicadores»: una cuadrícula de cien cuadros iguales, uno de ellos marcado con un círculo y un signo de pregunta: ¿cuál responde cómo vamos? Tercero, «números sin contexto»: el valor 8,30 M solo, contra el mismo valor acompañado de la meta (8,5 M), el mes pasado (8,40 M) y el año pasado (7,94 M).* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html#01-diagrama-4))

> **Laboratorio interactivo: Cien indicadores contra siete**
>
> Una pregunta simple: «¿Cómo vamos con las ventas del mes?». Busca en la pantalla el indicador que la responde y haz clic. El laboratorio mide cuánto tardas con 7, 20, 50 y 100 indicadores en pantalla y te enseña qué ves cuando lo encuentras en cada caso.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html#01-lab-2

## Alimentos Ejemplo: los cuatro tableros que Tomás Quintero tiene en la lista de pendientes

Con las preguntas respondidas, Tomás reescribe su lista. Los cinco pedidos se vuelven **cuatro tableros y un quinto que es una variante**:

| Tablero | Tipo | Para quién | Pregunta | Cada cuánto |
|---|---|---|---|---|
| «Alimentos Ejemplo hoy» | Estratégico | Ricardo y el comité | ¿La empresa va hacia donde queremos? | Mensual |
| «Ventas · semana» | Táctico | Marcela y Valeria | ¿Llegamos a la meta del mes y del año? | Semanal |
| «Operaciones · hoy» | Operativo | Federico y el jefe del almacén | ¿Qué pasa hoy y qué hay que atender? | Diario |
| «Explorar ventas» | Analítico | Tomás y Camila | ¿Por qué pasó lo que pasó? | Cuando haya una pregunta |
| «Compras · material» | Táctico | Sebastián | ¿Baja el costo del material por caja? | Semanal |

*Diagrama: **La lista de pendientes de Tomás, ordenada.** Una tabla de cinco filas con cuatro columnas: el nombre del tablero, el tipo (con su color), quién lo mira y cada cuánto. «Alimentos Ejemplo hoy» es estratégico, para Ricardo y el comité, mensual y con siete indicadores. «Ventas · semana» es táctico, para Marcela y Valeria, semanal. «Operaciones · hoy» es operativo, para Federico y el jefe del almacén, diario. «Explorar ventas» es analítico, para Tomás y Camila, sin frecuencia fija. «Compras · material» es táctico, para Sebastián, semanal. Una flecha curva marca que lo que se descubre en el analítico sube a los otros tableros como indicador nuevo.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html#01-diagrama-5))

Tres decisiones de Tomás para empezar:

- **Empezar por el táctico de ventas.** Es el que más gente usa (Marcela y Valeria), el mes está recién empezando y, además, el estratégico se alimenta de lo que el táctico ya calcula: las ventas del mes, los clientes activos y los pedidos. Dos semanas después, el miércoles 18, Valeria le preguntará si se llega a la meta del mes, y el tablero de ventas tendrá que responder (capítulo 3).
- **No mezclar los dos de compras y de ventas** aunque ambos sean tácticos y semanales: cambian los usuarios y las preguntas. Pueden compartir definiciones (por ejemplo, la **tabla de calendario**, *date table*: una fila por cada día, con su semana, mes y si es hábil), pero no la pantalla.
- **Dejar el analítico para el final**, porque se alimenta de las preguntas que los otros tres vayan dejando abiertas.

Ninguno de los cuatro tiene más de lo necesario. El estratégico no tiene más de siete indicadores, porque Ricardo los lee en el comité. El operativo no tiene gráficos de tendencia de cinco años, porque Federico necesita saber qué pasó esta mañana. Y a ninguno de los dos le explica el motor: eso es del analítico.

### Con qué se hace hoy

Un tablero de cualquiera de los cuatro tipos se arma con herramientas de BI del mercado, como Power BI, Tableau, Data Studio (antes Looker Studio), Metabase, Apache Superset o Grafana (este último se usa mucho para los operativos, con datos casi en tiempo real). Una hoja de cálculo (Excel o Google Sheets) sirve para el primer tablero táctico. Los analíticos suelen vivir en la misma herramienta de BI con filtros o en un cuaderno de código con pandas, la biblioteca de Python para tablas. Todas aparecen como ejemplos públicos del mercado, y el [capítulo 14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html) las compara. Un asistente de inteligencia artificial (IA, *Artificial Intelligence*) puede proponer el tablero a partir de la pregunta y de la tabla, pero **la ficha del tablero (quién, qué decisión, cada cuánto) la tiene que escribir una persona**: sin ella, la IA también produce decoración, más rápido (capítulo 16).

> **En la práctica.** Antes de aceptar un pedido de tablero, Tomás hace cuatro preguntas y las anota en la ficha. ¿Quién lo va a mirar, con nombre o con rol? ¿Qué decisión toma con él? ¿Cada cuánto la toma? ¿Qué hace distinto si el indicador sube y qué si baja? Si el solicitante no puede contestar, el pedido vuelve con esas preguntas. Es lo más barato que se puede hacer: cinco minutos de conversación evitan semanas de pantalla que nadie abre.

La idea clave: **Un tablero se diseña desde la decisión que sostiene y la persona que decide, no desde los datos que hay.**

### Pruébate

- **¿Por qué el tablero del auto sirve como modelo de un tablero de empresa?**
  Respuesta: Muestra pocos instrumentos, cada uno responde una pregunta (velocidad, combustible, luz de aviso), se lee en segundos mientras se decide y no explica el motor; para eso hay otro aparato, el de diagnóstico.
- **¿Qué cinco datos forman la ficha de un tablero?**
  Respuesta: Quién lo mira, qué pregunta responde, qué decisión sostiene, cada cuánto se mira y cuántos indicadores caben.
- **¿En qué se distinguen el tablero estratégico, el táctico y el operativo?**
  Respuesta: En quién los mira y cada cuánto: el estratégico, la dirección, cada mes o trimestre y con pocos indicadores; el táctico, el gerente de área, cada semana; el operativo, quien ejecuta, cada día o en tiempo casi real, con alertas.
- **¿Por qué el tablero analítico no se mira cada día?**
  Respuesta: Porque no responde una pregunta fija: sirve para explorar cuando aparece una pregunta nueva, con filtros y detalle.
- **¿Qué regla relaciona la frecuencia de decisión con la frecuencia de actualización?**
  Respuesta: La frecuencia con que se actualiza el tablero la fija la frecuencia con que se decide: refrescar cada minuto algo que se decide cada mes es gasto, y cada noche algo que se decide cada hora llega tarde.
- **Ricardo pide «una pantalla con todo». ¿Cuál de los tres errores clásicos es?**
  Respuesta: Un tablero para todos (y probablemente también cien indicadores): cada lector necesita un tablero distinto, aunque los datos sean los mismos.
- **¿Qué pasa con un tablero cuya ficha no se puede llenar?**
  Respuesta: Es decoración: se ve bien al presentarlo y a las dos semanas nadie lo abre.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el cuadro de mando integral (*balanced scorecard*) de Kaplan y Norton y en qué se parece y en qué se distingue de un tablero?
   Pista: busca «balanced scorecard perspectivas» y «scorecard vs dashboard».
2. ¿Qué dice la llamada «ley de Miller» (7 ± 2) y por qué no basta por sí sola para justificar un tablero de siete indicadores?
   Pista: busca «Miller 1956 magical number seven».
3. ¿Qué es el diagnóstico a bordo de un auto (OBD-II, *On-Board Diagnostics*) y qué tipo de datos expone que el tablero normal no muestra?
   Pista: busca «OBD-II qué es».
4. ¿Cuál es la diferencia entre procesar datos por lotes (*batch*) y en flujo continuo (*streaming*), y cuál usaría un tablero operativo?
   Pista: busca «batch vs streaming processing».
5. ¿Qué significa que un tablero sea de «autoservicio» y qué riesgos tiene?
   Pista: busca «self-service BI governance».

### Para saber más

- [Wikipedia: Dashboard (computing)](https://en.wikipedia.org/wiki/Dashboard_%28computing%29) · lectura
- [Grafana Play: tableros de demostración](https://play.grafana.org/dashboards) · demostración pública
- [Perceptual Edge: sitio de Stephen Few](https://www.perceptualedge.com/) · artículos y libros sobre tableros
- [Curso «Definir indicadores»: de la cifra al indicador](https://aaramirez.github.io/definicion-de-indicadores/01-de-la-cifra-al-indicador.html) · de la misma biblioteca
- [Curso «Árboles de valor»: del tablero al árbol](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) · de la misma biblioteca
- [Curso «Cómo funciona un call center»: métricas](https://aaramirez.github.io/call-center/11-metricas.html) · de la misma biblioteca
