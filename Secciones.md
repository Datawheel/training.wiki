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
