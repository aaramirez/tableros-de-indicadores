---
titulo: "Herramientas del mercado: Power BI, Tableau, Data Studio, Metabase, Superset y Grafana"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 14 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Herramientas del mercado: Power BI, Tableau, Data Studio, Metabase, Superset y Grafana

*Con el modelo de datos ordenado, Tomás Quintero tiene que contestar una pregunta que lleva semanas esquivando: ¿en qué herramienta dibuja los tableros de Alimentos Ejemplo? Valeria Saavedra quiere algo ya, Sebastián Prieto pide el suyo y Ricardo Benavides pregunta cuánto cuesta. Este capítulo recorre las cinco familias de herramientas (la hoja de cálculo, el BI de autoservicio, el BI de código abierto, Grafana y el tablero propio), qué trae cada una para ritmo, tendencia y proyección, cómo se elige y qué decide Tomás. Harás dos laboratorios y una práctica en el navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html.

El lunes 25 de enero de 2027, **Tomás Quintero**, analista de inteligencia de negocios (BI, *Business Intelligence*) de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados), tiene el almacén ordenado: `dw.fact_ventas`, el calendario, la vista `dw.v_ventas_netas` y la carga de las 02:00 con sus controles (el [capítulo 13](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html)). Hasta hoy los tableros vivían en hojas de cálculo y en un par de gráficos improvisados. Ahora le piden más: **Valeria Saavedra**, la directora financiera, quiere el ritmo del mes cada mañana; **Sebastián Prieto**, el gerente de compras, pide su propio tablero con el costo de material por caja (13,50 USD, meta 12,15 a diciembre de 2027); y **Ricardo Benavides**, el director general, solo pregunta: «¿qué hay que comprar y cuánto cuesta?». Tomás responde lo que responde un buen analista: «primero la pregunta, luego los datos, y al final dónde se dibuja». Este capítulo es ese «al final».

Una advertencia que vale para todo el capítulo: las herramientas cambian de nombre, de precio y de funciones cada año. Los productos aparecen como **ejemplos públicos del mercado**, no como recomendaciones, y lo que se dice de cada uno es lo que su documentación publicaba a diciembre de 2026; cada afirmación lleva su enlace. Todos los datos del curso son **sintéticos**.

> **Imagínalo así.** Moverse por la ciudad. A pie llegas a cualquier parte y no pagas nada, pero no cargas a veinte personas. El autobús lleva a muchos por rutas ya hechas, con boleto y con horario. Un vehículo que compras e instalas tú te deja decidir la ruta, pero te toca mantenerlo. El tren de cercanías vigila su horario al minuto. Y construir tu propio vehículo da control total, a cambio de meses de trabajo. Ninguno es «el mejor»: cada trayecto pide el suyo, y las ciudades usan varios a la vez.

*Diagrama: **Cinco familias de herramientas.** De izquierda a derecha, de lo más fácil de empezar a lo que más control da: la hoja de cálculo (Excel, Google Sheets), el BI de autoservicio (Power BI, Tableau, Data Studio, antes Looker Studio), el BI de código abierto (Metabase, Apache Superset), los tableros de operación en tiempo casi real (Grafana) y el tablero propio en HTML y JavaScript. Cada una indica para qué sirve mejor. Debajo, una flecha que va de «más fácil y rápido de empezar» a «más control y más trabajo».* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html#14-diagrama-1))

## La hoja de cálculo: el primer tablero de casi todas las empresas y su límite

