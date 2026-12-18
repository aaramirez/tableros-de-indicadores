---
titulo: "Avance contra la meta prorrateada, run rate y ritmo necesario"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 03 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Avance contra la meta prorrateada, run rate y ritmo necesario

*Es miércoles 18 de noviembre de 2026 y Valeria Saavedra le pregunta a Tomás Quintero si el mes llega a la meta de US$8,5 millones. La tarjeta de ventas dice US$4,93 millones, y esa cifra sola puede asustar o tranquilizar sin motivo. Este capítulo enseña a leer un acumulado contra la meta repartida en el tiempo: dónde deberías ir hoy, a qué paso vas, a qué paso necesitas ir y qué distancia hay entre los dos pasos. Harás dos laboratorios con las ventas de noviembre y una práctica con pandas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html.

Es **miércoles 18 de noviembre de 2026**, al cierre del día, y **Valeria Saavedra**, la directora financiera de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), le escribe a **Tomás Quintero**, el analista de inteligencia de negocios (BI, *Business Intelligence*): «¿Llegamos a la meta del mes?». Tomás abre su **tablero** (*dashboard*: una pantalla que reúne los indicadores de un área para decidir de un vistazo) de ventas. La **tarjeta de indicador** (*KPI card*, el recuadro que muestra una cifra con su contexto) dice **US$4,93 millones** vendidos y, al lado, la meta de noviembre: **US$8,5 millones**.

Tomás sabe que esa pantalla no responde la pregunta. Un 58 % de avance (4,93 ÷ 8,5) parece un desastre, pero el mes va por el día 18 de 30. Y un 100 % de avance sería absurdo a mitad de mes. Lo que Valeria necesita es una cuenta contra el calendario. Este capítulo la arma pieza por pieza, con las ventas sintéticas de noviembre. Todos los datos de Alimentos Ejemplo son **inventados** y así se dice en el curso. El viernes 20, Valeria volverá a preguntar y Tomás hará con Claude un tablero completo, que se cuenta en el [capítulo 6 de «Artefactos interactivos en Claude»](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html); aquí se entiende **qué hay detrás de cada cifra**. Cómo se ve un indicador contra su meta y su historia lo viste en el [capítulo 2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html); aquí se agrega el tiempo.

## La maratón: no basta saber cuántos kilómetros llevas, importa a qué paso vas y cuántos faltan

> **Imagínalo así.** Una persona corre una maratón (42 km) y quiere terminar en 4 horas. A la hora y media ve que lleva 14 km. ¿Va bien? Depende de tres preguntas. **¿Dónde debería ir ya?** En 4 horas el paso es de 10,5 km por hora, así que a la hora y media debería llevar 15,75 km: va un poco atrás. **¿A qué paso viene?** 14 km en 1,5 horas son 9,3 km por hora. **¿A qué paso tiene que ir ahora?** Le faltan 28 km en 2,5 horas: 11,2 km por hora, más rápido que el paso que lleva. Con solo el «14 km» no puede decidir si acelera.

Un mes de ventas es la misma carrera: los kilómetros son dólares, las horas son días, y la meta es llegar a US$8,5 millones el día 30. El tablero de Tomás debe responder las tres preguntas del corredor con las cifras de hoy, 18 de noviembre.

*Diagrama: **Tres preguntas, tres cifras.** Tres tarjetas con el día 18 de noviembre: «¿Dónde debería ir hoy?» responde con la meta prorrateada, US$5,10 M (8,5 M × 18 ÷ 30); «¿A qué paso voy?», con el ritmo de ejecución, US$274 mil por día (4,93 M ÷ 18); y «¿A qué paso debo ir?», con el ritmo necesario, US$298 mil por día ((8,5 − 4,93) M ÷ 12 días). Debajo, el resultado: avance de 96,6 % y el estado Atrasado, escrito con palabras.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html#03-diagrama-1))

Cada pregunta tiene su nombre, y en este curso se usan siempre igual:

