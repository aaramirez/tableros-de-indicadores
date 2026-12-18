---
titulo: "Un tablero propio en HTML y JavaScript"
curso: "Tableros de indicadores: ritmo, tendencia y proyección"
posicion: "Capítulo 15 de 16"
url: https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Un tablero propio en HTML y JavaScript

*En enero de 2027, Valeria Saavedra le pide a Tomás Quintero algo que no necesita licencia, ni instalación, ni un servidor: un tablero de ventas que pueda abrir en el celular con un solo toque. Tomás ya revisó las herramientas del mercado, pero para esto decide hacerlo a mano: un archivo con tres piezas, los datos, la estructura y el dibujo. Este capítulo arma ese tablero paso a paso, con una tarjeta y un gráfico de ritmo dibujados en SVG, un filtro de región, accesibilidad y versión móvil, y termina con la lista de señales de que un tablero propio ya no alcanza. Harás dos laboratorios y una práctica en el navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html.

Es la última semana de enero de 2027, el martes 26, y el lunes Tomás decidió «combinar» (el capítulo [14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html)): una herramienta de inteligencia de negocios (BI, *Business Intelligence*) para los tableros de los directivos y un tablero propio pequeño para el ritmo del mes con su banda de proyección. **Valeria Saavedra**, la directora financiera de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), le escribe a **Tomás Quintero**: «Necesito mirar las ventas del mes desde el celular, en el trayecto a la oficina, sin instalar nada y sin pedir otra licencia. ¿Se puede?». Tomás ya sabe qué herramientas del mercado existen, y la del comité se elegirá tras la prueba de dos semanas. Pero esto es pequeño y urgente, y hay una manera de hacerlo que además enseña cómo funciona cualquier herramienta por dentro: **un tablero propio**, un solo archivo que el navegador abre y dibuja.

Todos los datos de este curso son **sintéticos**: la empresa, las personas y las cifras de Alimentos Ejemplo son inventadas para enseñar. *Este capítulo tiene código. Si no programas, lee el texto y usa los laboratorios: no tienes que escribir nada para entender qué hace cada pieza y qué cuesta mantenerla.*

## Por qué un tablero a mano: control total, cero costo y nada que instalar

Piensa en cocinar en casa y en pedir comida a domicilio. Pedir es rápido y el menú ya está pensado, pero comes lo que hay, pagas cada pedido y no ves cómo se hizo. Cocinar te da control de cada ingrediente, casi no cuesta, y a cambio lavas los platos: nadie los lava por ti.

> **Imagínalo así.** Una herramienta de inteligencia de negocios (*BI*, *Business Intelligence*) es el restaurante: carta amplia, cocina profesional y una cuenta al final. Un tablero propio es la cocina de tu casa: una sartén, tres ingredientes y la libertad de cambiar la receta. Para una comida sencilla alcanza y sobra; para una boda de doscientas personas, no.

Un tablero propio vive en una **página web**: un archivo que el **navegador** (*browser*, el programa con que abres páginas) sabe leer. Tiene cuatro ventajas concretas:

- **Control total.** Tú decides cada cifra, cada color y cada texto. Si el **semáforo** (*RAG status*, el color rojo, ámbar o verde, siempre con su texto) del capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html) debe decir «Atrasado» entre 95 % y 100 %, está escrito en una línea que puedes leer.
- **Cero costo.** No hay licencia por usuario ni servidor que pagar: el archivo puede vivir en una carpeta compartida o en un sitio de páginas estáticas.
- **Nada que instalar.** El lector solo necesita un navegador, que ya tiene en el celular y en el computador.
- **Se entiende.** Quien ha armado una tarjeta y un gráfico de ritmo con sus manos entiende qué hace «por dentro» Power BI, Tableau o Data Studio (antes Looker Studio) cuando le pones un filtro o una línea de meta.

También es la forma de los **artefactos** (*artifacts*) con que Tomás armó con Claude, una inteligencia artificial (**IA**, *artificial intelligence*), el tablero de noviembre (en el capítulo [6 de «Artefactos interactivos en Claude»](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html)): una página con HTML y JavaScript que la IA escribe y tú puedes leer. Aquí abres el capó: en lugar de pedir el archivo, entiendes qué tiene.

**Con qué se hace.** Con un editor de texto cualquiera y un navegador. Para dibujar los gráficos hay dos caminos: escribir el **SVG** (*Scalable Vector Graphics*, gráficos vectoriales escalables: dibujos descritos con texto) a mano, como en este capítulo, o usar una **biblioteca** (*library*) pública de gráficos, como Chart.js, D3, Apache ECharts, que ya trae ejes, leyendas y efectos al pasar el ratón. Más adelante se ve cuándo conviene cada una.

