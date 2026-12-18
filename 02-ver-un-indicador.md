---
titulo: "Ver un indicador: valor, meta, periodo anterior y año pasado"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 02 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ver un indicador: valor, meta, periodo anterior y año pasado

*El martes 1 de diciembre de 2026, Tomás Quintero publica la tarjeta de ventas con el cierre de noviembre: US$8,30 M. A los diez minutos, Valeria Saavedra, la directora financiera de Alimentos Ejemplo, le escribe una sola palabra: «¿Y?». Tiene razón: una cifra sola no dice si fue un buen mes. Este capítulo enseña los cuatro puntos de comparación que le dan sentido (la meta, el periodo anterior, el mismo periodo del año pasado y la historia), cómo se calculan las variaciones sin confundir un porcentaje con un punto porcentual, y cómo se dibujan en una tarjeta de indicador, un sparkline, un gráfico de bala y un semáforo. Harás tres laboratorios y una práctica con pandas y matplotlib.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html.

Es el martes 1 de diciembre de 2026, ocho de la mañana. **Tomás Quintero**, analista de inteligencia de negocios (BI, *Business Intelligence*) de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados), terminó anoche el cierre de noviembre y publicó en el tablero de ventas una tarjeta con un número grande: **US$8,30 M**. Diez minutos después le llega un mensaje de **Valeria Saavedra**, la directora financiera: «¿Y?».

Valeria tiene razón. Ella no sabe si 8,30 millones es un buen mes o un mal mes. Para saberlo tendría que recordar la meta (8,5 millones), lo que se vendió en octubre y lo que se vendió hace un año, hacer las restas de cabeza y decidir. Casi nadie lo hace: mira el número, asiente y sigue. Tomás decide entonces tres cosas antes de volver a publicar: **qué comparaciones poner junto al número**, **cómo mostrar las diferencias** sin que un porcentaje se confunda con otro, y **qué gráficos pequeños** caben en la tarjeta sin convertirla en un cartel.

Este capítulo sigue ese arreglo. Los datos son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar. Las marcas de software son ejemplos públicos del mercado, no recomendaciones. Los datos del curso están publicados en [`ventas-mensuales.csv`](https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-mensuales.csv), que usarás en la práctica.

## Una cifra sola no dice nada: contra la meta, contra el mes pasado y contra el mismo mes del año pasado

> **Imagínalo así.** El kilo de tomates. Si te dicen «los tomates están a US$1,20 el kilo», no sabes si es caro o barato. Para decidir si compras, tu cabeza hace cuatro comparaciones sin que te des cuenta: **contra lo que estás dispuesto a pagar** (tu meta: «hasta US$1,00»), **contra lo que pagaste la semana pasada**, **contra lo que pagabas en esta misma época el año pasado** (porque en verano siempre están más baratos) y **contra lo que suelen costar** (si siempre cuestan 1,20, no hay novedad; si venían a 0,80, algo pasó). Cada comparación responde una pregunta distinta, y la cifra sola no responde ninguna.

Un indicador es, como se vio en «Definir indicadores», una cifra con una referencia y una decisión (capítulo [1](https://aaramirez.github.io/definicion-de-indicadores/01-de-la-cifra-al-indicador.html)). En un tablero, la referencia se pone **al lado del número**, y suele ser una de estas cuatro:

- **Contra la meta** (*target*): «¿cumplí lo que me propuse?». Es la comparación que más pesa en una decisión, porque es la única que dice si hay que actuar. En noviembre, 8,30 ÷ 8,5 = **97,6 %**: faltaron US$0,20 M para la meta.
- **Contra el periodo anterior** (**mes contra mes**, *month over month*, MoM): «¿voy mejor o peor que hace poco?». Octubre vendió 8,40 M, así que noviembre fue **−1,2 %**. Detecta cambios recientes, pero se ve afectada por la temporada.
- **Contra el mismo periodo del año anterior** (**interanual**, *year over year*, YoY): «¿voy mejor o peor que en la misma época?». Noviembre de 2025 vendió 7,94 M, así que noviembre de 2026 fue **+4,5 %**. Quita el efecto de la temporada, pero arrastra lo que pasó el año pasado.
- **Contra su historia**: «¿es un valor normal para este indicador?». Se muestra con una línea pequeña, el *sparkline* (más abajo), que deja ver los últimos 12 o 13 meses de un vistazo.

Mira lo que pasó con noviembre: las tres primeras comparaciones **no dicen lo mismo**. Contra la meta, el mes quedó por debajo; contra octubre, bajó; contra el año pasado, creció. Los tres números son ciertos, y la conclusión depende de a cuál le pongas más atención. Por eso un tablero bien hecho muestra la **comparación que sostiene la decisión** y deja las otras en segundo plano (la meta, en primer lugar, para quien debe cumplirla). Y por eso el «¿y?» de Valeria no se contesta con un número más, sino con la comparación correcta.

*Diagrama: **Una cifra y sus cuatro puntos de comparación.** En el centro, las ventas de noviembre de 2026: US$8,30 M. De ahí salen cuatro flechas, cada una con la pregunta que responde. Contra la meta de 8,5 M: «¿cumplí?», 97,6 %, faltaron 0,20 M. Contra octubre, 8,40 M: «¿voy mejor que hace poco?», menos 1,2 %. Contra noviembre de 2025, 7,94 M: «¿mejor que en la misma época?», más 4,5 %. Contra la historia de 13 meses: «¿es un valor normal?», dibujada con un sparkline. Una franja inferior avisa que las tres primeras no coinciden en la conclusión y que el tablero debe decir cuál sostiene la decisión.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-diagrama-1))

