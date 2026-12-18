---
titulo: "Medias móviles y descomposición: tendencia, estacionalidad y ruido"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 05 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Medias móviles y descomposición: tendencia, estacionalidad y ruido

*El viernes 4 de diciembre de 2026, Marcela Bustos le pide a Tomás Quintero una línea de tendencia para las ventas semanales del tablero comercial: la serie parece un serrucho y no se ve hacia dónde va. Tomás tiene que decidir cuántas semanas promediar, y descubre que cada elección lo paga con retraso: la línea de 13 semanas ni siquiera registra la parada de la línea de pastas de agosto. Este capítulo enseña a suavizar con medias móviles simples y exponenciales, a elegir la ventana según la decisión y a separar una serie en tendencia, estacionalidad y ruido. Harás tres laboratorios y una práctica con pandas y statsmodels.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html.

Es el viernes 4 de diciembre de 2026 y **Tomás Quintero**, el analista de inteligencia de negocios (BI, *Business Intelligence*) de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), tiene en pantalla las ventas semanales de los últimos cuatro años. **Marcela Bustos**, la gerenta comercial, acaba de decirle por chat: «Esa línea parece un serrucho. Ponme una línea de tendencia, que quiero ver si vamos para arriba o para abajo». Tomás sabe que tiene que elegir cuántas semanas promediar, y sospecha que no es una decisión de gusto. Si promedia 13 semanas, ¿se verá un golpe como la parada de la línea de pastas de agosto? Si promedia 4, ¿la línea servirá o seguirá siendo un serrucho?

Todos los datos del curso son **sintéticos**: la empresa, las personas y las cifras de Alimentos Ejemplo son inventadas para enseñar. Del capítulo [4](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html) viene la idea de que el calendario repite patrones; aquí se separan esos patrones del resto de la serie. El capítulo [6](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html) enseña a decidir si un dato nuevo es un cambio de verdad, y el [7](https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html), a distinguir un salto de un giro.

## Una serie es una mezcla: lo que sube, lo que se repite y lo que es puro azar

> **Imagínalo así.** El nivel de un río. Un río crece año tras año si cambia el clima de su cuenca: eso es lo que **sube**. Todos los años crece en primavera con el deshielo y baja en el verano: eso es lo que **se repite**. Y de vez en cuando una lluvia fuerte lo sube un día y a la semana ya pasó: eso es el **azar**. Quien mira el río un solo día ve las tres cosas mezcladas y no sabe cuál es cuál. Quien lo mira durante años aprende a separarlas: «este año el río está más alto de lo habitual para la primavera» solo se puede decir si se conoce la primavera normal.

Una serie de tiempo de negocio se arma igual. Las ventas de Alimentos Ejemplo tienen tres capas:

- La **tendencia** (*trend*): el rumbo de fondo, lo que sube o baja despacio durante años. Las ventas mensuales pasan de unos 7,3 millones a unos 8,3 millones en tres años, un 4 % anual más o menos.
- La **estacionalidad** (*seasonality*): el patrón que se repite cada año a la misma hora del calendario. Diciembre vende 1,28 veces un mes normal y febrero, 0,88.
- El **residuo** o ruido (*residual*): lo que sobra cuando se quitan las dos anteriores, sin patrón. En las ventas mensuales es muy chico, de ±2 %; en las semanales es bastante mayor.

Un mes concreto es el producto de las tres: diciembre de 2025 vendió US$10,20 M, que sale de una tendencia de 8,12 M, por una estacionalidad de 1,28, por un residuo de 0,98 (8,12 × 1,28 × 0,98 ≈ 10,20).

*Diagrama: **Una serie es una mezcla de tres capas.** Arriba, tres cuadros pequeños: la tendencia (una línea que sube despacio), la estacionalidad (un patrón anual con el pico de diciembre, que se repite) y el ruido (puntos sueltos alrededor de 1,00), unidos por signos de multiplicar. Abajo, el resultado de multiplicarlas, que es lo que se ve en el tablero (*dashboard*, el panel de indicadores): las ventas del mes, con un pico cada diciembre sobre una pendiente suave. Ilustración con las ventas mensuales de Alimentos Ejemplo.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html#05-diagrama-1))