## Las tres piezas: datos en un archivo CSV o JSON, HTML para la estructura y JavaScript para dibujar

Cualquier tablero propio, del más sencillo al más grande, tiene tres piezas:

1. **Los datos.** Un archivo **CSV** (*Comma-Separated Values*, valores separados por comas: una fila por línea y las columnas separadas por comas) o **JSON** (*JavaScript Object Notation*, un formato de texto para listas y objetos). Es lo que el almacén de datos entrega ya limpio (capítulo [13](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html)).
2. **La estructura.** **HTML** (*HyperText Markup Language*, lenguaje de marcado de hipertexto), que dice qué hay en la página: un título, un espacio para la tarjeta, un espacio para el gráfico y un pie. Su aspecto lo da **CSS** (*Cascading Style Sheets*, hojas de estilo en cascada): colores, tamaños y márgenes.
3. **El dibujo.** **JavaScript**, el lenguaje de programación que corre dentro del navegador. Lee los datos, hace las cuentas del capítulo [3](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html) y llena los espacios de la estructura con tarjetas y gráficos.

*Diagrama: **Las tres piezas de un tablero propio.** A la izquierda, el archivo de datos (`ventas-noviembre-2026.csv`, 90 filas: 30 días por 3 regiones). En el centro, el navegador con sus tres piezas: HTML con los espacios `tarjeta`, `grafico` y `pie`; CSS con colores y tamaños; JavaScript que lee, calcula y dibuja. A la derecha, la pantalla: una tarjeta de avance y un gráfico de ritmo. Las flechas numeradas siguen el orden: 1 el navegador abre la página, 2 JavaScript pide los datos con `fetch`, 3 calcula avance, ritmo y proyección, 4 escribe la tarjeta y el gráfico en los espacios.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html#15-diagrama-1))

El orden en que ocurren las cosas es siempre el mismo. El navegador abre el HTML y dibuja los espacios vacíos; el JavaScript pide los datos con una instrucción llamada `fetch` (*traer*), hace las cuentas y escribe el resultado dentro de los espacios. Si cambia el archivo de datos, cambia el tablero; no hay que tocar el dibujo.

Una advertencia práctica, porque es donde casi todos tropiezan: si abres el archivo con doble clic (la dirección empieza con `file://`), el navegador suele **bloquear** que una página lea otros archivos de tu computador, por seguridad. Hay tres salidas. La primera, pegar los datos dentro del propio archivo, como una lista en JavaScript: sirve para pocos datos. La segunda, leer los datos de una dirección web que lo permita: los archivos publicados de este curso se pueden leer desde cualquier página, y es lo que hace el tablero de este capítulo. La tercera, servir tu carpeta con un servidor local, que Python trae incluido:

```
# Windows
py -m http.server 8000

# macOS y Linux
python3 -m http.server 8000
```

Después abres `http://localhost:8000/tablero.html` en el navegador. Es un servidor solo para tu computador; se detiene con `Ctrl+C`.

## Una tarjeta de KPI con SVG, sin librerías

La **tarjeta de indicador** (*KPI card*, *Key Performance Indicator*, indicador clave de desempeño) del capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html) es un rectángulo con cuatro cosas: qué es, cuánto vale, contra qué se compara y el estado, en texto. En SVG, cada una es una línea. Una función de JavaScript recibe esos cuatro datos y devuelve el dibujo:

```
function tarjeta(titulo, valor, detalle, estado, color) {
  return `<svg viewBox="0 0 300 130" role="img"
      aria-label="${titulo}: ${valor}. ${detalle}. Estado: ${estado}.">
    <rect x="2" y="2" width="296" height="126" rx="10" fill="none" stroke="${color}" stroke-width="4"/>
    <text x="16" y="28" class="rot">${titulo}</text>
    <text x="16" y="70" class="valor">${valor}</text>
    <text x="16" y="94" class="cmp">${detalle}</text>
    <text x="16" y="116" class="est" fill="${color}">${estado}</text>
  </svg>`;
}
```

Las coordenadas de un SVG son como las de una hoja cuadriculada: `viewBox="0 0 300 130"` dice que el dibujo mide 300 de ancho por 130 de alto en unidades propias, y el navegador lo estira o encoge al ancho disponible. `x` es la distancia desde la izquierda y `y` desde arriba (al revés que en un gráfico de matemáticas). El `rect` es el borde, que toma el color del estado; cada `text` es una línea de texto.

*Diagrama: **Anatomía de la tarjeta en código.** La tarjeta de avance al día 18 (US$4,93 M, 96,6 %, «Atrasado») con cinco llamadas, cada una con la línea de código que la produce: el borde de color es el `rect` con `stroke`; el rótulo, el valor y el detalle son tres `text`; el estado es un `text` con el color del semáforo; y el `aria-label` de la etiqueta `svg` es la frase que leerá un lector de pantalla. Debajo, la regla del estado: avance de 100 % o más, «En ritmo»; de 95 % a menos de 100 %, «Atrasado»; menos de 95 %, «En riesgo».* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html#15-diagrama-2))

