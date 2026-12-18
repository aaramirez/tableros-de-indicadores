# Tableros de indicadores: ritmo, tendencia y proyección

> Cómo se construye un tablero de indicadores que se entiende de un vistazo: los tipos de tablero (estratégico, táctico, operativo y analítico), cómo se ve un indicador contra su meta y contra su historia, el ritmo (avance contra la meta prorrateada, run rate y ritmo necesario), la tendencia (medias móviles, descomposición, gráficos de control), la proyección con intervalos y escenarios, el diseño visual (Few, Tufte), el camino del dato al tablero, las herramientas del mercado, un tablero propio en HTML y JavaScript y el apoyo de la IA.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/tableros-de-indicadores/

---

# Tabla de contenido

*Los 16 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/temario.html.

## Parte 1 · Ver un indicador

Para qué sirve un tablero, a quién le habla y cómo se muestra un indicador con su meta y su historia.

### 01. Para qué sirve un tablero y a quién le habla

El tablero del auto como modelo: los cuatro tipos de tablero, quién los mira, cada cuánto y qué decisión sostienen.

- El tablero del auto: velocidad, combustible y una luz que avisa, sin explicar el motor
- Una pregunta, una decisión: un tablero que no mueve ninguna decisión es decoración
- Estratégico: pocos indicadores, la mirada del director general, cada mes o trimestre
- Táctico y operativo: el gerente de área cada semana, la planta o el centro de atención en tiempo casi real
- Analítico: el tablero para explorar, filtrar y descubrir, que no se mira cada día
- Los errores clásicos: un tablero para todos, cien indicadores en una pantalla y números sin contexto
- Alimentos Ejemplo: los cuatro tableros que Tomás Quintero tiene en la lista de pendientes

**Laboratorios**

- ¿Quién mira qué?: elige un rol (director general, gerente comercial, jefe de planta, analista) y mira qué tipo de tablero, cuántos indicadores y qué frecuencia le corresponden
- Cien indicadores contra siete: pasa de una pantalla llena a una con lo esencial y mide cuánto tardas en responder cómo vamos

**Prácticas**

- Abre en el navegador el tablero público de demostración de Grafana (Grafana Play) y clasifica tres tableros como estratégico, táctico, operativo o analítico. Qué observar: qué te dice cada uno sin que lo expliquen y qué pregunta intenta responder

**La idea clave:** Un tablero se diseña desde la decisión que sostiene y la persona que decide, no desde los datos que hay.

### 02. Ver un indicador: valor, meta, periodo anterior y año pasado

Los cuatro puntos de comparación que dan sentido a una cifra y los gráficos pequeños con que se muestran: tarjeta de KPI, sparkline, bullet chart y semáforo.

- Una cifra sola no dice nada: contra la meta, contra el mes pasado y contra el mismo mes del año pasado
- Variación absoluta y porcentual, y los puntos porcentuales cuando el indicador ya es un porcentaje
- La tarjeta de KPI (*Key Performance Indicator*, indicador clave de desempeño): valor, comparación y flecha, sin adornos
- *Sparkline*: la línea mínima que muestra la historia dentro de la tarjeta
- *Bullet chart* (gráfico de bala): la alternativa honesta al velocímetro
- Semáforos bien hechos: umbrales acordados, indicadores que se quieren subir y los que se quieren bajar, y qué hacer con el amarillo
- Interanual contra mes anterior: cuándo cada comparación engaña

**Laboratorios**

- Tarjeta de KPI: cambia el valor, la meta y las comparaciones de las ventas de Alimentos Ejemplo y mira cómo cambian la flecha, el color y el texto
- Semáforo con umbrales: mueve los umbrales verde y rojo de tres indicadores (uno que sube y dos que bajan) y mira cuántos cambian de color con el mismo dato
- Velocímetro contra bullet chart: el mismo indicador en los dos; mira cuál lees más rápido y cuál deja ver la meta y el rango

**Prácticas**

- Con pandas y matplotlib, dibuja una tarjeta de KPI con sparkline para las ventas mensuales sintéticas de Alimentos Ejemplo. Qué observar: qué comparación (meta, mes anterior o año pasado) cambia más tu lectura del mismo dato

**La idea clave:** Un indicador se lee contra algo: la meta, su pasado reciente y el mismo periodo del año anterior; sin comparación es solo una cifra.

## Parte 2 · El ritmo

Saber no solo cuánto llevo, sino si voy al paso que necesito para llegar a la meta del mes y del año.

### 03. Avance contra la meta prorrateada, run rate y ritmo necesario

Cómo se lee el avance acumulado de un mes o de un año contra la meta repartida en el tiempo, qué ritmo llevo y qué ritmo necesito para cumplir.

- La maratón: no basta saber cuántos kilómetros llevas, importa a qué paso vas y cuántos faltan
- El avance acumulado y la meta prorrateada: dónde debería ir hoy
- *Run rate* (ritmo de ejecución): lo que llevo dividido entre lo que ha pasado, proyectado al total
- El ritmo necesario: lo que falta dividido entre el tiempo que queda
- Brecha de ritmo: la distancia entre el que llevo y el que necesito, y la señal para actuar
- El gráfico de avance acumulado contra la línea de meta y la lectura de un vistazo
- Ventas de Alimentos Ejemplo al día 18: el caso de Valeria Saavedra y la pregunta de si se llega al mes

**Laboratorios**

- Avance del mes: mueve la fecha de corte y las ventas acumuladas de Alimentos Ejemplo y mira el avance, el run rate y el ritmo necesario
- ¿Llego o no llego?: cambia la meta y el ritmo diario y mira dónde se cruzan las líneas y cuántos días de ventaja o de atraso quedan

**Prácticas**

- Con pandas, calcula el avance acumulado, el run rate y el ritmo necesario de un mes con ventas diarias sintéticas, y grafica el acumulado contra la meta. Qué observar: el día del mes en que el ritmo necesario supera lo que el equipo ha vendido nunca en un día

**La idea clave:** El ritmo necesario avisa antes que el resultado: cuando supera lo que el equipo puede dar, el mes ya se decidió aunque no haya terminado.

### 04. Días hábiles, estacionalidad y pronóstico de cierre

Por qué repartir la meta en partes iguales por día miente, cómo usar el calendario y la estacionalidad, y cómo pronosticar el cierre del mes y del año.

- Un día no es un día: hábiles, feriados, fines de semana y quincenas de pago
- Meta prorrateada por días hábiles y por perfil histórico, no por días corridos
- Estacionalidad del calendario: la semana del mes, el fin de mes y la temporada del año
- Pronóstico de cierre del mes: lo que llevo más lo que suelo vender en los días que faltan
- Pronóstico de cierre del año: acumulado, estacionalidad restante y riesgo
- El aviso temprano: cuándo se vuelve útil el pronóstico y cuándo es demasiado pronto para creerlo
- Cumplimiento esperado: cómo se muestra el pronóstico junto a la meta sin confundirlo con un hecho

**Laboratorios**

- Calendario de metas: elige feriados, fines de semana y perfil de ventas y mira cómo se reparte la meta del mes y cuánto cambia el avance esperado a hoy
- Cierre del mes: mueve la fecha de corte y compara el pronóstico por run rate simple con el pronóstico por perfil histórico de Alimentos Ejemplo
- Cierre del año: ajusta la estacionalidad de la temporada alta y mira cuánto cambia el pronóstico de diciembre y de todo el año

**Prácticas**

- Con pandas, arma el calendario de días hábiles de un mes y compara la meta prorrateada por días corridos con la prorrateada por perfil histórico. Qué observar: en qué fecha del mes la diferencia entre las dos es mayor

**La idea clave:** Una meta repartida parejo por día castiga o premia al calendario: el ritmo se mide contra el perfil esperado, no contra el promedio.

## Parte 3 · Tendencia y proyección

Distinguir una señal del ruido, ver la tendencia y proyectar hacia adelante con la incertidumbre a la vista.

### 05. Medias móviles y descomposición: tendencia, estacionalidad y ruido

Cómo suavizar una serie para ver la tendencia y cómo separar una serie en sus tres capas, sin entrar todavía en la matemática de fondo.

- Una serie es una mezcla: lo que sube, lo que se repite y lo que es puro azar
- Media móvil simple: promediar la ventana de los últimos periodos y el costo de suavizar, que es el rezago
- Media móvil exponencial: dar más peso a lo reciente
- La ventana: demasiado corta deja el ruido, demasiado larga llega tarde
- Descomposición (*decomposition*): tendencia, estacionalidad y residuo
- Desestacionalizar: comparar enero con diciembre sin que la temporada confunda
- Lo que no se debe leer de una media móvil, y dónde está el fondo: «Series de tiempo»

**Laboratorios**

- Media móvil: mueve el tamaño de la ventana sobre las ventas semanales de Alimentos Ejemplo y mira cuánto se suaviza y cuánto se atrasa la línea
- Descomposición: separa la serie en tendencia, estacionalidad y residuo, apaga una capa y mira lo que queda
- Ruido contra señal: sube el ruido de una serie con una tendencia real y mira desde cuándo dejas de verla a simple vista

**Prácticas**

- Con pandas, calcula la media móvil de 4 y de 13 semanas de las ventas sintéticas y descompón la serie con la función de descomposición clásica de statsmodels. Qué observar: qué ventana alcanza a ver la caída de agosto y cuántas semanas tarda en mostrarla

**La idea clave:** Suavizar ayuda a ver la tendencia, pero cada suavizado se paga con retraso: elige la ventana según la decisión, no según el gusto.

### 06. Señal o ruido: gráficos de control

Cómo saber si el último dato es una variación normal o algo que cambió de verdad, con el gráfico de control de Shewhart.

- El pulso del paciente: variar es normal, lo grave es salirse de lo habitual
- Causa común y causa especial: la idea de Walter Shewhart y W. Edwards Deming
- El gráfico de control: línea central y límites a tres desviaciones
- Reglas de señal: un punto fuera, una racha de ocho del mismo lado, una tendencia sostenida
- Calcular los límites sin que la propia señal los estire: fase de referencia y recálculo
- Gráfico de valores individuales y de rangos móviles para indicadores de negocio
- No reaccionar al ruido: el costo de explicar cada subida y cada bajada

**Laboratorios**

- Gráfico de control: sube el ruido y mira cuántos puntos salen de los límites sin que nada haya cambiado de verdad
- Detector de señales: activa o desactiva cada regla de señal sobre el mismo indicador y mira cuántas alarmas falsas y cuántos cambios reales detecta cada combinación
- ¿Se movió el proceso?: inserta un salto en las devoluciones de Alimentos Ejemplo y mira cuántas semanas tarda el gráfico en avisar

**Prácticas**

- Con pandas y matplotlib, dibuja un gráfico de control de valores individuales sobre las devoluciones semanales sintéticas. Qué observar: qué semanas son señal y cuáles solo habrían provocado una reunión innecesaria

**La idea clave:** Antes de explicar un cambio hay que preguntar si es un cambio: la mayoría de las variaciones de un tablero son ruido.

### 07. Cambio de nivel frente a cambio de pendiente

Dos formas de cambiar de una serie, un escalón o un giro de la inclinación, por qué se confunden y cómo se detectan.

- Un salto y un giro: la diferencia entre subir de golpe y empezar a subir más rápido
- Cambio de nivel: un precio nuevo, un cliente grande que se va, una fábrica que para
- Cambio de pendiente: la tendencia que se acelera o se frena y que nadie ve a tiempo
- Cómo se ven en el gráfico de control, en la media móvil y en la proyección
- Punto de cambio (*change point*): buscar cuándo cambió el comportamiento
- Eventos, promociones y atípicos (*outliers*): cuándo un dato raro no es un cambio
- Qué hacer cuando cambió el régimen: reiniciar la base de la proyección

**Laboratorios**

- Escalón o giro: mueve la fecha, el tamaño del salto y la nueva inclinación de una serie y mira cómo reaccionan la media móvil y la proyección lineal
- Buscador de cambios: arrastra el punto de corte sobre la serie de clientes activos y mira cuánto mejora el ajuste de dos rectas frente a una

**Prácticas**

- Con pandas, ajusta una recta a la serie completa y dos rectas separadas por un punto de corte en una serie con un cambio de pendiente. Qué observar: cuánto se equivoca la proyección de la recta única en el último trimestre

**La idea clave:** Un cambio de nivel pide corregir la base; un cambio de pendiente pide corregir el rumbo: confundirlos lleva a la acción equivocada.

### 08. Proyectar: la recta, el suavizado exponencial y Holt-Winters

Los métodos de proyección más usados en un tablero, qué supone cada uno y cuándo se rompe.

- Proyectar no es adivinar: es prolongar lo que la serie ha hecho bajo supuestos explícitos
- La proyección lineal: la recta de tendencia y su ingenuidad
- El método ingenuo y el ingenuo estacional: la vara con que se mide cualquier modelo
- Suavizado exponencial simple y de Holt: nivel y tendencia que se actualizan con cada dato
- Holt-Winters: nivel, tendencia y estacionalidad, aditivo y multiplicativo
- Medir el error de una proyección: MAE (*Mean Absolute Error*, error absoluto medio), MAPE (*Mean Absolute Percentage Error*, error porcentual absoluto medio) y la prueba con datos que el modelo no vio
- Cuándo no proyectar: poca historia, cambios de régimen y eventos únicos; el fondo, en «Series de tiempo»

**Laboratorios**

- Recta contra Holt-Winters: elige el método sobre las ventas de Alimentos Ejemplo con temporada y mira hasta dónde llega cada uno
- Perillas del suavizado: mueve los parámetros de nivel, de tendencia y de estacionalidad y mira cómo cambian el ajuste y la proyección
- Prueba hacia atrás: corta la serie en una fecha, proyecta y compara con lo que pasó de verdad; mira el error de cada método

**Prácticas**

- Con pandas y statsmodels, ajusta una recta y un Holt-Winters a 36 meses sintéticos y proyecta 6 meses; compara con los 6 meses reservados. Qué observar: qué método gana, por cuánto y en qué meses se equivoca más

**La idea clave:** El mejor método de proyección es el que mejor predice datos que no vio, no el que mejor se ajusta al pasado.

### 09. Intervalos de predicción y escenarios: por qué una proyección sin intervalo engaña

Cómo mostrar la incertidumbre de una proyección con bandas y con escenarios, y cómo se comunica sin asustar ni dar falsa seguridad.

- El cono del pronóstico del huracán: la trayectoria más probable y la zona donde puede ir
- Intervalo de predicción: lo que sí significa un 80 % o un 95 % y lo que no
- Por qué la banda se abre con el horizonte
- La línea sola engaña: el caso de la meta que cae dentro de la banda
- Escenarios: optimista, base y pesimista, con supuestos escritos
- Probabilidad de cumplir la meta: pasar de un sí o no a una cifra honesta
- Cómo mostrar y cómo hablar de la incertidumbre ante la gerencia de Alimentos Ejemplo

**Laboratorios**

- Banda de predicción: abre y cierra el nivel de confianza (80, 90, 95 %) y mira cuánto se ensancha el intervalo y qué parte de la meta queda dentro
- Escenarios: cambia el supuesto de precio, volumen y mezcla y mira cómo se abren las tres trayectorias y la probabilidad de cumplir la meta
- Línea contra cono: la misma proyección dibujada de las dos formas; adivina el cierre antes de ver el intervalo y compara

**Prácticas**

- Con pandas, statsmodels y matplotlib, grafica la proyección de ventas del año con su intervalo al 80 y al 95 %, y calcula la probabilidad de superar la meta. Qué observar: en qué mes la meta deja de estar fuera de la banda

**La idea clave:** Una proyección sin intervalo es una promesa que nadie puede cumplir: la incertidumbre es parte del dato y debe verse.

## Parte 4 · Diseño de un tablero

Cómo se diseña para que se entienda rápido: lo que enseñan Few y Tufte, la jerarquía, el gráfico correcto, el color con propósito y lo que nunca se debe hacer.

### 10. Principios de diseño: Few, Tufte y la relación datos-tinta

Los autores que fundaron la visualización de datos para negocios y las ideas que sirven de regla: menos adorno, más información, jerarquía clara.

- El cartel de la carretera: se lee a 100 kilómetros por hora o no sirve
- Edward Tufte y la relación datos-tinta (*data-ink ratio*): quitar lo que no informa
- *Chartjunk* (adorno innecesario) y el factor de mentira (*lie factor*): cuando el dibujo exagera el dato
- Stephen Few y los tableros de un vistazo: una pantalla, lo importante primero
- Jerarquía visual: tamaño, posición, contraste y agrupación que guían el ojo
- Contexto y comparación en cada número, y los pequeños múltiplos (*small multiples*)
- La prueba de los cinco segundos y la lista de revisión de un tablero

**Laboratorios**

- Quita tinta: borra de un tablero recargado bordes, sombras, 3D y rejillas y mira cómo sube la relación datos-tinta y se acelera la lectura
- Jerarquía visual: mueve y cambia de tamaño las tarjetas de un tablero y mira hacia dónde va el ojo en una simulación de mapa de calor
- Cinco segundos: mira un tablero cinco segundos y responde tres preguntas; compara el original con la versión rediseñada

**Prácticas**

- Toma una captura pública de un tablero de ejemplo de cualquier herramienta de BI y anota tres elementos que quitarías y tres que agregarías. Qué observar: qué quitaste porque no informaba y qué faltaba para decidir

**La idea clave:** Todo elemento de un tablero compite por la atención: lo que no informa estorba.

### 11. Elegir el gráfico, usar el color con propósito y cuidar la accesibilidad

Qué gráfico corresponde a cada pregunta, cómo se usa el color para guiar y no para decorar, y cómo lograr que lo entienda también quien no distingue los colores.

- La pregunta decide el gráfico: comparar, ver evolución, ver composición, ver relación o ver distribución
- Barras, líneas, puntos y tablas: cuándo cada uno gana y cuándo una tabla es mejor que un gráfico
- Torta y anillo: cuándo sirven (pocas partes, una es la protagonista) y cuándo no
- El color con propósito: gris para el contexto y un color para lo que importa
- Paletas secuenciales, divergentes y categóricas, y un mismo significado para cada color en todo el tablero
- Daltonismo y contraste: no depender solo del color, sino también de forma, texto y posición
- Etiquetas, títulos que dicen la conclusión y anotaciones sobre el gráfico

**Laboratorios**

- Elige el gráfico: responde qué quieres mostrar (comparar, evolución, composición, relación) y mira el gráfico recomendado y los que hay que evitar
- Color con propósito: pinta un gráfico de líneas con ocho colores y luego con gris más un color de énfasis; mira cuál se lee mejor
- Visión de daltonismo: activa filtros de protanopía, deuteranopía y tritanopía sobre un semáforo y una paleta y mira qué se pierde

**Prácticas**

- Con matplotlib, grafica los mismos datos de ventas por región como torta, barras y barras ordenadas, y pásalos por un simulador de daltonismo en el navegador. Qué observar: con cuál se ordenan las regiones sin leer las etiquetas y qué colores se confunden

**La idea clave:** El gráfico se escoge por la pregunta y el color se guarda para lo que importa: si todo resalta, nada resalta.

### 12. Lo que no se debe hacer: velocímetros, tortas 3D y ejes truncados

Las trampas de diseño más comunes, por qué engañan sin que nadie lo quiera y cómo se corrigen.

- El velocímetro: mucha tinta, poco dato, y su sustituto, el bullet chart
- La torta 3D y el efecto de perspectiva: la rebanada de adelante parece más grande
- El eje truncado en barras: cómo un 2 % parece un 200 %
- El doble eje y la correlación que no existe
- Demasiados colores, demasiados decimales y demasiados indicadores
- Mapas que dibujan territorio y no personas, y áreas y volúmenes que exageran
- Cómo revisar un tablero ajeno con honestidad: la lista de ocho preguntas

**Laboratorios**

- Eje truncado: mueve el origen del eje de un gráfico de barras y mira cómo se infla o se encoge la diferencia entre dos productos
- Torta 3D: gira la inclinación de una torta y mira cómo cambia el tamaño aparente de las rebanadas mientras los datos no cambian
- Corrige el tablero: encuentra cinco trampas en un tablero mal hecho y reemplázalas por la versión honesta

**Prácticas**

- Con matplotlib, dibuja las mismas dos barras con el eje en cero y con el eje truncado, y calcula el factor de mentira de cada una. Qué observar: cuántas veces más grande parece la diferencia en la versión truncada

**La idea clave:** Un gráfico engaña muchas veces sin mala intención: si la forma exagera el dato, el tablero pierde la confianza de quien lo mira.

## Parte 5 · Del dato al tablero

De dónde salen los números, con qué herramientas se arma el tablero, cómo se hace uno propio y cómo ayuda la IA.

### 13. Del dato al tablero: modelo de datos, actualización y definiciones

Qué hay detrás de un tablero: las tablas que lo alimentan, cada cuánto se actualiza y la capa de definiciones que evita que dos tableros calculen distinto el mismo indicador.

- Lo que no se ve: el tablero es la vitrina y el almacén son las tablas
- Hechos y dimensiones: el modelo de estrella con ventas por fecha, producto, cliente y región
- La tabla de calendario: días hábiles, feriados y semanas, el ingrediente del ritmo
- Actualización: tiempo real, cada hora o cada noche, y la pregunta de cuánta frescura se necesita
- Una capa de definiciones: un solo cálculo por indicador, con su ficha («Definir indicadores»)
- Calidad del dato: la fecha de corte visible, los datos faltantes y las alertas de carga fallida
- Datos sintéticos de Alimentos Ejemplo para prototipar sin exponer a la empresa

**Laboratorios**

- Modelo de estrella: arrastra una dimensión (fecha, producto, región) a un gráfico de ventas y mira la tabla que se consulta y el resultado
- Dos tableros, dos cifras: cambia la definición de ventas netas en un tablero y mira cómo la capa de definiciones obliga a un solo valor en todos
- Frescura: cambia la frecuencia de actualización y mira qué decisiones del tablero operativo dejan de servir

**Prácticas**

- Con pandas, genera las tablas sintéticas de ventas, productos, regiones y calendario de Alimentos Ejemplo y únelas en una tabla lista para un tablero. Qué observar: qué pasa con los totales si falta una fecha en el calendario

**La idea clave:** Un tablero es tan confiable como lo que tiene detrás: una definición por indicador y una fecha de corte a la vista.

### 14. Herramientas del mercado: Power BI, Tableau, Data Studio, Metabase, Superset y Grafana

Las familias de herramientas para hacer tableros, en qué se parecen, en qué se diferencian y cómo elegir según el caso.

- La hoja de cálculo: el primer tablero de casi todas las empresas y su límite
- BI de autoservicio: Power BI, Tableau y Data Studio (antes Looker Studio) como ejemplos del mercado
- BI de código abierto: Metabase y Apache Superset como ejemplos
- Tableros de operación y métricas en tiempo casi real: Grafana y las bases de series de tiempo
- Qué trae cada una para ritmo, tendencia y proyección: cálculos rápidos, pronóstico integrado y lo que hay que programar
- Criterios de elección: costo, curva de aprendizaje, gobierno, fuentes de datos, actualización y dependencia del proveedor
- Comprar, combinar o construir: la decisión de Tomás Quintero para Alimentos Ejemplo

**Laboratorios**

- Matriz de decisión: pondera costo, facilidad, gobierno y tiempo real y mira cómo se reordenan las familias de herramientas
- El mismo gráfico en tres herramientas: compara capturas del mismo gráfico de ventas hechas en tres estilos y mira qué se puede y qué no se puede ajustar en cada uno

**Prácticas**

- Abre la demostración pública de Metabase y el tablero de ejemplo de Grafana Play, sin registro. Qué observar: cuántos clics cuesta filtrar por fecha y qué indicadores traen ritmo o proyección ya hechos

**La idea clave:** La herramienta se elige al final: primero la pregunta, luego los datos y por último dónde se dibuja.

### 15. Un tablero propio en HTML y JavaScript

Cómo se arma, paso a paso, un tablero que corre en el navegador sin servidor: tarjetas, un gráfico de ritmo, una proyección y filtros.

- Por qué un tablero a mano: control total, cero costo y nada que instalar
- Las tres piezas: datos en un archivo CSV o JSON, HTML para la estructura y JavaScript para dibujar
- Una tarjeta de KPI con SVG, sin librerías
- Un gráfico de avance contra la meta y su proyección, con una librería pública o con SVG
- Filtros y comparaciones: la interacción que el lector controla
- Accesibilidad y versión para el móvil: texto alternativo, contraste y tamaños
- Cuándo el tablero propio deja de alcanzar: usuarios, seguridad y mantenimiento

**Laboratorios**

- Constructor de tableros: arrastra tarjetas, un gráfico de ritmo y una proyección sobre un lienzo y mira el HTML que se genera
- Edita y mira: cambia los datos y la meta en un tablero pequeño y mira cómo se actualizan las tarjetas, el ritmo y la proyección sin recargar la página

**Prácticas**

- Abre un editor de código en el navegador sin registro, pega un tablero mínimo de una tarjeta y un gráfico y cambia los datos. Qué observar: qué línea de código cambia el color de la tarjeta al pasar la meta

**La idea clave:** Un tablero propio es un archivo con tres piezas: datos, estructura y dibujo; entender eso quita el misterio a cualquier herramienta.

### 16. La IA para generar y explicar tableros, y la práctica guía de Alimentos Ejemplo

Cómo se pide a un asistente de IA un tablero y su explicación, qué hay que verificar, y el recorrido completo de Tomás Quintero con el tablero comercial y de operaciones.

- Lo que la IA hace bien: proponer el tablero, escribir el código, explicar un gráfico y redactar el comentario del mes
- Lo que la IA hace mal: inventar datos, calcular a ojo y elegir un gráfico bonito pero engañoso
- Cómo se pide: la pregunta de negocio, la tabla, la definición de cada indicador y las reglas de diseño
- Verificar antes de publicar: recalcular dos cifras a mano, revisar ejes y el intervalo
- Preguntas en lenguaje natural sobre un tablero (*natural language query*) y resúmenes automáticos con sus riesgos
- El proyecto: el tablero comercial de Alimentos Ejemplo con ritmo, tendencia y proyección
- El proyecto: el tablero de operaciones con gráficos de control y una lista de revisión final

**Laboratorios**