## Variación absoluta y porcentual, y los puntos porcentuales cuando el indicador ya es un porcentaje

Comparar es restar y, casi siempre, dividir. Hay tres formas de decir «cuánto cambió», y cada una responde algo distinto.

- La **variación absoluta** (*absolute change*) es la resta, en las unidades del indicador: valor nuevo − valor de referencia. Ventas: 8,30 − 8,40 = **−0,10 M**, es decir, 100 mil dólares menos que en octubre. Dice cuánto, en dinero, cajas o pedidos.
- La **variación porcentual** (*percentage change*) es esa resta dividida entre la referencia: lo que cambió, medido contra de dónde se partió. Ventas: −0,10 ÷ 8,40 = **−1,2 %**. Dice cuánto cambió en proporción, y permite comparar cosas de tamaño distinto: 100 mil dólares es mucho para una región pequeña y poco para toda la empresa.
- El **punto porcentual** (**pp**, *percentage point*) es la variación absoluta de un indicador que **ya es un porcentaje**. Si el OTIF (*On Time In Full*, pedidos completos a tiempo) sube de 88 % a 92 %, la resta es **+4 pp**, no «+4 %». Esos 4 pp, en variación porcentual, son 4 ÷ 88 = +4,5 %. Son dos formas de decir lo mismo, y no son lo mismo.

La confusión entre ambos produce frases ambiguas que aparecen en los tableros todos los días. Con un par de ejemplos de Alimentos Ejemplo:

| Indicador | De | A | Variación en pp | Variación porcentual |
|---|---|---|---|---|
| OTIF | 88 % | 92 % | **+4 pp** | +4,5 % |
| Margen EBITDA | 20 % | 22 % | **+2 pp** | +10 % |
| Quiebre de stock (% de líneas pedidas) | 4,0 % | 2,0 % | **−2 pp** | −50 % |

«El quiebre de stock bajó 50 %» y «bajó 2 puntos» describen el mismo hecho, y el primero suena a catástrofe resuelta mientras el segundo suena a una mejora. Si quien lee no sabe cuál es cuál, entiende lo que no es. La regla del tablero: **si el indicador es un porcentaje, la variación se escribe en pp** y, si se agrega la porcentual, se aclara («−2 pp, es decir, la mitad»).

Hay dos cuidados más con la variación porcentual. Primero, **depende de la base**: pasar de 100 a 50 es −50 %, pero para volver de 50 a 100 hay que subir +100 %. Por eso una caída grande y su recuperación nunca «se compensan» en porcentajes. Segundo, **con bases muy pequeñas un porcentaje se dispara**: un producto que pasa de 10 a 30 cajas vendidas crece +200 % y apenas mueve el negocio. Cuando la base es pequeña, conviene mostrar la absoluta primero.

*Diagrama: **Tres formas de decir cuánto cambió.** Tres filas. Ventas, de 8,40 M a 8,30 M: variación absoluta, menos 0,10 M; porcentual, menos 1,2 por ciento; en puntos porcentuales no aplica porque no es un porcentaje. OTIF, de 88 por ciento a 92 por ciento: absoluta y en puntos, más 4 pp; porcentual, más 4,5 por ciento (4 entre 88). Quiebre de stock, de 4,0 por ciento a 2,0 por ciento: menos 2 pp; porcentual, menos 50 por ciento. Una nota marca la regla: si el indicador ya es un porcentaje, la variación se escribe en pp y, si se agrega la porcentual, se aclara.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-diagrama-2))