- **Meta prorrateada** (*prorated target*): la parte de la meta que corresponde a los días que han pasado. Responde «¿dónde debería ir?».
- **Avance** (*attainment*): lo acumulado dividido entre la meta prorrateada. Dice si voy adelante o atrás de donde debería.
- **Ritmo de ejecución** (*run rate*): lo que llevo vendido por cada día transcurrido. Responde «¿a qué paso voy?».
- **Ritmo necesario** (*required run rate*): lo que falta dividido entre los días que quedan. Responde «¿a qué paso debo ir?».
- **Proyección al cierre** (*end-of-period projection*): dónde terminaría el mes si sigo al ritmo de ejecución.

## El avance acumulado y la meta prorrateada: dónde debería ir hoy

El **acumulado** (*cumulative total*) es la suma de lo vendido desde el día 1 hasta hoy. Es la cifra que muestra la tarjeta: US$4.926.720, que Tomás redondea a **US$4,93 millones**. Por sí sola no dice nada, porque falta saber contra qué compararla. La comparación natural es la meta del mes, pero repartida en el tiempo.

El reparto más simple, el que usa este capítulo, es **parejo por días corridos**: si el mes tiene 30 días, cada día «pesa» un treintavo de la meta. Al día 18, la meta prorrateada es

> 8,5 M × 18 ÷ 30 = **US$5,10 M**

y el avance es lo que llevas dividido entre eso:

> 4,93 M ÷ 5,10 M = **96,6 %**

Dicho con palabras: Alimentos Ejemplo lleva el 96,6 % de lo que debería llevar hoy, y le faltan US$173 mil para ir «al día» (5.100.000 − 4.926.720). Compara con el 58 % de la cuenta ingenua: la cifra del acumulado era la misma y la lectura, muy distinta. **La comparación decide el mensaje.**

El avance se convierte en un estado con un **semáforo** (*RAG status*, de *Red, Amber, Green*, o *traffic light*: un color con una palabra que resume si el indicador va bien). En este curso el semáforo del ritmo es el mismo que usa Tomás en «Artefactos»:

| Estado | Condición del avance | Qué dice |
|---|---|---|
| **En ritmo** | 100 % o más | vas al día o adelantado |
| **Atrasado** | de 95 % a menos de 100 % | vas un poco atrás |
| **En riesgo** | menos de 95 % | vas claramente atrás |

Con 96,6 %, noviembre está **Atrasado**. Siempre se escribe la palabra, no solo el color: hay personas que no distinguen bien los colores, y una pantalla impresa en blanco y negro no tiene colores. Cómo se **fijan** estos **umbrales** (*thresholds*: los cortes de 95 % y 100 % que separan un estado de otro; con la variación natural del indicador y no por gusto) es tema del [capítulo 9 de «Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/09-metas-y-umbrales.html); aquí solo se **muestran**.

*Diagrama: **Semáforo de ritmo.** Una escala del avance de 90 % a 104 %, con tres zonas: En riesgo por debajo de 95 % (mover algo ya), Atrasado de 95 % a menos de 100 % (vigilar y preparar un plan) y En ritmo desde 100 % (seguir). Una flecha marca el 18 de noviembre: 96,6 %. Abajo, la cuenta: avance = acumulado ÷ meta prorrateada = 4,93 ÷ 5,10 = 96,6 %.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html#03-diagrama-5))

Una advertencia sobre el reparto parejo: repartir la meta igual por día supone que un domingo vende lo mismo que un martes. No es así, y noviembre de 2026 empieza en domingo. Ese error se corrige con el calendario de **días hábiles** (*business days*: los que no son sábado, domingo ni feriado) y con el perfil de la semana, en el [capítulo 4](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html); por ahora el reparto parejo basta para entender la mecánica.

## *Run rate* (ritmo de ejecución): lo que llevo dividido entre lo que ha pasado, proyectado al total

El **ritmo de ejecución** o ***run rate*** es el paso que llevas, medido en dólares por día:

