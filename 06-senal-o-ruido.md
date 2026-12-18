---
titulo: "Señal o ruido: gráficos de control"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 06 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Señal o ruido: gráficos de control

*El lunes 7 de diciembre de 2026, Federico Lagos le cuenta a Tomás Quintero que cada lunes su equipo gasta una hora explicando por qué las devoluciones subieron o bajaron treinta o cuarenta cajas, y que nunca encuentran la causa. Tomás revisa las 99 semanas del archivo y descubre algo peor: mientras se explicaba el ruido, el nivel de las devoluciones cambió en julio y nadie lo vio. Este capítulo enseña a distinguir una variación normal de un cambio de verdad con el gráfico de control de Shewhart: la línea central, los límites, las reglas de señal, cómo calcularlos sin trampa y cuándo no reaccionar. Harás tres laboratorios y una práctica con pandas y matplotlib.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html.

Es el lunes 7 de diciembre de 2026. **Federico Lagos**, director de operaciones de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), le dice a **Tomás Quintero**, el analista de inteligencia de negocios (BI, *Business Intelligence*): «Cada lunes miro las devoluciones de la semana. Si subieron, mi equipo pasa una hora buscando qué hicimos mal; si bajaron, buscamos a quién felicitar. Llevamos meses y nunca encontramos nada. ¿Cómo sé cuándo una semana es de verdad distinta?». Tomás abre el archivo de devoluciones semanales: 99 semanas, de enero de 2025 a noviembre de 2026. Y ve que las explicaciones que el equipo buscó cada lunes eran, casi todas, una pregunta sin respuesta, porque no había nada que explicar.

Todos los datos del curso son **sintéticos**: la empresa, las personas y las cifras de Alimentos Ejemplo son inventadas para enseñar. Del capítulo [5](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html) viene la idea de que una media móvil suaviza y atrasa; aquí se resuelve lo que ella no puede, que es avisar a tiempo de un cambio. El capítulo [7](https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html) sigue con la forma del cambio (un escalón o un giro), y en el [capítulo 9 de «Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/09-metas-y-umbrales.html) está cómo se calibra un semáforo (*RAG status*, del inglés *red, amber, green*: rojo, ámbar, verde) con la variación natural.

## El pulso del paciente: variar es normal, lo grave es salirse de lo habitual

> **Imagínalo así.** El pulso de un paciente. Un enfermero que toma el pulso a una persona sana encuentra 68, luego 74, luego 71 y luego 82 después de subir una escalera. Ninguna de esas cifras es una emergencia: el pulso **siempre** varía, con el café, el sueño y el ánimo. Lo que preocupa es un 140 en reposo, o que una persona que siempre ronda 70 pase a rondar 95 y se quede ahí. Para decidir, el enfermero no necesita explicar cada latido de más: necesita saber cuál es el rango habitual **de ese paciente** y mirar cuándo sale de él o cuándo cambia de forma sostenida.

Las devoluciones de Alimentos Ejemplo se comportan como ese pulso. Durante 2025, la empresa recibió de vuelta entre 278 y 353 cajas por semana, con un promedio de unas 308. Una semana cualquiera puede subir 40 o 50 cajas contra la anterior sin que nada haya cambiado: un camión que llegó tarde, un lote con más reclamos, una semana con más pedidos. De las 78 semanas anteriores a julio de 2026, **diez** tuvieron un salto de más de 40 cajas contra la semana previa, y el mayor fue de +75 cajas (de 278 a 353, el 21 de julio de 2025, un 27 % más). Cada uno parece una noticia en el tablero. Ninguno lo era.

Esa es la pregunta de este capítulo: **¿este dato es una variación normal del indicador, o algo cambió de verdad?** Un tablero (*dashboard*, el panel de indicadores) no puede contestarla con una flecha roja o verde contra la semana pasada, porque la semana pasada también tiene su propio azar. Hace falta una vara que diga qué es habitual para ese indicador. Esa vara es el gráfico de control.

## Causa común y causa especial: la idea de Walter Shewhart y W. Edwards Deming

