---
title: "Gemelos digitales"
version: "v4.2.6"
last_updated: "2026-11-26"
owner: "Product"
status: "stable"
---

# Gemelos digitales

Un gemelo digital es un plano, foto o esquema de tu instalación con datos encima. Sirve para ver cada medición en el lugar o equipo al que pertenece y, en equipos compatibles, para operarlos desde ahí.

Un gemelo se arma con tres piezas:

- **Imagen de fondo**: el plano o esquema sobre el que trabajas.
- **Superposiciones**: los elementos que colocas encima, como textos, punteros, botones, íconos con valores o controles de equipos.
- **Variables**: los datos que muestran los textos, por ejemplo la temperatura actual de una sala.

## Encontrar un gemelo

Abre **Gemelos digitales** en el menú. El listado muestra la imagen, el nombre y la descripción de cada gemelo, si **es borrador** y cuándo se creó. El buscador encuentra gemelos por nombre, descripción o etiquetas, y el filtro **Archivado** muestra los archivados.

Pulsa el nombre para consultarlo. El menú de cada fila ofrece, según tus permisos:

1. **Configuración**: cambia nombre, descripción, etiquetas, imagen y tamaño.
2. **Diseñar**: abre el editor.
3. **Info**: muestra los datos del gemelo en una tabla que puedes copiar.

También puedes llegar a un gemelo desde un [activo](../organizacion/activos.md). En la ficha del activo, **Gemelos digitales del activo** lista los gemelos vinculados y permite vincular otros o desvincularlos. Desvincular un gemelo no lo elimina.

## Crear un gemelo

:::steps
1. **Nombre y descripción**: identifica el lugar, por ejemplo **Sala de equipos**.
2. **Etiquetas**: añade palabras para encontrarlo con el buscador.
3. **Imagen**: sube el plano o esquema que servirá de fondo.
4. **Tamaño**: define el ancho y el alto en píxeles. Por defecto son 800 × 400. Usa la misma proporción que la imagen para que no se deforme.
5. **Ajustar a la pantalla**: adapta el gemelo al espacio disponible al consultarlo.
6. **Es borrador**: viene marcado. Déjalo así hasta terminar el diseño.
:::

Puedes cambiar estos datos después desde **Configuración**.

## Diseñar un gemelo

Abre el gemelo con **Diseñar**. La barra superior tiene estos controles:

1. **Recargar**: vuelve a cargar el editor.
2. **Configuración** (engranaje): cambia los datos del gemelo.
3. **Nueva superposición**: añade un elemento.
4. **Variables**: crea y modifica variables, y copia su referencia para usarla en un texto.
5. **Superposiciones**: lista los elementos del gemelo para encontrarlos y modificarlos.
6. **Ver**: abre en otra pestaña el gemelo tal como lo verán los demás.
7. **Publicar**: sólo aparece en borradores. Hace disponible el gemelo según los accesos asignados.

Al pasar el cursor por una superposición aparece su barra:

1. **Mover** (flechas): arrastra para cambiarla de lugar.
2. **Configuración** (engranaje): abre sus ajustes.
3. **Detalle al pulsar** (gráfico): asigna un widget que se abre al pulsarla. Consulta [Abrir un detalle al pulsar](#abrir-un-detalle-al-pulsar).
4. **Menú**: **Duplicar** o **Eliminar**.

Tira de los bordes para cambiar el tamaño (ancho mínimo de 50 px) y usa el control de giro para rotarla.

:::info
El editor no consulta datos. Las variables aparecen como etiquetas y los valores como `n/d`. Revisa el resultado con **Ver**.
:::

## Superposiciones

Todas las superposiciones comparten estos ajustes:

- **Identificador**: el nombre con el que la reconoces en las listas y en otras superposiciones, por ejemplo en el botón que la muestra.
- **Tipo de superposición**: define qué es y qué ajustes propios tiene.
- **Visibilidad predeterminada**: *se muestra por defecto* o *está oculto por defecto*. Una superposición oculta puede mostrarse con una **Acción Clicable**.
- **Contenedor**: la coloca dentro de otra superposición. Se mueve y se muestra u oculta junto con ella.

### Elegir el tipo

| Tipo | Para qué sirve |
| --- | --- |
| Capa de Fondo | Añade otra imagen de fondo, por ejemplo una segunda planta. |
| Contenedor | Agrupa elementos para moverlos, mostrarlos u ocultarlos juntos. Admite color o imagen de fondo, borde, sombra y desplazamiento interno. |
| Texto Enriquecido | Muestra nombres, valores de variables y explicaciones breves. |
| Puntero | Marca un equipo o punto de medición. |
| Acción Clicable | Botón, enlace o forma que muestra u oculta otras superposiciones. |
| Valores de Métricas | Ícono pequeño que muestra el último valor de varias métricas al pasar el cursor. |
| Control de Termostato | Consulta y opera un termostato. Consulta [Controles de climatización](./controles-de-climatizacion.md). |
| Control de Grupo de Termostatos | Opera a la vez los termostatos del gemelo y activa ClickieSmart. Consulta [Controles de climatización](./controles-de-climatizacion.md). |
| Control de Gateway y Control de PLC | Controles técnicos que se configuran con identificadores del gateway o del PLC. Pide ayuda al equipo de Clickie para configurarlos. |

### Texto Enriquecido

- **Contenido de la superposición**: el texto que se muestra. Para incluir un dato, pega la referencia de una variable, por ejemplo `{{temperatura_ambiente}}`.
- **Contenido al pasar el cursor**: un texto distinto que aparece en una ventana emergente al pasar el cursor.
- **Límites del contenido**: *Recortar a la capa* oculta lo que sobresale del recuadro. *Permitir que sobresalga* lo deja visible, útil para etiquetas largas.
- **Estilo**: fondo, borde, sombra y márgenes del recuadro.
- **Objetivo de Botón Puntero**: superposiciones a las que se traza una línea al pasar el cursor por el texto.

Para cambiar el color del texto según el valor, consulta [Variables dinámicas](./variables-dinamicas-en-superposiciones.md).

### Puntero

Elige **Tamaño** y **Color**. En **Objetivo del Puntero**, selecciona las superposiciones con las que se une: al pasar el cursor por el puntero se dibuja una línea hasta ellas. Úsalo para relacionar un punto del plano con el texto que lo describe.

### Acción Clicable

- **Texto** e **Ícono**: lo que muestra.
- **Tipo de botón**: enlace, botón o forma. **Tamaño** y **Estilo** cambian su aspecto.
- **Acción del botón**: *alternar visibilidad*, *mostrar* u *ocultar* superposiciones.
- **Objetivo del Botón de Superposición**: las superposiciones a las que se aplica la acción.

Un uso habitual es un contenedor oculto por defecto con información ampliada y un botón **Ver detalle** que alterna su visibilidad.

### Valores de Métricas

Muestra un ícono cuadrado. Al pasar el cursor, una ventana lista el título y, para cada métrica, su nombre, último valor y unidad.

- **Título**, **Ícono** y **Métricas**: obligatorios. El formulario limita cuántas métricas puedes elegir.
- **Color del ícono** y **Color de fondo**: opcionales.

Al consultarlo:

- Se muestra el último valor registrado de cada métrica. La resolución y la agregación del selector no se aplican.
- Una métrica sin datos muestra `n/d`.
- El nombre de una métrica abre su ficha en otra pestaña si tienes permiso para ver métricas. Las fórmulas y las etiquetas no tienen ficha.
- **Copiar** copia el título y una línea `nombre: valor unidad` por métrica.
- El ícono sólo abre un detalle si le asignas uno.

### Abrir un detalle al pulsar

Cualquier superposición, salvo una Capa de Fondo, puede abrir un widget al pulsarla, por ejemplo la gráfica de temperatura de las últimas 24 horas.

:::steps
1. **Detalle al pulsar**: en el editor, pulsa el botón de gráfico de la superposición.
2. **Widget**: elige el tipo y configúralo como en un [panel](../analisis/widgets.md).
3. **Guardar**: vuelve al editor.
:::

Al consultar el gemelo, pulsa la superposición para abrir el detalle. Para quitarlo, elige **Sin acción** y guarda. La superposición conserva su texto, posición y variables.

## Variables

Una variable trae un dato para mostrarlo en los textos del gemelo. Créala desde **Variables**:

1. **Nombre**: la referencia que usarás en el texto. Usa un nombre corto y sin espacios, por ejemplo `temperatura_ambiente`.
2. **Descripción**: indica qué mide.
3. **Origen de los datos**: una **métrica**, una **fórmula** o una **etiqueta**. Con una etiqueta, **Combinar tags con** elige si se promedian o se suman las métricas que la comparten.
4. **Tipo de extracción**:
   - **Último Valor**: la medición más reciente.
   - **Valor desde intervalo**: un valor calculado sobre un período, por ejemplo el consumo del día. Completa **Intervalo**, **Agregado por** (último, primero, máximo, mínimo, promedio o suma) y **Desplazamiento del intervalo**: *Actual hasta ahora* incluye el período en curso y *Último Cerrado* el último completo.
   - **Valor desde Patrón de Tiempo**: igual que el anterior, pero sólo con los datos que caen dentro de un patrón de tiempo, por ejemplo días laborables de 8:00 a 18:00.
5. **Resolución de cálculo**: la granularidad de los datos que se usan. Aplica a fórmulas y etiquetas.
6. **Formato numérico** y **Presentación de valores**: decimales y posición de la unidad. Si la variable ya muestra la unidad, no vuelvas a escribirla en el texto.

En la lista de variables, el botón de copiar pone la referencia `{{nombre}}` en el portapapeles para pegarla en un texto.

Mientras el gemelo está abierto, los valores se actualizan solos. Las variables de último valor se actualizan cada minuto aproximadamente y las de intervalo al empezar el siguiente período. Si no hay datos, el valor se muestra como `n/a` y se vuelve a intentar al minuto.

## Publicar

Un borrador queda fuera del acceso general hasta publicarse. Cuando esté listo, pulsa **Publicar** en el editor. Las opciones para crear, modificar o eliminar gemelos dependen de tus permisos.

## Ejemplo: Sala de equipos

En la **Planta de demostración**, la **Sala de equipos** del **Edificio principal** tiene un sensor de temperatura y un medidor de energía. Los nombres son ilustrativos; usa los de tu instalación.

:::steps
1. **Crear**: crea **Sala de equipos** con su plano como imagen y un tamaño con la misma proporción.
2. **Variable**: en **Variables**, añade `temperatura_ambiente` con la métrica **Temperatura ambiente**, **Último Valor**, un decimal y unidad a la derecha.
3. **Texto**: añade un **Texto Enriquecido** junto al sensor con `Temperatura: {{temperatura_ambiente}}`.
4. **Puntero**: añade un **Puntero** sobre el sensor y elige el texto como objetivo.
5. **Valores de métricas**: añade **Valores de Métricas** sobre el tablero eléctrico con la potencia y la energía del medidor.
6. **Detalle**: en el texto de temperatura, usa **Detalle al pulsar** para abrir la gráfica de las últimas 24 horas.
7. **Revisar**: abre **Ver** y comprueba cada valor en su lugar.
8. **Publicar**: publícalo cuando esté listo para compartirlo.
:::

## Si algo no se ve como esperabas

| Situación | Qué revisar |
| --- | --- |
| Un texto muestra la referencia de la variable en lugar del valor. | El nombre en el texto debe coincidir exactamente con el de la variable. Revisa el resultado con **Ver**, no en el editor. |
| Un valor aparece como `n/a` o `n/d`. | La métrica no tiene datos en el período elegido. Revísala en el [visor de datos](../analisis/visor-datos.md). |
| La imagen se ve deformada. | Ajusta el ancho y el alto del gemelo a la proporción de la imagen. |
| Un elemento no aparece al consultar. | Revisa su **Visibilidad predeterminada** y si está dentro de un contenedor oculto. |
| Otra persona no ve el gemelo. | Comprueba que esté publicado y que esa persona tenga acceso a gemelos digitales. |