> 4.926.720 ÷ 18 días = **US$273.707 por día**, unos **US$274 mil**.

Con ese paso se proyecta el cierre: se supone que cada día que falta se venderá lo mismo que el promedio de los días ya transcurridos. La **proyección al cierre** es el ritmo multiplicado por los días del mes:

> 273.707 × 30 = **US$8,21 M**, el 96,6 % de la meta.

Fíjate en que el 96,6 % de la proyección es el mismo número del avance. No es casualidad: cuando la meta se reparte parejo por días corridos, proyectar con el ritmo de ejecución equivale a suponer que lo que falta se vende «al mismo paso» que lo ya vendido, y el cociente es idéntico. Dicho de otro modo, **el avance y la proyección como porcentaje de la meta cuentan lo mismo**. Cuando en el capítulo 4 el reparto deje de ser parejo, dejarán de coincidir, y esa diferencia será información.

Dos precauciones con el *run rate*:

- **Es una cuenta, no una predicción.** Supone un paso constante, sin **tendencia** (*trend*: que el paso suba o baje con los días). Si las ventas tienen días fuertes y flojos (fines de semana, quincena), el supuesto es débil. Para amortiguar el efecto, muchos tableros miden el ritmo de los **últimos 7 días** y no del mes completo, porque una ventana de una semana entera contiene cada día de la semana exactamente una vez. En este mes el resultado es el mismo, **US$274 mil**, porque las ventas de noviembre son parejas: del 12 al 18 se vendieron US$1.915.500, que dividido entre 7 da 273,6 mil.
- **La palabra tiene otro uso en finanzas.** En empresas de suscripción, *run rate* suele ser el ingreso de un mes multiplicado por 12 para decir «a este paso, el año sería...». Aquí se usa para el mes y por día, como en «Artefactos»; si lo dices fuera de este curso, aclara la base.

## El ritmo necesario: lo que falta dividido entre el tiempo que queda

El ritmo de ejecución mira hacia atrás; el **ritmo necesario** mira hacia adelante. Es la tarea que queda dividida entre el tiempo que queda:

> (8,5 M − 4,93 M) ÷ 12 días = 3,573 M ÷ 12 = **US$298 mil por día**.

Los «12 días» son del 19 al 30: se resta el día 18, que ya cerró. Compara los dos pasos: hasta hoy se han vendido US$274 mil por día, y de aquí al cierre habría que vender US$298 mil por día, **8,8 % más**. Hay una referencia útil para saber si eso es realista: el mejor día de noviembre hasta hoy fue el lunes 9, con **US$325 mil**. El ritmo necesario equivale a casi un mejor día, todos los días, incluidos los sábados y domingos.

Mientras avanza el mes, el ritmo necesario cambia aunque la meta no cambie. Si se vende más que el ritmo necesario, baja; si se vende menos, sube, y cada día que pasa con ventas flojas deja menos días para remontar. El día 30 ya no quedan días y la cuenta divide entre cero: el tablero debe escribir «Mes cerrado» y no mostrar un error. Una anécdota que lo muestra: el día 28 el ritmo necesario sería de US$359 mil por día, más que el mejor día de todo el mes (327 mil); el día 29, de US$508 mil, más que el mejor día de toda la historia de la serie (401 mil).

*Diagrama: **De cuatro datos a cinco cifras.** A la izquierda, los cuatro datos: acumulado US$4,93 M, días transcurridos 18, días del mes 30 y meta US$8,5 M. A la derecha, las cinco cifras con su cuenta: meta prorrateada (meta × transcurridos ÷ mes = 5,10 M), avance (acumulado ÷ meta prorrateada = 96,6 %), ritmo de ejecución (acumulado ÷ transcurridos = 274 mil por día), proyección al cierre (ritmo de ejecución × días del mes = 8,21 M) y ritmo necesario ((meta − acumulado) ÷ días que quedan = 298 mil por día).* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html#03-diagrama-2))

