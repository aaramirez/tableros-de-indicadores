---
titulo: "La IA para generar y explicar tableros, y la práctica guía de Alimentos Ejemplo"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 16 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La IA para generar y explicar tableros, y la práctica guía de Alimentos Ejemplo

*En febrero de 2027, a pocas semanas del primer comité de indicadores (martes 9 de marzo), Camila Rojas le pide a Tomás Quintero dos pantallas: un tablero comercial para Marcela Bustos y Valeria Saavedra, y uno de operaciones para Federico Lagos. Tomás tiene poco tiempo y le pide el borrador a un asistente de IA. Este capítulo enseña qué hace bien y qué hace mal ese asistente, cómo se le pide, cómo se verifica lo que entrega y cómo se usan las preguntas en lenguaje natural sobre un tablero. Después arma, con pandas y matplotlib, los dos tableros del curso y los pasa por una lista de revisión de diez puntos. Harás dos laboratorios y dos prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html.

Es la primera semana de febrero de 2027. **Camila Rojas**, gerente de control de gestión de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), prepara el primer **comité de indicadores**, el martes 9 de marzo, donde se aprobará el catálogo de 40 indicadores de empresa (capítulo [9 de «Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/09-metas-y-umbrales.html)). Le escribe a **Tomás Quintero**, el analista de inteligencia de negocios: «El comité va a ver dos pantallas. La comercial, para Marcela y Valeria, y la de operaciones, para Federico. Cada una tiene que decir qué decisión sostiene». Tomás tiene unas cinco semanas (de esta primera semana de febrero al 9 de marzo) y mucho más que hacer. Decide pedirle el primer borrador a un asistente de inteligencia artificial (**IA**, *artificial intelligence*), y decide también cuidarse de él.

Todos los datos de este curso son **sintéticos**: la empresa, las personas y las cifras de Alimentos Ejemplo son inventadas para enseñar. *Este capítulo tiene código en dos prácticas; si no programas, lee el texto, haz los laboratorios y salta a la lista de revisión.*

## Lo que la IA hace bien: proponer el tablero, escribir el código, explicar un gráfico y redactar el comentario del mes

Imagina a un practicante que escribe muy rápido, conoce muchas herramientas y nunca dice «no sé». Le pides un borrador y lo tienes en un minuto. Pero, como a un practicante, le revisas el trabajo antes de firmarlo, porque cuando se equivoca lo hace con el mismo aplomo con que acierta.

> **Imagínalo así.** Un **asistente de IA** (*AI assistant*) es ese practicante: te adelanta el trabajo que es rápido de hacer y lento de escribir, y te deja el trabajo que exige criterio. La firma sigue siendo tuya.

Un asistente de IA es un programa construido sobre un **modelo de lenguaje** (*large language model*, LLM): un sistema entrenado con enormes cantidades de texto que escribe, palabra tras palabra, la respuesta que le parece más probable. Lo que le escribes se llama **pedido** (*prompt*). Esa forma de funcionar explica tanto lo que hace bien como lo que hace mal. Hace bien cuatro cosas, y las cuatro le sirven a Tomás:

- **Proponer el tablero.** Con la pregunta de negocio («¿llegamos a la meta del año?») propone qué tarjetas, qué gráficos y en qué orden, como un primer boceto que Tomás ajusta con lo que ya sabe de diseño (capítulos [10](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html) a [12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html)).
- **Escribir el código.** Un gráfico de control en pandas, una tarjeta en SVG, un filtro en JavaScript (capítulo [15](https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html)): lo que a un analista le toma una hora, el asistente lo escribe en segundos. Es la tarea en que más ayuda, porque el código se puede ejecutar y comprobar.
- **Explicar un gráfico.** Pegas el **gráfico de control** (*control chart*, un gráfico de una serie con su línea central y sus límites, capítulo [6](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html)) y le pides: «explícaselo a Federico en tres líneas, sin estadística». La explicación en palabras sencillas, con la analogía del pulso del paciente, es un buen punto de partida.
- **Redactar el comentario del mes.** Con las cifras ya verificadas, el asistente escribe el párrafo que acompaña a la pantalla: «Noviembre cerró en US$8,30 M, 97,6 % de la meta de US$8,5 M y 4,5 % más que noviembre de 2025. Con enero a noviembre en US$89,05 M, el año se proyecta cerca de US$99,7 M, 98,7 % de la meta de US$101,0 M». Ahorra la hoja en blanco; Tomás cambia lo que no suena a él.

**Con qué se hace.** Con un asistente de chat de uso general (Claude, ChatGPT, Gemini u otros), con un asistente que va dentro de una herramienta de BI (Power BI, Tableau, Looker y Metabase tienen el suyo, como se ve más adelante) o con un asistente de código en el editor. El de chat puede, además, ejecutar el código que escribe en un entorno propio, si el producto lo permite; es una diferencia que importa, como se verá en la sección siguiente.

El tablero de noviembre que Tomás armó con Claude en el capítulo [6 de «Artefactos interactivos en Claude»](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html) es el ejemplo de lo que se puede lograr en una tarde: aquí no se repite, se usa. Cómo pedirle cambios a una página sin saber de código está en el capítulo [16 de «Anatomía de una página web»](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html), y cómo se usa un asistente para analizar datos en el capítulo [15 de «Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html).

## Lo que la IA hace mal: inventar datos, calcular a ojo y elegir un gráfico bonito pero engañoso

Las mismas razones que explican lo que hace bien explican lo que hace mal. Como escribe lo que le parece probable, a veces escribe algo que suena bien y no es cierto. Los fallos se repiten tanto que conviene conocerlos de memoria:

