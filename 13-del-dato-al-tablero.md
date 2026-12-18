---
titulo: "Del dato al tablero: modelo de datos, actualización y definiciones"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 13 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Del dato al tablero: modelo de datos, actualización y definiciones

*Un lunes de enero de 2027, Camila Rojas pone dos tableros lado a lado y encuentra dos cifras de ventas de noviembre: 8,63 y 8,30 millones. Nadie calculó mal. Tomás Quintero y Gabriela Ferreyra abren el almacén de datos para ver qué hay detrás de la vitrina: las tablas de hechos y de dimensión, el calendario, la carga de las 02:00 y una vista que obliga a todos a usar la misma definición. Harás tres laboratorios y una práctica con pandas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html.

El lunes 18 de enero de 2027, **Camila Rojas**, gerente de control de gestión de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), prepara el material del primer comité de indicadores, que será el martes 9 de marzo. Tiene abiertos dos tableros: el comercial de **Marcela Bustos** y el que **Valeria Saavedra**, la directora financiera, usa para el cierre. Los dos dicen «Ventas de noviembre de 2026». El primero marca **US$ 8,63 millones**; el segundo, **US$ 8,30 millones**. Contra la meta de 8,5 millones, uno es un mes cumplido y el otro, un mes atrasado. Camila le escribe a **Tomás Quintero**, el analista de inteligencia de negocios (BI, *Business Intelligence*) que armó ambos, y Tomás convoca a **Gabriela Ferreyra**, jefa de datos y de gobierno del dato. La conversación no es sobre gráficos: es sobre lo que hay debajo de ellos.

Este capítulo abre esa parte que no se ve. Los capítulos anteriores enseñaron a leer un indicador ([capítulo 2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html)), su ritmo ([capítulo 3](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html)) y su calendario ([capítulo 4](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html)). Todo eso supone que los números llegan bien. Aquí se ve cómo llegan.

Todos los datos del curso son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar. Los nombres de productos son ejemplos públicos del mercado y lo que se dice de ellos vale a diciembre de 2026.

## Lo que no se ve: el tablero es la vitrina y el almacén son las tablas

> **Imagínalo así.** La pastelería. El cliente ve la vitrina: pocas bandejas, bien ordenadas, con su precio. Detrás hay una cocina, una bodega con harina y huevos, una receta para cada pastel y alguien que revisa que lo de la vitrina sea de hoy. Si la receta cambia sin avisar, o si el pastel de ayer sigue en la vitrina, nadie lo nota mirando la vitrina, pero el cliente lo prueba. El tablero es la vitrina; el almacén de datos, la bodega; y la capa de definiciones, el recetario.

Un **almacén de datos** (*data warehouse*) es una base de datos pensada para responder preguntas, no para registrar operaciones. Los sistemas de la empresa (el **ERP**, *Enterprise Resource Planning*, planificación de recursos, donde se factura; el **WMS**, *Warehouse Management System*, que gobierna el almacén; el **TMS**, *Transportation Management System*, que gobierna el transporte) están hechos para trabajar: emitir una factura, despachar un pallet. Preguntarles «¿cómo vamos este mes por región?» los hace más lentos y, además, cada uno guarda su pedazo de la historia. Por eso, cada noche, una **carga** (*load*) copia lo que cambió a un solo lugar ordenado: el almacén.

*Diagrama: **Del dato al tablero.** Cinco pasos de izquierda a derecha: los sistemas de origen (`erp.pedidos`, `wms.despachos`, `tms.entregas`), la carga nocturna de las 02:00, el almacén de datos (`dw.fact_ventas`, `dw.fact_pedidos`, `dw.fact_entregas` y las dimensiones), una capa de definiciones (las vistas `dw.v_ventas_netas` y `dw.v_otif`) y los tableros, que muestran la fecha de corte. Los cuatro primeros pasos son del equipo de datos y no se ven; el tablero es lo único que se ve.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html#13-diagrama-1))