Con los cuatro datos y estas cinco cuentas se arma todo el tablero de ritmo. Prueba cómo se mueven en el primer laboratorio.

> **Laboratorio interactivo: Avance del mes**
>
> Mueve el día de corte y el ajuste a las ventas acumuladas de Alimentos Ejemplo (sintéticas) y mira el avance, el ritmo de ejecución, la proyección y el ritmo necesario. En el día 18 y con 0 % deberías ver las cifras del capítulo; en el día 20, las de «Artefactos». Lleva el día de corte hasta el final del mes y mira qué pasa con el ritmo necesario. Después sube el ajuste a +5 % en el día 18: ¿cuántos puntos de avance ganas y cuánto baja el ritmo necesario?
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html#03-lab-1

## Brecha de ritmo: la distancia entre el que llevo y el que necesito, y la señal para actuar

Hay dos formas de medir lo que falta. La **brecha de monto** dice cuántos dólares van de atraso hoy: **US$173 mil** frente a la meta prorrateada. La **brecha de ritmo** (*run-rate gap*) dice cuántos dólares por día separan el paso que llevas del paso que necesitas: 298 − 274 = **US$24 mil por día**. La segunda es más útil, por una razón: la brecha de monto **crece** si nada cambia. La meta repartida pide US$283 mil por día (8,5 M ÷ 30) y se están vendiendo 274 mil: cada día se pierden unos 9,6 mil frente al plan. En 12 días eso suma 115 mil que se agregan a los 173 mil que ya faltan: **289 mil** de faltante al cierre, que es exactamente 8,5 M − 8,21 M.

*Diagrama: **Brecha de ritmo.** Barras horizontales en miles de dólares por día: la meta repartida (283), el ritmo de ejecución (274), el ritmo necesario (298) y el mejor día del mes hasta hoy (325). Un tramo marca la brecha de ritmo, 24 mil por día, 8,8 % más que lo que se lleva. Debajo: 12 días por 24 mil son unos 289 mil de faltante al cierre si nada cambia.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html#03-diagrama-3))

¿Cuándo la brecha obliga a actuar? No hay una cifra universal, pero sí una lectura ordenada, que Tomás deja escrita en la nota del tablero:

| Dónde cae el ritmo necesario | Cuánto cuesta acelerar | Qué muestra el tablero |
|---|---|---|
| Igual o menor que el ritmo de ejecución | Dentro de lo habitual: con el paso actual llegas | La brecha de ritmo, que es cero o negativa |
| Por encima del ritmo de ejecución, hasta el mejor día del mes | Por encima del promedio, pero ya ocurrió en el mes: hay que acelerar | La brecha en dólares por día |
| Por encima del mejor día del mes, hasta el récord de la serie | Por encima del mejor día del mes: ninguna aceleración normal alcanza | La alerta «Mes casi decidido» |
| Por encima del récord de la serie | Por encima del récord: nunca se ha vendido tanto en un día | La alerta «Mes casi decidido» y aviso a la gerencia |

Esta tabla **no pone estados**. El estado (En ritmo, Atrasado, En riesgo) lo da solo el avance, con el semáforo de arriba; la tabla mide el **esfuerzo**, y su alerta es un aviso aparte, que no cambia el color del semáforo.

Alimentos Ejemplo el día 18 está en el segundo renglón: su estado es Atrasado por el avance (96,6 %), y el esfuerzo es acelerar, que es posible y exige mover algo, pero todavía no es una causa perdida. La alerta de los renglones tercero y cuarto es la que da sentido al ritmo necesario: **avisa antes que el resultado**. Cuando el ritmo necesario supera lo que el equipo ha logrado en un día, el mes ya se decidió aunque no haya terminado. Tomás no necesita esperar al día 30 para decirlo.

Jugar con estas dos cantidades ayuda a sentirlas: en el segundo laboratorio cambias la meta y el ritmo diario y ves **dónde se cruzan las líneas** y cuántos días de ventaja o de atraso quedan.