Dos detalles que parecen menores y no lo son. El primero: el **estado va en texto además del color** (capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html)): quien no distingue el ámbar del rojo lee «Atrasado». El segundo: el `aria-label` (*etiqueta accesible*) repite en una frase lo que la tarjeta muestra, para quien usa un lector de pantalla; sin él, el dibujo es mudo.

El color del estado sale de una cuenta que ya conoces: el avance es lo acumulado entre la **meta prorrateada** (*prorated target*, la parte de la meta que corresponde a los días transcurridos), y el semáforo del curso lo traduce:

```
const avance = llevado / prorrateada;
const estado = avance >= 1 ? "En ritmo" : avance >= 0.95 ? "Atrasado" : "En riesgo";
const color = avance >= 1 ? "#1b6e4a" : avance >= 0.95 ? "#a85b00" : "#b3261e";
```

Con los datos al 18 de noviembre, `avance` vale 4.926.720 ÷ 5.100.000 = 0,966: «Atrasado», en ámbar. La línea de `color` es la que decide el color de la tarjeta; si la cambias, cambias lo que ve Valeria. (Los tres colores se eligieron con un contraste de al menos 4,5 a 1 sobre blanco; más abajo, en la sección de accesibilidad, se explica por qué.)

## Un gráfico de avance contra la meta y su proyección, con una librería pública o con SVG