| Fallo | Cómo se ve en un tablero | Cómo se detecta |
|---|---|---|
| **Inventar datos** (*hallucination*, alucinación: una respuesta plausible que no sale de ningún dato) | Una tarjeta que dice «+5,2 % contra octubre» cuando la tabla que le diste solo tiene noviembre | Preguntar de qué columna sale cada cifra |
| **Calcular a ojo** | Un acumulado que no coincide con la suma de las filas, con aspecto de cuenta exacta | Recalcular a mano dos cifras |
| **Elegir el gráfico que engaña** | Un velocímetro, una torta 3D, barras con el eje desde 4,5 M (capítulo [12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html)) | La lista de revisión |
| **Decidir en silencio** | Repartir la meta por días corridos en vez de por calendario (capítulo [4](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html)) o usar ventas brutas donde se pidieron netas | Pedirle que escriba sus supuestos |
| **Proyectar sin banda** | Una sola línea hasta US$99,7 M, que parece un hecho (capítulo [9](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html)) | Preguntar «¿con qué margen de error?» |
| **Una cuenta correcta con una comparación equivocada** | El 64,7 % de «Artefactos»: 5,5 dividido entre 8,5 es exacto, pero compara 20 días contra 30 | Preguntar «¿contra qué se compara?» |

*Diagrama: **Lo que un asistente de IA hace bien y lo que hace mal.** Dos columnas con cuatro filas cada una. A la izquierda, hace bien: proponer el tablero a partir de la pregunta, escribir el código en pandas, HTML o SVG, explicar un gráfico en palabras simples y redactar el comentario del mes. A la derecha, hace mal: inventar una cifra que no está en la tabla, calcular a ojo sin ejecutar código, elegir el gráfico que engaña (velocímetro, eje truncado) y decidir en silencio lo que no se le dijo (días corridos, ventas brutas). Abajo, la regla: se le encarga lo rápido y se verifica lo que lleva cifras.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html#16-diagrama-3))

Una consecuencia práctica de lo anterior: un asistente que **solo escribe texto** no calcula: estima un resultado que se parece a una suma, y a veces acierta; uno que **ejecuta código** (por ejemplo, Python en un entorno propio) sí la calcula, y puede mostrarte el código para que lo compruebes. Por eso conviene preferir el segundo, y pedirle siempre que muestre lo que ejecutó.

Un asunto aparte, y serio: **los datos reales de la empresa no se pegan en un asistente externo sin permiso**. Todo el curso trabaja con datos sintéticos, que se pueden usar con cualquiera; la política de datos de la empresa es la que manda con los reales (capítulo [9 de «Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html) y la sección de riesgos del capítulo [15 de «Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html)).

## Cómo se pide: la pregunta de negocio, la tabla, la definición de cada indicador y las reglas de diseño

Un buen pedido a un asistente se parece a un buen encargo a un practicante: dice **para qué** es, **con qué** se hace, **qué significa** cada cosa y **cómo** debe quedar. Son cuatro ingredientes, más dos frases finales:

1. **La pregunta de negocio**, con quien decide: «¿llegamos a la meta de ventas del año? Decide Valeria Saavedra, cada semana». Sin ella, el asistente elige el gráfico que le parece más vistoso.
2. **La tabla**, en un archivo **CSV** (*Comma-Separated Values*, valores separados por comas), con sus columnas, su unidad y su fecha de corte. Si no se la das, inventa una.
3. **La definición de cada indicador**, como en la ficha de «Definir indicadores»: «avance = acumulado ÷ meta acumulada». Sin ella, calcula la que más se ve en internet.
4. **Las reglas de diseño**: el estado (el **semáforo**, *RAG status*: rojo, ámbar o verde) con texto además de color, barras desde cero, proyección con banda, pie con la fecha de corte. Son las de los capítulos [10](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html) a [12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html).
5. Y dos frases que casi todos olvidan: **«dime tus supuestos»** y **«muéstrame el código»**.

*Diagrama: **Anatomía de un buen pedido.** Cuatro recuadros con el ejemplo del tablero comercial de Alimentos Ejemplo. La pregunta: ¿llegamos a la meta del año?, decide Valeria Saavedra. La tabla: `ventas-mensuales.csv` con mes, ventas_usd y meta_usd, corte al 30-11-2026. Las definiciones: avance igual a lo acumulado entre la meta acumulada, y el pronóstico de diciembre desde el de 2025. Las reglas de diseño: estado con texto, barras desde cero, banda en la proyección y «Datos al». Debajo, las dos frases finales: «dime tus supuestos» y «muéstrame el código». Pie: lo que no pides, lo decide el asistente.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html#16-diagrama-2))

Así queda el pedido completo que escribe Tomás para el tablero comercial:

### Prompt para la IA: Pedido de Tomás: el tablero comercial

```
Eres analista de BI. Pregunta de negocio: ¿llegamos a la meta de ventas del año? Decide Valeria Saavedra, directora financiera, cada semana. Tabla adjunta: ventas-mensuales.csv (mes, ventas_usd, meta_usd, dias_habiles; datos sintéticos de diciembre de 2022 a noviembre de 2026; la meta existe solo en 2026). Definiciones: avance = ventas acumuladas de enero a noviembre ÷ meta acumulada de esos meses; pronóstico de diciembre = ventas de diciembre de 2025 × (ventas de enero a noviembre de 2026 ÷ ventas de enero a noviembre de 2025); meta del año = 101,0 millones (diciembre: 10,0). Reglas de diseño: cada cifra con su comparación; el estado siempre con texto (En ritmo, Atrasado, En riesgo) además del color; barras con el eje desde cero; gris para el contexto y un color para lo que importa; la proyección con banda y su supuesto escrito; pie con «Datos al 30-11-2026». Antes de dibujar, dime cuántas filas leíste y cuánto suman las ventas de 2026, y enumera tus supuestos. Muéstrame el código.
```

Dos hábitos más. **Un cambio por pedido:** si le pides cinco cosas a la vez y algo se rompe, no sabes cuál lo causó. Es la regla de «Artefactos» y de «Anatomía de una página web», y se sigue aquí. **Datos sintéticos o agregados:** si necesitas probar con cifras reales, pega totales por mes, no filas de clientes, y solo con permiso.

> **Laboratorio interactivo: Pide y revisa**
>
> Elige uno de tres pedidos al asistente (vago, con la tabla y las definiciones, o con reglas de diseño) y mira el tablero que genera. Marca los errores que encuentres entre seis posibles y pulsa «Comprobar»: te dice cuáles acertaste, cuáles se te pasaron y cuáles fueron falsas alarmas. Prueba los tres pedidos y mira cuántos errores quedan aun con el mejor: ¿cuál es el que ningún pedido quita solo?
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html#16-lab-1

