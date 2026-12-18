---
titulo: "Elegir el gráfico, usar el color con propósito y cuidar la accesibilidad"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 11 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Elegir el gráfico, usar el color con propósito y cuidar la accesibilidad

*El martes 12 de enero de 2027, Tomás Quintero empieza el rediseño de los tableros de Alimentos Ejemplo y recibe tres quejas el mismo día: Marcela Bustos no sabe cuál de las ocho líneas de colores es el producto que cae, Valeria Saavedra no logra decir qué región vende más en una torta, y una supervisora de planta que no distingue el rojo del verde le cuenta a Federico Lagos que el semáforo de operaciones le parece todo igual. Este capítulo enseña a escoger el gráfico según la pregunta, a usar el gris y un solo color para guiar la mirada, a elegir paletas, a no depender solo del color y a escribir títulos que dicen la conclusión. Harás tres laboratorios y una práctica con Python y con el navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html.

Es el martes 12 de enero de 2027. **Tomás Quintero**, analista de inteligencia de negocios (BI, *Business Intelligence*) de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), abre el tablero comercial de diciembre y empieza el rediseño de los tableros de la empresa, que quedó en su lista de pendientes. Antes de que toque nada, le llegan tres comentarios. **Marcela Bustos**, la gerenta comercial, le dice: «En el gráfico de los productos hay ocho líneas de ocho colores y no sé cuál es cuál; yo solo quiero saber cuál cae». **Valeria Saavedra**, la directora financiera, mira la torta de ventas por región y pregunta: «¿Norte o Centro? Parecen iguales». Y **Federico Lagos**, el director de operaciones, le cuenta que una supervisora de planta no distingue el rojo del verde y que, para ella, el **semáforo** (*RAG status*, *traffic light*) de operaciones es «tres círculos del mismo color».

Ninguno de los tres pide más datos: piden otro dibujo del mismo dato. Eso es lo que enseña este capítulo: el gráfico y el color son decisiones, y se toman con reglas. Todos los datos de este curso son **sintéticos**: la empresa, las personas y las cifras de Alimentos Ejemplo son inventadas para enseñar. Lo que se dice de autores, métodos y productos lleva su fuente. De los principios de diseño (la **relación datos-tinta**, *data-ink ratio*; la **jerarquía visual**, *visual hierarchy*; la prueba de los cinco segundos) se habló en el capítulo [10](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html); aquí se bajan a dos decisiones concretas, cuál gráfico y cuál color. Las trampas que engañan, como el velocímetro, la torta en 3D o el eje truncado, vienen en el capítulo [12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html).

## La pregunta decide el gráfico: comparar, ver evolución, ver composición, ver relación o ver distribución

> **Imagínalo así.** El transporte según el viaje. Para ir a la esquina se camina, para cruzar la ciudad se toma el metro y para cambiar de país se vuela. Nadie discute qué transporte es «mejor» en abstracto: depende de adónde vas. Con los gráficos pasa igual. «¿Cuál es el mejor gráfico?» no tiene respuesta; «¿qué quiero que vea el lector?» sí. Un gráfico es el vehículo de una pregunta, y se escoge después de saber adónde va el lector.

Tomás aplica una regla que ahorra discusiones: **antes de elegir el gráfico, escribe la pregunta que responde**. Casi toda pregunta de un tablero cae en una de cinco familias. La tabla las junta con un ejemplo de Alimentos Ejemplo:

| Quiero… | Pregunta de ejemplo | Gráfico que gana | Un error frecuente |
|---|---|---|---|
| **Comparar** valores entre categorías | ¿Qué región vende más? | Barras horizontales, ordenadas de mayor a menor | Torta de muchas partes |
| Ver la **evolución** en el tiempo | ¿Cómo van las ventas mes a mes? | Línea (o columnas si son pocos periodos) | Un color distinto para cada mes |
| Ver la **composición** del total | ¿Qué parte de las ventas es de cada familia de productos? | Barra apilada al 100 %, o barras ordenadas | Torta de ocho partes |
| Ver la **relación** entre dos medidas | ¿Los meses con más clientes activos venden más? | Dispersión (un punto por mes) | Dos líneas con dos ejes |
| Ver la **distribución** | ¿Cómo se reparten las devoluciones semanales? | Histograma | Mostrar solo el promedio |

