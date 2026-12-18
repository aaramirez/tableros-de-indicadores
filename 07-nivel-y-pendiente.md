---
titulo: "Cambio de nivel frente a cambio de pendiente"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 07 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cambio de nivel frente a cambio de pendiente

*En la segunda semana de diciembre de 2026, Tomás Quintero tiene dos preguntas sobre su escritorio. Federico Lagos quiere saber si las devoluciones suben desde julio «de a poco» o «de golpe», y Valeria Saavedra quiere una cifra de clientes activos para fines de 2027. Las dos series cambiaron, pero de maneras distintas, y la acción correcta es distinta en cada caso. Este capítulo enseña a distinguir un escalón de un giro, a ver cómo los delatan la media móvil, el gráfico de control y la proyección, a buscar la fecha del cambio y a decidir qué hacer con la base de la proyección. Harás dos laboratorios y una práctica con Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html.

En la segunda semana de diciembre de 2026, con los datos cargados hasta el 30 de noviembre, **Tomás Quintero**, analista de inteligencia de negocios (BI, *Business Intelligence*) de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), recibe dos mensajes. **Federico Lagos**, director de operaciones, escribe: «Las devoluciones están más altas desde mitad del año. ¿Estamos empeorando poco a poco o fue de golpe? Lo necesito para saber si busco una causa o una tendencia». **Valeria Saavedra**, directora financiera, pregunta: «Los clientes activos llegaron a 200.000. ¿Cuántos tendremos a fines de 2027? La hoja del presupuesto asume un ritmo parejo».

Son dos preguntas distintas y la respuesta de las dos empieza igual: mirar *cómo* cambió la serie, no solo *cuánto*. Las devoluciones subieron de golpe y se quedaron arriba. Los clientes activos no dieron ningún salto, pero desde mediados de 2025 suben el doble de rápido. Confundir uno con otro lleva a acciones equivocadas, y este capítulo enseña a no confundirlos.

Todos los datos del curso son **sintéticos**: la empresa, las personas y las cifras de Alimentos Ejemplo son inventadas para enseñar. Del capítulo [5](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html) usaremos la **media móvil** (*moving average*, el promedio de los últimos periodos), y del capítulo [6](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html), el **gráfico de control** (*control chart*), que avisa cuándo un dato sale de lo habitual.

## Un salto y un giro: la diferencia entre subir de golpe y empezar a subir más rápido

> **Imagínalo así.** El ascensor y la rampa. Imagina a una persona que sube por una rampa suave, a paso parejo. Hay dos formas de que llegue más arriba de lo previsto. Una es que tome un **ascensor**: de repente está unos pisos más arriba y luego sigue subiendo la rampa al mismo paso que antes. La otra es que la rampa **se empine**: no hay salto, pero desde ese punto cada paso la sube más, y la distancia con lo previsto crece con cada paso. En los dos casos la persona está más arriba que lo esperado, pero lo que hay que hacer es distinto: en el primero se corrige *dónde está parada*; en el segundo, *a qué ritmo avanza*.

Los dos movimientos tienen nombre. El **cambio de nivel** (*level shift*), o **escalón**, es un salto: la serie pasa a otro valor y desde ahí se mueve como antes. El **cambio de pendiente** (*trend change*), o **giro**, no tiene salto: lo que cambia es la inclinación de la **tendencia** (*trend*), es decir, cuánto sube o baja la serie por periodo. En un tablero (*dashboard*, el panel de indicadores) los dos se ven como «la serie está más arriba de lo esperado», y la diferencia solo aparece al mirar la brecha: en el escalón es fija; en el giro, crece.

*Diagrama: **Escalón y giro sobre una serie ilustrativa.** A la izquierda, un cambio de nivel en el mes 12: la serie sube 12 puntos de golpe y sigue con la misma inclinación; la brecha con lo que habría pasado (línea punteada) se mantiene fija en +12. A la derecha, un cambio de pendiente en el mismo mes: no hay salto, pero la serie sube tres veces más rápido, y la brecha llega a +24 en el mes 24. Debajo, la acción de cada uno: corregir la base o corregir el rumbo.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html#07-diagrama-1))