## Verificar antes de publicar: recalcular dos cifras a mano, revisar ejes y el intervalo

Un tablero hecho con ayuda de IA no se publica sin verificar, y la verificación cabe en diez minutos. Es la misma costumbre del capítulo 6 de «Artefactos», ampliada con lo que este curso enseñó. Seis pasos:

1. **Contar las filas leídas.** El asistente debe decir cuántas leyó. Con los datos de noviembre al día 18, 54 filas (18 días por 3 regiones); en el mes, 90.
2. **Recalcular la meta prorrateada.** 8,5 M × 18 ÷ 30 = **US$5,10 M**.
3. **Recalcular el avance.** US$4,93 M ÷ US$5,10 M = **96,6 %**. Con dos cifras iguales a las tuyas, las demás (que usan los mismos ingredientes) merecen más confianza.
4. **Revisar ejes y colores.** ¿Las barras parten de cero? ¿El estado dice «Atrasado» con palabras?
5. **Revisar el intervalo y los supuestos.** ¿La proyección trae una banda? ¿Dice en una línea qué supone?
6. **Comprobar la fecha de corte y la definición.** ¿El pie dice «Datos al…»? ¿Cada indicador usa la fórmula de su ficha?

*Diagrama: **El flujo con IA y verificación humana.** Tres pasos de arriba hacia abajo: 1, una persona escribe el pedido (pregunta, tabla, definiciones y reglas); 2, el asistente de IA entrega un borrador (código, gráfico y explicación); 3, la persona verifica (recalcula dos cifras, revisa ejes e intervalo, comprueba fecha de corte y definición, prueba un caso límite). Si todo coincide, se publica con dueño y fecha de corte; si algo no coincide, una flecha vuelve al paso 1 con el error exacto. La firma es de una persona, no del asistente.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html#16-diagrama-1))

*Diagrama: **Verificar un tablero antes de publicarlo, con las cifras del día 18.** Seis pasos en una columna, cada uno con su cuenta: filas leídas (54 hasta el día 18, 90 en el mes), meta prorrateada (8,5 M por 18 entre 30, 5,10 M), avance (4,93 M entre 5,10 M, 96,6 %), ejes y colores (barras desde cero y el estado en texto), intervalo y supuestos (banda a la vista y supuesto escrito) y fecha y definición («Datos al…» y la ficha del indicador). Los tres primeros son cifras; los tres últimos, diseño. Abajo: si una cifra no coincide, no se publica hasta saber por qué.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html#16-diagrama-4))

Y un séptimo paso que casi nadie hace: **probar un caso límite**. ¿Qué muestra el tablero el día 30, cuando no quedan días para calcular el ritmo necesario? ¿Y si la tabla llega vacía? Un tablero que dice «Mes cerrado» y «Aún no hay ventas» pasa; uno que muestra «NaN» o «Infinity» no.

### Práctica (en la terminal): Pide un tablero a un asistente de IA y verifica sus cifras con pandas

Vas a calcular primero la respuesta de referencia con pandas (en tu computador, con un entorno virtual) y después a pedirle al asistente de IA que uses el mismo cálculo. Los datos son sintéticos y públicos, así que puedes pegarlos en cualquier asistente; con datos reales de tu empresa no lo hagas sin permiso. Necesitas Python 3 (el entorno virtual se explica en «[Programación en Python](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)»).

1. Crea una carpeta de trabajo, abre una terminal en ella y prepara el entorno virtual (*virtual environment*, una carpeta con su propia copia de las bibliotecas). `Activate.ps1` es un script de PowerShell, la terminal habitual de Windows; en el símbolo del sistema clásico (`cmd`) se usa `.venv\Scripts\activate.bat`:

```
# Windows
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install pandas matplotlib

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
pip install pandas matplotlib
```

2. Guarda este script como `referencia.py`:

```
import pandas as pd

URL = "https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-noviembre-2026.csv"
META, DIAS_MES, DIA = 8_500_000, 30, 18

ventas = pd.read_csv(URL, parse_dates=["fecha"])
print("Filas leídas:", len(ventas), "| suma de todo el archivo:", ventas.ventas_usd.sum())

hasta = ventas[ventas.fecha.dt.day <= DIA]
llevado = hasta.ventas_usd.sum()
prorrateada = META * DIA / DIAS_MES
print("Filas hasta el día", DIA, ":", len(hasta))
print("Acumulado:", llevado)
print("Meta prorrateada:", prorrateada)
print("Avance:", round(llevado / prorrateada * 100, 1), "%")
print("Ritmo de ejecución por día:", round(llevado / DIA))
print("Ritmo necesario por día:", round((META - llevado) / (DIAS_MES - DIA)))
print("Proyección al cierre:", round(llevado / DIA * DIAS_MES))
print("Ventas del Norte hasta el día", DIA, ":", hasta[hasta.region == "Norte"].ventas_usd.sum())
```

3. Ejecútalo (en el entorno activado):

```
python referencia.py
```

Deberías ver:

```
Filas leídas: 90 | suma de todo el archivo: 8300000
Filas hasta el día 18 : 54
Acumulado: 4926720
Meta prorrateada: 5100000.0
Avance: 96.6 %
Ritmo de ejecución por día: 273707
Ritmo necesario por día: 297773
Proyección al cierre: 8211200
Ventas del Norte hasta el día 18 : 1970688
```

4. Este paso es **opcional**: la verificación con pandas de los pasos anteriores se hace igual sin él. Si lo haces, usa la cuenta del asistente de IA que ya tengas, solo con los datos sintéticos del curso y nunca con datos de tu empresa. Abre el asistente. Descarga [ventas-noviembre-2026.csv](https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-noviembre-2026.csv), adjúntalo (si tu asistente no acepta archivos, pega las primeras 55 líneas: el encabezado y las 54 filas hasta el día 18) y pide: «Con este CSV, arma un tablero de ventas de noviembre al día 18 con avance contra la meta prorrateada, ritmo necesario y proyección al cierre. La meta del mes es US$8,5 millones y el mes tiene 30 días. Dime cuántas filas leíste, enumera tus supuestos y muéstrame el código».
5. Compara lo que dijo con la salida de tu script.