*Diagrama: **El árbol de decisión del gráfico.** Arriba, la pregunta «¿Qué quieres que vea el lector?». Cinco ramas: comparar (barras horizontales ordenadas; evita la torta de muchas partes), ver evolución (línea, o columnas si son pocos periodos; evita la torta y el 3D), ver composición (barra apilada o una torta de pocas partes), ver relación (dispersión; evita el doble eje sin avisar) y ver distribución (histograma; evita mostrar solo el promedio). Abajo, un recuadro: si lo que importa es la cifra exacta de cada celda, gana una tabla.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-diagrama-1))

¿Por qué las barras ganan en las comparaciones? Porque el ojo no ve todas las formas igual de bien. En 1984, los estadísticos **William S. Cleveland** y **Robert McGill** publicaron en el *Journal of the American Statistical Association* (volumen 79, número 387, páginas 531 a 554) un estudio sobre la **percepción gráfica** (*graphical perception*): qué tan bien juzga la gente cada forma de codificar un número. Stephen Few lo resume así en su artículo sobre la torta: los ojos son muy buenos para comparar posiciones y longitudes, y mucho peores para comparar áreas y ángulos ([Few, «Save the Pies for Dessert»](https://www.perceptualedge.com/articles/visual_business_intelligence/save_the_pies_for_dessert.pdf)). De ahí sale la escalera de la figura: lo que se pone en **posición** se compara con precisión, y lo que se pone en longitud, ángulo, área o color, con menos y menos. El orden completo de Cleveland y McGill tiene más peldaños que la figura, y esta lo simplifica.

*Diagrama: **La escalera de la percepción gráfica.** Seis peldaños, del que el ojo compara con más precisión al que compara con menos: 1, posición sobre una escala común (puntos, extremos de barra, líneas); 2, posición en escalas no alineadas (gráficos pequeños con ejes propios); 3, longitud, dirección y ángulo, juntos (barras sin base común, la torta y el anillo); 4, área (burbujas, mapas de árbol); 5, volumen y curvatura (barras en 3D); 6, sombreado y saturación de color (mapas de calor). Los dos primeros peldaños están en verde y los otros cuatro en rojo claro. Es el orden de Cleveland y McGill (1984) en forma simplificada, no una regla matemática.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-diagrama-2))

El orden no prohíbe los peldaños de abajo: un mapa de calor sirve para ver dónde hay muchos o pocos, y una burbuja para dar una idea de tamaño. Solo avisa que, cuando el lector tiene que **comparar con precisión**, conviene darle posición o longitud.

> **Laboratorio interactivo: Elige el gráfico**
>
> Responde qué quieres mostrar (comparar, evolución, composición, relación o distribución), cuántas categorías o periodos hay y si el lector necesita la cifra exacta. El laboratorio dibuja el gráfico recomendado con datos de Alimentos Ejemplo (regiones, ventas mensuales, clientes activos, devoluciones semanales) y te dice cuál evitar. Prueba la composición con 3, con 5 y con 8 partes, y mira en qué momento deja de servir la torta; después marca «cifra exacta» y mira cuándo gana la tabla.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-lab-1

**Con qué se hace.** En Power BI, Tableau, Data Studio (antes Looker Studio), Metabase, Apache Superset o Grafana (ejemplos públicos del mercado, a diciembre de 2026), el tipo de gráfico se cambia con un clic: la herramienta no sabe cuál es la pregunta, así que la decisión sigue siendo de quien arma el tablero. Una inteligencia artificial (IA, *artificial intelligence*) puede proponer un gráfico, pero igual hay que preguntarle: «¿qué pregunta responde?» (capítulo [16](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html)).

## Barras, líneas, puntos y tablas: cuándo cada uno gana y cuándo una tabla es mejor que un gráfico

Cuatro formas cubren casi todo un tablero. Cada una tiene su oficio.