Separar las capas sirve porque cada una responde una pregunta distinta. La tendencia dice si el negocio crece. La estacionalidad dice qué esperar de este mes del año. El residuo dice si pasó algo inesperado. Una cifra suelta responde las tres a la vez y por eso confunde: US$7,55 M en enero de 2026 parece una caída de 26 % frente a diciembre, y en realidad es lo normal para un enero (ver más adelante).

## Media móvil simple: promediar la ventana de los últimos periodos y el costo de suavizar, que es el rezago

La herramienta más sencilla para ver la tendencia entre el ruido es la **media móvil simple** (*simple moving average*, SMA): el promedio de los últimos *n* periodos, recalculado en cada periodo. El número *n* es la **ventana** (*window*). Con una ventana de 4 semanas, la media móvil de esta semana es el promedio de esta semana y las tres anteriores; la de la próxima semana descarta la más vieja, incorpora la nueva y se vuelve a promediar. La ventana «se mueve» por la serie, y de ahí el nombre.

Con ocho semanas reales de las ventas (de julio a septiembre de 2026), en millones: 1,90, 1,95, 2,02, 1,74, 1,71, 1,99, 1,94 y 1,86. La media móvil de 4 semanas en la octava es el promedio de las cuatro últimas, (1,71 + 1,99 + 1,94 + 1,86) ÷ 4 = US$1,88 M. Un solo número resume cuatro semanas: el serrucho se alisa.

*Diagrama: **La ventana deslizante.** Ocho barras con las ventas semanales, en millones: 1,90, 1,95, 2,02, 1,74, 1,71, 1,99, 1,94 y 1,86. Un corchete cubre las cuatro últimas (semanas 5 a 8) y un punto marca su promedio, 1,88, que se dibuja en la semana 8. Una nota recuerda que ese punto resume la mitad de la ventana, una semana y media atrás: es el rezago.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html#05-diagrama-2))

Suavizar tiene un precio, el **rezago** (*lag*). El promedio de las últimas cuatro semanas describe en realidad lo que pasó en el medio de esas cuatro, una semana y media atrás. Si las ventas cambian de rumbo hoy, la media móvil tarda en enterarse, porque tres de sus cuatro datos son de antes. La regla es sencilla: una media móvil simple de *n* periodos va atrasada unos **(n − 1) ÷ 2** periodos respecto de lo que ocurre ahora. Con 4 semanas son 1,5 semanas; con 13, 6 semanas; con 26, 12,5. Es el costo de suavizar: lo que se gana en calma se paga en retraso.

Este promedio se hace «hacia atrás» (con el periodo actual y los anteriores) porque en un tablero no existe el futuro. En la descomposición de más abajo se usa una versión **centrada** (*centered*), que mira a ambos lados del periodo: no tiene rezago, pero no se puede calcular para los últimos periodos. Cuando un asistente de inteligencia artificial (IA, *artificial intelligence*) o una herramienta dicen «suaviza la serie», conviene preguntar cuál de las dos hace.

> **Laboratorio interactivo: Media móvil**
>
> Las ventas semanales de Alimentos Ejemplo de diciembre de 2025 a noviembre de 2026, con la franja de la parada de la línea de pastas (del 10 al 23 de agosto). Mueve la ventana de 1 a 26 semanas y mira dos cosas a la vez: cuánto se calma la línea (qué porcentaje de lo que se mueve la serie sigue moviéndose ella) y cuánto se atrasa, medido en semanas y en lo que alcanza a ver de la caída de agosto. Cambia entre media simple y exponencial y compara con la misma ventana.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html#05-lab-1