**Qué observar:** (1) qué cifras coinciden con tu referencia (acumulado 4.926.720; meta prorrateada 5.100.000; avance 96,6 %; ritmo necesario 297.773; proyección 8.211.200) y cuáles difieren, y por qué; (2) qué supuestos no dijo el asistente por su cuenta (por ejemplo, si usó 30 días corridos o los 21 hábiles de noviembre); (3) si el gráfico trajo intervalo o solo una línea; (4) si dijo cuántas filas leyó (54). Si algo no coincide, pídele que muestre el código que ejecutó y compáralo línea por línea. Las respuestas de un asistente cambian de una vez a otra: no esperes el mismo texto dos veces.

## Preguntas en lenguaje natural sobre un tablero y resúmenes automáticos, con sus riesgos

La otra cara de la IA en un tablero no la usa quien lo arma sino quien lo mira. En lugar de filtrar con tres clics, el lector escribe: «¿cuánto vendió el Sur en noviembre contra su meta?». Es una **consulta en lenguaje natural** (*natural language query*): el asistente traduce la frase a una consulta sobre los datos, la ejecuta y devuelve una cifra o un gráfico con una explicación. Si la pregunta ya está resuelta por la **capa semántica** (*semantic layer*: la definición única de cada indicador, capítulo [13](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html)), la respuesta es la de la ficha; si no, el asistente decide.

Las herramientas del mercado ya lo traen, a diciembre de 2026, con nombres propios (ejemplos públicos, no recomendaciones):