- **Barras** (*bar chart*): comparan categorías. Las horizontales dejan espacio para nombres largos («Galletas de chocolate») y se ordenan de mayor a menor, salvo que las categorías tengan un orden propio (los meses, las edades). La barra parte siempre de cero: su longitud es el dato, y si se corta, miente (capítulo 12).
- **Líneas** (*line chart*): muestran cómo cambia algo en el tiempo. Unen puntos consecutivos, y por eso solo sirven cuando hay un orden (las semanas, los meses). A diferencia de la barra, el eje de una línea **no tiene que empezar en cero**: lo que se lee es la forma, la subida o la bajada. Se escribe el último valor y, si hay meta, va como una línea fina horizontal.
- **Puntos** (*scatter plot*, gráfico de dispersión, y *dot plot*, gráfico de puntos): un punto por observación, con una medida en cada eje. Sirven para ver si dos cosas se mueven juntas y para ver casos raros. En 2026, los meses con más clientes activos son también los que más venden (la correlación de los once meses es 0,75), pero ambas cifras suben con el tiempo: que se muevan juntas no prueba que una cause la otra.
- **Tablas** (*table*): números, no formas. Ganan cuando el lector necesita **la cifra exacta** (la meta, el cierre, la variación) o cuando hay muchas medidas con unidades distintas: las siete de un tablero estratégico no caben en un mismo eje. Una tabla bien hecha alinea los números a la derecha, usa pocos decimales y tiene una sola línea fina por fila. Una tabla se puede aliviar con pequeños adornos que sí informan: un **sparkline** (*sparkline*, línea mínima; capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html)) o un color de fondo con el semáforo (*RAG status*, *traffic light*: verde, ámbar y rojo).

*Diagrama: **Torta y barras con los mismos datos.** Las ventas de noviembre de 2026 por región: Norte US$3,32 M (40 %), Centro US$2,905 M (35 %) y Sur US$2,075 M (25 %). A la izquierda, una torta de tres rebanadas: cuesta decir cuánto más grande es Norte que Centro. A la derecha, tres barras horizontales ordenadas, con una regla en el eje: se ordenan solas y la diferencia se mide con la vista. Abajo, la excepción: la torta sirve con dos o tres partes y una protagonista.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-diagrama-3))

Una regla práctica, que Tomás pega en su escritorio: **si el lector va a mirar un número, se lo das; si va a mirar una forma, se la dibujas**. Para un indicador clave de desempeño (*KPI*, *Key Performance Indicator*) del tablero estratégico, una **tarjeta de indicador** (*KPI card*) con la cifra y la comparación (capítulo 2). Para la evolución de seis meses, una línea. Para las ocho familias de un informe mensual que se consulta, una tabla.

## Torta y anillo: cuándo sirven (pocas partes, una es la protagonista) y cuándo no

La **torta** (*pie chart*) y el **anillo** (*donut chart*) son los gráficos más queridos y los más criticados. Los dos tienen algo cierto. Su fortaleza, dice Few, es que el mensaje «parte de un todo» viene incluido: se ve que las partes forman un círculo completo. Su debilidad es la de la escalera: el ojo juzga ángulos y áreas con menos precisión que longitudes. Con tres rebanadas de 40 %, 35 % y 25 %, Valeria necesita las etiquetas para saber cuál es mayor; con las barras, no.

Cuándo sirve, con una guía de Tomás (una regla práctica, no una norma):

1. **Dos o tres partes**, rara vez cuatro. Con cinco, las rebanadas de 15 % y de 10 % se parecen y hay que leer las etiquetas.
2. **Una de ellas es la protagonista**, y el mensaje es «esta parte contra todo lo demás»: el 25 % que vende el Sur frente al 75 % del resto.
3. **Las partes suman un todo de verdad** (el 100 % de algo), y no es un promedio ni una lista de medidas distintas.
4. **Se ordenan y se etiquetan directo**: la mayor empieza a las 12 en punto y las rebanadas siguen en orden, con el nombre y el porcentaje al lado, sin leyenda.

El **anillo** es una torta con un agujero, y tiene las mismas limitaciones; el hueco, que se usa para escribir una cifra, desperdicia espacio. Cuando las partes son más o hay que comparar la composición entre dos meses o entre dos años, la alternativa es la **barra apilada al 100 %** (*100 % stacked bar*): una barra por periodo, dividida en segmentos que suman todo, y se comparan los segmentos con la misma posición en cada barra. Si lo que importa es comparar las partes entre sí, vale más ordenarlas como barras comunes.

Una variante que el capítulo 12 explica: la torta en 3D, que además de las limitaciones de la torta agrega una perspectiva que agranda la rebanada de adelante.

## El color con propósito: gris para el contexto y un color para lo que importa