La idea que ordena todo el capítulo: **el escalón pide corregir la base; el giro pide corregir el rumbo**. Si se corrige el rumbo cuando lo que había era un salto, se buscará una tendencia que no existe; si se corrige la base cuando lo que había era un giro, la proyección quedará corta otra vez el mes siguiente.

## Cambio de nivel: un precio nuevo, un cliente grande que se va, una fábrica que para

Un cambio de nivel tiene causas que se pueden fechar con el calendario en la mano. Tres clases habituales:

- **Un precio nuevo.** Si desde el 1 de marzo la lista sube de precio, el ingreso por caja salta ese día y sigue igual de inclinado después. (Ejemplo general, sin cifras de la empresa.)
- **Un cliente grande que se va, o que llega.** Una cadena de supermercados que deja de comprar quita de golpe una parte de las ventas semanales y no vuelve el lunes siguiente.
- **Una fábrica que para.** Si una línea queda fuera de servicio para siempre, la capacidad cae a otro nivel. Cuidado: si la línea para solo unos días y vuelve, no es un escalón, es un pulso (más adelante).

El caso de Alimentos Ejemplo está en las devoluciones semanales de cajas. Hasta la semana del 29 de junio de 2026, las devoluciones rondan **308 cajas** por semana (la fase de referencia del capítulo [6](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html), las 52 semanas de 2025, da 308,2), con una variación típica (desviación estándar común de las 52 semanas) de unas 16 cajas; el capítulo 6 usa 18,4, que sale de los rangos móviles y es la que dibuja su gráfico de control. Desde la semana del 6 de julio la serie pasa a **unas 346 cajas** (21 semanas de datos), y no ha vuelto. El salto es de unas **38 cajas, un 12 %**. Antes del salto, la serie oscilaba en torno a 308; después, oscila en torno a 346, con el mismo ruido de siempre. Es un escalón limpio.

Qué provocó el cambio de julio es otra historia, y se investiga con las herramientas del capítulo [11](https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html) de «La voz del cliente», sobre la causa raíz de los reclamos. Aquí interesa el *tipo* de cambio: un escalón dice que algo se movió *una vez*, en una fecha que se puede buscar, y que el estado actual es otro. No dice que las cosas se estén deteriorando de a poco.

## Cambio de pendiente: la tendencia que se acelera o se frena y que nadie ve a tiempo

El giro es más traicionero, porque no tiene una fecha visible. Los clientes activos de Alimentos Ejemplo lo ilustran. Desde diciembre de 2022 hasta junio de 2025, la cuenta de clientes crecía unos **350 por mes**. En julio de 2025 se relanzó la tienda en línea y desde entonces crece unos **700 por mes**, casi el doble. En ningún mes hubo un salto: simplemente cada mes agrega más que antes.

Nadie lo vio a tiempo, y la razón es que cada mes, por separado, no dice nada. Los incrementos mensuales de clientes antes del cambio promediaban 347 con una variación de unos 208 (muy ruidosos). Los de julio, agosto, septiembre y octubre de 2025 fueron 924, 694, 838 y 413: los cuatro por encima del promedio anterior, pero con tanto ruido que cualquiera diría «fue un buen trimestre» y no «cambió el ritmo». Recién cuando se acumulan meses la diferencia se vuelve evidente. Con una recta ajustada solo a los meses desde julio de 2025, la pendiente estimada con 3 meses de datos es 766; con 4, 667; con 6, 692, y con 12, 688. Pasados unos seis meses, la estimación ya se parece al ritmo de largo plazo (cerca de 700); antes, es muy inestable.

*Diagrama: **Cuatro formas de que un dato se aleje de lo habitual, con series de Alimentos Ejemplo.** Escalón: las devoluciones semanales pasan de unas 308 a unas 346 cajas desde el 6 de julio de 2026 y no vuelven. Giro: los clientes activos suben unos 350 por mes hasta junio de 2025 y unos 700 desde julio; la línea punteada es lo que habría pasado sin el giro. Pulso: las ventas semanales caen en las semanas del 10 y del 17 de agosto de 2026, por la parada de la línea de pastas, y luego vuelven. Atípico (serie ilustrativa): un solo dato fuera de lugar en una serie estable.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html#07-diagrama-2))

