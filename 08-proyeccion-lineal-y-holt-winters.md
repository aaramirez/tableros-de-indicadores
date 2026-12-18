---
titulo: "Proyectar: la recta, el suavizado exponencial y Holt-Winters"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 08 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Proyectar: la recta, el suavizado exponencial y Holt-Winters

*En la tercera semana de diciembre de 2026, Valeria Saavedra necesita una proyección mensual de ventas para el presupuesto de 2027, y alguien en el comité va a decir «la recta de Excel dice otra cosa». Tomás Quintero no quiere discutir de gustos: quiere un método que se gane su lugar con datos que no vio. Este capítulo enseña qué supone cada método de proyección (la recta, el ingenuo, el suavizado exponencial y Holt-Winters), cómo se mide su error con una prueba hacia atrás y cuándo es mejor no proyectar. Harás tres laboratorios y una práctica con Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html.

En la tercera semana de diciembre de 2026, **Valeria Saavedra**, directora financiera de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), le escribe a **Tomás Quintero**, el analista de inteligencia de negocios (BI, *Business Intelligence*): «Para el presupuesto de 2027 necesito las ventas proyectadas mes por mes. En el comité alguien va a abrir Excel, va a sacar una recta y va a decir que el año termina en tal cifra. ¿Con qué método nos quedamos?».

Tomás sabe que hay muchas formas de proyectar y que todas parecen razonables al dibujarlas. Lo que no quiere es escoger por gusto o por la que se ve más elegante. Su idea: probar cada método sobre un pasado cuyo final conoce, y quedarse con el que mejor lo habría predicho. De eso trata el capítulo. Con lo visto antes, del capítulo [4](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html) viene el pronóstico de cierre con el calendario; del [5](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html), la separación de tendencia y estacionalidad; y del [7](https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html), qué hacer cuando cambia el régimen. Los **intervalos de predicción** (*prediction interval*, la banda de incertidumbre que toda proyección necesita) son del capítulo [9](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html).

Todos los datos del curso son **sintéticos**: la empresa, las personas y las cifras de Alimentos Ejemplo son inventadas para enseñar. Lo que se dice de autores y de productos lleva su fuente al final.

## Proyectar no es adivinar: es prolongar lo que la serie ha hecho bajo supuestos explícitos

> **Imagínalo así.** El navegante con estima. Antes del GPS (*Global Positioning System*, sistema de posicionamiento global), un navegante sin tierra a la vista calculaba dónde estaba el barco con tres datos: la velocidad, el rumbo y las horas transcurridas. No adivinaba: **prolongaba** lo que el barco venía haciendo. Y sabía bajo qué condición su cuenta era válida: «si el viento y la corriente siguen como hasta ahora». Si cambiaba la corriente, el punto estimado se alejaba del real. Una proyección es una estima: toma lo que la serie ha hecho y lo prolonga, y vale tanto como los supuestos que la sostienen.

Un método de proyección es una receta para prolongar el pasado, y cada receta esconde un **supuesto**: «la tendencia sigue igual», «este mes será como el del año pasado», «el nivel se corrige con cada dato». El problema nunca es proyectar, sino proyectar sin decir el supuesto: dos personas dibujan líneas distintas sobre los mismos datos y ninguna sabe por qué difieren. Un tablero (*dashboard*, el panel de indicadores) honesto dice qué método usa, qué supone y cuánto se ha equivocado en el pasado.

Hay otra razón para no confiar en una sola línea: la serie de ventas de Alimentos Ejemplo tiene una **estacionalidad** (*seasonality*, un patrón que se repite cada año) muy marcada, con un pico en diciembre. Veamos las ventas mensuales de los últimos años, en millones de dólares: diciembre de 2023, 9,75; diciembre de 2024, 9,95; diciembre de 2025, 10,20. El resto de los meses ronda 7 a 8,5. Un método que no sepa del calendario tratará cada diciembre como una sorpresa.