*Diagrama: **El mismo gráfico con dos colores distintos.** A la izquierda, ocho líneas de ocho colores con una leyenda de ocho casillas: nada manda y hay que ir y volver a la leyenda. A la derecha, siete líneas en gris claro y una, las Arvejas en conserva, en azul grueso, con su nombre escrito al final de la línea y un título que dice la conclusión: las Arvejas en conserva caen desde la semana 5. Los datos son ilustrativos (un índice de ventas de doce semanas) y sirven solo para comparar los dos estilos.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-diagrama-4))

Marcela miraba ocho líneas y no sabía cuál era la que cae. El gráfico tenía ocho colores porque la herramienta pinta cada serie con un color distinto de forma predeterminada; nadie lo decidió. La solución de Tomás sigue una idea muy simple: **el gris es el contexto y un color es el protagonista**. Se dejan las siete líneas en gris claro (siguen ahí para comparar) y se pinta de un solo color, grueso, la que importa. El lector no tiene que buscar: el ojo va al color.

Por qué funciona se entiende con una analogía de teatro: en el escenario hay ocho actores, pero el foco ilumina a uno. Si se enciende un foco para cada actor, la escena queda iluminada pero nadie sabe a quién mirar. En un tablero, el color es el foco, y **si todo resalta, nada resalta**: el color gasta su efecto cuando se usa en todas partes. Tres hábitos acompañan al gris y al color de énfasis:

- **Etiquetado directo** (*direct labeling*): el nombre se escribe junto a la línea o a la barra, no en una leyenda aparte. El lector no tiene que ir y volver.
- **Un título que dice la conclusión** y no solo el tema (más abajo).
- **El mismo color de énfasis para lo mismo**: si en todo el tablero el azul es «lo que miramos», no se usa el azul para otra cosa.

> **Laboratorio interactivo: Color con propósito**
>
> Un gráfico de líneas con las ventas semanales de los ocho productos de Alimentos Ejemplo en doce semanas. Primero con ocho colores y una leyenda; después en el modo «Gris y un color», donde eliges qué producto destacas. Activa «Escribir el nombre al final de la línea» para quitar la leyenda y «Título que dice la conclusión» para que el título se arme con el dato. Mira cuál de las dos versiones te deja responder primero «¿qué producto cayó?».
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-lab-2

El color de énfasis no es un adorno: se escoge con intención. En el tablero comercial de Tomás es un azul; en el semáforo, el rojo, el ámbar y el verde se **reservan** para el estado (en riesgo, atrasado, en ritmo) y no se usan para pintar categorías. Así, cuando alguien ve rojo en cualquier lugar del tablero, sabe que es una alerta.

## Paletas secuenciales, divergentes y categóricas, y un mismo significado para cada color en todo el tablero

Cuando hay que pintar muchas cosas, se escoge una **paleta** (*palette*, un conjunto de colores pensado para algo). Hay tres tipos, según lo que se quiere mostrar:

- **Paleta secuencial** (*sequential palette*): un solo tono que va de claro a oscuro, para una medida que crece, de poco a mucho. Sirve, por ejemplo, para pintar las ventas por región en un mapa de calor: cuanto más oscuro, más ventas. Lo que cambia es la luminosidad.
- **Paleta divergente** (*diverging palette*): dos tonos que se separan de un centro neutro, para una medida con un punto de referencia que importa (el cero, la meta). Sirve para la variación contra la meta, de −10 % a +10 %: un tono para por debajo, otro para por encima y un gris claro en el centro. El centro neutro es la meta. Datawrapper, una herramienta pública de gráficos, aconseja un gris claro para el centro y tonos claramente distintos a cada lado ([Datawrapper, guía de colores](https://blog.datawrapper.de/colors/)).
- **Paleta categórica** (*categorical palette*): colores distintos entre sí, para categorías sin orden: los cuatro canales (cadenas de supermercados, distribuidores, tiendas de barrio y tienda en línea). Cuantas menos, mejor: más de cinco o seis colores ya no se distinguen entre sí, y es la señal de que el gráfico necesita otra forma (barras ordenadas, **pequeños múltiplos**, *small multiples*, un gráfico chico por categoría).

*Diagrama: **Tres tipos de paleta.** Secuencial: seis azules de claro a oscuro, para una medida que va de poco a mucho. Divergente: de un rojo oscuro a un azul oscuro pasando por un tono claro neutro, para una medida con un centro que importa. Categórica: cinco colores distintos entre sí, para categorías sin orden. A la derecha de cada una, la regla que la acompaña: una sola dirección, un centro neutro con un tono a cada lado, y como mucho cinco o seis colores.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-diagrama-5))