El gráfico de ritmo del capítulo [3](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html) tiene tres líneas: la **meta prorrateada** (la recta que sube de 0 a US$8,5 M en 30 días), el **acumulado** (lo vendido hasta el día 18) y la **proyección al cierre** (*end-of-period projection*: la línea punteada que sigue con el ritmo de ejecución, 4,93 M ÷ 18 = US$274 mil por día, hasta US$8,21 M el día 30). La **banda** de incertidumbre alrededor de esa línea, que el capítulo [14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html) pidió para este tablero, no se calcula aquí: sus límites vienen del capítulo [9](https://aaramirez.github.io/tableros-de-indicadores/09-intervalos-y-escenarios.html) (intervalos y escenarios), y se agrega con dos `polyline` más, una para el límite inferior y otra para el superior, dibujadas con las mismas funciones `X` e `Y`.

Lo único difícil de dibujar un gráfico a mano es pasar de las unidades de los datos a las unidades de la pantalla, y se resuelve con dos funciones:

```
const X = d => 50 + d * 18;            // día 0 a 30  ->  píxel 50 a 590
const Y = v => 220 - v / 9e6 * 200;    // dólares     ->  píxel (0 abajo, 9 M arriba)
```

`X` convierte el día (0 a 30) en un punto horizontal (50 a 590) y `Y` convierte dólares (0 a 9 millones) en un punto vertical, que se mide **hacia abajo**: por eso se resta de 220, la altura del eje. Con ellas, cualquier punto se dibuja: el acumulado del día 18 (US$4.926.720) cae en `X(18) = 374` e `Y = 110,5`; el final de la meta (30 días, US$8,5 M) cae en `X = 590`, `Y = 31,1`.

*Diagrama: **De los datos a los píxeles.** Un gráfico de ritmo con sus ejes: horizontal, el día del mes (de 0 en el píxel 50 a 30 en el píxel 590, es decir, 18 píxeles por día); vertical, los dólares (de 0 en el píxel 220 a 9 millones en el píxel 20). Tres puntos rotulados con sus coordenadas: el acumulado del día 18, `X(18) = 374` e `Y(4.926.720) = 110,5`; la meta del día 30, `X(30) = 590` e `Y(8.500.000) = 31,1`; y la proyección del día 30, `Y(8.211.200) = 37,5`. Las fórmulas de `X` e `Y` van al pie.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html#15-diagrama-3))

Con las dos funciones, cada línea es un `polyline` (una poligonal: una lista de puntos unidos por segmentos) y cada rótulo, un `text`. El gráfico completo está en la práctica de más abajo; sale así de corto porque **dibujar un gráfico es, al final, convertir números en posiciones**.

La alternativa es una **biblioteca** de gráficos. Con Chart.js, que dibuja sobre un lienzo `canvas` de HTML, las mismas tres líneas se piden así:

```
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<canvas id="ritmo" role="img" aria-label="Ventas acumuladas contra la meta prorrateada y la proyección"></canvas>
<script>
  const dias = Array.from({length: 31}, (_, d) => d);
  new Chart(document.getElementById("ritmo"), {
    type: "line",
    data: { labels: dias, datasets: [
      { label: "Meta prorrateada", data: dias.map(d => 8500000 * d / 30), borderDash: [6, 4], pointRadius: 0 },
      { label: "Acumulado", data: acum, pointRadius: 0 },
      { label: "Proyección", data: dias.map(d => d >= 18 ? (acum[17] / 18) * d : null), borderDash: [2, 4], pointRadius: 0 }
    ] }
  });
</script>
```

La biblioteca pone ejes, leyenda, cuadrícula y un mensaje al pasar el ratón por un punto. A cambio, dependes de un archivo ajeno que se descarga de internet cada vez, y su dibujo es una imagen: para un lector de pantalla hay que describirla tú (la documentación de Chart.js lo dice: el contenido del `canvas` no es accesible y hay que añadirle atributos **ARIA**, *Accessible Rich Internet Applications*, un conjunto de atributos de accesibilidad, o contenido alternativo). La regla práctica: **SVG a mano** cuando el gráfico es pequeño y a medida (una tarjeta, un gráfico de ritmo, un **gráfico de bala**, *bullet chart*); **una biblioteca** cuando necesitas muchos tipos de gráfico, mensajes al pasar el ratón o miles de puntos.

> **En la práctica.** Los equipos que mantienen tableros propios suelen escribir el gráfico en una función aparte, `grafico(datos)`, que recibe los datos y devuelve el dibujo, sin leer nada de la página. Así se prueba con cualquier serie de ejemplo y se puede reutilizar para otro indicador: el de ritmo de Tomás sirve igual para ventas, para pedidos o para cajas despachadas. El dibujo no sabe de qué es la serie.

### Práctica (en el navegador): Abre un editor en el navegador y arma un tablero mínimo con los datos del curso

Vas a pegar un tablero de una tarjeta y un gráfico, con el CSV publicado de noviembre de 2026 (sintético), en un editor de código en línea, y vas a cambiar los datos. Usa [JSFiddle](https://jsfiddle.net/), que tiene cuatro paneles: HTML, CSS, JavaScript y el resultado. Si el sitio te pide una cuenta, no la crees: usa la alternativa de abajo.

1. En el panel **HTML** pega:

```
<h1>Ventas · noviembre 2026 <small>(datos sintéticos)</small></h1>
<div id="tarjeta"></div>
<div id="grafico"></div>
<p id="pie">Cargando datos…</p>
```

2. En el panel **CSS** pega:

```
body { font-family: system-ui, sans-serif; margin: 16px; max-width: 640px; color: #222; background: #fff; }
h1 { font-size: 1.2rem; margin: 0 0 12px; }
small { font-weight: 400; color: #555; }
svg { width: 100%; height: auto; display: block; margin-bottom: 12px; }
#tarjeta svg { max-width: 320px; }
.rot, .cmp, .eje { fill: #555; }
.rot { font-size: 14px; }
.cmp { font-size: 14px; }
.eje { font-size: 17px; }
.valor { font-size: 34px; font-weight: 700; fill: #222; }
.est { font-size: 18px; font-weight: 700; }
#pie { font-size: 13px; color: #555; }
```

3. En el panel **JavaScript** pega y pulsa **Run** (ejecutar):

```
const URL_DATOS = "https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-noviembre-2026.csv";
const META = 8500000;   // meta del mes, en dólares
const DIAS_MES = 30;    // días corridos del mes
const DIA = 18;         // día de corte: cambia este número

const M = v => (v / 1e6).toFixed(2).replace(".", ",") + " M";
const PCT = v => (v * 100).toFixed(1).replace(".", ",") + " %";

function tarjeta(titulo, valor, detalle, estado, color) {
  return `<svg viewBox="0 0 300 130" role="img"
      aria-label="${titulo}: ${valor}. ${detalle}. Estado: ${estado}.">
    <rect x="2" y="2" width="296" height="126" rx="10" fill="none" stroke="${color}" stroke-width="4"/>
    <text x="16" y="28" class="rot">${titulo}</text>
    <text x="16" y="70" class="valor">${valor}</text>
    <text x="16" y="94" class="cmp">${detalle}</text>
    <text x="16" y="116" class="est" fill="${color}">${estado}</text>
  </svg>`;
}

function grafico(acum) {
  const X = d => 50 + d * 18;            // día 0 a 30  ->  píxel 50 a 590
  const Y = v => 220 - v / 9e6 * 200;    // dólares     ->  píxel (0 abajo, 9 M arriba)
  const ritmo = acum[DIA - 1] / DIA;
  const linea = (puntos, estilo) => `<polyline fill="none" ${estilo}
      points="${puntos.map(p => X(p[0]).toFixed(1) + "," + Y(p[1]).toFixed(1)).join(" ")}"/>`;
  const real = [[0, 0]].concat(acum.slice(0, DIA).map((v, i) => [i + 1, v]));
  let s = `<svg viewBox="0 0 600 256" role="img"
      aria-label="Ventas acumuladas hasta el día ${DIA}: ${M(acum[DIA - 1])}. Meta del mes: ${M(META)}. Proyección al cierre: ${M(ritmo * DIAS_MES)}.">`;
  [0, 3e6, 6e6, 9e6].forEach(v => {
    s += `<line x1="50" x2="590" y1="${Y(v)}" y2="${Y(v)}" stroke="#ddd"/>`;
    s += `<text x="44" y="${Y(v) + 6}" text-anchor="end" class="eje">${v / 1e6}</text>`;
  });
  s += linea([[0, 0], [DIAS_MES, META]], 'stroke="#555" stroke-width="2" stroke-dasharray="6 4"');
  s += linea(real, 'stroke="#2a4fd6" stroke-width="3"');
  s += linea([[DIA, acum[DIA - 1]], [DIAS_MES, ritmo * DIAS_MES]], 'stroke="#2a4fd6" stroke-width="2" stroke-dasharray="2 4"');
  s += `<text x="${X(DIAS_MES) - 4}" y="${Y(META) - 8}" text-anchor="end" class="eje">Meta ${M(META)}</text>`;
  s += `<text x="${X(DIA) - 6}" y="${Y(acum[DIA - 1]) - 8}" text-anchor="end" class="eje">Acumulado</text>`;
  s += `<text x="${X(DIAS_MES) - 4}" y="${Y(ritmo * DIAS_MES) + 66}" text-anchor="end" class="eje">Proyección ${M(ritmo * DIAS_MES)}</text>`;
  s += `<text x="50" y="246" class="eje">Día 0</text><text x="590" y="246" text-anchor="end" class="eje">Día 30</text><text x="50" y="14" class="eje">Millones de US$</text>`;
  return s + "</svg>";
}

fetch(URL_DATOS).then(r => r.text()).then(texto => {
  const porDia = Array(DIAS_MES).fill(0);
  texto.trim().split(/\r?\n/).slice(1).forEach(linea => {
    const [fecha, region, ventas] = linea.split(",");
    porDia[Number(fecha.slice(8, 10)) - 1] += Number(ventas);
  });
  let suma = 0;
  const acum = porDia.map(v => suma += v);

  const llevado = acum[DIA - 1];
  const prorrateada = META * DIA / DIAS_MES;
  const avance = llevado / prorrateada;
  const estado = avance >= 1 ? "En ritmo" : avance >= 0.95 ? "Atrasado" : "En riesgo";
  const color = avance >= 1 ? "#1b6e4a" : avance >= 0.95 ? "#a85b00" : "#b3261e";

  document.getElementById("tarjeta").innerHTML =
    tarjeta("Ventas acumuladas", "US$" + M(llevado),
            `Avance ${PCT(avance)} de la meta prorrateada`, estado, color);
  document.getElementById("grafico").innerHTML = grafico(acum);
  document.getElementById("pie").textContent =
    `Datos al ${DIA} de noviembre de 2026 · sintéticos · meta prorrateada US$${M(prorrateada)}`;
});
```

4. Cambia el número de `DIA = 18` a `DIA = 24` y pulsa Run otra vez. Luego cambia `META = 8500000` a `META = 7500000`.

*Alternativa sin editor en línea:* guarda el HTML, el CSS dentro de una etiqueta `<style>` y el JavaScript dentro de una etiqueta `<script>` en un archivo `tablero.html` y ábrelo en el navegador con doble clic. Los datos se leen de la dirección publicada del curso, que lo permite desde cualquier página.

Con `DIA = 18` deberías ver la tarjeta con US$4,93 M, 96,6 % y «Atrasado», y la proyección de 8,21 M del gráfico. Si no aparece nada, mira la consola del navegador (tecla F12): lo más común es un error de escritura al pegar.

**Qué observar:** qué línea de código cambia el color de la tarjeta al pasar la meta (la que calcula `color` a partir de `avance`); con la meta en 7.500.000 y `DIA = 18`, el avance pasa de 100 % y la tarjeta cambia a «En ritmo» y verde sin que toques otra línea. Observa también qué parte del dibujo sale del dato (la forma de la línea) y cuál de tus decisiones (el color, la frase «Atrasado»).

> **Laboratorio interactivo: Edita y mira**
>
> Un tablero pequeño con las ventas de noviembre de Alimentos Ejemplo. Cambia la meta, el día de corte y las ventas de un día, y mira cómo se actualizan las tarjetas, el ritmo y la proyección sin recargar la página. Después pulsa «Duplicar el día 9 por error» y mira cuánto se infla la proyección con un dato malo; es la razón por la que un tablero muestra su fecha de corte y alguien revisa los datos.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html#15-lab-2

## Filtros y comparaciones: la interacción que el lector controla

Hasta aquí el tablero es una foto. Un **filtro** (*filter*) lo vuelve una pregunta que el lector hace: «¿y el Norte?». Todo filtro sigue el mismo ciclo, que es la idea más importante de este capítulo: el lector elige, el navegador avisa con un **evento** (*event*, aquí `change`), el programa recalcula con los datos filtrados y vuelve a dibujar.

*Diagrama: **El ciclo de un filtro.** Cuatro estaciones en círculo: 1 el lector elige «Norte» en la lista de región; 2 el navegador dispara el evento `change`; 3 JavaScript recalcula: filtra las filas del CSV, suma por día, calcula avance, ritmo necesario y proyección, con la meta de la región (40 % de US$8,5 M = US$3,4 M); 4 JavaScript vuelve a escribir la tarjeta y el gráfico. Una flecha cierra el círculo hacia el paso 1: el lector puede elegir otra vez. Al centro, la frase «Los datos no se piden de nuevo: ya están en memoria».* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html#15-diagrama-4))

El código es una pequeña reorganización: las cuentas pasan a una función `pintar(region)` y el filtro la llama cada vez que cambia.

```
const parte = { Todas: 1, Norte: 0.40, Centro: 0.35, Sur: 0.25 };   // la parte de la meta de cada región

function pintar(region) {
  const porDia = Array(DIAS_MES).fill(0);
  filas.forEach(([fecha, reg, ventas]) => {
    if (region === "Todas" || reg === region) porDia[Number(fecha.slice(8, 10)) - 1] += Number(ventas);
  });
  const meta = META * parte[region];
  // ...las mismas cuentas de antes, con esta meta y estos días...
}

document.getElementById("region").addEventListener("change", e => pintar(e.target.value));
```

Dos cuidados al filtrar. El primero: **la meta se filtra junto con los datos**. Si el Norte vendió US$1,97 M y se compara con la meta de toda la empresa, el semáforo dice «En riesgo» por un error de comparación, no por un problema comercial; contra su parte de la meta (US$3,4 M × 18 ÷ 30 = US$2,04 M), el Norte lleva 96,6 %, igual que la empresa, porque en los datos sintéticos las tres regiones reparten sus ventas por igual. El segundo: **cada filtro agrega una pregunta que alguien tendrá que mantener**. Un tablero con cinco filtros combinables tiene decenas de vistas distintas, y ninguna se revisó. Con uno o dos filtros que de verdad usa quien decide, basta.

Las **comparaciones** son la otra interacción habitual: un botón que alterna entre «acumulado contra la meta» y «ventas por día», o entre «contra la meta» y «contra el mes anterior» (los cuatro puntos de comparación del capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html)). Se programan igual: un evento, un recálculo, un nuevo dibujo.

> **Laboratorio interactivo: Constructor de tableros**
>
> Arma el tablero de Tomás sobre un lienzo. Agrega piezas pulsando su botón o arrastrándolas, ordénalas con las flechas y mira, al mismo tiempo, la vista previa con las cifras del día 18 y el HTML que se genera. Pulsa «Armar el tablero de Tomás» para ver el tablero completo y después quita piezas una por una: la lectura te dice qué le falta a lo que queda. Agrega el filtro de región y elige el Sur.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html#15-lab-1

## Accesibilidad y versión para el móvil: texto alternativo, contraste y tamaños

Valeria abrirá el tablero en el celular, con una mano y a veces con sol en la pantalla. Cuatro ajustes lo hacen legible para ella y, de paso, para cualquier persona.

**Que se adapte al ancho.** La etiqueta `<meta name="viewport" content="width=device-width, initial-scale=1">` en el `<head>` le dice al celular que use el ancho real de la pantalla y no que finja un computador. Las reglas `svg { width: 100%; height: auto }` hacen que los dibujos se encojan hasta caber. Para las tarjetas, una cuadrícula que se acomoda sola: `display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr))` pone cuatro tarjetas en fila en un computador y dos por fila en un celular.

**El texto de un SVG se encoge con el dibujo.** Es la trampa de los gráficos a mano. Un gráfico con `viewBox="0 0 600 256"` que se muestra en un celular de 360 píxeles de ancho se reduce a 0,6 de su tamaño, y un texto de 11 unidades queda de 6,6 píxeles, ilegible. Por eso el gráfico de la práctica usa letra de 17 unidades: en el celular queda de unos 10 píxeles, y en el computador, algo más grande, que se tolera. Regla: mide el texto **ya reducido**, no el que escribes.

**Contraste y color.** Las pautas de accesibilidad web **WCAG** (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web), versión 2.2, piden un contraste de al menos 4,5 a 1 para el texto normal (criterio 1.4.3) y de 3 a 1 para las partes de un gráfico que hay que distinguir (1.4.11), y piden que el color no sea la única forma de dar un dato (1.4.1: de ahí el «Atrasado» escrito). Un verificador como el de WebAIM calcula el contraste entre dos colores; el ámbar `#b26a00` da 4,2 a 1 sobre blanco y no pasa, por eso la tarjeta usa `#a85b00`, que da 5,05 a 1.

**Tamaños para el dedo.** Un filtro que un pulgar no acierta es un filtro que no existe. WCAG 2.2 pide objetivos táctiles de al menos 24 por 24 píxeles (criterio 2.5.8); en los laboratorios de este capítulo los botones miden 44 píxeles de alto, que es la medida cómoda.

**Texto alternativo.** Cada gráfico lleva `role="img"` y un `aria-label` que dice **la conclusión** y no solo el tipo de gráfico: «Ventas acumuladas hasta el día 18: 4,93 millones. Meta del mes 8,50 millones. Proyección al cierre 8,21 millones». Quien no ve el gráfico recibe la misma lectura. Para datos más densos, la guía de imágenes complejas del W3C recomienda además dar los datos en una tabla; un `<details>` con la tabla de ventas por día cumple, y lo puede usar también quien quiere copiar los números.

Y una cortesía: `@media (prefers-color-scheme: dark)` permite que el tablero cambie a colores oscuros cuando el celular está en modo oscuro; se escribe una vez y se agradece de noche.

## Cuándo el tablero propio deja de alcanzar: usuarios, seguridad y mantenimiento

El tablero de Tomás funciona porque es **pequeño, de pocas personas y de datos que ya son públicos dentro del curso**. Deja de alcanzar cuando aparece alguna de estas señales, y conviene reconocerlas antes de que se vuelvan un problema:

| Señal | Por qué un archivo no alcanza | Qué hace falta |
|---|---|---|
| Lo usan más de unas pocas personas, con permisos distintos | Quien tiene el archivo ve todo lo que tiene | Control de acceso por persona y por región |
| Los datos son de la empresa y sensibles | Los datos viajan dentro del archivo o en una dirección que cualquiera puede abrir | Una conexión con permisos, una base de datos y registros de acceso |
| Los datos pasan de decenas de miles de filas | El navegador carga todo en la memoria del celular | Un almacén de datos que devuelva ya sumado lo que se pide |
| Los datos deben actualizarse solos cada noche | Un archivo no se carga solo | Una carga programada (capítulo [13](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html)) |
| Otras áreas empiezan a copiar el archivo y a cambiarle una fórmula | Cada copia calcula distinto: «dos tableros, dos cifras» | Una capa de definiciones única |
| Tomás cambia de puesto | Nadie más sabe cómo funciona | Dueño, documentación y un lugar donde vive el código |

*Diagrama: **¿Sigue alcanzando el tablero propio?** Seis preguntas en cascada, cada una con su respuesta: ¿lo usan pocas personas?, ¿los datos son públicos o sintéticos?, ¿caben en el navegador?, ¿se actualizan a mano sin problema?, ¿hay una sola copia?, ¿hay quién lo mantenga? Si las seis son «sí», el camino es «tablero propio». Si alguna es «no», el camino es «herramienta de BI o capa de datos», con la razón al lado: permisos, seguridad, volumen, carga automática, definición única o mantenimiento. Una flecha de retorno: el tablero propio sirve de prototipo para pedirle el definitivo al equipo de BI.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html#15-diagrama-5))

La más peligrosa de las seis es la segunda, y se comete sin mala intención. Alguien arma un tablero con cifras reales, lo sube a una dirección que «nadie conoce» y descubre meses después que cualquiera con el enlace puede verlo. Un archivo que el navegador abre es un archivo que el navegador **muestra a todos**, incluido el código y los datos: no hay forma de esconder un dato en una página y aun así mostrarlo. Por eso los datos de este curso son sintéticos y por eso un tablero con cifras reales va detrás de los permisos de la empresa.

La respuesta de Tomás para Valeria es doble: el archivo de hoy, que ella abre desde el celular con datos sintéticos de ensayo, y una nota para el comité: cuando el tablero tenga cifras reales, pasa a la herramienta que se elija en el capítulo [14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html), con el archivo como prototipo. Es el mismo camino que recorre un artefacto de IA, y está en el capítulo [6 de «Artefactos interactivos en Claude»](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html).

### La lista de Tomás antes de compartir el archivo

Antes de mandarle el enlace a Valeria, Tomás repasa cinco puntos, los mismos de cualquier tablero propio:

1. **Dueño y fecha.** El pie dice la fecha de corte, con la misma forma que los demás tableros («Datos al 30-11-2026, 02:00» con el mes completo; en el ejemplo de la práctica, con `DIA = 18`, el pie dice «Datos al 18 de noviembre de 2026» porque usa ese corte) y el archivo dice quién lo mantiene.
2. **Las cuentas a la vista.** Un texto «Cómo se calcula» con las fórmulas de las tarjetas, como en el tablero de «Artefactos».
3. **Se lee en el celular.** Lo abrió en un celular y en un ancho de 390 píxeles, sin desplazarse de lado.
4. **Se lee sin color.** Lo miró en escala de grises: «Atrasado» sigue ahí.
5. **Un solo dibujo, una sola definición.** El semáforo vive en una línea, no en tres copias.

> **En la práctica.** Un equipo pequeño de finanzas arma un tablero de caja en una hoja de cálculo; con el tiempo lo copian en otras tres hojas y cada una calcula el saldo con una fórmula un poco distinta. Cuando el saldo del jefe y el de tesorería no coinciden, nadie sabe cuál es el bueno. El tablero propio tiene la misma tentación: es tan fácil copiar el archivo que se copia. La costumbre que lo evita es de una línea: el código vive en un solo lugar (una carpeta compartida con historial de cambios), y lo que se envía es el enlace, no el archivo.

La idea clave: **Un tablero propio es un archivo con tres piezas, datos, estructura y dibujo; entender eso quita el misterio a cualquier herramienta.**

### Pruébate

- **¿Cuáles son las tres piezas de un tablero propio y qué hace cada una?**
  Respuesta: Los datos (un CSV o JSON), la estructura (HTML, con su aspecto en CSS) y el dibujo (JavaScript, que lee los datos, calcula y escribe las tarjetas y los gráficos).
- **La función `X` convierte el día (0 a 30) en píxeles de 50 a 590. ¿Dónde cae el día 18?**
  Respuesta: En 50 + 18 × 18 = 374. Cada día ocupa 18 píxeles (540 ÷ 30).
- **¿Por qué el estado de la tarjeta dice «Atrasado» además de ir en ámbar?**
  Respuesta: Porque el color no lo ve toda la gente y no dice qué pasa; el texto es la conclusión (las pautas WCAG piden que el color no sea la única forma de dar la información).
- **Un gráfico SVG con `viewBox` de 600 unidades se ve en un celular de 360 píxeles. ¿Qué tamaño tiene un texto de 11 unidades?**
  Respuesta: 11 × 360 ÷ 600 = 6,6 píxeles: ilegible. Hay que escribir el texto más grande dentro del dibujo.
- **Un tablero con cifras reales de clientes, ¿puede subirse a una dirección que «nadie conoce»?**
  Respuesta: No. Quien tenga el enlace ve los datos y el código. Un dato que el navegador muestra es un dato que el navegador entrega.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **DOM** (*Document Object Model*) y cómo lo usa JavaScript para escribir una tarjeta dentro de un espacio vacío de la página?
   Pista: busca «DOM qué es getElementById».
2. ¿Qué es **CORS** (*Cross-Origin Resource Sharing*) y qué debe decir un servidor para que cualquier página pueda leer sus archivos, como los datos del curso?
   Pista: busca «CORS qué es Access-Control-Allow-Origin».
3. ¿Por qué el navegador bloquea que una página abierta desde un archivo lea otros archivos de tu computador?
   Pista: busca «política del mismo origen same-origin policy».
4. ¿Cómo se calcula el contraste de 4,5 a 1 entre dos colores?
   Pista: busca «WCAG contrast ratio relative luminance».
5. ¿Qué es una **CDN** (*Content Delivery Network*) y qué riesgos tiene cargar una biblioteca desde una dirección ajena, como `cdn.jsdelivr.net`?
   Pista: busca «CDN qué es» y «subresource integrity».

### Para saber más

- [Artefactos interactivos en Claude: el tablero de noviembre hecho con Claude](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html) · curso hermano
- [MDN: SVG, gráficos vectoriales escalables](https://developer.mozilla.org/es/docs/Web/SVG) · documentación
- [MDN: usar la API Fetch (inglés)](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) · documentación
- [Chart.js: accesibilidad (inglés)](https://www.chartjs.org/docs/latest/general/accessibility.html) · documentación
- [W3C: criterio 2.5.8, tamaño del objetivo, mínimo (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) · norma
- [W3C: imágenes complejas, tutorial de accesibilidad (inglés)](https://www.w3.org/WAI/tutorials/images/complex/) · guía
- [WebAIM: verificador de contraste (inglés)](https://webaim.org/resources/contrastchecker/) · herramienta
- [Anatomía de una página web: accesibilidad](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) · curso hermano