## La tarjeta de KPI (*Key Performance Indicator*, indicador clave de desempeño): valor, comparación y flecha, sin adornos

Con la meta y las comparaciones decididas, Tomás rediseña la tarjeta. Una **tarjeta de indicador** (*KPI card*) es un recuadro que muestra un solo indicador con lo mínimo para leerlo: un **título** (qué se mide y de qué periodo), el **valor** en grande, la **comparación** principal con su **flecha** y su palabra («cumplida», «atrasada»), dos o tres comparaciones más pequeñas y, a veces, un *sparkline* y la **fecha de corte** (*cutoff date*, hasta cuándo llegan los datos). La nueva tarjeta de ventas dice:

- Título: «Ventas del mes · noviembre 2026».
- Valor: **US$8,30 M**.
- Comparación principal: «97,6 % de la meta (US$8,5 M)» y el estado: amarillo, con la palabra «Atrasado» (el semáforo de ritmo del [capítulo 3](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html): de 95 % a menos de 100 %; como el mes ya cerró, puede añadirse «meta no cumplida»).
- Comparaciones secundarias: ▼ −1,2 % contra octubre; ▲ +4,5 % contra noviembre de 2025.
- Sparkline de 13 meses y «Datos al 30-11-2026».

Tres reglas la mantienen limpia. **La flecha indica la dirección, no si es bueno o malo**: una flecha hacia abajo en los reclamos es una buena noticia, y por eso el color y la palabra («mejor», «peor») deben decir el juicio. **Un solo juicio principal**: si cada comparación tiene su propio color, la tarjeta se parece a un árbol de Navidad. **Nada de decoración**: sin bordes gruesos, sombras ni fondos degradados, que ocupan atención sin informar (el [capítulo 10](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html) lo explica con Tufte).

*Diagrama: **Anatomía de una tarjeta de indicador.** La tarjeta de ventas de noviembre en el centro, con siete llamadas numeradas. 1: el título, «Ventas del mes · noviembre 2026». 2: el valor, US$8,30 M, lo más grande de la tarjeta. 3: la comparación principal contra la meta, 97,6 % de 8,5 M, con el estado «Atrasado» escrito además del color amarillo. 4: las dos comparaciones secundarias, menos 1,2 % contra octubre y más 4,5 % contra noviembre de 2025, con su flecha. 5: el sparkline de 13 meses con el último punto marcado. 6: la fecha de corte, «Datos al 30-11-2026». 7: lo que no lleva: bordes gruesos, sombras ni fondo degradado.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-diagrama-3))

> **Laboratorio interactivo: Tarjeta de KPI**
>
> Cambia el valor, la meta y las comparaciones de las ventas de Alimentos Ejemplo (o pasa a otro indicador: uno que se quiere subir y uno que se quiere bajar) y mira cómo cambian la flecha, el color y el texto. Alterna entre variación absoluta y porcentual, y mira en el OTIF cuándo un cambio se dice en pp. Verás que dos comparaciones del mismo número pueden decirte «mejor» y «peor» a la vez.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-lab-1

### Con qué se hace hoy