No hace falta inventar las paletas. **ColorBrewer** ([colorbrewer2.org](https://colorbrewer2.org/)) es una herramienta pública de la cartógrafa Cynthia Brewer que ofrece paletas de los tres tipos y permite filtrar las que son seguras para el daltonismo. Matplotlib, la biblioteca de Python de las prácticas, trae sus propios mapas de color, entre ellos *viridis*, pensado para que cada paso de color se perciba como un paso igual en los datos, y su documentación explica cuándo usar cada uno ([Matplotlib, mapas de color](https://matplotlib.org/stable/users/explain/colors/colormaps.html)).

La segunda regla es de coherencia: **un color, un significado, en todo el tablero**. Si Norte es azul oscuro en el gráfico de ventas, Norte es azul oscuro en el de pedidos y en el de devoluciones. Si el rojo significa «en riesgo», no se usa para la región Sur. Quien aprende el código en la primera pantalla lo aplica a las siguientes sin pensar.

**Con qué se hace.** Las herramientas de BI guardan la paleta de una organización en un **tema** (*theme*): Power BI permite exportar e importar los colores del informe como un archivo de tema ([documentación de Power BI](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-report-themes)), y Tableau admite paletas de colores personalizadas ([documentación de Tableau](https://help.tableau.com/current/pro/desktop/en-us/formatting_create_custom_colors.htm)); las demás herramientas suelen tener una opción parecida, que se busca en su documentación. En código, la paleta vive en una lista de colores o en una variable. El punto es el mismo en todos: la paleta se define **una vez**, en un lugar, y los tableros la leen de ahí (como los **umbrales** (*thresholds*) y la definición de los indicadores, capítulo 13).

## Daltonismo y contraste: no depender solo del color, sino también de forma, texto y posición

El **daltonismo** (*color vision deficiency*) es una menor capacidad de ver ciertos colores. No es ver en blanco y negro: la forma más común, el daltonismo rojo-verde, hace que ciertos rojos y verdes se parezcan, y afecta a cerca de 1 de cada 12 hombres y 1 de cada 200 mujeres en poblaciones de ascendencia del norte de Europa; en otras poblaciones es menos frecuente (fuente: [Wikipedia, Color blindness](https://en.wikipedia.org/wiki/Color_blindness)). En una empresa de mil personas, la mitad de ellas hombres, eso daría unas cuarenta personas para las que un semáforo de rojo y verde es una trampa (una cuenta de referencia, no un dato de la empresa). Hay tres tipos principales, según el tipo de célula de la retina que falta o cambia:

- **Protanopía** (*protanopia*): poca percepción del rojo; se confunden verdes, rojos y amarillos.
- **Deuteranopía** (*deuteranopia*): poca percepción del verde; las confusiones son las mismas que en la protanopía.
- **Tritanopía** (*tritanopia*): poca percepción del azul; se confunden verdes y azules. Es mucho menos frecuente que las dos anteriores.

La solución no es «usar otro par de colores», sino la regla de oro de la accesibilidad: **no depender solo del color**. La pauta de accesibilidad web **WCAG** (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web), del Consorcio de la Web (W3C, *World Wide Web Consortium*), lo dice así en su criterio 1.4.1: el color no se usa como único medio para transmitir información, indicar una acción o distinguir un elemento ([WCAG 2.1, uso del color](https://www.w3.org/TR/WCAG21/#use-of-color)). En un tablero eso se traduce en cuatro apoyos, y basta uno de ellos para que el color deje de ser el único portador del mensaje:

- **Forma:** un símbolo distinto para cada estado (una cruz, un triángulo, una tilde).
- **Texto:** la palabra «En riesgo», «Atrasado», «En ritmo» junto al círculo, como pide el semáforo del curso.
- **Posición:** el protagonista siempre arriba o a la izquierda, o ordenado.
- **Luminosidad:** que los colores difieran también en claro y oscuro, y no solo en tono.

*Diagrama: **El semáforo con y sin apoyos.** Arriba, tres círculos rojo, ámbar y verde como los ve una persona con visión normal, y a la derecha los mismos tres como los vería una persona con deuteranopía (simulado): el rojo y el verde se vuelven tonos de oliva que se parecen mucho más. Abajo, los tres estados con color, un símbolo (cruz, triángulo, tilde) y una palabra (En riesgo, Atrasado, En ritmo), que se entienden aunque no se vea ningún color. Al pie, la regla de contraste de WCAG 2.1: texto de 4,5 a 1 o más, y elementos gráficos de 3 a 1 o más contra el fondo.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-diagrama-6))

El **contraste** (*contrast ratio*) es la otra mitad: un color claro sobre fondo claro no se lee aunque se distinga el tono. WCAG pide una relación de contraste de al menos 4,5 a 1 para el texto normal (criterio 1.4.3) y de al menos 3 a 1 para los elementos gráficos necesarios para entender un gráfico (criterio 1.4.11) ([W3C, WCAG 2.1](https://www.w3.org/TR/WCAG21/)). Un amarillo claro sobre fondo blanco, como el de la leyenda de ocho colores, no pasa. El semáforo del curso, por eso, lleva siempre texto además del color. Para el diseño del color y la accesibilidad de una página web, ver los capítulos [11](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html) y [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) de «Anatomía de una página web».

Para elegir colores que se distingan, dos investigadores japoneses, **Masataka Okabe** y **Kei Ito**, propusieron en 2002 una paleta de ocho colores («Color Universal Design») pensada para que se distingan tanto quienes ven todos los colores como quienes no; en ella el rojo es un bermellón, el verde es un verde azulado y el violeta es un púrpura rojizo ([Okabe e Ito, Color Universal Design](https://jfly.uni-koeln.de/color/)). La paleta categórica de la figura 5 sale de la de Okabe e Ito, y es la que usa el laboratorio de abajo.

> **Laboratorio interactivo: Visión de daltonismo**
>
> Un semáforo y dos gráficos de barras (uno con la paleta de siempre, rojo, verde, naranja y azul, y otro con la de Okabe e Ito), mostrados como los vería una persona con protanopía, deuteranopía o tritanopía. El laboratorio mide cuánto se parece la pareja de colores más parecida. Pasa de un tipo de visión a otro, mira qué se pierde y marca «Agregar forma y texto» para ver cuando el mensaje se salva sin el color.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-lab-3

### Práctica (en la terminal): Una torta, barras y barras ordenadas con los mismos datos, vistas como las vería una persona con daltonismo

Vas a dibujar las ventas por región de noviembre de 2026 de tres maneras y a pasar la imagen por un simulador de daltonismo que ya trae el navegador Chrome (no instalas nada más ni subes la imagen a ningún sitio). Los datos son los sintéticos del curso. Necesitas Python 3 (si no lo tienes, mira [Programación en Python](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)).

1. Crea una carpeta nueva, ábrela en la terminal, crea un entorno virtual y instala las dos bibliotecas:

```
# Windows
python -m venv .venv
.venv\Scripts\activate
python -m pip install pandas matplotlib

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pandas matplotlib
```

2. Guarda este script como `regiones.py`. Lee las ventas de noviembre por región y dibuja la torta, las barras en el orden del alfabeto con los colores de siempre y las barras ordenadas en gris con un color de énfasis:

```
import pandas as pd
import matplotlib.pyplot as plt

url = "https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-noviembre-2026.csv"
ventas = pd.read_csv(url)
region = ventas.groupby("region")["ventas_usd"].sum() / 1_000_000
print(region.round(3))

orden = region.sort_values()
colores = ["#d62728", "#2ca02c", "#ff7f0e"]
gris = ["#b8bfcc", "#b8bfcc", "#2a4fd6"]

fig, ejes = plt.subplots(1, 3, figsize=(12, 3.8))
ejes[0].pie(region, labels=region.index, colors=colores, autopct="%1.0f%%")
ejes[0].set_title("Torta")
ejes[1].bar(region.index, region.values, color=colores)
ejes[1].set_title("Barras, en el orden del alfabeto")
ejes[2].barh(orden.index, orden.values, color=gris)
ejes[2].set_title("Barras ordenadas, gris y un color")
for y, v in enumerate(orden.values):
    ejes[2].text(v, y, f" {v:.3f} M", va="center")
ejes[2].set_xlim(0, 4)
fig.tight_layout()
fig.savefig("regiones.png", dpi=150)
```

3. Ejecútalo y abre la imagen que generó:

```
# Windows
python regiones.py
start regiones.png

# macOS
python3 regiones.py
open regiones.png

# Linux
python3 regiones.py
xdg-open regiones.png
```

4. Mira primero la imagen tal cual y anota en cuál de los tres gráficos puedes decir «Norte, Centro, Sur» de mayor a menor sin leer ninguna etiqueta.
5. Arrastra `regiones.png` a una pestaña nueva de Chrome, abre las herramientas de desarrollo (`F12`), busca el panel **Rendering** (Representación, desde el menú de tres puntos y «Más herramientas») y, en «Emulate vision deficiencies» (emular deficiencias de la visión), elige protanopía, deuteranopía y tritanopía una por una ([guía de Chrome DevTools](https://developer.chrome.com/docs/devtools/rendering/apply-effects)).

**Qué observar:** el script imprime Centro 2,905, Norte 3,32 y Sur 2,075 (millones de dólares). Con barras ordenadas, el orden se ve solo; en la torta y en las barras con los colores de siempre, hay que leer etiquetas o buscar la leyenda. Según el modelo de Machado y otros (2009), con deuteranopía se confunden el rojo y el verde de la torta y de las primeras barras, y el naranja se distingue de los dos; con protanopía, en cambio, se confunden el verde y el naranja. Compara las dos simulaciones y comprueba cuál pareja se parece más en cada una; las barras en gris y un color siguen funcionando porque su mensaje está en la posición y en la longitud. Si quieres otra simulación, el sitio [Coblis](https://www.color-blindness.com/coblis-color-blindness-simulator/) permite probar una imagen, y [David Nichols](https://davidmathlogic.com/colorblind/) ofrece un verificador de paletas.

## Etiquetas, títulos que dicen la conclusión y anotaciones sobre el gráfico

Un gráfico bien elegido y bien pintado todavía puede fallar si el lector no sabe qué mirar. Tres textos lo resuelven.

**El título dice la conclusión.** Un título de tema («Ventas por mes») obliga al lector a deducir; uno de conclusión le dice qué tiene que ver. El gráfico de noviembre podría titularse «Ventas de noviembre», o mejor: **«Noviembre cerró en US$8,30 M, 2,4 % por debajo de la meta»** (8,30 contra 8,5, el 97,6 % de la meta). Las devoluciones: **«Las devoluciones suben desde julio: de unas 308 a unas 346 cajas por semana»**. El título de conclusión se escribe con el dato y no con el adjetivo («cayeron fuertemente» no mide nada), y cuando el dato cambia, el título cambia. Esta idea la desarrolla «Analítica de datos para el negocio» en su capítulo [14](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html); aquí basta lo mínimo.

**Las etiquetas** ayudan en tres sitios: en los **ejes** (la unidad, «US$ millones», «cajas por semana»), junto a las **marcas** (el valor al final de la barra o de la línea, para no obligar a mirar el eje) y en los **nombres de las series** (escritos junto a la línea, en lugar de una leyenda). Menos es más: no hace falta escribir el valor de cada punto de una línea de cincuenta, solo el último y los que importan. El número de decimales se ajusta a lo que decide: US$8,30 M, no US$8.300.000,00.

**Las anotaciones** (*annotations*) cuentan lo que el dato no dice: la causa o el evento que explica un cambio. Una línea vertical fina con una frase corta sobre el gráfico de devoluciones: «6 de julio: cambian las rutas», «30 de noviembre: regla de pisos en la orden de despacho». Sin la anotación, el lector ve una subida y supone; con ella, ve el cambio y la fecha. Una anotación es tan corta como un titular, con la fecha y el hecho. Una buena regla: si el gráfico necesita más de tres anotaciones, o no es un gráfico para el tablero o es un análisis que se cuenta en un texto.

La IA puede proponer títulos de conclusión, pero hay que comprobar que el número del título sea el del gráfico: se verifica con el cálculo propio (capítulo 16).

> **En la práctica.** El jueves 14 de enero, Tomás entrega el tablero comercial rediseñado. Del gráfico de líneas de ocho colores (un índice ilustrativo) deja siete en gris y una en azul (la que importa en la semana), con su nombre al final de la línea y el título «Las Arvejas en conserva caen desde la semana 5». La torta de regiones pasa a tres barras ordenadas. El semáforo de operaciones suma a cada círculo un símbolo y una palabra, y a la supervisora le basta ahora con leer. La paleta de cuatro colores del tablero (una por canal) y los colores del semáforo se definen una sola vez, en un tema, para que cualquier tablero nuevo los herede. Antes de publicar, Tomás hace dos pruebas: mira el tablero con la simulación de deuteranopía y lo imprime en blanco y negro. Si en ambas se sigue leyendo, el color está bien usado. Con qué se hace: el tema de colores de la herramienta de BI y las herramientas de desarrollo del navegador.

La idea clave: **El gráfico se escoge por la pregunta y el color se guarda para lo que importa: si todo resalta, nada resalta.**

### Pruébate

- **¿Qué gráfico corresponde a «¿cómo van las ventas mes a mes?», y qué gráfico se evita?**
  Respuesta: Una línea (o columnas si son pocos meses), porque la evolución en el tiempo se ve en la forma. Se evita la torta y un color distinto para cada mes.
- **¿Por qué se comparan mejor las barras que las rebanadas de una torta?**
  Respuesta: Porque el ojo compara con más precisión posiciones y longitudes que ángulos y áreas (Cleveland y McGill, 1984). En una barra, la longitud es el dato; en la torta, el ángulo.
- **¿Cuándo sirve una torta?**
  Respuesta: Con dos o tres partes, cuando una es la protagonista («el 25 % del Sur contra todo lo demás»), las partes suman un todo y se ordenan y se etiquetan directo. Con cinco o más, se usan barras.
- **¿Qué significa «gris para el contexto y un color para lo que importa»?**
  Respuesta: Que las series que solo dan referencia se dibujan en gris claro y la que se quiere destacar, en un solo color, más grueso y con su nombre. Así el ojo va a lo importante sin ir a la leyenda.
- **¿Cuál es la diferencia entre una paleta secuencial, una divergente y una categórica?**
  Respuesta: La secuencial es un tono de claro a oscuro para una medida que crece; la divergente tiene dos tonos y un centro neutro para una medida con punto de referencia (la meta, el cero); la categórica es de colores distintos para categorías sin orden, como mucho cinco o seis.
- **¿Qué tres apoyos, además del color, vuelven accesible un semáforo?**
  Respuesta: Una forma (cruz, triángulo, tilde), un texto («En riesgo», «Atrasado», «En ritmo») y la posición o el orden; también ayuda que difieran en claro y oscuro.
- **¿Qué contraste pide WCAG 2.1 para el texto normal y para los elementos gráficos?**
  Respuesta: Al menos 4,5 a 1 para el texto normal (criterio 1.4.3) y al menos 3 a 1 para los elementos gráficos necesarios (criterio 1.4.11).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el daltonismo rojo-verde es mucho más frecuente en hombres que en mujeres?
   Pista: busca «daltonismo herencia ligada al cromosoma X».
2. ¿Cómo se calcula la relación de contraste entre dos colores en WCAG, y qué es la luminancia relativa?
   Pista: busca «WCAG contrast ratio relative luminance formula».
3. ¿Qué es el espacio de color CIELAB y qué mide la diferencia de color ΔE que usa el laboratorio?
   Pista: busca «CIELAB delta E color difference».
4. ¿Quiénes diseñaron *viridis* y qué problema tenían los mapas de color tipo arcoíris (como *jet*) que quisieron resolver?
   Pista: busca «viridis Smith van der Walt jet rainbow colormap problems».
5. ¿Qué es un gráfico de puntos de Cleveland (*dot plot*) y cuándo es mejor que las barras?
   Pista: busca «Cleveland dot plot vs bar chart».

### Para saber más

- [Few, «Save the Pies for Dessert» (Perceptual Edge, 2007)](https://www.perceptualedge.com/articles/visual_business_intelligence/save_the_pies_for_dessert.pdf) · lectura
- [ColorBrewer: paletas para mapas y gráficos](https://colorbrewer2.org/) · herramienta
- [Okabe e Ito: Color Universal Design](https://jfly.uni-koeln.de/color/) · lectura
- [W3C: WCAG 2.1, uso del color y contraste](https://www.w3.org/TR/WCAG21/) · norma
- [Datawrapper: guía de colores para gráficos](https://blog.datawrapper.de/colors/) · lectura
- [Matplotlib: elegir un mapa de color](https://matplotlib.org/stable/users/explain/colors/colormaps.html) · documentación
- [Chrome DevTools: emular deficiencias de la visión](https://developer.chrome.com/docs/devtools/rendering/apply-effects) · documentación
- [Tableros de indicadores: Lo que no se debe hacer](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html) · curso