- Pide y revisa: elige un pedido a un asistente de IA con distinto nivel de detalle y mira el tablero que genera, con una lista de errores para marcar
- Arma el tablero de Tomás: coloca ritmo, tendencia y proyección en el tablero comercial de Alimentos Ejemplo y mira el puntaje de la lista de revisión

**Prácticas**

- Pide a un asistente de IA un tablero de ventas con ritmo y proyección sobre las tablas sintéticas de Alimentos Ejemplo y verifícalo contra tu cálculo con pandas. Qué observar: qué cifras coinciden, qué supuestos no dijo el asistente y si el gráfico mostró intervalo
- Termina el tablero comercial y el de operaciones de Tomás Quintero con pandas y matplotlib y pásalos por la lista de revisión. Qué observar: qué decisión concreta permite tomar cada pantalla

**La idea clave:** La IA acelera el borrador del tablero, pero la definición de cada indicador y la verificación de cada cifra siguen siendo de una persona.

---

# Para qué sirve un tablero y a quién le habla

*El lunes 2 de noviembre de 2026, Tomás Quintero, analista de inteligencia de negocios de Alimentos Ejemplo, abre su lista de pendientes y encuentra cinco pedidos que dicen lo mismo: «hazme un tablero». Pero el director general, la gerenta comercial, el director de operaciones, el gerente de compras y la gerente de control de gestión no quieren lo mismo, ni lo van a mirar con la misma frecuencia, ni van a decidir lo mismo con él. Este capítulo usa el tablero de un auto como modelo, enseña los cuatro tipos de tablero (estratégico, táctico, operativo y analítico), los errores que los arruinan, y termina con la lista de Tomás. Harás dos laboratorios y una práctica con un tablero público de Grafana.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html.

Es el lunes 2 de noviembre de 2026. **Tomás Quintero** es analista de inteligencia de negocios (BI, *Business Intelligence*) de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados de un país latinoamericano. Abre su lista de pendientes y encuentra cinco pedidos de tablero en una semana:

- **Ricardo Benavides**, director general, quiere «ver cómo va la empresa».
- **Marcela Bustos**, gerenta comercial, quiere «ver las ventas».
- **Federico Lagos**, director de operaciones, quiere «ver los despachos».
- **Camila Rojas**, gerente de control de gestión, quiere «poder meterse en los datos de ventas».
- **Sebastián Prieto**, gerente de compras, quiere «el costo del material».

Cinco pedidos, una sola palabra. Tomás podría abrir su herramienta, arrastrar todos los datos que tiene a una pantalla y llamarla «el tablero». Ya lo hizo una vez, hace dos años, y nadie lo miró. Esta vez decide hacer otra cosa antes de dibujar nada: **preguntarle a cada uno qué decisión toma con el tablero, cada cuánto la toma y quién más lo va a mirar**. Con esas tres respuestas se sabe qué tipo de tablero es cada uno, cuántos indicadores caben y con qué frecuencia se actualiza. Este capítulo enseña a hacer esas preguntas y a leer las respuestas. Al final, en la última sección, verás la lista de Tomás ya ordenada.

Todos los datos de este curso son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar. Las marcas de software son ejemplos públicos del mercado, no recomendaciones. Para situarte: Alimentos Ejemplo vende US$100 M al año (dos millones de cajas a US$50), tiene 1.000 empleados, 20 áreas y vende en tres regiones (Norte, Centro y Sur).

## El tablero del auto: velocidad, combustible y una luz que avisa, sin explicar el motor

> **Imagínalo así.** El tablero del auto. Cuando manejas no ves el motor: no ves la mezcla de aire y combustible, ni la temperatura de cada cilindro, ni la presión del aceite en cada instante. Ves tres o cuatro cosas: **qué tan rápido vas**, **cuánto combustible queda** y, si algo anda mal, **una luz que se enciende**. Con eso decides ahora mismo: frenar, cargar combustible, parar en el taller. Nadie te enseña el motor, y eso no es un defecto: el tablero está hecho para decidir mientras conduces, no para entender cómo funciona el auto. Y si algo falla, el mecánico no mira ese tablero: conecta un aparato al auto y explora datos que tú nunca verías.