La tarjeta es el elemento más repetido de las herramientas de BI. En **Power BI**, el visual de KPI pide una medida base, un valor objetivo y un umbral ([documentación de Microsoft](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-kpi)). En **Grafana**, el panel *stat* muestra el último valor, el cambio en porcentaje y un *sparkline* de fondo ([documentación de Grafana](https://grafana.com/docs/grafana/latest/panels-visualizations/visualizations/stat/)). Tableau, Data Studio (antes Looker Studio), Metabase y Apache Superset tienen sus equivalentes, y en una hoja de cálculo se arma con celdas y formato condicional. Los capítulos [14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html) y [15](https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html) las comparan y construyen una a mano. Un asistente de inteligencia artificial (IA, *Artificial Intelligence*) puede dibujar la tarjeta en segundos, pero **la meta, el periodo de comparación y qué significa «bueno» los tiene que decidir una persona** (capítulo 16).

## *Sparkline*: la línea mínima que muestra la historia dentro de la tarjeta

Un **sparkline** (*sparkline*, línea mínima) es un gráfico de líneas muy pequeño, sin ejes ni números, que cabe dentro de una tarjeta, de una celda o de una frase. Edward Tufte, un autor de referencia sobre el diseño de la información, popularizó el término en 2006 en su libro *Beautiful Evidence*, y lo describió como un gráfico «denso en datos, simple en diseño y del tamaño de una palabra» (así lo recoge la [entrada de Wikipedia sobre *sparkline*](https://en.wikipedia.org/wiki/Sparkline)). Su valor no está en leer un número exacto, sino en ver **la forma**: si sube, si baja, si tiene temporada, si el último punto es raro.

El sparkline de la tarjeta de ventas muestra 13 meses, de noviembre de 2025 a noviembre de 2026. ¿Por qué 13 y no 12? Porque así el primer punto es el mismo mes del año anterior y el ojo puede comparar los dos extremos. Lo que se ve: un pico altísimo en diciembre de 2025 (10,20 M), una caída en enero y febrero (7,55 y 7,30 M) y desde marzo una meseta alrededor de 8 a 8,5 M. El último punto, el de noviembre, se marca con un círculo. Eso responde la pregunta de la historia: **noviembre está dentro de lo habitual de 2026**.

Cuatro reglas para un buen sparkline:

- **Sin ejes ni cuadrícula**, pero con el **último punto marcado** (y, si ayuda, el máximo y el mínimo).
- **Misma escala vertical en una familia de tarjetas** que se comparan entre sí; con escalas distintas, una variación pequeña se ve como un terremoto.
- **Altura y ancho proporcionados**: ni una raya plana ni un pico vertical; en la tarjeta ocupa el ancho y unos 30 a 40 píxeles de alto.
- **Un solo tramo de tiempo, el mismo en todas las tarjetas**: 13 meses aquí, o las últimas 8 semanas en un tablero táctico.

Las hojas de cálculo lo tienen incorporado: Google Sheets con la función [`SPARKLINE`](https://support.google.com/docs/answer/3093289) y Excel con sus «minigráficos», y Grafana lo trae en el panel *stat* (visto arriba). El [capítulo 5](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html) enseña a suavizar esa línea para ver la **tendencia** (*trend*).

## *Bullet chart* (gráfico de bala): la alternativa honesta al velocímetro

El **velocímetro** (*gauge*) es el reloj semicircular con una aguja y tres zonas de colores. Es el gráfico más pedido en los tableros y uno de los peores para un indicador de negocio. Stephen Few, el creador del [*bullet graph*](https://en.wikipedia.org/wiki/Bullet_graph) (**gráfico de bala**, *bullet chart* o *bullet graph*), lo diseñó como reemplazo, por tres defectos de los medidores y velocímetros: muestran muy poca información, ocupan demasiado espacio y se llenan de decoración inútil. La [especificación oficial](https://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf) (Perceptual Edge, de 2006 a 2013; última revisión de octubre de 2013) describe cinco componentes:

1. **Un rótulo** que nombra la medida.
2. **Una escala lineal** con marcas.
3. **La medida principal**: una **barra** delgada (un tercio del alto del recuadro), que normalmente parte de cero.
4. **Una o dos medidas de comparación**: una **línea perpendicular** corta, por ejemplo la meta o el año pasado.
5. **De dos a cinco rangos de fondo** que declaran lo bueno y lo malo; se pintan con **intensidades de un solo color** (de oscuro a claro), de modo que los distinga también quien no ve los colores.

Para las ventas de noviembre, el bullet se lee de izquierda a derecha: la barra llega a 8,30; la raya vertical está en 8,5 (la meta); la barra no la alcanza y se queda en el rango intermedio, «atrasado». Todo en una franja de 40 píxeles de alto y 500 de ancho, contra un velocímetro, que ocupa más del doble de espacio. Y en un bullet se pueden **apilar** cuatro o seis indicadores, uno bajo otro, con la misma escala de lectura, cosa que no se hace con velocímetros sin que parezcan un tablero de avión.

*Diagrama: **El bullet chart anotado.** Un gráfico de bala horizontal con las ventas de noviembre de 2026 en una escala de 0 a 10 millones de dólares. Fondo: tres rangos en intensidades de gris, de oscuro a claro: menos de 8,075 M (por debajo del 95 % de la meta), de 8,075 a 8,5 M (atrasado) y de 8,5 a 10 M (meta cumplida). Una barra negra delgada llega a 8,30 M. Una raya vertical marca la meta de 8,5 M y otra más suave el año pasado, 7,94 M. Cinco llamadas señalan: rótulo, escala, medida principal, medida de comparación y rangos. Al lado, el velocímetro del mismo dato, con su aguja y sus tres zonas de color, ocupa más del doble de espacio y no tiene dónde poner la comparación con el año pasado.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-diagrama-4))

El velocímetro no es inútil en todo: sirve cuando un valor oscila y hay que ver «cuánto falta para el límite», como la temperatura de una cámara de frío. Para metas de negocio, que es lo que Valeria pregunta, el bullet es más honesto y más pequeño. El [capítulo 12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html) vuelve sobre el velocímetro como una de las trampas.

> **Laboratorio interactivo: Velocímetro contra bullet chart**
>
> El mismo indicador dibujado dos veces: como velocímetro y como gráfico de bala. Cambia el valor y la meta y mira cuál deja ver mejor la distancia a la meta y el rango. Con el botón de reto, los números se esconden: estima el valor con cada gráfico y comprueba cuál te acercó más. Al final, pasa a cuatro indicadores a la vez y mira cuánto espacio ocupa cada diseño.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-lab-3

## Semáforos bien hechos: umbrales acordados, indicadores que se quieren subir y los que se quieren bajar, y qué hacer con el amarillo

El **semáforo** (*RAG status*, de *Red, Amber, Green*; *traffic light*) pinta un indicador de verde, amarillo o rojo para que se lea en un segundo. Es potente y por eso se abusa de él. Tres condiciones lo mantienen honesto.

**1. Umbrales acordados.** Un **umbral** (*threshold*) es el valor donde cambia el color. Si cada tablero lo escribe a su manera, el mismo OTIF es rojo para Federico y amarillo para Marcela. Los umbrales se acuerdan **una vez**, se escriben en la ficha del indicador y se aplican en todas partes. Cómo se calculan (con la variación natural del indicador, para que el rojo no aparezca por azar) es tema del [capítulo 9 de «Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/09-metas-y-umbrales.html); este curso solo **muestra** los colores. Para el OTIF de Alimentos Ejemplo, el ejemplo usa verde desde 92 %, amarillo de 89 % a menos de 92 % y rojo por debajo de 89 %; son cifras ilustrativas, porque la ficha del OTIF se escribe en enero de 2027 (capítulo 13).

**2. La polaridad.** La **polaridad** (*polarity*) dice si el indicador es mejor cuando sube o cuando baja. El OTIF y las ventas se quieren **subir**; los reclamos por millón de cajas, el quiebre de stock y el costo de material por caja se quieren **bajar**. Un semáforo que ignora la polaridad pinta de verde a quien empeoró. En el laboratorio verás el error: con la polaridad apagada, los reclamos de 2.400 por millón de cajas aparecen en verde.

**3. Qué hacer con el amarillo.** El rojo se atiende y el verde se olvida; el amarillo es el color problemático. Tiene que significar algo concreto: «bajo la meta, pero dentro de lo normal: mirar la tendencia; si dos periodos seguidos, escalar». Un amarillo permanente se vuelve invisible. Y el semáforo siempre lleva **texto además del color** («Rojo: por debajo de 89 %»), porque hay lectores que no distinguen bien el rojo del verde (el [capítulo 11](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html) lo trata). Una última regla: un tablero en que todo es verde o todo es rojo no informa; si pasa, los umbrales están mal puestos.

*Diagrama: **Dos indicadores, dos polaridades.** Dos reglas horizontales. Arriba, el OTIF, que se quiere subir: de izquierda a derecha, rojo por debajo de 89 %, amarillo de 89 % a menos de 92 % y verde desde 92 %; el valor 88 % cae en rojo. Abajo, los reclamos por millón de cajas, que se quieren bajar: de izquierda a derecha, verde hasta 2.000, amarillo de 2.000 a 2.600 y rojo por encima de 2.600; el valor 2.400 cae en amarillo. Debajo de cada regla, el texto que acompaña al color: «Rojo: por debajo de 89 %» y «Amarillo: mirar la tendencia». Una nota advierte que, con la polaridad al revés, los 2.400 reclamos se verían verdes.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-diagrama-5))

> **Laboratorio interactivo: Semáforo con umbrales**
>
> Tres indicadores de Alimentos Ejemplo: uno que se quiere subir (OTIF) y dos que se quieren bajar (reclamos por millón de cajas y costo de material por caja). Mueve los umbrales verde y rojo de cada uno, o prueba los juegos «exigentes», «acordados» y «flojos», y cuenta cuántos cambian de color con el mismo dato. Activa «ignorar la polaridad» para ver el error clásico.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-lab-2

## Interanual contra mes anterior: cuándo cada comparación engaña

Las dos comparaciones con el tiempo, MoM e YoY, tienen un punto ciego cada una.

**El mes anterior engaña cuando hay temporada** (**estacionalidad**, *seasonality*: lo que se repite igual cada año). Diciembre de 2025 vendió 10,20 M y enero de 2026, 7,55 M: una variación mes contra mes de **−26,0 %**. Ninguna alarma debería sonar, porque todos los años diciembre es el mes alto y enero vuelve a la normalidad. Si la tarjeta de enero muestra una flecha roja de −26 %, el comité pierde una reunión en explicar lo que ya se sabe. Y al revés: un octubre que «sube 12 %» contra septiembre puede ser solo la temporada. Contra el mes anterior se comparan bien los indicadores **sin temporada** (la tasa de reclamos, por ejemplo) y los periodos muy cortos.

**El año pasado engaña cuando el calendario o la base cambian.** Noviembre de 2026 tuvo 21 **días hábiles** (*business days*, los de trabajo, sin fines de semana ni feriados); noviembre de 2025, 20. Un día más de trabajo hace subir las ventas sin que nada haya mejorado. Si se divide cada mes por sus días hábiles (una cuenta sencilla, que el [capítulo 4](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html) afina), noviembre de 2026 vendió unos US$395 mil por día hábil y noviembre de 2025, US$397 mil: el **+4,5 % interanual** se vuelve **−0,4 %**. Una buena parte del crecimiento que mostraba la tarjeta era un día más en el calendario. Hay una segunda trampa: la **base anormal**. En agosto de 2026 la línea de pastas estuvo parada dos semanas y las ventas bajaron cerca de 10 % en ese tramo; si en agosto de 2027 todo vuelve a la normalidad, el interanual de ese mes se verá inflado por un año pasado malo, y nadie habrá hecho nada mejor. Y una tercera: **cambió la definición**. Si «cliente activo» se cuenta distinto desde enero, el interanual compara dos cosas que no son iguales.

| Comparación | Cuándo sirve | Cuándo engaña |
|---|---|---|
| Contra la **meta** | Siempre que la meta esté bien puesta y repartida en el tiempo | Si la meta se reparte parejo por día (capítulo 3) o se fijó sin mirar el calendario |
| Contra el **mes anterior** | Indicadores sin temporada; periodos cortos | Diciembre contra enero; cualquier mes con temporada |
| Contra el **año pasado** | Indicadores con temporada | Días hábiles distintos; un año pasado anormal; cambio de definición |
| Contra la **historia** | Para ver si el valor es habitual | Con pocos puntos o con un cambio de régimen (capítulo 7) |

La regla práctica: **muestra el año pasado en los indicadores con temporada, el mes anterior en los que no la tienen, y en los dos casos di cuál es la base** («+4,5 % contra nov. 2025, que tuvo un día hábil menos»). Si hay mucha temporada, el [capítulo 5](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html) enseña a **desestacionalizar** (*seasonal adjustment*, quitar el efecto de la temporada) para que enero y diciembre se comparen en igualdad.

*Diagrama: **Cuándo engaña cada comparación.** Arriba, la serie mensual de ventas de diciembre de 2025 a noviembre de 2026 como línea, con un pico en diciembre. Una flecha roja de diciembre a enero marca «mes contra mes: menos 26,0 por ciento», con la nota «es la temporada, no una caída». Abajo, dos barras de noviembre. Noviembre de 2025: 7,94 M con 20 días hábiles, 397 mil por día hábil. Noviembre de 2026: 8,30 M con 21 días hábiles, 395 mil por día hábil. Entre las barras: «interanual: más 4,5 por ciento; por día hábil: menos 0,4 por ciento».* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-diagrama-6))