- **Power BI** tiene Copilot: chatea con los datos, resume informes y ayuda a crear páginas. Su documentación avisa que, sin preparar el modelo semántico, Copilot «puede malinterpretar los datos y devolver resultados genéricos o inexactos» ([Microsoft Learn](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction), en inglés).
- **Tableau** tiene Pulse: sigue métricas, detecta tendencias y atípicos y los explica en lenguaje sencillo con visuales, y avisa cuando una métrica entra en un rango desfavorable ([Tableau Pulse](https://help.tableau.com/current/online/en-us/pulse_intro.htm)).
- **Looker** tiene análisis conversacional, basado en su capa semántica; su documentación recomienda validar todo lo que genera el modelo ([Google Cloud](https://cloud.google.com/looker/docs/conversational-analytics-overview)).
- **Metabase** tiene Metabot, que escribe la consulta con la capa semántica y explica cómo llegó al resultado ([Metabase](https://www.metabase.com/features/metabot-ai)).

Lo que tienen en común, y es la lección: **la calidad de la respuesta depende de lo que hay detrás**, la capa de definiciones del capítulo [13](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html) y las fichas de «[Definir indicadores](https://aaramirez.github.io/definicion-de-indicadores/13-catalogo-capa-semantica-e-ia.html)». Los riesgos, para quien las usa o las compra:

- **La pregunta ambigua.** «¿Cuánto vendimos?» puede significar ventas brutas o netas, con o sin devoluciones. Un asistente elige una sin avisar; con una definición única por indicador, no hay qué elegir.
- **La respuesta que cambia.** Dos veces la misma pregunta pueden dar textos distintos; el número debe ser el mismo, y conviene comprobarlo.
- **El resumen que lee ruido como señal.** «Las ventas bajaron 1,2 % contra octubre» puede ser variación normal; un resumen automático que lo presenta como alarma hace que alguien pida una explicación para algo que no cambió (capítulo [6](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html)).
- **La causa inventada.** Un resumen que dice «bajaron por la parada de la línea de pastas» sin que ningún dato lo diga mezcla un hecho con una conjetura.
- **Los permisos.** El asistente debe ver solo lo que ve la persona que pregunta; si no, la pregunta se vuelve una puerta trasera.

Tres costumbres lo hacen manejable: **mostrar la consulta o la definición usada** junto a cada respuesta, **etiquetar** lo generado («Resumen generado por IA, revisado el…») y **revisar por muestreo**: cada semana alguien comprueba tres respuestas contra la ficha.

## El proyecto: el tablero comercial de Alimentos Ejemplo con ritmo, tendencia y proyección

Ahora, el recorrido completo. La pregunta es la de Valeria: **¿llegamos a la meta del año?** El tablero comercial es **táctico** (*tactical dashboard*: guía la gestión de la semana o del mes; capítulo [1](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html)): lo mira Marcela cada semana y Valeria cada vez que vuelve a preguntar. Tomás lo arma con las tres piezas del curso:

- **Ritmo.** Tres tarjetas: ventas de enero a noviembre de US$89,05 M contra una meta acumulada de US$91,0 M (**97,9 %**, «Atrasado»); proyección del año de US$99,7 M (98,7 % de la meta de US$101,0 M); y lo que exigiría diciembre, **US$11,95 M**, contra los 10,68 M que se esperan. El gráfico dibuja la **brecha acumulada**: cuánto se lleva de más o de menos contra la meta de cada mes, de −0,15 M en enero a −1,95 M en noviembre. Una brecha que crece mes a mes muestra que cada mes quedó un poco por debajo de su meta.
- **Tendencia.** Las ventas semanales con su **media móvil** (*moving average*, el promedio de las últimas semanas, que alisa el ruido) de 13 semanas (capítulo [5](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html)), con la parada de la línea de pastas de agosto marcada: las semanas del 10 y del 17 de agosto bajaron a US$1,74 M y US$1,71 M contra unos 1,9 M de las vecinas. El suavizado la absorbe; la marca explica la caída.
- **Proyección.** El curso congela los datos al 30-11-2026, y el pronóstico de diciembre de este tablero es el ingenuo estacional con crecimiento del capítulo [4](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html): 10,20 M × (89,05 ÷ 85,06) ≈ 10,68 M, y un año de 99,7 M. El Holt-Winters que Tomás elige en el capítulo [8](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html) da 10,81 M y 99,9 M, y cae dentro de la banda. La banda es la más simple que Tomás tiene a mano: el mayor error que el ingenuo estacional cometió en 2024 y 2025 (2,1 %; son solo dos diciembres, así que es una cifra frágil), de modo que diciembre se muestra entre 10,45 M y 10,90 M y el cierre del año entre **99,50 M y 99,95 M**. La meta de 101,0 M queda **fuera de la banda**. Los intervalos de verdad, con su método, están en el capítulo [9](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html); esta es la versión que cabe en una tarde y lo dice en el pie.

Lo que el tablero concluye se escribe en el título, no solo en los gráficos (el título que dice la conclusión está en el capítulo [14 de «Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html)): «Cerraríamos el año cerca de US$99,7 M, 98,7 % de la meta: para llegar a US$101,0 M, diciembre tendría que vender 11,9 % más de lo esperado». Es 11,95 ÷ 10,68 = 1,119, casi seis veces el error histórico del método. Esa frase **sostiene una decisión**: Valeria y Marcela deciden si mueven algo en diciembre, una promoción o un pedido grande, o si aceptan cerrar cerca de 98,7 %.

*Diagrama: **Los dos tableros de Tomás y la decisión de cada uno.** A la izquierda, el tablero comercial (semanal, para Marcela y Valeria): tres tarjetas (ventas, cierre, lo que falta en diciembre), el gráfico de ritmo con la brecha contra la meta, la tendencia con media móvil de 13 semanas, la proyección con banda y un pie con la fecha de corte y el dueño. Decisión: si hay que mover algo en diciembre. A la derecha, el tablero de operaciones (para Federico): cuatro tarjetas (OTIF, *On Time In Full*, pedidos completos a tiempo; quiebre de stock; despachos por día hábil; devoluciones), el gráfico de control de las devoluciones, y el pie. Decisión: si las devoluciones bajaron tras la regla de pisos del 30 de noviembre.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html#16-diagrama-5))

## El proyecto: el tablero de operaciones con gráficos de control y una lista de revisión final

La pregunta de **Federico Lagos**, director de operaciones, es otra: **¿se movió algo en las devoluciones?** El tablero de operaciones es **operativo** (*operational dashboard*: vigila lo que pasa ahora): se mira cada día o cada semana y sostiene una decisión de corto plazo. Tiene cuatro tarjetas, con las cifras del curso: el **OTIF** (*On Time In Full*, pedidos completos a tiempo) en **88 %** (línea base del 3.er trimestre de 2026), que con los umbrales de la ficha de enero de 2027 cae en rojo, por debajo de 89 %; el quiebre de stock en **4,0 %** de las líneas pedidas, contra una meta de 2,0 %; unas **8.000 cajas** despachadas por día hábil; y las **devoluciones** de la última semana, 346 cajas.

Lo valioso es el gráfico de las devoluciones semanales. Es un **gráfico de control de valores individuales** (capítulo [6](https://aaramirez.github.io/tableros-de-indicadores/06-senal-o-ruido.html)): una **línea central** (el promedio de una fase de referencia) y dos **límites de control** (*control limits*: hasta dónde llega la variación normal). Aquí la fase de referencia es todo 2025, un año sin cambios. Los números salen del propio script:

- **Línea central:** 308 cajas por semana. **Límites:** 253 y 364.
- Con la regla de «un punto fuera», las semanas del 13 y del 27 de julio (367 y 373 cajas) son **señal**: algo cambió. La del 6 de julio, 363, quedó a una caja del límite.
- Con la regla de «ocho semanas seguidas del mismo lado», la señal llega el 24 de agosto. Hoy van **21 semanas seguidas** por encima de la línea central: la última (346) está dentro de los límites, pero ya no es azar.

Es el hallazgo del tablero: el proceso **cambió de nivel** en julio (capítulo [7](https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html)), cuando las rutas cambiaron y los pallets empezaron a salir a seis pisos, y las cajas llegaban aplastadas (el caso está en «La voz del cliente»). La regla de pisos rige desde el 30 de noviembre de 2026; el gráfico dirá, con las semanas siguientes, si las devoluciones vuelven a 308 o si hacen falta las cajas reforzadas. Esa es la decisión que sostiene la pantalla, y se ve sin explicar el motor: es el tablero del auto del capítulo [1](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html).

Antes del comité, cada pantalla pasa por la **lista de revisión de diez puntos**, que recoge las de los capítulos de diseño (10 a 12), las del ritmo y la proyección, y la verificación de esta sección. Es la lista de Tomás y de Camila:

| N.º | Punto | Capítulo |
|---|---|---|
| 1 | Decisión: la pantalla dice qué decisión sostiene y quién la toma | [1](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html) |
| 2 | Comparación: cada cifra contra la meta, el periodo anterior o el año pasado | [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html) |
| 3 | Ritmo: la meta se reparte por calendario, no en partes iguales | [3](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html) y [4](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html) |
| 4 | Señal o ruido: la tendencia se suaviza o se controla; no se explica cada subida | [5](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html) a [7](https://aaramirez.github.io/tableros-de-indicadores/07-nivel-y-pendiente.html) |
| 5 | Proyección: con banda y con el supuesto escrito | [8](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html) y [9](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html) |
| 6 | Cinco segundos: lo esencial se ve primero y hay pocos elementos | [10](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html) |
| 7 | Gráfico y color con propósito: gris más un color, eje desde cero, sin velocímetro, sin 3D ni adornos que no informan y sin doble eje | [11](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html) y [12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html) |
| 8 | Texto: el estado va escrito, no solo en color | [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html) y [15](https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html) |
| 9 | Fecha de corte y «Cómo se calcula» a la vista | [13](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html) |
| 10 | Verificado: dos cifras recalculadas a mano y un dueño nombrado | este capítulo |

> **Laboratorio interactivo: Arma el tablero de Tomás**
>
> Un boceto del tablero comercial con seis decisiones de diseño y tres de método. Parte de un tablero recargado, con puntaje 0, y cambia una pieza a la vez: el título, la tarjeta del año, el ritmo, la tendencia, la proyección, el estilo, la cantidad de indicadores de relleno y los dos pies. La lista de diez puntos te muestra qué punto ganas con cada cambio. Llega a 9 o a 10 y lee qué decisión permite la pantalla; después pulsa «Ver la propuesta de Tomás» y compara con la tuya.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html#16-lab-2

### Práctica (en la terminal): Termina el tablero comercial y el de operaciones con pandas y matplotlib

Vas a generar los dos tableros de Tomás como imágenes con un solo script y a pasarlos por la lista de revisión. Usa el mismo entorno virtual de la práctica anterior (si no lo tienes, créalo como allá, con `pip install pandas matplotlib`). Los datos se leen de los archivos publicados del curso.

1. En la carpeta de la práctica anterior, activa el entorno:

```
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# macOS y Linux
source .venv/bin/activate
```

2. Guarda este script como `tableros.py`:

```
import pandas as pd
import matplotlib
matplotlib.use("Agg")
import matplotlib.dates as mdates
import matplotlib.pyplot as plt

BASE = "https://aaramirez.github.io/tableros-de-indicadores/datos/"
mens = pd.read_csv(BASE + "ventas-mensuales.csv")
sem = pd.read_csv(BASE + "ventas-semanales.csv", parse_dates=["semana"])
dev = pd.read_csv(BASE + "devoluciones-semanales.csv", parse_dates=["semana"])
GRIS, AZUL, ROJO = "#8a8f98", "#2a4fd6", "#b3261e"

def n(x, d=2):
    """Número con coma decimal."""
    return f"{x:.{d}f}".replace(".", ",")

# ---------- Tablero comercial: ¿llegamos a la meta del año? ----------
m26 = mens[mens["mes"].str.startswith("2026")]
real = m26["ventas_usd"].cumsum() / 1e6          # acumulado real por mes
meta = m26["meta_usd"].cumsum() / 1e6            # meta acumulada por mes
llevado, meta_acum = real.iloc[-1], meta.iloc[-1]
avance = llevado / meta_acum
META_ANUAL = meta_acum + 10.0                    # diciembre: meta de 10,0 M (el archivo llega a noviembre)

def pronostico_dic(anio):
    """Diciembre = diciembre del año anterior x (ene-nov de este año / ene-nov del anterior)."""
    ene_nov = lambda a: mens[(mens.mes >= f"{a}-01") & (mens.mes <= f"{a}-11")].ventas_usd.sum()
    dic_ant = mens[mens.mes == f"{anio - 1}-12"].ventas_usd.iloc[0]
    return dic_ant * ene_nov(anio) / ene_nov(anio - 1) / 1e6

dic26 = pronostico_dic(2026)
cierre = llevado + dic26
errores = []
for a in (2024, 2025):
    real_dic = mens[mens.mes == f"{a}-12"].ventas_usd.iloc[0] / 1e6
    errores.append(abs(pronostico_dic(a) - real_dic) / real_dic)
banda = max(errores)                             # el mayor error histórico del método
print(f"Ene-nov 2026: {n(llevado)} M contra {n(meta_acum)} M ({n(avance * 100, 1)} %)")
print(f"Diciembre pronosticado: {n(dic26)} M (±{n(banda * 100, 1)} %); cierre del año {n(cierre)} M ({n(cierre / META_ANUAL * 100, 1)} % de {n(META_ANUAL, 1)} M)")
print(f"Cierre entre {n(llevado + dic26 * (1 - banda))} M y {n(llevado + dic26 * (1 + banda))} M, contra la meta de {n(META_ANUAL, 1)} M")
print(f"Para llegar a la meta, diciembre tendría que vender {n(META_ANUAL - llevado)} M")

fig = plt.figure(figsize=(11, 6.2))
gs = fig.add_gridspec(2, 3, height_ratios=[1, 2.6], hspace=0.35)
fig.suptitle("Ventas · ¿llegamos a la meta del año? (datos sintéticos, al 30-11-2026)", x=0.01, ha="left", fontweight="bold")
tarjetas = [("Ventas ene-nov 2026", f"US${n(llevado)} M", f"{n(avance * 100, 1)} % de la meta ({n(meta_acum, 1)} M): Atrasado"),
            ("Proyección del año", f"US${n(cierre, 1)} M", f"{n(cierre / META_ANUAL * 100, 1)} % de la meta de {META_ANUAL:.0f} M"),
            ("Lo que exigiría diciembre", f"US${n(META_ANUAL - llevado)} M", f"contra {n(dic26)} M esperados")]
for i, (t, v, d) in enumerate(tarjetas):
    ax = fig.add_subplot(gs[0, i]); ax.axis("off")
    ax.add_patch(plt.Rectangle((0, 0), 1, 1, transform=ax.transAxes, fill=False, ec=GRIS, lw=1.5))
    ax.text(0.05, 0.78, t, transform=ax.transAxes, color="#555", fontsize=9)
    ax.text(0.05, 0.40, v, transform=ax.transAxes, fontsize=17, fontweight="bold")
    ax.text(0.05, 0.10, d, transform=ax.transAxes, fontsize=8.5, color="#555")

ax = fig.add_subplot(gs[1, :2])
brecha = real - meta                              # lo vendido menos lo que debía llevar, acumulado
meses = list(range(1, 12))
ax.axhline(0, color="black", lw=1.2, label="Meta (brecha cero)")
ax.plot(meses, brecha.values, color=AZUL, lw=2.5, marker="o", ms=4, label="Brecha acumulada")
b_dic = brecha.iloc[-1] + dic26 - 10.0            # brecha al cierre si diciembre sale como se espera
ax.plot([11, 12], [brecha.iloc[-1], b_dic], color=AZUL, ls=":", lw=2)
ax.fill_between([11, 12], [brecha.iloc[-1]] * 2, [brecha.iloc[-1], b_dic - dic26 * banda], color=AZUL, alpha=0.0)
ax.vlines(12, b_dic - dic26 * banda, b_dic + dic26 * banda, color=AZUL, lw=8, alpha=0.3, label=f"Banda de diciembre (±{n(banda * 100, 1)} %)")
ax.annotate(f"{n(b_dic)} M", (12, b_dic), xytext=(9.6, -0.55), fontsize=9, arrowprops=dict(arrowstyle="->", color="#555"))
ax.set_xticks(range(1, 13)); ax.set_xticklabels(list("EFMAMJJASOND"))
ax.set_ylabel("Millones de US$ contra la meta")
ax.set_title("Ritmo: cuánto falta contra la meta acumulada, y la proyección de diciembre", loc="left", fontsize=10)
ax.legend(frameon=False, fontsize=8, loc="lower left")

ax = fig.add_subplot(gs[1, 2])
s = sem[sem.semana >= "2025-12-01"].copy()
s["mm13"] = sem.set_index("semana").ventas_usd.rolling(13).mean().reindex(s.semana).values
ax.plot(s.semana, s.ventas_usd / 1e6, color=GRIS, lw=1, label="Semana")
ax.plot(s.semana, s.mm13 / 1e6, color=AZUL, lw=2.5, label="Media móvil de 13 semanas")
ax.axvspan(pd.Timestamp("2026-08-10"), pd.Timestamp("2026-08-23"), color=ROJO, alpha=0.15)
ax.annotate("parada de la\nlínea de pastas", (pd.Timestamp("2026-08-16"), 1.74), xytext=(pd.Timestamp("2026-04-10"), 2.12), fontsize=8, arrowprops=dict(arrowstyle="->", color="#555"))
ax.set_ylabel("Millones de US$ por semana"); ax.xaxis.set_major_formatter(mdates.DateFormatter("%m/%y")); ax.tick_params(axis="x", labelsize=8)
ax.set_title("Tendencia", loc="left", fontsize=10); ax.legend(frameon=False, fontsize=8, loc="upper left")
fig.savefig("tablero-comercial.png", dpi=110, bbox_inches="tight")

# ---------- Tablero de operaciones: ¿cambió algo en las devoluciones? ----------
ref = dev[dev.semana < "2026-01-01"]                 # fase de referencia: todo 2025
linea = ref.cajas_devueltas.mean()
rm = ref.cajas_devueltas.diff().abs().mean()          # rango móvil medio
lsc, lic = linea + 2.66 * rm, linea - 2.66 * rm       # límites de control (valores individuales)
dev["senal"] = (dev.cajas_devueltas > lsc) | (dev.cajas_devueltas < lic)
sobre = (dev.cajas_devueltas > linea).astype(int)
dev["racha8"] = sobre.rolling(8).sum() == 8           # 8 semanas seguidas del mismo lado
print(f"Devoluciones: línea central {linea:.0f}, límites {lic:.0f} y {lsc:.0f}")
print(f"Primera semana fuera de límites: {dev[dev.senal].semana.min().date()} ({dev.senal.sum()} semanas fuera)")
print(f"Primera racha de 8 sobre la línea central: termina el {dev[dev.racha8].semana.min().date()}")

racha = 0                                             # semanas seguidas sobre la línea central, hasta hoy
for v in dev.cajas_devueltas.iloc[::-1]:
    if v <= linea:
        break
    racha += 1
print(f"Racha actual: {racha} semanas seguidas sobre la línea central")

fig = plt.figure(figsize=(11, 5.4))
gs = fig.add_gridspec(2, 4, height_ratios=[1, 2.6], hspace=0.35)
fig.suptitle("Operaciones · ¿se movió el proceso? (datos sintéticos)", x=0.01, ha="left", fontweight="bold")
tj = [("OTIF (3.er trim. 2026)", "88 %", "Rojo: por debajo de 89 %", ROJO),
      ("Quiebre de stock", "4,0 %", "Meta 2,0 %: por encima", ROJO),
      ("Despachos por día hábil", "8.000 cajas", "Sin umbral aún", GRIS),
      ("Devoluciones, últ. semana", f"{dev.cajas_devueltas.iloc[-1]} cajas", f"{racha} semanas sobre la línea central", AZUL)]
for i, (t, v, d, c) in enumerate(tj):
    ax = fig.add_subplot(gs[0, i]); ax.axis("off")
    ax.add_patch(plt.Rectangle((0, 0), 1, 1, transform=ax.transAxes, fill=False, ec=c, lw=2))
    ax.text(0.05, 0.78, t, transform=ax.transAxes, color="#555", fontsize=8.5)
    ax.text(0.05, 0.40, v, transform=ax.transAxes, fontsize=15, fontweight="bold")
    ax.text(0.05, 0.10, d, transform=ax.transAxes, fontsize=8, color="#555")
ax = fig.add_subplot(gs[1, :])
ax.plot(dev.semana, dev.cajas_devueltas, color=GRIS, marker="o", ms=3, lw=1)
ax.scatter(dev[dev.senal].semana, dev[dev.senal].cajas_devueltas, color=ROJO, zorder=3, label="Fuera de los límites")
ax.axhline(linea, color="black", lw=1); ax.axhline(lsc, color=ROJO, ls="--"); ax.axhline(lic, color=ROJO, ls="--")
ax.axvspan(dev.semana.min(), pd.Timestamp("2025-12-31"), color=AZUL, alpha=0.07)
ax.text(dev.semana.min(), lsc + 4, f"Límite superior {lsc:.0f}", fontsize=8, color=ROJO)
ax.text(dev.semana.min(), linea + 4, f"Línea central {linea:.0f}", fontsize=8)
ax.text(pd.Timestamp("2025-02-01"), lic + 4, "Fase de referencia (2025)", fontsize=8, color=AZUL)
ax.set_ylabel("Cajas devueltas por semana"); ax.legend(frameon=False, loc="lower right", fontsize=8)
ax.set_title("Gráfico de control de valores individuales", loc="left", fontsize=10)
fig.savefig("tablero-operaciones.png", dpi=110, bbox_inches="tight")
print("Listo: tablero-comercial.png y tablero-operaciones.png")
```

3. Ejecútalo:

```
python tableros.py
```

Deberías ver, en la terminal (con tu versión de pandas los decimales pueden variar en el último dígito):

```
Ene-nov 2026: 89,05 M contra 91,00 M (97,9 %)
Diciembre pronosticado: 10,68 M (±2,1 %); cierre del año 99,73 M (98,7 % de 101,0 M)
Cierre entre 99,50 M y 99,95 M, contra la meta de 101,0 M
Para llegar a la meta, diciembre tendría que vender 11,95 M
Devoluciones: línea central 308, límites 253 y 364
Primera semana fuera de límites: 2026-07-13 (2 semanas fuera)
Primera racha de 8 sobre la línea central: termina el 2026-08-24
Racha actual: 21 semanas seguidas sobre la línea central
Listo: tablero-comercial.png y tablero-operaciones.png
```

4. Abre `tablero-comercial.png` y `tablero-operaciones.png` (se guardan en la misma carpeta) y recorre la lista de diez puntos con cada una: marca cuántos cumple.

**Qué observar:** (1) qué decisión concreta permite tomar cada pantalla (si no puedes decirla en una frase, a la pantalla le sobra o le falta algo); (2) en el comercial, que la meta de US$101,0 M queda fuera de la banda de diciembre y por qué eso cambia la conversación con Valeria; (3) en el de operaciones, cuáles semanas son señal y cuáles solo habrían provocado una reunión innecesaria, y que la última semana está dentro de los límites aunque lleva 21 semanas seguidas sobre la línea central; (4) cuántos de los diez puntos cumple cada imagen y cuál no cumple todavía (por ejemplo, ninguna imagen trae un dueño ni el texto «Cómo se calcula» ni se ha probado un caso límite).

> **En la práctica.** El jueves anterior al comité, Camila revisa las dos pantallas con la lista de diez puntos y le devuelve a Tomás tres observaciones: el comercial no dice quién es el dueño, el de operaciones no escribe el supuesto de la fase de referencia, y a las dos les falta «Datos al…» con la hora de la carga nocturna. Tomás las corrige en una tarde. Es la costumbre que sostiene un catálogo: cada tablero con su dueño, su fecha de datos y la lista de lo que se verificó. Los equipos que usan IA para el borrador suelen acordar tres reglas escritas: qué datos pueden subirse a qué asistente, quién verifica cada tablero antes de publicarlo y cómo se marca lo que se generó con IA.

La idea clave: **La IA acelera el borrador del tablero, pero la definición de cada indicador y la verificación de cada cifra siguen siendo de una persona.**

### Pruébate

- **¿Qué cuatro ingredientes lleva un buen pedido a un asistente y qué dos frases se agregan al final?**
  Respuesta: La pregunta de negocio (con quien decide), la tabla (columnas, unidades y fecha de corte), la definición de cada indicador y las reglas de diseño; y «dime tus supuestos» y «muéstrame el código».
- **Un asistente te entrega un tablero con «avance 58,0 %» el día 18, con acumulado de US$4,93 M y meta del mes de US$8,5 M. ¿Qué falló y cuál es la cifra correcta?**
  Respuesta: Comparó el acumulado de 18 días contra la meta de los 30 días (4,93 ÷ 8,5 = 58,0 %). Contra la meta prorrateada de 5,10 M, el avance es 96,6 %.
- **¿Por qué conviene un asistente que ejecuta código y no uno que solo escribe texto?**
  Respuesta: Porque un modelo de lenguaje que solo escribe texto adivina el resultado de una suma; uno que ejecuta código la calcula y puede mostrarte el código para que lo compruebes.
- **En el gráfico de control de devoluciones, ¿por qué una semana de 346 cajas, dentro de los límites, no es «normal»?**
  Respuesta: Porque lleva 21 semanas seguidas por encima de la línea central (308): una racha de ocho ya es señal, aunque cada punto esté dentro de los límites.
- **La proyección del año de Tomás es US$99,7 M con una banda de diciembre de ±2,1 %. ¿Por qué se dice que la meta de US$101,0 M queda fuera?**
  Respuesta: El cierre queda entre 99,50 M y 99,95 M. Para llegar a 101,0 M, diciembre tendría que vender 11,95 M, un 11,9 % más de lo esperado, casi seis veces el error histórico del método.
- **¿Por qué un resumen automático que dice «las ventas bajaron 1,2 % por la parada de la línea» puede ser un problema?**
  Respuesta: Porque presenta como alarma lo que puede ser variación normal y atribuye una causa que ningún dato respalda; hay que comprobarlo con un gráfico de control y no creerle la causa sin evidencia.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué dos respuestas de un modelo de lenguaje a la misma pregunta pueden ser distintas? ¿Qué es la «temperatura»?
   Pista: busca «temperatura modelo de lenguaje aleatoriedad».
2. ¿Qué son los **tokens** y la **ventana de contexto** de un modelo, y por qué importan cuando le pegas una tabla grande?
   Pista: busca «tokens ventana de contexto LLM».
3. ¿Qué es la **generación aumentada por recuperación** (*RAG*, *Retrieval-Augmented Generation*) y cómo ayuda a que un asistente responda con los documentos de la empresa en vez de inventar?
   Pista: busca «RAG explicado para principiantes».
4. ¿De dónde sale la constante 2,66 que multiplica el rango móvil medio en los límites de un gráfico de valores individuales?
   Pista: busca «XmR chart 2.66 constant moving range».
5. ¿Qué es un archivo `requirements.txt` y cómo permite que otra persona reproduzca tu entorno con un solo comando?
   Pista: busca «pip freeze requirements.txt».

### Para saber más

- [Artefactos interactivos en Claude: el tablero de noviembre hecho con Claude](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html) · curso hermano
- [Analítica de datos para el negocio: herramientas e IA como analista](https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html) · curso hermano
- [Anatomía de una página web: pedirle cambios a la IA](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html) · curso hermano
- [Definir indicadores: catálogo, capa semántica e IA](https://aaramirez.github.io/definicion-de-indicadores/13-catalogo-capa-semantica-e-ia.html) · curso hermano
- [Microsoft Learn: Copilot para Power BI, visión general (inglés)](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction) · documentación
- [Tableau Pulse: introducción (inglés)](https://help.tableau.com/current/online/en-us/pulse_intro.htm) · documentación
- [Google Cloud: análisis conversacional en Looker (inglés)](https://cloud.google.com/looker/docs/conversational-analytics-overview) · documentación
- [Metabase: Metabot (inglés)](https://www.metabase.com/features/metabot-ai) · producto
- [Wikipedia: Shewhart individuals control chart (inglés)](https://en.wikipedia.org/wiki/Shewhart_individuals_control_chart) · lectura
