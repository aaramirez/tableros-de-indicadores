---
titulo: "Lo que no se debe hacer: velocímetros, tortas 3D y ejes truncados"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 12 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Lo que no se debe hacer: velocímetros, tortas 3D y ejes truncados

*El viernes 22 de enero de 2027, Marcela Bustos le pide a Tomás Quintero que revise «con honestidad» el tablero que su equipo comercial armó en una hoja de cálculo antes de que él llegara y que quiere mostrar en el primer comité de indicadores. Tomás encuentra cinco trampas: un velocímetro, una torta en 3D, barras con el eje cortado, un doble eje y una tarjeta con centavos en una cifra de millones. Nadie quiso engañar a nadie. Este capítulo enseña a reconocer esas trampas, a medir cuánto exagera un gráfico con el factor de mentira y a revisar el tablero de otro con una lista de ocho preguntas. Harás tres laboratorios y dos prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html.

Es el viernes 22 de enero de 2027. **Marcela Bustos**, gerenta comercial de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), le deja un archivo a **Tomás Quintero**: es el tablero que su equipo armó en una hoja de cálculo años antes de que Tomás llegara, y quiere usarlo en el primer comité de indicadores, el martes 9 de marzo. «Revísalo con honestidad», le dice. «Si algo engaña, que me lo digas tú antes que el comité.» Tomás lo abre y encuentra, en una sola pantalla, un velocímetro con el avance del mes, una torta en 3D de ventas por región, un gráfico de barras de 2025 contra 2026 con el eje cortado, un gráfico con dos ejes de ventas y clientes activos, y una tarjeta con «US$ 8.300.412,37».

Nada de eso es mentira escrita: las cifras son verdaderas. Pero el dibujo dice cosas que los datos no dicen. Y casi nadie lo hace a propósito: la herramienta propone el 3D, el eje se ajusta solo, el gráfico se ve «más profesional». Todos los datos de este curso son **sintéticos**: la empresa, las personas y las cifras de Alimentos Ejemplo son inventadas para enseñar. Lo que se dice de autores, métodos y productos lleva su fuente. En el capítulo [10](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html) viste el **factor de mentira** (*lie factor*) como idea y en el [11](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html), cómo elegir el gráfico y el color; aquí aprenderás a calcularlo y a aplicar las dos cosas a un tablero ya hecho.

## El velocímetro: mucha tinta, poco dato, y su sustituto, el bullet chart

> **Imagínalo así.** El espejo de la feria. En la feria hay un espejo que te estira y otro que te achata. No dicen mentiras con palabras y tú sigues siendo la misma persona; pero la imagen que devuelven no se parece a ti, y quien solo mira el espejo se lleva una idea equivocada. Un gráfico engañoso es un espejo de feria: el dato no cambia, el dibujo sí. Y como en la feria, nadie lo construyó para estafar: está ahí porque divierte o porque «se ve bien».

El **velocímetro** (*gauge*, también *speedometer chart* o medidor) es el gráfico favorito de los tableros de gerencia: un semicírculo con zonas de colores y una aguja. Tomás lo ve en el avance de ventas de noviembre al día 18: la aguja apunta a 96,6 % y cae en una zona amarilla. Lo que ese dibujo dice es poco, y tiene cuatro problemas:

1. **Ocupa mucho espacio para un solo dato.** Un semicírculo de 200 por 110 píxeles dice «96,6 %» y nada más.
2. **No dice cuánto falta ni de qué cifra se trata.** ¿Fueron 4,93 millones de dólares acumulados contra una **meta prorrateada** (*prorated target*, la meta del mes repartida en el calendario) de 5,10? El velocímetro no lo muestra.
3. **Depende del color y del ángulo.** Las zonas rojo-amarillo-verde se distinguen por color, y la aguja se lee por su ángulo, que, como viste en el capítulo 11, es una de las formas que el ojo compara peor.
4. **Es una foto de un solo instante.** No muestra si el avance viene subiendo o bajando, ni cuánto cambió contra el mes pasado.