### Práctica (en la terminal): Dibuja la tarjeta de KPI con sparkline de las ventas de noviembre

Vas a calcular las tres comparaciones de las ventas de noviembre de 2026 y a dibujar la tarjeta con pandas y matplotlib. Necesitas Python 3.9 o posterior ([programacion-python](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html) explica los entornos virtuales y `pip`). Un **entorno virtual** (*virtual environment*) es una carpeta aislada con sus propias bibliotecas, para no tocar el Python del sistema. Crea una carpeta de trabajo y, dentro, el entorno:

```
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install pandas matplotlib

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pandas matplotlib
```

Guarda este programa como `tarjeta.py`. Lee los datos publicados del curso (sin descargar nada a mano) y guarda la tarjeta en `tarjeta.png`:

```
import pandas as pd
import matplotlib.pyplot as plt

URL = "https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-mensuales.csv"
d = pd.read_csv(URL).set_index("mes")

mes, anterior, mismo_mes = "2026-11", "2026-10", "2025-11"
valor = d.loc[mes, "ventas_usd"]
meta = d.loc[mes, "meta_usd"]
oct_ = d.loc[anterior, "ventas_usd"]
ano = d.loc[mismo_mes, "ventas_usd"]

print(f"Ventas {mes}: US${valor / 1e6:.2f} M")
for nombre, ref in [("meta", meta), ("mes anterior", oct_), ("año pasado", ano)]:
    print(f"  contra {nombre}: {valor - ref:+,.0f} USD ({valor / ref - 1:+.1%})")

# La misma comparación, por día hábil
por_dia = d["ventas_usd"] / d["dias_habiles"]
print(f"Por día hábil: {por_dia[mes]:,.0f} (nov. 2026), {por_dia[anterior]:,.0f} (oct.), {por_dia[mismo_mes]:,.0f} (nov. 2025)")
print(f"  contra octubre: {por_dia[mes] / por_dia[anterior] - 1:+.1%}; contra nov. 2025: {por_dia[mes] / por_dia[mismo_mes] - 1:+.1%}")

# Sparkline: 13 meses, de noviembre de 2025 a noviembre de 2026
serie = d.loc["2025-11":"2026-11", "ventas_usd"] / 1e6

fig, ax = plt.subplots(figsize=(4, 2.4))
ax.axis("off")
ax.text(0, 1.0, "Ventas del mes · noviembre 2026", fontsize=10, color="#56607a", va="top", transform=ax.transAxes)
ax.text(0, 0.78, f"US${valor / 1e6:.2f} M", fontsize=26, weight="bold", color="#172036", va="top", transform=ax.transAxes)
ax.text(0, 0.48, f"{valor / meta:.1%} de la meta (US${meta / 1e6:.1f} M)", fontsize=10, color="#172036", va="top", transform=ax.transAxes)

def flecha(x):
    return "▲" if x > 0 else "▼"

m1, m2 = valor / oct_ - 1, valor / ano - 1
ax.text(0, 0.36, f"{flecha(m1)} {m1:+.1%} vs octubre   {flecha(m2)} {m2:+.1%} vs nov. 2025", fontsize=9, color="#56607a", va="top", transform=ax.transAxes)

sp = fig.add_axes([0.05, 0.04, 0.9, 0.26])
sp.plot(range(len(serie)), serie.values, color="#2a4fd6", linewidth=1.5)
sp.scatter([len(serie) - 1], [serie.values[-1]], color="#d4492f", zorder=3)
sp.axis("off")

fig.savefig("tarjeta.png", dpi=150, bbox_inches="tight")
print("Guardado: tarjeta.png")
```

