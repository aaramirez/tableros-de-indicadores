# Tableros de indicadores: ritmo, tendencia y proyección

> Cómo se construye un tablero de indicadores que se entiende de un vistazo: los tipos de tablero (estratégico, táctico, operativo y analítico), cómo se ve un indicador contra su meta y contra su historia, el ritmo (avance contra la meta prorrateada, run rate y ritmo necesario), la tendencia (medias móviles, descomposición, gráficos de control), la proyección con intervalos y escenarios, el diseño visual (Few, Tufte), el camino del dato al tablero, las herramientas del mercado, un tablero propio en HTML y JavaScript y el apoyo de la IA.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/tableros-de-indicadores/

---

# Tabla de contenido

*Los 16 capítulos con sus secciones, sus laboratorios y sus prácticas. Está en revisión: todavía puede cambiar.*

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

### 14. Herramientas del mercado: Power BI, Tableau, Looker Studio, Metabase, Superset y Grafana

Las familias de herramientas para hacer tableros, en qué se parecen, en qué se diferencian y cómo elegir según el caso.

- La hoja de cálculo: el primer tablero de casi todas las empresas y su límite
- BI de autoservicio: Power BI, Tableau y Looker Studio como ejemplos del mercado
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