El **OTIF** (*On Time In Full*, pedidos completos y a tiempo) de Federico Lagos ya hizo ese camino en la ficha del indicador (el [capítulo 3 de «Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/03-la-ficha-tecnica.html)): `erp.pedidos`, `wms.despachos` y `tms.entregas` se cargan a las 02:00 en `dw.fact_pedidos` y `dw.fact_entregas`, y la vista `dw.v_otif` calcula el indicador. Ese es el patrón de todo el capítulo: **origen, carga, almacén, definición, tablero**. Si algo falla en un paso, el tablero lo muestra bonito y equivocado.

**Con qué se hace.** El almacén es una base de datos relacional o en la nube; PostgreSQL, Google BigQuery y Snowflake son ejemplos del mercado. La carga la corre un programa programado (un *job*, trabajo automático) o una herramienta de transformación como **dbt**, que guarda cada paso como código. El curso [Árboles de valor](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html) recorre estos datos hacia el **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, la ganancia operativa antes de intereses, impuestos, depreciación y amortización), y el [ciclo de vida del dato](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html) explica cómo se documenta de dónde viene cada número (el **linaje**, *lineage*).

## Hechos y dimensiones: el modelo de estrella con ventas por fecha, producto, cliente y región

Tomás dibuja primero el recibo de un supermercado: una fila por cada cosa comprada, con cuántas unidades y cuánto costó. Ese recibo es una **tabla de hechos** (*fact table*): muchas filas, cada una un evento medible, con **medidas** (números que se suman: cajas, dólares) y **claves** que apuntan a otras tablas. Lo que describe cada clave (qué producto es, de qué región, qué día fue) vive en **tablas de dimensión** (*dimension tables*): pocas filas, con descripciones. Dibujada con los hechos al centro y las dimensiones alrededor, la figura parece una estrella; por eso se llama **modelo de estrella** (*star schema*), una idea que Ralph Kimball popularizó con su libro *The Data Warehouse Toolkit* (1996) para los almacenes de datos.

En Alimentos Ejemplo, la tabla de hechos de ventas es `dw.fact_ventas`. Su **grano** (*grain*, lo que representa una fila) es una línea de venta de un día:

| Columna | Qué guarda | ¿Se suma? |
|---|---|---|
| `fecha` | el día de la factura (clave a `dw.dim_fecha`) | no |
| `producto` | de P01 a P08 (clave a `dw.dim_producto`) | no |
| `cliente` | quién compró (clave a `dw.dim_cliente`) | no |
| `region` | Norte, Centro o Sur (clave a `dw.dim_region`) | no |
| `canal` | cadenas, distribuidores, tiendas o tienda en línea (clave a `dw.dim_canal`) | no |
| `cajas` | unidades vendidas | sí |
| `ventas_usd` | valor de la línea en dólares (negativo en las notas de crédito) | sí |

Una regla guía todo el diseño: **lo que se suma va en los hechos; lo que describe, en las dimensiones**. El precio por caja, por ejemplo, no se guarda como medida, porque sumarlo no tiene sentido; se calcula dividiendo los dólares entre las cajas del grupo que se mire.

*Diagrama: **Modelo de estrella de las ventas.** En el centro, `dw.fact_ventas` con una fila por línea de venta (fecha, producto, cliente, región, canal, cajas y ventas en dólares). Alrededor, cinco dimensiones: `dw.dim_fecha`, `dw.dim_producto`, `dw.dim_cliente`, `dw.dim_region` y `dw.dim_canal`. Cada una se une a los hechos por su clave. Los hechos son muchos renglones que se suman; las dimensiones, pocos renglones que describen.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html#13-diagrama-2))

¿Para qué sirve armarlo así? Para que **cualquier pregunta sea la misma consulta con otra dimensión**. «Ventas por región» une los hechos con `dw.dim_region`; «ventas por producto», con `dw.dim_producto`; «por región y canal», con las dos. El tablero no necesita una tabla distinta para cada gráfico. Y cuando llega un producto nuevo, se agrega una fila a la dimensión, no una columna a todo el almacén.

> **Laboratorio interactivo: Modelo de estrella**
>
> Las ventas de noviembre de 2026 (US$ 8,30 M) con cuatro dimensiones. Elige una o dos con un clic, o arrastra el botón a la zona punteada, y mira qué tablas se unen en el dibujo de la estrella, la consulta que se escribe y el gráfico que resulta. Prueba solo Producto, después Región y Canal juntos, y comprueba que el total no cambia.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html#13-lab-1