Stephen Few diseñó el **gráfico de bala** (*bullet chart*, *bullet graph*) justamente para reemplazar los medidores y velocímetros de los tableros, y lo describe como un diseño lineal y sin adornos que muestra un dato principal, una o dos referencias (la meta, el año pasado) y de dos a cinco rangos que declaran si el dato es bueno, aceptable o malo ([Few, especificación del gráfico de bala, Perceptual Edge, 2006 a 2013](https://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf)). El capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html) lo explica por dentro; aquí basta compararlo con el velocímetro.

*Diagrama: **El velocímetro y el gráfico de bala con el mismo dato.** Las ventas de noviembre de 2026 al día 18: acumulado de US$4,93 M contra una meta prorrateada de US$5,10 M, un avance de 96,6 %. A la izquierda, un velocímetro con tres zonas de color y una aguja cerca del verde, sin cifras. A la derecha, un gráfico de bala: una barra negra con el acumulado, una marca azul en la meta (5,10) y tres rangos en gris, que cambian en 4,85 M y en 5,10 M (el 95 % y el 100 % de la meta). En la décima parte del espacio dice cuánto falta (0,17 M) y deja ver el rango.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-diagrama-1))

El gráfico de bala dice lo mismo que el velocímetro y además las cifras: la barra casi llega a la marca y faltan 0,17 millones. Además, cabe en una fila de la tabla y se pueden apilar diez, uno debajo de otro, en el espacio de un solo velocímetro. Por eso, el velocímetro se reemplaza.

**Con qué se hace.** Muchas herramientas de BI (Power BI, Tableau, Data Studio (antes Looker Studio), Metabase, Apache Superset, Grafana, ejemplos públicos del mercado, a diciembre de 2026) traen un velocímetro entre sus visuales, y varias traen también un gráfico de bala o permiten construirlo con una barra y una línea de referencia. Que esté en el menú no significa que convenga: en el capítulo [14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html) verás qué trae cada una.

## La torta 3D y el efecto de perspectiva: la rebanada de adelante parece más grande

La **torta en 3D** (*3D pie chart*) de ventas por región del tablero de Marcela viene inclinada, con el Sur al frente. Los datos son los de noviembre: Norte 40 %, Centro 35 % y Sur 25 %. Pero a Valeria Saavedra, que la mira, el Sur le parece la región más grande. No es una ilusión suya: el dibujo le da la razón.

Cuando una torta se inclina, la rebanada que queda adelante muestra su cara de arriba **y** la pared lateral de la torta. La pared agrega superficie coloreada del mismo color. La de atrás, en cambio, se esconde detrás de la de adelante. Además la **perspectiva** (*perspective*: lo que está cerca se ve más grande que lo que está lejos) agranda un poco más lo de adelante. Wikipedia lo resume para el gráfico circular en 3D: la tercera dimensión no mejora la lectura del dato y, al contrario, la perspectiva distorsiona su interpretación ([Wikipedia, Misleading graph](https://en.wikipedia.org/wiki/Misleading_graph)).

*Diagrama: **La misma torta, en 3D y vista desde arriba.** Los datos son los de las ventas por región de noviembre de 2026: Sur 25 %, Norte 40 %, Centro 35 %. A la izquierda, una torta inclinada 55° con grosor: la rebanada del Sur, al frente, muestra además su pared lateral y ocupa unos 39 % del área del dibujo aunque vale 25 %. A la derecha, la torta vista desde arriba: cada rebanada ocupa lo que vale. El modelo mide solo el área en la imagen; la perspectiva real agrega más distorsión.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-diagrama-2))

Con el modelo del laboratorio, con una inclinación de 55° y un grosor de 50, el Sur ocupa cerca de 38 % del área del dibujo, el Norte alrededor de 33 % y el Centro unos 29 %: el Sur, que es la región más pequeña, pasa a parecer la más grande. Y basta girar la torta para que otra rebanada «crezca». La corrección es la del capítulo 11: barras ordenadas, o una torta plana con pocas partes.

