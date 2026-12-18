---
titulo: "Días hábiles, estacionalidad y pronóstico de cierre"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Días hábiles, estacionalidad y pronóstico de cierre

*Es jueves 3 de diciembre de 2026. Noviembre cerró en US$8,30 millones y Valeria Saavedra pregunta dos cosas: por qué el tablero del día 18 decía «Atrasado» si Marcela Bustos juraba que el mes iba bien, y si el año llega a la meta de US$101 millones. Tomás Quintero revisa su propia vara: repartió la meta por días corridos y un día no es un día. Este capítulo enseña a repartir la meta con el calendario y con el perfil histórico, a pronosticar el cierre del mes y del año, a saber cuándo creerle al pronóstico y a mostrarlo junto a la meta sin confundirlo con un hecho. Harás tres laboratorios y una práctica con pandas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html.

Es **jueves 3 de diciembre de 2026**. Noviembre cerró en **US$8,30 millones**, el 97,6 % de la meta (lo viste en la [tarjeta de ventas del capítulo 2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html)), y **Valeria Saavedra**, la directora financiera de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados), le hace a **Tomás Quintero** dos preguntas. La primera: el día 18 el tablero decía «Atrasado» y **Marcela Bustos**, la gerenta comercial, le había dicho que el mes iba bien porque «empezó en domingo»; ¿quién tenía razón? La segunda: con noviembre cerrado, ¿llegamos a la meta del año, **US$101 millones**?

Tomás tiene que mirar con ojo crítico su propia cuenta del [capítulo 3](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html): repartió la meta **parejo por días corridos**, como si cada día vendiera lo mismo. Hoy la cambia por una vara que entiende el calendario, y de paso arma el pronóstico del año. Los datos son sintéticos (inventados), como todo en Alimentos Ejemplo.

## Un día no es un día: hábiles, feriados, fines de semana y quincenas de pago

> **Imagínalo así.** El arriendo se paga una vez al mes, el día 1, no en 30 cuotas diarias. Si repartieras el gasto del mes en partes iguales por día, en la primera semana parecería que gastas muy poco... y el día 1 parecería un desastre. Con las ventas pasa lo contrario: no se concentran en un día, pero tampoco son parejas. Hay días en que se vende más y días en que se vende menos, y el calendario dice cuáles son.

Los **días hábiles** (*business days*) son los días de trabajo normales: de lunes a viernes, sin **feriados** (*public holidays*). El calendario de Alimentos Ejemplo para 2026 y 2027 los marca, junto con los cuatro feriados que trae el calendario del curso: Año Nuevo, Viernes Santo, el 1 de mayo y Navidad. Noviembre de 2026 tiene 30 días corridos y **21 hábiles**; nueve días son de fin de semana, y el mes empieza en domingo.

Pero «hábil» y «no hábil» es una simplificación: un sábado no vende cero. Medido en la historia de Alimentos Ejemplo (de diciembre de 2022 a octubre de 2026), cada tipo de día vende una parte de lo que vende un día hábil normal:

| Tipo de día | Cuánto vende frente a un día hábil normal |
|---|---|
| Lunes | 1,03 |
| Martes, miércoles y jueves | 1,00 |
| Viernes | 0,99 |
| Sábado | 0,79 |
| Domingo | 0,68 |
| Feriado | 0,34 |
| Quincena (días 15 y 16) y fin de mes (los dos últimos días) | alrededor de 6 % más |

Esos factores son el **perfil de ventas del calendario**. Una **quincena de pago** es el momento del mes en que muchos clientes (tiendas de barrio, distribuidores) pagan y reponen, y se nota en los pedidos. No es un invento del curso: es lo que se ve en los datos, y se aprende a medir en la práctica de este capítulo.

*Diagrama: **Noviembre de 2026, día por día.** Un calendario de lunes a domingo con el peso de cada día en la meta (un día hábil normal = 1,00): lunes 1,03; martes a jueves 1,00; viernes 0,99; sábado 0,79; domingo 0,68. Los fines de semana van sombreados. Los días 15 y 16 y los dos últimos (29 y 30) tienen un borde grueso: pesan 6 % más. Debajo, el resumen: 30 días corridos, 21 hábiles y una suma de pesos de 27,88 «días normales».* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html#04-diagrama-1))