**Con qué se hace.** Power BI, Tableau, Data Studio (antes Looker Studio), Metabase y Superset (ejemplos del mercado, [capítulo 14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html)) reconocen este modelo: se les dicen las uniones una vez y el usuario arrastra campos. Las uniones mal puestas son una de las causas más comunes de cifras duplicadas: si se une una tabla por una clave que se repite, cada venta aparece varias veces.

## La tabla de calendario: días hábiles, feriados y semanas, el ingrediente del ritmo

En el capítulo 3, el ritmo del día 18 salió de dividir lo vendido entre los días transcurridos; en el capítulo 4, el calendario enseñó que un día no es un día. Para que ese cálculo sea el mismo en todos los tableros, el calendario vive en el almacén como una dimensión más: la **tabla de calendario** (*date table*), `dw.dim_fecha`. Tiene **una fila por cada día** de varios años, 2026 y 2027 al menos, y columnas que nadie tiene que recalcular: el día de la semana, si es **día hábil** (*business day*, de lunes a viernes sin feriado), el feriado, el mes, el número de día hábil dentro del mes y el lunes de su semana.

*Diagrama: **Extracto de `dw.dim_fecha`.** Seis filas con sus columnas: el domingo 1 de noviembre no es hábil; el lunes 2 es el día hábil 1; el sábado 7 tampoco es hábil; el miércoles 18 es el día hábil 13 de 21; el lunes 30 es el 21; y el viernes 25 de diciembre es feriado de Navidad. Debajo, tres usos de la tabla: el ritmo del mes (13 de 21 días hábiles), el perfil histórico del cierre y la comparación **interanual** (*year over year*, YoY: el mismo periodo contra el del año anterior) con los mismos días hábiles.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html#13-diagrama-3))

Con esa tabla, «¿cuántos días hábiles van?» deja de ser una discusión y se vuelve un filtro: en noviembre de 2026 hay 21 días hábiles y, al miércoles 18, van 13. El feriado, que cambia de país y de año, se carga una vez (Año Nuevo, Viernes Santo, el 1 de mayo y Navidad en los datos del curso) en lugar de escribirse a mano en cada tablero.

Dos cuidados. Primero, **el calendario no puede tener huecos**: si falta un día, las ventas de ese día no encuentran su fila en el calendario y, según cómo se haga la unión, desaparecen del total (la práctica de este capítulo lo muestra con un día de noviembre). Segundo, el calendario debe llegar **hasta el final del año que se proyecta**: la **meta prorrateada** (*prorated target*, la parte de la meta que corresponde a los días transcurridos) de diciembre de 2027 necesita las filas de diciembre de 2027 antes de que existan las ventas.

