Las secciones permiten trabajar el contenido que es visible en los sitios. En cada sección se puede agregar título (Metadata) y subtítulo, estadísticas, párrafos y visualizaciones. Además, se puede elegir entre diferentes configuraciones en el sitio para mostrar la información. 

<img width="550" alt="Secciones" src="https://user-images.githubusercontent.com/7605814/99121035-e5439d80-25c9-11eb-9c97-7c9d9ed9a34c.png">

***

### Metadata
En Sección Metadata, hay 5 elementos que destacar:

1. **Title**: Aquí se define el nombre de la sección. Una buena práctica es usar títulos cortos y explicativos de lo que mostrará la visualización, y escribir la primera letra de la primera palabra en mayúscula y todo el resto en minúscula, excepto cuando se trate de siglas. Por ejemplo, “Fuerza laboral y salarios según municipio”.
2. **Slug**: Es una identificación de referencia para la sección que es visible en la URL del sitio. Una buena práctica es no usar conectores, y separar las palabras con un guión medio. Además, cada sección debe tener un slug único. 
3. **Visible**: Permite configurar una variable para que sea visible sólo cuando se cumple una condición. La visibilidad de facto es Always (la sección siempre es visible). Cuando se espera que una sección sea visible solamente si se cumple una condición determinada, es conveniente crear una variable en un materializador que se denomine false cuando se cumple la condición para la cual la sección no debe ser visible. Una buena práctica es crear una variable hidden: false en un materializador para ocultar una sección rápidamente en caso de detectar problemas y la sección no deba ser visible para el público. 
4. **Icon**: Da la opción de agregar un ícono en el título. Generalmente no se utiliza. 
5. **Layout**: Esta opción permite cambiar el diseño y disposición de la sección.     