Mira lo que implica. El mes tiene 30 días, pero para las ventas vale **27,88 días normales**. Y los fines de semana no se reparten parejo: noviembre empieza en domingo, así que entre el día 1 y el 8 hay tres días flojos (el 1, el 7 y el 8) y la meta de esos días, repartida parejo, queda demasiado alta. El reparto por días corridos ignora todo eso.

## Meta prorrateada por días hábiles y por perfil histórico, no por días corridos

Hay tres formas de repartir la meta de noviembre (US$8,5 M). Mira cómo cambia el día 18, con el mismo acumulado de US$4,93 M:

| Reparto | Cómo se calcula | Meta prorrateada al día 18 | Avance | Estado |
|---|---|---|---|---|
| **Días corridos** | 18 de 30 días | US$5,10 M | 96,6 % | Atrasado |
| **Días hábiles** | 13 de 21 hábiles | US$5,26 M | 93,6 % | En riesgo |
| **Perfil histórico** | peso de cada día del calendario | US$5,12 M | 96,2 % | Atrasado |

El mismo mes, el mismo dato, y **dos estados distintos** según la vara. Las ventas no cambiaron: cambió la meta de hoy.

- **Por días hábiles** (*prorated by business days*): cuenta 1 por día hábil y 0 por fin de semana. Es fácil de explicar, y a veces es la regla de la empresa, pero trata sábados y domingos como si no vendieran. Aquí el defecto se nota: de los 21 hábiles del mes, 13 ya pasaron (61,9 %), mientras que por días corridos eran el 60 %, y la diferencia infla la meta de hoy en US$162 mil y vuelve «En riesgo» un mes que no lo estaba.
- **Por perfil histórico** (*prorated by historical profile*): cada día pesa lo que suele pesar. Es el reparto más fiel: los fines de semana cuentan pero menos, los feriados casi no cuentan y la quincena cuenta más. Al día 18, el perfil dice que **ya debería haberse vendido el 60,2 % del mes**: esa es la parte de la meta a la que se compara el acumulado.

*Diagrama: **Cuánto se separa cada reparto del parejo.** Un gráfico del día 1 al 30 de noviembre, en miles de dólares, con una línea en cero que es el reparto por días corridos. La línea del reparto por días hábiles se aleja mucho: empieza 283 mil por debajo (el mes arranca en domingo), el día 18 va 162 mil por encima y el día 27 llega a 445 mil por encima. La línea del perfil histórico se mantiene cerca de cero: el día 18 queda 21 mil por encima, y la mayor separación, del día 8, es de 80 mil por debajo.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html#04-diagrama-2))

Marcela tenía una parte de razón: el reparto por días corridos tiene un sesgo, y un mes que empieza en domingo lo sufre. Pero el remedio no era «solo hábiles», que exagera para el otro lado. Con el perfil, noviembre al día 18 estaba **Atrasado**, tal como decía el tablero, aunque algo menos (96,2 %, no 96,6 %).

Construir un perfil es una receta de cuatro pasos, que se hace una vez y se guarda en la **tabla de calendario** (*date table*, la tabla con una fila por fecha que el [capítulo 13](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html) incorpora al modelo de datos):

1. Para cada día de la historia, dividir lo vendido entre el promedio diario de su mes.
2. Promediar esa razón por tipo de día (lunes, sábado, feriado).
3. Dividir cada tipo entre el valor de un día hábil, para que el hábil valga 1,00.
4. Sumar los pesos de los días del mes y repartir la meta en proporción: la meta del día es `meta × peso del día ÷ suma de pesos`.

La **meta prorrateada** al día 18 es la suma de las metas de esos 18 días. Este es el laboratorio que muestra todo junto: mezcla las tres reglas del perfil y mira cómo se mueve el avance.

> **Laboratorio interactivo: Calendario de metas**
>
> Elige el mes (noviembre o diciembre de 2026) y cómo se reparte la meta: por días corridos, por días hábiles o por perfil histórico. En el perfil, enciende y apaga cada ingrediente (día de la semana, feriados, quincena y fin de mes) y mueve el día de corte. Mira las barras de la meta de cada día contra la línea del reparto parejo y cuánto cambia el avance esperado a hoy. En noviembre, con el día 18, prueba los tres repartos: deberías ver 96,6 %, 93,6 % y 96,2 %. En diciembre, mira qué pasa con el 25.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html#04-lab-1