**Con qué se hace.** Muchos almacenes generan el calendario con una consulta de fechas seguidas. Las herramientas de BI ofrecen su propia tabla de fechas automática; conviene tener una sola, la del almacén, para que todas usen los mismos feriados. En Power BI, por ejemplo, las funciones de inteligencia de tiempo del lenguaje **DAX** (*Data Analysis Expressions*, expresiones de análisis de datos) trabajan sobre una tabla de fechas de ese tipo ([documentación de Microsoft](https://learn.microsoft.com/en-us/dax/time-intelligence-functions-dax)).

## Actualización: tiempo real, cada hora o cada noche, y la pregunta de cuánta frescura se necesita

La **frescura del dato** (*data freshness*) es qué tan viejo es lo que muestra el tablero. Hay una tentación fuerte: «que sea en tiempo real». Cuesta caro, y la pregunta útil no es qué tan fresco puede ser, sino **cuán fresco necesita la decisión**.

*Diagrama: **¿Cuánta frescura necesita cada decisión?** Una escala de cada minuto a cada semana. Reasignar camiones durante el día pide datos de menos de una hora; reponer un quiebre de stock, de menos de cuatro horas; el cierre diario de despachos, de menos de un día; el comité mensual, de menos de dos días. Debajo de cada punto, el costo relativo de cargar con esa frecuencia contra la carga nocturna: 50, 12, 5, 1 y 0,5 veces (cifras ilustrativas). Una carga nocturna sirve a las dos decisiones de la derecha, pero no a las dos de la izquierda.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html#13-diagrama-4))

En Alimentos Ejemplo, la carga corre **cada noche a las 02:00**. Eso alcanza para casi todo lo que Tomás mantiene: el tablero estratégico de Ricardo Benavides se mira cada mes; el comercial de Marcela, cada semana; el de operaciones de Federico, cada mañana, con lo que pasó el día anterior. Pero hay decisiones que no esperan: reasignar un camión que va retrasado a media tarde no se decide con los datos de las 02:00. Esa decisión vive en la pantalla del propio sistema de transporte, no en el tablero. Tomás acepta esa frontera y la escribe en la ficha: **el tablero de operaciones sirve para decidir el día siguiente, no la hora siguiente**.

> **Laboratorio interactivo: Frescura**
>
> Cambia la frecuencia de actualización, de cada minuto a cada semana, y mira cómo sube la edad del dato entre una carga y la siguiente. Seis decisiones de Alimentos Ejemplo, cada una con la edad máxima que tolera, se marcan «Sirve» o «No sirve». Prueba «cada hora» y compara el costo; después «cada semana» y mira qué se rompe.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html#13-lab-3

Las opciones, de menos a más frescas:

- **Carga nocturna** (*batch*, por lotes): una vez al día, en la madrugada. Es la más barata, la más simple de revisar y suficiente para el cierre, los tableros mensuales y semanales.
- **Cada hora o cada 15 minutos**: para operaciones con decisiones dentro del día. Pide que los sistemas de origen resistan consultas frecuentes o envíen sus cambios (*change data capture*, captura de cambios).
- **Tiempo casi real** (*streaming*): segundos de retraso, con un flujo continuo. Es el mundo de Grafana y de las bases de series de tiempo del [capítulo 14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html): sensores, tráfico de un sitio web, una línea de producción.

Una frescura que no se declara se supone: el lector cree que lo que ve es de hoy. Por eso la actualización siempre va **escrita en el tablero**, en el siguiente apartado.

## Una capa de definiciones: un solo cálculo por indicador, con su ficha («Definir indicadores»)

Gabriela y Tomás abren los dos tableros de Camila y encuentran el origen de la diferencia en una conversación de diez minutos. Los dos tableros leen las mismas tablas. Pero cada uno calcula «ventas» a su manera:

| Versión | Cómo se calcula | Noviembre de 2026 |
|---|---|---|
| A · a precio de lista | cajas × precio de lista, antes de descuentos | US$ 8,63 M |
| B · facturado | suma de las facturas, con el descuento de cada línea | US$ 8,38 M |
| C · neto | facturas **menos las notas de crédito** de devoluciones | **US$ 8,30 M** |

El tablero comercial usaba la A, porque a los vendedores se les mide por lo que facturan a lista; el de finanzas, la C. Las diferencias son reales y explicables: unos US$ 0,25 M de descuentos y unos US$ 0,08 M de devoluciones (cajas aplastadas que los clientes devolvieron, un tema que el [curso sobre la voz del cliente](https://aaramirez.github.io/voz-del-cliente/) estudia). Ninguna es un error; el error es **no haber decidido cuál se llama «ventas»**. Contra la meta de 8,5 millones, la A da 101,5 % («En ritmo») y la C, 97,6 % («Atrasado»), con el **semáforo** (*RAG status*, el color rojo, ámbar o verde con su texto) del [capítulo 3](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html). Un comité con las dos cifras pasaría la reunión discutiendo cuál es la verdadera.

La solución se llama **capa de definiciones**: un lugar único, en el almacén, donde cada indicador se calcula **una vez**, y todos los tableros leen de ahí. En el mercado la llaman **capa semántica** (*semantic layer*) cuando es una herramienta completa; en Alimentos Ejemplo, en 2027, empieza más modesta: **vistas** (*views*, consultas guardadas con nombre) en el almacén, como `dw.v_otif` y la nueva `dw.v_ventas_netas`, y la **ficha** del indicador que dice qué hace cada una. Es el primer paso de la hoja de ruta que Camila propone ([capítulo 13 de «Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/13-catalogo-capa-semantica-e-ia.html): hoja compartida en 2027, catálogo de datos en 2028 y capa semántica hacia 2028–2029).

*Diagrama: **Sin capa y con capa.** A la izquierda, tres lectores de «ventas» que calculan distinto: el tablero comercial (8,63 M, a precio de lista), la hoja de un área (8,38 M, solo facturas) y el de finanzas (8,30 M, facturas menos notas de crédito). A la derecha, los tres leen la vista `dw.v_ventas_netas` en su versión 1.0 y muestran 8,30 M.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html#13-diagrama-5))

La definición que Gabriela, Camila y Valeria firman en enero de 2027 es esta: **ventas netas = facturas menos notas de crédito por devolución, sin impuestos, por fecha de factura, en dólares**. La dueña del indicador es Valeria Saavedra; Tomás Quintero lo calcula; la fuente es `dw.fact_ventas`, donde las notas de crédito llegan como líneas con signo negativo. Con eso, la vista es corta:

```
CREATE VIEW dw.v_ventas_netas AS
SELECT d.fecha, d.mes, d.dia_habil_del_mes,
       f.producto, f.region, f.canal,
       SUM(f.ventas_usd) AS ventas_netas_usd,
       SUM(f.cajas)      AS cajas_netas
FROM dw.fact_ventas AS f
JOIN dw.dim_fecha   AS d ON d.fecha = f.fecha
GROUP BY d.fecha, d.mes, d.dia_habil_del_mes,
         f.producto, f.region, f.canal;
```

Tres reglas gobiernan la capa. **Un tablero no calcula, lee**: nadie vuelve a escribir la resta de las notas de crédito en su propio gráfico. **El cambio se versiona**: si mañana el comité decide excluir las ventas a empresas relacionadas, nace la versión 1.1 con fecha, y los tableros cambian todos el mismo día. Y **cada definición tiene un dueño** que responde por ella, para que alguien pueda decir «esto es lo que significa».

> **Laboratorio interactivo: Dos tableros, dos cifras**
>
> Los dos tableros de Camila, con la definición de ventas que cada uno usa y las diferencias de noviembre (descuentos y notas de crédito). Cambia la definición de cada tablero y mira cómo el mismo mes cambia de semáforo. Después activa la capa de definiciones: los dos leen la misma vista y las cifras quedan iguales aunque muevas los deslizadores.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html#13-lab-2

**Con qué se hace.** Las capas semánticas del mercado guardan la definición una vez y se la sirven a varias herramientas: los modelos semánticos de Power BI, LookML en Looker y las métricas de dbt son ejemplos. Sirven para lo mismo que una vista, con más comodidad. Lo importante no es el producto, sino **la costumbre**: nadie calcula un indicador del catálogo fuera de la capa. Esa costumbre es también lo que una **inteligencia artificial** (IA, *artificial intelligence*) que responde preguntas sobre el negocio necesita para no inventar: el capítulo [16](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html) lo retoma.

## Calidad del dato: la fecha de corte visible, los datos faltantes y las alertas de carga fallida

Un tablero con una definición perfecta sigue siendo falso si los datos no llegaron. Gabriela lo resume así: «el peor error es el que no se ve». Para que se vea, el tablero hace tres cosas, y las tres son del almacén más que del gráfico.

**Primero, la fecha de corte siempre visible.** Cada tablero lleva, en un lugar fijo y legible, una línea como «Datos al 30-11-2026, 02:00»: hasta cuándo llegan los datos y cuándo corrió la última carga. Un lector que ve esa línea sabe si habla de ayer o de la semana pasada; uno que no la ve supone que es hoy.

**Segundo, los faltantes se distinguen de los ceros.** Un día sin ventas, porque fue feriado, es un cero verdadero. Un día sin filas, porque la carga falló, es un faltante. Dibujados igual, parecen una caída de ventas y alguien sale a explicarla. El tablero marca los faltantes con un hueco o con el texto «sin dato», nunca con cero.

**Tercero, la carga se controla sola.** Después de cada carga de las 02:00 corren cuatro preguntas: ¿llegó el archivo del día?, ¿está completo (no faltan días ni productos)?, ¿cuadra el total del almacén con el del ERP? y ¿terminó antes de las 06:00? Si las cuatro pasan, el tablero muestra la fecha nueva. Si una falla, **conserva el último corte bueno**, lo dice («Atrasado») y avisa a Gabriela.

*Diagrama: **La carga de las 02:00 y sus cuatro controles.** Después de la carga se hacen cuatro preguntas: ¿llegó?, ¿está completo?, ¿cuadra con el ERP? y ¿terminó a tiempo? Si pasan las cuatro, el tablero muestra «Datos al 30-11-2026, 02:00». Si falla alguna, el tablero conserva los datos del último corte bueno, dice «Atrasado» y avisa a Gabriela Ferreyra. Nunca muestra un dato viejo como si fuera de hoy.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html#13-diagrama-6))

El tema completo de la calidad (completitud, exactitud, consistencia, puntualidad, unicidad) está en el [capítulo 10 de «Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/10-calidad-del-dato.html) y en el de [«Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html). Aquí importa lo que llega al tablero: la fecha de corte, el faltante marcado y la alerta.

**Con qué se hace.** Las pruebas de datos son consultas que devuelven filas cuando algo está mal (por ejemplo, «días sin ventas en un mes con calendario hábil»). Herramientas como dbt las guardan junto al código; las plataformas de BI y Grafana mandan la alerta por correo o por mensajería. Lo esencial: el aviso llega antes de que lo note el comité.

## Datos sintéticos de Alimentos Ejemplo: prototipar sin exponer a la empresa

Todo lo que Tomás enseñó en este curso usa datos inventados. No es un detalle: un tablero de prueba con datos reales de clientes termina en un correo, en una captura o en un curso público. Los **datos sintéticos** (*synthetic data*) imitan la forma de los reales (estacionalidad, caídas, regiones, productos) sin contener una sola persona ni una sola cifra de la empresa. Sirven para tres cosas: **prototipar** un tablero antes de que el almacén esté listo, **enseñar** (los de este curso están en [`datos/`](https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-noviembre-2026.csv)) y **probar** que el cálculo, por ejemplo el de los días hábiles, funciona con casos que se saben de antemano.

Tienen un límite: no dicen nada nuevo sobre la empresa. Un prototipo con datos sintéticos valida el **diseño y el modelo**, no las conclusiones.

### Práctica (en la terminal): Arma las tablas del modelo de estrella y descubre qué pasa si falta un día en el calendario

Vas a crear las dimensiones de Alimentos Ejemplo (productos, canales, calendario), generar las filas de hechos de noviembre de 2026 y unirlo todo en una tabla lista para un tablero. Necesitas Python 3 y conexión a internet (el script lee los datos publicados del curso). Crea un entorno virtual e instala pandas:

```
# Windows
python -m venv tab-venv
tab-venv\Scripts\activate
pip install pandas

# macOS y Linux
python3 -m venv tab-venv
source tab-venv/bin/activate
pip install pandas
```

1. Guarda este script como `estrella.py`:

```
import pandas as pd

BASE = "https://aaramirez.github.io/tableros-de-indicadores/datos/"

# Dimensiones: tablas chicas que describen
dim_producto = pd.DataFrame({
    "producto": ["P01", "P02", "P03", "P04", "P05", "P06", "P07", "P08"],
    "nombre": ["Galletas de avena", "Galletas de chocolate", "Pasta larga", "Pasta corta",
               "Salsa de tomate", "Mayonesa", "Bebida en polvo de naranja", "Arvejas en conserva"],
    "peso": [0.17, 0.13, 0.14, 0.11, 0.12, 0.08, 0.15, 0.10],
})
dim_canal = pd.DataFrame({
    "canal": ["Cadenas", "Distribuidores", "Tiendas de barrio", "Tienda en línea"],
    "peso": [0.38, 0.32, 0.22, 0.08],
})
dim_fecha = pd.read_csv(BASE + "calendario.csv", parse_dates=["fecha"])

# Hechos: cada venta de región y día se reparte entre productos y canales
ventas = pd.read_csv(BASE + "ventas-noviembre-2026.csv", parse_dates=["fecha"])
hechos = ventas.merge(dim_producto[["producto", "peso"]], how="cross").rename(columns={"peso": "p"})
hechos = hechos.merge(dim_canal[["canal", "peso"]], how="cross").rename(columns={"peso": "c"})
hechos["ventas_usd"] = (hechos["ventas_usd"] * hechos["p"] * hechos["c"]).round(2)
fact_ventas = hechos[["fecha", "producto", "region", "canal", "ventas_usd"]]
print("Filas de hechos:", len(fact_ventas))
print("Total de los hechos: US$ {:,.0f}".format(fact_ventas["ventas_usd"].sum()))

# Unir hechos con dimensiones: la tabla ancha que lee el tablero
ancha = (fact_ventas
         .merge(dim_fecha, on="fecha", how="left")
         .merge(dim_producto[["producto", "nombre"]], on="producto", how="left"))
print("\nCon calendario completo:")
print("  total  US$ {:,.0f}".format(ancha["ventas_usd"].sum()))
print(ancha.groupby("habil")["ventas_usd"].sum().round(0))

# Ahora falta el 18 de noviembre en el calendario
sin_dia = dim_fecha[dim_fecha["fecha"] != "2026-11-18"]
a_inner = fact_ventas.merge(sin_dia, on="fecha", how="inner")
a_left = fact_ventas.merge(sin_dia, on="fecha", how="left")
print("\nSin el 18-11 en el calendario:")
print("  unión interna  US$ {:,.0f}".format(a_inner["ventas_usd"].sum()))
print("  unión izquierda US$ {:,.0f}".format(a_left["ventas_usd"].sum()))
print("  filas sin día de la semana:", a_left["dia_semana"].isna().sum())
print("  ventas que se pierden con la unión interna: US$ {:,.0f}".format(
    a_left["ventas_usd"].sum() - a_inner["ventas_usd"].sum()))
```

2. Ejecútalo:

```
# Windows
python estrella.py

# macOS y Linux
python3 estrella.py
```

3. Mira los dos totales del final. Cambia `"2026-11-18"` por otro día hábil y por un domingo, y vuelve a ejecutar.

**Qué observar:** la tabla de hechos tiene 2.880 filas y suma US$ 8.300.000, y con el calendario completo, US$ 6.323.720 caen en días hábiles y US$ 1.976.280 en los que no lo son. Al quitar el 18 de noviembre, la unión interna da US$ 7.994.380: pierde US$ 305.620 sin avisar, y el tablero mostraría un mes que parece más flojo de lo que fue. La unión izquierda conserva los US$ 8.300.000 y deja 96 filas con el día de la semana vacío, una señal que se puede detectar y alertar. Con un domingo el hueco cuesta menos, porque se vende menos. La moraleja es la de la sección de calidad: un faltante que se nota se arregla; uno que se traga el total, no.

El martes 19 de enero, Gabriela publica `dw.v_ventas_netas`; Tomás cambia los dos tableros para que lean la vista y agrega la línea «Datos al…» al pie de cada uno. El comercial pasa de 8,63 a 8,30 millones y Marcela pregunta por qué le «bajaron las ventas». Tomás le muestra la ficha: lo que ella llamaba ventas sigue existiendo, ahora con otro nombre en el catálogo, «ventas a precio de lista», y su tablero la muestra aparte, rotulada. Camila agrega la ficha de «ventas netas» v1.0 a la lista que llevará al comité. La próxima decisión de Tomás es otra: con el modelo ordenado, ¿en qué herramienta dibuja todo esto? Esa es la pregunta del [capítulo 14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html).

> **En la práctica.** Antes del comité, Gabriela le pide a cada dueño de indicador cinco cosas, que cualquier equipo puede copiar: ¿la fuente es una vista del almacén y no una hoja suelta?, ¿hay una sola definición, con versión y fecha?, ¿el tablero muestra la fecha de corte?, ¿qué pasa si la carga falla, y quién se entera?, ¿el calendario cubre todo el periodo que el tablero proyecta? En la práctica, esas cinco respuestas viven en la ficha del indicador y en una pestaña de la hoja compartida de Camila. Con qué se hace: las vistas en el almacén, la ficha en la hoja (y más adelante en un catálogo de datos) y las alertas en la herramienta de BI o en el programador de la carga.

La idea clave: **Un tablero es tan confiable como lo que tiene detrás: una definición por indicador y una fecha de corte a la vista.**

### Pruébate

- **¿Qué va en una tabla de hechos y qué en una de dimensión?**
  Respuesta: En los hechos van los eventos con sus medidas, que se suman (cajas, dólares), y las claves; en las dimensiones, las descripciones (qué producto, qué región, qué día). Una fila de hechos es una línea de venta; una fila de dimensión es, por ejemplo, un producto.
- **¿Por qué `dw.dim_fecha` no puede tener huecos?**
  Respuesta: Porque las ventas de un día que no está en el calendario no encuentran su fila: según la unión, desaparecen del total o quedan sin día de la semana. En la práctica, quitar el 18 de noviembre con una unión interna perdió US$ 305.620.
- **El tablero comercial muestra 8,63 millones y el de finanzas, 8,30. ¿Cuál está mal?**
  Respuesta: Ninguno: usan definiciones distintas (a precio de lista y neto). El error es no haber decidido cuál se llama «ventas». La capa de definiciones fija una (ventas netas) y todos los tableros la leen.
- **¿Para qué decisión no sirve una carga nocturna?**
  Respuesta: Para las que ocurren dentro del día, como reasignar un camión retrasado o reponer un quiebre en horas. Esas viven en la pantalla del propio sistema de origen o piden carga por hora o en tiempo casi real.
- **¿Qué dos cosas debe distinguir un tablero para no confundir un faltante con una caída?**
  Respuesta: El cero verdadero (un día sin ventas porque fue feriado) y el dato que no llegó (un día sin filas porque falló la carga). El segundo se marca como «sin dato» y la fecha de corte avisa hasta cuándo llegan los datos.
- **¿Qué pasa con una definición cuando cambia la regla (por ejemplo, excluir ventas a empresas relacionadas)?**
  Respuesta: Nace una versión nueva (1.1) con su fecha, se cambia en la vista una sola vez y todos los tableros la leen el mismo día. La ficha guarda la historia del cambio.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **dimensión de cambio lento** (*slowly changing dimension*) y cómo se guarda que un cliente cambió de región sin perder su historia?
   Pista: busca «slowly changing dimension type 2».
2. ¿En qué se diferencian un modelo de **estrella** y uno de **copo de nieve** (*snowflake schema*)?
   Pista: busca «star schema vs snowflake schema».
3. ¿Qué diferencia hay entre **ETL** y **ELT**, y por qué los almacenes en la nube favorecieron a ELT?
   Pista: busca «ETL vs ELT data warehouse».
4. ¿Cómo se detecta qué filas cambiaron para actualizar cada pocos minutos sin recargar todo: con un registro de transacciones o con marcas de tiempo?
   Pista: busca «change data capture explained».
5. ¿Qué es una **clave sustituta** (*surrogate key*) y por qué las dimensiones no usan siempre el código del sistema de origen?
   Pista: busca «surrogate key dimension table».

### Para saber más

- [Wikipedia: Star schema (inglés)](https://en.wikipedia.org/wiki/Star_schema) · lectura
- [Wikipedia: Ralph Kimball (inglés)](https://en.wikipedia.org/wiki/Ralph_Kimball) · lectura
- [Documentación de Microsoft: funciones de inteligencia de tiempo de DAX](https://learn.microsoft.com/en-us/dax/time-intelligence-functions-dax) · referencia
- [Definir indicadores: catálogo, capa semántica e IA](https://aaramirez.github.io/definicion-de-indicadores/13-catalogo-capa-semantica-e-ia.html) · curso
- [Ciclo de vida y gobierno del dato: calidad del dato](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html) · curso
- [Árboles de valor: datos y capa semántica](https://aaramirez.github.io/arboles-de-valor/15-datos-y-capa-semantica.html) · curso
