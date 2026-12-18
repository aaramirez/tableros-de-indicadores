---
titulo: "Principios de diseño: Few, Tufte y la relación datos-tinta"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 10 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Principios de diseño: Few, Tufte y la relación datos-tinta

*El lunes 4 de enero de 2027, Ricardo Benavides le dice a Tomás Quintero que mira el tablero estratégico durante un minuto y todavía no sabe si van bien, y Marcela Bustos cuenta catorce gráficos en el suyo. Tomás empieza a rediseñar sus tableros con las ideas de dos autores que fundaron la visualización de datos para negocios: Edward Tufte y Stephen Few. Este capítulo enseña la relación datos-tinta, el adorno innecesario y el factor de mentira como idea, la jerarquía visual, los pequeños múltiplos y la prueba de los cinco segundos. Harás tres laboratorios y una práctica en el navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html.

El lunes 4 de enero de 2027, **Ricardo Benavides**, director general de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), abre el **tablero estratégico** (*strategic dashboard*) que le hizo **Tomás Quintero**, el analista de inteligencia de negocios (BI, *Business Intelligence*), y comenta sin enojo: «Lo miro un minuto y todavía no sé si vamos bien». **Marcela Bustos**, la gerenta comercial, es más directa sobre el suyo: «Tiene catorce gráficos y no sé por dónde empezar». Los datos están bien. Lo que falla es cómo se ven.

Tomás no cambia ninguna cifra. Cambia el diseño, con dos autores que le dieron reglas a este oficio: **Edward Tufte**, que fijó la idea de que un gráfico debe mostrar datos y nada más, y **Stephen Few**, que la llevó a los tableros de negocio. Este capítulo recorre lo que aprende, y lo que hace con los siete indicadores del tablero estratégico: ventas del mes (US$8,30 M), margen **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, resultado antes de intereses, impuestos, depreciación y amortización; 20 %), **OTIF** (*On Time In Full*, pedidos completos y a tiempo; 88 %), reclamos (2.400 por millón de cajas), **NPS** (*Net Promoter Score*, índice neto de recomendación) de cuentas clave (+18), clientes activos (200.000) y costo de material por caja (13,50 USD).

Todos los datos son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar. Lo que se dice de autores y de productos lleva su fuente. De los capítulos anteriores usamos el tablero estratégico y su pregunta ([capítulo 1](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html)) y la tarjeta con su comparación ([capítulo 2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html)). Más adelante, qué gráfico y qué color ([capítulo 11](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html)) y las trampas con el cálculo detallado del factor de mentira ([capítulo 12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html)).

## El cartel de la carretera: se lee a 100 kilómetros por hora o no sirve

Un cartel de carretera tiene un problema que ningún tablero tiene: el conductor pasa a 100 kilómetros por hora, unos 28 metros por segundo, y no puede detenerse a leer. Por eso el cartel dice una sola cosa («Curva, 40») con letras grandes, y no hay nada más. Nadie le agrega un degradado ni una foto del paisaje.