Una advertencia que sale de aquí: **un giro es un cambio de *ritmo*, y para verlo hay que mirar el ritmo**. La serie en niveles (200.000 clientes) esconde el cambio; los incrementos mensuales o la pendiente lo muestran.

## Cómo se ven en el gráfico de control, en la media móvil y en la proyección

Cada herramienta que el tablero ya usa reacciona de manera distinta a los dos cambios. Con los datos reales de Alimentos Ejemplo:

| Herramienta | Escalón (devoluciones) | Giro (clientes activos) |
|---|---|---|
| **Media móvil** | Tarda en alcanzar el nuevo nivel: la de 4 semanas llega en unas 4 semanas, la de 13 semanas, en unas 13 | Queda siempre atrás, en unos 1.750 clientes con una media de 6 meses (la regla: unos (ventana − 1) ÷ 2 meses de pendiente, o sea 2,5 × 700 = 1.750) |
| **Gráfico de control** (valores individuales y rangos móviles del capítulo [6](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html): centro 308,2 y límites 252,8 y 363,5, con las 52 semanas de 2025) | Avisa **en la segunda semana**: la del 6 de julio (363) queda justo dentro; la del 13 de julio (367) y la del 27 (373) son señal | Una sola serie en niveles casi no avisa; si se grafican los **incrementos mensuales**, avisa recién con una racha de ocho meses del mismo lado (febrero de 2026) |
| **Proyección lineal** | Lo lee como una subida lenta (0,4 cajas por semana) y no como un nivel nuevo: dice 335 hoy cuando la realidad es 346 | Proyecta unos 458 clientes por mes, cuando el ritmo actual es de unos 700: se queda corta cada mes un poco más |

*Diagrama: **Tres herramientas, dos cambios.** Arriba, el escalón de las devoluciones: la media móvil de 4 semanas llega pronto al nuevo nivel y la de 13 semanas tarda; el gráfico de control marca señal en la segunda semana (367 contra un límite de 364); la recta de tendencia lo ve como una subida de 0,4 cajas por semana. Abajo, el giro de los clientes activos: la media móvil de 6 meses se queda 1.750 clientes atrás; el gráfico de control de los incrementos mensuales marca una racha de ocho meses sobre el centro; la recta única proyecta 458 por mes y el ritmo real es de 700.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html#07-diagrama-3))

Para un **gráfico de control** del capítulo 6, un escalón es lo más fácil de ver: un punto fuera del límite que se repite. El giro, en cambio, no se ve en el gráfico de los niveles porque la serie siempre está «fuera» respecto de su pasado y no tiene una media estable. Lo que se grafica entonces es el *cambio* (la resta de un mes y el anterior), que sí tiene media estable, y se aplican las reglas de racha. Los incrementos de clientes antes del cambio tenían centro en 347 y límite superior en 972; los incrementos posteriores no pasan el límite casi nunca (dos puntos de 17), pero **los primeros ocho meses quedan todos por encima del centro**, y esa racha es la señal.

La **media móvil** es el instrumento que mejor enseña el rezago. En un escalón, llega al nuevo nivel cuando la ventana se llena de datos nuevos: una media de 4 semanas lo hace en 4, una de 13 semanas en 13. En un giro nunca lo alcanza: se queda atrás por (ventana − 1) ÷ 2 periodos de pendiente. Con la ventana de 6 meses y 700 clientes por mes: 2,5 × 700 = 1.750 clientes de rezago. Es el precio de suavizar (capítulo 5).

La **proyección lineal** (la recta de tendencia que se prolonga hacia adelante; el capítulo [8](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html) la desarrolla) es la más engañosa. Una recta única ajustada a toda la serie es un promedio de los dos regímenes. Ante un escalón, lo convierte en una pendiente falsa; ante un giro, se queda en la pendiente promedio, que no es la de hoy.