Ejecútalo y abre `tarjeta.png`:

```
python tarjeta.py
```

1. Compara las tres líneas de «contra…» con las del texto (Python escribe el punto decimal en lugar de la coma).
2. Cambia `mes`, `anterior` y `mismo_mes` a `"2026-10"`, `"2026-09"` y `"2025-10"`, y vuelve a correrlo.
3. Cambia `figsize` a `(2, 1.2)` y mira qué se pierde de la tarjeta al achicarla.

**Qué observar:** el mismo dato se lee distinto según la comparación: contra la meta, −2,4 % (−200.000 dólares); contra octubre, −1,2 %; contra noviembre de 2025, +4,5 %. La comparación que pongas en el titular de la tarjeta marca el tono, y la que debería sostener la decisión es la meta. Mira también las líneas por día hábil: contra octubre sube +3,5 % y contra noviembre de 2025 baja −0,4 %, porque los meses tuvieron 22, 21 y 20 días hábiles; el interanual positivo se debe en buena parte a un día más. Y en el sparkline, el pico de diciembre de 2025 domina la escala y aplasta el resto: con 13 puntos, la temporada manda sobre el detalle.

### La tarjeta de Tomás, terminada

Tomás vuelve a publicar la tarjeta a las nueve y cuarto. Valeria no escribe «¿y?»: escribe «Atrasado, pero cerca. ¿Qué pasó con la última semana?». Esa pregunta, sobre el ritmo del mes, se contesta con las cuentas de ritmo del [capítulo 3](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html), sin que importe en qué orden se lean los capítulos. Y **Marcela Bustos**, la gerenta comercial, mira la misma tarjeta y pregunta: «el interanual es bueno, pero ¿y por día hábil?». Es la señal de que la tarjeta ya hace su trabajo: **deja de contestar «cuánto» y empieza a provocar «por qué»**.