> **Laboratorio interactivo: ¿Llego o no llego?**
>
> Hoy es el día 18 y Alimentos Ejemplo lleva US$4,93 M. Cambia la meta y el ritmo diario de aquí al cierre y mira dónde cruza la línea de ventas con la línea de la meta, y cuántos días antes o después del día 30 ocurre. Usa los botones para probar tu ritmo actual (274 mil), el ritmo necesario y tu mejor día. Busca la meta más baja con la que llegas al ritmo actual y el ritmo con el que llegas justo el día 30 a la meta de 8,5 M.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html#03-lab-2

## El gráfico de avance acumulado contra la línea de meta y la lectura de un vistazo

Las cifras caben en tarjetas, pero la relación entre ellas se ve mejor en un **gráfico de avance acumulado**: el eje horizontal es el día del mes; el vertical, los dólares acumulados. Se dibujan cuatro líneas, y cada una responde una de las preguntas de la maratón:

1. La **meta prorrateada**, una recta que sube de 0 a 8,5 M en 30 días. Es «dónde debería estar».
2. El **acumulado real**, que llega hasta hoy. Es «dónde estoy».
3. La **proyección** al ritmo de ejecución, una línea punteada desde hoy hasta el día 30. Es «dónde llego si sigo igual».
4. El **ritmo necesario**, una línea desde el punto de hoy hasta la meta. Es «por dónde tengo que subir».

*Diagrama: **Acumulado contra meta, día 18.** Gráfico de noviembre con el día en el eje horizontal y los dólares acumulados en el vertical. La recta de la meta prorrateada sube a 8,5 M el día 30; el acumulado real llega a 4,93 M el día 18, 173 mil por debajo de los 5,10 M de la recta; una línea punteada continúa al ritmo actual hasta 8,21 M y otra, más inclinada, sube hasta 8,5 M: es el ritmo necesario. Se ve de un vistazo que la línea que hay que recorrer es más empinada que la recorrida.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html#03-diagrama-4))

La lectura de un vistazo es geométrica: si la línea del acumulado va **debajo** de la meta, hay atraso; la **distancia vertical** es la brecha de monto; y la **inclinación** del tramo que falta, comparada con la del tramo recorrido, es la brecha de ritmo. Una persona que mira el gráfico cinco segundos sabe si el mes va bien sin leer una cifra. Si el gráfico agrega la **etiqueta con el estado** («Atrasado») y las dos cifras clave (8,21 M proyectados, 298 mil necesarios por día), cumple lo que el [capítulo 1](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html) pedía de un tablero: una pregunta, una decisión.