La **hoja de cálculo** (*spreadsheet*; Excel y Google Sheets son los ejemplos más conocidos) es el primer tablero de casi todas las empresas, y lo seguirá siendo. Abre rápido, todos la saben usar y permite prototipar un indicador en una tarde. Cuando Camila Rojas empezó el catálogo de indicadores, lo hizo en una hoja (la hoja compartida de 2027 del curso [Definir indicadores](https://aaramirez.github.io/definicion-de-indicadores/13-catalogo-capa-semantica-e-ia.html)), y Tomás la sigue usando para explorar.

Para ritmo, tendencia y proyección, las hojas traen funciones propias. **Excel** tiene `FORECAST.ETS`, que predice un valor futuro con la versión AAA (error, tendencia y estacionalidad aditivos) del algoritmo de **suavizado exponencial** (*ETS*, *Exponential Smoothing*) y `FORECAST.LINEAR`, la recta de tendencia; según Microsoft, `FORECAST.ETS` no está disponible en Excel para la web, iOS ni Android ([documentación](https://support.microsoft.com/en-us/office/forecast-ets-function-15389b8b-677e-4fbd-bd95-21d464333f41)). **Google Sheets** ofrece `FORECAST`, `FORECAST.LINEAR`, `TREND` y `GROWTH`, todas de recta o de crecimiento exponencial; su lista de funciones no trae una versión de suavizado exponencial ([lista de funciones](https://support.google.com/docs/table/25273)). El método de fondo, el suavizado exponencial y Holt-Winters, es del [capítulo 8](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html).

Su límite también es conocido, y viene de cuatro cosas:

- **Las versiones.** `ventas_final_v2.xlsx` circula por correo y nadie sabe cuál es la buena. Un tablero publicado tiene una sola fuente.
- **Los permisos.** Una hoja se comparte entera o no se comparte: no es fácil mostrarle a Sebastián solo las filas de compras.
- **La definición repetida.** La fórmula de «ventas netas» vive en cada archivo que la copia; es justo el problema del capítulo 13.
- **La actualización a mano.** Nadie baja el dato cada mañana a las 7. Y una hoja de Excel admite 1.048.576 filas por hoja (según las [especificaciones de Microsoft](https://support.microsoft.com/en-us/office/excel-specifications-and-limits-1672b34d-7043-467e-8e27-269d656771c3)): las líneas de venta de varios años no caben.

Por eso la hoja es un excelente **banco de pruebas** y un mal **tablero de toda la empresa**.

## BI de autoservicio: Power BI, Tableau y Data Studio (antes Looker Studio) como ejemplos del mercado

Las herramientas de **BI de autoservicio** (*self-service BI*) están hechas para que un analista conecte datos, arme un modelo y publique tableros con permisos, sin que cada cambio pase por el equipo de sistemas. Tres ejemplos del mercado: **Power BI** (de Microsoft), **Tableau** y **Data Studio** (de Google; hasta hace poco se llamaba Looker Studio). Se parecen mucho en lo que hacen:

- **Se conectan** a bases de datos, hojas y archivos, y actualizan los datos de forma programada.
- **Tienen un modelo**: se les dicen las uniones (el modelo de estrella del capítulo 13) y un lector arrastra campos sin escribir **SQL** (*Structured Query Language*, lenguaje de consultas).
- **Publican con permisos**: el director ve el tablero estratégico y el gerente de compras, el suyo.
- **Dan un lenguaje de cálculo** para los indicadores. En Power BI, las medidas se escriben en **DAX** (*Data Analysis Expressions*, expresiones de análisis de datos) y hay funciones de inteligencia de tiempo para comparar con el periodo anterior o el año pasado ([documentación](https://learn.microsoft.com/en-us/dax/time-intelligence-functions-dax)).

Y traen **ayudas de análisis** a un clic. En Power BI, el panel de **Analytics** agrega al gráfico líneas de referencia (constantes y dinámicas), barras de error, detección de anomalías y un **pronóstico** con longitud e intervalo de confianza; el pronóstico solo está disponible en gráficos de líneas ([documentación](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-analytics-pane)). En **Tableau**, el pronóstico de series de tiempo usa **modelos de suavizado exponencial** en Tableau Desktop: da más peso a lo reciente y captura tendencia y estacionalidad ([documentación](https://help.tableau.com/current/pro/desktop/en-us/forecasting.htm)). En **Data Studio**, la documentación de gráficos describe líneas de tendencia lineales, polinómicas y exponenciales ([documentación](https://support.google.com/looker-studio/answer/7059697)); su documentación de gráficos no menciona un pronóstico integrado (a diciembre de 2026), y conviene revisar si ya existe.

Las diferencias son de dosis: dónde corre cada una (Power BI Desktop, por ejemplo, es una aplicación de Windows según su documentación; Data Studio y los servicios en la nube corren en el navegador), cuánto cuesta cada licencia por lector y por creador (revisa siempre la página de precios vigente), qué tan abierto es el lenguaje y con qué otros productos de la misma empresa se lleva mejor.

La trampa del autoservicio es que, sin la capa de definiciones, cada creador calcula su propia «venta». Es el caso de las dos cifras del capítulo 13, ahora con mejores gráficos.

## BI de código abierto: Metabase y Apache Superset como ejemplos

El **BI de código abierto** (*open source BI*) hace lo mismo que el de autoservicio, pero su programa se puede descargar e instalar en servidores propios. Dos ejemplos del mercado son **Metabase** y **Apache Superset**.

**Metabase** se presenta como análisis de autoservicio para el equipo; ofrece una edición de código abierto que se puede alojar por cuenta propia ([sitio](https://www.metabase.com/start/oss/)) y versiones de pago, en la nube o instaladas. Para nuestros temas tiene tres piezas útiles. La visualización **Trend** muestra un número junto a su comparación con el periodo anterior, una meta o el valor de otra columna ([documentación](https://www.metabase.com/docs/latest/questions/visualizations/trend)): es la tarjeta del capítulo 2. Los gráficos de líneas admiten **líneas de meta** (que sirven con alertas) y una **línea de tendencia** que Metabase elige sola entre las que mejor ajustan ([documentación](https://www.metabase.com/docs/latest/questions/visualizations/line-bar-and-area-charts)). Y la expresión **Offset** permite comparar cada mes con el mismo mes del año anterior ([guía](https://www.metabase.com/learn/metabase-basics/querying-and-dashboards/time-series/time-series-comparisons)).

**Apache Superset** es, en palabras de su sitio, una plataforma de código abierto de exploración y visualización de datos ([sitio](https://superset.apache.org/)). Sus gráficos de series de tiempo tienen una sección de análisis avanzado con **ventana móvil** (la media móvil del [capítulo 5](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html)) y **comparación de periodos**, con salidas de valor real, diferencia absoluta, cambio porcentual y razón, según la [documentación de Preset sobre esas funciones](https://docs.preset.io/docs/rolling-window) y sobre la [comparación de tiempo](https://docs.preset.io/docs/time-comparison).

La diferencia con el autoservicio comercial no es la lista de gráficos, sino **quién se encarga**: alguien instala, actualiza y asegura el servidor, o paga porque lo haga el proveedor. El código abierto suele ahorrar licencias y costar personas, y es una apuesta válida cuando hay un equipo técnico (o un proveedor) y se quiere evitar la dependencia de un solo vendedor.

Sobre el ritmo de ejecución, Metabase publica una guía de **tablero de ritmo de gasto** (*ad spend pacing*): gasto del mes contra el presupuesto, ritmo diario contra **ritmo necesario** (*required run rate*, lo que falta ÷ los días que quedan) y proyección lineal al cierre ([guía](https://www.metabase.com/dashboards/ad-spend-pacing)). Es el cálculo del capítulo 3 con otro ejemplo, y muestra algo importante: **el ritmo y la proyección no vienen hechos; se arman** con una consulta y una tabla de presupuestos.

## Tableros de operación y métricas en tiempo casi real: Grafana y las bases de series de tiempo

**Grafana** es muy usada para vigilar sistemas, y por eso es la herramienta de lo que cambia rápido. Su código es abierto con licencia **AGPL-3.0** (*GNU Affero General Public License*, una licencia de software libre) ([repositorio](https://github.com/grafana/grafana)) y existe una versión administrada en la nube, con un nivel gratuito, según el [sitio de Grafana](https://grafana.com/oss/grafana/). Una **base de datos de series de tiempo** (*time series database*) guarda mediciones con su hora, millones por minuto, y Prometheus e InfluxDB son ejemplos de las que Grafana consulta.

Lo propio de Grafana, para nuestro curso:

- **Paneles que se refrescan solos.** El tablero tiene un control de refresco automático con el intervalo que se escoja ([documentación](https://grafana.com/docs/grafana/latest/dashboards/use-dashboards/)).
- **Umbrales y alertas.** Un panel pinta de color cuando el valor cruza un **umbral** (*threshold*, el valor que cambia el color), y las reglas de alerta avisan por correo o mensajería.
- **Comparar con el pasado.** Un panel puede desplazar su rango de tiempo respecto del selector del tablero: «dos horas antes» o «la semana anterior» ([documentación](https://grafana.com/docs/grafana/latest/panels-visualizations/query-transform-data/)).
- **Proyecciones con consulta.** Con Prometheus, `predict_linear` extrapola una recta de regresión sobre los últimos datos, y `double_exponential_smoothing` (antes llamada `holt_winters`) es el suavizado de Holt, aunque está marcada como experimental y hay que activarla con una opción ([funciones de Prometheus](https://prometheus.io/docs/prometheus/latest/querying/functions/)). Grafana documenta cómo alertar sobre pronósticos con `predict_linear` ([guía](https://grafana.com/docs/grafana/latest/alerting/guides/alerting-on-forecasts/)).

¿Sirve para el tablero de operaciones de Federico Lagos? Hoy, **no hace falta**: sus decisiones son del día siguiente y la carga es nocturna (la frontera del capítulo 13). Grafana tendría sentido si el almacén tuviera mediciones continuas (la temperatura de una cámara de frío, la cola de camiones en el muelle) y decisiones que no pueden esperar. Tomás lo deja anotado como «en espera». El [curso sobre el call center](https://aaramirez.github.io/call-center/11-metricas.html) muestra un caso donde sí cuenta: el tablero en tiempo real de una operación de atención.

## Qué trae cada una para ritmo, tendencia y proyección: cálculos rápidos, pronóstico integrado y lo que hay que programar

Todas las herramientas dibujan una línea y una meta. Lo que las diferencia es **cuánto del trabajo analítico traen hecho**. Hay tres niveles:

1. **Cálculo hecho a un clic**: la línea de meta, la comparación con el periodo anterior, la línea de tendencia. Barato y muy útil para la lectura de un vistazo.
2. **Pronóstico integrado**: un botón que proyecta con un método que no eliges del todo. Cómodo, pero es una caja cerrada: no sabe de tus días hábiles ni de tu temporada, y tú no controlas el intervalo.
3. **Calculado por ti**: el ritmo de ejecución, el ritmo necesario y la proyección con calendario (capítulos 3 y 4) se escriben como una medida, una vista o una consulta. Cuesta más y es **lo que garantiza que el cálculo es el tuyo y es el mismo en todos los tableros**.

*Diagrama: **¿Dónde se calcula el ritmo?** Cuatro capas de abajo hacia arriba: el almacén de datos, la capa de definiciones (`dw.v_ventas_netas`, `dw.v_otif`), los cálculos de la herramienta (medidas y fórmulas) y el gráfico (líneas de tendencia y pronóstico integrado). A la derecha, el comentario de cada capa: en el gráfico, un adorno para mirar que no se reutiliza; en la herramienta, rápido pero propio de cada tablero; en la capa de definiciones, una vez para todos. El indicador oficial se calcula abajo; el adorno visual, arriba.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html#14-diagrama-2))

La regla de Tomás: **el indicador oficial se calcula abajo** (en la vista del almacén, una vez), y **el adorno visual, arriba** (una línea de tendencia o una media móvil que la herramienta dibuja con un clic y que nadie cita como cifra). Si el pronóstico de cierre aparece en una reunión, su método está en una vista que tiene dueño y versión.

*Diagrama: **Lo que trae hecho cada herramienta y lo que armas tú** (según su documentación a diciembre de 2026). Excel: `FORECAST.ETS` y `FORECAST.LINEAR`. Google Sheets: `FORECAST`, `TREND` y `GROWTH`, sin versión de suavizado exponencial. Power BI: líneas de referencia y pronóstico en gráficos de líneas. Tableau: pronóstico por suavizado exponencial en Desktop. Data Studio: línea de tendencia y comparación; no se menciona pronóstico integrado. Metabase: Trend, líneas de meta y de tendencia, y Offset. Superset: ventana móvil y comparación de periodos. Grafana: umbrales, desplazamiento de tiempo y, con Prometheus, `predict_linear`. Todo lo demás se arma con fórmulas, consultas o código.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html#14-diagrama-3))

> **Laboratorio interactivo: El mismo gráfico en tres herramientas**
>
> El acumulado de ventas de noviembre de Alimentos Ejemplo al día 18, dibujado en tres estilos: de hoja de cálculo, de BI de autoservicio y de panel de series de tiempo. Marca lo que quieres ajustar (la meta, la banda de proyección, el color según la meta, la actualización automática) y mira en cada estilo si se hace con un clic, con una fórmula, con código, a mano o si no se puede. Los dibujos son ilustrativos, no capturas de productos.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html#14-lab-2

### Práctica (en el navegador): Abre un tablero público de Grafana y una guía de Metabase, sin registro

No necesitas cuenta. Abre en una pestaña [Grafana Play](https://play.grafana.org/d/000000110/business-metrics), el sitio de demostración público de Grafana: se abre en modo de solo lectura (arriba a la derecha aparece «Sign in», que no debes usar). Abre en otra pestaña la [guía de Metabase sobre el ritmo de gasto](https://www.metabase.com/dashboards/ad-spend-pacing). La demostración interactiva de Metabase pide crear una cuenta de prueba de 14 días, así que esta práctica usa su guía pública, que muestra el tablero y cómo se arma.

1. En Grafana Play, mira el tablero «Business Metrics»: cuatro tarjetas con un número grande y una línea mínima (*sparkline*) y un color según umbral. Cuenta cuántos clics cuesta cambiar el rango de fechas: el selector está arriba, al lado de «Last 24 hours». Cámbialo a «Last 7 days».
2. Abre el menú de refresco (la flecha junto al botón de actualizar) y mira qué intervalos ofrece.
3. En la guía de Metabase, lee la lista de tarjetas que lleva el tablero y busca cuáles tienen que ver con **ritmo** (ritmo diario contra ritmo necesario) y con **proyección** (proyección al cierre del mes).
4. Haz una tabla de dos filas (Grafana y Metabase) con tres columnas: clics para filtrar por fecha, indicadores con ritmo o proyección ya hechos y qué habría que programar para tener el ritmo del mes de Alimentos Ejemplo.

**Qué observar:** en Grafana, filtrar por fecha cuesta dos clics y cambiar el refresco, uno más; las tarjetas muestran valor, historia y color, pero ninguna trae ritmo ni proyección al cierre: el dato es de operación, no de cumplimiento de metas. En la guía de Metabase, el ritmo y la proyección **aparecen como tarjetas, pero se arman** con una consulta que une el gasto diario con una tabla de presupuestos. La conclusión del capítulo: el ritmo siempre se calcula; la herramienta solo lo dibuja. El contenido de Grafana Play cambia con el tiempo y los tableros de ejemplo pueden no ser los mismos que el día de este curso.

## Criterios de elección: costo, curva de aprendizaje, gobierno, fuentes de datos, actualización y dependencia del proveedor

Elegir por el gusto del último que dio una charla sale caro. Tomás usa seis criterios y los pone por escrito antes de mirar productos:

| Criterio | La pregunta |
|---|---|
| **Costo** | ¿Cuánto cuesta al año, sumando licencias, servidor y horas de personas? El software gratuito rara vez es gratis de operar. |
| **Curva de aprendizaje** | ¿Cuántas semanas tarda en producir un tablero útil alguien que no programa? |
| **Gobierno** | ¿Hay permisos por rol, una sola definición por indicador, historial de cambios y seguridad por filas (que un gerente regional vea solo su región)? |
| **Fuentes de datos** | ¿Se conecta con el almacén y con el **ERP** (*Enterprise Resource Planning*, el sistema donde se factura) sin copiar archivos a mano? |
| **Actualización** | ¿Cada cuánto refresca y aguanta esa frecuencia (capítulo 13)? |
| **Dependencia del proveedor** | ¿Qué pasa si el producto cambia de precio o de dueño? ¿Se pueden llevar las definiciones a otro lado? |

El último es el menos mirado y el que más se paga: las definiciones guardadas dentro de la herramienta (medidas DAX, campos calculados) se van con ella. Las que viven en el almacén, en una vista, **se quedan en casa**. Otra razón para el capítulo 13.

Cada criterio pesa distinto según el tablero. Un tablero estratégico mensual para siete lectores pide gobierno y facilidad, no tiempo real. Uno de operaciones con decisiones dentro del día pide frescura. Uno táctico semanal pide comparaciones con el periodo anterior y ritmo.

> **Laboratorio interactivo: Matriz de decisión**
>
> Cinco familias de herramientas y cinco criterios (costo, facilidad, gobierno, tiempo real y ritmo y proyección ya hechos). Mueve el peso de cada criterio de 0 a 5, o elige una de las tres situaciones de Alimentos Ejemplo, y mira cómo se reordenan las barras y cuándo cambia la ganadora. Los puntajes de cada familia son ilustrativos.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html#14-lab-1

Un ejercicio de honestidad: si un cambio pequeño de pesos cambia la ganadora, la diferencia entre herramientas es menor que la diferencia entre **cómo las usa cada equipo**. Eso es normal. La matriz no sustituye una prueba de dos semanas con un tablero real.

## Comprar, combinar o construir: la decisión de Tomás Quintero para Alimentos Ejemplo

Con los criterios escritos, Tomás hace lo que hace cualquier equipo ordenado: una pregunta tras otra. ¿Hay datos ordenados con una definición por indicador? Sí, desde el capítulo 13. ¿Los lectores son muchos, no programan y necesitan permisos? Sí: Ricardo, Marcela, Valeria, Sebastián y Federico, más el comité. Entonces el camino es una herramienta de BI. ¿Hay una pieza que esa herramienta no dibuje bien? Sí: el gráfico de ritmo del mes con su banda de proyección, que el pronóstico integrado no hace con los días hábiles de Alimentos Ejemplo.

*Diagrama: **Árbol de decisión para comprar, combinar o construir.** Primera pregunta: ¿hay datos ordenados con una definición por indicador? Si no, primero el modelo de datos. Si sí: ¿los lectores son muchos, no programan y necesitan permisos? Si no, se construye un tablero propio. Si sí: ¿hay una pieza que la herramienta no dibuja bien? Si no, se adopta el BI tal cual; si sí, se combina el BI con una pieza propia.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html#14-diagrama-4))

La decisión, que Tomás escribe en una página para Ricardo y Valeria, es **combinar**:

- **Una herramienta de BI de autoservicio** para los tableros estratégico, comercial, de operaciones y de compras, con permisos por rol. Qué producto es la decisión de compras y de sistemas, tras la prueba de dos semanas del criterio anterior; el curso no recomienda marcas.
- **Un tablero propio pequeño** para el ritmo del mes con su banda de proyección, que Tomás mantiene él mismo y que sirve además de prototipo. Cómo se arma está en el [capítulo 15](https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html).
- **La hoja de cálculo**, solo para explorar.
- **Grafana, en espera**, hasta que haya decisiones dentro del día.
- **Todo sobre el mismo almacén y la misma capa de definiciones**, así que cambiar de herramienta en dos años será una decisión de dibujo, no de cifras.

*Diagrama: **La decisión de Tomás: combinar.** Abajo, el almacén de datos con su capa de definiciones (`dw.fact_ventas`, `dw.v_ventas_netas`, `dw.v_otif`). Encima, cuatro bloques que leen la misma definición: el BI de autoservicio (tableros estratégico, comercial, de operaciones y de compras, con permisos por rol), un tablero propio (el ritmo del mes con banda de proyección, que mantiene Tomás), la hoja de cálculo (solo para explorar, Tomás y Camila) y Grafana (en espera, para decisiones dentro del día).* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html#14-diagrama-5))

En esa misma conversación, Ricardo hace la pregunta de siempre. Tomás no le da un precio inventado: le da la lista de lo que hay que sumar (licencias por creador y por lector, el servidor si lo hay, las horas de mantenimiento y de capacitación) y una fecha: tendrá la cifra después de la prueba. La herramienta se elige **al final**, y el [capítulo 16](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html) muestra cómo un asistente de **inteligencia artificial** (IA, *artificial intelligence*) ayuda a armar el borrador del tablero sobre cualquiera de ellas. Para el mismo problema desde el ángulo del EBITDA, está el capítulo de herramientas de [Árboles de valor](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html).

> **En la práctica.** Una regla útil para cualquier empresa: antes de comprar, arma **el mismo tablero de un indicador** en dos herramientas finalistas con datos sintéticos (como los de este curso) y mide tres cosas: cuánto tardó alguien que no programa, cuántas veces tuvo que escribir un cálculo propio, y si el resultado se puede mostrar con permisos distintos a dos lectores. Con esa prueba, la discusión deja de ser de gustos. Con qué se hace: los datos sintéticos de Alimentos Ejemplo están publicados en `datos/` y cargarlos en una herramienta de BI es una de las primeras cosas que cualquiera de ellas enseña.

La idea clave: **La herramienta se elige al final: primero la pregunta, luego los datos y por último dónde se dibuja.**

### Pruébate

- **¿Por qué la hoja de cálculo es buena para prototipar y mala como tablero de toda la empresa?**
  Respuesta: Es rápida y todos la saben usar, pero tiene versiones sueltas, permisos de todo o nada, la definición repetida en cada archivo, actualización a mano y un límite de filas por hoja.
- **¿Qué diferencia hay entre el BI de autoservicio y el BI de código abierto?**
  Respuesta: Hacen casi lo mismo; la diferencia es quién se encarga: en el de código abierto el programa se puede instalar en servidores propios, y la empresa (o un proveedor) lo opera y lo asegura. Suele ahorrar licencias y costar personas.
- **¿Para qué tipo de decisión se usa Grafana y por qué todavía no la necesita Alimentos Ejemplo?**
  Respuesta: Para series de tiempo que cambian rápido y decisiones dentro del día. Las decisiones del tablero de operaciones de Federico son del día siguiente y la carga es nocturna, así que no hace falta.
- **¿Por qué conviene calcular el ritmo en la capa de definiciones y no solo con el botón de pronóstico de la herramienta?**
  Respuesta: Porque el pronóstico integrado es una caja cerrada: no usa tus días hábiles y no controlas el método ni el intervalo. Una vista con dueño y versión da la misma cifra en todos los tableros.
- **¿Cuál es el criterio de elección que más se paga y menos se mira?**
  Respuesta: La dependencia del proveedor: las definiciones guardadas dentro de la herramienta se van con ella; las que viven en una vista del almacén se quedan.
- **¿Qué significa «combinar» en la decisión de Tomás?**
  Respuesta: Un BI de autoservicio para los tableros de los directivos, un tablero propio para el ritmo con banda de proyección, la hoja solo para explorar y Grafana en espera, todo sobre el mismo almacén y la misma capa de definiciones.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre **importar** los datos a la herramienta de BI y consultarlos **directamente** en el almacén cada vez, y qué cuesta cada una?
   Pista: busca «import mode vs DirectQuery».
2. ¿Qué es la **seguridad por filas** (*row-level security*) y cómo logra que un gerente regional vea solo su región?
   Pista: busca «row-level security BI».
3. ¿Qué significa que un programa tenga licencia **AGPL** y qué obligaciones trae para quien lo ofrece como servicio?
   Pista: busca «AGPL license explained».
4. ¿Qué distingue a **Prometheus** de **InfluxDB**, dos bases de series de tiempo que Grafana consulta?
   Pista: busca «Prometheus vs InfluxDB».
5. ¿Qué es el **inicio de sesión único** (*single sign-on*, SSO) y por qué es un criterio de gobierno al elegir una herramienta?
   Pista: busca «single sign-on SAML OIDC».

### Para saber más

- [Grafana Play: demostración pública de Grafana](https://play.grafana.org) · demostración
- [Metabase: tablero de ritmo de gasto](https://www.metabase.com/dashboards/ad-spend-pacing) · guía
- [Power BI: el panel Analytics](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-analytics-pane) · documentación
- [Tableau: pronóstico](https://help.tableau.com/current/pro/desktop/en-us/forecasting.htm) · documentación
- [Prometheus: funciones de consulta](https://prometheus.io/docs/prometheus/latest/querying/functions/) · documentación
- [Apache Superset](https://superset.apache.org/) · sitio
- [Árboles de valor: herramientas del mercado](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html) · curso
- [Analítica de datos: herramientas e IA como analista](https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html) · curso