La idea clave: **Un indicador se lee contra algo: la meta, su pasado reciente y el mismo periodo del año anterior; sin comparación es solo una cifra.**

### Pruébate

- **¿Cuáles son los cuatro puntos de comparación que dan sentido a una cifra?**
  Respuesta: La meta, el periodo anterior (mes contra mes), el mismo periodo del año anterior (interanual) y su historia, que se muestra con un sparkline.
- **Las ventas de noviembre fueron 8,30 M, la meta 8,5 M, octubre 8,40 M y noviembre de 2025 7,94 M. ¿Cuánto es cada variación?**
  Respuesta: Contra la meta, −0,20 M (97,6 % de la meta, −2,4 %); contra octubre, −0,10 M, −1,2 %; contra noviembre de 2025, +0,36 M, +4,5 %.
- **El OTIF sube de 88 % a 92 %. ¿Cuál es la variación en pp y cuál la porcentual?**
  Respuesta: +4 pp (92 − 88) y +4,5 % (4 ÷ 88).
- **¿Por qué la flecha de una tarjeta no basta para decir si algo está bien?**
  Respuesta: Porque la flecha da la dirección, no el juicio: una flecha hacia abajo en los reclamos es una buena noticia. El juicio lo dan el color, la palabra y la polaridad del indicador.