El ingeniero estadounidense **Walter A. Shewhart** trabajaba en la Western Electric (que junto con la compañía telefónica AT&T creó en 1925 los Laboratorios Bell, *Bell Labs*) cuando, el 16 de mayo de 1924, escribió un memorando interno de una página que presentaba el gráfico de control como herramienta para distinguir dos tipos de variación ([Wikipedia: Control chart](https://en.wikipedia.org/wiki/Control_chart)). Su libro *Economic Control of Quality of Manufactured Product* (1931) recogió la teoría. Llamó a los dos tipos **causas fortuitas** (*chance causes*) y **causas asignables** (*assignable causes*). Los nombres que se usan hoy son **causa común** y **causa especial**: según Wikipedia, el término «causa común» lo acuñó Harry Alpert en 1947 ([Wikipedia: Common cause and special cause](https://en.wikipedia.org/wiki/Common_cause_and_special_cause_%28statistics%29)). **W. Edwards Deming**, el estadístico que más difundió la obra de Shewhart, los usó en su libro *Out of the Crisis* (publicado en 1982 con otro título y reeditado con este en 1986).

- La **causa común** (*common cause*) es la variación que el sistema produce siempre, por su propio diseño: el tránsito, el azar de los pedidos, el humor de la semana. Es el ruido. No tiene un culpable. Si se quiere reducir, hay que rediseñar el sistema, no perseguir a una semana.
- La **causa especial** (*special cause*) es algo concreto que apareció y que antes no estaba: una ruta nueva, un proveedor, un error de carga, un feriado. Es la señal. Tiene una causa que alguien puede encontrar y, si es mala, eliminar.

*Diagrama: **Causa común y causa especial en las devoluciones.** A la izquierda, las 52 semanas de 2025: los puntos suben y bajan entre 278 y 353 cajas alrededor de 308, siempre dentro de una banda azul de límites (253 a 364); es la variación de siempre. A la derecha, de abril a noviembre de 2026: hasta el 29 de junio las semanas oscilan alrededor de 308 y desde el 6 de julio, cuando cambian las rutas, el nivel sube a unas 346 cajas y se queda arriba; dos semanas salen de la banda y se marcan en rojo. La banda es la misma en los dos paneles.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html#06-diagrama-1))

Deming insistió en que el error se puede cometer en las dos direcciones. Tratar una causa común como si fuera especial es **reaccionar al ruido**: perseguir una semana mala, cambiar un proceso que estaba bien. Deming llamó *tampering* (manipular) a ajustar un proceso a partir de resultados que caen dentro de lo esperable, y mostró que eso, en lugar de mejorar, aumenta la variación ([Wikipedia: Tampering](https://en.wikipedia.org/wiki/Tampering_%28quality_control%29)). El error opuesto es **ignorar una señal**: decir «es el azar de siempre» cuando algo cambió de verdad. Los dos cuestan, y el gráfico de control es la herramienta para equivocarse lo menos posible en ambas direcciones.

## El gráfico de control: línea central y límites a tres desviaciones

Un **gráfico de control** (*control chart*) es un gráfico de líneas con tres ayudas dibujadas encima: una **línea central** (el promedio habitual del indicador) y dos **límites de control** (*control limits*), uno arriba y otro abajo, que marcan hasta dónde llega la variación normal. Mientras los puntos se muevan dentro de los límites, el sistema está en su variación de causa común. Un punto fuera es una señal de causa especial.

Los límites se ponen a **tres desviaciones** de la línea central. La **desviación** (*sigma*, σ) es una medida de la variación típica de una semana a otra: cuanto mayor, más ruido tiene el indicador. En las devoluciones de 2025, con la forma de calcularla que se explica en la sección 6, σ ≈ 18,4 cajas. Los límites quedan en 308 ± 3 × 18,4, es decir, **253** y **364** cajas.

*Diagrama: **El gráfico de control de las devoluciones de 2025.** Las 52 semanas, con una línea central en 308 cajas, zonas sombreadas a una, dos y tres desviaciones y dos límites punteados en 253 (promedio menos 3σ) y 364 (promedio más 3σ), con σ ≈ 18,4 cajas. Todos los puntos caen dentro de los límites: 2025 fue un año de variación de causa común, aunque la serie sube y baja todo el tiempo.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html#06-diagrama-2))

¿Por qué tres y no dos o uno? Shewhart no eligió el 3 por una fórmula mágica sino por un equilibrio práctico entre dos errores: si los límites están muy cerca de la línea central, suenan alarmas falsas que cuestan reuniones y ajustes inútiles; si están muy lejos, un cambio real pasa sin avisar. Una justificación habitual es que, en una distribución con forma de campana, el 99,7 % de los datos cae dentro de tres desviaciones; la regla funciona razonablemente aunque la forma no sea una campana perfecta, porque incluso para cualquier distribución con un solo pico (unimodal) la probabilidad de caer más allá de k desviaciones es a lo sumo 4 ÷ (9k²), según la desigualdad de Vysochanskii-Petunin ([Wikipedia: Control chart](https://en.wikipedia.org/wiki/Control_chart)); el manual de estadística del **NIST** (*National Institute of Standards and Technology*, Instituto Nacional de Estándares y Tecnología de EE. UU.; [e-Handbook](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc31.htm)) señala que, en la práctica, el múltiplo habitual es 3.

Con 3 desviaciones, un proceso estable saca **un punto fuera una vez cada 370 semanas** (el 0,27 %), poco más de una falsa alarma cada siete años en un indicador semanal. Con 2 desviaciones, una vez cada 22 semanas (el 4,6 %), unas 2,4 al año. Con 1, casi una semana de cada tres (el 31,7 %): un gráfico así parece una guirnalda de luces. En «[Definir indicadores](https://aaramirez.github.io/definicion-de-indicadores/09-metas-y-umbrales.html)» el semáforo usa 2 desviaciones, porque su amarillo es una advertencia («vigila») y su rojo guarda la reacción; el gráfico de control usa 3 porque su punto fuera ya pide buscar una causa.

> **Laboratorio interactivo: Gráfico de control**
>
> Cincuenta y dos semanas de devoluciones de un proceso estable, sin cambio alguno, con su línea central y sus límites. Primero elige el ancho: con 1 desviación mira cuántas semanas «se salen» sin que pase nada; con 2 y con 3 mira cómo bajan hasta casi cero. Después sube el ruido de la serie y observa que con los límites recalculados a partir de esos mismos datos el conteo no cambia. Por último congela los límites en la referencia (ruido de 1×) y sube el ruido: ahí sí salen muchos puntos, y esta vez es correcto, porque la variación cambió.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html#06-lab-1

**Con qué se hace.** En un tablero, el gráfico de control es la serie más tres líneas de referencia (la central y los dos límites), calculadas en la vista del almacén de datos o en una hoja de cálculo, y la herramienta de BI las dibuja como líneas de referencia. En una hoja, son tres columnas más: `PROMEDIO`, y el promedio más y menos tres desviaciones. En Python, con pandas, son cuatro líneas, como en la práctica del final del capítulo.

## Reglas de señal: un punto fuera, una racha de ocho del mismo lado, una tendencia sostenida

Un punto fuera de los límites es una señal clara pero tardía: un cambio chico, de una desviación, casi nunca saca un solo punto de la banda, y sin embargo es un cambio real. Para atraparlo, se agregan **reglas de señal** (*rules for special causes*) que miran patrones en varios puntos seguidos y que son raros cuando no hay cambio. Las más usadas vienen de dos fuentes: las **reglas de Western Electric**, publicadas por esa empresa en su *Statistical Quality Control Handbook* (1956) ([Wikipedia: Western Electric rules](https://en.wikipedia.org/wiki/Western_Electric_rules)), y las de **Lloyd S. Nelson**, publicadas en el *Journal of Quality Technology* en 1984 ([Wikipedia: Nelson rules](https://en.wikipedia.org/wiki/Nelson_rules)). Cuatro bastan para empezar:

1. **Un punto fuera de los límites de tres desviaciones.** Detecta saltos grandes y puntuales.
2. **Dos de tres puntos seguidos más allá de dos desviaciones, del mismo lado** (Western Electric). Detecta cambios medianos antes que la primera.
3. **Ocho puntos seguidos del mismo lado de la línea central** (Western Electric; Nelson usa nueve). Detecta cambios chicos y sostenidos: en un proceso estable, la probabilidad de que ocho puntos seguidos caigan del mismo lado es de 1 en 128.
4. **Seis puntos seguidos subiendo, o seis bajando** (Nelson). Detecta una deriva gradual, aunque en los indicadores de negocio, con tanto ruido, es la que menos suena.

*Diagrama: **Las cuatro reglas dibujadas.** Cuatro paneles con una línea central azul y límites de tres desviaciones punteados en rojo. En el primero, un punto cruza el límite superior. En el segundo, dos de tres puntos seguidos pasan las dos desviaciones, del mismo lado. En el tercero, ocho puntos seguidos quedan sobre la línea central. En el cuarto, seis puntos suben uno tras otro. El punto donde suena la alarma va en rojo.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html#06-diagrama-3))

Cada regla que se agrega detecta más cambios y también suma falsas alarmas. En una simulación del curso con un proceso estable (400.000 semanas), la regla 1 sonó 0,26 veces por cada 100 semanas; la 2, 0,21; la 3, 0,74; la 4, 0,29; y las cuatro juntas, unas 1,5. Dicho al revés, con las cuatro reglas el gráfico suena en falso más o menos una vez cada 70 semanas, y con solo la regla 1, una vez cada 370. Por eso las empresas eligen pocas reglas, las escriben y las acuerdan de antemano: una alarma que suena por una regla que nadie conoce es una alarma que se ignora.

> **Laboratorio interactivo: Detector de señales**
>
> El mismo indicador, de 104 semanas, con sus límites congelados en las 26 primeras. Activa o desactiva cada regla y elige el tamaño de un cambio real que ocurre en la semana 66, en desviaciones (de 0 a 3). Mira dos números: cuántas alarmas falsas suenan antes del cambio y cuántas semanas tarda en sonar tras el cambio. Con el cambio en 0, toda alarma es falsa: mira qué regla suma más. Con 1,5 desviaciones, compara qué regla avisa primero y cuál no avisa nunca.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html#06-lab-2

El laboratorio da cifras para guardar. Con un cambio de 1,5 desviaciones (con la σ = 16 del laboratorio, unas 24 cajas; con los 18,4 de las devoluciones reales serían unas 28), la regla de dos de tres avisa a las 5 semanas, la de ocho del mismo lado a las 9 y la del punto fuera a las 11; la de seis subiendo no avisa. Con un cambio de 3 desviaciones, el punto fuera suena a las 2 semanas. Y con un cambio de una sola desviación, el punto fuera no suena nunca y solo la racha de ocho lo atrapa, a las 9 semanas. Ninguna regla detecta todo: cada una cubre un tipo de cambio distinto.

## Calcular los límites sin que la propia señal los estire: fase de referencia y recálculo

Hay una trampa clásica: calcular los límites con todos los datos disponibles, incluidos los que contienen el cambio. Si hay un salto en medio, el promedio queda en un punto intermedio y la banda se ensancha para abarcar los dos niveles: justo lo que se quiere detectar se mete en la regla que debía detectarlo. La solución es una **fase de referencia** (*baseline period*): se escoge un tramo que se sabe estable, se calculan con él la línea central y los límites, y **se congelan**. Los puntos nuevos se comparan contra esa vara fija. La literatura de control estadístico de procesos la llama fase I (*Phase I*) y a la etapa de vigilancia, fase II.

En las devoluciones, Tomás toma las 52 semanas de 2025: línea central 308,2 cajas y límites de 252,8 y 363,5. Con esa vara congelada, el cambio de rutas se ve así: la semana del 6 de julio de 2026 dio 363 cajas, a una caja del límite; la del 13 de julio dio 367 y fue la primera señal; después vino otra el 27 de julio (373). Y desde el 6 de julio **todas** las semanas quedan por encima de la línea central: la regla de ocho seguidos suena el 24 de agosto, a las 8 semanas. El cambio estaba en los datos desde la segunda semana de julio.

*Diagrama: **Límites congelados y límites recalculados.** Arriba, las devoluciones de 99 semanas con los límites de 2025 congelados (253 a 364): tras el 6 de julio de 2026 el nivel se queda arriba de la línea central y dos semanas pasan el límite superior, en rojo. Abajo, las mismas semanas con límites recalculados cada semana con las últimas 26: la línea central y la banda suben con los datos y, a fines de noviembre, la central es 338 y los límites 301 y 375. El nivel nuevo parece normal y la señal desaparece.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html#06-diagrama-4))

El recalculo permanente es la versión silenciosa de la misma trampa: si cada semana se recalculan los límites con las últimas 26, el gráfico «aprende» el nuevo nivel y deja de avisar. A fines de noviembre la banda móvil ya vale 301 a 375 cajas con centro en 338, y un nivel de 346 parece perfectamente normal. Sirve para otras cosas, pero no para vigilar un cambio.

La regla es entonces: **se recalcula solo cuando hay una causa especial identificada y el cambio es permanente**, nunca porque un gráfico «se ve raro». Se espera además a tener unos 20 puntos del nivel nuevo (en la práctica habitual, entre 20 y 25), y se anota la fecha, la razón y los límites viejos y nuevos, igual que una versión de la ficha del indicador. Para las devoluciones, las 21 semanas desde el 6 de julio dan una línea central de 346,4 y límites de 315,4 y 377,4. Tomás las deja **provisionales**: la regla de pisos de la logística rige desde el 30 de noviembre de 2026 y puede bajar las devoluciones otra vez; revisará la referencia cuando haya semanas de enero.

> **Laboratorio interactivo: ¿Se movió el proceso?**
>
> Las devoluciones de Alimentos Ejemplo, con los límites congelados de 2025, y un salto que insertas tú: el tamaño (en cajas por semana) y la semana en que ocurre. Primero pulsa el botón del caso real (+40 cajas desde el 6 de julio de 2026) y mira cuántas semanas tarda el gráfico en avisar y cuántas cajas de más ya se devolvieron entretanto. Después prueba un salto de +20, que está a una desviación del promedio: con un solo punto fuera no avisa nunca; activa la racha de ocho y mira cuánto tarda. Prueba +60 y +80 y mira cómo se acorta la espera.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html#06-lab-3

El laboratorio muestra un hecho incómodo: avisar es lento. Con el salto real de +40, el gráfico avisa a la segunda semana, y para entonces se devolvieron unas 80 cajas de más. Con un salto de +20 (un salto que el ojo ni nota), solo la regla de los ocho seguidos avisa, a las 15 semanas, con unas 300 cajas de más. No existe un gráfico que avise de todo a tiempo y sin falsas alarmas: se elige qué tamaño de cambio importa y se aceptan sus costos.

## Gráfico de valores individuales y de rangos móviles para indicadores de negocio

Los gráficos de Shewhart clásicos agrupan varias mediciones por periodo (por ejemplo, cinco piezas por hora). Los indicadores de negocio suelen tener **un solo valor por periodo**: las devoluciones de la semana, las ventas del mes. Para ellos se usa el **gráfico de valores individuales y rangos móviles** (*individuals and moving range chart*, XmR o I-MR). Su gracia es cómo estima la desviación sin que la contaminen los cambios.

El **rango móvil** (*moving range*) es la diferencia, sin signo, entre el valor de una semana y el de la anterior. Su promedio mide cuánto cambia el indicador de una semana a otra, y es poco sensible a un cambio de nivel, porque un salto afecta a un solo rango y no a todos. La desviación se estima con ese promedio dividido entre 1,128 (una constante que sale de la matemática del rango de dos valores; el [NIST](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc322.htm) la explica), y los límites quedan en:

**límites = promedio ± 3 × (rango móvil promedio ÷ 1,128) = promedio ± 2,66 × rango móvil promedio**

En las devoluciones de 2025, el rango móvil promedio es 20,8 cajas; 20,8 ÷ 1,128 = 18,4 de desviación, y los límites son 308,2 ± 2,66 × 20,8, o sea 252,8 y 363,5. El gráfico de abajo acompaña a los valores y dibuja los propios rangos móviles, con un límite superior en 3,267 veces su promedio (68,0 cajas): sirve para vigilar si la variación misma cambió.

*Diagrama: **Valores individuales y rangos móviles, 2025.** Arriba, las 52 semanas con línea central 308 y límites 253 y 364, calculados como el promedio más o menos 2,66 veces el rango móvil promedio de 20,8. Abajo, los 51 rangos móviles con su promedio (20,8) y su límite superior (68). Un solo rango pasa el límite: el del 21 de julio, con un salto de 75 cajas, aunque el valor de esa semana (353) quedó dentro de los límites de arriba.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html#06-diagrama-5))

¿Por qué no usar la desviación estándar de toda la serie, que es lo que calcula cualquier hoja de cálculo? Porque cuando hay un cambio, la desviación común lo incluye y se infla. Con las mismas devoluciones, el límite superior sale así según cómo se calcule:

| Cómo se calcula | Línea central | Límite inferior | Límite superior |
|---|---|---|---|
| 52 semanas de 2025, rangos móviles (el de este capítulo) | 308,2 | 252,8 | 363,5 |
| 78 semanas hasta el 29 de junio de 2026, rangos móviles | 308,2 | 257,4 | 359,0 |
| Las mismas 78 semanas, desviación estándar común (la que usaría una hoja de cálculo con `DESVEST`) | 308,2 | 260,3 | 356,2 |
| 21 semanas desde el 6 de julio, rangos móviles (provisional) | 346,4 | 315,4 | 377,4 |

Todas son razonables, y la diferencia importa en un caso: la primera semana del cambio, con 363 cajas, queda dentro del límite de 363,5 y por encima de los de 359,0 o 356,2. Con los límites de 2025, la señal llega una semana después, y con los de las 78 semanas previas, en la primera. Lo importante es elegir una vez, escribirlo y no cambiarlo según convenga.

Un par de precauciones para los indicadores de negocio, que no siempre son ruido puro. Si la serie tiene **estacionalidad o tendencia** (las ventas semanales), el gráfico de valores individuales en bruto sale con límites enormes o con señales permanentes: se grafica la serie desestacionalizada o el residuo de la descomposición del capítulo [5](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html). Y si cada valor se parece mucho al anterior (**autocorrelación**), los límites resultan demasiado estrechos y suenan alarmas de más. El fondo matemático está en «[Series de tiempo](https://aaramirez.github.io/mate-series-de-tiempo/temario.html)». Para indicadores que son proporciones o conteos (la proporción de pedidos con reclamo), existen gráficos de control propios: los gráficos p, c y u.

### Práctica (en la terminal): Dibuja el gráfico de control de las devoluciones semanales

Vas a calcular la línea central y los límites con las semanas de 2025, marcar las semanas que son señal y contar las que solo habrían provocado una reunión. Necesitas Python 3.11 o más nuevo y un entorno virtual (el paso a paso está en «[Programación en Python](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)»). Si ya tienes el del capítulo [5](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html), actívalo y salta la instalación. Si no, crea una carpeta y un entorno virtual:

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

1. Guarda este script como `control.py`:

```
import pandas as pd
import matplotlib.pyplot as plt

URL = "https://aaramirez.github.io/tableros-de-indicadores/datos/devoluciones-semanales.csv"
dev = pd.read_csv(URL, parse_dates=["semana"]).set_index("semana")["cajas_devueltas"]

# Fase de referencia: las 52 semanas de 2025
ref = dev[:"2025-12-29"]
centro = ref.mean()
rango_movil = ref.diff().abs().mean()
limite_sup = centro + 2.66 * rango_movil
limite_inf = centro - 2.66 * rango_movil
print(f"Linea central {centro:.1f}; limites {limite_inf:.1f} a {limite_sup:.1f}")

fuera = dev[(dev > limite_sup) | (dev < limite_inf)]
print("Semanas fuera de los limites:")
print(fuera.to_string())

# Las subidas que habrian provocado una reunion: mas de 40 cajas contra la semana anterior
saltos = dev.diff()
reunion = saltos[(saltos.abs() > 40) & (dev.index < "2026-07-06")]
print("Saltos de mas de 40 cajas antes de julio de 2026 (dentro de los limites):")
print(reunion.to_string())

fig, ax = plt.subplots(figsize=(10, 4))
ax.plot(dev.index, dev.values, marker="o", markersize=3, color="gray", linewidth=1)
ax.axhline(centro, color="blue")
ax.axhline(limite_sup, color="red", linestyle="--")
ax.axhline(limite_inf, color="red", linestyle="--")
ax.scatter(fuera.index, fuera.values, color="red", zorder=3)
ax.axvline(pd.Timestamp("2026-07-06"), color="black", linestyle=":")
ax.set_title("Cajas devueltas por semana y limites de control de 2025")
ax.set_ylabel("Cajas")
fig.tight_layout()
fig.savefig("grafico-de-control.png", dpi=120)
```

2. Ejecútalo y abre `grafico-de-control.png`:

```
# Windows, macOS y Linux
python control.py
```

3. Cambia la referencia a las 78 semanas anteriores a julio (`dev[:"2026-06-29"]`) y vuelve a ejecutar: mira cuántas semanas quedan fuera y cuál es el nuevo límite superior.

**Qué observar:** (1) la línea central es 308,2 y los límites, 252,8 y 363,5; (2) solo dos semanas son señal, la del 13 de julio de 2026 (367 cajas) y la del 27 de julio (373), las dos después del cambio de rutas; en todo 2025 y hasta junio de 2026 ninguna pasa el límite; (3) en esas 78 semanas hubo diez saltos de más de 40 cajas contra la semana previa (entre ellos +57 el 17 de febrero de 2025 y +75 el 21 de julio de 2025, y −51 el 18 de mayo de 2026): cada uno habría provocado una reunión y ninguno era una señal; (4) en el gráfico se ve que, desde el 6 de julio, las semanas se quedan todas por encima de la línea central, aunque la mayoría no pasa el límite: una señal que el punto fuera no atrapa, pero la racha de ocho sí. Con la referencia de 78 semanas el límite superior baja a 359,0 y la del 6 de julio (363) también queda fuera.

## No reaccionar al ruido: el costo de explicar cada subida y cada bajada

Volvamos al lunes de Federico. En 78 semanas, su equipo habría abierto **diez reuniones** por saltos de más de 40 cajas, y en ninguna había una causa especial que encontrar. Cada reunión consume horas de gente cara, y además tiene un efecto peor: cuando un equipo busca una causa donde no la hay, la inventa (un camión, un cliente, un turno), cambia algo en el proceso por una semana que era normal y mete variación nueva. Es el *tampering* de Deming. Y mientras tanto, el cambio de verdad, el de julio, que sí tenía una causa (las rutas nuevas, los pallets de seis pisos y las cajas aplastadas), pasó casi cinco meses sin llamar la atención: la semana de 367 cajas se vio como una más.

Los dos errores tienen el mismo origen: mirar cada dato contra el anterior, sin una vara de lo habitual. El gráfico de control permite lo contrario: **no explicar el ruido y no perder la señal**.

*Diagrama: **Qué hacer con un número que se movió.** Diagrama de decisión. El número del tablero se movió; ¿hay señal en el gráfico de control (un punto fuera, una racha de ocho, una deriva de seis)? Si no, es causa común: se anota y se sigue, sin reunión y sin explicación. Si sí, es causa especial: se busca qué cambió, se actúa sobre la causa y, si el cambio es permanente, se recalculan los límites. A la derecha, el costo de no usarlo: diez reuniones por saltos de más de 40 cajas en 78 semanas, ninguna con una señal. Abajo, tres preguntas antes de convocar.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html#06-diagrama-6))

El costo de un cambio sin atender también se puede medir. Con el cambio real, devoluciones de 346 cajas frente a 308 es un exceso de unas 38 cajas por semana, y 21 semanas dan unas 800 cajas de más. No es el fin del mundo en dólares, pero cada caja devuelta es una entrega fallida a un cliente de Alimentos Ejemplo.

La regla práctica para el tablero operativo de Federico es corta. El lunes se mira el gráfico de control, no la flecha contra la semana pasada. Si hay una señal, se convoca a quien puede cambiar la causa (logística, calidad, el cliente) y se pregunta por qué cambió. Si no la hay, la reunión es de diez minutos y el comentario del tablero dice «sin cambio». Esto vale también para el **comentario del mes** que redactan los analistas y, cada vez más, una inteligencia artificial (IA, *artificial intelligence*): una frase como «las devoluciones subieron 6 % esta semana» sin señal detrás es ruido con apariencia de noticia. El capítulo [16](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html) vuelve sobre cómo pedirle y verificar ese comentario.

> **En la práctica.** Tomás le muestra a Federico el gráfico de control de las devoluciones con los límites de 2025. Cuenta lo que ve: sin señales en 78 semanas, diez lunes de explicaciones inútiles, y una señal el 13 de julio que nadie atendió. Acuerdan tres cosas: el tablero operativo muestra el gráfico de control de las devoluciones con la línea central y los límites, y marca las señales con un punto rojo y con texto; el lunes solo se abre una investigación si hay una señal; y las reglas (el punto fuera y los ocho seguidos, nada más) quedan escritas en la ficha del indicador, que se completa en enero de 2027 con Camila Rojas (capítulo [13](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html)). Con qué se hace: la serie y los límites los calcula una vista del almacén de datos; la herramienta de BI solo dibuja las tres líneas y los puntos marcados. Y la pregunta que sigue ya no es si cambió, sino cómo: de golpe o de a poco, que se resuelve en el capítulo [7](https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html).

La idea clave: **Antes de explicar un cambio hay que preguntar si es un cambio: la mayoría de las variaciones de un tablero son ruido.**

### Pruébate

- **¿Qué diferencia hay entre una causa común y una causa especial?**
  Respuesta: La común es la variación que el sistema produce siempre, el ruido, y no tiene un culpable; la especial es algo concreto que apareció y antes no estaba (una ruta nueva, un error de carga), la señal. A la primera se responde rediseñando el sistema; a la segunda, buscando la causa.
- **¿Por qué los límites de control están a tres desviaciones y no a una?**
  Respuesta: Porque con una desviación casi una de cada tres semanas saldría de los límites sin que pase nada, y las alarmas falsas enseñan a ignorar el gráfico. Con tres, un proceso estable da una falsa alarma cada 370 semanas, y es una señal que vale la pena investigar.
- **Si ocho puntos seguidos están por encima de la línea central y ninguno pasa el límite, ¿hay señal?**
  Respuesta: Sí: es la regla de Western Electric de ocho del mismo lado. En un proceso estable, que ocho puntos seguidos caigan del mismo lado ocurre una vez de cada 128; es probable que el nivel haya cambiado.
- **¿Por qué no se calculan los límites con todos los datos, incluidos los del cambio?**
  Respuesta: Porque el cambio estira la desviación y mueve la línea central, y la banda se ensancha justo donde debería avisar. Se calculan con una fase de referencia estable y se congelan.
- **¿Cuándo se recalculan los límites?**
  Respuesta: Solo cuando hay una causa especial identificada, el cambio es permanente y se tienen unas 20 semanas del nivel nuevo; y se anota la fecha y la razón. Nunca porque el gráfico se vea raro ni de forma automática cada semana.
- **Las devoluciones subieron 75 cajas contra la semana anterior (de 278 a 353). ¿Es una señal?**
  Respuesta: No por el valor: 353 está dentro de los límites (253 a 364). El salto de la semana sí pasó el límite del rango móvil, pero venía de la semana más baja del año: una señal aislada del rango móvil se anota y se vigila, y no se convierte en una reunión.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **longitud media de racha** (*ARL*, *Average Run Length*) y cómo mide cuánto tarda una regla en avisar y cuánto en dar una falsa alarma?
   Pista: busca «average run length control chart».
2. ¿Qué son los gráficos **CUSUM** y **EWMA** y por qué detectan cambios pequeños mejor que el de Shewhart?
   Pista: busca «CUSUM EWMA control chart small shifts».
3. Las 370 semanas entre falsas alarmas del texto suponen una distribución normal. ¿Qué cota da la **desigualdad de Chebyshev** para 3 desviaciones, que vale para cualquier distribución, y por qué es mucho más holgada?
   Pista: busca «Chebyshev inequality 3 sigma».
4. ¿Qué es el **experimento del embudo de Deming** y qué muestra sobre ajustar un proceso después de cada resultado?
   Pista: busca «Deming funnel experiment rules».
5. ¿Cómo se calculan los límites de un gráfico de control **p** (proporción de pedidos con reclamo) y por qué cambian cuando cambia el tamaño de la muestra de cada semana?
   Pista: busca «p chart control limits variable sample size».

### Para saber más

- [Wikipedia: Control chart (inglés)](https://en.wikipedia.org/wiki/Control_chart) · lectura
- [Wikipedia: Western Electric rules (inglés)](https://en.wikipedia.org/wiki/Western_Electric_rules) · lectura
- [Wikipedia: Nelson rules (inglés)](https://en.wikipedia.org/wiki/Nelson_rules) · lectura
- [NIST e-Handbook of Statistical Methods: gráficos de control de valores individuales (inglés)](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc322.htm) · referencia
- [Wikipedia: Tampering (inglés)](https://en.wikipedia.org/wiki/Tampering_%28quality_control%29) · lectura
- [Definir indicadores: metas y umbrales](https://aaramirez.github.io/definicion-de-indicadores/09-metas-y-umbrales.html) · curso
- [Series de tiempo: temario](https://aaramirez.github.io/mate-series-de-tiempo/temario.html) · curso