### Práctica (en la terminal): Arma el calendario de noviembre y compara los repartos de la meta

Vas a medir el perfil de ventas con la historia, repartir la meta de noviembre de tres maneras y ver en qué fecha se separan más el reparto por días corridos y el perfil. Usa la carpeta `tableros` y el entorno virtual del capítulo 3 (si no lo tienes, créalo como allí), pero solo necesitas pandas. Entra a la carpeta, activa el entorno e instala la biblioteca:

```
# Windows (PowerShell)
cd tableros
.venv\Scripts\activate
python -m pip install pandas

# macOS y Linux
cd tableros
source .venv/bin/activate
python -m pip install pandas
```

Guarda este programa como `calendario_meta.py`:

```
"""Meta de noviembre repartida de tres maneras (datos sintéticos)."""
import pandas as pd

URL = "https://aaramirez.github.io/tableros-de-indicadores/datos/"
META = 8_500_000

ventas = pd.read_csv(URL + "ventas-diarias.csv", parse_dates=["fecha"])
cal = pd.read_csv(URL + "calendario.csv", parse_dates=["fecha"])

# 1. Perfil histórico: cuánto vende cada tipo de día frente a un día hábil normal.
hist = ventas[ventas.fecha < "2026-11-01"].copy()
hist["mes"] = hist.fecha.dt.to_period("M")
hist["relativo"] = hist.ventas_usd / hist.groupby("mes").ventas_usd.transform("mean")
normal = hist[hist.feriado.isna()]
por_dia = normal.groupby(normal.fecha.dt.dayofweek).relativo.mean()
habil = por_dia.loc[0:4].mean()
factor = (por_dia / habil).round(2)
factor_feriado = round(hist[hist.feriado.notna()].relativo.mean() / habil, 2)
print("Factor por día de la semana (lunes=0 ... domingo=6):", factor.to_dict())
print("Factor de un feriado:", factor_feriado)

# Quincena (15 y 16) y fin de mes (los dos últimos días): cuánto suben sobre lo que da su día de la semana.
n_mes = normal.fecha.dt.days_in_month
especial = normal.fecha.dt.day.isin([15, 16]) | (normal.fecha.dt.day >= n_mes - 1)
esperado = normal.fecha.dt.dayofweek.map(por_dia)
razon = normal.relativo / esperado
alza = round(razon[especial].mean() / razon[~especial].mean(), 2)
print("Alza de quincena y fin de mes:", alza)

# 2. El mes: tres maneras de repartir la meta.
mes = cal[(cal.fecha >= "2026-11-01") & (cal.fecha <= "2026-11-30")].copy().reset_index(drop=True)
mes["dia"] = mes.fecha.dt.day
mes["corridos"] = mes.dia / len(mes)
mes["habiles"] = mes.habil.cumsum() / mes.habil.sum()
peso = mes.fecha.dt.dayofweek.map(factor).where(mes.feriado.isna(), factor_feriado)
peso = peso.where(~(mes.dia.isin([15, 16]) | (mes.dia >= len(mes) - 1)), peso * alza)
mes["perfil"] = peso.cumsum() / peso.sum()
for col in ("corridos", "habiles", "perfil"):
    mes["meta_" + col] = META * mes[col]

# 3. ¿Dónde se separan más?
mes["dif_corridos_perfil"] = mes.meta_corridos - mes.meta_perfil
fila = mes.loc[mes.dif_corridos_perfil.abs().idxmax()]
print(f"Días hábiles del mes: {mes.habil.sum()} de {len(mes)}")
print(f"Meta prorrateada al día 18: corridos {META * 18 / 30:,.0f}, hábiles {mes.meta_habiles[17]:,.0f}, perfil {mes.meta_perfil[17]:,.0f}")
print(f"Mayor diferencia entre corridos y perfil: el día {fila.dia} ({fila.fecha:%A}), {fila.dif_corridos_perfil:,.0f} dólares")
print(mes.loc[[6, 7, 14, 17, 29], ["dia", "meta_corridos", "meta_habiles", "meta_perfil"]].round(0).to_string(index=False))
```