**Con qué se hace.** En una hoja de cálculo (Excel o Google Sheets), el acumulado es una suma que se arrastra hacia abajo (`=SUMA($B$2:B2)`) y la meta prorrateada, `=meta*dia/30`. En las herramientas de BI hay cálculos listos: Power BI trae funciones de tiempo en su lenguaje de fórmulas, **DAX** (*Data Analysis Expressions*), como [`TOTALMTD`](https://learn.microsoft.com/en-us/dax/totalmtd-function-dax), el total del mes a la fecha (*month to date*); Tableau, los [cálculos de tabla](https://help.tableau.com/current/pro/desktop/en-us/calculations_tablecalculations.htm) con totales acumulados; [Metabase](https://www.metabase.com/docs/latest/questions/query-builder/expressions-list), la suma acumulada (`CumulativeSum`); y [Grafana](https://grafana.com/docs/grafana/latest/panels-visualizations/query-transform-data/transform-data/), la transformación «Add field from calculation» con funciones acumuladas. En Python, `cumsum` de pandas. Cada una suma lo mismo, pero **ninguna reparte la meta por ti**: la meta prorrateada y el ritmo necesario son cuentas que defines tú, y el cálculo debe vivir en un solo lugar para que dos tableros no den cifras distintas (el [capítulo 13](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html) trata esa capa de definiciones). Una **inteligencia artificial** (*artificial intelligence*, IA) puede escribirte el gráfico y la fórmula, pero tú compruebas al menos dos cifras a mano antes de publicar, como en el [capítulo 16](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html).

### Práctica (en la terminal): Calcula el avance, el ritmo de ejecución y el ritmo necesario de noviembre con pandas

Vas a leer las ventas diarias sintéticas de Alimentos Ejemplo, filtrar noviembre de 2026, calcular cada día las cinco cifras del capítulo y graficar el acumulado contra la meta prorrateada. Necesitas Python instalado (los entornos virtuales se explican en [Programación en Python](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)). Crea una carpeta, un entorno virtual, actívalo e instala las bibliotecas:

```
# Windows (PowerShell)
mkdir tableros
cd tableros
python -m venv .venv
.venv\Scripts\activate
python -m pip install pandas matplotlib

# macOS y Linux
mkdir tableros
cd tableros
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pandas matplotlib
```

Guarda este programa como `avance_mes.py`. Lee los datos publicados del curso, sin descargar nada a mano:

```
"""Avance, ritmo de ejecución y ritmo necesario de noviembre (sintético)."""
import pandas as pd
import matplotlib.pyplot as plt

URL = "https://aaramirez.github.io/tableros-de-indicadores/datos/"
META = 8_500_000
DIAS_MES = 30

d = pd.read_csv(URL + "ventas-diarias.csv", parse_dates=["fecha"])
nov = d[(d.fecha >= "2026-11-01") & (d.fecha <= "2026-11-30")].copy()
nov["dia"] = nov.fecha.dt.day
nov["acumulado"] = nov.ventas_usd.cumsum()
nov["meta_prorrateada"] = META * nov.dia / DIAS_MES
nov["avance"] = nov.acumulado / nov.meta_prorrateada
nov["ritmo_ejecucion"] = nov.acumulado / nov.dia
nov["proyeccion"] = nov.ritmo_ejecucion * DIAS_MES
quedan = DIAS_MES - nov.dia
nov["ritmo_necesario"] = ((META - nov.acumulado) / quedan).where(quedan > 0)
mejor_noviembre = nov.ventas_usd.max()
record = d[d.fecha < "2026-11-01"].ventas_usd.max()

d18 = nov[nov.dia == 18].iloc[0]
print(f"Día 18: acumulado {d18.acumulado:,.0f}  meta prorrateada {d18.meta_prorrateada:,.0f}")
print(f"        avance {d18.avance:.1%}  ritmo de ejecución {d18.ritmo_ejecucion:,.0f}")
print(f"        proyección {d18.proyeccion:,.0f}  ritmo necesario {d18.ritmo_necesario:,.0f}")

print(f"Mejor día de noviembre: {mejor_noviembre:,.0f}. Mejor día de toda la historia: {record:,.0f}")
sobre_mes = nov[nov.ritmo_necesario > mejor_noviembre].iloc[0]
sobre_historia = nov[nov.ritmo_necesario > record].iloc[0]
print(f"El ritmo necesario supera el mejor día de noviembre desde el día {sobre_mes.dia} ({sobre_mes.ritmo_necesario:,.0f})")
print(f"El ritmo necesario supera el récord histórico desde el día {sobre_historia.dia} ({sobre_historia.ritmo_necesario:,.0f})")

fig, ax = plt.subplots(figsize=(8, 4.5))
ax.plot(nov.dia, nov.acumulado / 1e6, label="Acumulado real", color="tab:blue")
ax.plot(nov.dia, nov.meta_prorrateada / 1e6, "--", label="Meta prorrateada", color="tab:gray")
ax.set_xlabel("Día de noviembre")
ax.set_ylabel("US$ millones")
ax.set_title("Avance de ventas contra la meta prorrateada (datos sintéticos)")
ax.legend()
fig.savefig("avance.png", dpi=120, bbox_inches="tight")
print("Gráfico guardado en avance.png")
```

Ejecútalo y abre la imagen que genera:

```
python avance_mes.py
```

1. Compara las tres primeras líneas con las cifras del capítulo: 4.926.720, 5.100.000, 96,6 %, 273.707, 8.211.200 y 297.773 (la salida las muestra con coma de miles y punto decimal, al estilo de Python).
2. Abre `avance.png` y busca el día 18 en la gráfica: ¿cuánto separa las dos líneas?
3. Cambia `quedan > 0` por `quedan >= 0` y vuelve a ejecutar. ¿Qué pasa el día 30 y por qué?

**Qué observar:** (1) las cifras del día 18 coinciden con las del capítulo: avance 96,6 %, ritmo de ejecución 273.707, proyección 8.211.200 y ritmo necesario 297.773; (2) el ritmo necesario supera el mejor día de noviembre (327.060) desde el **día 28** (359.030 por día) y el mejor día de toda la historia de la serie (401.410) desde el **día 29** (507.520 por día): desde esos días el mes ya no se puede ganar con ventas normales; (3) con `>= 0` el día 30 divide entre cero y pandas escribe `inf` en lugar de un error, una cifra que ningún tablero debe mostrar: por eso el capítulo escribe «Mes cerrado».

## Ventas de Alimentos Ejemplo al día 18: el caso de Valeria Saavedra y la pregunta de si se llega al mes

Con las cinco cifras, Tomás le contesta a Valeria sin esperar a nadie. Su respuesta tiene cuatro frases, cada una con su cuenta a la vista:

1. «Hoy vamos **atrasados**: llevamos 4,93 M y a esta altura deberíamos ir en 5,10 M. Es un avance de **96,6 %**, US$173 mil por debajo.»
2. «Si seguimos a este paso, **US$274 mil por día**, el mes cierra en **US$8,21 M**, el 96,6 % de la meta: faltarían unos 289 mil.»
3. «Para llegar a 8,5 M hay que vender **US$298 mil por día** de aquí al cierre: 24 mil más por día, un 8,8 % más que hasta hoy.»
4. «Eso es casi nuestro mejor día de noviembre (325 mil), todos los días, también sábados y domingos. No es imposible, pero hay que **mover algo**.»

Es una respuesta que se puede discutir con números en la mano, y por eso es buena. Valeria no pregunta «cuánto llevamos», sino si hay que actuar, y la brecha de ritmo responde justo eso.

> **En la práctica.** Valeria le pide a **Marcela Bustos**, la gerenta comercial, que revise con su equipo qué se puede mover antes del cierre, y le pide a Tomás que el viernes le muestre el mismo corte, con dos días más (del 18 al 20). Tomás deja el cálculo en un solo lugar y pone en el tablero la fecha de corte («Datos al cierre del 18-11-2026»), la fórmula de cada cifra y el aviso de que la proyección supone un paso constante. El viernes 20, con el acumulado en US$5,50 M, las cifras serán las de «Artefactos»: avance 97,1 %, ritmo de ejecución 275 mil, proyección 8,25 M y ritmo necesario 300 mil por día. Al cierre, noviembre vendió **US$8,30 M, el 97,6 % de la meta**: mejor de lo que decía el ritmo simple, porque faltaban los días fuertes del fin de mes. El [capítulo 4](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html) explica por qué un día no es un día y cómo corregirlo con el calendario.

La idea clave: **El ritmo necesario avisa antes que el resultado: cuando supera lo que el equipo puede dar, el mes ya se decidió aunque no haya terminado.**

### Pruébate

- **Hoy es el día 12 de un mes de 30 días, la meta es 6,0 M y llevas 2,1 M. ¿Cuál es la meta prorrateada, el avance y el estado?**
  Respuesta: Meta prorrateada: 6,0 × 12 ÷ 30 = 2,4 M. Avance: 2,1 ÷ 2,4 = 87,5 %. Estado: En riesgo (menos de 95 %).
- **Con los mismos datos, ¿cuál es el ritmo de ejecución, la proyección y el ritmo necesario?**
  Respuesta: Ritmo de ejecución: 2,1 ÷ 12 = 175 mil por día. Proyección: 175 mil × 30 = 5,25 M. Ritmo necesario: (6,0 − 2,1) ÷ 18 = 216,7 mil por día, 23,8 % más que hasta ahora. En la tabla de esfuerzo está por encima del ritmo de ejecución; para saber si pasa del mejor día del mes habría que conocer ese día, y sin ese dato la alerta «Mes casi decidido» no se evalúa. El estado En riesgo viene del avance, no de esta cuenta.
- **¿Por qué el avance y la proyección como porcentaje de la meta dan el mismo número cuando la meta se reparte parejo por días corridos?**
  Respuesta: Porque proyectar con el ritmo de ejecución supone que lo que falta se vende al mismo paso que lo ya vendido, y la meta prorrateada supone un paso parejo: ambos dividen lo mismo entre lo mismo (en el ejemplo, 96,6 % en los dos).
- **El ritmo necesario es 298 mil por día y el mejor día del mes fue 325 mil. ¿Qué lectura hace el tablero?**
  Respuesta: Está por encima del ritmo de ejecución y por debajo del mejor día: hay que acelerar y exige esfuerzo, pero todavía es posible; el estado (Atrasado) lo da el avance. Si fuera mayor que el mejor día, el tablero encendería la alerta «Mes casi decidido».
- **¿Qué muestra un tablero el último día del mes en lugar del ritmo necesario?**
  Respuesta: «Mes cerrado» (o el resultado final): ya no quedan días y la cuenta divide entre cero.
- **¿Para qué sirve la brecha de ritmo si ya existe la brecha de monto?**
  Respuesta: La brecha de monto dice cuánto falta hoy, pero crece cada día en que el ritmo no alcanza; la brecha de ritmo dice cuánto más por día hay que vender, y de ahí sale el tamaño del esfuerzo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. El mes a la fecha (MTD, *month to date*) ya lo hace `TOTALMTD`. ¿Cómo se calculan el trimestre a la fecha (QTD, *quarter to date*) y el año a la fecha (YTD, *year to date*), y en qué se diferencian de una media móvil?
   Pista: busca «quarter to date year to date DAX TOTALQTD TOTALYTD».
2. ¿Qué es un *burn-up chart* y en qué se parece al gráfico de avance acumulado contra la meta?
   Pista: busca «burn up chart vs burn down chart».
3. ¿Cómo evitan Excel y una base de datos SQL (*Structured Query Language*) la división entre cero en una fórmula de tablero?
   Pista: busca «IFERROR Excel» y «SQL NULLIF división por cero».
4. ¿Qué es el *annual recurring revenue* (ingreso anual recurrente) y por qué un *run rate* anualizado puede dar una idea equivocada si hay temporada?
   Pista: busca «annualized run rate seasonality».

### Para saber más

- [Wikipedia: Run rate (inglés)](https://en.wikipedia.org/wiki/Run_rate) · lectura
- [Wikipedia: Burn down chart (inglés)](https://en.wikipedia.org/wiki/Burn_down_chart) · lectura
- [Microsoft Learn: función TOTALMTD de DAX](https://learn.microsoft.com/en-us/dax/totalmtd-function-dax) · documentación
- [Tableau: cálculos de tabla (inglés)](https://help.tableau.com/current/pro/desktop/en-us/calculations_tablecalculations.htm) · documentación
- [Metabase: lista de expresiones (inglés)](https://www.metabase.com/docs/latest/questions/query-builder/expressions-list) · documentación
- [pandas: Series.cumsum](https://pandas.pydata.org/docs/reference/api/pandas.Series.cumsum.html) · documentación
- [Artefactos interactivos en Claude: el mismo tablero hecho con Claude](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html) · curso
- [Definir indicadores: metas y umbrales](https://aaramirez.github.io/definicion-de-indicadores/09-metas-y-umbrales.html) · curso
