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

<img width="1275" alt="default" src="https://user-images.githubusercontent.com/7605814/99121913-4a4bc300-25cb-11eb-8d32-97bf310dcab4.png">

<img width="1279" alt="default 2" src="https://user-images.githubusercontent.com/7605814/99122031-8717ba00-25cb-11eb-830c-0462c8c4ed41.png">


* _Single column_: Con este layout sólo hay una columna de contenido. La columna comienza con el título en la parte superior, seguido de las estadísticas, texto y visualización. Si hay más de una visualización se verá una sección al lado de la otra.

<img width="1404" alt="single column" src="https://user-images.githubusercontent.com/7605814/99122215-eb3a7e00-25cb-11eb-88d9-a2ddb90fc11e.png">

* _Layout multi column_: Este diseño permite equilibrar el contenido en columnas. Generalmente se utiliza en la sección de About o Acerca de, tomando los párrafos y dividiéndolos en columnas. 

<img width="1405" alt="multiculumn" src="https://user-images.githubusercontent.com/7605814/99122330-20df6700-25cc-11eb-991d-853ec24ca9cd.png">