Ejecútalo:

```
python calendario_meta.py
```

1. Mira los factores: ¿cuánto vende un sábado y cuánto un domingo frente a un día hábil?
2. Compara las metas del día 18 de los tres repartos con la tabla del capítulo: 5.100.000, 5.261.905 y 5.120.577.
3. Justo después de la línea que calcula `alza`, agrega `alza = 1.0` y vuelve a ejecutar. ¿Cambia la fecha de mayor diferencia?

**Qué observar:** (1) el programa estima los mismos factores que la tabla del capítulo: lunes 1,03, martes a jueves 1,00, viernes 0,99, sábado 0,79, domingo 0,68, feriado 0,34 y una alza de 1,06 en quincena y fin de mes; (2) al día 18, las metas prorrateadas son 5.100.000 (corridos), 5.261.905 (hábiles) y 5.120.577 (perfil); (3) la diferencia entre el reparto por días corridos y el perfil es mayor el **día 8**, un domingo (unos 80 mil de dólares): ese día el reparto parejo ya pide más que lo que suele venderse en las dos primeras semanas, que arrancaron con fines de semana; (4) con `alza = 1.0` (sin quincena ni fin de mes), la mayor diferencia pasa al **día 27**, un viernes, con unos 82 mil dólares: el calendario se nota en otra fecha según qué ingredientes incluyas.

## Estacionalidad del calendario: la semana del mes, el fin de mes y la temporada del año

La **estacionalidad** (*seasonality*) es un patrón que se repite con el calendario: la semana, el mes y el año. Alimentos Ejemplo tiene tres «relojes» al mismo tiempo, y un buen tablero los tiene en cuenta:

- **El reloj de la semana:** lunes a viernes parejos, sábado en 79 %, domingo en 68 %. Es el que más pesa en el ritmo diario.
- **El reloj del mes:** la quincena y el fin de mes suben un 6 %, porque los clientes reponen cuando cobran.
- **El reloj del año:** la temporada alta. En 2025, de enero a noviembre las ventas mensuales van de US$6,9 M a US$8,2 M, y **diciembre llega a US$10,20 M**, un 32 % más que el promedio de los once meses anteriores (7,73 M).

*Diagrama: **Tres relojes del calendario.** Tres paneles. La semana: barras del peso de cada día, lunes 1,03, martes a jueves 1,00, viernes 0,99, sábado 0,79, domingo 0,68 y feriado 0,34. El mes: barras de 1,00 para el resto de los días y de 1,06 para los días 15 y 16 y los dos últimos. El año: las ventas mensuales de 2025, de 6,9 a 8,2 millones de enero a noviembre y 10,2 millones en diciembre, resaltado.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html#04-diagrama-3))