> **Laboratorio interactivo: Torta 3D**
>
> Una torta con las ventas por región de noviembre de 2026 (Sur 25 %, Norte 40 %, Centro 35 %). Mueve la inclinación, el grosor y el giro, y mira cuánto espacio ocupa cada rebanada en el dibujo, aunque los datos no cambian. Pon el Sur al frente con el giro en 45° y la inclinación en 55°; después pulsa «Poner la torta plana» y compara. Prueba un grosor de 0 y mira qué pasa solo con la inclinación.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-lab-2

## El eje truncado en barras: cómo un 2 % parece un 200 %

Un gráfico de barras dice «la longitud de la barra es el dato». Eso solo es cierto si el eje parte de **cero**. Si el eje se corta (un **eje truncado**, *truncated axis*), la barra ya no representa el valor, sino cuánto pasa del punto de corte, y la diferencia entre dos barras se infla. Con una cifra de ejemplo: dos barras de 98 y de 100 (una diferencia de 2 %) cortadas en 97 miden 1 y 3, y la segunda parece **tres veces** la primera, una diferencia dibujada de 200 %.

El caso de Alimentos Ejemplo: las ventas de noviembre de 2025 fueron US$7,94 M, y las de noviembre de 2026, US$8,30 M. La diferencia real es de **4,5 %**. Si el eje empieza en 7,8, las barras miden 0,14 y 0,50, y la de 2026 parece 3,6 veces la de 2025.

