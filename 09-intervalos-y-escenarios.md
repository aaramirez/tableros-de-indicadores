---
titulo: "Intervalos de predicción y escenarios: por qué una proyección sin intervalo engaña"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 09 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Intervalos de predicción y escenarios: por qué una proyección sin intervalo engaña

*El jueves 17 de diciembre de 2026, Valeria Saavedra le pide a Tomás Quintero un sí o un no: ¿Alimentos Ejemplo llega en 2027 a los US$104,96 millones del presupuesto? La proyección de Tomás da 104,1 millones y la tentación es contestar «no». Este capítulo enseña por qué esa línea sola engaña, qué dice de verdad un intervalo al 80 % o al 95 %, por qué la banda se abre con el horizonte, cómo se arman escenarios con supuestos escritos, cómo se pasa del sí o no a una probabilidad y cómo se habla de todo eso con la gerencia sin asustar ni dar falsa seguridad. Harás tres laboratorios y una práctica con Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html.

El jueves 17 de diciembre de 2026, **Valeria Saavedra**, directora financiera de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), se acerca al puesto de **Tomás Quintero**, el analista de inteligencia de negocios (BI, *Business Intelligence*). El presupuesto provisional de 2027, el caso base del plan de la empresa ([«Planificación estratégica»](https://aaramirez.github.io/planificacion-estrategica/13-del-plan-al-presupuesto.html)), fija ventas de **US$104,96 millones**. Valeria no quiere una explicación, quiere una respuesta: «Dame un sí o un no, Tomás. ¿Llegamos?».

Tomás proyecta 2027 con la misma familia de métodos del capítulo [8](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html) (Holt-Winters), en su variante con **tendencia amortiguada** (*damped trend*): la pendiente se va aplanando a medida que el horizonte se aleja. La prefiere para 2027 porque es un año entero adelante y no conviene estirar la pendiente de 2026 doce meses más; sin amortiguar, el mismo método daría 103,25 millones y una probabilidad de cumplir de 0,0 %. Con la amortiguada, 2027 cerraría en **104,1 millones**, 0,8 millones por debajo. La respuesta fácil es «no». Pero Tomás sabe que esa línea es solo el centro de lo que puede pasar, y que contestar «no» con la seguridad de una línea sería tan engañoso como contestar «sí». Este capítulo es lo que hace en vez de eso, en el **tablero** (*dashboard*) de ventas.

Todos los datos son **sintéticos**: la empresa, las personas y las cifras de Alimentos Ejemplo son inventadas para enseñar. Lo que se dice de autores, métodos y productos lleva su fuente. De los capítulos anteriores usamos tres cosas: la proyección y su error ([capítulo 8](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html)), el cambio de régimen que obliga a reiniciar la base de la proyección ([capítulo 7](https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html)) y la **meta prorrateada** (*prorated target*), la meta repartida en el calendario ([capítulo 4](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html)).

## El cono del pronóstico del huracán: la trayectoria más probable y la zona donde puede ir

Cuando un huracán se acerca, el servicio meteorológico no dibuja una línea: dibuja una línea con un **cono** (*cone of uncertainty*, cono de incertidumbre) que se ensancha hacia adelante. La línea es la trayectoria más probable del centro de la tormenta. El cono es la zona por donde puede ir de verdad.

El Centro Nacional de Huracanes de Estados Unidos explica cómo se construye ([fuente](https://www.nhc.noaa.gov/aboutcone.shtml)): se dibujan círculos a lo largo de la trayectoria, a las 12, 24, 36, 48, 60, 72, 96 y 120 horas, y el tamaño de cada círculo se fija para que **dos tercios** de los errores históricos de cinco años quepan dentro. Para 2026, en el Atlántico, el círculo mide 25 millas náuticas a las 12 horas y 200 a las 120 horas: ocho veces más. Dos cosas de ese cono valen para cualquier tablero:

- **La línea no es la promesa.** Nadie dice que la tormenta pasará exactamente por la línea. Y como el cono cubre dos tercios de los casos históricos, en uno de cada tres el centro termina fuera de él.
- **Cuanto más lejos, más ancho.** A 12 horas el cono es estrecho porque lo que viene casi ya está decidido; a cinco días es enorme.

Las ventas de Alimentos Ejemplo se comportan igual. Una proyección de ventas es una trayectoria con un cono: el centro es lo que dice el método y la banda es la zona donde pueden terminar las ventas reales. Dibujar solo el centro es como anunciar «el huracán llegará a este punto de la costa» sin decir que el cono cubre tres ciudades.

*Diagrama: **Dos conos que se abren con el horizonte.** A la izquierda, el cono de un huracán: de un radio de 25 millas náuticas a las 12 horas a uno de 200 a las 120 (Atlántico, 2026), construido para que dos tercios de los errores pasados quepan dentro. A la derecha, la proyección acumulada de las ventas de 2027 con su banda al 80 %, dibujada alrededor de la línea central: ±0,09 millones de dólares en enero y ±0,84 en diciembre, unas diez veces más ancha. En los dos, lo que está lejos se sabe menos.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html#09-diagrama-1))

**Con qué se hace.** Casi todas las herramientas que proyectan dibujan la banda: la función `FORECAST.ETS.CONFINT` de Excel calcula el margen del intervalo ([referencia](https://support.microsoft.com/en-us/office/forecasting-functions-reference-897a2fe9-6595-4680-a0b0-93e0308d5f6e)), el panel de análisis de Power BI trae un pronóstico con nivel de confianza ajustable ([documentación](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-analytics-pane)) y Tableau dibuja «bandas de predicción» ([documentación](https://help.tableau.com/current/pro/desktop/en-us/forecast_how_it_works.htm)). El capítulo [14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html) compara las herramientas.

## Intervalo de predicción: lo que sí significa un 80 % o un 95 % y lo que no

Un **intervalo de predicción** (*prediction interval*) es una banda dentro de la cual se espera que caiga el valor futuro con una probabilidad dicha de antemano. Esa probabilidad se llama **nivel de confianza** (*confidence level*). Hyndman y Athanasopoulos lo definen así en su libro de pronósticos: «un intervalo de predicción da un intervalo dentro del cual esperamos que caiga el valor futuro con una probabilidad especificada» ([*Forecasting: Principles and Practice*, 3.ª ed., capítulo 5](https://otexts.com/fpp3/prediction-intervals.html)).

¿Cómo se obtiene? Con una idea sencilla. El método de proyección mira cuánto se equivocó en el pasado (sus **residuos** (*residuals*), la diferencia entre lo que ajustó y lo que pasó). Después simula miles de futuros posibles: cada uno prolonga la proyección y le agrega errores parecidos a los del pasado. Para 2027, Tomás simula 10.000 futuros y ordena sus cierres anuales de menor a mayor. Si descarta el 10 % más bajo y el 10 % más alto, lo que queda es la **banda al 80 %**; si descarta 2,5 % de cada lado, la banda al 95 %. Tableau y otras herramientas usan la misma idea de «bandas simuladas» cuando el modelo tiene **estacionalidad** (*seasonality*) multiplicativa ([documentación](https://help.tableau.com/current/pro/desktop/en-us/forecast_how_it_works.htm)).

Con los datos de Alimentos Ejemplo y el método de Holt-Winters de la misma familia del [capítulo 8](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html), con tendencia amortiguada, el cierre de 2027 sale así:

| Nivel de confianza | Banda del cierre de 2027 | Ancho |
|---|---|---|
| Proyección central | 104,1 M |  |
| 80 % | de 103,3 a 105,0 M | 1,7 M |
| 95 % | de 102,9 a 105,4 M | 2,6 M |

Para ganar confianza se paga con ancho: la banda al 95 % es más de la mitad más ancha que la del 80 %. No existe una banda angosta y segura al mismo tiempo. Y el nivel es una convención: 80 %, 90 % y 95 % son los más usados; lo importante es que el tablero diga cuál usó.

Lo que sí significa un 80 %: si el mismo método se aplicara a muchos años idénticos, en unos 80 de cada 100 el cierre real caería dentro de la banda. Lo que **no** significa:

- **No es «todo lo que puede pasar».** Veinte de cada cien años quedan fuera: diez por debajo y diez por encima.
- **No es una garantía sobre lo que el modelo no vio.** La banda solo mide el ruido que la serie mostró en el pasado. Una parada de línea como la de agosto de 2026, que bajó las ventas cerca de 10 % durante dos semanas, no está en una banda calculada con años sin paradas. Para eso sirven los escenarios, más abajo.
- **No dice que los extremos sean tan probables como el centro.** Es más probable que el cierre caiga cerca de 104,1 M que cerca de 103,3 o de 105,0 M.
- **No es un intervalo de confianza.** Se parecen en el nombre, pero el de confianza habla de un promedio desconocido y el de predicción, de un dato futuro; por eso el de predicción siempre es más ancho.

## Por qué la banda se abre con el horizonte

El **horizonte** (*forecast horizon*) es cuántos periodos hacia adelante se proyecta. La proyección del mes próximo parte de datos que ya conocemos; la del mes diez se apoya en las proyecciones de los nueve meses anteriores, cada una con su error, y los errores se acumulan.

Se ve en las cifras de Alimentos Ejemplo. Al proyectar el acumulado de 2027 mes a mes, la banda al 80 % mide ±0,09 millones en enero y ±0,84 en diciembre, casi diez veces más. En el huracán, el radio del cono crece ocho veces de 12 a 120 horas. Hay dos razones. La primera es que cada mes agrega un tramo nuevo con su propia incertidumbre. La segunda, más sutil, es que el nivel y la tendencia del método también se pueden equivocar, y ese error se arrastra y se multiplica con cada paso.

Hay un consuelo: la banda se cierra cuando llegan datos. Si en marzo de 2027 se vuelve a proyectar con los tres meses ya vendidos, el cono de abril a diciembre arranca desde un punto conocido y es más estrecho. Por eso un tablero serio **reproyecta cada mes** y la banda del cierre del año se va cerrando hasta ser cero en diciembre.

*Diagrama: **La banda se abre con el horizonte.** La proyección acumulada de 2027 contra la meta prorrateada (la línea del cero, la meta de 104,96 M repartida con el perfil de la proyección). La línea baja de 0,06 M por debajo de la meta en enero a 0,81 M por debajo en diciembre. Las bandas al 80 % y al 95 % se abren de ±0,09 a ±0,84 M (la del 80 %). La meta cae dentro de la banda al 80 % en enero, febrero y diciembre; de marzo a noviembre queda por encima. Con la banda al 95 %, queda dentro todos los meses.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html#09-diagrama-3))

> **Laboratorio interactivo: Banda de predicción**
>
> La proyección acumulada de las ventas de 2027 de Alimentos Ejemplo contra la meta prorrateada (el cero del gráfico). Cambia el nivel de confianza entre 80, 90 y 95 % y mira cómo se ensancha la banda. Después mueve el deslizador de mes de enero a diciembre y fíjate en dos cosas: cuánto mide la banda en ese mes y en cuántos meses la meta cae dentro de ella. Prueba el 80 % y cuenta los meses; después el 95 %.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html#09-lab-1

## La línea sola engaña: el caso de la meta que cae dentro de la banda

Volvamos a Valeria. La línea de Tomás termina en 104,1 y la meta es 104,96. Si el tablero muestra solo la línea y la meta, cualquiera lee lo mismo: «no se llega, por 0,8 millones». Es un sí o un no con la autoridad de un número.

Con la banda al lado, la lectura cambia. El 80 % del cierre va de 103,3 a 105,0 millones, y la meta de 104,96 queda **justo en el borde alto**, apenas dentro. La línea decía «no»; la banda dice «es improbable, pero no imposible». Son dos mensajes distintos con la misma proyección, y el segundo es el verdadero.

El engaño funciona en los dos sentidos. Si la línea hubiera dado 105,1 M, el tablero mostraría «se llega» con la misma seguridad, y la banda mostraría que la meta queda cerca de la mitad de los casos posibles. Lo peligroso es el sí o no que sale de comparar un número con una meta, cuando la meta cae dentro de la banda. La regla práctica tiene tres casos:

- **Meta por encima de la banda:** no se llega, salvo un golpe de suerte raro.
- **Meta dentro de la banda:** el resultado está abierto, y la pregunta correcta es cuánto cuesta moverlo.
- **Meta por debajo de la banda:** se llega, salvo un golpe de mala suerte raro.

Esta es la misma lógica del **semáforo** (*RAG status*, *traffic light*) de ritmo que viste en el capítulo [3](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html), pero aplicada al cierre: el color de una proyección debería salir de dónde cae la meta respecto de la banda, no de si la línea central quedó arriba o abajo. Y como siempre, con texto además del color («En ritmo», «Atrasado», «En riesgo»).

> **Laboratorio interactivo: Línea contra cono**
>
> La misma proyección de 2027 dibujada de dos formas. Primero mira solo la línea y, antes de ver el cono, apuesta con el deslizador qué probabilidad crees que hay de superar la meta de 104,96 M. Después pulsa «Línea con cono» y compara tu apuesta con la probabilidad que calculan los 10.000 futuros simulados. Repítelo con otra apuesta y mira si la línea sola te empujó a un «imposible».
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html#09-lab-3

## Escenarios: optimista, base y pesimista, con supuestos escritos

La banda mide el **ruido**: lo que el modelo ya vio en los datos. No sabe nada de decisiones ni de cambios del entorno. Para eso están los **escenarios** (*scenarios*): trayectorias completas construidas con supuestos distintos, que alguien escribió y que cualquiera puede discutir. Un escenario no dice «qué tan probable» sino «qué pasaría si». La planificación estratégica los usa con otro fin, imaginar futuros lejanos ([«Planificación estratégica», escenarios Shell](https://aaramirez.github.io/planificacion-estrategica/08-escenarios-shell.html)); aquí son más modestos: la misma proyección de ventas con tres juegos de supuestos.

Las ventas de un año son el resultado de tres cosas. Cuántas cajas se venden (el **volumen**), a qué precio por caja, en dólares, y qué productos y canales componen la venta (la **mezcla**: una venta que se inclina hacia presentaciones más caras sube el ingreso por caja). En palabras: ventas = base × (1 + volumen) × (1 + precio) × (1 + mezcla), con una base anual de 100 millones (2.000.000 de cajas a US$50). El precio en dólares ya incluye el tipo de cambio: si el precio en pesos sube 7 % y el peso pasa de 1.000 a 1.050 por dólar, el precio en dólares sube 1,9 %; si la devaluación es mayor, baja ([«Planificación estratégica», inflación y tipo de cambio](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html)).

Con esa cuenta, los tres escenarios de Tomás, con sus supuestos escritos:

|  | Pesimista | Base | Optimista |
|---|---|---|---|
| Volumen de cajas | +1,0 % | +3,0 % | +5,0 % |
| Precio en dólares | +0,1 % | +1,1 % | +2,1 % |
| Mezcla | −0,5 % | 0,0 % | +0,5 % |
| Cierre de 2027 | 100,6 M | 104,1 M | 107,7 M |

Y lo que tendría que pasar para que ocurra cada uno, escrito en palabras:

- **Pesimista:** un cliente grande compra menos y la mezcla se inclina a los productos baratos.
- **Base («sigue la historia»):** la tienda en línea sigue sumando clientes al ritmo de 2026.
- **Optimista:** la tienda en línea acelera y suben las presentaciones de mayor precio.

*Diagrama: **Tres escenarios con supuestos escritos.** Tres tarjetas con el volumen, el precio en dólares y la mezcla de cada escenario y su cierre: 100,6 M (pesimista), 104,1 M (base, que sigue la historia) y 107,7 M (optimista). Debajo, una recta con los tres cierres, la banda al 80 % de cada uno y la meta de 104,96 M: el pesimista no la alcanza, el base la alcanza en unos 11 de cada 100 casos y el optimista la supera.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html#09-diagrama-4))

El escenario base de Tomás es la proyección estadística. Eso lo separa de los tres casos del presupuesto de la empresa, que sí vienen del plan: el **caso base del presupuesto** (volumen +3 %, precio en dólares +1,9 %) da exactamente los 104,96 M; el **caso bajo** (volumen 0 % y devaluación mayor, precio −6,7 %) da 93,3 M; y el **de estrés** (volumen −5 %, precio −16,7 %), 79,2 M ([capítulo 13 de «Planificación estratégica»](https://aaramirez.github.io/planificacion-estrategica/13-del-plan-al-presupuesto.html)). La diferencia entre «sigue la historia» (104,1) y «presupuesto base» (104,96) es 0,8 M: es la parte de la meta que la historia, por sí sola, no entrega.

Tres reglas para que un escenario sirva y no sea un adorno:

- **Los supuestos se escriben y se pueden discutir.** «Optimista» sin decir en qué cambia el mundo no es un escenario, es un deseo.
- **Cada escenario cambia pocas variables a la vez**, las que el negocio puede nombrar: volumen, precio y mezcla. Si cambian veinte cosas, nadie sabe qué las movió.
- **Son pocos, y no hay uno «correcto».** Tres alcanzan: uno central y dos que marcan hasta dónde puede llegar de bueno o de malo.

> **Laboratorio interactivo: Escenarios**
>
> Cambia el supuesto de volumen, de precio en dólares y de mezcla del escenario base, y la apertura de los escenarios optimista y pesimista. Mira cómo se abren las tres trayectorias contra la meta, el cierre de cada una y la probabilidad de superarla. Usa los tres botones para partir de «Sigue la historia», del presupuesto base o del presupuesto bajo, y elige cuánto pesa cada escenario en tu juicio para ver la probabilidad que resulta.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html#09-lab-2

Un detalle que el laboratorio muestra y que sorprende: la banda dentro de un escenario mide menos de 2 millones, y entre el pesimista y el optimista hay 7. En este ejemplo, la incertidumbre más grande no es el ruido de cada escenario, es **cuál escenario ocurre**. Por eso las dos herramientas se usan juntas: la banda para el ruido, los escenarios para los cambios del mundo.

## Probabilidad de cumplir la meta: pasar de un sí o no a una cifra honesta

De los 10.000 futuros simulados, ¿en cuántos las ventas de 2027 superan los 104,96 millones? En 1.081: la **probabilidad de superar la meta** (*probability of exceeding the target*) es **10,8 %**. Es la fracción de los futuros posibles donde la meta se cumple, y es la forma más honesta de responder a Valeria. Se lee mejor en frecuencias: «en 1 de cada 9 casos». Un 11 % no es «imposible», y tampoco es «tranquilo»: si la empresa hiciera 2027 nueve veces en condiciones idénticas, llegaría en una.

La probabilidad también ordena la regla de los tres casos del apartado anterior: «meta dentro de la banda al 80 %» equivale a una probabilidad entre 10 % y 90 %. Con 10,8 % la meta está dentro, por muy poco, del lado de «tirando a no».

*Diagrama: **De «sí o no» a una cifra honesta.** Tres zonas de la probabilidad de superar la meta: menos de 10 % («No se llega», la meta queda por encima de la banda al 80 %), de 10 % a 90 % («Abierto», la meta queda dentro) y más de 90 % («Se llega», por debajo). La proyección de 2027 está en 10,8 %: «Abierto, tirando a no», con la acción que corresponde a cada zona. Las zonas no están a escala.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html#09-diagrama-5))

Dos advertencias para no creerse la cifra:

- **La probabilidad es tan buena como el modelo.** El 10,8 % sale de un método y de unos supuestos. Con otras variantes razonables de Holt-Winters sobre los mismos datos, la probabilidad da 0,0 % sin amortiguar la tendencia, 0,7 % con tendencia aditiva sin amortiguar, 2,2 % con tendencia aditiva amortiguada y 2,5 % sin tendencia, contra 10,8 % de la variante de este capítulo. Que cinco variantes den entre 0 % y 11 % también dice algo: en todas, llegar es improbable. Cuando el resultado cambia mucho según el método, la cifra se informa como rango y se avisa.
- **Los escenarios dan otra probabilidad.** Si Tomás pondera sus tres escenarios con 25 %, 50 % y 25 %, la probabilidad de superar la meta sube a cerca de 30 %: el optimista casi siempre la supera y el pesimista nunca. Los pesos son un juicio de personas, no un dato, y deben decirse como tales.

### Práctica (en la terminal): Proyecta 2027 con su intervalo y calcula la probabilidad de superar la meta

Vas a proyectar las ventas de 2027 de Alimentos Ejemplo con los 48 meses sintéticos publicados del curso, a simular 10.000 futuros, a medir la banda al 80 y al 95 % y a calcular la probabilidad de superar los 104,96 millones. Necesitas Python 3 (el entorno virtual se explica en [«Programación en Python»](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)). Un comando por línea; el script está debajo.

```
# Windows
py -m venv venv-tablero
venv-tablero\Scripts\activate
python -m pip install pandas matplotlib statsmodels

# macOS y Linux
python3 -m venv venv-tablero
source venv-tablero/bin/activate
python3 -m pip install pandas matplotlib statsmodels
```

Guarda este script como `proyeccion_2027.py` (se probó con statsmodels 0.15; con una versión más vieja, el parámetro `rng` se llama `random_state`):

```
import warnings
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from statsmodels.tsa.exponential_smoothing.ets import ETSModel

warnings.filterwarnings("ignore")
URL = "https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-mensuales.csv"
META_2027 = 104.96  # millones de dólares: presupuesto del caso base

# 1. Las 48 ventas mensuales, en millones de dólares
d = pd.read_csv(URL, parse_dates=["mes"]).set_index("mes")
ventas = (d["ventas_usd"] / 1e6).asfreq("MS")

# 2. Suavizado exponencial con tendencia amortiguada y estacionalidad multiplicativa
modelo = ETSModel(ventas, error="mul", trend="add", damped_trend=True,
                  seasonal="mul", seasonal_periods=12).fit(disp=False)

# 3. 10.000 futuros posibles: diciembre de 2026 y los 12 meses de 2027
futuros = modelo.simulate(nsimulations=13, repetitions=10000, anchor="end", rng=1)
futuros.index = pd.date_range("2026-12-01", periods=13, freq="MS")
f27 = futuros.iloc[1:]                      # solo 2027
acum = f27.cumsum()                         # acumulado del año, mes a mes

# 4. Intervalos y probabilidad de superar la meta
total = acum.iloc[-1]
print(f"Proyección 2027: {total.median():.2f} M")
print(f"Intervalo al 80 %: {total.quantile(0.10):.2f} a {total.quantile(0.90):.2f} M")
print(f"Intervalo al 95 %: {total.quantile(0.025):.2f} a {total.quantile(0.975):.2f} M")
print(f"Probabilidad de superar {META_2027} M: {(total > META_2027).mean():.1%}")

# 5. La meta repartida con el perfil de la proyección, y en qué meses cae dentro de la banda
perfil = acum.median(axis=1) / total.median()
meta_acum = perfil * META_2027
for nivel, (bajo, alto) in {"80 %": (0.10, 0.90), "95 %": (0.025, 0.975)}.items():
    lo = acum.quantile(bajo, axis=1)
    hi = acum.quantile(alto, axis=1)
    dentro = (meta_acum >= lo) & (meta_acum <= hi)
    print(f"Meses con la meta dentro de la banda del {nivel}:",
          ", ".join(m.strftime("%b") for m in dentro[dentro].index) or "ninguno")

# 6. El gráfico
fig, ax = plt.subplots(figsize=(9, 4.5))
meses = acum.index
ax.fill_between(meses, acum.quantile(0.025, axis=1), acum.quantile(0.975, axis=1), alpha=0.2, label="Banda al 95 %")
ax.fill_between(meses, acum.quantile(0.10, axis=1), acum.quantile(0.90, axis=1), alpha=0.4, label="Banda al 80 %")
ax.plot(meses, acum.median(axis=1), label="Proyección")
ax.plot(meses, meta_acum, "--", color="black", label="Meta acumulada")
ax.set_ylabel("Ventas acumuladas de 2027 (millones de US$)")
ax.set_title("La meta de 2027 contra la banda de la proyección")
ax.legend()
fig.tight_layout()
fig.savefig("proyeccion-2027.png", dpi=120)
```

```
# Windows
python proyeccion_2027.py

# macOS y Linux
python3 proyeccion_2027.py
```

1. Compara lo que imprime con las cifras de este capítulo: la proyección debe dar cerca de 104,14 M, la banda al 80 % de 103,32 a 105,00 M y la probabilidad 10,8 % (Python escribe el decimal con punto, y el último decimal puede variar con otra versión de las bibliotecas).
2. Abre `proyeccion-2027.png` y busca dónde la línea de la meta entra y sale de las bandas.
3. Cambia `damped_trend=True` por `damped_trend=False` y vuelve a ejecutar.

**Qué observar:** la lista de meses con la meta dentro de la banda. Al 80 % salen enero, febrero y diciembre: la meta está fuera de la banda de marzo a noviembre y vuelve a entrar en diciembre, cuando la banda ya se abrió lo suficiente. Al 95 % está dentro los doce meses. Y con `damped_trend=False` la proyección sube a 103,25 M y la probabilidad cae a 0,0 %: la misma historia, otro supuesto de tendencia y otra respuesta.

## Cómo mostrar y cómo hablar de la incertidumbre ante la gerencia de Alimentos Ejemplo

Tomás tiene la cifra, la banda, los escenarios y la probabilidad. Falta decirlo. Esto es lo que le contesta a Valeria, y lo que pone en la tarjeta de ventas proyectadas del **tablero estratégico** (*strategic dashboard*) que Ricardo Benavides mira cada mes:

> «Con lo que sabemos hoy, 2027 cierra cerca de US$104,1 millones; con 80 % de confianza, entre 103,3 y 105,0. La meta, 104,96, queda en el borde de esa banda: se llega en 1 de cada 9 casos. Esto no incluye una parada de planta ni un salto del dólar; eso lo muestran los escenarios. Para llegar faltarían unos 68 mil dólares más por mes: ¿qué palanca movemos?».

*Diagrama: **Cómo hablar de la incertidumbre.** A la izquierda, tres frases que no sirven: una cifra con falsa precisión («104,137»), un «no» sin banda y una promesa («seguro que cerramos bien»). A la derecha, una frase en cuatro partes: el cierre con su banda, la meta con su probabilidad, lo que no está en la cuenta y lo que hay que decidir (unos US$68 mil más por mes: 0,82 M ÷ 12).* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html#09-diagrama-6))

La frase de Tomás sigue unas reglas que sirven en cualquier tablero:

- **Siempre la banda, nunca la línea sola.** Una proyección sin banda es una promesa que nadie puede cumplir. En la tarjeta va la cifra central, la banda y el nivel («al 80 %»).
- **Una cifra con los decimales que se pueden sostener.** 104,1 sí; 104,137 es falsa precisión. La banda dice cuántos decimales valen.
- **Frecuencias en vez de porcentajes sueltos.** «1 de cada 9» se entiende mejor que «10,8 %», y no se confunde con una certeza.
- **Decir qué queda fuera.** Toda banda es condicional: «si el entorno sigue como hasta hoy». Los escenarios cubren el resto.
- **Terminar en la decisión.** Una probabilidad sin una acción es solo un susto. La brecha de 0,8 millones se convierte en 68 mil dólares por mes, una cifra con la que Marcela Bustos puede planear una promoción.
- **Texto además del color.** El semáforo de la proyección se pinta según la zona de probabilidad (con las palabras «No se llega», «Abierto» o «Se llega»), no según si la línea quedó arriba o abajo.

Nada de esto asusta si se dice con calma. Lo que asusta es descubrir en diciembre de 2027 que la «proyección» era solo una línea.

Los gráficos de abanico (*fan charts*) son la forma pública más conocida. El Banco de Inglaterra los usa en su Informe de Política Monetaria con una frase que conviene copiar: si las circunstancias de hoy se repitieran en 100 ocasiones, la banda más oscura contendría el resultado solo en 30 de ellas ([informe de agosto de 2024](https://www.bankofengland.co.uk/monetary-policy-report/2024/august-2024)). Un banco central acostumbra a su público a leer bandas; un tablero de empresa puede hacer lo mismo.

> **Un caso real.** Un banco central publica sus proyecciones de inflación y de crecimiento como un abanico: una banda central oscura que contiene 30 de cada 100 resultados posibles y bandas cada vez más claras alrededor. El informe explica con palabras qué supuestos hay detrás (por ejemplo, la trayectoria de la tasa de interés que el mercado espera). El público no recibe «la inflación será 2 %»: recibe una zona, una probabilidad y el supuesto. Es el mismo diseño que el tablero de Tomás, con otra institución y otra escala.

> **En la práctica.** En enero de 2027, Tomás cambia la tarjeta de «ventas proyectadas del año» del tablero estratégico de Ricardo: en vez de un número, muestra el cierre central, la banda al 80 % y la zona («Abierto, tirando a no»), y un clic abre los tres escenarios con sus supuestos. Cada mes, cuando entran los datos nuevos, vuelve a proyectar y la banda se cierra; el tablero muestra la fecha de la última proyección. Con qué se hace: en la hoja de cálculo, con `FORECAST.ETS` y `FORECAST.ETS.CONFINT`; en Power BI o Tableau, con el pronóstico del análisis; y si hay que calcular la probabilidad o armar escenarios, con un script de pandas como el de la práctica. La IA (inteligencia artificial, *AI*, *Artificial Intelligence*) puede redactar la frase del mes, pero los números salen de la simulación y los revisa una persona (capítulo [16](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html)).

La idea clave: **Una proyección sin intervalo es una promesa que nadie puede cumplir: la incertidumbre es parte del dato y debe verse.**

### Pruébate

- **¿Qué significa «banda al 80 %» en una proyección?**
  Respuesta: Que, si el mismo método se aplicara a muchos futuros parecidos, en unos 80 de cada 100 el valor real caería dentro de la banda. Veinte de cada 100 quedan fuera, y no cuenta lo que el modelo no vio.
- **¿Por qué la banda del 95 % es más ancha que la del 80 %?**
  Respuesta: Porque para tener más confianza de que el valor caiga dentro hay que dejar más espacio. En 2027, la banda al 80 % mide 1,7 M y la del 95 %, 2,6 M.
- **¿Por qué se abre la banda con el horizonte?**
  Respuesta: Porque cada periodo más lejano se apoya en proyecciones anteriores con su error, y los errores se acumulan. En el ejemplo, la banda del 80 % pasa de ±0,09 M en enero a ±0,84 M en diciembre.
- **La proyección da 104,1 M y la meta es 104,96 M. ¿Qué dice la línea sola y qué dice la banda?**
  Respuesta: La línea dice «no se llega». La banda al 80 % va de 103,3 a 105,0 M y la meta queda en su borde alto: llegar es improbable, pero no imposible (10,8 %, 1 de cada 9 casos).
- **¿En qué se diferencian una banda y un escenario?**
  Respuesta: La banda mide el ruido que el método vio en los datos; el escenario es una trayectoria con supuestos escritos (volumen, precio, mezcla) para cambios que los datos no muestran, como una parada de planta o una devaluación.
- **¿Qué tres casos tiene la comparación entre la meta y la banda?**
  Respuesta: La meta por encima de la banda (no se llega), dentro (abierto) o por debajo (se llega). Dentro de la banda al 80 % equivale a una probabilidad de cumplir entre 10 % y 90 %.
- **¿Por qué decir «1 de cada 9» y no solo «10,8 %»?**
  Respuesta: Porque la frecuencia se entiende mejor que un porcentaje suelto, y evita que se lea un 11 % como «imposible» o un 70 % como «seguro».

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se construye un intervalo de predicción sin suponer que los errores siguen una campana normal, por ejemplo con *bootstrap* o con predicción conforme?
   Pista: busca «conformal prediction intervals time series».
2. ¿Qué es una simulación de Monte Carlo y por qué se llama así?
   Pista: busca «Monte Carlo method history Ulam».
3. ¿Qué quiere decir que un intervalo esté «bien calibrado» y cómo se comprueba con datos pasados?
   Pista: busca «prediction interval coverage calibration».
4. ¿Por qué la distribución normal («la campana») aparece tanto cuando se habla de errores, y cuándo es una mala suposición?
   Pista: busca «teorema del límite central».
5. ¿Qué es la cuantificación de la incertidumbre y qué es un pronóstico probabilístico, como los que usan los servicios meteorológicos para decir «70 % de lluvia»?
   Pista: busca «probabilistic forecast».

### Para saber más

- [Centro Nacional de Huracanes: el cono de pronóstico](https://www.nhc.noaa.gov/aboutcone.shtml) · lectura
- [Hyndman y Athanasopoulos: intervalos de predicción](https://otexts.com/fpp3/prediction-intervals.html) · lectura
- [Banco de Inglaterra: gráficos de abanico, 2024](https://www.bankofengland.co.uk/monetary-policy-report/2024/august-2024) · informe
- [Tableau: bandas de predicción del pronóstico](https://help.tableau.com/current/pro/desktop/en-us/forecast_how_it_works.htm) · documentación
- [Microsoft: funciones de pronóstico de Excel](https://support.microsoft.com/en-us/office/forecasting-functions-reference-897a2fe9-6595-4680-a0b0-93e0308d5f6e) · documentación
- [Series de tiempo: temario](https://aaramirez.github.io/mate-series-de-tiempo/temario.html) · curso
- [Planificación estratégica: del plan al presupuesto](https://aaramirez.github.io/planificacion-estrategica/13-del-plan-al-presupuesto.html) · curso