Estos patrones no son una opinión: son regularidades que aparecen en los datos y por eso se pueden usar. En el [capítulo 5](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html) se separa una serie en tendencia, estacionalidad y ruido, y el fondo matemático está en «[Series de tiempo](https://aaramirez.github.io/mate-series-de-tiempo/temario.html)». Aquí basta con la idea: **si la estacionalidad existe, el ritmo esperado no es parejo**, y compararse con un promedio es compararse con un día que no existe.

Una cautela: el perfil de la semana se estima con mucha historia (casi cuatro años de lunes, sábados y domingos), pero el de la temporada se estima con muy pocos datos: tres años completos (2023, 2024 y 2025), es decir, tres diciembres. Es una buena razón para no presumir de precisión, como se verá en la sección del año.

## Pronóstico de cierre del mes: lo que llevo más lo que suelo vender en los días que faltan

El **pronóstico de cierre** (*forecast to close*) estima dónde terminará el mes. Hay dos formas, con la misma idea: lo ya vendido más lo que se espera vender en los días que quedan.

- **Por ritmo simple** (el *run rate* del capítulo 3): se supone que cada día que falta vende lo mismo que el promedio de los días transcurridos. Al día 18: 273.707 × 30 = **US$8,21 M**.
- **Por perfil histórico:** se supone que lo que falta se vende como suele venderse. Se divide lo llevado entre la parte del mes que, por el calendario, ya debería haberse vendido: 4.926.720 ÷ 0,6024 = **US$8,18 M**. Es lo mismo que sumar lo llevado y lo que el perfil espera de los 12 días que quedan (4 son fines de semana: el 21, 22, 28 y 29).

Son casi iguales al día 18, porque ese día los dos supuestos se parecen: las primeras 2,5 semanas tienen una mezcla de días no muy distinta de la del resto. El mes cerró en **US$8,30 M**. Los dos pronósticos se quedaron cortos (−1,1 % y −1,5 %), y no por un error de cuenta: el supuesto («el resto se vende como lo que llevo») no se cumplió. Del 19 al 30 se vendieron US$3,37 M, un 3,7 % más de lo que el perfil esperaba, empujados por un fin de mes fuerte.

La diferencia entre los dos métodos se ve cuando el calendario es raro o cuando se calcula **temprano**. Con los seis meses de junio a noviembre de 2026, al día 18, el error del pronóstico fue:

| Mes (2026) | Cierre real | Por ritmo simple | Por perfil |
|---|---|---|---|
| Junio | US$8,10 M | 8,22 (+1,4 %) | 8,12 (+0,3 %) |
| Julio | US$8,45 M | 8,37 (−0,9 %) | 8,41 (−0,5 %) |
| Agosto | US$8,25 M | 8,16 (−1,1 %) | 8,20 (−0,6 %) |
| Septiembre | US$8,20 M | 8,35 (+1,9 %) | 8,27 (+0,9 %) |
| Octubre | US$8,40 M | 8,20 (−2,4 %) | 8,33 (−0,9 %) |
| Noviembre | US$8,30 M | 8,21 (−1,1 %) | 8,18 (−1,5 %) |

En promedio, sin importar el signo, el error del ritmo simple fue de **1,5 %** y el del perfil, de **0,8 %**. Es el **error porcentual absoluto medio** (*MAPE*, *Mean Absolute Percentage Error*): el promedio de cuánto se equivocó el pronóstico, en porcentaje, sin contar si fue por arriba o por abajo. El [capítulo 8](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html) lo usa para comparar métodos; aquí basta saber que **menos es mejor**. Observa que el perfil casi siempre gana y que noviembre fue la excepción: pasa. Un método mejor en promedio no gana todos los meses. (Una salvedad: el perfil se estimó con la misma historia que se usa para probarlo; en el capítulo 8 se prueba con datos que el modelo no vio.)

*Diagrama: **Pronóstico de cierre según el día de corte.** Gráfico de noviembre de 2026 con el día de corte (3 a 28) en el eje horizontal y el pronóstico en millones de dólares en el vertical. El ritmo simple oscila más: da 8,04 el día 3 y 7,81 el día 8. El perfil histórico se mueve menos: 8,27 el día 3, 8,09 el día 8 y 8,18 el día 18. Una línea punteada marca el cierre real, 8,30, y otra la meta, 8,5. Ningún día el pronóstico llega a la meta.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html#04-diagrama-4))

> **Laboratorio interactivo: Cierre del mes**
>
> Mueve el día de corte de noviembre y compara el pronóstico por ritmo simple con el pronóstico por perfil histórico. Mira el error medio que tuvieron los dos métodos en los últimos seis meses a ese mismo día. Pulsa «Ver cómo cerró de verdad» para comparar con el cierre real de US$8,30 M. Con el cierre real a la vista, busca desde qué día de corte los dos pronósticos quedan a menos de 100 mil dólares del cierre sin volver a salirse.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html#04-lab-2

## Pronóstico de cierre del año: acumulado, estacionalidad restante y riesgo

El año funciona igual, con una diferencia: lo que falta no es una parte parecida a lo que ya pasó, sino **la temporada alta**. Con datos al 30 de noviembre:

- Enero a noviembre de 2026 suma **US$89,05 M**, contra una meta acumulada de **91,0 M**: el 97,9 %.
- La meta del año es **US$101,0 M**: diciembre tiene su propia meta de 10,0 M.
- Por lo tanto, para llegar a 101,0 M, diciembre tendría que vender **US$11,95 M**: la meta de diciembre más el hueco de 1,95 M de los meses anteriores.

¿Es posible? Para saberlo hay que estimar cuánto vende diciembre. Un método sencillo es el **ingenuo estacional** (*seasonal naive method*, que el [capítulo 8](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html) estudia entre los métodos de proyección): diciembre de este año pesa lo mismo, sobre lo vendido de enero a noviembre, que en el año pasado. En 2025, diciembre vendió 10,20 M sobre 85,06 M de enero a noviembre: pesó el **11,99 %**. Aplicado a 2026:

> Diciembre esperado: 89,05 × 0,1199 = **US$10,68 M** Cierre del año: 89,05 + 10,68 = **US$99,7 M**, el 98,7 % de la meta de 101,0 M.

Con diciembre en 10,68 M, **supera su propia meta de 10,0 M** (106,8 %), pero **no alcanza a cubrir el hueco** del resto del año. Esta es una lectura que un tablero mensual puede esconder: «diciembre va bien» y «el año va a quedarse corto» son ciertos a la vez.

*Diagrama: **Cierre esperado de 2026.** Dos puntos en un eje horizontal en millones de dólares, que empieza en 84 M y no en cero (por eso no son barras): lo hecho de enero a noviembre, 89,05, y el cierre esperado, 99,73, unidos por una línea punteada que es el diciembre esperado, +10,68; el cierre es el 98,7 % de la meta de 101,0 (una línea vertical). Una marca muestra la meta acumulada de enero a noviembre, 91,0, y otra el rango de los tres años anteriores: 99,73 a 100,11. Abajo, un recuadro rojo recuerda lo que diciembre tendría que vender para llegar a la meta: 11,95.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html#04-diagrama-5))

¿Qué tan seguro es el 99,7? No mucho, y el riesgo se ve en la historia: el peso de diciembre sobre enero a noviembre fue de **12,41 %** en 2023, **12,16 %** en 2024 y **11,99 %** en 2025. Con el peso de 2024, diciembre daría 10,83 M y el año, 99,88 M; con el de 2023, 11,06 M y el año **100,11 M** (99,1 % de la meta). Aun con el mejor de los tres años, **la meta de 101,0 M no se alcanza**. Para llegar, diciembre tendría que pesar un **13,42 %** de lo vendido de enero a noviembre, más que en cualquiera de los tres años anteriores. Esta es la lectura honesta: **lo más probable es cerrar entre 99,7 y 100,1 M, y la meta de 101,0 M exigiría una temporada alta mejor que todas las de la serie.**

**Con qué se hace.** Este cálculo cabe en una hoja de cálculo con una multiplicación. Para series más largas, Excel trae la función [`FORECAST.ETS`](https://support.microsoft.com/en-us/office/forecast-ets-function-15389b8b-677e-4fbd-bd95-21d464333f41) y la [hoja de previsión](https://support.microsoft.com/en-us/office/create-a-forecast-in-excel-for-windows-22c500da-6da7-45e5-bfdc-60a7062329fd), que detectan la estacionalidad; [Tableau](https://help.tableau.com/current/pro/desktop/en-us/forecasting.htm) y [Power BI](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-analytics-pane) tienen pronóstico integrado en sus gráficos de línea; y en Python se usa `statsmodels`. Todas tienen un punto ciego en común: usan lo que ven en el pasado, y no saben que en un mes se cambiaron las rutas, subió un precio o cierra una planta. Los métodos y su error se estudian en el [capítulo 8](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html); el rango y la probabilidad de llegar a la meta, en el [capítulo 9](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html).

> **Laboratorio interactivo: Cierre del año**
>
> Mueve el peso de diciembre sobre lo vendido de enero a noviembre, o usa los botones para tomar el de 2023, 2024 o 2025, y mira cuánto cambian el pronóstico de diciembre, el cierre del año y el cumplimiento esperado. Busca el peso con el que el año llega justo a la meta de 101,0 M y compáralo con los tres años de la serie.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html#04-lab-3

## El aviso temprano: cuándo se vuelve útil el pronóstico y cuándo es demasiado pronto para creerlo

Un pronóstico del día 3 de un mes de 30 días se apoya en el 10 % de los datos. Cualquier día raro lo mueve. Con noviembre se ve: por ritmo simple, el día 3 daba 8,04 M, el día 8, **7,81 M** (un 5,9 % por debajo del cierre) y el día 18, 8,21 M. Si Tomás hubiera avisado «en riesgo» el día 8, habría dado una falsa alarma.

Con los seis meses de junio a noviembre, el error porcentual absoluto medio a cada día de corte es:

| Día de corte | Ritmo simple | Perfil histórico |
|---|---|---|
| 5 | 4,3 % | 2,0 % |
| 10 | 1,7 % | 1,6 % |
| 15 | 1,0 % | 0,7 % |
| 20 | 1,0 % | 0,8 % |
| 25 | 0,9 % | 0,5 % |

Hay dos lecciones. La primera: **el día 5 el ritmo simple se equivoca (4,3 %) más del doble que el día 10 (1,7 %)**. El perfil ayuda mucho en los primeros días porque ya sabe que el mes no empieza parejo. La segunda: **a partir del día 15, el error queda cerca de 1 %**, una señal ya útil para un tablero que decide si mover algo. Con una regla práctica, Tomás deja en el tablero: hasta el día 10, el pronóstico se muestra con la etiqueta «preliminar» y no dispara el semáforo; del día 11 en adelante, sí. Es una regla de este curso, con datos de seis meses; cada empresa la calibra con su propia historia.

En el año el problema es más grave: un solo diciembre decide el resultado, y solo hay tres años para estimar su peso. Por eso el pronóstico del año debe mostrarse siempre con su rango (los tres pesos históricos) y con el supuesto escrito.

## Cumplimiento esperado: cómo se muestra el pronóstico junto a la meta sin confundirlo con un hecho

El **cumplimiento esperado** (*expected attainment*) es el pronóstico de cierre expresado como porcentaje de la meta: 98,7 % para el año, 96,2 % para noviembre al día 18. El riesgo es que el lector lo lea como un resultado. Cuando un tablero muestra «US$99,7 M» en grande y junto a la meta, parece un dato. Hay cinco reglas para que no se confunda:

1. **Una etiqueta que diga «pronóstico» o «cierre esperado»**, en la tarjeta, no en una nota al pie.
2. **Un trazo distinto**: lo hecho en sólido y lo esperado punteado o con relleno suave. Si no hay otra señal, el ojo los lee igual.
3. **El supuesto, escrito**: «diciembre pesa lo que en 2025».
4. **El rango**, no solo el punto: «entre 99,7 y 100,1 M».
5. **La fecha de corte** de los datos: «Datos al 30-11-2026».

*Diagrama: **Así no y así sí.** A la izquierda, una tarjeta con «US$99,7 M» en grande y una flecha hacia la meta, sin decir que es un pronóstico ni con qué supuesto. A la derecha, la tarjeta con la etiqueta «PRONÓSTICO», «Ventas 2026 · cierre esperado», 98,7 % de la meta anual de 101,0 M, una barra con lo hecho sólido y lo esperado punteado, el rango de 99,7 a 100,1 M, el supuesto, la fecha de corte y el estado: Atrasado.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html#04-diagrama-6))

El estado del pronóstico usa el mismo semáforo del capítulo 3: 98,7 % es **Atrasado** (de 95 % a menos de 100 %), no «En riesgo», pero tampoco «En ritmo». El detalle de cómo dibujar bandas de incertidumbre, escenarios y la probabilidad de cumplir viene en el [capítulo 9](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html).

> **En la práctica.** Con las tres cifras, Tomás le contesta a Valeria dos veces. Primero, sobre noviembre: «El tablero del 18 decía Atrasado y tenía razón: ni por días hábiles ni por días corridos estábamos en ritmo, aunque el mes cerró mejor de lo proyectado, por un fin de mes fuerte». Y sobre el año: «Cerraríamos en unos US$99,7 M, el 98,7 % de la meta, con un rango de 99,7 a 100,1 M según el peso de las temporadas pasadas. Para llegar a 101,0 M, diciembre tendría que vender 11,95 M: 12 % más que su pronóstico y 17 % más que diciembre de 2025». Valeria pide que ese «cierre esperado» acompañe la tarjeta de ventas del tablero estratégico de **Ricardo Benavides**, el director general, con la etiqueta de pronóstico, el supuesto y la fecha de corte. En los capítulos siguientes, Tomás pone a prueba qué tan confiable es ese número.

La idea clave: **Una meta repartida parejo por día castiga o premia al calendario: el ritmo se mide contra el perfil esperado, no contra el promedio.**

### Pruébate

- **Un mes de 30 días tiene 21 días hábiles y al día 18 han pasado 13. ¿Qué parte de la meta corresponde por días corridos y cuál por días hábiles?**
  Respuesta: Por días corridos, 18 ÷ 30 = 60,0 %; por días hábiles, 13 ÷ 21 = 61,9 %. El reparto por hábiles pide 1,9 puntos porcentuales más a esa fecha.
- **¿Por qué solo-hábiles no es una buena regla aunque sea fácil de explicar?**
  Respuesta: Porque trata sábados y domingos como si no vendieran, y venden entre el 68 % y el 79 % de un día hábil. Con noviembre de 2026 convierte «Atrasado» en «En riesgo» (93,6 % contra 96,2 % del perfil) sin que las ventas hayan cambiado.
- **Por perfil, al día 18 ya debería haberse vendido el 60,2 % del mes y se llevan US$4,93 M. ¿Cuál es el pronóstico de cierre?**
  Respuesta: 4,93 ÷ 0,6024 ≈ US$8,18 M, el 96,2 % de la meta de 8,5 M.
- **Si diciembre de 2026 pesara como el de 2023 (12,41 % sobre lo vendido de enero a noviembre), ¿cuánto cerraría el año?**
  Respuesta: Diciembre: 89,05 × 0,1241 = 11,06 M; el año: 89,05 + 11,06 = 100,11 M, el 99,1 % de la meta de 101,0 M. Aun así, no llega.
- **¿Por qué un pronóstico del día 5 de un mes se muestra con la etiqueta «preliminar»?**
  Respuesta: Porque se apoya en muy pocos datos: en los seis últimos meses, el error medio del día 5 fue de 4,3 % con el ritmo simple y de 2,0 % con el perfil, contra cerca de 1 % desde el día 15.
- **¿Qué cinco cosas evitan que el cumplimiento esperado se lea como un hecho?**
  Respuesta: La etiqueta «pronóstico», un trazo distinto (punteado), el supuesto escrito, el rango y la fecha de corte de los datos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un calendario 4-4-5 y por qué algunas empresas (en especial de comercio) lo usan para cerrar el mes en lugar del calendario civil?
   Pista: busca «4-4-5 calendar retail fiscal».
2. ¿Qué es el «efecto de días de negociación» (*trading day effect*) y cómo lo corrigen los métodos oficiales de ajuste estacional como X-13ARIMA-SEATS?
   Pista: busca «trading day adjustment X-13ARIMA-SEATS».
3. ¿Cómo se calcula la fecha del Viernes Santo de cada año y por qué cambia entre marzo y abril?
   Pista: busca «computus» y «algoritmo de Butcher».
4. ¿Qué diferencia hay entre el mes calendario y el mes fiscal, y por qué un tablero de finanzas puede cerrar el 25 y no el 30?
   Pista: busca «fiscal month vs calendar month cutoff».

### Para saber más

- [Hyndman y Athanasopoulos: Forecasting: Principles and Practice, 3.ª ed. (inglés)](https://otexts.com/fpp3/) · libro en línea gratuito
- [Excel: función FORECAST.ETS (inglés)](https://support.microsoft.com/en-us/office/forecast-ets-function-15389b8b-677e-4fbd-bd95-21d464333f41) · documentación
- [Tableau: pronóstico (inglés)](https://help.tableau.com/current/pro/desktop/en-us/forecasting.htm) · documentación
- [Wikipedia: calendario 4-4-5 (inglés)](https://en.wikipedia.org/wiki/4%E2%80%934%E2%80%935_calendar) · lectura
- [Oficina del Censo de EE. UU.: X-13ARIMA-SEATS](https://www.census.gov/data/software/x13as.html) · software
- [Series de tiempo: temario](https://aaramirez.github.io/mate-series-de-tiempo/temario.html) · curso
- [Analítica de datos para el negocio: predicción sencilla](https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html) · curso