![layout](https://user-images.githubusercontent.com/7605814/99121663-d1e50200-25ca-11eb-8bb7-6a5ec45de99d.gif)   

Existen diferentes opciones de layout, las más utilizadas son:
* _Default_: Es el layout más utilizado. La visualización ocupa la mayor parte de la pantalla, y el espacio lateral izquierdo es reservado para el título, selectores, estadísticas y párrafos.

<img width="500" alt="default" src="https://user-images.githubusercontent.com/7605814/99121913-4a4bc300-25cb-11eb-8d32-97bf310dcab4.png">    

* _Single column_: Con este layout sólo hay una columna de contenido. La columna comienza con el título en la parte superior, seguido de las estadísticas, texto y visualización. Si hay más de una visualización se verá una sección al lado de la otra.

<img width="500" alt="single column" src="https://user-images.githubusercontent.com/7605814/99122215-eb3a7e00-25cb-11eb-88d9-a2ddb90fc11e.png">

* _Layout multi column_: Este diseño permite equilibrar el contenido en columnas. Generalmente se utiliza en la sección de About o Acerca de, tomando los párrafos y dividiéndolos en columnas. 

<img width="500" alt="multiculumn" src="https://user-images.githubusercontent.com/7605814/99122330-20df6700-25cc-11eb-991d-853ec24ca9cd.png">

***

### Subtitle

_Subtitle_ permite agregar un subtítulo a la sección. Para ello, solo es necesario hacer click en Add first subtitle + y escribir el subtítulo. Además, tiene la opción Visible que puede ser configurada de acuerdo con determinadas condiciones de visibilidad. Generalmente no se utilizan subtítulos en las secciones, salvo determinados casos en que se justifica agregarlo. 

<img width="500" alt="subtitle " src="https://user-images.githubusercontent.com/7605814/99128839-eed50180-25d9-11eb-8b20-cbec1982503c.png">

***

### Selector activation

Esta opción permite agregar selectores a la visualización que han sido creados con anterioridad en un selector o materializador (ver la sección sobre crear un selector). En el lado izquierdo (Inactive selectors) aparecerá el listado de selectores disponibles, basta con hacer clic en + para que el selector sea agregado. En el lado derecho (Active selectors) se mostrará el listado de selectores activos. Generalmente una visualización tiene de 1 a 3 selectores, dependiendo de la complejidad de esta misma.

<img width="550" alt="selector activation" src="https://user-images.githubusercontent.com/7605814/99129001-568b4c80-25da-11eb-929a-4fb84e724016.png">

Una vez activado el(los) selector(es), es necesario llamar a la variable asociada al selector

<img width="650" alt="selector_var" src="https://user-images.githubusercontent.com/7605814/99129223-f3e68080-25da-11eb-9191-1184f919f530.png">

En este caso, el selector interactúa con la visualización de manera que elige entre las medidas de `Población ocupada` y `Salario`. Al comparar estas alternativas en `yMeasure`, se cambia la variable que se está graficando en el eje Y.

Importante: Una buena práctica es usar un `console.log()` de la variable que guarda el contenido del selector, esto para verificar que se le está pasando desde la llamada del mismo.

***

### Stats

Esta opción permite agregar estadísticas a la sección. Se trata básicamente de un número que se quiere enfatizar con una etiqueta y un subtítulo. Basta con presionar add stat + para abrir la pestaña que permite configurar la sección de estadísticas.

<img width="972" alt="stats" src="https://user-images.githubusercontent.com/7605814/99129593-0319fe00-25dc-11eb-82a5-bbb839e28ff3.png">

Los 4 elementos principales de la sección de estadísticas son:    

**Stat label**: Es una descripción del número que compone a la estadística. Es importante considerar que varias estadísticas con la misma descripción se agruparán en columnas y su etiqueta solo se mostrará una vez.    

**Stat value**: Es el valor sobre el cual se quiere hacer énfasis. Este valor debe ser calculado con anterioridad en un generador o materializador y se accede a él mediante doble llave `{{valor}}`. Adicionalmente se le puede aplicar formatos, por ejemplo agregar el símbolo de porcentaje (30%), abreviar el número (16,5k), agregar separador de miles (1,990,980), incluir el signo de moneda ($1.5M), entre otros. El formato debe ser definido con anterioridad (ver sección crear un formateador). Es una buena práctica que el valor que se asigne a stat value sea un número y no una palabra para resguardar el diseño del sitio.    

**Stat subtitle**: Es un espacio para añadir cualquier aclaración a la estadística. Generalmente se utiliza para indicar el período, fecha, o denominación correspondiente a la estadística.    

**Visible**: La opción de visibilidad permite ocultar o hacer visible la estadística. Se recomienda que al configurar en la visibilidad la misma variable que se llamó en Stat value, la estadística será visible solo si tiene un valor y se evitará mostrar N/A en caso de que la variable no tenga un valor por falta de datos.    

***

### Paragraphs

Los párrafos son explicaciones de la sección en los que enfatizan algunos valores rápidamente visibles en el gráfico. Es importante que la redacción sea precisa, evitar el uso innecesario de conectores, y no crear estadísticas difíciles de obtener con una simple inspección del gráfico. Para agregar un párrafo tienes que presionar add paragraph +

<img width="650" alt="parrafo" src="https://user-images.githubusercontent.com/7605814/99129781-85a2bd80-25dc-11eb-8777-38b2e5d8e2b7.png">

**Importante**: es necesario revisar que los valores que se presentan en el texto correspondan con la visualización. Además, cuando la visualización tenga varios selectores, el texto debe coincidir con la opción marcada por defecto en los selectores. Es una buena práctica tener 2 párrafos por cada sección para mantener las proporciones con la(s) visualización(es).    

Para incluir un párrafo se escribe el texto en el espacio disponible bajo Paragraph. Para redactar un párrafo se pueden llamar variables creadas con anterioridad en un generador o materializador haciendo uso de doble llave `{{valor}}` y aplicar formatters de la misma manera que se explicó para las Stats. 

![parrafo_dinamico](https://user-images.githubusercontent.com/7605814/99129956-ff3aab80-25dc-11eb-834b-f21bf3cac5af.gif)

La sección de párrafo cuenta con la opción Rich Formatting en la esquina superior derecha. Al activarlo se puede dar formato al texto: aplicar negritas, cursivas, agregar links, listas, entre otros.

![parrafo_dinamico_rich](https://user-images.githubusercontent.com/7605814/99130076-59d40780-25dd-11eb-8cab-5a27de165233.gif)

En caso de querer incorporar código html al párrafo, el texto junto al código html debe ser escrito en un materializador y posteriormente llamarlo como variable en Paragraphs.

***

### Visualization  

En esta sección se escribe el código para crear visualizaciones (gráficas, tablas, imágenes) a partir de un conjunto de datos. Para comenzar a crear una visualización basta con presionar Add visualization + para abrir la pestaña que permite hacer las configuraciones para crear la visualización.

<img width="981" alt="visualizador" src="https://user-images.githubusercontent.com/7605814/99130352-17f79100-25de-11eb-9acb-1c0e79d04303.png">

CMS permite crear algunas gráficas sencillas en pocos pasos en la pestaña de configuración. Lo primero es definir el conjunto de datos en Data Endpoint. Al estar trabajando con datos de Tesseract UI, un ejemplo de data endpoint es:

`api.datamexico.org/tesseract/data?<hierarchy>=<id>Quarter=20201&cube=inegi_enoe&drilldowns=Sex,Age+Range&measures=Workforce&parents=false&sparse=false`

Luego, en Visualization se escoge de las opciones disponibles la gráfica que se quiere implementar y se agrega el título en Title. Finalmente se configura la opción de visibilidad como se mencionó en secciones anteriores.  

Las opciones incluidas son limitadas y no suficientemente flexibles para mostrar la información de la mejor manera. Para crear visualizaciones dinámicas, con diversos conjuntos de datos, interactivas con los selectores, y configuraciones personalizadas, es necesario habilitar la opción UI mode y escribir código Javascript. Las visualizaciones del CMS utilizan [d3plus](https://d3plus.org).

| [¿Qué es el CMS?](https://github.com/Datawheel/training-/wiki/Manual-CMS) | [Estructura](https://github.com/Datawheel/training-/wiki/Estructura) | [Elementos](https://github.com/Datawheel/training-/wiki/Elementos) | Secciones | [Caso práctico](https://github.com/Datawheel/training-/wiki/Caso-práctico:-¿Cómo-crear-una-sección-en-la-página-web%3F) |