> **Laboratorio interactivo: Escalón o giro**
>
> Una serie ilustrativa de 36 meses que sube 1 por mes. Mueve el mes del cambio, el tamaño del salto y la nueva pendiente. La línea azul es la serie, la naranja la media móvil de 6 meses, la recta discontinua la proyección a 6 meses ajustada a los datos conocidos, y la punteada gris lo que seguiría pasando de verdad. Prueba el escalón de +12 y mira cuánto tarda la media móvil; prueba el giro de 1 a 3 por mes y mira cómo se abre el error de la proyección; luego marca «Reiniciar la base en el cambio».
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html#07-lab-1

Dos usos de las herramientas del mercado, a diciembre de 2026: las herramientas de inteligencia de negocios traen líneas de tendencia y, en algunas, detección de anomalías; por ejemplo, el panel de análisis de [Power BI](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-analytics-pane) ofrece línea de tendencia, pronóstico y anomalías sobre gráficos de líneas, y [Tableau](https://help.tableau.com/current/pro/desktop/en-us/trendlines_add.htm) ofrece líneas de tendencia con varios modelos. Ninguna sabe por sí sola que hubo un relanzamiento en julio: ven puntos, no hechos.

## Punto de cambio (*change point*): buscar cuándo cambió el comportamiento

Un **punto de cambio** (*change point*) es el momento en que una serie empezó a comportarse distinto. A veces se conoce de antemano (el día del relanzamiento) y a veces hay que buscarlo. La búsqueda más sencilla funciona así:

1. Elige un mes de corte.
2. Ajusta una recta a los meses anteriores y otra a los siguientes.
3. Mide el **error cuadrático** (*sum of squared errors*): para cada mes, la distancia entre el dato y su recta, elevada al cuadrado, y todo sumado. Cuanto menor, mejor ajustan las rectas.
4. Repite con cada mes de corte posible y quédate con el corte de menor error.

Con los clientes activos de Alimentos Ejemplo, una sola recta deja un error de **58,1 millones** (en unidades de clientes al cuadrado, un número sin significado propio salvo para comparar). Con dos rectas y el corte en **julio de 2025** el error baja a **0,85 millones**: una mejora de 98,5 %. El mínimo cae exactamente en el mes del relanzamiento de la tienda en línea, sin que el método supiera nada del relanzamiento. Las pendientes de las dos rectas son 350 y 700 por mes.

*Diagrama: **Error de las dos rectas según el mes de corte.** Para cada mes de corte entre junio de 2023 y junio de 2026 se ajustan dos rectas a los clientes activos y se suma el error cuadrático. Una sola recta deja 58,1 millones (línea roja punteada). La curva forma una V y su mínimo, 0,85 millones, está en julio de 2025. Cuanto más lejos del mes real del cambio, peor ajustan las dos rectas.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html#07-diagrama-4))

> **Laboratorio interactivo: Buscador de cambios**
>
> Arrastra el mes de corte sobre la serie de clientes activos (o usa los botones de un mes). Para cada corte ves las dos rectas, sus pendientes, el error de la pareja y cuánto mejora frente a una sola recta; abajo, la curva del error para todos los cortes. Busca el valle y compáralo con el botón «Ir al mejor corte». Observa también cuánto cambia el error al moverte uno o dos meses.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html#07-lab-2

Una advertencia que importa: **dos rectas siempre ajustan mejor que una**, aunque no haya cambio de verdad, porque tienen más parámetros que ajustar (cuatro números en lugar de dos), es decir, más libertad para pegarse a los datos. Lo que convence es que la mejora sea enorme (98,5 %) y que el corte coincida con un hecho que se pueda fechar. Si la mejora es del 5 %, es probable que sea ruido. Los métodos formales penalizan cada recta adicional para no ver cambios donde no los hay; entre los más conocidos están la **suma acumulada** (*CUSUM*, *cumulative sum*; véase [Wikipedia, CUSUM](https://en.wikipedia.org/wiki/CUSUM)) y la familia de algoritmos de detección de puntos de cambio que recopila la biblioteca de Python [`ruptures`](https://centre-borelli.github.io/ruptures-docs/). Para esas técnicas, el fondo matemático está en «[Series de tiempo](https://aaramirez.github.io/mate-series-de-tiempo/temario.html)». En una hoja de cálculo puede hacerse con la función `FORECAST.LINEAR` de [Excel](https://support.microsoft.com/en-us/office/forecasting-functions-reference-897a2fe9-6595-4680-a0b0-93e0308d5f6e) o `FORECAST` de [Google Sheets](https://support.google.com/docs/answer/3094022) sobre cada tramo.

### Práctica (en la terminal): Una recta contra dos sobre los clientes activos de Alimentos Ejemplo

Vas a ajustar una recta a toda la serie y dos rectas separadas en julio de 2025, y a medir cuánto se equivoca la recta única en el último trimestre. Necesitas Python 3 y conexión a Internet (los datos son sintéticos y están publicados en el curso). Prepara un entorno virtual con las bibliotecas (detalle en [Programación en Python, entornos virtuales y pip](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)):

```
# Windows
python -m venv tableros
tableros\Scripts\activate
pip install numpy pandas matplotlib

# macOS y Linux
python3 -m venv tableros
source tableros/bin/activate
pip install numpy pandas matplotlib
```

Guarda este script como `corte.py`:

```
import numpy as np
import pandas as pd
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

URL = "https://aaramirez.github.io/tableros-de-indicadores/datos/clientes-activos.csv"
df = pd.read_csv(URL)
y = df["clientes_activos"].to_numpy()
t = np.arange(len(y))

# 1) Una sola recta sobre los 48 meses
b1, a1 = np.polyfit(t, y, 1)
err1 = y - (a1 + b1 * t)
print(f"Recta única: {b1:.0f} clientes por mes; error típico {np.sqrt((err1**2).mean()):.0f}")

# 2) Dos rectas separadas en el mes 31 (julio de 2025)
k = 31
bA, aA = np.polyfit(t[:k], y[:k], 1)
bB, aB = np.polyfit(t[k:], y[k:], 1)
err2 = np.where(t < k, y - (aA + bA * t), y - (aB + bB * t))
print(f"Dos rectas: {bA:.0f} antes y {bB:.0f} después; error típico {np.sqrt((err2**2).mean()):.0f}")

# 3) ¿Cuánto se equivoca la recta única en el último trimestre?
#    Se ajusta con los primeros 45 meses (hasta agosto de 2026) y se proyectan septiembre, octubre y noviembre.
n = 45
b, a = np.polyfit(t[:n], y[:n], 1)
proy_unica = a + b * t[n:]
bN, aN = np.polyfit(t[k:n], y[k:n], 1)          # recta solo con los meses desde el cambio
proy_nueva = aN + bN * t[n:]
tabla = pd.DataFrame({
    "mes": df["mes"][n:].to_numpy(),
    "real": y[n:],
    "recta_unica": proy_unica.round(0),
    "error_unica_pct": ((proy_unica - y[n:]) / y[n:] * 100).round(2),
    "recta_desde_cambio": proy_nueva.round(0),
    "error_nueva_pct": ((proy_nueva - y[n:]) / y[n:] * 100).round(2),
})
print(tabla.to_string(index=False))

# 4) Dónde estarían en noviembre de 2027 (12 meses después del último dato)
t_fin = len(y) + 11
print(f"Nov 2027: recta única {a1 + b1 * t_fin:.0f}; recta desde el cambio con los 48 meses {aB + bB * t_fin:.0f}")

# 5) Gráfico
fig, ax = plt.subplots(figsize=(8, 4))
ax.plot(t, y, color="#2a4fd6", label="Clientes activos")
ax.plot(t, a1 + b1 * t, "--", color="gray", label="Una recta")
ax.plot(t[:k], aA + bA * t[:k], color="#d4492f", label="Recta antes del corte")
ax.plot(t[k:], aB + bB * t[k:], color="#16845a", label="Recta después del corte")
ax.axvline(k, color="black", linestyle=":")
ax.set_xlabel("Mes (0 = diciembre de 2022)")
ax.set_ylabel("Clientes")
ax.legend()
fig.tight_layout()
fig.savefig("clientes-corte.png", dpi=120)
```

Debería imprimir (el «error típico» es la raíz del error cuadrático medio):

```
Recta única: 458 clientes por mes; error típico 1100
Dos rectas: 350 antes y 700 después; error típico 133
    mes   real  recta_unica  error_unica_pct  recta_desde_cambio  error_nueva_pct
2026-09 198713     196151.0            -1.29            198585.0            -0.06
2026-10 199402     196589.0            -1.41            199280.0            -0.06
2026-11 200000     197027.0            -1.49            199976.0            -0.01
Nov 2027: recta única 203183; recta desde el cambio con los 48 meses 208426
```

Ejecútalo y abre `clientes-corte.png`:

```
# Windows
python corte.py

# macOS y Linux
python3 corte.py
```

Después cambia `k = 31` por `k = 20` y por `k = 40` y vuelve a ejecutar.

**Qué observar:** (1) la recta única se equivoca en el último trimestre entre 1,3 % y 1,5 % (unos 2.600 a 3.000 clientes) y siempre por debajo del dato, porque se quedó con el ritmo promedio y no con el de hoy; la recta ajustada solo desde el cambio acierta con menos de 0,1 % de error. (2) En noviembre de 2027 las dos proyecciones se separan unos 5.200 clientes (2,5 %): la cifra que le darías a Valeria depende de qué base uses. (3) Con `k = 20` o `k = 40` el error típico de las dos rectas sube mucho respecto de 133: un corte mal puesto mezcla dos regímenes en el mismo tramo.

## Eventos, promociones y atípicos (*outliers*): cuándo un dato raro no es un cambio

No todo dato raro es un cambio. Hay tres cosas que se parecen a un cambio y no lo son:

- **Un atípico** (*outlier*): un solo dato lejos de los demás, por un error de carga, un pedido gigante que no se repetirá o un día con un fallo. Se revisa, se corrige si es un error y no cambia la base.
- **Un pulso** (*pulse*, un cambio temporal): la serie se aleja varias semanas y vuelve a su nivel. Una promoción, un feriado largo, una huelga o una parada de planta son pulsos. En agosto de 2026 la línea de pastas de Alimentos Ejemplo estuvo parada del 10 al 23 de agosto: las ventas de las semanas del 10 y del 17 fueron de US$1,74 M y 1,71 M, contra unos 1,9 M de las vecinas, y la semana del 24 ya estaba en US$1,99 M. Un pulso no cambia la base: se marca en el gráfico, se explica y se sigue.
- **Un efecto del calendario**: Navidad, Año Nuevo, el fin de mes o la quincena. Se repiten todos los años y por eso no son cambios, sino parte del perfil esperado (capítulo [4](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html)).

La prueba para distinguir es mirar si el valor **se queda** o **vuelve**. Si se queda arriba y con la misma inclinación, es un escalón; si se queda y la inclinación cambió, es un giro; si vuelve, es un pulso (varias semanas) o un atípico (un solo dato). Las devoluciones llevan 21 semanas arriba: no es un pulso. Y el gráfico de control tiene aquí un papel: una racha de ocho semanas del mismo lado de la media, que llegó el 24 de agosto de 2026 (ocho semanas después del salto), es una señal de que el valor se queda.

*Diagrama: **Árbol para decidir qué es un dato raro.** Primera pregunta: ¿lo explica el calendario? Si sí, es estacionalidad y no hay cambio. Si no: ¿volvió a su nivel anterior en pocas semanas? Si volvió, un solo dato es un atípico y varias semanas, un pulso o evento: en los dos casos no se cambia la base y se anota la causa. Si no volvió: ¿cambió solo la altura o también la inclinación? La altura es un escalón (se corrige la base); la inclinación, un giro (se corrige el rumbo).* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html#07-diagrama-5))

Los **eventos** y las **promociones** conocidos se anotan antes de que ocurran. Un buen tablero tiene una tabla de eventos (fecha de inicio, fecha de fin y descripción) y los marca con una banda en el gráfico: así, cuando alguien pregunte por qué cayeron las ventas del 10 al 23 de agosto, la respuesta ya está a la vista. Y las proyecciones los tratan aparte: una proyección no debería aprender de un pulso, porque no es la nueva normalidad. En el capítulo [8](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html) se verá qué pasa con un evento único.

## Qué hacer cuando cambió el régimen: reiniciar la base de la proyección

Cuando se confirma un escalón o un giro, se dice que cambió el **régimen** (*regime*): el sistema que genera la serie ya no es el de antes. Lo que corresponde es **reiniciar la base de la proyección**: proyectar usando solo los datos del régimen nuevo. En Alimentos Ejemplo:

- **Devoluciones (escalón).** La base es el nuevo nivel, unas 346 cajas por semana. El gráfico de control de las devoluciones se recalcula con las semanas desde el 6 de julio una vez que hay suficientes (la regla de recálculo está en el capítulo 6), y se anota en el tablero «nuevo nivel desde el 6 de julio de 2026». Lo que sigue es averiguar por qué subió, que es el trabajo de Federico.
- **Clientes activos (giro).** La proyección usa la recta desde julio de 2025 (unos 700 por mes) y no la de toda la serie (458). Para noviembre de 2027 son unos **208.400 clientes** contra unos **203.200**. Es la cifra que Tomás le da a Valeria, con una nota: «ritmo de los últimos 17 meses; si la tienda en línea se estanca, será menor».

*Diagrama: **Reiniciar la base de la proyección.** Clientes activos de Alimentos Ejemplo y su proyección a doce meses. La recta ajustada a toda la serie llega a unos 203.200 clientes en noviembre de 2027; la ajustada solo con los meses desde julio de 2025 (el régimen nuevo) llega a unos 208.400. La diferencia es de unos 5.200 clientes (2,5 %) y crece con el horizonte. Los meses anteriores al cambio se conservan en el gráfico, pero dejan de usarse para proyectar.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html#07-diagrama-6))

Reiniciar la base tiene un costo, y conviene decirlo: **hay menos datos**. Con 3 meses de régimen nuevo, la pendiente es inestable (766 contra unos 700); con 6, ya es razonable. La regla que se puede seguir es dar la proyección con la base nueva desde que hay unos seis periodos, indicar que es provisional y mostrar el margen de error (capítulo [9](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html)). Y cuando el cambio es muy reciente, mostrar las dos bases y decir cuál se usa y por qué.

Dos defensas más: anotar la fecha y la causa del cambio en la ficha del indicador (la versión de la ficha, en el capítulo [3](https://aaramirez.github.io/definicion-de-indicadores/03-la-ficha-tecnica.html) de «Definir indicadores»), y no mezclar periodos de regímenes distintos en una comparación interanual (*year over year*, YoY: un periodo contra el mismo periodo del año anterior) sin avisar (capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html), la base anormal).

> **En la práctica.** Tomás le responde a Federico: «Fue de golpe. El 6 de julio las devoluciones pasaron de unas 308 cajas por semana a unas 346 y llevan 21 semanas ahí, sin tendencia. Busquemos qué cambió esa semana». Le responde a Valeria: «El ritmo es de unos 700 clientes por mes desde julio de 2025, el doble que antes. A noviembre de 2027, unos 208.400; con el ritmo de toda la serie serían 203.200, pero esa base está vencida». Y en el tablero deja tres cosas: una línea vertical con la fecha del cambio en cada gráfico, la proyección desde la base nueva con la nota «base reiniciada en julio de 2025» y el evento de agosto de 2026 marcado como pulso. Con qué se hace: el análisis es de pandas y NumPy (`np.polyfit` para las rectas); el mercado ofrece líneas de tendencia y detección de anomalías en las herramientas de BI, y un asistente de inteligencia artificial (IA, *Artificial Intelligence*) puede proponer los puntos de cambio, pero la fecha se confirma con un hecho real (un relanzamiento, un cambio de ruta) y no solo con el ajuste.

La idea clave: **Un cambio de nivel pide corregir la base; un cambio de pendiente pide corregir el rumbo: confundirlos lleva a la acción equivocada.**

### Pruébate

- **¿Qué diferencia hay entre un cambio de nivel y un cambio de pendiente?**
  Respuesta: En el de nivel la serie salta a otro valor y sigue con la misma inclinación: la brecha con lo esperado es fija. En el de pendiente no hay salto, pero la inclinación cambia: la brecha crece cada periodo.
- **Las devoluciones pasan de 308 a 346 cajas por semana y se quedan ahí. ¿Es un escalón, un giro o un pulso?**
  Respuesta: Un escalón: sube unas 38 cajas (12 %) de una vez y no vuelve. Un pulso volvería al nivel anterior en pocas semanas y un giro seguiría subiendo.
- **¿Por qué una media móvil de 6 meses queda unos 1.750 clientes por debajo del dato en los clientes activos?**
  Respuesta: Porque una media móvil queda atrás (ventana − 1) ÷ 2 periodos de pendiente: con 6 meses son 2,5 meses de 700 clientes por mes, 1.750.
- **¿Por qué un gráfico de control de los niveles de clientes activos no sirve para ver el giro, y qué se grafica en su lugar?**
  Respuesta: Porque la serie sube siempre y no tiene una media estable. Se grafican los incrementos mensuales, que sí la tienen, y se aplican las reglas de racha (ocho meses seguidos del mismo lado del centro).
- **Dos rectas siempre ajustan mejor que una. ¿Cómo sabes que un punto de cambio es de verdad?**
  Respuesta: La mejora tiene que ser enorme (aquí, 98,5 % menos de error) y el corte tiene que coincidir con un hecho que se pueda fechar, como el relanzamiento de julio de 2025. Una mejora pequeña es probablemente ruido.
- **Las ventas semanales caen unas dos semanas por la parada de una línea y vuelven. ¿Hay que reiniciar la base de la proyección?**
  Respuesta: No. Es un pulso: se marca en el gráfico y se explica, pero la base no cambia porque la serie volvió a su nivel.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **error cuadrático** y por qué se eleva al cuadrado la distancia entre el dato y la recta en lugar de sumarla tal cual?
   Pista: busca «mínimos cuadrados ordinarios por qué se elevan al cuadrado».
2. ¿Qué es el algoritmo **CUSUM** y cómo detecta que el promedio de una serie se movió?
   Pista: busca «CUSUM control chart cumulative sum».
3. ¿Qué es una **ruptura estructural** (*structural break*) en economía y cómo se la contrasta?
   Pista: busca «prueba de Chow ruptura estructural».
4. ¿Qué es la **regresión por tramos** (*piecewise regression* o *segmented regression*) y en qué se diferencia de ajustar dos rectas por separado?
   Pista: busca «piecewise linear regression continuity».
5. ¿Cómo se calculan los criterios de información AIC (*Akaike Information Criterion*) y BIC (*Bayesian Information Criterion*), y en qué se diferencian en cuánto castigan a cada parámetro adicional?
   Pista: busca «AIC BIC penalización número de parámetros diferencia».

### Para saber más

- [Hyndman y Athanasopoulos, Forecasting: Principles and Practice (3.ª ed.), en línea](https://otexts.com/fpp3/) · libro
- [Wikipedia: Change detection (inglés)](https://en.wikipedia.org/wiki/Change_detection) · lectura
- [Wikipedia: Structural break (inglés)](https://en.wikipedia.org/wiki/Structural_break) · lectura
- [ruptures: detección de puntos de cambio en Python](https://centre-borelli.github.io/ruptures-docs/) · documentación
- [Power BI: detección de anomalías en gráficos de líneas](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-anomaly-detection) · documentación
- [Series de tiempo: temario](https://aaramirez.github.io/mate-series-de-tiempo/temario.html) · curso