Un **tablero** (*dashboard*) de una empresa hace lo mismo. Es una pantalla, o una hoja, que junta unos pocos **indicadores** (*indicators*: cifras que miden algo que importa) para que alguien decida sin tener que entender de dónde sale cada número. Stephen Few, un autor de referencia sobre su diseño, lo describe como una presentación de información en una sola pantalla que sirve para **vigilar** («monitor» es la palabra clave, dice) lo que pasa en una parte del negocio, con los datos clave que hay que seguir para mantener el control de lo que uno tiene a cargo; y apunta que la mayoría se mira una vez al día, porque mirarlos más seguido no sirve si la información no cambia tan rápido ([«Dashboard Design for Real-Time Situation Awareness»](https://www.perceptualedge.com/articles/Whitepapers/Dashboard_Design.pdf), Perceptual Edge; su libro *Information Dashboard Design* tiene segunda edición de 2013). El diseño se retoma en el [capítulo 10](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html). La palabra misma viene del auto: así lo recoge la [entrada de Wikipedia sobre *dashboard*](https://en.wikipedia.org/wiki/Dashboard_%28computing%29).

La analogía da cuatro reglas, que el resto del capítulo vuelve a usar:

- **Pocos instrumentos**: los que sirven para el viaje. Ningún auto trae cien relojes.
- **Cada instrumento tiene una respuesta**: la velocidad dice «cómo voy», el combustible dice «cuánto me falta» y la luz roja dice «hay que parar».
- **Se mira en el momento de decidir**: el tablero del auto se mira en segundos, mientras se conduce. Un tablero de empresa también tiene que poder leerse rápido.
- **Hay otro aparato para investigar**: el mecánico usa un lector de diagnóstico para explorar. En la empresa, ese es el tablero analítico, del que se habla más abajo.

*Diagrama: **El tablero del auto y el tablero de la empresa.** Dos columnas. A la izquierda, el auto: un velocímetro («qué tan rápido voy»), un indicador de combustible («cuánto me queda») y una luz que se enciende («algo anda mal»). A la derecha, la empresa: las ventas del mes contra la **meta** (*target*: la cifra que se quiere alcanzar; «cómo voy»), el ritmo necesario para llegar («cuánto me falta») y el **semáforo** (*RAG status*: un color con una palabra que resume si va bien) o la **alerta** (*alert*: un aviso que se enciende cuando algo se sale de lo habitual). Una franja inferior marca lo que ninguno de los dos muestra: el motor, es decir, el detalle de cada pedido y de cada tabla, que queda fuera del tablero a propósito.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html#01-diagrama-1))

## Una pregunta, una decisión: un tablero que no mueve ninguna decisión es decoración

Las respuestas de Tomás a sus cinco pedidos cambian cuando insiste en una pregunta: **¿qué vas a hacer distinto cuando mires esto?**

- Ricardo: «Si el margen o el OTIF (*On Time In Full*, pedidos completos a tiempo) se mueven, convoco al comité para ver qué pasa. Si no, no hago nada.» Hay decisión, y es mensual.
- Marcela: «Si el **avance** (*attainment*: lo vendido frente a lo que debería llevar a esa altura de la meta) semanal de un canal va atrasado, muevo a los vendedores o la promoción de esa semana.» Hay decisión, y es semanal.
- Federico: «Si hoy salieron menos cajas de las que tocaban, llamo al jefe del almacén antes de que cierre el turno.» Hay decisión, y es diaria.
- Camila: «No sé qué voy a descubrir; por eso quiero explorar.» No hay decisión fija: hay una pregunta que cambia.
- Sebastián: «Quiero ver si el costo del material por caja baja de los 13,50 dólares de hoy hacia los 12,15 que se propone alcanzar a diciembre de 2027.» Hay decisión, y es semanal o mensual.

La pregunta no es nueva: es la misma de «Definir indicadores», donde sirve para decidir si una cifra merece ser indicador («¿qué haría distinto alguien si sube y qué si baja?», [capítulo 1](https://aaramirez.github.io/definicion-de-indicadores/01-de-la-cifra-al-indicador.html)). Aquí se aplica un piso más arriba: no a cada indicador, sino a **cada tablero**.

Un tablero queda bien definido con cinco datos, que Tomás llama **la ficha del tablero**:

1. **Quién** lo mira (una persona o un rol, no «la empresa»).
2. **Qué pregunta** responde.
3. **Qué decisión** sostiene.
4. **Cada cuánto** se mira (y, por tanto, cada cuánto se actualiza).
5. **Cuántos indicadores** caben, que sale de lo anterior.

Si no se puede llenar la ficha, el tablero es **decoración**: se ve bien en una presentación, se aprueba con aplausos y a las dos semanas nadie lo abre. Y si la ficha cambia de quién a quién, el tablero es otro. Por eso la palabra «tablero» sin apellido no dice nada: hace falta saber de cuál se habla. Hay cuatro tipos.

*Diagrama: **De los datos que hay a la decisión que se toma.** Dos caminos. El camino de arriba, el que se evita, parte de los datos disponibles: de las tablas se hace un tablero con todo y de ahí sale «a ver quién lo usa», sin decisión al final. El camino de abajo, el que sigue Tomás, empieza por la persona que decide: de ella sale la pregunta, de la pregunta la decisión y la frecuencia con que se toma, y de ahí cuántos indicadores caben y de qué datos hacen falta; recién al final se dibuja el tablero.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html#01-diagrama-2))

## Estratégico: pocos indicadores, la mirada del director general, cada mes o trimestre

Un **tablero estratégico** (*strategic dashboard*) responde la pregunta «¿la empresa va hacia donde queremos?». Lo mira la dirección y el comité, **cada mes o cada trimestre**, y tiene **pocos indicadores**, unos 5 a 10, los que resumen la salud de todo el negocio. No cambia de un día para otro y su valor está en la **tendencia** (*trend*): lo que importa es si un indicador se mueve en una dirección durante varios meses, no cuánto vale hoy a las 3 de la tarde.

Para Ricardo, Tomás propone **siete indicadores**, con las cifras que usa todo el curso (en la maqueta se muestran con el cierre de noviembre):

| Indicador | Valor de la maqueta |
|---|---|
| Ventas del mes | US$8,30 M (noviembre de 2026) |
| Margen EBITDA | 20 % |
| OTIF (*On Time In Full*, pedidos completos a tiempo) | 88 % (3.er trimestre de 2026) |
| Reclamos por millón de cajas | 2.400 |
| NPS (*Net Promoter Score*) de cuentas clave | +18 |
| Clientes activos | 200.000 |
| Costo de material por caja | US$13,50 |

Hay una razón para cada uno. Las ventas y el margen son el resultado financiero. El OTIF, los reclamos y el NPS dicen cómo percibe el cliente a la empresa. Los clientes activos dicen si el negocio crece y el costo de material, si lo que se vende deja ganancia. Cómo se escogieron esos siete y cómo se definen es tema de «Definir indicadores»; aquí importa que **son pocos y cada uno es de un área distinta**. Cómo se conectan con el EBITDA (la ganancia antes de intereses, impuestos, depreciación y amortización, *Earnings Before Interest, Taxes, Depreciation and Amortization*) se enseña en «Árboles de valor» ([capítulo 1](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html)).

Un tablero estratégico bien hecho se parece al informe de un médico en un chequeo anual: pocos valores, cada uno con su referencia y con la tendencia, para decidir si hace falta mirar más a fondo.

## Táctico y operativo: el gerente de área cada semana, la planta o el centro de atención en tiempo casi real

Entre la dirección y el piso de la planta hay dos escalones.

El **tablero táctico** (*tactical dashboard*) responde «¿mi área va al paso que necesita?». Lo mira un gerente de área, **cada semana**, para ajustar lo que está en su mano: dónde mover a los vendedores, qué promoción reforzar, qué pedido de compra adelantar. Tiene **más indicadores que el estratégico** (unos 10 a 15), porque cubre un área y no toda la empresa, y su pregunta central es de **ritmo**: si el área va a cumplir su meta del mes. Los capítulos 3 y 4 de este curso se dedican a eso. Es el tablero de Marcela (ventas por región, canal y producto, contra la meta), el de **Valeria Saavedra**, directora financiera, cuando pregunta si se llega al mes, y el de Sebastián con el costo de material.

El **tablero operativo** (*operational dashboard*) responde «¿qué pasa ahora y hay algo que atender?». Lo mira quien ejecuta, **todos los días o en tiempo casi real** (*near real time*): un jefe de almacén, una supervisora de planta, la jefa de la línea de atención. Tiene **pocos indicadores y muchas alertas**: cajas despachadas hoy contra las que tocaban, pedidos atrasados, quiebre de stock (productos que se agotan en el almacén), temperatura de la cadena de frío. Su gran valor es la luz que se enciende: el semáforo y la alerta, la contraparte de la luz roja del auto. Un tablero operativo de un centro de atención se explica en el [capítulo 11 de «Cómo funciona un call center»](https://aaramirez.github.io/call-center/11-metricas.html).

|  | Estratégico | Táctico | Operativo | Analítico |
|---|---|---|---|---|
| Quién | Dirección y comité | Gerente de área | Quien ejecuta (almacén, planta, atención) | Analista |
| Pregunta | ¿Hacia dónde va la empresa? | ¿Llega mi área a la meta? | ¿Qué pasa ahora? | ¿Por qué pasó? |
| Cada cuánto | Mes o trimestre | Semana | Día o tiempo casi real | Cuando hay una pregunta |
| Indicadores | Unos 5 a 10 | Unos 10 a 15 | Pocos, con alertas | Muchos, a pedido |
| Se actualiza | Con el cierre | Cada día o semana | Cada minuto o cada hora | Cuando se necesita |

Las cifras de la tabla son una guía de uso común y no una norma: la regla de fondo es que **la frecuencia de actualización la fija la frecuencia de la decisión**. Un tablero que se refresca cada minuto para alguien que decide cada mes gasta dinero y distrae; uno que se refresca cada noche para quien tiene que reaccionar en la hora llega tarde. El [capítulo 13](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html) enseña a elegir la **frescura del dato** (*data freshness*: qué tan reciente es la información que muestra el tablero).

*Diagrama: **Los cuatro tableros.** Una pirámide de tres pisos: arriba, el estratégico, con la dirección como lectora, unos 5 a 10 indicadores y frecuencia mensual o trimestral; en el medio, el táctico, con el gerente de área, unos 10 a 15 indicadores y frecuencia semanal; abajo, el operativo, con quien ejecuta, pocos indicadores con alertas y frecuencia diaria o en tiempo casi real. A la derecha, separado de la pirámide, el analítico: lo usa el analista y se abre cuando hay una pregunta, sin frecuencia fija. Cada piso lleva el ejemplo de Alimentos Ejemplo: Ricardo, Marcela, Federico y Camila.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html#01-diagrama-3))

> **Laboratorio interactivo: ¿Quién mira qué?**
>
> Elige un rol de Alimentos Ejemplo (director general, gerenta comercial, supervisora de planta o analista) y mira qué tipo de tablero le corresponde, cuántos indicadores y con qué frecuencia. Después cambia el tablero que le entregas: verás qué pasa cuando a Ricardo le llega el tablero de la planta o a la supervisora le llega el del comité.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html#01-lab-1

## Analítico: el tablero para explorar, filtrar y descubrir, que no se mira cada día

El **tablero analítico** (*analytical dashboard*) no responde una pregunta fija: ayuda a **encontrar** la pregunta o la respuesta. Tiene filtros (región, producto, canal, fecha), permite pasar de un resumen al detalle (la **profundización**, *drill down*) y puede tener muchos gráficos. Lo usa un analista, y **no se mira cada día**: se abre cuando aparece una pregunta, como «¿por qué bajaron las ventas del Sur?» o «¿qué productos caen cuando se acaba la promoción?».

Por eso el tablero analítico se diseña al revés que los otros. El estratégico y el operativo ahorran tiempo mostrando poco; el analítico da herramientas para buscar y espera que quien lo usa tenga tiempo y formación. Es el de Camila: «poder meterse en los datos de ventas». Y es, según vimos, el equivalente del lector de diagnóstico del mecánico.

Una regla práctica: **si un tablero analítico se lo das a un gerente que tiene tres minutos, lo abandona; si a un analista le das el tablero estratégico, se queda sin respuestas.** El mismo dato sirve para los cuatro tableros, pero cada tablero lo recorta distinto. Un tablero analítico bien hecho suele terminar en una pregunta con respuesta (se descubre que cuatro cadenas del Sur bajaron sus pedidos; así se resuelve un caso de «Analítica de datos para el negocio», [capítulo 14](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html)), y esa respuesta, si importa cada mes, sube a un tablero táctico o estratégico como un nuevo indicador. Ese es el camino de vuelta: lo que se descubre explorando se «promueve» a un tablero que se mira siempre.

### Práctica (en el navegador): Clasifica tres tableros públicos en Grafana Play

Grafana Play es la demostración pública de Grafana, una herramienta de tableros de código abierto. No pide registro y solo se mira: no cambies nada ni guardes nada. Ábrela en [play.grafana.org](https://play.grafana.org/dashboards) (está en inglés; el navegador puede traducirla). En la lista de tableros, abre estos tres, uno por pestaña:

1. [Banking Executive Overview](https://play.grafana.org/d/appenv-banking-exec-overview/banking-executive-overview) (de un banco ficticio).
2. [Business Metrics](https://play.grafana.org/d/000000110/business-metrics).
3. [Account Service](https://play.grafana.org/d/appenv-svc-account/account-service).

Para cada uno, antes de leer los títulos de los paneles, responde: **¿quién lo miraría y para qué?** Después clasifícalo como estratégico, táctico, operativo o analítico. Mira arriba a la derecha el intervalo de tiempo («Last 6 hours», por ejemplo) y la frecuencia de actualización (el ícono de refrescar, p. ej. «30s»).

**Qué observar:** qué te dice cada tablero sin que nadie lo explique y qué pregunta intenta responder. A diciembre de 2026, el primero se llama «Executive» pero tiene un intervalo de 6 horas y se refresca cada 30 segundos, lo que es más propio de un tablero operativo: el nombre y la frecuencia de actualización no siempre coinciden, y la frecuencia es la pista más honesta. Los tableros de demostración cambian con el tiempo; si alguno ya no está, elige otros de la misma lista y aplica la misma pregunta: ¿quién decide qué, y cada cuánto?

## Los errores clásicos: un tablero para todos, cien indicadores en una pantalla y números sin contexto

La mayoría de los tableros que nadie mira fallan por una de tres razones, y las tres son errores de **diseño de la pregunta**, no de colores o de herramienta.

**1. Un tablero para todos.** Es el que Tomás hizo hace dos años: una pantalla con ventas, margen, despachos, reclamos, costo de material y clientes, para que «cada uno vea lo suyo». Ricardo encuentra demasiado detalle, Federico encuentra poco (no se actualiza cada hora) y Camila no puede filtrar. **Cada lector necesita un tablero distinto**, aunque los datos sean los mismos. La solución no es una pantalla con pestañas para todos: es un tablero por decisión, que comparte las mismas definiciones de los indicadores.

**2. Cien indicadores en una pantalla.** Es la tentación de «ya que tenemos los datos, pongámoslos todos». La atención de quien mira es limitada: con cien cuadros, ninguno se lee, y lo importante se pierde entre lo irrelevante. Se vio en «Definir indicadores»: cada indicador tiene un costo de medirlo y de mirarlo (capítulo 1). En una pantalla, el costo es tiempo: el segundo laboratorio lo mide. El número de indicadores de un tablero no sale de lo que se puede medir sino de lo que se puede **decidir**.

**3. Números sin contexto.** «Ventas: US$8,30 M» no dice si es bueno. ¿Contra qué meta? ¿Contra el mes pasado? ¿Contra el mismo mes del año anterior? Un número sin comparación obliga al lector a hacer la cuenta de memoria, y casi nunca la hace. Este es el tema del capítulo 2.

Y cuatro más, de menor tamaño pero igual de frecuentes: colores sin significado fijo (el verde que en un gráfico es «bien» y en otro «Norte»), una cifra sin su fecha de corte, indicadores sin dueño (nadie responde por ellos) y un tablero que «cambia» cada vez que alguien lo toca sin avisar. La [lista de ocho preguntas del capítulo 12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html) los recoge para revisar un tablero ajeno.

*Diagrama: **Los tres errores clásicos.** Tres paneles. Primero, «un tablero para todos»: una pantalla con cuatro flechas hacia Ricardo, Marcela, Federico y Camila, y la queja de cada uno (demasiado detalle, poco foco, no se actualiza cada hora, no se puede filtrar). Segundo, «cien indicadores»: una cuadrícula de cien cuadros iguales, uno de ellos marcado con un círculo y un signo de pregunta: ¿cuál responde cómo vamos? Tercero, «números sin contexto»: el valor 8,30 M solo, contra el mismo valor acompañado de la meta (8,5 M), el mes pasado (8,40 M) y el año pasado (7,94 M).* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html#01-diagrama-4))

> **Laboratorio interactivo: Cien indicadores contra siete**
>
> Una pregunta simple: «¿Cómo vamos con las ventas del mes?». Busca en la pantalla el indicador que la responde y haz clic. El laboratorio mide cuánto tardas con 7, 20, 50 y 100 indicadores en pantalla y te enseña qué ves cuando lo encuentras en cada caso.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html#01-lab-2

## Alimentos Ejemplo: los cuatro tableros que Tomás Quintero tiene en la lista de pendientes

Con las preguntas respondidas, Tomás reescribe su lista. Los cinco pedidos se vuelven **cuatro tableros y un quinto que es una variante**:

| Tablero | Tipo | Para quién | Pregunta | Cada cuánto |
|---|---|---|---|---|
| «Alimentos Ejemplo hoy» | Estratégico | Ricardo y el comité | ¿La empresa va hacia donde queremos? | Mensual |
| «Ventas · semana» | Táctico | Marcela y Valeria | ¿Llegamos a la meta del mes y del año? | Semanal |
| «Operaciones · hoy» | Operativo | Federico y el jefe del almacén | ¿Qué pasa hoy y qué hay que atender? | Diario |
| «Explorar ventas» | Analítico | Tomás y Camila | ¿Por qué pasó lo que pasó? | Cuando haya una pregunta |
| «Compras · material» | Táctico | Sebastián | ¿Baja el costo del material por caja? | Semanal |

*Diagrama: **La lista de pendientes de Tomás, ordenada.** Una tabla de cinco filas con cuatro columnas: el nombre del tablero, el tipo (con su color), quién lo mira y cada cuánto. «Alimentos Ejemplo hoy» es estratégico, para Ricardo y el comité, mensual y con siete indicadores. «Ventas · semana» es táctico, para Marcela y Valeria, semanal. «Operaciones · hoy» es operativo, para Federico y el jefe del almacén, diario. «Explorar ventas» es analítico, para Tomás y Camila, sin frecuencia fija. «Compras · material» es táctico, para Sebastián, semanal. Una flecha curva marca que lo que se descubre en el analítico sube a los otros tableros como indicador nuevo.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html#01-diagrama-5))

Tres decisiones de Tomás para empezar:

- **Empezar por el táctico de ventas.** Es el que más gente usa (Marcela y Valeria), el mes está recién empezando y, además, el estratégico se alimenta de lo que el táctico ya calcula: las ventas del mes, los clientes activos y los pedidos. Dos semanas después, el miércoles 18, Valeria le preguntará si se llega a la meta del mes, y el tablero de ventas tendrá que responder (capítulo 3).
- **No mezclar los dos de compras y de ventas** aunque ambos sean tácticos y semanales: cambian los usuarios y las preguntas. Pueden compartir definiciones (por ejemplo, la **tabla de calendario**, *date table*: una fila por cada día, con su semana, mes y si es hábil), pero no la pantalla.
- **Dejar el analítico para el final**, porque se alimenta de las preguntas que los otros tres vayan dejando abiertas.

Ninguno de los cuatro tiene más de lo necesario. El estratégico no tiene más de siete indicadores, porque Ricardo los lee en el comité. El operativo no tiene gráficos de tendencia de cinco años, porque Federico necesita saber qué pasó esta mañana. Y a ninguno de los dos le explica el motor: eso es del analítico.

### Con qué se hace hoy

Un tablero de cualquiera de los cuatro tipos se arma con herramientas de BI del mercado, como Power BI, Tableau, Data Studio (antes Looker Studio), Metabase, Apache Superset o Grafana (este último se usa mucho para los operativos, con datos casi en tiempo real). Una hoja de cálculo (Excel o Google Sheets) sirve para el primer tablero táctico. Los analíticos suelen vivir en la misma herramienta de BI con filtros o en un cuaderno de código con pandas, la biblioteca de Python para tablas. Todas aparecen como ejemplos públicos del mercado, y el [capítulo 14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html) las compara. Un asistente de inteligencia artificial (IA, *Artificial Intelligence*) puede proponer el tablero a partir de la pregunta y de la tabla, pero **la ficha del tablero (quién, qué decisión, cada cuánto) la tiene que escribir una persona**: sin ella, la IA también produce decoración, más rápido (capítulo 16).

> **En la práctica.** Antes de aceptar un pedido de tablero, Tomás hace cuatro preguntas y las anota en la ficha. ¿Quién lo va a mirar, con nombre o con rol? ¿Qué decisión toma con él? ¿Cada cuánto la toma? ¿Qué hace distinto si el indicador sube y qué si baja? Si el solicitante no puede contestar, el pedido vuelve con esas preguntas. Es lo más barato que se puede hacer: cinco minutos de conversación evitan semanas de pantalla que nadie abre.

La idea clave: **Un tablero se diseña desde la decisión que sostiene y la persona que decide, no desde los datos que hay.**

### Pruébate

- **¿Por qué el tablero del auto sirve como modelo de un tablero de empresa?**
  Respuesta: Muestra pocos instrumentos, cada uno responde una pregunta (velocidad, combustible, luz de aviso), se lee en segundos mientras se decide y no explica el motor; para eso hay otro aparato, el de diagnóstico.
- **¿Qué cinco datos forman la ficha de un tablero?**
  Respuesta: Quién lo mira, qué pregunta responde, qué decisión sostiene, cada cuánto se mira y cuántos indicadores caben.
- **¿En qué se distinguen el tablero estratégico, el táctico y el operativo?**
  Respuesta: En quién los mira y cada cuánto: el estratégico, la dirección, cada mes o trimestre y con pocos indicadores; el táctico, el gerente de área, cada semana; el operativo, quien ejecuta, cada día o en tiempo casi real, con alertas.
- **¿Por qué el tablero analítico no se mira cada día?**
  Respuesta: Porque no responde una pregunta fija: sirve para explorar cuando aparece una pregunta nueva, con filtros y detalle.
- **¿Qué regla relaciona la frecuencia de decisión con la frecuencia de actualización?**
  Respuesta: La frecuencia con que se actualiza el tablero la fija la frecuencia con que se decide: refrescar cada minuto algo que se decide cada mes es gasto, y cada noche algo que se decide cada hora llega tarde.
- **Ricardo pide «una pantalla con todo». ¿Cuál de los tres errores clásicos es?**
  Respuesta: Un tablero para todos (y probablemente también cien indicadores): cada lector necesita un tablero distinto, aunque los datos sean los mismos.
- **¿Qué pasa con un tablero cuya ficha no se puede llenar?**
  Respuesta: Es decoración: se ve bien al presentarlo y a las dos semanas nadie lo abre.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el cuadro de mando integral (*balanced scorecard*) de Kaplan y Norton y en qué se parece y en qué se distingue de un tablero?
   Pista: busca «balanced scorecard perspectivas» y «scorecard vs dashboard».
2. ¿Qué dice la llamada «ley de Miller» (7 ± 2) y por qué no basta por sí sola para justificar un tablero de siete indicadores?
   Pista: busca «Miller 1956 magical number seven».
3. ¿Qué es el diagnóstico a bordo de un auto (OBD-II, *On-Board Diagnostics*) y qué tipo de datos expone que el tablero normal no muestra?
   Pista: busca «OBD-II qué es».
4. ¿Cuál es la diferencia entre procesar datos por lotes (*batch*) y en flujo continuo (*streaming*), y cuál usaría un tablero operativo?
   Pista: busca «batch vs streaming processing».
5. ¿Qué significa que un tablero sea de «autoservicio» y qué riesgos tiene?
   Pista: busca «self-service BI governance».

### Para saber más

- [Wikipedia: Dashboard (computing)](https://en.wikipedia.org/wiki/Dashboard_%28computing%29) · lectura
- [Grafana Play: tableros de demostración](https://play.grafana.org/dashboards) · demostración pública
- [Perceptual Edge: sitio de Stephen Few](https://www.perceptualedge.com/) · artículos y libros sobre tableros
- [Curso «Definir indicadores»: de la cifra al indicador](https://aaramirez.github.io/definicion-de-indicadores/01-de-la-cifra-al-indicador.html) · de la misma biblioteca
- [Curso «Árboles de valor»: del tablero al árbol](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) · de la misma biblioteca
- [Curso «Cómo funciona un call center»: métricas](https://aaramirez.github.io/call-center/11-metricas.html) · de la misma biblioteca

---

# Ver un indicador: valor, meta, periodo anterior y año pasado

*El martes 1 de diciembre de 2026, Tomás Quintero publica la tarjeta de ventas con el cierre de noviembre: US$8,30 M. A los diez minutos, Valeria Saavedra, la directora financiera de Alimentos Ejemplo, le escribe una sola palabra: «¿Y?». Tiene razón: una cifra sola no dice si fue un buen mes. Este capítulo enseña los cuatro puntos de comparación que le dan sentido (la meta, el periodo anterior, el mismo periodo del año pasado y la historia), cómo se calculan las variaciones sin confundir un porcentaje con un punto porcentual, y cómo se dibujan en una tarjeta de indicador, un sparkline, un gráfico de bala y un semáforo. Harás tres laboratorios y una práctica con pandas y matplotlib.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html.

Es el martes 1 de diciembre de 2026, ocho de la mañana. **Tomás Quintero**, analista de inteligencia de negocios (BI, *Business Intelligence*) de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados), terminó anoche el cierre de noviembre y publicó en el tablero de ventas una tarjeta con un número grande: **US$8,30 M**. Diez minutos después le llega un mensaje de **Valeria Saavedra**, la directora financiera: «¿Y?».

Valeria tiene razón. Ella no sabe si 8,30 millones es un buen mes o un mal mes. Para saberlo tendría que recordar la meta (8,5 millones), lo que se vendió en octubre y lo que se vendió hace un año, hacer las restas de cabeza y decidir. Casi nadie lo hace: mira el número, asiente y sigue. Tomás decide entonces tres cosas antes de volver a publicar: **qué comparaciones poner junto al número**, **cómo mostrar las diferencias** sin que un porcentaje se confunda con otro, y **qué gráficos pequeños** caben en la tarjeta sin convertirla en un cartel.

Este capítulo sigue ese arreglo. Los datos son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar. Las marcas de software son ejemplos públicos del mercado, no recomendaciones. Los datos del curso están publicados en [`ventas-mensuales.csv`](https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-mensuales.csv), que usarás en la práctica.

## Una cifra sola no dice nada: contra la meta, contra el mes pasado y contra el mismo mes del año pasado

> **Imagínalo así.** El kilo de tomates. Si te dicen «los tomates están a US$1,20 el kilo», no sabes si es caro o barato. Para decidir si compras, tu cabeza hace cuatro comparaciones sin que te des cuenta: **contra lo que estás dispuesto a pagar** (tu meta: «hasta US$1,00»), **contra lo que pagaste la semana pasada**, **contra lo que pagabas en esta misma época el año pasado** (porque en verano siempre están más baratos) y **contra lo que suelen costar** (si siempre cuestan 1,20, no hay novedad; si venían a 0,80, algo pasó). Cada comparación responde una pregunta distinta, y la cifra sola no responde ninguna.

Un indicador es, como se vio en «Definir indicadores», una cifra con una referencia y una decisión (capítulo [1](https://aaramirez.github.io/definicion-de-indicadores/01-de-la-cifra-al-indicador.html)). En un tablero, la referencia se pone **al lado del número**, y suele ser una de estas cuatro:

- **Contra la meta** (*target*): «¿cumplí lo que me propuse?». Es la comparación que más pesa en una decisión, porque es la única que dice si hay que actuar. En noviembre, 8,30 ÷ 8,5 = **97,6 %**: faltaron US$0,20 M para la meta.
- **Contra el periodo anterior** (**mes contra mes**, *month over month*, MoM): «¿voy mejor o peor que hace poco?». Octubre vendió 8,40 M, así que noviembre fue **−1,2 %**. Detecta cambios recientes, pero se ve afectada por la temporada.
- **Contra el mismo periodo del año anterior** (**interanual**, *year over year*, YoY): «¿voy mejor o peor que en la misma época?». Noviembre de 2025 vendió 7,94 M, así que noviembre de 2026 fue **+4,5 %**. Quita el efecto de la temporada, pero arrastra lo que pasó el año pasado.
- **Contra su historia**: «¿es un valor normal para este indicador?». Se muestra con una línea pequeña, el *sparkline* (más abajo), que deja ver los últimos 12 o 13 meses de un vistazo.

Mira lo que pasó con noviembre: las tres primeras comparaciones **no dicen lo mismo**. Contra la meta, el mes quedó por debajo; contra octubre, bajó; contra el año pasado, creció. Los tres números son ciertos, y la conclusión depende de a cuál le pongas más atención. Por eso un tablero bien hecho muestra la **comparación que sostiene la decisión** y deja las otras en segundo plano (la meta, en primer lugar, para quien debe cumplirla). Y por eso el «¿y?» de Valeria no se contesta con un número más, sino con la comparación correcta.

*Diagrama: **Una cifra y sus cuatro puntos de comparación.** En el centro, las ventas de noviembre de 2026: US$8,30 M. De ahí salen cuatro flechas, cada una con la pregunta que responde. Contra la meta de 8,5 M: «¿cumplí?», 97,6 %, faltaron 0,20 M. Contra octubre, 8,40 M: «¿voy mejor que hace poco?», menos 1,2 %. Contra noviembre de 2025, 7,94 M: «¿mejor que en la misma época?», más 4,5 %. Contra la historia de 13 meses: «¿es un valor normal?», dibujada con un sparkline. Una franja inferior avisa que las tres primeras no coinciden en la conclusión y que el tablero debe decir cuál sostiene la decisión.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-diagrama-1))

## Variación absoluta y porcentual, y los puntos porcentuales cuando el indicador ya es un porcentaje

Comparar es restar y, casi siempre, dividir. Hay tres formas de decir «cuánto cambió», y cada una responde algo distinto.

- La **variación absoluta** (*absolute change*) es la resta, en las unidades del indicador: valor nuevo − valor de referencia. Ventas: 8,30 − 8,40 = **−0,10 M**, es decir, 100 mil dólares menos que en octubre. Dice cuánto, en dinero, cajas o pedidos.
- La **variación porcentual** (*percentage change*) es esa resta dividida entre la referencia: lo que cambió, medido contra de dónde se partió. Ventas: −0,10 ÷ 8,40 = **−1,2 %**. Dice cuánto cambió en proporción, y permite comparar cosas de tamaño distinto: 100 mil dólares es mucho para una región pequeña y poco para toda la empresa.
- El **punto porcentual** (**pp**, *percentage point*) es la variación absoluta de un indicador que **ya es un porcentaje**. Si el OTIF (*On Time In Full*, pedidos completos a tiempo) sube de 88 % a 92 %, la resta es **+4 pp**, no «+4 %». Esos 4 pp, en variación porcentual, son 4 ÷ 88 = +4,5 %. Son dos formas de decir lo mismo, y no son lo mismo.

La confusión entre ambos produce frases ambiguas que aparecen en los tableros todos los días. Con un par de ejemplos de Alimentos Ejemplo:

| Indicador | De | A | Variación en pp | Variación porcentual |
|---|---|---|---|---|
| OTIF | 88 % | 92 % | **+4 pp** | +4,5 % |
| Margen EBITDA | 20 % | 22 % | **+2 pp** | +10 % |
| Quiebre de stock (% de líneas pedidas) | 4,0 % | 2,0 % | **−2 pp** | −50 % |

«El quiebre de stock bajó 50 %» y «bajó 2 puntos» describen el mismo hecho, y el primero suena a catástrofe resuelta mientras el segundo suena a una mejora. Si quien lee no sabe cuál es cuál, entiende lo que no es. La regla del tablero: **si el indicador es un porcentaje, la variación se escribe en pp** y, si se agrega la porcentual, se aclara («−2 pp, es decir, la mitad»).

Hay dos cuidados más con la variación porcentual. Primero, **depende de la base**: pasar de 100 a 50 es −50 %, pero para volver de 50 a 100 hay que subir +100 %. Por eso una caída grande y su recuperación nunca «se compensan» en porcentajes. Segundo, **con bases muy pequeñas un porcentaje se dispara**: un producto que pasa de 10 a 30 cajas vendidas crece +200 % y apenas mueve el negocio. Cuando la base es pequeña, conviene mostrar la absoluta primero.

*Diagrama: **Tres formas de decir cuánto cambió.** Tres filas. Ventas, de 8,40 M a 8,30 M: variación absoluta, menos 0,10 M; porcentual, menos 1,2 por ciento; en puntos porcentuales no aplica porque no es un porcentaje. OTIF, de 88 por ciento a 92 por ciento: absoluta y en puntos, más 4 pp; porcentual, más 4,5 por ciento (4 entre 88). Quiebre de stock, de 4,0 por ciento a 2,0 por ciento: menos 2 pp; porcentual, menos 50 por ciento. Una nota marca la regla: si el indicador ya es un porcentaje, la variación se escribe en pp y, si se agrega la porcentual, se aclara.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-diagrama-2))

## La tarjeta de KPI (*Key Performance Indicator*, indicador clave de desempeño): valor, comparación y flecha, sin adornos

Con la meta y las comparaciones decididas, Tomás rediseña la tarjeta. Una **tarjeta de indicador** (*KPI card*) es un recuadro que muestra un solo indicador con lo mínimo para leerlo: un **título** (qué se mide y de qué periodo), el **valor** en grande, la **comparación** principal con su **flecha** y su palabra («cumplida», «atrasada»), dos o tres comparaciones más pequeñas y, a veces, un *sparkline* y la **fecha de corte** (*cutoff date*, hasta cuándo llegan los datos). La nueva tarjeta de ventas dice:

- Título: «Ventas del mes · noviembre 2026».
- Valor: **US$8,30 M**.
- Comparación principal: «97,6 % de la meta (US$8,5 M)» y el estado: amarillo, con la palabra «Atrasado» (el semáforo de ritmo del [capítulo 3](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html): de 95 % a menos de 100 %; como el mes ya cerró, puede añadirse «meta no cumplida»).
- Comparaciones secundarias: ▼ −1,2 % contra octubre; ▲ +4,5 % contra noviembre de 2025.
- Sparkline de 13 meses y «Datos al 30-11-2026».

Tres reglas la mantienen limpia. **La flecha indica la dirección, no si es bueno o malo**: una flecha hacia abajo en los reclamos es una buena noticia, y por eso el color y la palabra («mejor», «peor») deben decir el juicio. **Un solo juicio principal**: si cada comparación tiene su propio color, la tarjeta se parece a un árbol de Navidad. **Nada de decoración**: sin bordes gruesos, sombras ni fondos degradados, que ocupan atención sin informar (el [capítulo 10](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html) lo explica con Tufte).

*Diagrama: **Anatomía de una tarjeta de indicador.** La tarjeta de ventas de noviembre en el centro, con siete llamadas numeradas. 1: el título, «Ventas del mes · noviembre 2026». 2: el valor, US$8,30 M, lo más grande de la tarjeta. 3: la comparación principal contra la meta, 97,6 % de 8,5 M, con el estado «Atrasado» escrito además del color amarillo. 4: las dos comparaciones secundarias, menos 1,2 % contra octubre y más 4,5 % contra noviembre de 2025, con su flecha. 5: el sparkline de 13 meses con el último punto marcado. 6: la fecha de corte, «Datos al 30-11-2026». 7: lo que no lleva: bordes gruesos, sombras ni fondo degradado.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-diagrama-3))

> **Laboratorio interactivo: Tarjeta de KPI**
>
> Cambia el valor, la meta y las comparaciones de las ventas de Alimentos Ejemplo (o pasa a otro indicador: uno que se quiere subir y uno que se quiere bajar) y mira cómo cambian la flecha, el color y el texto. Alterna entre variación absoluta y porcentual, y mira en el OTIF cuándo un cambio se dice en pp. Verás que dos comparaciones del mismo número pueden decirte «mejor» y «peor» a la vez.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-lab-1

### Con qué se hace hoy

La tarjeta es el elemento más repetido de las herramientas de BI. En **Power BI**, el visual de KPI pide una medida base, un valor objetivo y un umbral ([documentación de Microsoft](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-kpi)). En **Grafana**, el panel *stat* muestra el último valor, el cambio en porcentaje y un *sparkline* de fondo ([documentación de Grafana](https://grafana.com/docs/grafana/latest/panels-visualizations/visualizations/stat/)). Tableau, Data Studio (antes Looker Studio), Metabase y Apache Superset tienen sus equivalentes, y en una hoja de cálculo se arma con celdas y formato condicional. Los capítulos [14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html) y [15](https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html) las comparan y construyen una a mano. Un asistente de inteligencia artificial (IA, *Artificial Intelligence*) puede dibujar la tarjeta en segundos, pero **la meta, el periodo de comparación y qué significa «bueno» los tiene que decidir una persona** (capítulo 16).

## *Sparkline*: la línea mínima que muestra la historia dentro de la tarjeta

Un **sparkline** (*sparkline*, línea mínima) es un gráfico de líneas muy pequeño, sin ejes ni números, que cabe dentro de una tarjeta, de una celda o de una frase. Edward Tufte, un autor de referencia sobre el diseño de la información, popularizó el término en 2006 en su libro *Beautiful Evidence*, y lo describió como un gráfico «denso en datos, simple en diseño y del tamaño de una palabra» (así lo recoge la [entrada de Wikipedia sobre *sparkline*](https://en.wikipedia.org/wiki/Sparkline)). Su valor no está en leer un número exacto, sino en ver **la forma**: si sube, si baja, si tiene temporada, si el último punto es raro.

El sparkline de la tarjeta de ventas muestra 13 meses, de noviembre de 2025 a noviembre de 2026. ¿Por qué 13 y no 12? Porque así el primer punto es el mismo mes del año anterior y el ojo puede comparar los dos extremos. Lo que se ve: un pico altísimo en diciembre de 2025 (10,20 M), una caída en enero y febrero (7,55 y 7,30 M) y desde marzo una meseta alrededor de 8 a 8,5 M. El último punto, el de noviembre, se marca con un círculo. Eso responde la pregunta de la historia: **noviembre está dentro de lo habitual de 2026**.

Cuatro reglas para un buen sparkline:

- **Sin ejes ni cuadrícula**, pero con el **último punto marcado** (y, si ayuda, el máximo y el mínimo).
- **Misma escala vertical en una familia de tarjetas** que se comparan entre sí; con escalas distintas, una variación pequeña se ve como un terremoto.
- **Altura y ancho proporcionados**: ni una raya plana ni un pico vertical; en la tarjeta ocupa el ancho y unos 30 a 40 píxeles de alto.
- **Un solo tramo de tiempo, el mismo en todas las tarjetas**: 13 meses aquí, o las últimas 8 semanas en un tablero táctico.

Las hojas de cálculo lo tienen incorporado: Google Sheets con la función [`SPARKLINE`](https://support.google.com/docs/answer/3093289) y Excel con sus «minigráficos», y Grafana lo trae en el panel *stat* (visto arriba). El [capítulo 5](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html) enseña a suavizar esa línea para ver la **tendencia** (*trend*).

## *Bullet chart* (gráfico de bala): la alternativa honesta al velocímetro

El **velocímetro** (*gauge*) es el reloj semicircular con una aguja y tres zonas de colores. Es el gráfico más pedido en los tableros y uno de los peores para un indicador de negocio. Stephen Few, el creador del [*bullet graph*](https://en.wikipedia.org/wiki/Bullet_graph) (**gráfico de bala**, *bullet chart* o *bullet graph*), lo diseñó como reemplazo, por tres defectos de los medidores y velocímetros: muestran muy poca información, ocupan demasiado espacio y se llenan de decoración inútil. La [especificación oficial](https://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf) (Perceptual Edge, de 2006 a 2013; última revisión de octubre de 2013) describe cinco componentes:

1. **Un rótulo** que nombra la medida.
2. **Una escala lineal** con marcas.
3. **La medida principal**: una **barra** delgada (un tercio del alto del recuadro), que normalmente parte de cero.
4. **Una o dos medidas de comparación**: una **línea perpendicular** corta, por ejemplo la meta o el año pasado.
5. **De dos a cinco rangos de fondo** que declaran lo bueno y lo malo; se pintan con **intensidades de un solo color** (de oscuro a claro), de modo que los distinga también quien no ve los colores.

Para las ventas de noviembre, el bullet se lee de izquierda a derecha: la barra llega a 8,30; la raya vertical está en 8,5 (la meta); la barra no la alcanza y se queda en el rango intermedio, «atrasado». Todo en una franja de 40 píxeles de alto y 500 de ancho, contra un velocímetro, que ocupa más del doble de espacio. Y en un bullet se pueden **apilar** cuatro o seis indicadores, uno bajo otro, con la misma escala de lectura, cosa que no se hace con velocímetros sin que parezcan un tablero de avión.

*Diagrama: **El bullet chart anotado.** Un gráfico de bala horizontal con las ventas de noviembre de 2026 en una escala de 0 a 10 millones de dólares. Fondo: tres rangos en intensidades de gris, de oscuro a claro: menos de 8,075 M (por debajo del 95 % de la meta), de 8,075 a 8,5 M (atrasado) y de 8,5 a 10 M (meta cumplida). Una barra negra delgada llega a 8,30 M. Una raya vertical marca la meta de 8,5 M y otra más suave el año pasado, 7,94 M. Cinco llamadas señalan: rótulo, escala, medida principal, medida de comparación y rangos. Al lado, el velocímetro del mismo dato, con su aguja y sus tres zonas de color, ocupa más del doble de espacio y no tiene dónde poner la comparación con el año pasado.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-diagrama-4))

El velocímetro no es inútil en todo: sirve cuando un valor oscila y hay que ver «cuánto falta para el límite», como la temperatura de una cámara de frío. Para metas de negocio, que es lo que Valeria pregunta, el bullet es más honesto y más pequeño. El [capítulo 12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html) vuelve sobre el velocímetro como una de las trampas.

> **Laboratorio interactivo: Velocímetro contra bullet chart**
>
> El mismo indicador dibujado dos veces: como velocímetro y como gráfico de bala. Cambia el valor y la meta y mira cuál deja ver mejor la distancia a la meta y el rango. Con el botón de reto, los números se esconden: estima el valor con cada gráfico y comprueba cuál te acercó más. Al final, pasa a cuatro indicadores a la vez y mira cuánto espacio ocupa cada diseño.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-lab-3

## Semáforos bien hechos: umbrales acordados, indicadores que se quieren subir y los que se quieren bajar, y qué hacer con el amarillo

El **semáforo** (*RAG status*, de *Red, Amber, Green*; *traffic light*) pinta un indicador de verde, amarillo o rojo para que se lea en un segundo. Es potente y por eso se abusa de él. Tres condiciones lo mantienen honesto.

**1. Umbrales acordados.** Un **umbral** (*threshold*) es el valor donde cambia el color. Si cada tablero lo escribe a su manera, el mismo OTIF es rojo para Federico y amarillo para Marcela. Los umbrales se acuerdan **una vez**, se escriben en la ficha del indicador y se aplican en todas partes. Cómo se calculan (con la variación natural del indicador, para que el rojo no aparezca por azar) es tema del [capítulo 9 de «Definir indicadores»](https://aaramirez.github.io/definicion-de-indicadores/09-metas-y-umbrales.html); este curso solo **muestra** los colores. Para el OTIF de Alimentos Ejemplo, el ejemplo usa verde desde 92 %, amarillo de 89 % a menos de 92 % y rojo por debajo de 89 %; son cifras ilustrativas, porque la ficha del OTIF se escribe en enero de 2027 (capítulo 13).

**2. La polaridad.** La **polaridad** (*polarity*) dice si el indicador es mejor cuando sube o cuando baja. El OTIF y las ventas se quieren **subir**; los reclamos por millón de cajas, el quiebre de stock y el costo de material por caja se quieren **bajar**. Un semáforo que ignora la polaridad pinta de verde a quien empeoró. En el laboratorio verás el error: con la polaridad apagada, los reclamos de 2.400 por millón de cajas aparecen en verde.

**3. Qué hacer con el amarillo.** El rojo se atiende y el verde se olvida; el amarillo es el color problemático. Tiene que significar algo concreto: «bajo la meta, pero dentro de lo normal: mirar la tendencia; si dos periodos seguidos, escalar». Un amarillo permanente se vuelve invisible. Y el semáforo siempre lleva **texto además del color** («Rojo: por debajo de 89 %»), porque hay lectores que no distinguen bien el rojo del verde (el [capítulo 11](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html) lo trata). Una última regla: un tablero en que todo es verde o todo es rojo no informa; si pasa, los umbrales están mal puestos.

*Diagrama: **Dos indicadores, dos polaridades.** Dos reglas horizontales. Arriba, el OTIF, que se quiere subir: de izquierda a derecha, rojo por debajo de 89 %, amarillo de 89 % a menos de 92 % y verde desde 92 %; el valor 88 % cae en rojo. Abajo, los reclamos por millón de cajas, que se quieren bajar: de izquierda a derecha, verde hasta 2.000, amarillo de 2.000 a 2.600 y rojo por encima de 2.600; el valor 2.400 cae en amarillo. Debajo de cada regla, el texto que acompaña al color: «Rojo: por debajo de 89 %» y «Amarillo: mirar la tendencia». Una nota advierte que, con la polaridad al revés, los 2.400 reclamos se verían verdes.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-diagrama-5))

> **Laboratorio interactivo: Semáforo con umbrales**
>
> Tres indicadores de Alimentos Ejemplo: uno que se quiere subir (OTIF) y dos que se quieren bajar (reclamos por millón de cajas y costo de material por caja). Mueve los umbrales verde y rojo de cada uno, o prueba los juegos «exigentes», «acordados» y «flojos», y cuenta cuántos cambian de color con el mismo dato. Activa «ignorar la polaridad» para ver el error clásico.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-lab-2

## Interanual contra mes anterior: cuándo cada comparación engaña

Las dos comparaciones con el tiempo, MoM e YoY, tienen un punto ciego cada una.

**El mes anterior engaña cuando hay temporada** (**estacionalidad**, *seasonality*: lo que se repite igual cada año). Diciembre de 2025 vendió 10,20 M y enero de 2026, 7,55 M: una variación mes contra mes de **−26,0 %**. Ninguna alarma debería sonar, porque todos los años diciembre es el mes alto y enero vuelve a la normalidad. Si la tarjeta de enero muestra una flecha roja de −26 %, el comité pierde una reunión en explicar lo que ya se sabe. Y al revés: un octubre que «sube 12 %» contra septiembre puede ser solo la temporada. Contra el mes anterior se comparan bien los indicadores **sin temporada** (la tasa de reclamos, por ejemplo) y los periodos muy cortos.

**El año pasado engaña cuando el calendario o la base cambian.** Noviembre de 2026 tuvo 21 **días hábiles** (*business days*, los de trabajo, sin fines de semana ni feriados); noviembre de 2025, 20. Un día más de trabajo hace subir las ventas sin que nada haya mejorado. Si se divide cada mes por sus días hábiles (una cuenta sencilla, que el [capítulo 4](https://aaramirez.github.io/tableros-de-indicadores/04-calendario-y-cierre.html) afina), noviembre de 2026 vendió unos US$395 mil por día hábil y noviembre de 2025, US$397 mil: el **+4,5 % interanual** se vuelve **−0,4 %**. Una buena parte del crecimiento que mostraba la tarjeta era un día más en el calendario. Hay una segunda trampa: la **base anormal**. En agosto de 2026 la línea de pastas estuvo parada dos semanas y las ventas bajaron cerca de 10 % en ese tramo; si en agosto de 2027 todo vuelve a la normalidad, el interanual de ese mes se verá inflado por un año pasado malo, y nadie habrá hecho nada mejor. Y una tercera: **cambió la definición**. Si «cliente activo» se cuenta distinto desde enero, el interanual compara dos cosas que no son iguales.

| Comparación | Cuándo sirve | Cuándo engaña |
|---|---|---|
| Contra la **meta** | Siempre que la meta esté bien puesta y repartida en el tiempo | Si la meta se reparte parejo por día (capítulo 3) o se fijó sin mirar el calendario |
| Contra el **mes anterior** | Indicadores sin temporada; periodos cortos | Diciembre contra enero; cualquier mes con temporada |
| Contra el **año pasado** | Indicadores con temporada | Días hábiles distintos; un año pasado anormal; cambio de definición |
| Contra la **historia** | Para ver si el valor es habitual | Con pocos puntos o con un cambio de régimen (capítulo 7) |

La regla práctica: **muestra el año pasado en los indicadores con temporada, el mes anterior en los que no la tienen, y en los dos casos di cuál es la base** («+4,5 % contra nov. 2025, que tuvo un día hábil menos»). Si hay mucha temporada, el [capítulo 5](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html) enseña a **desestacionalizar** (*seasonal adjustment*, quitar el efecto de la temporada) para que enero y diciembre se comparen en igualdad.

*Diagrama: **Cuándo engaña cada comparación.** Arriba, la serie mensual de ventas de diciembre de 2025 a noviembre de 2026 como línea, con un pico en diciembre. Una flecha roja de diciembre a enero marca «mes contra mes: menos 26,0 por ciento», con la nota «es la temporada, no una caída». Abajo, dos barras de noviembre. Noviembre de 2025: 7,94 M con 20 días hábiles, 397 mil por día hábil. Noviembre de 2026: 8,30 M con 21 días hábiles, 395 mil por día hábil. Entre las barras: «interanual: más 4,5 por ciento; por día hábil: menos 0,4 por ciento».* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html#02-diagrama-6))

### Práctica (en la terminal): Dibuja la tarjeta de KPI con sparkline de las ventas de noviembre

Vas a calcular las tres comparaciones de las ventas de noviembre de 2026 y a dibujar la tarjeta con pandas y matplotlib. Necesitas Python 3.9 o posterior ([programacion-python](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html) explica los entornos virtuales y `pip`). Un **entorno virtual** (*virtual environment*) es una carpeta aislada con sus propias bibliotecas, para no tocar el Python del sistema. Crea una carpeta de trabajo y, dentro, el entorno:

```
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install pandas matplotlib

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pandas matplotlib
```

Guarda este programa como `tarjeta.py`. Lee los datos publicados del curso (sin descargar nada a mano) y guarda la tarjeta en `tarjeta.png`:

```
import pandas as pd
import matplotlib.pyplot as plt

URL = "https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-mensuales.csv"
d = pd.read_csv(URL).set_index("mes")

mes, anterior, mismo_mes = "2026-11", "2026-10", "2025-11"
valor = d.loc[mes, "ventas_usd"]
meta = d.loc[mes, "meta_usd"]
oct_ = d.loc[anterior, "ventas_usd"]
ano = d.loc[mismo_mes, "ventas_usd"]

print(f"Ventas {mes}: US${valor / 1e6:.2f} M")
for nombre, ref in [("meta", meta), ("mes anterior", oct_), ("año pasado", ano)]:
    print(f"  contra {nombre}: {valor - ref:+,.0f} USD ({valor / ref - 1:+.1%})")

# La misma comparación, por día hábil
por_dia = d["ventas_usd"] / d["dias_habiles"]
print(f"Por día hábil: {por_dia[mes]:,.0f} (nov. 2026), {por_dia[anterior]:,.0f} (oct.), {por_dia[mismo_mes]:,.0f} (nov. 2025)")
print(f"  contra octubre: {por_dia[mes] / por_dia[anterior] - 1:+.1%}; contra nov. 2025: {por_dia[mes] / por_dia[mismo_mes] - 1:+.1%}")

# Sparkline: 13 meses, de noviembre de 2025 a noviembre de 2026
serie = d.loc["2025-11":"2026-11", "ventas_usd"] / 1e6

fig, ax = plt.subplots(figsize=(4, 2.4))
ax.axis("off")
ax.text(0, 1.0, "Ventas del mes · noviembre 2026", fontsize=10, color="#56607a", va="top", transform=ax.transAxes)
ax.text(0, 0.78, f"US${valor / 1e6:.2f} M", fontsize=26, weight="bold", color="#172036", va="top", transform=ax.transAxes)
ax.text(0, 0.48, f"{valor / meta:.1%} de la meta (US${meta / 1e6:.1f} M)", fontsize=10, color="#172036", va="top", transform=ax.transAxes)

def flecha(x):
    return "▲" if x > 0 else "▼"

m1, m2 = valor / oct_ - 1, valor / ano - 1
ax.text(0, 0.36, f"{flecha(m1)} {m1:+.1%} vs octubre   {flecha(m2)} {m2:+.1%} vs nov. 2025", fontsize=9, color="#56607a", va="top", transform=ax.transAxes)

sp = fig.add_axes([0.05, 0.04, 0.9, 0.26])
sp.plot(range(len(serie)), serie.values, color="#2a4fd6", linewidth=1.5)
sp.scatter([len(serie) - 1], [serie.values[-1]], color="#d4492f", zorder=3)
sp.axis("off")

fig.savefig("tarjeta.png", dpi=150, bbox_inches="tight")
print("Guardado: tarjeta.png")
```

Ejecútalo y abre `tarjeta.png`:

```
python tarjeta.py
```

1. Compara las tres líneas de «contra…» con las del texto (Python escribe el punto decimal en lugar de la coma).
2. Cambia `mes`, `anterior` y `mismo_mes` a `"2026-10"`, `"2026-09"` y `"2025-10"`, y vuelve a correrlo.
3. Cambia `figsize` a `(2, 1.2)` y mira qué se pierde de la tarjeta al achicarla.

**Qué observar:** el mismo dato se lee distinto según la comparación: contra la meta, −2,4 % (−200.000 dólares); contra octubre, −1,2 %; contra noviembre de 2025, +4,5 %. La comparación que pongas en el titular de la tarjeta marca el tono, y la que debería sostener la decisión es la meta. Mira también las líneas por día hábil: contra octubre sube +3,5 % y contra noviembre de 2025 baja −0,4 %, porque los meses tuvieron 22, 21 y 20 días hábiles; el interanual positivo se debe en buena parte a un día más. Y en el sparkline, el pico de diciembre de 2025 domina la escala y aplasta el resto: con 13 puntos, la temporada manda sobre el detalle.

### La tarjeta de Tomás, terminada

Tomás vuelve a publicar la tarjeta a las nueve y cuarto. Valeria no escribe «¿y?»: escribe «Atrasado, pero cerca. ¿Qué pasó con la última semana?». Esa pregunta, sobre el ritmo del mes, se contesta con las cuentas de ritmo del [capítulo 3](https://aaramirez.github.io/tableros-de-indicadores/03-avance-y-run-rate.html), sin que importe en qué orden se lean los capítulos. Y **Marcela Bustos**, la gerenta comercial, mira la misma tarjeta y pregunta: «el interanual es bueno, pero ¿y por día hábil?». Es la señal de que la tarjeta ya hace su trabajo: **deja de contestar «cuánto» y empieza a provocar «por qué»**.

La idea clave: **Un indicador se lee contra algo: la meta, su pasado reciente y el mismo periodo del año anterior; sin comparación es solo una cifra.**

### Pruébate

- **¿Cuáles son los cuatro puntos de comparación que dan sentido a una cifra?**
  Respuesta: La meta, el periodo anterior (mes contra mes), el mismo periodo del año anterior (interanual) y su historia, que se muestra con un sparkline.
- **Las ventas de noviembre fueron 8,30 M, la meta 8,5 M, octubre 8,40 M y noviembre de 2025 7,94 M. ¿Cuánto es cada variación?**
  Respuesta: Contra la meta, −0,20 M (97,6 % de la meta, −2,4 %); contra octubre, −0,10 M, −1,2 %; contra noviembre de 2025, +0,36 M, +4,5 %.
- **El OTIF sube de 88 % a 92 %. ¿Cuál es la variación en pp y cuál la porcentual?**
  Respuesta: +4 pp (92 − 88) y +4,5 % (4 ÷ 88).
- **¿Por qué la flecha de una tarjeta no basta para decir si algo está bien?**
  Respuesta: Porque la flecha da la dirección, no el juicio: una flecha hacia abajo en los reclamos es una buena noticia. El juicio lo dan el color, la palabra y la polaridad del indicador.
- **¿Qué pone un bullet chart que no pone un velocímetro?**
  Respuesta: Una escala lineal, la comparación (meta o año pasado) como una raya, y rangos de fondo; todo en una franja pequeña y apilable con otros indicadores.
- **¿Qué es la polaridad y qué pasa si el semáforo la ignora?**
  Respuesta: Es si el indicador es mejor cuando sube o cuando baja; si se ignora, un indicador que se quiere bajar y sube aparece en verde.
- **¿Por qué el +4,5 % interanual de noviembre de 2026 engaña?**
  Respuesta: Porque noviembre de 2026 tuvo 21 días hábiles y noviembre de 2025 tuvo 20; por día hábil, la variación es −0,4 %.
- **¿Por qué una variación mes contra mes de −26 % de diciembre a enero no es una alarma?**
  Respuesta: Porque diciembre es el mes alto del año por la temporada; se compara con el mismo mes del año anterior o se desestacionaliza.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la tasa de crecimiento anual compuesta (CAGR, *Compound Annual Growth Rate*) y cuándo conviene sobre la variación interanual?
   Pista: busca «CAGR fórmula».
2. ¿Qué es un índice de base 100 y cómo permite comparar dos series de tamaños muy distintos en un mismo gráfico?
   Pista: busca «índice base 100 serie».
3. ¿Qué significa «banking to 45 degrees» de William Cleveland y qué dice sobre el alto y el ancho de un sparkline?
   Pista: busca «banking to 45 degrees Cleveland».
4. ¿Por qué el color del semáforo varía y por qué algunos tableros agregan un cuarto estado gris para «sin dato»?
   Pista: busca «RAG status no data grey».

### Para saber más

- [Wikipedia: Sparkline](https://en.wikipedia.org/wiki/Sparkline) · lectura
- [Wikipedia: Bullet graph](https://en.wikipedia.org/wiki/Bullet_graph) · lectura
- [Perceptual Edge: especificación del bullet graph (PDF)](https://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf) · especificación de Stephen Few
- [Google Sheets: función SPARKLINE](https://support.google.com/docs/answer/3093289) · documentación
- [Power BI: visual de KPI](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-kpi) · documentación
- [Grafana: visualización Stat](https://grafana.com/docs/grafana/latest/panels-visualizations/visualizations/stat/) · documentación
- [Curso «Definir indicadores»: metas y umbrales](https://aaramirez.github.io/definicion-de-indicadores/09-metas-y-umbrales.html) · de la misma biblioteca
- [Curso «Analítica de datos para el negocio»: contar una historia con datos](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html) · de la misma biblioteca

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

---

# Principios de diseño: Few, Tufte y la relación datos-tinta

*El lunes 4 de enero de 2027, Ricardo Benavides le dice a Tomás Quintero que mira el tablero estratégico durante un minuto y todavía no sabe si van bien, y Marcela Bustos cuenta catorce gráficos en el suyo. Tomás empieza a rediseñar sus tableros con las ideas de dos autores que fundaron la visualización de datos para negocios: Edward Tufte y Stephen Few. Este capítulo enseña la relación datos-tinta, el adorno innecesario y el factor de mentira como idea, la jerarquía visual, los pequeños múltiplos y la prueba de los cinco segundos. Harás tres laboratorios y una práctica en el navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html.

El lunes 4 de enero de 2027, **Ricardo Benavides**, director general de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), abre el **tablero estratégico** (*strategic dashboard*) que le hizo **Tomás Quintero**, el analista de inteligencia de negocios (BI, *Business Intelligence*), y comenta sin enojo: «Lo miro un minuto y todavía no sé si vamos bien». **Marcela Bustos**, la gerenta comercial, es más directa sobre el suyo: «Tiene catorce gráficos y no sé por dónde empezar». Los datos están bien. Lo que falla es cómo se ven.

Tomás no cambia ninguna cifra. Cambia el diseño, con dos autores que le dieron reglas a este oficio: **Edward Tufte**, que fijó la idea de que un gráfico debe mostrar datos y nada más, y **Stephen Few**, que la llevó a los tableros de negocio. Este capítulo recorre lo que aprende, y lo que hace con los siete indicadores del tablero estratégico: ventas del mes (US$8,30 M), margen **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, resultado antes de intereses, impuestos, depreciación y amortización; 20 %), **OTIF** (*On Time In Full*, pedidos completos y a tiempo; 88 %), reclamos (2.400 por millón de cajas), **NPS** (*Net Promoter Score*, índice neto de recomendación) de cuentas clave (+18), clientes activos (200.000) y costo de material por caja (13,50 USD).

Todos los datos son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar. Lo que se dice de autores y de productos lleva su fuente. De los capítulos anteriores usamos el tablero estratégico y su pregunta ([capítulo 1](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html)) y la tarjeta con su comparación ([capítulo 2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html)). Más adelante, qué gráfico y qué color ([capítulo 11](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html)) y las trampas con el cálculo detallado del factor de mentira ([capítulo 12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html)).

## El cartel de la carretera: se lee a 100 kilómetros por hora o no sirve

Un cartel de carretera tiene un problema que ningún tablero tiene: el conductor pasa a 100 kilómetros por hora, unos 28 metros por segundo, y no puede detenerse a leer. Por eso el cartel dice una sola cosa («Curva, 40») con letras grandes, y no hay nada más. Nadie le agrega un degradado ni una foto del paisaje.

Un tablero está en la misma situación aunque no lo parezca. La persona lo mira entre dos reuniones, de pie, con una pregunta en la cabeza. Stephen Few define el tablero justamente así: «una presentación visual de la información más importante que se necesita para lograr uno o varios objetivos, consolidada y organizada en una sola pantalla para que la información pueda monitorearse **de un vistazo**» ([«Dashboard Confusion», 2004](https://www.perceptualedge.com/articles/ie/dashboard_confusion.pdf)). Y lo compara, igual que el capítulo 1, con el tablero de un automóvil.

De ahí sale el criterio de este capítulo: **un tablero se lee en cinco segundos o no cumple su trabajo**. No porque la gente sea impaciente, sino porque la memoria de trabajo es corta. Few lo explica en otro artículo: la memoria de corto plazo solo retiene de tres a siete trozos de información a la vez, y un diseño que la sobrecarga obliga al lector a ir y venir con la vista ([«Tapping the Power of Visual Perception», 2004](https://www.perceptualedge.com/articles/ie/visual_perception.pdf)).

*Diagrama: **El cartel y el tablero.** A la izquierda, un cartel de carretera con un solo mensaje en letras grandes, «Curva, 40 km/h», que se lee a 28 metros por segundo. A la derecha, la tarjeta de ventas del mes de Alimentos Ejemplo: el mensaje principal en grande (US$8,30 M) y el contexto pequeño debajo (97,6 % de la meta, atrasado, −1,2 % contra octubre, +4,5 % **interanual**, *year over year*). Los dos siguen el mismo principio: un mensaje principal grande, contexto pequeño y nada más.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-diagrama-1))

Edward Tufte publicó en 1983 *The Visual Display of Quantitative Information* (2.ª ed., 2001), el libro que dio nombre a casi todo lo que sigue ([Wikipedia: Edward Tufte](https://en.wikipedia.org/wiki/Edward_Tufte)). Few, que escribió *Information Dashboard Design* (2.ª ed., Analytics Press, 2013), es quien aplica esas ideas a una pantalla de negocio ([Perceptual Edge](https://www.perceptualedge.com/library.php)).

## Edward Tufte y la relación datos-tinta: quitar lo que no informa

Tufte inventó un modo de preguntarse qué sobra en un gráfico: contar la tinta. La **tinta de datos** (*data-ink*) es la que dibuja los datos: las barras, los puntos, las líneas. Todo el resto es tinta que no dice nada nuevo: bordes, sombras, rejillas, fondos, volumen. La **relación datos-tinta** (*data-ink ratio*) es la fracción de tinta total que se usa para mostrar datos ([Wikipedia: Misleading graph](https://en.wikipedia.org/wiki/Misleading_graph)):

> relación datos-tinta = tinta que muestra los datos ÷ tinta total del gráfico

Si el resultado es 100 %, todo lo dibujado es dato. Si es 30 %, siete de cada diez trazos compiten con el dato por la atención. La receta que propone Tufte es simple: borrar la tinta que no es dato y la **redundante** (la que repite lo que otro elemento ya dice). Lo dice con sus palabras: la decoración interior de un gráfico genera mucha tinta que no le dice nada nuevo al espectador; sea cual sea su causa, es tinta que no es dato o es tinta redundante, y a menudo es *chartjunk* ([Wikipedia: Chartjunk](https://en.wikipedia.org/wiki/Chartjunk)).

La figura anota un gráfico de barras de las ventas de noviembre por región, recargado a propósito, y cuenta su tinta con pesos inventados:

*Diagrama: **Relación datos-tinta anotada.** Un gráfico de barras de las ventas de noviembre de 2026 por región (Norte 3,32 M, Centro 2,91 M, Sur 2,08 M) con la meta de cada región, dibujado con degradado, marco grueso, rejilla densa, sombras y volumen 3D. A la derecha, el inventario con pesos ilustrativos: 56 puntos de tinta que informa (barras, marcas de meta, nombres y escala) y 110 de tinta que no informa. Relación datos-tinta: 56 ÷ 166 = 34 %. Sin adornos: 56 ÷ 56 = 100 %.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-diagrama-2))

Un matiz honesto, porque Tufte no es un dogma. Algunas investigaciones han encontrado que los gráficos con adornos se recuerdan mejor a largo plazo, aunque no se leen más rápido ([Wikipedia: Chartjunk, sección de investigación](https://en.wikipedia.org/wiki/Chartjunk)). Un gráfico de un folleto que quiere que lo recuerden es una cosa; un tablero que se mira cada semana para decidir es otra. Para un tablero, el criterio de Tufte es la mejor regla de partida. Y se aplica con juicio: un elemento redundante a veces ayuda (un valor escrito sobre la barra para quien no lee el eje), y entonces se queda.

> **Laboratorio interactivo: Quita tinta**
>
> Un gráfico de las ventas de noviembre de Alimentos Ejemplo por región, recargado con siete adornos: degradado, marco grueso, sombras, barras en 3D, rejilla densa, íconos decorativos y una leyenda para una sola serie. Desmarca los adornos de a uno y mira cómo sube la relación datos-tinta y baja el tiempo de lectura estimado. Después mide tu propia lectura con el cronómetro: primero con todo, luego con el gráfico limpio, y mira cuánto cambia el tiempo que te toma responder qué región vendió más.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-lab-1

**Con qué se hace.** Las herramientas de BI traen el recargado de fábrica y hay que apagarlo: en Power BI, Tableau o Data Studio (antes Looker Studio) se quitan las líneas de cuadrícula, los bordes y los fondos de cada visual; en Excel, con «Formato de gráfico» se borra la rejilla y el marco; en Grafana, los paneles pueden ser transparentes. Las plantillas de estilo (los *temas* de Power BI, por ejemplo, [documentación](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-report-themes)) permiten fijar esto una sola vez para todo el tablero.

## *Chartjunk* y el factor de mentira: cuando el dibujo exagera el dato

Tufte llamó **adorno innecesario** (*chartjunk*) a los elementos de un gráfico que no informan o que confunden: degradados, efectos 3D, ilustraciones que decoran, fondos con textura. Lo inventó en el libro de 1983 ([Wikipedia: Chartjunk](https://en.wikipedia.org/wiki/Chartjunk)). Casi siempre el adorno solo cuesta atención. Pero a veces va más lejos y **deforma** el dato.

Para medir ese daño, Tufte propone el **factor de mentira** (*lie factor*): el tamaño del efecto que muestra el dibujo dividido entre el tamaño del efecto que hay en los datos, donde «tamaño del efecto» es cuánto cambia el segundo valor respecto del primero ([Wikipedia: Misleading graph](https://en.wikipedia.org/wiki/Misleading_graph)). Un dibujo fiel da 1. Si da más de 1, exagera el cambio; si da menos, lo esconde.

Un ejemplo con las ventas de Alimentos Ejemplo. En octubre vendieron 8,40 M y en noviembre 8,30 M: una baja de 1,2 %. Si el gráfico de barras parte de cero, la barra de noviembre mide 1,2 % menos que la de octubre y el factor de mentira es 1,0. Si el eje se corta en 8,2, la barra de noviembre queda a la mitad de la de octubre: el dibujo muestra una baja de 50 % y el factor de mentira es 50 ÷ 1,2 = **42**. El dato dice que se vendió casi lo mismo y el dibujo grita que las ventas se derrumbaron. Nadie lo hizo para engañar: muchas herramientas cortan el eje solas para «aprovechar el espacio».

*Diagrama: **El factor de mentira, la idea.** Las ventas pasan de 8,40 M en octubre a 8,30 M en noviembre (−1,2 %). A la izquierda, barras desde cero: baja dibujada de 1,2 % y factor de mentira de 1,0. A la derecha, el eje cortado en 8,2: la barra de noviembre mide la mitad, baja dibujada de 50 % y factor de mentira de 42. La fórmula: tamaño del efecto en el dibujo ÷ tamaño del efecto en los datos.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-diagrama-3))

Aquí solo importa la idea: **la forma del gráfico no puede decir más que el dato**. El cálculo completo con tablas y todas las trampas que lo inflan (el eje cortado, la torta 3D, el doble eje, las áreas y volúmenes) están en el capítulo [12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html).

## Stephen Few y los tableros de un vistazo: una pantalla, lo importante primero

Few observa lo que pasa en las empresas: los tableros fracasan, dice, no por la tecnología sino por un mal diseño ([«Dashboard Design for Real-Time Situation Awareness»](https://www.perceptualedge.com/articles/Whitepapers/Dashboard_Design.pdf)). De sus textos salen tres reglas que Tomás adopta:

- **Una sola pantalla.** Un tablero que obliga a desplazarse o a cambiar de pestaña deja de ser de un vistazo, porque lo que no se ve junto no se compara. El tablero estratégico de Alimentos Ejemplo tiene siete indicadores y cabe sin desplazarse.
- **Lo más importante, primero.** En sus ejemplos, Few pone lo más importante en la posición más prominente de la pantalla: arriba a la izquierda (el mismo documento). La **tarjeta de indicador** (*KPI card*) de ventas del mes de Ricardo va ahí.
- **Sin «caramelo para los ojos».** Un tablero eficaz no está recargado ni decorado de forma que distraiga, y las instrucciones se ponen discretas, por ejemplo en una esquina (el mismo documento).

Few también diseñó el **gráfico de bala** (*bullet graph*) para reemplazar los medidores y velocímetros de los tableros: una barra lineal, sin adornos, que muestra una medida junto a su meta y otras medidas de comparación en poco espacio ([Perceptual Edge, especificación del gráfico de bala, 2013](https://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf)). El capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html) lo usó y el capítulo [12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html) explica por qué el velocímetro pierde.

## Jerarquía visual: tamaño, posición, contraste y agrupación que guían el ojo

La **jerarquía visual** (*visual hierarchy*) es el orden en que el ojo recorre la pantalla. No es magia: lo decide el diseño con cuatro palancas.

- **Tamaño.** Lo más importante, lo más grande. En el tablero de Ricardo, las ventas del mes ocupan el doble que cada una de las otras tarjetas.
- **Posición.** Se mira primero arriba y a la izquierda. El Nielsen Norman Group (NN/g) identificó en 2006 que, al leer una página web, las miradas se concentran arriba y a la izquierda, y las describió como un patrón en F ([NN/g, «F-Shaped Pattern of Reading on the Web»](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/)). Es un patrón de páginas de texto, no una ley de los tableros, pero sirve de guía.
- **Contraste.** Un color de énfasis para lo que pide acción. Few lo ilustra con un tablero donde el color se usa tan poco que los elementos que requieren atención se encuentran con solo buscar el rojo ([«Dashboard Design for Real-Time Situation Awareness»](https://www.perceptualedge.com/articles/Whitepapers/Dashboard_Design.pdf)). Si todo resalta, nada resalta. El OTIF en rojo (88 %, bajo el **umbral** (*threshold*) de 89 % de la ficha) es la única tarjeta con color.
- **Agrupación.** Lo relacionado va junto, con aire alrededor. Una línea de borde o un espacio en blanco bastan; un fondo de color para cada grupo es de más.

Few explica por qué estas palancas funcionan: el cerebro percibe ciertos atributos visuales básicos (como el color, la posición o el tamaño) sin esfuerzo consciente y de forma simultánea; a esa percepción la llama procesamiento preatentivo, y a esos atributos, atributos preatentivos (*preattentive attributes*) ([«Tapping the Power of Visual Perception»](https://www.perceptualedge.com/articles/ie/visual_perception.pdf)). Por eso un buen diseño hace que lo importante se vea antes de leerlo.

*Diagrama: **Jerarquía visual en el tablero estratégico rediseñado.** A la izquierda, un esquema del tablero de Ricardo: la tarjeta de ventas del mes, grande y arriba a la izquierda (1); la de OTIF, con el único color de énfasis, arriba a la derecha (2); y cinco tarjetas pequeñas agrupadas debajo (3). Los números muestran el recorrido del ojo. A la derecha, las cuatro palancas: tamaño, posición, contraste y agrupación.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-diagrama-4))

> **Laboratorio interactivo: Jerarquía visual**
>
> Las siete tarjetas del tablero estratégico de Alimentos Ejemplo, desordenadas a propósito: la primera es «Clientes activos», grande y resaltada, y «Ventas del mes» está al final y pequeña. Elige una tarjeta (con la lista o tocándola) y cámbiale el tamaño, la posición o el resalte. El mapa de calor muestra hacia dónde iría el ojo, según una regla sencilla. Busca la disposición en que «Ventas del mes» se lleve la mayor parte de la atención sin que otras tarjetas compitan.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-lab-2

**Con qué se hace.** Todas las herramientas de BI permiten cambiar tamaño y posición de cada visual arrastrando; el color de énfasis se fija con la paleta del tema, y la agrupación, con contenedores o espacios en blanco. Es una decisión de diseño, no de herramienta.

## Contexto y comparación en cada número, y los pequeños múltiplos

Un número sin comparación no dice nada (capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html)). Tufte lo resume con una pregunta que, según él, está en el centro del razonamiento cuantitativo: «¿Comparado con qué?» ([Wikipedia: Small multiple](https://en.wikipedia.org/wiki/Small_multiple)). Cada cifra de un tablero necesita su respuesta: la meta, el mes anterior o el año pasado. «8,30» no dice nada; «US$8,30 M, 97,6 % de la meta, −1,2 % contra octubre y +4,5 % contra noviembre de 2025» se entiende.

Cuando hay que comparar grupos (regiones, productos, plantas), Tufte recomienda los **pequeños múltiplos** (*small multiples*): una serie de gráficos pequeños y parecidos, con la misma escala y los mismos ejes, uno por grupo. Tufte los considera «la mejor solución de diseño» para un amplio rango de problemas de presentación de datos ([Wikipedia: Small multiple](https://en.wikipedia.org/wiki/Small_multiple)). Con escalas iguales, el ojo compara sin leer números.

*Diagrama: **Contexto y pequeños múltiplos.** Arriba, la misma cifra sin contexto («8,30») y con contexto (US$8,30 M, meta 8,5 M al 97,6 %, octubre 8,40 M, noviembre de 2025 7,94 M). Abajo, las ventas diarias de noviembre de 2026 en tres paneles con el mismo eje vertical, uno por región: Norte (3,32 M), Centro (2,91 M) y Sur (2,08 M). Con ejes iguales se ve de golpe que el Sur vende menos cada día, sin leer un solo número.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-diagrama-5))

La misma idea cierra el círculo con el **sparkline** (*sparkline*, línea mínima) de la tarjeta (capítulo 2): Tufte, que lo bautizó, lo definió como un gráfico «con muchos datos y de diseño simple, del tamaño de una palabra» ([Wikipedia: Sparkline](https://en.wikipedia.org/wiki/Sparkline)).

## La prueba de los cinco segundos y la lista de revisión de un tablero

¿Cómo sabe Tomás si su rediseño funciona? Con la **prueba de los cinco segundos** (*five-second test*), una técnica de usabilidad: se muestra el diseño cinco segundos a alguien que no lo conoce, se oculta y se le hacen preguntas de memoria. Lo que recuerda es lo que el diseño comunica de verdad ([guía de Lyssna sobre la prueba de cinco segundos](https://www.lyssna.com/guides/five-second-testing/)). Para un tablero sirven tres preguntas: ¿cómo vamos?, ¿qué está mal? y ¿qué hay que hacer? Si la persona no acierta, el problema es del diseño, no suyo.

> **Laboratorio interactivo: Cinco segundos**
>
> Mira el tablero de Alimentos Ejemplo durante cinco segundos (el contador corre en la pantalla) y, cuando se oculte, responde tres preguntas de memoria: cuánto se vendió en noviembre, si se cumplió la meta y qué indicador estaba en rojo. Prueba primero una versión y después la otra: los datos son los mismos, pero una tiene doce cifras con el mismo peso y la otra siete con jerarquía. Compara cuántas acertaste en cada una.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-lab-3

Con las ideas del capítulo, Tomás arma una **lista de revisión** de seis preguntas que usa antes de entregar cada tablero:

1. ¿Se sabe a quién le habla y qué decisión sostiene (capítulo 1)?
2. ¿Lo más importante está arriba a la izquierda y es lo más grande?
3. ¿Cada número trae su comparación: meta, mes anterior o año pasado?
4. ¿Toda la tinta informa? Nada de 3D, sombras ni rejillas densas.
5. ¿El color tiene propósito y va acompañado de texto? Un énfasis, nunca solo el color (el capítulo [11](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html) lo desarrolla, junto con la accesibilidad).
6. ¿Cabe en una pantalla y trae la fecha de corte de los datos?

*Diagrama: **La prueba de los cinco segundos y la lista de revisión.** A la izquierda, los cuatro pasos de la prueba: mostrar el tablero cinco segundos a alguien que no lo conoce, ocultarlo, preguntarle tres cosas (¿cómo vamos?, ¿qué está mal?, ¿qué hago?) y contar los aciertos para rediseñar lo que falló. A la derecha, las seis preguntas de la lista de revisión con su casilla.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html#10-diagrama-6))

La lista es corta a propósito: cada pregunta se responde con un sí o un no en segundos. Una versión más larga, de ocho preguntas para revisar el tablero de otra persona con honestidad, está en el capítulo [12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html).

### Práctica (en el navegador): Revisa un tablero público: tres cosas que quitarías y tres que agregarías

Vas a mirar un tablero de ejemplo hecho con una herramienta de BI, sin registrarte, y a revisarlo con la lista de este capítulo. Abre la demostración pública de Grafana ([play.grafana.org](https://play.grafana.org)) y entra a un tablero de su lista de «Dashboards»; si prefieres otra herramienta, la galería «Viz of the Day» de Tableau Public ([public.tableau.com/app/discover](https://public.tableau.com/app/discover/viz-of-the-day)) se puede mirar sin cuenta.

1. Mira el tablero durante cinco segundos y apártate o minimiza la ventana. Escribe en un papel tres cosas que recuerdes.
2. Vuelve a mirarlo con calma y hazle una captura de pantalla (Windows: teclas Windows + Mayús + S; macOS: Cmd + Mayús + 4; Linux: la herramienta de captura de tu escritorio).
3. Recorre la lista de seis preguntas del capítulo y anota **tres elementos que quitarías** (adornos, rejillas, colores sin significado, información repetida) y **tres que agregarías** (una meta, una comparación, un título que diga la conclusión, la fecha de corte).
4. Si puedes, pídele a otra persona que haga el paso 1 con el mismo tablero y compara lo que recordó.

**Qué observar:** qué quitaste porque no informaba y qué faltaba para decidir. Fíjate si lo que recordaste en los cinco segundos era lo más importante del tablero o lo más llamativo, y si el tablero te decía quién debía mirarlo y qué decisión sostenía. Las herramientas de demostración muestran capacidades, no siempre buen diseño: es normal encontrar adornos.

> **Un caso real.** En enero de 1986, el transbordador espacial Challenger se accidentó después de un lanzamiento con mucho frío. El diseñador de información Edward Tufte ha sostenido que el accidente fue resultado de una mala comunicación y de explicaciones demasiado complicadas de los ingenieros, y que mostrar la relación entre la temperatura ambiente y la erosión de los anillos de sellado habría bastado para comunicar el peligro. Roger Boisjoly y otros lo discutieron: dijeron que los datos no eran tan simples ni estaban tan disponibles como Tufte afirma ([Wikipedia: accidente del Challenger](https://en.wikipedia.org/wiki/Space_Shuttle_Challenger_disaster)). Dos lecciones para un tablero. La primera, que cómo se presenta un dato puede pesar en una decisión grave. La segunda, que el diseño no arregla un dato que no se tiene: la claridad ayuda, pero no reemplaza tener la información correcta a tiempo.

> **En la práctica.** Tomás rediseña en enero de 2027 el tablero estratégico para Ricardo y el comercial para Marcela. Aplica la lista en este orden: decide la pregunta de cada pantalla, ordena por importancia, agrega la comparación a cada cifra, borra lo que no informa y fija el rojo para lo que pide acción. Después hace la prueba de los cinco segundos con tres personas de otras áreas y corrige lo que falló. Con qué se hace: el rediseño se hace en la misma herramienta de BI y los colores, tamaños y bordes se fijan en un tema para que todos los tableros luzcan igual; a veces se ayuda de un asistente de IA (inteligencia artificial, *AI*, *Artificial Intelligence*) para proponer el orden, y una persona lo revisa con la lista (capítulo [16](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html)).

La idea clave: **Todo elemento de un tablero compite por la atención: lo que no informa estorba.**

### Pruébate

- **¿Qué es la relación datos-tinta y cómo se calcula?**
  Respuesta: La fracción de la tinta total del gráfico que se usa para mostrar datos: tinta de datos ÷ tinta total. Si es 100 %, todo lo dibujado es dato; si es 34 %, dos de cada tres trazos no informan.
- **¿Qué es el *chartjunk* y por qué estorba?**
  Respuesta: Son los elementos del gráfico que no informan o confunden (degradados, 3D, adornos). Estorban porque compiten con el dato por la atención y, a veces, lo deforman.
- **Las ventas bajan de 8,40 M a 8,30 M (−1,2 %). Un gráfico con el eje cortado muestra una baja de 50 %. ¿Cuál es el factor de mentira?**
  Respuesta: 50 ÷ 1,2 = 42: el dibujo exagera el cambio 42 veces. Un dibujo fiel da 1.
- **¿Qué define Stephen Few como tablero?**
  Respuesta: Una presentación visual de la información más importante para lograr uno o varios objetivos, organizada en una sola pantalla para monitorearse de un vistazo.
- **¿Cuáles son las cuatro palancas de la jerarquía visual?**
  Respuesta: Tamaño, posición, contraste y agrupación: lo importante grande, arriba a la izquierda, con color de énfasis y lo relacionado junto.
- **¿Para qué sirven los pequeños múltiplos?**
  Respuesta: Para comparar grupos con gráficos pequeños que comparten escala y ejes, de modo que el ojo compara sin leer números.
- **¿En qué consiste la prueba de los cinco segundos?**
  Respuesta: En mostrar el tablero cinco segundos a alguien que no lo conoce, ocultarlo y hacerle preguntas de memoria (cómo vamos, qué está mal, qué hacer) para ver qué comunica de verdad.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Quién propuso la regla del «7 ± 2» sobre la memoria, y qué corrigió después Nelson Cowan?
   Pista: busca «Miller magical number seven Cowan magical number four».
2. Además del color, la posición y el tamaño, ¿qué otros atributos preatentivos existen (forma, orientación, movimiento) y cuáles se confunden entre sí?
   Pista: busca «preattentive attributes Healey».
3. ¿Qué dice la **psicología de la Gestalt** sobre la proximidad y la semejanza, y qué tiene que ver con agrupar tarjetas?
   Pista: busca «principios de la Gestalt proximidad semejanza».
4. ¿Qué es un **mapa de calor de atención** (*eye tracking*) y cómo se hace un estudio de seguimiento ocular?
   Pista: busca «eye tracking heatmap usability».
5. ¿Quién fue **Edward Tufte**, además de escritor, y por qué se lo cita tanto en el diseño de información?
   Pista: busca «Edward Tufte Yale Graphics Press».

### Para saber más

- [Stephen Few: «Dashboard Confusion» (2004), qué es un tablero](https://www.perceptualedge.com/articles/ie/dashboard_confusion.pdf) · lectura
- [Stephen Few: «Dashboard Design for Real-Time Situation Awareness»](https://www.perceptualedge.com/articles/Whitepapers/Dashboard_Design.pdf) · lectura
- [Stephen Few: «Tapping the Power of Visual Perception» (2004)](https://www.perceptualedge.com/articles/ie/visual_perception.pdf) · lectura
- [Perceptual Edge: especificación del gráfico de bala](https://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf) · referencia
- [Wikipedia: Edward Tufte](https://en.wikipedia.org/wiki/Edward_Tufte) · lectura
- [Wikipedia: Chartjunk](https://en.wikipedia.org/wiki/Chartjunk) · lectura
- [NN/g: el patrón de lectura en F](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/) · lectura
- [Anatomía de una página web: tipografía, color e íconos](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html) · curso

---

# Elegir el gráfico, usar el color con propósito y cuidar la accesibilidad

*El martes 12 de enero de 2027, Tomás Quintero empieza el rediseño de los tableros de Alimentos Ejemplo y recibe tres quejas el mismo día: Marcela Bustos no sabe cuál de las ocho líneas de colores es el producto que cae, Valeria Saavedra no logra decir qué región vende más en una torta, y una supervisora de planta que no distingue el rojo del verde le cuenta a Federico Lagos que el semáforo de operaciones le parece todo igual. Este capítulo enseña a escoger el gráfico según la pregunta, a usar el gris y un solo color para guiar la mirada, a elegir paletas, a no depender solo del color y a escribir títulos que dicen la conclusión. Harás tres laboratorios y una práctica con Python y con el navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html.

Es el martes 12 de enero de 2027. **Tomás Quintero**, analista de inteligencia de negocios (BI, *Business Intelligence*) de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), abre el tablero comercial de diciembre y empieza el rediseño de los tableros de la empresa, que quedó en su lista de pendientes. Antes de que toque nada, le llegan tres comentarios. **Marcela Bustos**, la gerenta comercial, le dice: «En el gráfico de los productos hay ocho líneas de ocho colores y no sé cuál es cuál; yo solo quiero saber cuál cae». **Valeria Saavedra**, la directora financiera, mira la torta de ventas por región y pregunta: «¿Norte o Centro? Parecen iguales». Y **Federico Lagos**, el director de operaciones, le cuenta que una supervisora de planta no distingue el rojo del verde y que, para ella, el **semáforo** (*RAG status*, *traffic light*) de operaciones es «tres círculos del mismo color».

Ninguno de los tres pide más datos: piden otro dibujo del mismo dato. Eso es lo que enseña este capítulo: el gráfico y el color son decisiones, y se toman con reglas. Todos los datos de este curso son **sintéticos**: la empresa, las personas y las cifras de Alimentos Ejemplo son inventadas para enseñar. Lo que se dice de autores, métodos y productos lleva su fuente. De los principios de diseño (la **relación datos-tinta**, *data-ink ratio*; la **jerarquía visual**, *visual hierarchy*; la prueba de los cinco segundos) se habló en el capítulo [10](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html); aquí se bajan a dos decisiones concretas, cuál gráfico y cuál color. Las trampas que engañan, como el velocímetro, la torta en 3D o el eje truncado, vienen en el capítulo [12](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html).

## La pregunta decide el gráfico: comparar, ver evolución, ver composición, ver relación o ver distribución

> **Imagínalo así.** El transporte según el viaje. Para ir a la esquina se camina, para cruzar la ciudad se toma el metro y para cambiar de país se vuela. Nadie discute qué transporte es «mejor» en abstracto: depende de adónde vas. Con los gráficos pasa igual. «¿Cuál es el mejor gráfico?» no tiene respuesta; «¿qué quiero que vea el lector?» sí. Un gráfico es el vehículo de una pregunta, y se escoge después de saber adónde va el lector.

Tomás aplica una regla que ahorra discusiones: **antes de elegir el gráfico, escribe la pregunta que responde**. Casi toda pregunta de un tablero cae en una de cinco familias. La tabla las junta con un ejemplo de Alimentos Ejemplo:

| Quiero… | Pregunta de ejemplo | Gráfico que gana | Un error frecuente |
|---|---|---|---|
| **Comparar** valores entre categorías | ¿Qué región vende más? | Barras horizontales, ordenadas de mayor a menor | Torta de muchas partes |
| Ver la **evolución** en el tiempo | ¿Cómo van las ventas mes a mes? | Línea (o columnas si son pocos periodos) | Un color distinto para cada mes |
| Ver la **composición** del total | ¿Qué parte de las ventas es de cada familia de productos? | Barra apilada al 100 %, o barras ordenadas | Torta de ocho partes |
| Ver la **relación** entre dos medidas | ¿Los meses con más clientes activos venden más? | Dispersión (un punto por mes) | Dos líneas con dos ejes |
| Ver la **distribución** | ¿Cómo se reparten las devoluciones semanales? | Histograma | Mostrar solo el promedio |

*Diagrama: **El árbol de decisión del gráfico.** Arriba, la pregunta «¿Qué quieres que vea el lector?». Cinco ramas: comparar (barras horizontales ordenadas; evita la torta de muchas partes), ver evolución (línea, o columnas si son pocos periodos; evita la torta y el 3D), ver composición (barra apilada o una torta de pocas partes), ver relación (dispersión; evita el doble eje sin avisar) y ver distribución (histograma; evita mostrar solo el promedio). Abajo, un recuadro: si lo que importa es la cifra exacta de cada celda, gana una tabla.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-diagrama-1))

¿Por qué las barras ganan en las comparaciones? Porque el ojo no ve todas las formas igual de bien. En 1984, los estadísticos **William S. Cleveland** y **Robert McGill** publicaron en el *Journal of the American Statistical Association* (volumen 79, número 387, páginas 531 a 554) un estudio sobre la **percepción gráfica** (*graphical perception*): qué tan bien juzga la gente cada forma de codificar un número. Stephen Few lo resume así en su artículo sobre la torta: los ojos son muy buenos para comparar posiciones y longitudes, y mucho peores para comparar áreas y ángulos ([Few, «Save the Pies for Dessert»](https://www.perceptualedge.com/articles/visual_business_intelligence/save_the_pies_for_dessert.pdf)). De ahí sale la escalera de la figura: lo que se pone en **posición** se compara con precisión, y lo que se pone en longitud, ángulo, área o color, con menos y menos. El orden completo de Cleveland y McGill tiene más peldaños que la figura, y esta lo simplifica.

*Diagrama: **La escalera de la percepción gráfica.** Seis peldaños, del que el ojo compara con más precisión al que compara con menos: 1, posición sobre una escala común (puntos, extremos de barra, líneas); 2, posición en escalas no alineadas (gráficos pequeños con ejes propios); 3, longitud, dirección y ángulo, juntos (barras sin base común, la torta y el anillo); 4, área (burbujas, mapas de árbol); 5, volumen y curvatura (barras en 3D); 6, sombreado y saturación de color (mapas de calor). Los dos primeros peldaños están en verde y los otros cuatro en rojo claro. Es el orden de Cleveland y McGill (1984) en forma simplificada, no una regla matemática.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-diagrama-2))

El orden no prohíbe los peldaños de abajo: un mapa de calor sirve para ver dónde hay muchos o pocos, y una burbuja para dar una idea de tamaño. Solo avisa que, cuando el lector tiene que **comparar con precisión**, conviene darle posición o longitud.

> **Laboratorio interactivo: Elige el gráfico**
>
> Responde qué quieres mostrar (comparar, evolución, composición, relación o distribución), cuántas categorías o periodos hay y si el lector necesita la cifra exacta. El laboratorio dibuja el gráfico recomendado con datos de Alimentos Ejemplo (regiones, ventas mensuales, clientes activos, devoluciones semanales) y te dice cuál evitar. Prueba la composición con 3, con 5 y con 8 partes, y mira en qué momento deja de servir la torta; después marca «cifra exacta» y mira cuándo gana la tabla.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-lab-1

**Con qué se hace.** En Power BI, Tableau, Data Studio (antes Looker Studio), Metabase, Apache Superset o Grafana (ejemplos públicos del mercado, a diciembre de 2026), el tipo de gráfico se cambia con un clic: la herramienta no sabe cuál es la pregunta, así que la decisión sigue siendo de quien arma el tablero. Una inteligencia artificial (IA, *artificial intelligence*) puede proponer un gráfico, pero igual hay que preguntarle: «¿qué pregunta responde?» (capítulo [16](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html)).

## Barras, líneas, puntos y tablas: cuándo cada uno gana y cuándo una tabla es mejor que un gráfico

Cuatro formas cubren casi todo un tablero. Cada una tiene su oficio.

- **Barras** (*bar chart*): comparan categorías. Las horizontales dejan espacio para nombres largos («Galletas de chocolate») y se ordenan de mayor a menor, salvo que las categorías tengan un orden propio (los meses, las edades). La barra parte siempre de cero: su longitud es el dato, y si se corta, miente (capítulo 12).
- **Líneas** (*line chart*): muestran cómo cambia algo en el tiempo. Unen puntos consecutivos, y por eso solo sirven cuando hay un orden (las semanas, los meses). A diferencia de la barra, el eje de una línea **no tiene que empezar en cero**: lo que se lee es la forma, la subida o la bajada. Se escribe el último valor y, si hay meta, va como una línea fina horizontal.
- **Puntos** (*scatter plot*, gráfico de dispersión, y *dot plot*, gráfico de puntos): un punto por observación, con una medida en cada eje. Sirven para ver si dos cosas se mueven juntas y para ver casos raros. En 2026, los meses con más clientes activos son también los que más venden (la correlación de los once meses es 0,75), pero ambas cifras suben con el tiempo: que se muevan juntas no prueba que una cause la otra.
- **Tablas** (*table*): números, no formas. Ganan cuando el lector necesita **la cifra exacta** (la meta, el cierre, la variación) o cuando hay muchas medidas con unidades distintas: las siete de un tablero estratégico no caben en un mismo eje. Una tabla bien hecha alinea los números a la derecha, usa pocos decimales y tiene una sola línea fina por fila. Una tabla se puede aliviar con pequeños adornos que sí informan: un **sparkline** (*sparkline*, línea mínima; capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html)) o un color de fondo con el semáforo (*RAG status*, *traffic light*: verde, ámbar y rojo).

*Diagrama: **Torta y barras con los mismos datos.** Las ventas de noviembre de 2026 por región: Norte US$3,32 M (40 %), Centro US$2,905 M (35 %) y Sur US$2,075 M (25 %). A la izquierda, una torta de tres rebanadas: cuesta decir cuánto más grande es Norte que Centro. A la derecha, tres barras horizontales ordenadas, con una regla en el eje: se ordenan solas y la diferencia se mide con la vista. Abajo, la excepción: la torta sirve con dos o tres partes y una protagonista.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-diagrama-3))

Una regla práctica, que Tomás pega en su escritorio: **si el lector va a mirar un número, se lo das; si va a mirar una forma, se la dibujas**. Para un indicador clave de desempeño (*KPI*, *Key Performance Indicator*) del tablero estratégico, una **tarjeta de indicador** (*KPI card*) con la cifra y la comparación (capítulo 2). Para la evolución de seis meses, una línea. Para las ocho familias de un informe mensual que se consulta, una tabla.

## Torta y anillo: cuándo sirven (pocas partes, una es la protagonista) y cuándo no

La **torta** (*pie chart*) y el **anillo** (*donut chart*) son los gráficos más queridos y los más criticados. Los dos tienen algo cierto. Su fortaleza, dice Few, es que el mensaje «parte de un todo» viene incluido: se ve que las partes forman un círculo completo. Su debilidad es la de la escalera: el ojo juzga ángulos y áreas con menos precisión que longitudes. Con tres rebanadas de 40 %, 35 % y 25 %, Valeria necesita las etiquetas para saber cuál es mayor; con las barras, no.

Cuándo sirve, con una guía de Tomás (una regla práctica, no una norma):

1. **Dos o tres partes**, rara vez cuatro. Con cinco, las rebanadas de 15 % y de 10 % se parecen y hay que leer las etiquetas.
2. **Una de ellas es la protagonista**, y el mensaje es «esta parte contra todo lo demás»: el 25 % que vende el Sur frente al 75 % del resto.
3. **Las partes suman un todo de verdad** (el 100 % de algo), y no es un promedio ni una lista de medidas distintas.
4. **Se ordenan y se etiquetan directo**: la mayor empieza a las 12 en punto y las rebanadas siguen en orden, con el nombre y el porcentaje al lado, sin leyenda.

El **anillo** es una torta con un agujero, y tiene las mismas limitaciones; el hueco, que se usa para escribir una cifra, desperdicia espacio. Cuando las partes son más o hay que comparar la composición entre dos meses o entre dos años, la alternativa es la **barra apilada al 100 %** (*100 % stacked bar*): una barra por periodo, dividida en segmentos que suman todo, y se comparan los segmentos con la misma posición en cada barra. Si lo que importa es comparar las partes entre sí, vale más ordenarlas como barras comunes.

Una variante que el capítulo 12 explica: la torta en 3D, que además de las limitaciones de la torta agrega una perspectiva que agranda la rebanada de adelante.

## El color con propósito: gris para el contexto y un color para lo que importa

*Diagrama: **El mismo gráfico con dos colores distintos.** A la izquierda, ocho líneas de ocho colores con una leyenda de ocho casillas: nada manda y hay que ir y volver a la leyenda. A la derecha, siete líneas en gris claro y una, las Arvejas en conserva, en azul grueso, con su nombre escrito al final de la línea y un título que dice la conclusión: las Arvejas en conserva caen desde la semana 5. Los datos son ilustrativos (un índice de ventas de doce semanas) y sirven solo para comparar los dos estilos.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-diagrama-4))

Marcela miraba ocho líneas y no sabía cuál era la que cae. El gráfico tenía ocho colores porque la herramienta pinta cada serie con un color distinto de forma predeterminada; nadie lo decidió. La solución de Tomás sigue una idea muy simple: **el gris es el contexto y un color es el protagonista**. Se dejan las siete líneas en gris claro (siguen ahí para comparar) y se pinta de un solo color, grueso, la que importa. El lector no tiene que buscar: el ojo va al color.

Por qué funciona se entiende con una analogía de teatro: en el escenario hay ocho actores, pero el foco ilumina a uno. Si se enciende un foco para cada actor, la escena queda iluminada pero nadie sabe a quién mirar. En un tablero, el color es el foco, y **si todo resalta, nada resalta**: el color gasta su efecto cuando se usa en todas partes. Tres hábitos acompañan al gris y al color de énfasis:

- **Etiquetado directo** (*direct labeling*): el nombre se escribe junto a la línea o a la barra, no en una leyenda aparte. El lector no tiene que ir y volver.
- **Un título que dice la conclusión** y no solo el tema (más abajo).
- **El mismo color de énfasis para lo mismo**: si en todo el tablero el azul es «lo que miramos», no se usa el azul para otra cosa.

> **Laboratorio interactivo: Color con propósito**
>
> Un gráfico de líneas con las ventas semanales de los ocho productos de Alimentos Ejemplo en doce semanas. Primero con ocho colores y una leyenda; después en el modo «Gris y un color», donde eliges qué producto destacas. Activa «Escribir el nombre al final de la línea» para quitar la leyenda y «Título que dice la conclusión» para que el título se arme con el dato. Mira cuál de las dos versiones te deja responder primero «¿qué producto cayó?».
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-lab-2

El color de énfasis no es un adorno: se escoge con intención. En el tablero comercial de Tomás es un azul; en el semáforo, el rojo, el ámbar y el verde se **reservan** para el estado (en riesgo, atrasado, en ritmo) y no se usan para pintar categorías. Así, cuando alguien ve rojo en cualquier lugar del tablero, sabe que es una alerta.

## Paletas secuenciales, divergentes y categóricas, y un mismo significado para cada color en todo el tablero

Cuando hay que pintar muchas cosas, se escoge una **paleta** (*palette*, un conjunto de colores pensado para algo). Hay tres tipos, según lo que se quiere mostrar:

- **Paleta secuencial** (*sequential palette*): un solo tono que va de claro a oscuro, para una medida que crece, de poco a mucho. Sirve, por ejemplo, para pintar las ventas por región en un mapa de calor: cuanto más oscuro, más ventas. Lo que cambia es la luminosidad.
- **Paleta divergente** (*diverging palette*): dos tonos que se separan de un centro neutro, para una medida con un punto de referencia que importa (el cero, la meta). Sirve para la variación contra la meta, de −10 % a +10 %: un tono para por debajo, otro para por encima y un gris claro en el centro. El centro neutro es la meta. Datawrapper, una herramienta pública de gráficos, aconseja un gris claro para el centro y tonos claramente distintos a cada lado ([Datawrapper, guía de colores](https://blog.datawrapper.de/colors/)).
- **Paleta categórica** (*categorical palette*): colores distintos entre sí, para categorías sin orden: los cuatro canales (cadenas de supermercados, distribuidores, tiendas de barrio y tienda en línea). Cuantas menos, mejor: más de cinco o seis colores ya no se distinguen entre sí, y es la señal de que el gráfico necesita otra forma (barras ordenadas, **pequeños múltiplos**, *small multiples*, un gráfico chico por categoría).

*Diagrama: **Tres tipos de paleta.** Secuencial: seis azules de claro a oscuro, para una medida que va de poco a mucho. Divergente: de un rojo oscuro a un azul oscuro pasando por un tono claro neutro, para una medida con un centro que importa. Categórica: cinco colores distintos entre sí, para categorías sin orden. A la derecha de cada una, la regla que la acompaña: una sola dirección, un centro neutro con un tono a cada lado, y como mucho cinco o seis colores.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-diagrama-5))

No hace falta inventar las paletas. **ColorBrewer** ([colorbrewer2.org](https://colorbrewer2.org/)) es una herramienta pública de la cartógrafa Cynthia Brewer que ofrece paletas de los tres tipos y permite filtrar las que son seguras para el daltonismo. Matplotlib, la biblioteca de Python de las prácticas, trae sus propios mapas de color, entre ellos *viridis*, pensado para que cada paso de color se perciba como un paso igual en los datos, y su documentación explica cuándo usar cada uno ([Matplotlib, mapas de color](https://matplotlib.org/stable/users/explain/colors/colormaps.html)).

La segunda regla es de coherencia: **un color, un significado, en todo el tablero**. Si Norte es azul oscuro en el gráfico de ventas, Norte es azul oscuro en el de pedidos y en el de devoluciones. Si el rojo significa «en riesgo», no se usa para la región Sur. Quien aprende el código en la primera pantalla lo aplica a las siguientes sin pensar.

**Con qué se hace.** Las herramientas de BI guardan la paleta de una organización en un **tema** (*theme*): Power BI permite exportar e importar los colores del informe como un archivo de tema ([documentación de Power BI](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-report-themes)), y Tableau admite paletas de colores personalizadas ([documentación de Tableau](https://help.tableau.com/current/pro/desktop/en-us/formatting_create_custom_colors.htm)); las demás herramientas suelen tener una opción parecida, que se busca en su documentación. En código, la paleta vive en una lista de colores o en una variable. El punto es el mismo en todos: la paleta se define **una vez**, en un lugar, y los tableros la leen de ahí (como los **umbrales** (*thresholds*) y la definición de los indicadores, capítulo 13).

## Daltonismo y contraste: no depender solo del color, sino también de forma, texto y posición

El **daltonismo** (*color vision deficiency*) es una menor capacidad de ver ciertos colores. No es ver en blanco y negro: la forma más común, el daltonismo rojo-verde, hace que ciertos rojos y verdes se parezcan, y afecta a cerca de 1 de cada 12 hombres y 1 de cada 200 mujeres en poblaciones de ascendencia del norte de Europa; en otras poblaciones es menos frecuente (fuente: [Wikipedia, Color blindness](https://en.wikipedia.org/wiki/Color_blindness)). En una empresa de mil personas, la mitad de ellas hombres, eso daría unas cuarenta personas para las que un semáforo de rojo y verde es una trampa (una cuenta de referencia, no un dato de la empresa). Hay tres tipos principales, según el tipo de célula de la retina que falta o cambia:

- **Protanopía** (*protanopia*): poca percepción del rojo; se confunden verdes, rojos y amarillos.
- **Deuteranopía** (*deuteranopia*): poca percepción del verde; las confusiones son las mismas que en la protanopía.
- **Tritanopía** (*tritanopia*): poca percepción del azul; se confunden verdes y azules. Es mucho menos frecuente que las dos anteriores.

La solución no es «usar otro par de colores», sino la regla de oro de la accesibilidad: **no depender solo del color**. La pauta de accesibilidad web **WCAG** (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web), del Consorcio de la Web (W3C, *World Wide Web Consortium*), lo dice así en su criterio 1.4.1: el color no se usa como único medio para transmitir información, indicar una acción o distinguir un elemento ([WCAG 2.1, uso del color](https://www.w3.org/TR/WCAG21/#use-of-color)). En un tablero eso se traduce en cuatro apoyos, y basta uno de ellos para que el color deje de ser el único portador del mensaje:

- **Forma:** un símbolo distinto para cada estado (una cruz, un triángulo, una tilde).
- **Texto:** la palabra «En riesgo», «Atrasado», «En ritmo» junto al círculo, como pide el semáforo del curso.
- **Posición:** el protagonista siempre arriba o a la izquierda, o ordenado.
- **Luminosidad:** que los colores difieran también en claro y oscuro, y no solo en tono.

*Diagrama: **El semáforo con y sin apoyos.** Arriba, tres círculos rojo, ámbar y verde como los ve una persona con visión normal, y a la derecha los mismos tres como los vería una persona con deuteranopía (simulado): el rojo y el verde se vuelven tonos de oliva que se parecen mucho más. Abajo, los tres estados con color, un símbolo (cruz, triángulo, tilde) y una palabra (En riesgo, Atrasado, En ritmo), que se entienden aunque no se vea ningún color. Al pie, la regla de contraste de WCAG 2.1: texto de 4,5 a 1 o más, y elementos gráficos de 3 a 1 o más contra el fondo.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-diagrama-6))

El **contraste** (*contrast ratio*) es la otra mitad: un color claro sobre fondo claro no se lee aunque se distinga el tono. WCAG pide una relación de contraste de al menos 4,5 a 1 para el texto normal (criterio 1.4.3) y de al menos 3 a 1 para los elementos gráficos necesarios para entender un gráfico (criterio 1.4.11) ([W3C, WCAG 2.1](https://www.w3.org/TR/WCAG21/)). Un amarillo claro sobre fondo blanco, como el de la leyenda de ocho colores, no pasa. El semáforo del curso, por eso, lleva siempre texto además del color. Para el diseño del color y la accesibilidad de una página web, ver los capítulos [11](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html) y [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) de «Anatomía de una página web».

Para elegir colores que se distingan, dos investigadores japoneses, **Masataka Okabe** y **Kei Ito**, propusieron en 2002 una paleta de ocho colores («Color Universal Design») pensada para que se distingan tanto quienes ven todos los colores como quienes no; en ella el rojo es un bermellón, el verde es un verde azulado y el violeta es un púrpura rojizo ([Okabe e Ito, Color Universal Design](https://jfly.uni-koeln.de/color/)). La paleta categórica de la figura 5 sale de la de Okabe e Ito, y es la que usa el laboratorio de abajo.

> **Laboratorio interactivo: Visión de daltonismo**
>
> Un semáforo y dos gráficos de barras (uno con la paleta de siempre, rojo, verde, naranja y azul, y otro con la de Okabe e Ito), mostrados como los vería una persona con protanopía, deuteranopía o tritanopía. El laboratorio mide cuánto se parece la pareja de colores más parecida. Pasa de un tipo de visión a otro, mira qué se pierde y marca «Agregar forma y texto» para ver cuando el mensaje se salva sin el color.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html#11-lab-3

### Práctica (en la terminal): Una torta, barras y barras ordenadas con los mismos datos, vistas como las vería una persona con daltonismo

Vas a dibujar las ventas por región de noviembre de 2026 de tres maneras y a pasar la imagen por un simulador de daltonismo que ya trae el navegador Chrome (no instalas nada más ni subes la imagen a ningún sitio). Los datos son los sintéticos del curso. Necesitas Python 3 (si no lo tienes, mira [Programación en Python](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)).

1. Crea una carpeta nueva, ábrela en la terminal, crea un entorno virtual y instala las dos bibliotecas:

```
# Windows
python -m venv .venv
.venv\Scripts\activate
python -m pip install pandas matplotlib

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pandas matplotlib
```

2. Guarda este script como `regiones.py`. Lee las ventas de noviembre por región y dibuja la torta, las barras en el orden del alfabeto con los colores de siempre y las barras ordenadas en gris con un color de énfasis:

```
import pandas as pd
import matplotlib.pyplot as plt

url = "https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-noviembre-2026.csv"
ventas = pd.read_csv(url)
region = ventas.groupby("region")["ventas_usd"].sum() / 1_000_000
print(region.round(3))

orden = region.sort_values()
colores = ["#d62728", "#2ca02c", "#ff7f0e"]
gris = ["#b8bfcc", "#b8bfcc", "#2a4fd6"]

fig, ejes = plt.subplots(1, 3, figsize=(12, 3.8))
ejes[0].pie(region, labels=region.index, colors=colores, autopct="%1.0f%%")
ejes[0].set_title("Torta")
ejes[1].bar(region.index, region.values, color=colores)
ejes[1].set_title("Barras, en el orden del alfabeto")
ejes[2].barh(orden.index, orden.values, color=gris)
ejes[2].set_title("Barras ordenadas, gris y un color")
for y, v in enumerate(orden.values):
    ejes[2].text(v, y, f" {v:.3f} M", va="center")
ejes[2].set_xlim(0, 4)
fig.tight_layout()
fig.savefig("regiones.png", dpi=150)
```

3. Ejecútalo y abre la imagen que generó:

```
# Windows
python regiones.py
start regiones.png

# macOS
python3 regiones.py
open regiones.png

# Linux
python3 regiones.py
xdg-open regiones.png
```

4. Mira primero la imagen tal cual y anota en cuál de los tres gráficos puedes decir «Norte, Centro, Sur» de mayor a menor sin leer ninguna etiqueta.
5. Arrastra `regiones.png` a una pestaña nueva de Chrome, abre las herramientas de desarrollo (`F12`), busca el panel **Rendering** (Representación, desde el menú de tres puntos y «Más herramientas») y, en «Emulate vision deficiencies» (emular deficiencias de la visión), elige protanopía, deuteranopía y tritanopía una por una ([guía de Chrome DevTools](https://developer.chrome.com/docs/devtools/rendering/apply-effects)).

**Qué observar:** el script imprime Centro 2,905, Norte 3,32 y Sur 2,075 (millones de dólares). Con barras ordenadas, el orden se ve solo; en la torta y en las barras con los colores de siempre, hay que leer etiquetas o buscar la leyenda. Según el modelo de Machado y otros (2009), con deuteranopía se confunden el rojo y el verde de la torta y de las primeras barras, y el naranja se distingue de los dos; con protanopía, en cambio, se confunden el verde y el naranja. Compara las dos simulaciones y comprueba cuál pareja se parece más en cada una; las barras en gris y un color siguen funcionando porque su mensaje está en la posición y en la longitud. Si quieres otra simulación, el sitio [Coblis](https://www.color-blindness.com/coblis-color-blindness-simulator/) permite probar una imagen, y [David Nichols](https://davidmathlogic.com/colorblind/) ofrece un verificador de paletas.

## Etiquetas, títulos que dicen la conclusión y anotaciones sobre el gráfico

Un gráfico bien elegido y bien pintado todavía puede fallar si el lector no sabe qué mirar. Tres textos lo resuelven.

**El título dice la conclusión.** Un título de tema («Ventas por mes») obliga al lector a deducir; uno de conclusión le dice qué tiene que ver. El gráfico de noviembre podría titularse «Ventas de noviembre», o mejor: **«Noviembre cerró en US$8,30 M, 2,4 % por debajo de la meta»** (8,30 contra 8,5, el 97,6 % de la meta). Las devoluciones: **«Las devoluciones suben desde julio: de unas 308 a unas 346 cajas por semana»**. El título de conclusión se escribe con el dato y no con el adjetivo («cayeron fuertemente» no mide nada), y cuando el dato cambia, el título cambia. Esta idea la desarrolla «Analítica de datos para el negocio» en su capítulo [14](https://aaramirez.github.io/analitica-de-negocio/14-contar-una-historia-con-datos.html); aquí basta lo mínimo.

**Las etiquetas** ayudan en tres sitios: en los **ejes** (la unidad, «US$ millones», «cajas por semana»), junto a las **marcas** (el valor al final de la barra o de la línea, para no obligar a mirar el eje) y en los **nombres de las series** (escritos junto a la línea, en lugar de una leyenda). Menos es más: no hace falta escribir el valor de cada punto de una línea de cincuenta, solo el último y los que importan. El número de decimales se ajusta a lo que decide: US$8,30 M, no US$8.300.000,00.

**Las anotaciones** (*annotations*) cuentan lo que el dato no dice: la causa o el evento que explica un cambio. Una línea vertical fina con una frase corta sobre el gráfico de devoluciones: «6 de julio: cambian las rutas», «30 de noviembre: regla de pisos en la orden de despacho». Sin la anotación, el lector ve una subida y supone; con ella, ve el cambio y la fecha. Una anotación es tan corta como un titular, con la fecha y el hecho. Una buena regla: si el gráfico necesita más de tres anotaciones, o no es un gráfico para el tablero o es un análisis que se cuenta en un texto.

La IA puede proponer títulos de conclusión, pero hay que comprobar que el número del título sea el del gráfico: se verifica con el cálculo propio (capítulo 16).

> **En la práctica.** El jueves 14 de enero, Tomás entrega el tablero comercial rediseñado. Del gráfico de líneas de ocho colores (un índice ilustrativo) deja siete en gris y una en azul (la que importa en la semana), con su nombre al final de la línea y el título «Las Arvejas en conserva caen desde la semana 5». La torta de regiones pasa a tres barras ordenadas. El semáforo de operaciones suma a cada círculo un símbolo y una palabra, y a la supervisora le basta ahora con leer. La paleta de cuatro colores del tablero (una por canal) y los colores del semáforo se definen una sola vez, en un tema, para que cualquier tablero nuevo los herede. Antes de publicar, Tomás hace dos pruebas: mira el tablero con la simulación de deuteranopía y lo imprime en blanco y negro. Si en ambas se sigue leyendo, el color está bien usado. Con qué se hace: el tema de colores de la herramienta de BI y las herramientas de desarrollo del navegador.

La idea clave: **El gráfico se escoge por la pregunta y el color se guarda para lo que importa: si todo resalta, nada resalta.**

### Pruébate

- **¿Qué gráfico corresponde a «¿cómo van las ventas mes a mes?», y qué gráfico se evita?**
  Respuesta: Una línea (o columnas si son pocos meses), porque la evolución en el tiempo se ve en la forma. Se evita la torta y un color distinto para cada mes.
- **¿Por qué se comparan mejor las barras que las rebanadas de una torta?**
  Respuesta: Porque el ojo compara con más precisión posiciones y longitudes que ángulos y áreas (Cleveland y McGill, 1984). En una barra, la longitud es el dato; en la torta, el ángulo.
- **¿Cuándo sirve una torta?**
  Respuesta: Con dos o tres partes, cuando una es la protagonista («el 25 % del Sur contra todo lo demás»), las partes suman un todo y se ordenan y se etiquetan directo. Con cinco o más, se usan barras.
- **¿Qué significa «gris para el contexto y un color para lo que importa»?**
  Respuesta: Que las series que solo dan referencia se dibujan en gris claro y la que se quiere destacar, en un solo color, más grueso y con su nombre. Así el ojo va a lo importante sin ir a la leyenda.
- **¿Cuál es la diferencia entre una paleta secuencial, una divergente y una categórica?**
  Respuesta: La secuencial es un tono de claro a oscuro para una medida que crece; la divergente tiene dos tonos y un centro neutro para una medida con punto de referencia (la meta, el cero); la categórica es de colores distintos para categorías sin orden, como mucho cinco o seis.
- **¿Qué tres apoyos, además del color, vuelven accesible un semáforo?**
  Respuesta: Una forma (cruz, triángulo, tilde), un texto («En riesgo», «Atrasado», «En ritmo») y la posición o el orden; también ayuda que difieran en claro y oscuro.
- **¿Qué contraste pide WCAG 2.1 para el texto normal y para los elementos gráficos?**
  Respuesta: Al menos 4,5 a 1 para el texto normal (criterio 1.4.3) y al menos 3 a 1 para los elementos gráficos necesarios (criterio 1.4.11).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el daltonismo rojo-verde es mucho más frecuente en hombres que en mujeres?
   Pista: busca «daltonismo herencia ligada al cromosoma X».
2. ¿Cómo se calcula la relación de contraste entre dos colores en WCAG, y qué es la luminancia relativa?
   Pista: busca «WCAG contrast ratio relative luminance formula».
3. ¿Qué es el espacio de color CIELAB y qué mide la diferencia de color ΔE que usa el laboratorio?
   Pista: busca «CIELAB delta E color difference».
4. ¿Quiénes diseñaron *viridis* y qué problema tenían los mapas de color tipo arcoíris (como *jet*) que quisieron resolver?
   Pista: busca «viridis Smith van der Walt jet rainbow colormap problems».
5. ¿Qué es un gráfico de puntos de Cleveland (*dot plot*) y cuándo es mejor que las barras?
   Pista: busca «Cleveland dot plot vs bar chart».

### Para saber más

- [Few, «Save the Pies for Dessert» (Perceptual Edge, 2007)](https://www.perceptualedge.com/articles/visual_business_intelligence/save_the_pies_for_dessert.pdf) · lectura
- [ColorBrewer: paletas para mapas y gráficos](https://colorbrewer2.org/) · herramienta
- [Okabe e Ito: Color Universal Design](https://jfly.uni-koeln.de/color/) · lectura
- [W3C: WCAG 2.1, uso del color y contraste](https://www.w3.org/TR/WCAG21/) · norma
- [Datawrapper: guía de colores para gráficos](https://blog.datawrapper.de/colors/) · lectura
- [Matplotlib: elegir un mapa de color](https://matplotlib.org/stable/users/explain/colors/colormaps.html) · documentación
- [Chrome DevTools: emular deficiencias de la visión](https://developer.chrome.com/docs/devtools/rendering/apply-effects) · documentación
- [Tableros de indicadores: Lo que no se debe hacer](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html) · curso

---

# Lo que no se debe hacer: velocímetros, tortas 3D y ejes truncados

*El viernes 22 de enero de 2027, Marcela Bustos le pide a Tomás Quintero que revise «con honestidad» el tablero que su equipo comercial armó en una hoja de cálculo antes de que él llegara y que quiere mostrar en el primer comité de indicadores. Tomás encuentra cinco trampas: un velocímetro, una torta en 3D, barras con el eje cortado, un doble eje y una tarjeta con centavos en una cifra de millones. Nadie quiso engañar a nadie. Este capítulo enseña a reconocer esas trampas, a medir cuánto exagera un gráfico con el factor de mentira y a revisar el tablero de otro con una lista de ocho preguntas. Harás tres laboratorios y dos prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html.

Es el viernes 22 de enero de 2027. **Marcela Bustos**, gerenta comercial de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), le deja un archivo a **Tomás Quintero**: es el tablero que su equipo armó en una hoja de cálculo años antes de que Tomás llegara, y quiere usarlo en el primer comité de indicadores, el martes 9 de marzo. «Revísalo con honestidad», le dice. «Si algo engaña, que me lo digas tú antes que el comité.» Tomás lo abre y encuentra, en una sola pantalla, un velocímetro con el avance del mes, una torta en 3D de ventas por región, un gráfico de barras de 2025 contra 2026 con el eje cortado, un gráfico con dos ejes de ventas y clientes activos, y una tarjeta con «US$ 8.300.412,37».

Nada de eso es mentira escrita: las cifras son verdaderas. Pero el dibujo dice cosas que los datos no dicen. Y casi nadie lo hace a propósito: la herramienta propone el 3D, el eje se ajusta solo, el gráfico se ve «más profesional». Todos los datos de este curso son **sintéticos**: la empresa, las personas y las cifras de Alimentos Ejemplo son inventadas para enseñar. Lo que se dice de autores, métodos y productos lleva su fuente. En el capítulo [10](https://aaramirez.github.io/tableros-de-indicadores/10-principios-de-diseno.html) viste el **factor de mentira** (*lie factor*) como idea y en el [11](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html), cómo elegir el gráfico y el color; aquí aprenderás a calcularlo y a aplicar las dos cosas a un tablero ya hecho.

## El velocímetro: mucha tinta, poco dato, y su sustituto, el bullet chart

> **Imagínalo así.** El espejo de la feria. En la feria hay un espejo que te estira y otro que te achata. No dicen mentiras con palabras y tú sigues siendo la misma persona; pero la imagen que devuelven no se parece a ti, y quien solo mira el espejo se lleva una idea equivocada. Un gráfico engañoso es un espejo de feria: el dato no cambia, el dibujo sí. Y como en la feria, nadie lo construyó para estafar: está ahí porque divierte o porque «se ve bien».

El **velocímetro** (*gauge*, también *speedometer chart* o medidor) es el gráfico favorito de los tableros de gerencia: un semicírculo con zonas de colores y una aguja. Tomás lo ve en el avance de ventas de noviembre al día 18: la aguja apunta a 96,6 % y cae en una zona amarilla. Lo que ese dibujo dice es poco, y tiene cuatro problemas:

1. **Ocupa mucho espacio para un solo dato.** Un semicírculo de 200 por 110 píxeles dice «96,6 %» y nada más.
2. **No dice cuánto falta ni de qué cifra se trata.** ¿Fueron 4,93 millones de dólares acumulados contra una **meta prorrateada** (*prorated target*, la meta del mes repartida en el calendario) de 5,10? El velocímetro no lo muestra.
3. **Depende del color y del ángulo.** Las zonas rojo-amarillo-verde se distinguen por color, y la aguja se lee por su ángulo, que, como viste en el capítulo 11, es una de las formas que el ojo compara peor.
4. **Es una foto de un solo instante.** No muestra si el avance viene subiendo o bajando, ni cuánto cambió contra el mes pasado.

Stephen Few diseñó el **gráfico de bala** (*bullet chart*, *bullet graph*) justamente para reemplazar los medidores y velocímetros de los tableros, y lo describe como un diseño lineal y sin adornos que muestra un dato principal, una o dos referencias (la meta, el año pasado) y de dos a cinco rangos que declaran si el dato es bueno, aceptable o malo ([Few, especificación del gráfico de bala, Perceptual Edge, 2006 a 2013](https://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf)). El capítulo [2](https://aaramirez.github.io/tableros-de-indicadores/02-ver-un-indicador.html) lo explica por dentro; aquí basta compararlo con el velocímetro.

*Diagrama: **El velocímetro y el gráfico de bala con el mismo dato.** Las ventas de noviembre de 2026 al día 18: acumulado de US$4,93 M contra una meta prorrateada de US$5,10 M, un avance de 96,6 %. A la izquierda, un velocímetro con tres zonas de color y una aguja cerca del verde, sin cifras. A la derecha, un gráfico de bala: una barra negra con el acumulado, una marca azul en la meta (5,10) y tres rangos en gris, que cambian en 4,85 M y en 5,10 M (el 95 % y el 100 % de la meta). En la décima parte del espacio dice cuánto falta (0,17 M) y deja ver el rango.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-diagrama-1))

El gráfico de bala dice lo mismo que el velocímetro y además las cifras: la barra casi llega a la marca y faltan 0,17 millones. Además, cabe en una fila de la tabla y se pueden apilar diez, uno debajo de otro, en el espacio de un solo velocímetro. Por eso, el velocímetro se reemplaza.

**Con qué se hace.** Muchas herramientas de BI (Power BI, Tableau, Data Studio (antes Looker Studio), Metabase, Apache Superset, Grafana, ejemplos públicos del mercado, a diciembre de 2026) traen un velocímetro entre sus visuales, y varias traen también un gráfico de bala o permiten construirlo con una barra y una línea de referencia. Que esté en el menú no significa que convenga: en el capítulo [14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html) verás qué trae cada una.

## La torta 3D y el efecto de perspectiva: la rebanada de adelante parece más grande

La **torta en 3D** (*3D pie chart*) de ventas por región del tablero de Marcela viene inclinada, con el Sur al frente. Los datos son los de noviembre: Norte 40 %, Centro 35 % y Sur 25 %. Pero a Valeria Saavedra, que la mira, el Sur le parece la región más grande. No es una ilusión suya: el dibujo le da la razón.

Cuando una torta se inclina, la rebanada que queda adelante muestra su cara de arriba **y** la pared lateral de la torta. La pared agrega superficie coloreada del mismo color. La de atrás, en cambio, se esconde detrás de la de adelante. Además la **perspectiva** (*perspective*: lo que está cerca se ve más grande que lo que está lejos) agranda un poco más lo de adelante. Wikipedia lo resume para el gráfico circular en 3D: la tercera dimensión no mejora la lectura del dato y, al contrario, la perspectiva distorsiona su interpretación ([Wikipedia, Misleading graph](https://en.wikipedia.org/wiki/Misleading_graph)).

*Diagrama: **La misma torta, en 3D y vista desde arriba.** Los datos son los de las ventas por región de noviembre de 2026: Sur 25 %, Norte 40 %, Centro 35 %. A la izquierda, una torta inclinada 55° con grosor: la rebanada del Sur, al frente, muestra además su pared lateral y ocupa unos 39 % del área del dibujo aunque vale 25 %. A la derecha, la torta vista desde arriba: cada rebanada ocupa lo que vale. El modelo mide solo el área en la imagen; la perspectiva real agrega más distorsión.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-diagrama-2))

Con el modelo del laboratorio, con una inclinación de 55° y un grosor de 50, el Sur ocupa cerca de 38 % del área del dibujo, el Norte alrededor de 33 % y el Centro unos 29 %: el Sur, que es la región más pequeña, pasa a parecer la más grande. Y basta girar la torta para que otra rebanada «crezca». La corrección es la del capítulo 11: barras ordenadas, o una torta plana con pocas partes.

> **Laboratorio interactivo: Torta 3D**
>
> Una torta con las ventas por región de noviembre de 2026 (Sur 25 %, Norte 40 %, Centro 35 %). Mueve la inclinación, el grosor y el giro, y mira cuánto espacio ocupa cada rebanada en el dibujo, aunque los datos no cambian. Pon el Sur al frente con el giro en 45° y la inclinación en 55°; después pulsa «Poner la torta plana» y compara. Prueba un grosor de 0 y mira qué pasa solo con la inclinación.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-lab-2

## El eje truncado en barras: cómo un 2 % parece un 200 %

Un gráfico de barras dice «la longitud de la barra es el dato». Eso solo es cierto si el eje parte de **cero**. Si el eje se corta (un **eje truncado**, *truncated axis*), la barra ya no representa el valor, sino cuánto pasa del punto de corte, y la diferencia entre dos barras se infla. Con una cifra de ejemplo: dos barras de 98 y de 100 (una diferencia de 2 %) cortadas en 97 miden 1 y 3, y la segunda parece **tres veces** la primera, una diferencia dibujada de 200 %.

El caso de Alimentos Ejemplo: las ventas de noviembre de 2025 fueron US$7,94 M, y las de noviembre de 2026, US$8,30 M. La diferencia real es de **4,5 %**. Si el eje empieza en 7,8, las barras miden 0,14 y 0,50, y la de 2026 parece 3,6 veces la de 2025.

Algunos programas de hoja de cálculo lo hacen solos: según Wikipedia, las herramientas comerciales como Excel tienden a truncar el eje por defecto cuando todos los valores están en un rango estrecho ([Wikipedia, Misleading graph](https://en.wikipedia.org/wiki/Misleading_graph)). Por eso el gráfico del equipo de Marcela tiene el eje cortado sin que nadie lo decidiera.

### El factor de mentira, paso a paso

Edward Tufte propuso medir cuánto exagera un gráfico con el **factor de mentira** (*lie factor*), en su libro *The Visual Display of Quantitative Information* (1983). Es un cociente:

**factor de mentira = tamaño del efecto en el dibujo ÷ tamaño del efecto en los datos**

y el tamaño del efecto es la diferencia entre el segundo y el primer valor, dividida por el primero. Un gráfico honesto da 1; más de 1 exagera el cambio; menos de 1 lo esconde ([Wikipedia, Misleading graph](https://en.wikipedia.org/wiki/Misleading_graph), que reproduce la definición). La cuenta con las ventas de noviembre:

1. **Efecto en los datos:** (8,30 − 7,94) ÷ 7,94 = 0,36 ÷ 7,94 = **4,5 %**.
2. **Efecto en el dibujo, con el eje en 7,8:** las barras miden 0,14 y 0,50, y (0,50 − 0,14) ÷ 0,14 = **257 %**.
3. **Factor de mentira:** 257 ÷ 4,5 = **56,7**. El dibujo exagera la diferencia unas 57 veces.
4. Con el eje en cero, las barras miden 7,94 y 8,30, el efecto dibujado es también 4,5 % y el factor es **1,0**.

*Diagrama: **Las mismas dos barras con dos ejes.** Ventas de noviembre de 2025 (US$7,94 M) y de noviembre de 2026 (US$8,30 M). Con el eje en cero, la barra de 2026 es 1,05 veces la de 2025 y el factor de mentira es 1,0. Con el eje cortado en 7,8, la barra de 2026 parece 3,6 veces la de 2025 y el factor de mentira es 56,7. Abajo, la fórmula: efecto en el dibujo dividido por efecto en los datos, con el efecto de los datos (8,30 − 7,94) ÷ 7,94 = 4,5 %.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-diagrama-3))

Una advertencia que evita el error contrario: **la regla del cero es de las barras, no de las líneas**. En un gráfico de líneas lo que importa es la forma y el eje puede empezar donde la serie se ve mejor (el de las devoluciones puede partir de 270 cajas); lo que no se puede hacer es esconder el eje o cambiarlo sin avisar. Si una barra *tiene* que cortarse (porque una es enorme y las otras diminutas), se marca el corte con un símbolo visible en el eje y se escribe el valor en cada barra. Y el mismo cuidado sirve para los ejes que no empiezan en el mismo punto en dos gráficos que se comparan.

> **Laboratorio interactivo: Eje truncado**
>
> Dos barras con el origen del eje en tus manos. Elige qué se compara (ventas de noviembre de 2025 contra noviembre de 2026, octubre contra noviembre de 2026, o dos regiones) y mueve el deslizador desde cero hasta casi el valor de la barra más baja. Mira cuánto se infla o se encoge la diferencia dibujada, qué valor toma el factor de mentira y cuándo, con el eje en cero, vuelve a ser 1. Pulsa «Eje en cero» para volver.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-lab-1

### Práctica (en la terminal): Las mismas dos barras con el eje en cero y truncado, y el factor de mentira de cada una

Vas a dibujar con matplotlib las ventas de noviembre de 2025 y de noviembre de 2026 con el eje en cero y con el eje cortado, y a calcular el factor de mentira de cada una. Los datos son los sintéticos del curso. Necesitas Python 3 (para el entorno virtual, mira [Programación en Python](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html)).

1. En una carpeta nueva, crea un entorno virtual y instala las bibliotecas (si ya lo hiciste en el capítulo 11, usa el mismo entorno y salta este paso):

```
# Windows
python -m venv .venv
.venv\Scripts\activate
python -m pip install pandas matplotlib

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pandas matplotlib
```

2. Guarda este script como `ejes.py`:

```
import pandas as pd
import matplotlib.pyplot as plt

url = "https://aaramirez.github.io/tableros-de-indicadores/datos/ventas-mensuales.csv"
ventas = pd.read_csv(url).set_index("mes")["ventas_usd"] / 1_000_000
antes, despues = ventas["2025-11"], ventas["2026-11"]
efecto_datos = (despues - antes) / antes

def factor_de_mentira(origen):
    efecto_dibujo = (despues - origen) / (antes - origen) - 1
    return efecto_dibujo / efecto_datos

fig, ejes = plt.subplots(1, 2, figsize=(9, 4))
for eje, origen, titulo in [(ejes[0], 0, "Eje en cero"), (ejes[1], 7.8, "Eje que empieza en 7,8")]:
    eje.bar(["Nov 2025", "Nov 2026"], [antes, despues], color=["#b8bfcc", "#2a4fd6"])
    eje.set_ylim(origen, 8.5)
    eje.set_title(f"{titulo}\nfactor de mentira: {factor_de_mentira(origen):.1f}")
    eje.set_ylabel("US$ millones")
fig.tight_layout()
fig.savefig("ejes.png", dpi=150)

print(f"efecto en los datos: {efecto_datos:.1%}")
for origen in (0, 7.8):
    print(f"eje desde {origen}: factor de mentira {factor_de_mentira(origen):.1f}")
```

3. Ejecútalo y abre la imagen:

```
# Windows
python ejes.py
start ejes.png

# macOS
python3 ejes.py
open ejes.png

# Linux
python3 ejes.py
xdg-open ejes.png
```

4. Cambia el `7.8` por `7.5`, por `7.9` y por `7.0` (en el script y en el título), vuelve a ejecutarlo y anota el factor de mentira de cada uno.

**Qué observar:** el script imprime un efecto en los datos de 4,5 %, un factor de mentira de 1,0 con el eje en cero y de 56,7 con el eje en 7,8. En el gráfico de la derecha, la barra de 2026 parece 3,6 veces la de 2025, cuando los datos dicen 1,05 veces. Con el eje en 7,5 el factor baja a 18,0; con 7,0, a 8,4; con 7,9 sube a 198,5. Cuanto más cerca del valor más bajo se corta, más crece la mentira: la longitud de la barra deja de ser el dato.

## El doble eje y la correlación que no existe

El **gráfico de doble eje** (*dual-axis chart*) dibuja dos series en el mismo gráfico, cada una con su propia escala: una a la izquierda y otra a la derecha. El tablero de Marcela muestra las ventas mensuales de 2026 (eje izquierdo, de 7,0 a 8,8 millones) y los clientes activos (eje derecho, de 192.000 a 200.600). Las dos líneas casi coinciden: se lee «más clientes, más ventas».

Dos problemas. El primero: **las escalas se eligen a mano**, y se pueden elegir para que las líneas se toquen, se crucen o se separen como se quiera. El punto donde las líneas «se cruzan» no significa nada, porque cada una está en otra unidad. El segundo: dos series que suben con el tiempo **siempre** se parecen, y no por eso una explica a la otra. En 2026, las ventas subieron 9,9 % entre enero y noviembre y los clientes activos 3,8 %: ambas suben, pero a distinto ritmo, y con el doble eje no se ve.

La palabra para esto es **correlación espuria** (*spurious correlation*): dos series que se mueven juntas sin que una cause la otra, por casualidad o porque ambas dependen del tiempo, como cualquier cosa que crece. El sitio de Tyler Vigen, [Spurious Correlations](https://www.tylervigen.com/spurious-correlations), junta muchos pares de series que se parecen y no tienen nada que ver.

Few examinó el doble eje en 2008 y llegó a una conclusión drástica: no puede pensar en un solo caso en el que no haya una solución mejor que un gráfico con eje de doble escala. La alternativa que propone es la que usa la figura: expresar cada valor como porcentaje del valor inicial (un **índice**, enero igual a 100), de modo que las dos series comparten una escala común y las intersecciones tienen sentido ([Few, «Dual-Scaled Axes in Graphs», Perceptual Edge, 2008](https://www.perceptualedge.com/articles/visual_business_intelligence/dual-scaled_axes.pdf)).

*Diagrama: **Las mismas dos series con doble eje y con un índice.** Ventas mensuales y clientes activos de 2026, de enero a noviembre. A la izquierda, con doble eje, cada serie con su propia escala: las líneas casi coinciden y parece que una explica a la otra. A la derecha, en un índice con enero igual a 100: las ventas llegan a 109,9 y los clientes activos a 103,8, en una escala común. Abajo, la advertencia: dos series que suben con el tiempo siempre se parecen, y eso no prueba que una cause la otra.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-diagrama-4))

### Práctica (en el navegador): Busca en Spurious Correlations dos series que se parecen sin tener nada que ver

Abre [tylervigen.com/spurious-correlations](https://www.tylervigen.com/spurious-correlations), un sitio público y gratuito, sin registro. Elige tres de los gráficos que aparecen.

1. Para cada gráfico, anota qué dos series compara y qué rango tiene cada eje (mira los números a izquierda y derecha).
2. Pregúntate si hay una razón posible para que una cause la otra, o si las dos podrían depender de una tercera cosa (el tiempo, el crecimiento de la población).
3. Haz clic en «Show scatterplot» si el sitio lo ofrece, para ver las mismas dos series como puntos, sin el truco de los dos ejes.

**Qué observar:** cómo las escalas de los dos ejes están elegidas para que las líneas queden pegadas, y qué tan seguido el parecido viene de que ambas series suben o bajan con los años. Piensa en cuál sería la versión honesta de cada uno (un índice o un gráfico de puntos) y qué diría la correlación en un tablero de Alimentos Ejemplo.

## Demasiados colores, demasiados decimales y demasiados indicadores

Las tres trampas de esta sección engañan menos por lo que dicen que por lo que **esconden**: el dato importante queda enterrado bajo lo que sobra. Son la versión de tablero del **adorno innecesario** (*chartjunk*) y de la **relación datos-tinta** (*data-ink ratio*) del capítulo 10.

- **Demasiados colores.** Ocho colores en un gráfico de líneas, un color por cada tarjeta, un degradado que no significa nada. El capítulo 11 dio la regla: el gris es el contexto y un color es lo que importa. Cuando todo grita, no se oye nada.
- **Demasiados decimales.** La tarjeta del equipo de Marcela dice «US$ 8.300.412,37». Parece más preciso. No lo es: el dato depende de la hora de la carga nocturna, de la fecha de corte y de las notas de crédito que entren mañana. Escribir 8.300.412,37 es **precisión falsa** (*false precision*): más cifras de las que el dato sostiene. «US$8,30 M» se lee en un segundo y es igual de verdadero. Una regla de trabajo: tres cifras significativas (*significant figures*) para una cifra de tablero. Lo mismo vale para las proyecciones: un pronóstico de cierre del año de 99,7 millones no necesita decir 99.712.345.
- **Demasiados indicadores.** Cien indicadores en una pantalla no se leen: se buscan. El capítulo [1](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html) contrastó cien contra siete; el tablero estratégico de Alimentos Ejemplo tiene siete porque el comité puede mirar siete. El resto va al **tablero analítico** (*analytical dashboard*), donde se explora.

## Mapas que dibujan territorio y no personas, y áreas y volúmenes que exageran

Hay dos trampas más que tienen en común el mismo error: **usar superficie para mostrar una cantidad que no es superficie**.

**Los mapas.** Un **mapa coroplético** (*choropleth map*) pinta cada región con un color según su valor. Si la región grande y la pequeña tienen el mismo valor y por tanto el mismo color, la grande parece que importa más ([Wikipedia, Choropleth map](https://en.wikipedia.org/wiki/Choropleth_map)). En una empresa como Alimentos Ejemplo, donde el Sur ocupa un territorio enorme pero vende el 25 % del total, un mapa pintado por ventas parece decir que el Sur es una potencia. El mapa dibuja **territorio**, no pedidos, ni clientes, ni dinero. Los remedios son tres: normalizar (mostrar ventas por habitante o por cliente en lugar del total), usar símbolos proporcionales (un círculo cuyo tamaño es el valor) o un **cartograma** (*cartogram*), un mapa que deforma el tamaño de cada región para que sea proporcional a otro valor ([Wikipedia, Cartogram](https://en.wikipedia.org/wiki/Cartogram)). Y a menudo la mejor respuesta es no usar mapa: tres regiones se leen mejor en tres barras ordenadas.

**Los pictogramas.** Un **pictograma** (*pictogram*) usa un dibujo, como una caja, en lugar de una barra: «una caja grande es más ventas». El error: si el dato crece 1,6 veces y el dibujo se agranda 1,6 veces de alto **y** de ancho, su área crece 1,6 × 1,6 = 2,56 veces. Eso mismo ocurre con las ventas del Norte (US$3,32 M) contra las del Sur (US$2,075 M), una relación de 1,6: el dibujo de la caja del Norte parece ¡2,56 veces el del Sur! En la fórmula, el efecto en los datos es 0,6 y en el dibujo, 1,56: factor de mentira de 2,6. Si el dibujo se escala en tres dimensiones, el volumen crece al cubo (1,6 × 1,6 × 1,6 = 4,1). Wikipedia lo recoge: el escalado uniforme de un pictograma exagera la diferencia porque el ojo interpreta el área ([Wikipedia, Misleading graph](https://en.wikipedia.org/wiki/Misleading_graph)). La regla es la de las barras: que crezca una sola dimensión, el largo.

*Diagrama: **Dos formas de exagerar con áreas.** A la izquierda, un pictograma con una caja para las ventas del Sur (US$2,075 M) y otra para las del Norte (US$3,32 M, 1,6 veces más): si el dibujo crece 1,6 veces de alto y de ancho, su área crece 2,56 veces (factor de mentira 2,6). A la derecha, un mapa esquemático ilustrativo donde la región con más territorio ocupa la mitad del dibujo pero vende el 25 %: el mapa dibuja territorio, no ventas. Abajo, la regla: que la forma crezca igual que el dato, el largo y no el área ni el volumen.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-diagrama-5))

## Cómo revisar un tablero ajeno con honestidad: la lista de ocho preguntas

Revisar el tablero de otro es delicado: la persona que lo hizo lo hizo con buena fe, y la crítica fácil («esto engaña») suena a acusación. Tomás usa una lista de ocho preguntas que sirve para el tablero de otro y para el propio. La lista de revisión del capítulo 10 mira el diseño (¿qué sobra?, ¿qué falta?); esta mira la **honestidad** (¿el dibujo dice lo que dicen los datos?).

*Diagrama: **Las ocho preguntas para revisar un tablero ajeno.** Uno, qué pregunta responde y qué decisión permite. Dos, si cada número trae contexto: meta, mes anterior, año pasado. Tres, si las barras parten de cero y los ejes tienen unidad. Cuatro, si la forma es proporcional al dato, sin 3D, áreas ni volúmenes. Cinco, si hay doble eje y si la relación es real o solo de calendario. Seis, si el color significa algo y se entiende sin color. Siete, cuántos indicadores, colores y decimales hay, y si alguien los puede leer en cinco segundos. Ocho, de dónde vienen los datos, hasta cuándo (la fecha de corte) y qué se excluyó.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-diagrama-6))

1. **¿Qué pregunta responde y qué decisión permite?** Si no hay respuesta, es decoración (capítulo 1).
2. **¿Cada número trae contexto?** La meta, el periodo anterior y el mismo periodo del año pasado (capítulo 2).
3. **¿Las barras parten de cero y los ejes tienen unidad?** Una línea puede cortarse; una barra, no.
4. **¿La forma es proporcional al dato?** Sin 3D, sin pictogramas escalados en dos dimensiones, sin velocímetros.
5. **¿Hay doble eje?** Si lo hay, ¿la relación es real o es solo que ambas cosas suben con el tiempo?
6. **¿El color significa algo y se entiende sin color?** Un color, un significado, y un símbolo o un texto de apoyo (capítulo 11).
7. **¿Cuántos indicadores, colores y decimales?** ¿Alguien los puede leer en cinco segundos?
8. **¿De dónde vienen los datos?** La fecha de corte («Datos al 30-11-2026, 02:00»), qué se excluyó y quién es el dueño de la cifra (capítulo 13).

Una buena revisión termina en una conversación y no en un veredicto. Tomás se la devuelve a Marcela con el tablero **corregido** al lado, no con una lista de reproches: el velocímetro pasa a gráfico de bala, la torta a barras ordenadas, el eje de las barras a cero, el doble eje a un índice y la tarjeta a «US$8,30 M». Cada cambio lleva el motivo en una línea. Marcela no ve un ataque: ve su tablero mejor.

> **Laboratorio interactivo: Corrige el tablero**
>
> Seis gráficos de un tablero comercial de Alimentos Ejemplo; cinco tienen una trampa y uno no. Con la lista de ocho preguntas en la mano, marca los que creas mal hechos: si aciertas, el gráfico se reemplaza por la versión honesta y se explica el porqué; si te equivocas, cuenta como falsa alarma. Intenta corregir los cinco sin ninguna falsa alarma, y fíjate en el sexto, que parte de un eje que no es cero y aun así está bien.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/12-lo-que-no-se-debe-hacer.html#12-lab-3

**Con qué se hace.** La lista de revisión puede vivir en la **plantilla** del tablero (una hoja de la ficha o un archivo en el repositorio) y repasarse antes de cada publicación. Una inteligencia artificial (IA, *artificial intelligence*) sirve como segundo par de ojos: se le pasa una captura y las ocho preguntas, y propone qué mirar. No reemplaza la lectura propia, porque la IA también se equivoca y puede proponer justamente un gráfico en 3D; el capítulo [16](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html) muestra cómo verificarla.

> **En la práctica.** El lunes 25 de enero, Tomás le devuelve a Marcela el tablero corregido y una página con las ocho preguntas. En la reunión, el jefe de logística pregunta por qué el velocímetro desapareció; Tomás pone lado a lado el velocímetro y el gráfico de bala del avance de ventas y, en vez de explicar teoría, señala que la barra no llega a la marca y que faltan 0,17 millones. Marcela decide que la lista de ocho preguntas se usará antes de cada comité de indicadores, y Camila Rojas, gerente de control de gestión, la agrega al procedimiento de publicación de tableros. Con qué se hace: la lista en una hoja compartida, y las pruebas de los capítulos 10 y 11 (cinco segundos y simulación de daltonismo) antes de publicar.

La idea clave: **Un gráfico engaña muchas veces sin mala intención: si la forma exagera el dato, el tablero pierde la confianza de quien lo mira.**

### Pruébate

- **¿Por qué un velocímetro es un mal gráfico para un tablero?**
  Respuesta: Ocupa mucho espacio para un solo dato, no dice cuánto falta ni la cifra de cada zona, depende del color y del ángulo (lo que el ojo compara peor) y no muestra historia. El gráfico de bala dice lo mismo, con las cifras y los rangos, en una fracción del espacio.
- **¿Qué le pasa a una torta cuando se le agrega 3D e inclinación?**
  Respuesta: La rebanada de adelante muestra su cara y su pared lateral, y ocupa más superficie en el dibujo que lo que vale; la de atrás se esconde. Con el Sur al frente (25 %), el dibujo le da cerca de 38 % del área.
- **¿Cómo se calcula el factor de mentira y cuándo es honesto el gráfico?**
  Respuesta: Es el efecto que muestra el dibujo dividido por el efecto que tienen los datos, donde el efecto es la diferencia entre el segundo y el primer valor dividida por el primero. Es honesto cuando vale 1.
- **Las ventas pasan de 7,94 a 8,30 millones y el eje de las barras empieza en 7,8. ¿Cuál es el factor de mentira?**
  Respuesta: El efecto en los datos es 4,5 % y el efecto dibujado es (0,50 − 0,14) ÷ 0,14 = 257 %, así que el factor es 56,7: el dibujo exagera la diferencia unas 57 veces.
- **¿Una línea también debe partir de cero?**
  Respuesta: No. La regla del cero es de las barras, porque su longitud es el dato. En una línea lo que se lee es la forma, y el eje puede empezar donde la serie se ve mejor, siempre que se muestre y no cambie sin avisar.
- **¿Por qué un doble eje puede mostrar una relación que no existe?**
  Respuesta: Porque cada escala se elige a mano y se puede elegir para que las líneas se toquen, y porque dos series que suben con el tiempo siempre se parecen. La alternativa es un índice (enero igual a 100) en una escala común.
- **¿Por qué «US$ 8.300.412,37» es peor que «US$8,30 M»?**
  Respuesta: Es precisión falsa: más cifras de las que el dato sostiene, que cambia con la carga de mañana. Cuesta más leerlo y no agrega información. Tres cifras significativas bastan en un tablero.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una escala logarítmica y por qué un gráfico con eje logarítmico puede engañar a quien no lo nota?
   Pista: busca «logarithmic scale misleading graph».
2. ¿Qué es el índice de discrepancia gráfica (*graph discrepancy index*) y en qué se parece y se diferencia del factor de mentira?
   Pista: busca «graph discrepancy index Steinbart».
3. ¿Qué es la paradoja de Simpson y por qué un gráfico agregado puede mostrar lo contrario de lo que muestran sus grupos?
   Pista: busca «paradoja de Simpson ejemplos».
4. Si se corta el eje de una barra con un símbolo de quiebre (//), ¿lo aceptan las guías de estilo de visualización, o se recomienda otro gráfico?
   Pista: busca «broken axis bar chart guidance».
5. ¿Cuándo un cartograma corrige el engaño de un mapa coroplético y cuándo introduce uno nuevo, al deformar la forma de las regiones?
   Pista: busca «cartogram vs choropleth distortion».

### Para saber más

- [Few, «Dual-Scaled Axes in Graphs: Are They Ever the Best Solution?» (Perceptual Edge, 2008)](https://www.perceptualedge.com/articles/visual_business_intelligence/dual-scaled_axes.pdf) · lectura
- [Few, especificación del gráfico de bala (Perceptual Edge, 2006–2013)](https://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf) · lectura
- [Few, «Save the Pies for Dessert» (Perceptual Edge, 2007)](https://www.perceptualedge.com/articles/visual_business_intelligence/save_the_pies_for_dessert.pdf) · lectura
- [Wikipedia: Misleading graph (inglés)](https://en.wikipedia.org/wiki/Misleading_graph) · lectura
- [Spurious Correlations, de Tyler Vigen](https://www.tylervigen.com/spurious-correlations) · sitio
- [Wikipedia: Choropleth map (inglés)](https://en.wikipedia.org/wiki/Choropleth_map) · lectura
- [Tableros de indicadores: Elegir el gráfico y el color](https://aaramirez.github.io/tableros-de-indicadores/11-elegir-grafico-y-color.html) · curso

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

---

# Herramientas del mercado: Power BI, Tableau, Data Studio, Metabase, Superset y Grafana

*Con el modelo de datos ordenado, Tomás Quintero tiene que contestar una pregunta que lleva semanas esquivando: ¿en qué herramienta dibuja los tableros de Alimentos Ejemplo? Valeria Saavedra quiere algo ya, Sebastián Prieto pide el suyo y Ricardo Benavides pregunta cuánto cuesta. Este capítulo recorre las cinco familias de herramientas (la hoja de cálculo, el BI de autoservicio, el BI de código abierto, Grafana y el tablero propio), qué trae cada una para ritmo, tendencia y proyección, cómo se elige y qué decide Tomás. Harás dos laboratorios y una práctica en el navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html.

El lunes 25 de enero de 2027, **Tomás Quintero**, analista de inteligencia de negocios (BI, *Business Intelligence*) de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados), tiene el almacén ordenado: `dw.fact_ventas`, el calendario, la vista `dw.v_ventas_netas` y la carga de las 02:00 con sus controles (el [capítulo 13](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html)). Hasta hoy los tableros vivían en hojas de cálculo y en un par de gráficos improvisados. Ahora le piden más: **Valeria Saavedra**, la directora financiera, quiere el ritmo del mes cada mañana; **Sebastián Prieto**, el gerente de compras, pide su propio tablero con el costo de material por caja (13,50 USD, meta 12,15 a diciembre de 2027); y **Ricardo Benavides**, el director general, solo pregunta: «¿qué hay que comprar y cuánto cuesta?». Tomás responde lo que responde un buen analista: «primero la pregunta, luego los datos, y al final dónde se dibuja». Este capítulo es ese «al final».

Una advertencia que vale para todo el capítulo: las herramientas cambian de nombre, de precio y de funciones cada año. Los productos aparecen como **ejemplos públicos del mercado**, no como recomendaciones, y lo que se dice de cada uno es lo que su documentación publicaba a diciembre de 2026; cada afirmación lleva su enlace. Todos los datos del curso son **sintéticos**.

> **Imagínalo así.** Moverse por la ciudad. A pie llegas a cualquier parte y no pagas nada, pero no cargas a veinte personas. El autobús lleva a muchos por rutas ya hechas, con boleto y con horario. Un vehículo que compras e instalas tú te deja decidir la ruta, pero te toca mantenerlo. El tren de cercanías vigila su horario al minuto. Y construir tu propio vehículo da control total, a cambio de meses de trabajo. Ninguno es «el mejor»: cada trayecto pide el suyo, y las ciudades usan varios a la vez.

*Diagrama: **Cinco familias de herramientas.** De izquierda a derecha, de lo más fácil de empezar a lo que más control da: la hoja de cálculo (Excel, Google Sheets), el BI de autoservicio (Power BI, Tableau, Data Studio, antes Looker Studio), el BI de código abierto (Metabase, Apache Superset), los tableros de operación en tiempo casi real (Grafana) y el tablero propio en HTML y JavaScript. Cada una indica para qué sirve mejor. Debajo, una flecha que va de «más fácil y rápido de empezar» a «más control y más trabajo».* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html#14-diagrama-1))

## La hoja de cálculo: el primer tablero de casi todas las empresas y su límite

La **hoja de cálculo** (*spreadsheet*; Excel y Google Sheets son los ejemplos más conocidos) es el primer tablero de casi todas las empresas, y lo seguirá siendo. Abre rápido, todos la saben usar y permite prototipar un indicador en una tarde. Cuando Camila Rojas empezó el catálogo de indicadores, lo hizo en una hoja (la hoja compartida de 2027 del curso [Definir indicadores](https://aaramirez.github.io/definicion-de-indicadores/13-catalogo-capa-semantica-e-ia.html)), y Tomás la sigue usando para explorar.

Para ritmo, tendencia y proyección, las hojas traen funciones propias. **Excel** tiene `FORECAST.ETS`, que predice un valor futuro con la versión AAA (error, tendencia y estacionalidad aditivos) del algoritmo de **suavizado exponencial** (*ETS*, *Exponential Smoothing*) y `FORECAST.LINEAR`, la recta de tendencia; según Microsoft, `FORECAST.ETS` no está disponible en Excel para la web, iOS ni Android ([documentación](https://support.microsoft.com/en-us/office/forecast-ets-function-15389b8b-677e-4fbd-bd95-21d464333f41)). **Google Sheets** ofrece `FORECAST`, `FORECAST.LINEAR`, `TREND` y `GROWTH`, todas de recta o de crecimiento exponencial; su lista de funciones no trae una versión de suavizado exponencial ([lista de funciones](https://support.google.com/docs/table/25273)). El método de fondo, el suavizado exponencial y Holt-Winters, es del [capítulo 8](https://aaramirez.github.io/tableros-de-indicadores/08-proyeccion-lineal-y-holt-winters.html).

Su límite también es conocido, y viene de cuatro cosas:

- **Las versiones.** `ventas_final_v2.xlsx` circula por correo y nadie sabe cuál es la buena. Un tablero publicado tiene una sola fuente.
- **Los permisos.** Una hoja se comparte entera o no se comparte: no es fácil mostrarle a Sebastián solo las filas de compras.
- **La definición repetida.** La fórmula de «ventas netas» vive en cada archivo que la copia; es justo el problema del capítulo 13.
- **La actualización a mano.** Nadie baja el dato cada mañana a las 7. Y una hoja de Excel admite 1.048.576 filas por hoja (según las [especificaciones de Microsoft](https://support.microsoft.com/en-us/office/excel-specifications-and-limits-1672b34d-7043-467e-8e27-269d656771c3)): las líneas de venta de varios años no caben.

Por eso la hoja es un excelente **banco de pruebas** y un mal **tablero de toda la empresa**.

## BI de autoservicio: Power BI, Tableau y Data Studio (antes Looker Studio) como ejemplos del mercado

Las herramientas de **BI de autoservicio** (*self-service BI*) están hechas para que un analista conecte datos, arme un modelo y publique tableros con permisos, sin que cada cambio pase por el equipo de sistemas. Tres ejemplos del mercado: **Power BI** (de Microsoft), **Tableau** y **Data Studio** (de Google; hasta hace poco se llamaba Looker Studio). Se parecen mucho en lo que hacen:

- **Se conectan** a bases de datos, hojas y archivos, y actualizan los datos de forma programada.
- **Tienen un modelo**: se les dicen las uniones (el modelo de estrella del capítulo 13) y un lector arrastra campos sin escribir **SQL** (*Structured Query Language*, lenguaje de consultas).
- **Publican con permisos**: el director ve el tablero estratégico y el gerente de compras, el suyo.
- **Dan un lenguaje de cálculo** para los indicadores. En Power BI, las medidas se escriben en **DAX** (*Data Analysis Expressions*, expresiones de análisis de datos) y hay funciones de inteligencia de tiempo para comparar con el periodo anterior o el año pasado ([documentación](https://learn.microsoft.com/en-us/dax/time-intelligence-functions-dax)).

Y traen **ayudas de análisis** a un clic. En Power BI, el panel de **Analytics** agrega al gráfico líneas de referencia (constantes y dinámicas), barras de error, detección de anomalías y un **pronóstico** con longitud e intervalo de confianza; el pronóstico solo está disponible en gráficos de líneas ([documentación](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-analytics-pane)). En **Tableau**, el pronóstico de series de tiempo usa **modelos de suavizado exponencial** en Tableau Desktop: da más peso a lo reciente y captura tendencia y estacionalidad ([documentación](https://help.tableau.com/current/pro/desktop/en-us/forecasting.htm)). En **Data Studio**, la documentación de gráficos describe líneas de tendencia lineales, polinómicas y exponenciales ([documentación](https://support.google.com/looker-studio/answer/7059697)); su documentación de gráficos no menciona un pronóstico integrado (a diciembre de 2026), y conviene revisar si ya existe.

Las diferencias son de dosis: dónde corre cada una (Power BI Desktop, por ejemplo, es una aplicación de Windows según su documentación; Data Studio y los servicios en la nube corren en el navegador), cuánto cuesta cada licencia por lector y por creador (revisa siempre la página de precios vigente), qué tan abierto es el lenguaje y con qué otros productos de la misma empresa se lleva mejor.

La trampa del autoservicio es que, sin la capa de definiciones, cada creador calcula su propia «venta». Es el caso de las dos cifras del capítulo 13, ahora con mejores gráficos.

## BI de código abierto: Metabase y Apache Superset como ejemplos

El **BI de código abierto** (*open source BI*) hace lo mismo que el de autoservicio, pero su programa se puede descargar e instalar en servidores propios. Dos ejemplos del mercado son **Metabase** y **Apache Superset**.

**Metabase** se presenta como análisis de autoservicio para el equipo; ofrece una edición de código abierto que se puede alojar por cuenta propia ([sitio](https://www.metabase.com/start/oss/)) y versiones de pago, en la nube o instaladas. Para nuestros temas tiene tres piezas útiles. La visualización **Trend** muestra un número junto a su comparación con el periodo anterior, una meta o el valor de otra columna ([documentación](https://www.metabase.com/docs/latest/questions/visualizations/trend)): es la tarjeta del capítulo 2. Los gráficos de líneas admiten **líneas de meta** (que sirven con alertas) y una **línea de tendencia** que Metabase elige sola entre las que mejor ajustan ([documentación](https://www.metabase.com/docs/latest/questions/visualizations/line-bar-and-area-charts)). Y la expresión **Offset** permite comparar cada mes con el mismo mes del año anterior ([guía](https://www.metabase.com/learn/metabase-basics/querying-and-dashboards/time-series/time-series-comparisons)).

**Apache Superset** es, en palabras de su sitio, una plataforma de código abierto de exploración y visualización de datos ([sitio](https://superset.apache.org/)). Sus gráficos de series de tiempo tienen una sección de análisis avanzado con **ventana móvil** (la media móvil del [capítulo 5](https://aaramirez.github.io/tableros-de-indicadores/05-medias-moviles-y-descomposicion.html)) y **comparación de periodos**, con salidas de valor real, diferencia absoluta, cambio porcentual y razón, según la [documentación de Preset sobre esas funciones](https://docs.preset.io/docs/rolling-window) y sobre la [comparación de tiempo](https://docs.preset.io/docs/time-comparison).

La diferencia con el autoservicio comercial no es la lista de gráficos, sino **quién se encarga**: alguien instala, actualiza y asegura el servidor, o paga porque lo haga el proveedor. El código abierto suele ahorrar licencias y costar personas, y es una apuesta válida cuando hay un equipo técnico (o un proveedor) y se quiere evitar la dependencia de un solo vendedor.

Sobre el ritmo de ejecución, Metabase publica una guía de **tablero de ritmo de gasto** (*ad spend pacing*): gasto del mes contra el presupuesto, ritmo diario contra **ritmo necesario** (*required run rate*, lo que falta ÷ los días que quedan) y proyección lineal al cierre ([guía](https://www.metabase.com/dashboards/ad-spend-pacing)). Es el cálculo del capítulo 3 con otro ejemplo, y muestra algo importante: **el ritmo y la proyección no vienen hechos; se arman** con una consulta y una tabla de presupuestos.

## Tableros de operación y métricas en tiempo casi real: Grafana y las bases de series de tiempo

**Grafana** es muy usada para vigilar sistemas, y por eso es la herramienta de lo que cambia rápido. Su código es abierto con licencia **AGPL-3.0** (*GNU Affero General Public License*, una licencia de software libre) ([repositorio](https://github.com/grafana/grafana)) y existe una versión administrada en la nube, con un nivel gratuito, según el [sitio de Grafana](https://grafana.com/oss/grafana/). Una **base de datos de series de tiempo** (*time series database*) guarda mediciones con su hora, millones por minuto, y Prometheus e InfluxDB son ejemplos de las que Grafana consulta.

Lo propio de Grafana, para nuestro curso:

- **Paneles que se refrescan solos.** El tablero tiene un control de refresco automático con el intervalo que se escoja ([documentación](https://grafana.com/docs/grafana/latest/dashboards/use-dashboards/)).
- **Umbrales y alertas.** Un panel pinta de color cuando el valor cruza un **umbral** (*threshold*, el valor que cambia el color), y las reglas de alerta avisan por correo o mensajería.
- **Comparar con el pasado.** Un panel puede desplazar su rango de tiempo respecto del selector del tablero: «dos horas antes» o «la semana anterior» ([documentación](https://grafana.com/docs/grafana/latest/panels-visualizations/query-transform-data/)).
- **Proyecciones con consulta.** Con Prometheus, `predict_linear` extrapola una recta de regresión sobre los últimos datos, y `double_exponential_smoothing` (antes llamada `holt_winters`) es el suavizado de Holt, aunque está marcada como experimental y hay que activarla con una opción ([funciones de Prometheus](https://prometheus.io/docs/prometheus/latest/querying/functions/)). Grafana documenta cómo alertar sobre pronósticos con `predict_linear` ([guía](https://grafana.com/docs/grafana/latest/alerting/guides/alerting-on-forecasts/)).

¿Sirve para el tablero de operaciones de Federico Lagos? Hoy, **no hace falta**: sus decisiones son del día siguiente y la carga es nocturna (la frontera del capítulo 13). Grafana tendría sentido si el almacén tuviera mediciones continuas (la temperatura de una cámara de frío, la cola de camiones en el muelle) y decisiones que no pueden esperar. Tomás lo deja anotado como «en espera». El [curso sobre el call center](https://aaramirez.github.io/call-center/11-metricas.html) muestra un caso donde sí cuenta: el tablero en tiempo real de una operación de atención.

## Qué trae cada una para ritmo, tendencia y proyección: cálculos rápidos, pronóstico integrado y lo que hay que programar

Todas las herramientas dibujan una línea y una meta. Lo que las diferencia es **cuánto del trabajo analítico traen hecho**. Hay tres niveles:

1. **Cálculo hecho a un clic**: la línea de meta, la comparación con el periodo anterior, la línea de tendencia. Barato y muy útil para la lectura de un vistazo.
2. **Pronóstico integrado**: un botón que proyecta con un método que no eliges del todo. Cómodo, pero es una caja cerrada: no sabe de tus días hábiles ni de tu temporada, y tú no controlas el intervalo.
3. **Calculado por ti**: el ritmo de ejecución, el ritmo necesario y la proyección con calendario (capítulos 3 y 4) se escriben como una medida, una vista o una consulta. Cuesta más y es **lo que garantiza que el cálculo es el tuyo y es el mismo en todos los tableros**.

*Diagrama: **¿Dónde se calcula el ritmo?** Cuatro capas de abajo hacia arriba: el almacén de datos, la capa de definiciones (`dw.v_ventas_netas`, `dw.v_otif`), los cálculos de la herramienta (medidas y fórmulas) y el gráfico (líneas de tendencia y pronóstico integrado). A la derecha, el comentario de cada capa: en el gráfico, un adorno para mirar que no se reutiliza; en la herramienta, rápido pero propio de cada tablero; en la capa de definiciones, una vez para todos. El indicador oficial se calcula abajo; el adorno visual, arriba.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html#14-diagrama-2))

La regla de Tomás: **el indicador oficial se calcula abajo** (en la vista del almacén, una vez), y **el adorno visual, arriba** (una línea de tendencia o una media móvil que la herramienta dibuja con un clic y que nadie cita como cifra). Si el pronóstico de cierre aparece en una reunión, su método está en una vista que tiene dueño y versión.

*Diagrama: **Lo que trae hecho cada herramienta y lo que armas tú** (según su documentación a diciembre de 2026). Excel: `FORECAST.ETS` y `FORECAST.LINEAR`. Google Sheets: `FORECAST`, `TREND` y `GROWTH`, sin versión de suavizado exponencial. Power BI: líneas de referencia y pronóstico en gráficos de líneas. Tableau: pronóstico por suavizado exponencial en Desktop. Data Studio: línea de tendencia y comparación; no se menciona pronóstico integrado. Metabase: Trend, líneas de meta y de tendencia, y Offset. Superset: ventana móvil y comparación de periodos. Grafana: umbrales, desplazamiento de tiempo y, con Prometheus, `predict_linear`. Todo lo demás se arma con fórmulas, consultas o código.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html#14-diagrama-3))

> **Laboratorio interactivo: El mismo gráfico en tres herramientas**
>
> El acumulado de ventas de noviembre de Alimentos Ejemplo al día 18, dibujado en tres estilos: de hoja de cálculo, de BI de autoservicio y de panel de series de tiempo. Marca lo que quieres ajustar (la meta, la banda de proyección, el color según la meta, la actualización automática) y mira en cada estilo si se hace con un clic, con una fórmula, con código, a mano o si no se puede. Los dibujos son ilustrativos, no capturas de productos.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html#14-lab-2

### Práctica (en el navegador): Abre un tablero público de Grafana y una guía de Metabase, sin registro

No necesitas cuenta. Abre en una pestaña [Grafana Play](https://play.grafana.org/d/000000110/business-metrics), el sitio de demostración público de Grafana: se abre en modo de solo lectura (arriba a la derecha aparece «Sign in», que no debes usar). Abre en otra pestaña la [guía de Metabase sobre el ritmo de gasto](https://www.metabase.com/dashboards/ad-spend-pacing). La demostración interactiva de Metabase pide crear una cuenta de prueba de 14 días, así que esta práctica usa su guía pública, que muestra el tablero y cómo se arma.

1. En Grafana Play, mira el tablero «Business Metrics»: cuatro tarjetas con un número grande y una línea mínima (*sparkline*) y un color según umbral. Cuenta cuántos clics cuesta cambiar el rango de fechas: el selector está arriba, al lado de «Last 24 hours». Cámbialo a «Last 7 days».
2. Abre el menú de refresco (la flecha junto al botón de actualizar) y mira qué intervalos ofrece.
3. En la guía de Metabase, lee la lista de tarjetas que lleva el tablero y busca cuáles tienen que ver con **ritmo** (ritmo diario contra ritmo necesario) y con **proyección** (proyección al cierre del mes).
4. Haz una tabla de dos filas (Grafana y Metabase) con tres columnas: clics para filtrar por fecha, indicadores con ritmo o proyección ya hechos y qué habría que programar para tener el ritmo del mes de Alimentos Ejemplo.

**Qué observar:** en Grafana, filtrar por fecha cuesta dos clics y cambiar el refresco, uno más; las tarjetas muestran valor, historia y color, pero ninguna trae ritmo ni proyección al cierre: el dato es de operación, no de cumplimiento de metas. En la guía de Metabase, el ritmo y la proyección **aparecen como tarjetas, pero se arman** con una consulta que une el gasto diario con una tabla de presupuestos. La conclusión del capítulo: el ritmo siempre se calcula; la herramienta solo lo dibuja. El contenido de Grafana Play cambia con el tiempo y los tableros de ejemplo pueden no ser los mismos que el día de este curso.

## Criterios de elección: costo, curva de aprendizaje, gobierno, fuentes de datos, actualización y dependencia del proveedor

Elegir por el gusto del último que dio una charla sale caro. Tomás usa seis criterios y los pone por escrito antes de mirar productos:

| Criterio | La pregunta |
|---|---|
| **Costo** | ¿Cuánto cuesta al año, sumando licencias, servidor y horas de personas? El software gratuito rara vez es gratis de operar. |
| **Curva de aprendizaje** | ¿Cuántas semanas tarda en producir un tablero útil alguien que no programa? |
| **Gobierno** | ¿Hay permisos por rol, una sola definición por indicador, historial de cambios y seguridad por filas (que un gerente regional vea solo su región)? |
| **Fuentes de datos** | ¿Se conecta con el almacén y con el **ERP** (*Enterprise Resource Planning*, el sistema donde se factura) sin copiar archivos a mano? |
| **Actualización** | ¿Cada cuánto refresca y aguanta esa frecuencia (capítulo 13)? |
| **Dependencia del proveedor** | ¿Qué pasa si el producto cambia de precio o de dueño? ¿Se pueden llevar las definiciones a otro lado? |

El último es el menos mirado y el que más se paga: las definiciones guardadas dentro de la herramienta (medidas DAX, campos calculados) se van con ella. Las que viven en el almacén, en una vista, **se quedan en casa**. Otra razón para el capítulo 13.

Cada criterio pesa distinto según el tablero. Un tablero estratégico mensual para siete lectores pide gobierno y facilidad, no tiempo real. Uno de operaciones con decisiones dentro del día pide frescura. Uno táctico semanal pide comparaciones con el periodo anterior y ritmo.

> **Laboratorio interactivo: Matriz de decisión**
>
> Cinco familias de herramientas y cinco criterios (costo, facilidad, gobierno, tiempo real y ritmo y proyección ya hechos). Mueve el peso de cada criterio de 0 a 5, o elige una de las tres situaciones de Alimentos Ejemplo, y mira cómo se reordenan las barras y cuándo cambia la ganadora. Los puntajes de cada familia son ilustrativos.
>
> Se usa en la página: https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html#14-lab-1

Un ejercicio de honestidad: si un cambio pequeño de pesos cambia la ganadora, la diferencia entre herramientas es menor que la diferencia entre **cómo las usa cada equipo**. Eso es normal. La matriz no sustituye una prueba de dos semanas con un tablero real.

## Comprar, combinar o construir: la decisión de Tomás Quintero para Alimentos Ejemplo

Con los criterios escritos, Tomás hace lo que hace cualquier equipo ordenado: una pregunta tras otra. ¿Hay datos ordenados con una definición por indicador? Sí, desde el capítulo 13. ¿Los lectores son muchos, no programan y necesitan permisos? Sí: Ricardo, Marcela, Valeria, Sebastián y Federico, más el comité. Entonces el camino es una herramienta de BI. ¿Hay una pieza que esa herramienta no dibuje bien? Sí: el gráfico de ritmo del mes con su banda de proyección, que el pronóstico integrado no hace con los días hábiles de Alimentos Ejemplo.

*Diagrama: **Árbol de decisión para comprar, combinar o construir.** Primera pregunta: ¿hay datos ordenados con una definición por indicador? Si no, primero el modelo de datos. Si sí: ¿los lectores son muchos, no programan y necesitan permisos? Si no, se construye un tablero propio. Si sí: ¿hay una pieza que la herramienta no dibuja bien? Si no, se adopta el BI tal cual; si sí, se combina el BI con una pieza propia.* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html#14-diagrama-4))

La decisión, que Tomás escribe en una página para Ricardo y Valeria, es **combinar**:

- **Una herramienta de BI de autoservicio** para los tableros estratégico, comercial, de operaciones y de compras, con permisos por rol. Qué producto es la decisión de compras y de sistemas, tras la prueba de dos semanas del criterio anterior; el curso no recomienda marcas.
- **Un tablero propio pequeño** para el ritmo del mes con su banda de proyección, que Tomás mantiene él mismo y que sirve además de prototipo. Cómo se arma está en el [capítulo 15](https://aaramirez.github.io/tableros-de-indicadores/15-tablero-propio-en-html.html).
- **La hoja de cálculo**, solo para explorar.
- **Grafana, en espera**, hasta que haya decisiones dentro del día.
- **Todo sobre el mismo almacén y la misma capa de definiciones**, así que cambiar de herramienta en dos años será una decisión de dibujo, no de cifras.

*Diagrama: **La decisión de Tomás: combinar.** Abajo, el almacén de datos con su capa de definiciones (`dw.fact_ventas`, `dw.v_ventas_netas`, `dw.v_otif`). Encima, cuatro bloques que leen la misma definición: el BI de autoservicio (tableros estratégico, comercial, de operaciones y de compras, con permisos por rol), un tablero propio (el ritmo del mes con banda de proyección, que mantiene Tomás), la hoja de cálculo (solo para explorar, Tomás y Camila) y Grafana (en espera, para decisiones dentro del día).* ([ver el diagrama](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html#14-diagrama-5))

En esa misma conversación, Ricardo hace la pregunta de siempre. Tomás no le da un precio inventado: le da la lista de lo que hay que sumar (licencias por creador y por lector, el servidor si lo hay, las horas de mantenimiento y de capacitación) y una fecha: tendrá la cifra después de la prueba. La herramienta se elige **al final**, y el [capítulo 16](https://aaramirez.github.io/tableros-de-indicadores/16-ia-practica-guia.html) muestra cómo un asistente de **inteligencia artificial** (IA, *artificial intelligence*) ayuda a armar el borrador del tablero sobre cualquiera de ellas. Para el mismo problema desde el ángulo del EBITDA, está el capítulo de herramientas de [Árboles de valor](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html).

> **En la práctica.** Una regla útil para cualquier empresa: antes de comprar, arma **el mismo tablero de un indicador** en dos herramientas finalistas con datos sintéticos (como los de este curso) y mide tres cosas: cuánto tardó alguien que no programa, cuántas veces tuvo que escribir un cálculo propio, y si el resultado se puede mostrar con permisos distintos a dos lectores. Con esa prueba, la discusión deja de ser de gustos. Con qué se hace: los datos sintéticos de Alimentos Ejemplo están publicados en `datos/` y cargarlos en una herramienta de BI es una de las primeras cosas que cualquiera de ellas enseña.

La idea clave: **La herramienta se elige al final: primero la pregunta, luego los datos y por último dónde se dibuja.**

### Pruébate

- **¿Por qué la hoja de cálculo es buena para prototipar y mala como tablero de toda la empresa?**
  Respuesta: Es rápida y todos la saben usar, pero tiene versiones sueltas, permisos de todo o nada, la definición repetida en cada archivo, actualización a mano y un límite de filas por hoja.
- **¿Qué diferencia hay entre el BI de autoservicio y el BI de código abierto?**
  Respuesta: Hacen casi lo mismo; la diferencia es quién se encarga: en el de código abierto el programa se puede instalar en servidores propios, y la empresa (o un proveedor) lo opera y lo asegura. Suele ahorrar licencias y costar personas.
- **¿Para qué tipo de decisión se usa Grafana y por qué todavía no la necesita Alimentos Ejemplo?**
  Respuesta: Para series de tiempo que cambian rápido y decisiones dentro del día. Las decisiones del tablero de operaciones de Federico son del día siguiente y la carga es nocturna, así que no hace falta.
- **¿Por qué conviene calcular el ritmo en la capa de definiciones y no solo con el botón de pronóstico de la herramienta?**
  Respuesta: Porque el pronóstico integrado es una caja cerrada: no usa tus días hábiles y no controlas el método ni el intervalo. Una vista con dueño y versión da la misma cifra en todos los tableros.
- **¿Cuál es el criterio de elección que más se paga y menos se mira?**
  Respuesta: La dependencia del proveedor: las definiciones guardadas dentro de la herramienta se van con ella; las que viven en una vista del almacén se quedan.
- **¿Qué significa «combinar» en la decisión de Tomás?**
  Respuesta: Un BI de autoservicio para los tableros de los directivos, un tablero propio para el ritmo con banda de proyección, la hoja solo para explorar y Grafana en espera, todo sobre el mismo almacén y la misma capa de definiciones.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre **importar** los datos a la herramienta de BI y consultarlos **directamente** en el almacén cada vez, y qué cuesta cada una?
   Pista: busca «import mode vs DirectQuery».
2. ¿Qué es la **seguridad por filas** (*row-level security*) y cómo logra que un gerente regional vea solo su región?
   Pista: busca «row-level security BI».
3. ¿Qué significa que un programa tenga licencia **AGPL** y qué obligaciones trae para quien lo ofrece como servicio?
   Pista: busca «AGPL license explained».
4. ¿Qué distingue a **Prometheus** de **InfluxDB**, dos bases de series de tiempo que Grafana consulta?
   Pista: busca «Prometheus vs InfluxDB».
5. ¿Qué es el **inicio de sesión único** (*single sign-on*, SSO) y por qué es un criterio de gobierno al elegir una herramienta?
   Pista: busca «single sign-on SAML OIDC».

### Para saber más

- [Grafana Play: demostración pública de Grafana](https://play.grafana.org) · demostración
- [Metabase: tablero de ritmo de gasto](https://www.metabase.com/dashboards/ad-spend-pacing) · guía
- [Power BI: el panel Analytics](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-analytics-pane) · documentación
- [Tableau: pronóstico](https://help.tableau.com/current/pro/desktop/en-us/forecasting.htm) · documentación
- [Prometheus: funciones de consulta](https://prometheus.io/docs/prometheus/latest/querying/functions/) · documentación
- [Apache Superset](https://superset.apache.org/) · sitio
- [Árboles de valor: herramientas del mercado](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html) · curso
- [Analítica de datos: herramientas e IA como analista](https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html) · curso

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