- **¿Qué pone un bullet chart que no pone un velocímetro?**
  Respuesta: Una escala lineal, la comparación (meta o año pasado) como una raya, y rangos de fondo; todo en una franja pequeña y apilable con otros indicadores.
- **¿Qué es la polaridad y qué pasa si el semáforo la ignora?**
  Respuesta: Es si el indicador es mejor cuando sube o cuando baja; si se ignora, un indicador que se quiere bajar y sube aparece en verde.
- **¿Por qué el +4,5 % interanual de noviembre de 2026 engaña?**
  Respuesta: Porque noviembre de 2026 tuvo 21 días hábiles y noviembre de 2025 tuvo 20; por día hábil, la variación es −0,4 %.
- **¿Por qué una variación mes contra mes de −26 % de diciembre a enero no es una alarma?**
  Respuesta: Porque diciembre es el mes alto del año por la temporada; se compara con el mismo mes del año anterior o se desestacionaliza.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la tasa de crecimiento anual compuesta (CAGR, *Compound Annual Growth Rate*) y cuándo conviene sobre la variación interanual?
   Pista: busca «CAGR fórmula».
2. ¿Qué es un índice de base 100 y cómo permite comparar dos series de tamaños muy distintos en un mismo gráfico?
   Pista: busca «índice base 100 serie».
3. ¿Qué significa «banking to 45 degrees» de William Cleveland y qué dice sobre el alto y el ancho de un sparkline?
   Pista: busca «banking to 45 degrees Cleveland».
4. ¿Por qué el color del semáforo varía y por qué algunos tableros agregan un cuarto estado gris para «sin dato»?
   Pista: busca «RAG status no data grey».

### Para saber más

- [Wikipedia: Sparkline](https://en.wikipedia.org/wiki/Sparkline) · lectura
- [Wikipedia: Bullet graph](https://en.wikipedia.org/wiki/Bullet_graph) · lectura
- [Perceptual Edge: especificación del bullet graph (PDF)](https://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf) · especificación de Stephen Few
- [Google Sheets: función SPARKLINE](https://support.google.com/docs/answer/3093289) · documentación
- [Power BI: visual de KPI](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-kpi) · documentación
- [Grafana: visualización Stat](https://grafana.com/docs/grafana/latest/panels-visualizations/visualizations/stat/) · documentación
- [Curso «Definir indicadores»: metas y umbrales](https://aaramirez.github.io/definicion-de-indicadores/09-metas-y-umbrales.html) · de la misma biblioteca
- [Curso «Analítica de datos para el negocio»: contar una historia con datos](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html) · de la misma biblioteca