**Dónde vive cada método hoy** (a diciembre de 2026). En una hoja de cálculo: [Excel](https://support.microsoft.com/en-us/office/forecasting-functions-reference-897a2fe9-6595-4680-a0b0-93e0308d5f6e) trae `FORECAST.LINEAR` (la recta) y `FORECAST.ETS` (suavizado exponencial triple), y [Google Sheets](https://support.google.com/docs/answer/3094022) trae `FORECAST` (la recta). En las herramientas de BI: el panel de análisis de [Power BI](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-analytics-pane) ofrece pronóstico sobre gráficos de líneas, y [Tableau](https://help.tableau.com/current/pro/desktop/en-us/forecast_how_it_works.htm) documenta que su pronóstico usa modelos de suavizado exponencial. En código: la biblioteca de Python `statsmodels`, que usarás en la práctica. Y un asistente de inteligencia artificial (IA, *Artificial Intelligence*) puede escribir el código, pero no decide el método por ti (capítulo [16](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html)). Todos tienen la misma debilidad: dan una línea sin decirte cuánto confiar en ella.

## La proyección lineal: la recta de tendencia y su ingenuidad

La **proyección lineal** (*linear projection*) ajusta una recta a todos los datos y la prolonga. «Ajustar» es buscar la recta que deja menos error cuadrático (el método de los **mínimos cuadrados**, *least squares*, que ya usamos en el capítulo 7). En Python es una línea, `np.polyfit`; en Excel, `FORECAST.LINEAR`.

Con los 36 meses de diciembre de 2022 a noviembre de 2025, la recta de Alimentos Ejemplo sube unos **19 mil dólares por mes** (US$0,019 M) y proyecta, para diciembre de 2025, **US$7,98 M**. Lo que se vendió fue **US$10,20 M**. Un error de 2,22 millones, el 22 %.

La recta es **ingenua** por una razón: no sabe que existe el calendario. Para ella, el pico de diciembre es un punto un poco alto que hay que promediar con los demás. Su proyección sube suave y pareja, mes tras mes, y atraviesa diciembre sin notarlo. Funciona bien cuando la serie es casi una línea (clientes activos, con pendiente estable) y mal cuando tiene temporadas, giros o saltos (capítulo 7).

## El método ingenuo y el ingenuo estacional: la vara con que se mide cualquier modelo

El **método ingenuo** (*naive method*) proyecta el último dato: «el mes que viene será igual que este». El **ingenuo estacional** (*seasonal naive*) proyecta el mismo mes del año pasado: «diciembre será como diciembre pasado». Son lo más simple que se puede hacer, y tienen un valor especial: **son la vara con que se mide cualquier otro modelo**. Si un método complicado no le gana al ingenuo estacional, no vale la pena la complicación. Es la idea que usan los libros de pronóstico como el de Hyndman y Athanasopoulos ([*Forecasting: Principles and Practice*](https://otexts.com/fpp3/toolbox.html#sec-simple-methods), 3.ª edición, en línea).

Con los mismos 36 meses, el ingenuo proyecta 7,94 todo el tiempo (el dato de noviembre de 2025) y el estacional proyecta, para diciembre de 2025, el 9,95 de diciembre de 2024. Le falta el crecimiento: las ventas de los últimos 12 meses (US$95,01 M) superan en un **3,7 %** a las de los 12 anteriores (US$91,58 M). Si se multiplica el ingenuo estacional por 1,037 se obtiene el **ingenuo estacional con crecimiento**: 9,95 × 1,037 = 10,32 para diciembre. Es la misma idea con que el capítulo 4 proyectó el cierre del año. Es una receta casera, no un método con nombre propio de los libros, y por eso se escribe así.

*Diagrama: **Siete métodos, ordenados de menos a más supuestos.** Para cada uno, lo que supone y cuándo se rompe: el ingenuo (mañana será igual que hoy; falla con tendencia o temporada), el ingenuo estacional (este mes será como el del año pasado; se queda atrás si hay crecimiento), el estacional con crecimiento (lo mismo, por lo que creció el último año), la recta (la tendencia sube siempre lo mismo; falla con temporadas o giros), el suavizado simple (el nivel se mueve; sin tendencia ni temporada), Holt (nivel y tendencia; sin temporada) y Holt-Winters (nivel, tendencia y temporada; necesita dos temporadas de historia). En verde, los que conocen la temporada.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html#08-diagrama-1))

## Suavizado exponencial simple y de Holt: nivel y tendencia que se actualizan con cada dato

El **suavizado exponencial** (*exponential smoothing*) es una familia de métodos que mantiene un estado interno (el **nivel**, y a veces la tendencia y la temporada) y lo corrige con cada dato nuevo, dándole más peso a lo reciente que a lo viejo. El nombre viene de que el peso de los datos viejos se apaga de forma exponencial; si recuerdas la **media móvil exponencial** del capítulo 5, es la misma idea. La fórmula del **suavizado simple** es una sola línea, y se lee con palabras:

> **nivel nuevo = α × dato nuevo + (1 − α) × nivel anterior**

El número **α** (alfa, entre 0 y 1) es cuánta de la sorpresa se lleva el nivel. Si el nivel era 7,90, entra un dato de 8,10 y α vale 0,3, el nivel nuevo es 0,3 × 8,10 + 0,7 × 7,90 = **7,96**: sube un poco, no copia el dato. Con α cerca de 1 el nivel persigue cada dato (ruido incluido); con α cerca de 0 casi no se mueve. El suavizado simple proyecta el nivel final como una línea plana: no sabe de tendencia.

El método de **Holt** agrega una segunda perilla, **β** (beta): una **tendencia** (*trend*) que también se actualiza con cada dato. La proyección es «nivel más h veces la tendencia», una recta que puede cambiar de inclinación. Esa recta puede seguir subiendo sin freno; la variante de **tendencia amortiguada** (*damped trend*) agrega un factor que va aplanando la pendiente a medida que crece el horizonte, de modo que la proyección sube cada vez menos y se acerca a un techo. Es más prudente para horizontes largos, y el capítulo 9 la prefiere para proyectar todo 2027. El método se debe a Charles C. Holt, que lo describió en 1957 en un memorando de la Oficina de Investigación Naval de EE. UU. (*Office of Naval Research*, ONR), reimpreso en 2004 en el *International Journal of Forecasting* ([Holt, 2004](https://doi.org/10.1016/j.ijforecast.2003.09.015)); la forma simple se atribuye a Robert G. Brown (1956), según la [reseña de Wikipedia](https://en.wikipedia.org/wiki/Exponential_smoothing).

Con las ventas de Alimentos Ejemplo ocurre algo instructivo. Al pedirle a `statsmodels` que halle los mejores α y β para los 36 meses, los dos suavizados quedan casi en **cero**: el simple se queda con el promedio de los 36 meses (7,62, que es justo el promedio de los 36 meses) y Holt, con una recta, la misma de antes. Los dos proyectan unos 7,6 u 8 millones para diciembre de 2025. ¿Por qué? Porque ninguno de los dos sabe de temporadas: para ellos el pico de diciembre es ruido, y con tanto «ruido» lo mejor que pueden hacer es no moverse. Es el síntoma de aplicar un método a una serie que no cumple su supuesto.

## Holt-Winters: nivel, tendencia y estacionalidad, aditivo y multiplicativo

**Holt-Winters** (*Holt-Winters*) agrega la tercera pieza que le faltaba a Holt: la estacionalidad. Mantiene un **nivel**, una **tendencia** y un **factor por cada mes del año**, y corrige los tres con cada dato nuevo, con tres perillas: α para el nivel, β para la tendencia y **γ** (gamma) para el factor del mes. Lo extendió Peter R. Winters en 1960 (*Management Science*, vol. 6, n.º 3, «Forecasting Sales by Exponentially Weighted Moving Averages»).

*Diagrama: **Cómo se actualiza Holt-Winters con cada dato.** Entra el dato del mes y se compara con lo que el modelo esperaba, que es (nivel + tendencia) × el factor de ese mes. La sorpresa corrige el nivel (α), la tendencia (β) y el factor de ese mes (γ). Con el estado nuevo se proyecta: (nivel + h × tendencia) × factor del mes proyectado. Ejemplo con el modelo a noviembre de 2025: (8,09 + 1 × 0,023) × 1,292 = 10,48 millones para diciembre de 2025.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html#08-diagrama-2))

Hay dos versiones, según cómo actúa la temporada:

- **Multiplicativa** (*multiplicative*): la temporada **multiplica** el nivel. Diciembre vende «1,29 veces lo normal». Es lo que conviene cuando el pico crece con el negocio: si las ventas suben 10 %, el pico de diciembre también.
- **Aditiva** (*additive*): la temporada **suma** una cantidad fija. Diciembre vende «2,3 millones más». Conviene cuando el pico no depende del tamaño del negocio.

El modelo multiplicativo de Alimentos Ejemplo aprendió, con los 36 meses, un nivel base de **US$8,09 M**, una tendencia de **US$23 mil por mes** y un factor para cada mes: **diciembre 1,29**, enero 0,92, febrero 0,88 y el resto entre 0,97 y 1,02. (Los capítulos 4 y 5 dan 1,28 para diciembre: allá se calcula con los 48 meses y el método clásico; aquí Holt-Winters aprende el factor solo con los 36 meses de ajuste. Es la misma temporada estimada con otros datos.) Dice, en palabras de gerente: «sin temporada se vendería 8,1 millones al mes; diciembre trae casi un tercio más, enero y febrero un poco menos». Con ese modelo, la proyección de diciembre de 2025 es de US$10,48 M, contra 10,20 reales.

*Diagrama: **Tres proyecciones de seis meses contra lo que pasó.** Con los 36 meses hasta noviembre de 2025, la recta proyecta unos 8 millones por mes y no conoce el pico de diciembre: falla por 2,22 millones en diciembre de 2025, cuando se vendió 10,20. El ingenuo estacional con crecimiento da 10,32 para diciembre. Holt-Winters da 10,48 y acierta el resto de los meses con errores de menos de 0,15 millones.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html#08-diagrama-3))

> **Laboratorio interactivo: Recta contra Holt-Winters**
>
> Siete métodos ajustados con los 36 meses de Alimentos Ejemplo hasta noviembre de 2025. Marca los que quieres ver y mueve el deslizador de meses para ver hasta dónde llega cada uno; la línea negra es lo que pasó de verdad. La tabla se reordena con el error de cada método para el horizonte elegido. Prueba con 1 mes (solo diciembre), con 6 y con 12, y mira qué pasa con el error de la recta.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html#08-lab-1

> **Laboratorio interactivo: Perillas del suavizado**
>
> Holt-Winters sobre las mismas ventas, con tres deslizadores: α (nivel), β (tendencia) y γ (estacionalidad). Mira cómo cambian el ajuste a los 36 meses y la proyección de los seis siguientes, y qué cree el modelo del nivel, de la tendencia y del factor de diciembre. Prueba «Todo al máximo» y «Los de statsmodels», y compara el error de ajuste con el error de prueba.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html#08-lab-2

Un detalle que sale del laboratorio: `statsmodels` encontró α = 0,27 y β y γ = 0. Con una temporada estable y una tendencia estable, lo mejor es no corregir la tendencia ni la forma de la temporada con cada dato, solo el nivel. Si la temporada de la empresa cambiara, γ sería mayor. Además, no hay un único «mejor»: con una combinación como α = 0,4, β = 0,4 y γ = 0,8 el error de la prueba de seis meses es menor (0,059 contra 0,099) aunque el ajuste a los 36 meses es peor (0,104 contra 0,068). Un solo examen de seis meses no alcanza para escoger perillas; habría que probarlas en varios cortes, que es lo que hace la siguiente sección.

Y la versión **aditiva** del método, en esta serie, da un error aún menor (0,060 millones de error absoluto medio y 0,7 % de error porcentual) que la multiplicativa (0,099 millones y 1,1 %); la sección siguiente explica estas dos medidas. No hay una versión «correcta» en abstracto: la elige la prueba hacia atrás, no el gusto. En el resto del capítulo, Holt-Winters es la multiplicativa con tendencia aditiva, que es la que usan los laboratorios.

## Medir el error de una proyección: MAE, MAPE y la prueba con datos que el modelo no vio

El error de una proyección es la distancia entre lo proyectado y lo que pasó. Hay dos formas habituales de resumirlo en un número:

- El **error absoluto medio** (*Mean Absolute Error*, **MAE**): el promedio de los errores sin signo, en las mismas unidades que el dato (aquí, millones de dólares). Responde «¿cuánto me equivoco en promedio?». ([Wikipedia: MAE](https://en.wikipedia.org/wiki/Mean_absolute_error)).
- El **error porcentual absoluto medio** (*Mean Absolute Percentage Error*, **MAPE**): el promedio de los errores sin signo divididos por el valor real, en porcentaje. Responde «¿qué proporción me equivoco?». Es fácil de comunicar («nos equivocamos 1,1 %»), pero no sirve cuando el dato real puede ser cero o muy pequeño. ([Wikipedia: MAPE](https://en.wikipedia.org/wiki/Mean_absolute_percentage_error)).

Para la recta, en los seis meses de diciembre de 2025 a mayo de 2026, los errores son 2,22, 0,45, 0,72, 0,11, 0,05 y 0,28 millones: MAE = 0,638 millones. Divididos por lo real, son 21,8 %, 6,0 %, 9,9 %, 1,3 %, 0,6 % y 3,3 %: MAPE = 7,2 %. Casi todo el error está en un solo mes, diciembre.

La regla más importante del capítulo es esta: **el error se mide con datos que el modelo no vio**. Un método puede ajustar muy bien el pasado y fallar en el futuro. Por eso se hace una **prueba hacia atrás** (*backtesting*): se corta la serie en una fecha, se ajusta el método solo con lo anterior, se proyecta lo que sigue y se compara con lo que pasó de verdad. En Alimentos Ejemplo: se ajusta con los 36 meses de diciembre de 2022 a noviembre de 2025 y se proyectan los 6 meses de diciembre de 2025 a mayo de 2026, que incluyen el pico de diciembre. Es como el examen que se toma con preguntas que el alumno no vio al estudiar.

*Diagrama: **La prueba hacia atrás.** Arriba, los 48 meses: los primeros 36 ajustan el método, los 6 siguientes se reservan como examen y los últimos 6 quedan libres. En el medio, la misma prueba repetida con cortes distintos, para no depender de un solo caso (la idea de la validación cruzada de series de tiempo, que describe el [capítulo 5.10 de Hyndman y Athanasopoulos](https://otexts.com/fpp3/toolbox.html#sec-tscv)). Abajo, las cuentas del MAE y del MAPE con el ejemplo de la recta: MAE 0,64 millones y MAPE 7,2 %.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html#08-diagrama-4))

Los resultados de la prueba hacia atrás de seis meses, con los siete métodos, son:

| Método | MAE (US$ M) | MAPE (%) |
|---|---|---|
| Holt-Winters (multiplicativo, tendencia aditiva) | 0,099 | 1,1 |
| Ingenuo estacional con crecimiento | 0,115 | 1,4 |
| Ingenuo estacional | 0,358 | 4,4 |
| Recta de tendencia | 0,638 | 7,2 |
| Holt | 0,638 | 7,2 |
| Ingenuo (último dato) | 0,662 | 7,4 |
| Suavizado simple | 0,767 | 8,4 |

*Diagrama: **Error de cada método en la prueba hacia atrás de seis meses.** De menor a mayor error porcentual medio: Holt-Winters 1,1 %, estacional con crecimiento 1,4 %, ingenuo estacional 4,4 %, recta y Holt 7,2 %, ingenuo 7,4 % y suavizado simple 8,4 %. Holt-Winters gana, pero el ingenuo estacional con crecimiento queda muy cerca con una cuenta de una línea.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html#08-diagrama-5))

Tres lecturas del corte de la práctica. Primera: en este corte **Holt-Winters gana**, pero por poco sobre un método casero que cabe en una celda de Excel (y en el laboratorio se verá que, con más cortes, empatan). Segunda: los métodos que no conocen la temporada (recta, Holt, ingenuo y simple) se equivocan entre 7 y 8 %, **peor que repetir el año pasado sin más** (4,4 %). Tercera: el error de **ajuste** es siempre menor que el de **prueba**: Holt-Winters ajusta los 36 meses con MAE 0,068 y falla 0,099 en los seis que no vio; la recta, 0,418 contra 0,638. Un modelo que solo se mide con los datos con que se entrenó parece mejor de lo que es.

> **Laboratorio interactivo: Prueba hacia atrás**
>
> Corta la serie en el mes que quieras (desde noviembre de 2024 hasta mayo de 2026), elige cuántos meses proyectar y compara dos métodos con lo que pasó de verdad. Las barras muestran el error de los siete. Primero pulsa «Corte de la práctica» y verifica los números de la tabla. Después cambia el corte: ¿gana siempre Holt-Winters? ¿Qué pasa con la recta cuando la prueba no incluye diciembre? La línea de abajo cuenta en cuántos cortes gana cada método.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html#08-lab-3

Un solo corte puede engañar. Con 19 cortes posibles (de noviembre de 2024 a mayo de 2026) y seis meses de proyección, el error porcentual medio de cada método es: ingenuo estacional con crecimiento 1,09 %, Holt-Winters 1,13 %, ingenuo estacional 4,07 %, Holt 4,12 %, recta 4,13 %, suavizado simple 6,14 % e ingenuo 8,62 %. Es decir: los dos primeros **empatan**, y el casero gana en 11 de los 19 cortes contra 8 de Holt-Winters; con 12 meses de horizonte, el casero gana en 12 de 13. Holt-Winters ganó en el corte de la práctica, pero no es el campeón en general. Y la recta, que en ese corte fallaba 7,2 %, promedia 4,1 %: sus peores cortes son los que incluyen diciembre. En el laboratorio se ve además que el ingenuo (el último dato) falla por más de 29 % cuando el corte cae justo en diciembre, porque repite el pico seis meses. Por eso la prueba se hace con varios cortes, no con uno.

### Práctica (en la terminal): Una recta y un Holt-Winters sobre 36 meses, y seis meses de examen

Vas a ajustar los siete métodos con 36 meses de ventas sintéticas, proyectar 6 meses y compararlos con los 6 que reservaste. Necesitas Python 3 y conexión a Internet. Prepara un entorno virtual con las bibliotecas (el paso a paso está en [Programación en Python, entornos virtuales y pip](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)):

```
# Windows
python -m venv tableros
tableros\Scripts\activate
pip install pandas matplotlib statsmodels

# macOS y Linux
python3 -m venv tableros
source tableros/bin/activate
pip install pandas matplotlib statsmodels
```

Guarda este script como `proyeccion.py`:

```
import warnings
import numpy as np
import pandas as pd
from statsmodels.tsa.holtwinters import ExponentialSmoothing, Holt, SimpleExpSmoothing

warnings.filterwarnings("ignore")
URL = "https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-mensuales.csv"
df = pd.read_csv(URL)
y = df["ventas_usd"].to_numpy() / 1e6                # millones de dólares
hist, real = y[:36], y[36:42]                         # ajustar con 36 meses, reservar 6
meses = df["mes"][36:42].to_numpy()

# Cada método proyecta 6 meses
p = {}
b, a = np.polyfit(np.arange(36), hist, 1)
p["Recta"] = a + b * np.arange(36, 42)
p["Ingenuo"] = np.repeat(hist[-1], 6)
est = hist[-12:][:6]                                    # los mismos meses del año anterior
p["Ingenuo estacional"] = est
crec = hist[-12:].sum() / hist[-24:-12].sum()           # cuánto creció el último año
p["Estacional con crecimiento"] = est * crec
p["Suavizado simple"] = SimpleExpSmoothing(hist, initialization_method="estimated").fit().forecast(6)
p["Holt"] = Holt(hist, initialization_method="estimated").fit().forecast(6)
hw = ExponentialSmoothing(hist, trend="add", seasonal="mul", seasonal_periods=12,
                          initialization_method="heuristic").fit()
p["Holt-Winters"] = hw.forecast(6)

# Tabla de proyecciones y de errores
tabla = pd.DataFrame(p, index=meses).round(2)
tabla.insert(0, "Real", real.round(2))
print(tabla.to_string())
filas = []
for nombre, v in p.items():
    e = np.asarray(v) - real
    filas.append((nombre, np.abs(e).mean(), np.abs(e / real).mean() * 100))
res = pd.DataFrame(filas, columns=["Método", "MAE (US$ M)", "MAPE (%)"]).round(3)
print(res.to_string(index=False))

# ¿En qué meses se equivoca más cada uno? (error absoluto por mes)
err = pd.DataFrame({n: np.abs(np.asarray(v) - real) for n, v in p.items()}, index=meses).round(2)
print(err[["Recta", "Ingenuo estacional", "Holt-Winters"]].to_string())

# Lo que el modelo aprendió: parámetros de Holt-Winters
print("alfa, beta, gamma:", round(hw.params["smoothing_level"], 3),
      round(hw.params["smoothing_trend"], 3), round(hw.params["smoothing_seasonal"], 3))

# Ajuste (con datos vistos) contra predicción (con datos que no vio)
mae_ajuste = np.abs(hist - hw.fittedvalues).mean()
mae_prueba = np.abs(p["Holt-Winters"] - real).mean()
print(f"Holt-Winters: error de ajuste {mae_ajuste:.3f}; error en la prueba {mae_prueba:.3f}")
ajuste_recta = np.abs(hist - (a + b * np.arange(36))).mean()
print(f"Recta: error de ajuste {ajuste_recta:.3f}; error en la prueba {np.abs(p['Recta'] - real).mean():.3f}")
```

Ejecútalo:

```
# Windows
python proyeccion.py

# macOS y Linux
python3 proyeccion.py
```

Con `statsmodels` 0.15 debería imprimir lo siguiente (otras versiones pueden diferir en los últimos decimales):

```
          Real  Recta  Ingenuo  Ingenuo estacional  Estacional con crecimiento  Suavizado simple  Holt  Holt-Winters
2025-12  10.20   7.98     7.94                9.95                       10.32              7.62  7.98         10.48
2026-01   7.55   8.00     7.94                7.18                        7.45              7.62  8.00          7.51
2026-02   7.30   8.02     7.94                6.90                        7.16              7.62  8.02          7.18
2026-03   8.15   8.04     7.94                7.89                        8.19              7.62  8.04          8.13
2026-04   8.00   8.05     7.94                7.60                        7.88              7.62  8.05          7.95
2026-05   8.35   8.07     7.94                7.88                        8.18              7.62  8.07          8.25
                    Método  MAE (US$ M)  MAPE (%)
                     Recta        0.638     7.153
                   Ingenuo        0.662     7.388
        Ingenuo estacional        0.358     4.442
Estacional con crecimiento        0.115     1.409
          Suavizado simple        0.767     8.419
                      Holt        0.638     7.153
              Holt-Winters        0.099     1.130
         Recta  Ingenuo estacional  Holt-Winters
2025-12   2.22                0.25          0.28
2026-01   0.45                0.37          0.04
2026-02   0.72                0.40          0.12
2026-03   0.11                0.26          0.02
2026-04   0.05                0.40          0.05
2026-05   0.28                0.47          0.10
alfa, beta, gamma: 0.272 0.0 0.0
Holt-Winters: error de ajuste 0.068; error en la prueba 0.099
Recta: error de ajuste 0.418; error en la prueba 0.638
```

Después cambia `seasonal="mul"` por `seasonal="add"` y vuelve a ejecutar.

**Qué observar:** (1) Holt-Winters gana con MAE de 0,099 y MAPE de 1,1 %; la recta pierde con 0,638 y 7,2 %, más de seis veces el error. (2) La recta falla sobre todo en diciembre (2,22 millones de error); en marzo, abril y mayo es casi tan buena como los demás. El promedio engaña: casi todo su error viene de un solo mes. (3) El ingenuo estacional con crecimiento, una cuenta de una línea, queda muy cerca de Holt-Winters. (4) El error de ajuste es menor que el de prueba en los dos métodos. (5) Con `seasonal="add"` el error de Holt-Winters baja (MAE 0,060): la versión de la temporada también se elige con la prueba hacia atrás.

## Cuándo no proyectar: poca historia, cambios de régimen y eventos únicos; el fondo, en «Series de tiempo»

Hay tres situaciones en que la mejor proyección es no hacer una, o hacerla con mucha cautela:

- **Poca historia.** Holt-Winters aprende un factor por cada mes del año: necesita al menos **dos temporadas completas** (24 meses en datos mensuales) para distinguir una temporada de un año raro. Con 14 meses de historia no hay forma de saber si el pico de diciembre es regla o accidente. Ahí se usa el ingenuo estacional, o se espera.
- **Cambios de régimen.** Si hubo un escalón o un giro (capítulo [7](https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html)), la historia previa describe un sistema que ya no existe. Se reinicia la base y se muestran **escenarios** (*scenarios*, versiones alternativas de la proyección según un supuesto distinto) en lugar de una línea (capítulo 9).
- **Eventos únicos.** La parada de la línea de pastas de agosto de 2026, una promoción o un cambio de política no se repiten y nadie puede proyectarlos. Se marcan, se tratan aparte y se evita que el modelo los aprenda como si fueran regla.

*Diagrama: **Tres preguntas antes de proyectar.** ¿Hay al menos dos temporadas completas? Si no, poca historia: ingenuo estacional o esperar. ¿Cambió el régimen hace poco? Si sí, reiniciar la base y mostrar escenarios. ¿Hay un evento único en la historia o adelante? Si sí, marcarlo y tratarlo aparte. Si no hay ninguna alarma, proyectar con el método más simple que gane la prueba hacia atrás y mostrar el error medido.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html#08-diagrama-6))

Una proyección tampoco es una promesa. Un método puede ganar en la prueba y fallar mañana porque el mundo cambió. Lo que sí cuida el tablero es decir el método, el supuesto, el error medido en el pasado y la fecha desde la que se proyecta. Cómo se muestra la incertidumbre, con una banda y escenarios, es el tema del capítulo [9](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html). El fondo matemático (los modelos ETS, de *Error, Trend, Seasonal*, y ARIMA, de *AutoRegressive Integrated Moving Average*, cómo se estiman las perillas, los supuestos de cada uno) está en «[Series de tiempo](https://aaramirez.github.io/mate-series-de-tiempo/temario.html)».

> **En la práctica.** Tomás le muestra a Valeria la tabla de la prueba hacia atrás y le dice: «La recta de Excel se equivocaría 7 % en promedio y 22 % en diciembre. Holt-Winters, 1,1 %. Y repetir el año pasado con el crecimiento, 1,4 %; con 19 cortes distintos, esos dos empatan». Decide quedarse con Holt-Winters como proyección (porque permite armar una banda de incertidumbre) y con el ingenuo estacional con crecimiento como vara de control: si algún día Holt-Winters no le gana, se vuelve al más simple. Entonces repite con los 48 meses disponibles: Holt-Winters proyecta diciembre de 2026 en **US$10,81 M** (el ingenuo estacional con crecimiento, 10,66; el del capítulo 4, 10,68: el capítulo 4 multiplica el diciembre de 2025 por el crecimiento de enero a noviembre de 2026, 89,05 ÷ 85,06, y este capítulo, por el de los últimos 12 meses completos; por eso difieren en dos centésimas), con lo cual el año cerraría en unos **US$99,9 M**, el 98,9 % de la meta de 101,0 M. Misma conclusión que el capítulo 4: no se llega a la meta del año, por poco. En el tablero deja la proyección, el nombre del método, el error de la prueba («MAPE de 1,1 % en seis meses») y la fecha de los datos. Con qué se hace: `statsmodels` o `FORECAST.ETS` en Excel; las herramientas de BI traen un pronóstico integrado que conviene probar con el mismo examen; y un asistente de IA puede escribir el código de la prueba, pero la decisión de qué método usar sale de los números del examen y no de una recomendación.

La idea clave: **El mejor método de proyección es el que mejor predice datos que no vio, no el que mejor se ajusta al pasado.**

### Pruébate

- **¿Qué supone la proyección lineal y por qué falla con las ventas de Alimentos Ejemplo en diciembre?**
  Respuesta: Supone que la serie sube siempre lo mismo. Las ventas tienen un pico estacional de diciembre que la recta toma como ruido: proyecta unos 8 millones y se vendieron 10,20, un error de 22 %.
- **¿Para qué sirve el método ingenuo estacional si es tan simple?**
  Respuesta: Es la vara de medir: si un método complicado no le gana, no vale la pena la complicación. Con los datos del capítulo, el ingenuo estacional con crecimiento (MAPE 1,4 %) queda muy cerca de Holt-Winters (1,1 %).
- **Si el nivel es 7,90, entra un dato de 8,10 y α = 0,3, ¿cuánto vale el nivel nuevo en el suavizado simple?**
  Respuesta: 0,3 × 8,10 + 0,7 × 7,90 = 7,96. Sube un poco, no copia el dato.
- **¿Qué tres piezas mantiene Holt-Winters y qué perilla corrige cada una?**
  Respuesta: El nivel (alfa), la tendencia (beta) y un factor por mes del año, la temporada (gamma).
- **Una recta ajusta los 36 meses con un error de 0,418 y falla 0,638 en los 6 que no vio. ¿Por qué se mide con datos que no vio?**
  Respuesta: Porque el error de ajuste es casi siempre menor que el de predicción: un método puede ajustar muy bien el pasado y fallar en el futuro. La prueba hacia atrás es el único examen justo.
- **Un tablero tiene solo 14 meses de ventas mensuales. ¿Conviene Holt-Winters?**
  Respuesta: No: necesita al menos dos temporadas completas (24 meses) para estimar un factor por mes. Conviene el ingenuo estacional, o esperar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **modelo ETS** (*Error, Trend, Seasonal*) y qué relación tiene con el suavizado exponencial de Holt-Winters?
   Pista: busca «ETS state space models Hyndman».
2. En la tendencia amortiguada, ¿cómo se elige el factor que aplana la pendiente (φ) y qué pasa cuando vale 1 y cuando vale cerca de 0?
   Pista: busca «damped trend phi Gardner McKenzie».
3. ¿Qué es la **validación cruzada de series de tiempo** con origen móvil (*rolling origin*) y por qué no se mezclan los datos al azar como en otros modelos?
   Pista: busca «time series cross validation rolling origin».
4. ¿Qué mide el **MASE** (*Mean Absolute Scaled Error*) y por qué se escala con el error del método ingenuo?
   Pista: busca «MASE mean absolute scaled error Hyndman».
5. ¿Qué es un modelo **ARIMA** y en qué se diferencia del suavizado exponencial?
   Pista: busca «ARIMA vs exponential smoothing».

### Para saber más

- [Hyndman y Athanasopoulos, Forecasting: Principles and Practice (3.ª ed.), en línea](https://otexts.com/fpp3/) · libro
- [Métodos simples de pronóstico: ingenuo, estacional y deriva](https://otexts.com/fpp3/toolbox.html#sec-simple-methods) · lectura
- [Suavizado exponencial y el método de Holt-Winters](https://otexts.com/fpp3/exponential-smoothing.html#sec-holt-winters) · lectura
- [Evaluar la exactitud de un pronóstico: MAE, MAPE y conjuntos de prueba](https://otexts.com/fpp3/toolbox.html#sec-accuracy) · lectura
- [Documentación de Holt-Winters en statsmodels](https://www.statsmodels.org/stable/generated/statsmodels.tsa.holtwinters.ExponentialSmoothing.html) · documentación
- [Holt (2004): el artículo clásico del suavizado](https://doi.org/10.1016/j.ijforecast.2003.09.015) · artículo
- [Tableau: cómo funciona el pronóstico](https://help.tableau.com/current/pro/desktop/en-us/forecast_how_it_works.htm) · documentación
- [Series de tiempo: temario](https://aaramirez.github.io/mate-series-de-tiempo/temario.html) · curso