**Con qué se hace.** Es una de las operaciones más comunes de cualquier herramienta. En Excel, la línea de tendencia de un gráfico tiene un tipo «media móvil» con el número de periodos ([ayuda de Microsoft](https://support.microsoft.com/en-us/office/excelexp/add-a-trend-or-moving-average-line-to-a-chart)). En Tableau es uno de los cálculos rápidos de tabla ([ayuda de Tableau](https://help.tableau.com/current/pro/desktop/en-us/calculations_tablecalculations_quick.htm)), y en Grafana, una función de ventana de la transformación «Add field from calculation», con ventana de cola o centrada ([documentación](https://grafana.com/docs/grafana/latest/panels-visualizations/query-transform-data/transform-data/)). En un almacén de datos (*data warehouse*, la base donde la empresa junta sus datos para analizarlos) se escribe con una función de ventana de SQL (*Structured Query Language*, lenguaje de consulta), `AVG(ventas) OVER (ORDER BY semana ROWS BETWEEN 3 PRECEDING AND CURRENT ROW)`, y en pandas, con `.rolling(4).mean()`. Todas hacen la misma cuenta; el capítulo [14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html) compara dónde conviene hacerla.

## Media móvil exponencial: dar más peso a lo reciente

La media simple tiene un defecto: trata igual a la semana de hoy y a la de hace tres semanas, y de pronto, cuando una semana sale de la ventana, la descarta de golpe. La **media móvil exponencial** (*exponential moving average*, EMA) arregla las dos cosas: da más peso a lo reciente y deja que lo viejo se apague poco a poco. Su cuenta es sencilla:

**promedio nuevo = α × dato nuevo + (1 − α) × promedio anterior**

donde α (alfa) es un número entre 0 y 1. Con α = 0,4, el promedio de esta semana es 40 % el dato de hoy y 60 % el promedio de la semana pasada, que a su vez llevaba 40 % de la semana anterior, y así. El dato de hace tres semanas pesa 0,4 × 0,6³ ≈ 9 %: no desaparece de golpe, se va apagando. Para no pensar en α, se la fija con el mismo tamaño de ventana de la simple: α = 2 ÷ (n + 1). Con n = 4, α = 0,4; con n = 13, α ≈ 0,14. En pandas es `ventas.ewm(span=4, adjust=False).mean()` ([documentación](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.ewm.html)).

*Diagrama: **Cuánto pesa cada semana.** Dos gráficos de barras sobre las semanas hacia atrás. A la izquierda, la media simple de 4 semanas: 25 % para cada una de las cuatro últimas y cero para las anteriores, que salen de golpe. A la derecha, la exponencial con el mismo tamaño: 40 %, 24 %, 14 %, 9 %, 5 % y menos, que baja sin cortarse. Abajo, la fórmula: promedio nuevo igual a 0,4 por el dato nuevo más 0,6 por el promedio anterior.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html#05-diagrama-3))

La consecuencia está en los datos de Alimentos Ejemplo. El 17 de agosto de 2026, la segunda semana de la parada de la línea de pastas, la exponencial de 4 semanas se hundió 3,9 % bajo el nivel normal de la empresa; la simple de 4 semanas llegó a −1,8 % dos semanas después. La exponencial reacciona antes y más profundo, porque el dato reciente pesa más. Y por la misma razón, también se mueve más con un dato suelto. No es mejor ni peor: es otro punto en la misma balanza entre calma y rapidez. La exponencial es además el ingrediente del suavizado exponencial y de Holt-Winters, que se verán en el capítulo [8](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html).

## La ventana: demasiado corta deja el ruido, demasiado larga llega tarde

Elegir la ventana es elegir cuánto ruido se tolera a cambio de cuánto retraso. Con los datos de Alimentos Ejemplo, para el periodo de febrero a noviembre de 2026, medido contra el nivel normal de la empresa (el promedio de las 26 semanas previas a la parada, US$1,88 M):

| Ventana (semanas) | Cuánto se mueve la línea (% de lo que se mueve la serie) | Rezago (semanas) | Baja de agosto que alcanza a mostrar (la real fue −8,2 %) |
|---|---|---|---|
| 2 | 61 % | 0,5 | −8,2 % |
| 4 | 25 % | 1,5 | −1,8 % |
| 8 | 15 % | 3,5 | −0,5 % |
| 13 | 15 % | 6 | 0,0 % |
| 26 | 7 % | 12,5 | −0,4 % |

*Diagrama: **Tres ventanas sobre las mismas ventas.** Tres paneles apilados con las ventas semanales de junio a noviembre de 2026 y una franja en las semanas del 10 y 17 de agosto, la parada de la línea de pastas. Con 2 semanas, la línea casi copia la serie y muestra la baja. Con 4 semanas, la baja se suaviza hasta casi desaparecer. Con 13 semanas, la línea es casi plana y el paro no existe.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html#05-diagrama-4))

La tabla enseña tres cosas. Primero, que la ventana de 2 semanas apenas suaviza (la línea sigue moviéndose 61 % de lo que se mueve la serie) y la de 13 no se calma mucho más que la de 8: pasado cierto punto, alargar la ventana sube el rezago más que lo que baja el ruido. Segundo, que **un golpe corto se borra con una ventana larga**: un paro de dos semanas, que bajó las ventas 8,2 %, deja un rastro de −1,8 % en la media de 4 semanas y ninguno en la de 13. Si la decisión de Tomás hubiera sido «avisar de una caída», la línea de 13 semanas habría sido ciega a la caída de agosto. Tercero, que una ventana del tamaño de la temporada (52 semanas) promedia todas las estaciones juntas y la estacionalidad desaparece: es una forma tosca de quitarla, pero se paga con un año de rezago.

Una regla que sirve: la ventana se elige con la decisión, no con el gusto. Se pregunta: ¿cuántas semanas puedo esperar para enterarme de un cambio? Esa es la mitad del rezago aceptable; de ahí sale la ventana. Y se pregunta si el ruido tolerable es el de una reunión semanal (ventana corta, para ver) o el de un comité trimestral (ventana larga, para el rumbo). En la práctica se muestran las dos: la serie cruda, en gris y fina, y la media móvil, en color y gruesa, siempre rotulada con su ventana («media móvil de 4 semanas»).

## Descomposición (*decomposition*): tendencia, estacionalidad y residuo

La **descomposición** (*decomposition*) separa una serie en las tres capas de la primera sección. El método clásico, que nació en la década de 1920 y es el punto de partida de casi todos los demás ([Hyndman y Athanasopoulos, capítulo 3](https://otexts.com/fpp3/decomposition.html)), se explica con cuatro pasos, con las ventas mensuales de Alimentos Ejemplo:

1. **La tendencia sale de una media móvil centrada de 12 meses.** Promediar doce meses seguidos cubre un año completo, y un año completo contiene una vez cada mes: la temporada se cancela y queda el rumbo. Como es centrada, a los primeros 6 y los últimos 6 meses les falta datos de un lado y no tienen tendencia.
2. **Se divide la serie entre la tendencia** (o se resta, ver más abajo). Queda la estacionalidad más el ruido.
3. **El factor estacional de cada mes es el promedio de ese mes en todos los años.** Los cuatro diciembres promedian 1,28; los cuatro febreros, 0,88. Se ajustan para que los 12 factores promedien 1.
4. **El residuo es lo que sobra:** la serie dividida entre la tendencia y el factor estacional. En las ventas mensuales queda entre 0,98 y 1,02.

*Diagrama: **Descomposición de las ventas mensuales.** Cuatro paneles apilados, de diciembre de 2022 a noviembre de 2026. Primero, la serie observada, con un pico cada diciembre. Segundo, la tendencia, que sube de unos 7,3 a unos 8,3 millones; no existe en los 6 primeros ni en los 6 últimos meses. Tercero, el factor estacional, que se repite igual cada año: diciembre 1,28, enero 0,92, febrero 0,88. Cuarto, el residuo, puntos entre 0,98 y 1,02 sin patrón. Serie = tendencia × estacionalidad × residuo.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html#05-diagrama-5))

Hay dos formas de juntar las capas. En la **aditiva** (*additive*) se suman: serie = tendencia + estacionalidad + residuo, y el pico de diciembre es una cantidad fija de millones sobre un mes normal. En la **multiplicativa** (*multiplicative*) se multiplican, y el pico es un porcentaje. Se usa la multiplicativa cuando el tamaño de la estacionalidad acompaña al de la serie: una empresa que crece mucho tiene un pico de diciembre cada vez más alto en dinero, y el porcentaje se mantiene. En Alimentos Ejemplo las dos describen bien la serie, porque el nivel sube poco: el pico de diciembre sobre la tendencia fue de +2,27, +2,18 y +2,08 millones en 2023, 2024 y 2025, es decir 30, 28 y 26 %. La diferencia pesa más cuando la serie crece rápido.

> **Laboratorio interactivo: Descomposición**
>
> Las ventas mensuales de Alimentos Ejemplo separadas en sus tres capas con el método clásico. Con las tres casillas activas se reconstruye la serie. Apaga una capa y mira lo que queda: sin estacionalidad desaparecen los picos de diciembre (la serie desestacionalizada), sin tendencia se pierde el crecimiento, sin residuo queda la serie «limpia». Cambia entre el modelo aditivo y el multiplicativo y compara los factores de diciembre y enero.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html#05-lab-2

La descomposición clásica es fácil de entender y de calcular, y tiene límites que sus autores señalan: no estima la tendencia ni el residuo en los extremos de la serie, suaviza de más las subidas y bajadas rápidas, supone que la estacionalidad es idéntica año tras año y no es robusta ante datos muy raros ([Hyndman y Athanasopoulos](https://otexts.com/fpp3/decomposition.html)). Para esos casos existen métodos más elaborados, como la descomposición STL (*Seasonal and Trend decomposition using Loess*) y X-13ARIMA-SEATS, el programa que el [Buró del Censo de EE. UU.](https://www.census.gov/data/software/x13as.html) usa para ajustar series oficiales. En Python, `seasonal_decompose` de statsmodels hace el método clásico ([documentación](https://www.statsmodels.org/stable/generated/statsmodels.tsa.seasonal.seasonal_decompose.html)).

### Práctica (en la terminal): Suaviza y descompón las ventas semanales con pandas y statsmodels

Vas a calcular la media móvil de 4 y de 13 semanas de las ventas semanales sintéticas, ver cuál alcanza a mostrar la parada de agosto de 2026 y descomponer la serie. Necesitas Python 3.11 o más nuevo (el entorno virtual se explica en «[Programación en Python](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)»). Crea una carpeta de trabajo y un entorno virtual (unos 150 MB, una sola vez):

```
# Windows
mkdir tableros
cd tableros
py -m venv .venv
.venv\Scripts\activate
pip install pandas matplotlib statsmodels

# macOS y Linux
mkdir tableros
cd tableros
python3 -m venv .venv
source .venv/bin/activate
pip install pandas matplotlib statsmodels
```

1. Guarda este script como `medias.py` en esa carpeta:

```
import pandas as pd
from statsmodels.tsa.seasonal import seasonal_decompose

URL = "https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-semanales.csv"
ventas = pd.read_csv(URL, parse_dates=["semana"]).set_index("semana")["ventas_usd"]

# Lo normal antes del paro: el promedio de las 26 semanas previas al 10 de agosto
normal = ventas["2026-02-09":"2026-08-03"].mean()
print(f"Semana normal: US$ {normal:,.0f}")
paro = ventas["2026-08-10":"2026-08-17"].mean()
print(f"Semanas del paro: {paro / normal - 1:+.1%} contra lo normal")

for n in (4, 13):
    media = ventas.rolling(n).mean()
    ventana = media["2026-08-03":"2026-10-26"]
    print(f"Media movil de {n} semanas: minimo US$ {ventana.min():,.0f} "
          f"({ventana.min() / normal - 1:+.1%}) el {ventana.idxmin().date()}")

desc = seasonal_decompose(ventas, model="additive", period=52)
print("Semanas sin residuo al final:", int(desc.resid.isna().iloc[-26:].sum()), "de 26")
print("Ultima tendencia calculada:", desc.trend.dropna().index[-1].date())

# Con la tendencia extendida hasta los bordes (extrapolate_trend) el residuo existe en agosto
desc = seasonal_decompose(ventas, model="additive", period=52, extrapolate_trend="period")
ruido = desc.resid.std()
print(f"Desviacion tipica del residuo: US$ {ruido:,.0f}")
for semana, valor in desc.resid["2026-08-03":"2026-08-24"].items():
    print(semana.date(), f"{valor:+,.0f}", f"({valor / ruido:+.1f} desviaciones)")
```

2. Ejecútalo y anota lo que imprime:

```
# Windows, macOS y Linux
python medias.py
```

3. Cambia 4 por 2 y por 8 en la lista `(4, 13)` y vuelve a ejecutar: mira cómo cambia el mínimo y la fecha.

**Qué observar:** (1) las semanas del paro vendieron 8,2 % menos que lo normal (unos US$1.878.144 por semana; el script imprime los miles con coma); (2) la media de 4 semanas muestra un mínimo de apenas −1,8 % el 31 de agosto, tres semanas después de que empezó el paro, y la de 13 semanas muestra 0,0 %: no ve nada; la caída existe en la serie y desaparece en la línea; (3) la descomposición clásica con `period=52` no tiene residuo en las últimas 26 semanas, que incluyen todo agosto, porque la tendencia centrada termina el 25 de mayo de 2026; con `extrapolate_trend` sí aparece, y las semanas del 10 y del 17 de agosto quedan en −2,5 y −2,7 desviaciones, mientras que la del 3 de agosto, una semana alta, sale +2,7. El azar normal rara vez pasa de dos desviaciones. Las cifras son las de este curso sintético; las del lector deben coincidir.

## Desestacionalizar: comparar enero con diciembre sin que la temporada confunda

**Desestacionalizar** (*seasonal adjustment*) es quitarle a una serie su estacionalidad: se divide cada mes entre su factor estacional y queda lo que la serie diría si todos los meses fueran «normales». Es el remedio para comparar meses que no son comparables.

Valeria Saavedra, la directora financiera, lo necesita de inmediato: las ventas de enero de 2026 fueron US$7,55 M, contra los 10,20 M de diciembre de 2025. Un −26,0 % parece un desplome. Pero enero siempre es el mes que sigue al pico: su factor es 0,925 y el de diciembre, 1,280 (con más decimales, 0,9248 y 1,2801). Una vez que se les quita la temporada, diciembre queda en 10,20 ÷ 1,280 = US$7,97 M y enero en 7,55 ÷ 0,925 = 8,16 M: las ventas **subieron** 2,5 % (8,164 ÷ 7,968 con los factores sin redondear; con solo tres decimales saldría 2,4 %, la diferencia es de redondeo). La comparación cruda y la ajustada dan signos distintos.

*Diagrama: **Dos comparaciones, crudas y desestacionalizadas.** A la izquierda, de diciembre de 2025 a enero de 2026: las ventas crudas pasan de 10,20 a 7,55 millones (−26,0 %); sin la temporada (factores de 1,280 en diciembre y 0,925 en enero), de 7,97 a 8,16 (+2,5 %). A la derecha, de octubre a noviembre de 2026: las ventas crudas pasan de 8,40 a 8,30 (−1,2 %); sin la temporada, de 8,40 a 8,44 (+0,5 %). Con la temporada puesta, hasta el signo de la comparación puede cambiar.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html#05-diagrama-6))

El efecto no es solo para diciembre. La tarjeta de ventas de noviembre del capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html) dice −1,2 % contra octubre; ajustada por temporada, noviembre estuvo 0,5 % por encima. Cuál es la lectura correcta depende de la pregunta. Si Valeria quiere saber cuánto se facturó, vale la cifra cruda. Si quiere saber si el negocio va mejor o peor, vale la ajustada.

Una advertencia: los factores estacionales **se estiman** con unos pocos años de datos (aquí, cuatro), y se corrigen cada vez que llegan datos nuevos. Por eso las oficinas de estadística publican la serie desestacionalizada con sus revisiones y no tratan el último dato como definitivo. Y para quien compara un mes con el mismo mes del año anterior, hay otra salida que no pide estimar nada: la comparación interanual (*year over year*, YoY: un periodo contra el mismo periodo del año anterior) del capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html), que ya tiene la temporada incluida.

## Lo que no se debe leer de una media móvil, y dónde está el fondo: «Series de tiempo»

La media móvil es una herramienta de ver, no de decidir. Cinco lecturas que no se le deben pedir:

- **No es un pronóstico.** La línea muestra dónde estuvo la serie, con retraso, no hacia dónde va. Prolongarla con una regla es una proyección y tiene su propio capítulo, el [8](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html).
- **No sustituye la última cifra.** Que la media de 13 semanas esté arriba no quiere decir que la semana pasada haya sido buena. En el tablero, la cifra del último periodo va aparte, junto a la línea.
- **No ve los golpes cortos.** Lo vimos con agosto: un paro de dos semanas casi desaparece en la media de 4 semanas. Para avisar de cambios bruscos se usa el gráfico de control del capítulo [6](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html), no un promedio.
- **Mezcla las temporadas** si la ventana es corta y la serie estacional: una media de 4 semanas en diciembre sube y en enero baja por la temporada, no por el negocio. Se desestacionaliza primero.
- **No deja ver una tendencia en pocas semanas.** Con mucho ruido, el azar dibuja subidas y bajadas que parecen un rumbo, y una tendencia real puede tardar mucho en distinguirse de él. Es lo que muestra el tercer laboratorio.

> **Laboratorio interactivo: Ruido contra señal**
>
> Una serie semanal con una tendencia real y ruido: un deslizador controla el crecimiento, otro el ruido y un tercero cuántas semanas llevas observando. Parte del caso de las ventas de Alimentos Ejemplo: 4,5 % de crecimiento al año y 3 % de ruido por semana. La línea azul es la tendencia que medirías con esas semanas y el margen dice cuánto puedes confiar en ella. Sube el ruido y mira desde qué semana se distingue; deja el ruido y sube el crecimiento para ver cuándo se vuelve evidente.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html#05-lab-3

La razón es que el rumbo se acumula (cada semana suma un poco) y el ruido no se acumula igual: se compensa. Con 4,5 % de crecimiento anual y 3 % de ruido semanal, la tendencia de las ventas de Alimentos Ejemplo se distingue del azar de forma estable desde la semana 38 de observación; con 6 % de ruido, desde la 46. Con un crecimiento de 20 % al año y el mismo 3 % de ruido, desde la 20. Dicho al revés: un gráfico de tendencia de ocho semanas de ventas que crecen 4,5 % al año no dice nada, aunque la línea apunte hacia arriba.

El fondo matemático de todo esto (por qué el promedio móvil crea ondas que no estaban, cómo se estima una tendencia con regresión, qué es la autocorrelación del ruido y los modelos ARIMA, *AutoRegressive Integrated Moving Average*) está en el curso «[Series de tiempo](https://aaramirez.github.io/mate-series-de-tiempo/temario.html)». La parte de predicción sencilla, sin matemática, en «[Analítica de datos para el negocio](https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html)».

> **En la práctica.** Tomás deja la decisión escrita en el tablero comercial de Marcela. Las ventas semanales van en gris fino, para que se vea el serrucho real, y encima una **media móvil de 4 semanas** en color, rotulada así, porque Marcela revisa cada semana y puede esperar un mes para enterarse de un golpe (rezago de 1,5 semanas). La de 13 semanas queda para el tablero estratégico de Ricardo Benavides, que mira el trimestre y no necesita ver un paro de dos semanas. Con una nota al pie, «el paro de la línea de pastas del 10 al 23 de agosto casi no se ve en la línea: mira la serie gris». Para comparar enero con diciembre, el tablero muestra la comparación contra el mismo mes del año anterior. Con qué se hace: la media móvil la calcula la vista del almacén de datos, una vez, y las herramientas de BI la leen; una línea de tendencia dibujada con un clic en la herramienta queda como adorno, no como cifra citada.

La idea clave: **Suavizar ayuda a ver la tendencia, pero cada suavizado se paga con retraso: elige la ventana según la decisión, no según el gusto.**

### Pruébate

- **Una media móvil simple de 8 semanas, ¿cuántas semanas va atrasada, más o menos?**
  Respuesta: Unas 3,5: (8 − 1) ÷ 2. Resume la mitad de su ventana, y esa mitad está 3,5 semanas atrás.
- **¿Por qué la media móvil de 13 semanas no mostró la parada de la línea de pastas de agosto?**
  Respuesta: Porque el paro duró dos semanas y bajó las ventas 8,2 %; promediado con otras 11 semanas normales deja un rastro de casi cero. Una ventana larga borra los golpes cortos.
- **¿Qué diferencia hay entre una media móvil simple y una exponencial?**
  Respuesta: La simple da el mismo peso a todas las semanas de la ventana y descarta de golpe la más vieja; la exponencial da más peso a lo reciente y deja que lo viejo se apague poco a poco. Por eso reacciona antes y se mueve más con un dato suelto.
- **Las ventas de enero cayeron 26,0 % contra diciembre. ¿Hay que preocuparse?**
  Respuesta: No por ese número: la temporada baja enero y sube diciembre. Con el factor estacional de cada mes (1,280 y 0,925), las ventas ajustadas subieron 2,5 %.
- **¿Cuándo se usa una descomposición multiplicativa y cuándo una aditiva?**
  Respuesta: Multiplicativa si el tamaño de la estacionalidad crece con el nivel de la serie (el pico de diciembre es un porcentaje); aditiva si es una cantidad fija.
- **¿Por qué la descomposición clásica no sirvió para mirar agosto en las ventas semanales?**
  Respuesta: Porque la tendencia centrada de un año no existe en los últimos seis meses, y agosto de 2026 está dentro de ellos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **media móvil ponderada** (*weighted moving average*) y qué pesos usa la «de Hull» o la lineal?
   Pista: busca «weighted moving average linear weights».
2. ¿Cómo logra el método **STL** ser robusto ante datos atípicos (qué es el *loess* y cómo se reducen los pesos de los puntos raros)?
   Pista: busca «STL robust loess weights Cleveland».
3. ¿Por qué las oficinas de estadística corrigen también los **efectos de calendario** (días hábiles, Semana Santa) además de la estacionalidad?
   Pista: busca «trading day adjustment X-13».
4. ¿Qué es el **efecto Slutsky-Yule** y por qué un promedio móvil puede inventar ciclos que no estaban en los datos?
   Pista: busca «Slutsky Yule effect moving average spurious cycles».
5. ¿Qué es la **autocorrelación** de una serie y por qué importa cuando el ruido de una semana se parece al de la anterior?
   Pista: busca «autocorrelation time series».

### Para saber más

- [Hyndman y Athanasopoulos: Forecasting, Principles and Practice, capítulo 3 (descomposición)](https://otexts.com/fpp3/decomposition.html) · lectura
- [statsmodels: seasonal_decompose](https://www.statsmodels.org/stable/generated/statsmodels.tsa.seasonal.seasonal_decompose.html) · referencia
- [pandas: ewm (media móvil exponencial)](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.ewm.html) · referencia
- [Buró del Censo de EE. UU.: X-13ARIMA-SEATS](https://www.census.gov/data/software/x13as.html) · programa
- [Series de tiempo: temario](https://aaramirez.github.io/mate-series-de-tiempo/temario.html) · curso
- [Analítica de datos para el negocio: predicción sencilla](https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html) · curso