Un tablero está en la misma situación aunque no lo parezca. La persona lo mira entre dos reuniones, de pie, con una pregunta en la cabeza. Stephen Few define el tablero justamente así: «una presentación visual de la información más importante que se necesita para lograr uno o varios objetivos, consolidada y organizada en una sola pantalla para que la información pueda monitorearse **de un vistazo**» ([«Dashboard Confusion», 2004](https://www.perceptualedge.com/articles/ie/dashboard_confusion.pdf)). Y lo compara, igual que el capítulo 1, con el tablero de un automóvil.

De ahí sale el criterio de este capítulo: **un tablero se lee en cinco segundos o no cumple su trabajo**. No porque la gente sea impaciente, sino porque la memoria de trabajo es corta. Few lo explica en otro artículo: la memoria de corto plazo solo retiene de tres a siete trozos de información a la vez, y un diseño que la sobrecarga obliga al lector a ir y venir con la vista ([«Tapping the Power of Visual Perception», 2004](https://www.perceptualedge.com/articles/ie/visual_perception.pdf)).

*Diagrama: **El cartel y el tablero.** A la izquierda, un cartel de carretera con un solo mensaje en letras grandes, «Curva, 40 km/h», que se lee a 28 metros por segundo. A la derecha, la tarjeta de ventas del mes de Alimentos Ejemplo: el mensaje principal en grande (US$8,30 M) y el contexto pequeño debajo (97,6 % de la meta, atrasado, −1,2 % contra octubre, +4,5 % **interanual**, *year over year*). Los dos siguen el mismo principio: un mensaje principal grande, contexto pequeño y nada más.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-diagrama-1))

Edward Tufte publicó en 1983 *The Visual Display of Quantitative Information* (2.ª ed., 2001), el libro que dio nombre a casi todo lo que sigue ([Wikipedia: Edward Tufte](https://en.wikipedia.org/wiki/Edward_Tufte)). Few, que escribió *Information Dashboard Design* (2.ª ed., Analytics Press, 2013), es quien aplica esas ideas a una pantalla de negocio ([Perceptual Edge](https://www.perceptualedge.com/library.php)).

## Edward Tufte y la relación datos-tinta: quitar lo que no informa

Tufte inventó un modo de preguntarse qué sobra en un gráfico: contar la tinta. La **tinta de datos** (*data-ink*) es la que dibuja los datos: las barras, los puntos, las líneas. Todo el resto es tinta que no dice nada nuevo: bordes, sombras, rejillas, fondos, volumen. La **relación datos-tinta** (*data-ink ratio*) es la fracción de tinta total que se usa para mostrar datos ([Wikipedia: Misleading graph](https://en.wikipedia.org/wiki/Misleading_graph)):

> relación datos-tinta = tinta que muestra los datos ÷ tinta total del gráfico

Si el resultado es 100 %, todo lo dibujado es dato. Si es 30 %, siete de cada diez trazos compiten con el dato por la atención. La receta que propone Tufte es simple: borrar la tinta que no es dato y la **redundante** (la que repite lo que otro elemento ya dice). Lo dice con sus palabras: la decoración interior de un gráfico genera mucha tinta que no le dice nada nuevo al espectador; sea cual sea su causa, es tinta que no es dato o es tinta redundante, y a menudo es *chartjunk* ([Wikipedia: Chartjunk](https://en.wikipedia.org/wiki/Chartjunk)).

La figura anota un gráfico de barras de las ventas de noviembre por región, recargado a propósito, y cuenta su tinta con pesos inventados:

*Diagrama: **Relación datos-tinta anotada.** Un gráfico de barras de las ventas de noviembre de 2026 por región (Norte 3,32 M, Centro 2,91 M, Sur 2,08 M) con la meta de cada región, dibujado con degradado, marco grueso, rejilla densa, sombras y volumen 3D. A la derecha, el inventario con pesos ilustrativos: 56 puntos de tinta que informa (barras, marcas de meta, nombres y escala) y 110 de tinta que no informa. Relación datos-tinta: 56 ÷ 166 = 34 %. Sin adornos: 56 ÷ 56 = 100 %.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-diagrama-2))

Un matiz honesto, porque Tufte no es un dogma. Algunas investigaciones han encontrado que los gráficos con adornos se recuerdan mejor a largo plazo, aunque no se leen más rápido ([Wikipedia: Chartjunk, sección de investigación](https://en.wikipedia.org/wiki/Chartjunk)). Un gráfico de un folleto que quiere que lo recuerden es una cosa; un tablero que se mira cada semana para decidir es otra. Para un tablero, el criterio de Tufte es la mejor regla de partida. Y se aplica con juicio: un elemento redundante a veces ayuda (un valor escrito sobre la barra para quien no lee el eje), y entonces se queda.

> **Laboratorio interactivo: Quita tinta**
>
> Un gráfico de las ventas de noviembre de Alimentos Ejemplo por región, recargado con siete adornos: degradado, marco grueso, sombras, barras en 3D, rejilla densa, íconos decorativos y una leyenda para una sola serie. Desmarca los adornos de a uno y mira cómo sube la relación datos-tinta y baja el tiempo de lectura estimado. Después mide tu propia lectura con el cronómetro: primero con todo, luego con el gráfico limpio, y mira cuánto cambia el tiempo que te toma responder qué región vendió más.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-lab-1

**Con qué se hace.** Las herramientas de BI traen el recargado de fábrica y hay que apagarlo: en Power BI, Tableau o Data Studio (antes Looker Studio) se quitan las líneas de cuadrícula, los bordes y los fondos de cada visual; en Excel, con «Formato de gráfico» se borra la rejilla y el marco; en Grafana, los paneles pueden ser transparentes. Las plantillas de estilo (los *temas* de Power BI, por ejemplo, [documentación](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-report-themes)) permiten fijar esto una sola vez para todo el tablero.

## *Chartjunk* y el factor de mentira: cuando el dibujo exagera el dato

Tufte llamó **adorno innecesario** (*chartjunk*) a los elementos de un gráfico que no informan o que confunden: degradados, efectos 3D, ilustraciones que decoran, fondos con textura. Lo inventó en el libro de 1983 ([Wikipedia: Chartjunk](https://en.wikipedia.org/wiki/Chartjunk)). Casi siempre el adorno solo cuesta atención. Pero a veces va más lejos y **deforma** el dato.

Para medir ese daño, Tufte propone el **factor de mentira** (*lie factor*): el tamaño del efecto que muestra el dibujo dividido entre el tamaño del efecto que hay en los datos, donde «tamaño del efecto» es cuánto cambia el segundo valor respecto del primero ([Wikipedia: Misleading graph](https://en.wikipedia.org/wiki/Misleading_graph)). Un dibujo fiel da 1. Si da más de 1, exagera el cambio; si da menos, lo esconde.

Un ejemplo con las ventas de Alimentos Ejemplo. En octubre vendieron 8,40 M y en noviembre 8,30 M: una baja de 1,2 %. Si el gráfico de barras parte de cero, la barra de noviembre mide 1,2 % menos que la de octubre y el factor de mentira es 1,0. Si el eje se corta en 8,2, la barra de noviembre queda a la mitad de la de octubre: el dibujo muestra una baja de 50 % y el factor de mentira es 50 ÷ 1,2 = **42**. El dato dice que se vendió casi lo mismo y el dibujo grita que las ventas se derrumbaron. Nadie lo hizo para engañar: muchas herramientas cortan el eje solas para «aprovechar el espacio».

*Diagrama: **El factor de mentira, la idea.** Las ventas pasan de 8,40 M en octubre a 8,30 M en noviembre (−1,2 %). A la izquierda, barras desde cero: baja dibujada de 1,2 % y factor de mentira de 1,0. A la derecha, el eje cortado en 8,2: la barra de noviembre mide la mitad, baja dibujada de 50 % y factor de mentira de 42. La fórmula: tamaño del efecto en el dibujo ÷ tamaño del efecto en los datos.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-diagrama-3))

Aquí solo importa la idea: **la forma del gráfico no puede decir más que el dato**. El cálculo completo con tablas y todas las trampas que lo inflan (el eje cortado, la torta 3D, el doble eje, las áreas y volúmenes) están en el capítulo [12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html).

## Stephen Few y los tableros de un vistazo: una pantalla, lo importante primero

Few observa lo que pasa en las empresas: los tableros fracasan, dice, no por la tecnología sino por un mal diseño ([«Dashboard Design for Real-Time Situation Awareness»](https://www.perceptualedge.com/articles/Whitepapers/Dashboard_Design.pdf)). De sus textos salen tres reglas que Tomás adopta:

- **Una sola pantalla.** Un tablero que obliga a desplazarse o a cambiar de pestaña deja de ser de un vistazo, porque lo que no se ve junto no se compara. El tablero estratégico de Alimentos Ejemplo tiene siete indicadores y cabe sin desplazarse.
- **Lo más importante, primero.** En sus ejemplos, Few pone lo más importante en la posición más prominente de la pantalla: arriba a la izquierda (el mismo documento). La **tarjeta de indicador** (*KPI card*) de ventas del mes de Ricardo va ahí.
- **Sin «caramelo para los ojos».** Un tablero eficaz no está recargado ni decorado de forma que distraiga, y las instrucciones se ponen discretas, por ejemplo en una esquina (el mismo documento).

Few también diseñó el **gráfico de bala** (*bullet graph*) para reemplazar los medidores y velocímetros de los tableros: una barra lineal, sin adornos, que muestra una medida junto a su meta y otras medidas de comparación en poco espacio ([Perceptual Edge, especificación del gráfico de bala, 2013](https://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf)). El capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html) lo usó y el capítulo [12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html) explica por qué el velocímetro pierde.

## Jerarquía visual: tamaño, posición, contraste y agrupación que guían el ojo

La **jerarquía visual** (*visual hierarchy*) es el orden en que el ojo recorre la pantalla. No es magia: lo decide el diseño con cuatro palancas.

- **Tamaño.** Lo más importante, lo más grande. En el tablero de Ricardo, las ventas del mes ocupan el doble que cada una de las otras tarjetas.
- **Posición.** Se mira primero arriba y a la izquierda. El Nielsen Norman Group (NN/g) identificó en 2006 que, al leer una página web, las miradas se concentran arriba y a la izquierda, y las describió como un patrón en F ([NN/g, «F-Shaped Pattern of Reading on the Web»](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/)). Es un patrón de páginas de texto, no una ley de los tableros, pero sirve de guía.
- **Contraste.** Un color de énfasis para lo que pide acción. Few lo ilustra con un tablero donde el color se usa tan poco que los elementos que requieren atención se encuentran con solo buscar el rojo ([«Dashboard Design for Real-Time Situation Awareness»](https://www.perceptualedge.com/articles/Whitepapers/Dashboard_Design.pdf)). Si todo resalta, nada resalta. El OTIF en rojo (88 %, bajo el **umbral** (*threshold*) de 89 % de la ficha) es la única tarjeta con color.
- **Agrupación.** Lo relacionado va junto, con aire alrededor. Una línea de borde o un espacio en blanco bastan; un fondo de color para cada grupo es de más.

Few explica por qué estas palancas funcionan: el cerebro percibe ciertos atributos visuales básicos (como el color, la posición o el tamaño) sin esfuerzo consciente y de forma simultánea; a esa percepción la llama procesamiento preatentivo, y a esos atributos, atributos preatentivos (*preattentive attributes*) ([«Tapping the Power of Visual Perception»](https://www.perceptualedge.com/articles/ie/visual_perception.pdf)). Por eso un buen diseño hace que lo importante se vea antes de leerlo.

*Diagrama: **Jerarquía visual en el tablero estratégico rediseñado.** A la izquierda, un esquema del tablero de Ricardo: la tarjeta de ventas del mes, grande y arriba a la izquierda (1); la de OTIF, con el único color de énfasis, arriba a la derecha (2); y cinco tarjetas pequeñas agrupadas debajo (3). Los números muestran el recorrido del ojo. A la derecha, las cuatro palancas: tamaño, posición, contraste y agrupación.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-diagrama-4))

> **Laboratorio interactivo: Jerarquía visual**
>
> Las siete tarjetas del tablero estratégico de Alimentos Ejemplo, desordenadas a propósito: la primera es «Clientes activos», grande y resaltada, y «Ventas del mes» está al final y pequeña. Elige una tarjeta (con la lista o tocándola) y cámbiale el tamaño, la posición o el resalte. El mapa de calor muestra hacia dónde iría el ojo, según una regla sencilla. Busca la disposición en que «Ventas del mes» se lleve la mayor parte de la atención sin que otras tarjetas compitan.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-lab-2

**Con qué se hace.** Todas las herramientas de BI permiten cambiar tamaño y posición de cada visual arrastrando; el color de énfasis se fija con la paleta del tema, y la agrupación, con contenedores o espacios en blanco. Es una decisión de diseño, no de herramienta.

## Contexto y comparación en cada número, y los pequeños múltiplos

Un número sin comparación no dice nada (capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html)). Tufte lo resume con una pregunta que, según él, está en el centro del razonamiento cuantitativo: «¿Comparado con qué?» ([Wikipedia: Small multiple](https://en.wikipedia.org/wiki/Small_multiple)). Cada cifra de un tablero necesita su respuesta: la meta, el mes anterior o el año pasado. «8,30» no dice nada; «US$8,30 M, 97,6 % de la meta, −1,2 % contra octubre y +4,5 % contra noviembre de 2025» se entiende.

Cuando hay que comparar grupos (regiones, productos, plantas), Tufte recomienda los **pequeños múltiplos** (*small multiples*): una serie de gráficos pequeños y parecidos, con la misma escala y los mismos ejes, uno por grupo. Tufte los considera «la mejor solución de diseño» para un amplio rango de problemas de presentación de datos ([Wikipedia: Small multiple](https://en.wikipedia.org/wiki/Small_multiple)). Con escalas iguales, el ojo compara sin leer números.

*Diagrama: **Contexto y pequeños múltiplos.** Arriba, la misma cifra sin contexto («8,30») y con contexto (US$8,30 M, meta 8,5 M al 97,6 %, octubre 8,40 M, noviembre de 2025 7,94 M). Abajo, las ventas diarias de noviembre de 2026 en tres paneles con el mismo eje vertical, uno por región: Norte (3,32 M), Centro (2,91 M) y Sur (2,08 M). Con ejes iguales se ve de golpe que el Sur vende menos cada día, sin leer un solo número.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-diagrama-5))

La misma idea cierra el círculo con el **sparkline** (*sparkline*, línea mínima) de la tarjeta (capítulo 2): Tufte, que lo bautizó, lo definió como un gráfico «con muchos datos y de diseño simple, del tamaño de una palabra» ([Wikipedia: Sparkline](https://en.wikipedia.org/wiki/Sparkline)).

## La prueba de los cinco segundos y la lista de revisión de un tablero

¿Cómo sabe Tomás si su rediseño funciona? Con la **prueba de los cinco segundos** (*five-second test*), una técnica de usabilidad: se muestra el diseño cinco segundos a alguien que no lo conoce, se oculta y se le hacen preguntas de memoria. Lo que recuerda es lo que el diseño comunica de verdad ([guía de Lyssna sobre la prueba de cinco segundos](https://www.lyssna.com/guides/five-second-testing/)). Para un tablero sirven tres preguntas: ¿cómo vamos?, ¿qué está mal? y ¿qué hay que hacer? Si la persona no acierta, el problema es del diseño, no suyo.

> **Laboratorio interactivo: Cinco segundos**
>
> Mira el tablero de Alimentos Ejemplo durante cinco segundos (el contador corre en la pantalla) y, cuando se oculte, responde tres preguntas de memoria: cuánto se vendió en noviembre, si se cumplió la meta y qué indicador estaba en rojo. Prueba primero una versión y después la otra: los datos son los mismos, pero una tiene doce cifras con el mismo peso y la otra siete con jerarquía. Compara cuántas acertaste en cada una.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-lab-3

Con las ideas del capítulo, Tomás arma una **lista de revisión** de seis preguntas que usa antes de entregar cada tablero:

1. ¿Se sabe a quién le habla y qué decisión sostiene (capítulo 1)?
2. ¿Lo más importante está arriba a la izquierda y es lo más grande?
3. ¿Cada número trae su comparación: meta, mes anterior o año pasado?
4. ¿Toda la tinta informa? Nada de 3D, sombras ni rejillas densas.
5. ¿El color tiene propósito y va acompañado de texto? Un énfasis, nunca solo el color (el capítulo [11](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html) lo desarrolla, junto con la accesibilidad).
6. ¿Cabe en una pantalla y trae la fecha de corte de los datos?

*Diagrama: **La prueba de los cinco segundos y la lista de revisión.** A la izquierda, los cuatro pasos de la prueba: mostrar el tablero cinco segundos a alguien que no lo conoce, ocultarlo, preguntarle tres cosas (¿cómo vamos?, ¿qué está mal?, ¿qué hago?) y contar los aciertos para rediseñar lo que falló. A la derecha, las seis preguntas de la lista de revisión con su casilla.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-diagrama-6))

La lista es corta a propósito: cada pregunta se responde con un sí o un no en segundos. Una versión más larga, de ocho preguntas para revisar el tablero de otra persona con honestidad, está en el capítulo [12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html).

### Práctica (en el navegador): Revisa un tablero público: tres cosas que quitarías y tres que agregarías

Vas a mirar un tablero de ejemplo hecho con una herramienta de BI, sin registrarte, y a revisarlo con la lista de este capítulo. Abre la demostración pública de Grafana ([play.grafana.org](https://play.grafana.org)) y entra a un tablero de su lista de «Dashboards»; si prefieres otra herramienta, la galería «Viz of the Day» de Tableau Public ([public.tableau.com/app/discover](https://public.tableau.com/app/discover/viz-of-the-day)) se puede mirar sin cuenta.

1. Mira el tablero durante cinco segundos y apártate o minimiza la ventana. Escribe en un papel tres cosas que recuerdes.
2. Vuelve a mirarlo con calma y hazle una captura de pantalla (Windows: teclas Windows + Mayús + S; macOS: Cmd + Mayús + 4; Linux: la herramienta de captura de tu escritorio).
3. Recorre la lista de seis preguntas del capítulo y anota **tres elementos que quitarías** (adornos, rejillas, colores sin significado, información repetida) y **tres que agregarías** (una meta, una comparación, un título que diga la conclusión, la fecha de corte).
4. Si puedes, pídele a otra persona que haga el paso 1 con el mismo tablero y compara lo que recordó.

**Qué observar:** qué quitaste porque no informaba y qué faltaba para decidir. Fíjate si lo que recordaste en los cinco segundos era lo más importante del tablero o lo más llamativo, y si el tablero te decía quién debía mirarlo y qué decisión sostenía. Las herramientas de demostración muestran capacidades, no siempre buen diseño: es normal encontrar adornos.

> **Un caso real.** En enero de 1986, el transbordador espacial Challenger se accidentó después de un lanzamiento con mucho frío. El diseñador de información Edward Tufte ha sostenido que el accidente fue resultado de una mala comunicación y de explicaciones demasiado complicadas de los ingenieros, y que mostrar la relación entre la temperatura ambiente y la erosión de los anillos de sellado habría bastado para comunicar el peligro. Roger Boisjoly y otros lo discutieron: dijeron que los datos no eran tan simples ni estaban tan disponibles como Tufte afirma ([Wikipedia: accidente del Challenger](https://en.wikipedia.org/wiki/Space_Shuttle_Challenger_disaster)). Dos lecciones para un tablero. La primera, que cómo se presenta un dato puede pesar en una decisión grave. La segunda, que el diseño no arregla un dato que no se tiene: la claridad ayuda, pero no reemplaza tener la información correcta a tiempo.

> **En la práctica.** Tomás rediseña en enero de 2027 el tablero estratégico para Ricardo y el comercial para Marcela. Aplica la lista en este orden: decide la pregunta de cada pantalla, ordena por importancia, agrega la comparación a cada cifra, borra lo que no informa y fija el rojo para lo que pide acción. Después hace la prueba de los cinco segundos con tres personas de otras áreas y corrige lo que falló. Con qué se hace: el rediseño se hace en la misma herramienta de BI y los colores, tamaños y bordes se fijan en un tema para que todos los tableros luzcan igual; a veces se ayuda de un asistente de IA (inteligencia artificial, *AI*, *Artificial Intelligence*) para proponer el orden, y una persona lo revisa con la lista (capítulo [16](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html)).

La idea clave: **Todo elemento de un tablero compite por la atención: lo que no informa estorba.**

### Pruébate

- **¿Qué es la relación datos-tinta y cómo se calcula?**
  Respuesta: La fracción de la tinta total del gráfico que se usa para mostrar datos: tinta de datos ÷ tinta total. Si es 100 %, todo lo dibujado es dato; si es 34 %, dos de cada tres trazos no informan.
- **¿Qué es el *chartjunk* y por qué estorba?**
  Respuesta: Son los elementos del gráfico que no informan o confunden (degradados, 3D, adornos). Estorban porque compiten con el dato por la atención y, a veces, lo deforman.
- **Las ventas bajan de 8,40 M a 8,30 M (−1,2 %). Un gráfico con el eje cortado muestra una baja de 50 %. ¿Cuál es el factor de mentira?**
  Respuesta: 50 ÷ 1,2 = 42: el dibujo exagera el cambio 42 veces. Un dibujo fiel da 1.
- **¿Qué define Stephen Few como tablero?**
  Respuesta: Una presentación visual de la información más importante para lograr uno o varios objetivos, organizada en una sola pantalla para monitorearse de un vistazo.
- **¿Cuáles son las cuatro palancas de la jerarquía visual?**
  Respuesta: Tamaño, posición, contraste y agrupación: lo importante grande, arriba a la izquierda, con color de énfasis y lo relacionado junto.
- **¿Para qué sirven los pequeños múltiplos?**
  Respuesta: Para comparar grupos con gráficos pequeños que comparten escala y ejes, de modo que el ojo compara sin leer números.
- **¿En qué consiste la prueba de los cinco segundos?**
  Respuesta: En mostrar el tablero cinco segundos a alguien que no lo conoce, ocultarlo y hacerle preguntas de memoria (cómo vamos, qué está mal, qué hacer) para ver qué comunica de verdad.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Quién propuso la regla del «7 ± 2» sobre la memoria, y qué corrigió después Nelson Cowan?
   Pista: busca «Miller magical number seven Cowan magical number four».
2. Además del color, la posición y el tamaño, ¿qué otros atributos preatentivos existen (forma, orientación, movimiento) y cuáles se confunden entre sí?
   Pista: busca «preattentive attributes Healey».
3. ¿Qué dice la **psicología de la Gestalt** sobre la proximidad y la semejanza, y qué tiene que ver con agrupar tarjetas?
   Pista: busca «principios de la Gestalt proximidad semejanza».
4. ¿Qué es un **mapa de calor de atención** (*eye tracking*) y cómo se hace un estudio de seguimiento ocular?
   Pista: busca «eye tracking heatmap usability».
5. ¿Quién fue **Edward Tufte**, además de escritor, y por qué se lo cita tanto en el diseño de información?
   Pista: busca «Edward Tufte Yale Graphics Press».

### Para saber más

- [Stephen Few: «Dashboard Confusion» (2004), qué es un tablero](https://www.perceptualedge.com/articles/ie/dashboard_confusion.pdf) · lectura
- [Stephen Few: «Dashboard Design for Real-Time Situation Awareness»](https://www.perceptualedge.com/articles/Whitepapers/Dashboard_Design.pdf) · lectura
- [Stephen Few: «Tapping the Power of Visual Perception» (2004)](https://www.perceptualedge.com/articles/ie/visual_perception.pdf) · lectura
- [Perceptual Edge: especificación del gráfico de bala](https://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf) · referencia
- [Wikipedia: Edward Tufte](https://en.wikipedia.org/wiki/Edward_Tufte) · lectura
- [Wikipedia: Chartjunk](https://en.wikipedia.org/wiki/Chartjunk) · lectura
- [NN/g: el patrón de lectura en F](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/) · lectura
- [Anatomía de una página web: tipografía, color e íconos](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html) · curso