Algunos programas de hoja de cálculo lo hacen solos: según Wikipedia, las herramientas comerciales como Excel tienden a truncar el eje por defecto cuando todos los valores están en un rango estrecho ([Wikipedia, Misleading graph](https://en.wikipedia.org/wiki/Misleading_graph)). Por eso el gráfico del equipo de Marcela tiene el eje cortado sin que nadie lo decidiera.

### El factor de mentira, paso a paso

Edward Tufte propuso medir cuánto exagera un gráfico con el **factor de mentira** (*lie factor*), en su libro *The Visual Display of Quantitative Information* (1983). Es un cociente:

**factor de mentira = tamaño del efecto en el dibujo ÷ tamaño del efecto en los datos**

y el tamaño del efecto es la diferencia entre el segundo y el primer valor, dividida por el primero. Un gráfico honesto da 1; más de 1 exagera el cambio; menos de 1 lo esconde ([Wikipedia, Misleading graph](https://en.wikipedia.org/wiki/Misleading_graph), que reproduce la definición). La cuenta con las ventas de noviembre:

1. **Efecto en los datos:** (8,30 − 7,94) ÷ 7,94 = 0,36 ÷ 7,94 = **4,5 %**.
2. **Efecto en el dibujo, con el eje en 7,8:** las barras miden 0,14 y 0,50, y (0,50 − 0,14) ÷ 0,14 = **257 %**.
3. **Factor de mentira:** 257 ÷ 4,5 = **56,7**. El dibujo exagera la diferencia unas 57 veces.
4. Con el eje en cero, las barras miden 7,94 y 8,30, el efecto dibujado es también 4,5 % y el factor es **1,0**.

*Diagrama: **Las mismas dos barras con dos ejes.** Ventas de noviembre de 2025 (US$7,94 M) y de noviembre de 2026 (US$8,30 M). Con el eje en cero, la barra de 2026 es 1,05 veces la de 2025 y el factor de mentira es 1,0. Con el eje cortado en 7,8, la barra de 2026 parece 3,6 veces la de 2025 y el factor de mentira es 56,7. Abajo, la fórmula: efecto en el dibujo dividido por efecto en los datos, con el efecto de los datos (8,30 − 7,94) ÷ 7,94 = 4,5 %.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-diagrama-3))

Una advertencia que evita el error contrario: **la regla del cero es de las barras, no de las líneas**. En un gráfico de líneas lo que importa es la forma y el eje puede empezar donde la serie se ve mejor (el de las devoluciones puede partir de 270 cajas); lo que no se puede hacer es esconder el eje o cambiarlo sin avisar. Si una barra *tiene* que cortarse (porque una es enorme y las otras diminutas), se marca el corte con un símbolo visible en el eje y se escribe el valor en cada barra. Y el mismo cuidado sirve para los ejes que no empiezan en el mismo punto en dos gráficos que se comparan.

> **Laboratorio interactivo: Eje truncado**
>
> Dos barras con el origen del eje en tus manos. Elige qué se compara (ventas de noviembre de 2025 contra noviembre de 2026, octubre contra noviembre de 2026, o dos regiones) y mueve el deslizador desde cero hasta casi el valor de la barra más baja. Mira cuánto se infla o se encoge la diferencia dibujada, qué valor toma el factor de mentira y cuándo, con el eje en cero, vuelve a ser 1. Pulsa «Eje en cero» para volver.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-lab-1

### Práctica (en la terminal): Las mismas dos barras con el eje en cero y truncado, y el factor de mentira de cada una

Vas a dibujar con matplotlib las ventas de noviembre de 2025 y de noviembre de 2026 con el eje en cero y con el eje cortado, y a calcular el factor de mentira de cada una. Los datos son los sintéticos del curso. Necesitas Python 3 (para el entorno virtual, mira [Programación en Python](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)).

1. En una carpeta nueva, crea un entorno virtual y instala las bibliotecas (si ya lo hiciste en el capítulo 11, usa el mismo entorno y salta este paso):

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

2. Guarda este script como `ejes.py`:

```
import pandas as pd
import matplotlib.pyplot as plt

url = "https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-mensuales.csv"
ventas = pd.read_csv(url).set_index("mes")["ventas_usd"] / 1_000_000
antes, despues = ventas["2025-11"], ventas["2026-11"]
efecto_datos = (despues - antes) / antes

def factor_de_mentira(origen):
    efecto_dibujo = (despues - origen) / (antes - origen) - 1
    return efecto_dibujo / efecto_datos

fig, ejes = plt.subplots(1, 2, figsize=(9, 4))
for eje, origen, titulo in [(ejes[0], 0, "Eje en cero"), (ejes[1], 7.8, "Eje que empieza en 7,8")]:
    eje.bar(["Nov 2025", "Nov 2026"], [antes, despues], color=["#b8bfcc", "#2a4fd6"])
    eje.set_ylim(origen, 8.5)
    eje.set_title(f"{titulo}\nfactor de mentira: {factor_de_mentira(origen):.1f}")
    eje.set_ylabel("US$ millones")
fig.tight_layout()
fig.savefig("ejes.png", dpi=150)

print(f"efecto en los datos: {efecto_datos:.1%}")
for origen in (0, 7.8):
    print(f"eje desde {origen}: factor de mentira {factor_de_mentira(origen):.1f}")
```

3. Ejecútalo y abre la imagen:

```
# Windows
python ejes.py
start ejes.png

# macOS
python3 ejes.py
open ejes.png

# Linux
python3 ejes.py
xdg-open ejes.png
```

4. Cambia el `7.8` por `7.5`, por `7.9` y por `7.0` (en el script y en el título), vuelve a ejecutarlo y anota el factor de mentira de cada uno.

**Qué observar:** el script imprime un efecto en los datos de 4,5 %, un factor de mentira de 1,0 con el eje en cero y de 56,7 con el eje en 7,8. En el gráfico de la derecha, la barra de 2026 parece 3,6 veces la de 2025, cuando los datos dicen 1,05 veces. Con el eje en 7,5 el factor baja a 18,0; con 7,0, a 8,4; con 7,9 sube a 198,5. Cuanto más cerca del valor más bajo se corta, más crece la mentira: la longitud de la barra deja de ser el dato.

## El doble eje y la correlación que no existe

El **gráfico de doble eje** (*dual-axis chart*) dibuja dos series en el mismo gráfico, cada una con su propia escala: una a la izquierda y otra a la derecha. El tablero de Marcela muestra las ventas mensuales de 2026 (eje izquierdo, de 7,0 a 8,8 millones) y los clientes activos (eje derecho, de 192.000 a 200.600). Las dos líneas casi coinciden: se lee «más clientes, más ventas».

Dos problemas. El primero: **las escalas se eligen a mano**, y se pueden elegir para que las líneas se toquen, se crucen o se separen como se quiera. El punto donde las líneas «se cruzan» no significa nada, porque cada una está en otra unidad. El segundo: dos series que suben con el tiempo **siempre** se parecen, y no por eso una explica a la otra. En 2026, las ventas subieron 9,9 % entre enero y noviembre y los clientes activos 3,8 %: ambas suben, pero a distinto ritmo, y con el doble eje no se ve.

La palabra para esto es **correlación espuria** (*spurious correlation*): dos series que se mueven juntas sin que una cause la otra, por casualidad o porque ambas dependen del tiempo, como cualquier cosa que crece. El sitio de Tyler Vigen, [Spurious Correlations](https://www.tylervigen.com/spurious-correlations), junta muchos pares de series que se parecen y no tienen nada que ver.

Few examinó el doble eje en 2008 y llegó a una conclusión drástica: no puede pensar en un solo caso en el que no haya una solución mejor que un gráfico con eje de doble escala. La alternativa que propone es la que usa la figura: expresar cada valor como porcentaje del valor inicial (un **índice**, enero igual a 100), de modo que las dos series comparten una escala común y las intersecciones tienen sentido ([Few, «Dual-Scaled Axes in Graphs», Perceptual Edge, 2008](https://www.perceptualedge.com/articles/visual_business_intelligence/dual-scaled_axes.pdf)).

*Diagrama: **Las mismas dos series con doble eje y con un índice.** Ventas mensuales y clientes activos de 2026, de enero a noviembre. A la izquierda, con doble eje, cada serie con su propia escala: las líneas casi coinciden y parece que una explica a la otra. A la derecha, en un índice con enero igual a 100: las ventas llegan a 109,9 y los clientes activos a 103,8, en una escala común. Abajo, la advertencia: dos series que suben con el tiempo siempre se parecen, y eso no prueba que una cause la otra.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-diagrama-4))

### Práctica (en el navegador): Busca en Spurious Correlations dos series que se parecen sin tener nada que ver

Abre [tylervigen.com/spurious-correlations](https://www.tylervigen.com/spurious-correlations), un sitio público y gratuito, sin registro. Elige tres de los gráficos que aparecen.

1. Para cada gráfico, anota qué dos series compara y qué rango tiene cada eje (mira los números a izquierda y derecha).
2. Pregúntate si hay una razón posible para que una cause la otra, o si las dos podrían depender de una tercera cosa (el tiempo, el crecimiento de la población).
3. Haz clic en «Show scatterplot» si el sitio lo ofrece, para ver las mismas dos series como puntos, sin el truco de los dos ejes.

**Qué observar:** cómo las escalas de los dos ejes están elegidas para que las líneas queden pegadas, y qué tan seguido el parecido viene de que ambas series suben o bajan con los años. Piensa en cuál sería la versión honesta de cada uno (un índice o un gráfico de puntos) y qué diría la correlación en un tablero de Alimentos Ejemplo.

## Demasiados colores, demasiados decimales y demasiados indicadores

Las tres trampas de esta sección engañan menos por lo que dicen que por lo que **esconden**: el dato importante queda enterrado bajo lo que sobra. Son la versión de tablero del **adorno innecesario** (*chartjunk*) y de la **relación datos-tinta** (*data-ink ratio*) del capítulo 10.

- **Demasiados colores.** Ocho colores en un gráfico de líneas, un color por cada tarjeta, un degradado que no significa nada. El capítulo 11 dio la regla: el gris es el contexto y un color es lo que importa. Cuando todo grita, no se oye nada.
- **Demasiados decimales.** La tarjeta del equipo de Marcela dice «US$ 8.300.412,37». Parece más preciso. No lo es: el dato depende de la hora de la carga nocturna, de la fecha de corte y de las notas de crédito que entren mañana. Escribir 8.300.412,37 es **precisión falsa** (*false precision*): más cifras de las que el dato sostiene. «US$8,30 M» se lee en un segundo y es igual de verdadero. Una regla de trabajo: tres cifras significativas (*significant figures*) para una cifra de tablero. Lo mismo vale para las proyecciones: un pronóstico de cierre del año de 99,7 millones no necesita decir 99.712.345.
- **Demasiados indicadores.** Cien indicadores en una pantalla no se leen: se buscan. El capítulo [1](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html) contrastó cien contra siete; el tablero estratégico de Alimentos Ejemplo tiene siete porque el comité puede mirar siete. El resto va al **tablero analítico** (*analytical dashboard*), donde se explora.

## Mapas que dibujan territorio y no personas, y áreas y volúmenes que exageran

Hay dos trampas más que tienen en común el mismo error: **usar superficie para mostrar una cantidad que no es superficie**.

**Los mapas.** Un **mapa coroplético** (*choropleth map*) pinta cada región con un color según su valor. Si la región grande y la pequeña tienen el mismo valor y por tanto el mismo color, la grande parece que importa más ([Wikipedia, Choropleth map](https://en.wikipedia.org/wiki/Choropleth_map)). En una empresa como Alimentos Ejemplo, donde el Sur ocupa un territorio enorme pero vende el 25 % del total, un mapa pintado por ventas parece decir que el Sur es una potencia. El mapa dibuja **territorio**, no pedidos, ni clientes, ni dinero. Los remedios son tres: normalizar (mostrar ventas por habitante o por cliente en lugar del total), usar símbolos proporcionales (un círculo cuyo tamaño es el valor) o un **cartograma** (*cartogram*), un mapa que deforma el tamaño de cada región para que sea proporcional a otro valor ([Wikipedia, Cartogram](https://en.wikipedia.org/wiki/Cartogram)). Y a menudo la mejor respuesta es no usar mapa: tres regiones se leen mejor en tres barras ordenadas.

**Los pictogramas.** Un **pictograma** (*pictogram*) usa un dibujo, como una caja, en lugar de una barra: «una caja grande es más ventas». El error: si el dato crece 1,6 veces y el dibujo se agranda 1,6 veces de alto **y** de ancho, su área crece 1,6 × 1,6 = 2,56 veces. Eso mismo ocurre con las ventas del Norte (US$3,32 M) contra las del Sur (US$2,075 M), una relación de 1,6: el dibujo de la caja del Norte parece ¡2,56 veces el del Sur! En la fórmula, el efecto en los datos es 0,6 y en el dibujo, 1,56: factor de mentira de 2,6. Si el dibujo se escala en tres dimensiones, el volumen crece al cubo (1,6 × 1,6 × 1,6 = 4,1). Wikipedia lo recoge: el escalado uniforme de un pictograma exagera la diferencia porque el ojo interpreta el área ([Wikipedia, Misleading graph](https://en.wikipedia.org/wiki/Misleading_graph)). La regla es la de las barras: que crezca una sola dimensión, el largo.

*Diagrama: **Dos formas de exagerar con áreas.** A la izquierda, un pictograma con una caja para las ventas del Sur (US$2,075 M) y otra para las del Norte (US$3,32 M, 1,6 veces más): si el dibujo crece 1,6 veces de alto y de ancho, su área crece 2,56 veces (factor de mentira 2,6). A la derecha, un mapa esquemático ilustrativo donde la región con más territorio ocupa la mitad del dibujo pero vende el 25 %: el mapa dibuja territorio, no ventas. Abajo, la regla: que la forma crezca igual que el dato, el largo y no el área ni el volumen.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-diagrama-5))

## Cómo revisar un tablero ajeno con honestidad: la lista de ocho preguntas

Revisar el tablero de otro es delicado: la persona que lo hizo lo hizo con buena fe, y la crítica fácil («esto engaña») suena a acusación. Tomás usa una lista de ocho preguntas que sirve para el tablero de otro y para el propio. La lista de revisión del capítulo 10 mira el diseño (¿qué sobra?, ¿qué falta?); esta mira la **honestidad** (¿el dibujo dice lo que dicen los datos?).

*Diagrama: **Las ocho preguntas para revisar un tablero ajeno.** Uno, qué pregunta responde y qué decisión permite. Dos, si cada número trae contexto: meta, mes anterior, año pasado. Tres, si las barras parten de cero y los ejes tienen unidad. Cuatro, si la forma es proporcional al dato, sin 3D, áreas ni volúmenes. Cinco, si hay doble eje y si la relación es real o solo de calendario. Seis, si el color significa algo y se entiende sin color. Siete, cuántos indicadores, colores y decimales hay, y si alguien los puede leer en cinco segundos. Ocho, de dónde vienen los datos, hasta cuándo (la fecha de corte) y qué se excluyó.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-diagrama-6))

1. **¿Qué pregunta responde y qué decisión permite?** Si no hay respuesta, es decoración (capítulo 1).
2. **¿Cada número trae contexto?** La meta, el periodo anterior y el mismo periodo del año pasado (capítulo 2).
3. **¿Las barras parten de cero y los ejes tienen unidad?** Una línea puede cortarse; una barra, no.
4. **¿La forma es proporcional al dato?** Sin 3D, sin pictogramas escalados en dos dimensiones, sin velocímetros.
5. **¿Hay doble eje?** Si lo hay, ¿la relación es real o es solo que ambas cosas suben con el tiempo?
6. **¿El color significa algo y se entiende sin color?** Un color, un significado, y un símbolo o un texto de apoyo (capítulo 11).
7. **¿Cuántos indicadores, colores y decimales?** ¿Alguien los puede leer en cinco segundos?
8. **¿De dónde vienen los datos?** La fecha de corte («Datos al 30-11-2026, 02:00»), qué se excluyó y quién es el dueño de la cifra (capítulo 13).

Una buena revisión termina en una conversación y no en un veredicto. Tomás se la devuelve a Marcela con el tablero **corregido** al lado, no con una lista de reproches: el velocímetro pasa a gráfico de bala, la torta a barras ordenadas, el eje de las barras a cero, el doble eje a un índice y la tarjeta a «US$8,30 M». Cada cambio lleva el motivo en una línea. Marcela no ve un ataque: ve su tablero mejor.

> **Laboratorio interactivo: Corrige el tablero**
>
> Seis gráficos de un tablero comercial de Alimentos Ejemplo; cinco tienen una trampa y uno no. Con la lista de ocho preguntas en la mano, marca los que creas mal hechos: si aciertas, el gráfico se reemplaza por la versión honesta y se explica el porqué; si te equivocas, cuenta como falsa alarma. Intenta corregir los cinco sin ninguna falsa alarma, y fíjate en el sexto, que parte de un eje que no es cero y aun así está bien.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-lab-3

**Con qué se hace.** La lista de revisión puede vivir en la **plantilla** del tablero (una hoja de la ficha o un archivo en el repositorio) y repasarse antes de cada publicación. Una inteligencia artificial (IA, *artificial intelligence*) sirve como segundo par de ojos: se le pasa una captura y las ocho preguntas, y propone qué mirar. No reemplaza la lectura propia, porque la IA también se equivoca y puede proponer justamente un gráfico en 3D; el capítulo [16](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html) muestra cómo verificarla.

> **En la práctica.** El lunes 25 de enero, Tomás le devuelve a Marcela el tablero corregido y una página con las ocho preguntas. En la reunión, el jefe de logística pregunta por qué el velocímetro desapareció; Tomás pone lado a lado el velocímetro y el gráfico de bala del avance de ventas y, en vez de explicar teoría, señala que la barra no llega a la marca y que faltan 0,17 millones. Marcela decide que la lista de ocho preguntas se usará antes de cada comité de indicadores, y Camila Rojas, gerente de control de gestión, la agrega al procedimiento de publicación de tableros. Con qué se hace: la lista en una hoja compartida, y las pruebas de los capítulos 10 y 11 (cinco segundos y simulación de daltonismo) antes de publicar.

La idea clave: **Un gráfico engaña muchas veces sin mala intención: si la forma exagera el dato, el tablero pierde la confianza de quien lo mira.**

### Pruébate

- **¿Por qué un velocímetro es un mal gráfico para un tablero?**
  Respuesta: Ocupa mucho espacio para un solo dato, no dice cuánto falta ni la cifra de cada zona, depende del color y del ángulo (lo que el ojo compara peor) y no muestra historia. El gráfico de bala dice lo mismo, con las cifras y los rangos, en una fracción del espacio.
- **¿Qué le pasa a una torta cuando se le agrega 3D e inclinación?**
  Respuesta: La rebanada de adelante muestra su cara y su pared lateral, y ocupa más superficie en el dibujo que lo que vale; la de atrás se esconde. Con el Sur al frente (25 %), el dibujo le da cerca de 38 % del área.
- **¿Cómo se calcula el factor de mentira y cuándo es honesto el gráfico?**
  Respuesta: Es el efecto que muestra el dibujo dividido por el efecto que tienen los datos, donde el efecto es la diferencia entre el segundo y el primer valor dividida por el primero. Es honesto cuando vale 1.
- **Las ventas pasan de 7,94 a 8,30 millones y el eje de las barras empieza en 7,8. ¿Cuál es el factor de mentira?**
  Respuesta: El efecto en los datos es 4,5 % y el efecto dibujado es (0,50 − 0,14) ÷ 0,14 = 257 %, así que el factor es 56,7: el dibujo exagera la diferencia unas 57 veces.
- **¿Una línea también debe partir de cero?**
  Respuesta: No. La regla del cero es de las barras, porque su longitud es el dato. En una línea lo que se lee es la forma, y el eje puede empezar donde la serie se ve mejor, siempre que se muestre y no cambie sin avisar.
- **¿Por qué un doble eje puede mostrar una relación que no existe?**
  Respuesta: Porque cada escala se elige a mano y se puede elegir para que las líneas se toquen, y porque dos series que suben con el tiempo siempre se parecen. La alternativa es un índice (enero igual a 100) en una escala común.
- **¿Por qué «US$ 8.300.412,37» es peor que «US$8,30 M»?**
  Respuesta: Es precisión falsa: más cifras de las que el dato sostiene, que cambia con la carga de mañana. Cuesta más leerlo y no agrega información. Tres cifras significativas bastan en un tablero.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una escala logarítmica y por qué un gráfico con eje logarítmico puede engañar a quien no lo nota?
   Pista: busca «logarithmic scale misleading graph».
2. ¿Qué es el índice de discrepancia gráfica (*graph discrepancy index*) y en qué se parece y se diferencia del factor de mentira?
   Pista: busca «graph discrepancy index Steinbart».
3. ¿Qué es la paradoja de Simpson y por qué un gráfico agregado puede mostrar lo contrario de lo que muestran sus grupos?
   Pista: busca «paradoja de Simpson ejemplos».
4. Si se corta el eje de una barra con un símbolo de quiebre (//), ¿lo aceptan las guías de estilo de visualización, o se recomienda otro gráfico?
   Pista: busca «broken axis bar chart guidance».
5. ¿Cuándo un cartograma corrige el engaño de un mapa coroplético y cuándo introduce uno nuevo, al deformar la forma de las regiones?
   Pista: busca «cartogram vs choropleth distortion».

### Para saber más

- [Few, «Dual-Scaled Axes in Graphs: Are They Ever the Best Solution?» (Perceptual Edge, 2008)](https://www.perceptualedge.com/articles/visual_business_intelligence/dual-scaled_axes.pdf) · lectura
- [Few, especificación del gráfico de bala (Perceptual Edge, 2006–2013)](https://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf) · lectura
- [Few, «Save the Pies for Dessert» (Perceptual Edge, 2007)](https://www.perceptualedge.com/articles/visual_business_intelligence/save_the_pies_for_dessert.pdf) · lectura
- [Wikipedia: Misleading graph (inglés)](https://en.wikipedia.org/wiki/Misleading_graph) · lectura
- [Spurious Correlations, de Tyler Vigen](https://www.tylervigen.com/spurious-correlations) · sitio
- [Wikipedia: Choropleth map (inglés)](https://en.wikipedia.org/wiki/Choropleth_map) · lectura
- [Tableros de indicadores: Elegir el gráfico y el color](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html) · curso
