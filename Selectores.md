[generadores](https://github.com/Datawheel/training-/wiki/Generadores), [materializadores](https://github.com/Datawheel/training-/wiki/Materializadores), y [formateadores](https://github.com/Datawheel/training-/wiki/formateadores)

Una de las herramientas más útiles para crear contenido son los selectores. Dependiendo de sus opciones, pueden ser botones simples de 2 ó 3 opciones, o pueden ser selectores de múltiples opciones. 

Los selectores permiten compactar múltiples visualizaciones en una sección que entrega más información, y permite al usuario jugar con las opciones disponibles, en lugar de descender por el perfil viendo construcciones similares de la misma data en distinto formato. 

<img width="500" alt="selector" src="https://user-images.githubusercontent.com/7605814/99107207-7b1ffe00-25b3-11eb-8045-a638960f1ccd.png">

***

Dependiendo del soporte multilenguaje, o de lo que se trate de lograr en una visualización, las opciones de los selectores tienen dos partes:

**Label**: Nombre de la opción. Es el valor interno que tendrá la opción al interior del selector en el CMS que no verá el usuario, que se utiliza en la visualización para realizar los cambios que se desean en la misma.    

**Option**:  Nombre de la opción. Es el valor externo que tendrá el selector para el usuario, asociado al atributo que está mostrando el selector. De esta forma, el usuario entiende por el nombre de la opción lo que obtendrá de la visualización, sin ver el trabajo interno y una variable con un nombre inentendible.

Dependiendo del soporte multilenguaje, puede ser necesario considerar más de un “option” a la hora de asignar valores para una alternativa en un selector.

Como se mencionó anteriormente, los selectores son cargados en los perfiles, después de los generadores y materializadores. Esto, debido a que dependen de los primeros para ser construidos acordes al perfil en el que se encuentran. Los selectores pueden ser agrupados en 2 grupos, botones de 2 o 3 opciones, o selectores de más de 3 opciones.

***

### ¿Cómo crear un selector simple? (2 ó 3 opciones)

Un selector de 2 ó 3 opciones, dada la estética del CMS, permite tomar un comportamiento de botón en un perfil, dado que son pocas opciones y el objetivo es que el usuario pueda interactuar libremente con los perfiles. Para crear un selector simple, primero se deben crear las variables que se usarán en el selector. Las variables pueden ser números enteros (por ejemplo, ids), fechas (por ejemplo, años), textos, (por ejemplo nombres y escalas). 

![selector_simple](https://user-images.githubusercontent.com/7605814/99107622-229d3080-25b4-11eb-8ce1-07639b90706a.gif)

***

### ¿Cómo crear un selector dinámico?

A diferencia del selector de 2 ó 3 opciones, la estética del CMS muestra a los selectores con más de 3 opciones como un comportamiento dropdown de las opciones disponibles, las cuales se ocultan hasta que el usuario haga clic con el selector. Las variables que componen este tipo de selector son las mismas que las de 2 ó 3 opciones, pero dado su largo, pueden ser construidas de manera dinámica de ser necesario.

<img width="968" alt="selector_dinamic" src="https://user-images.githubusercontent.com/7605814/99107970-a35c2c80-25b4-11eb-87ae-c808bed777fb.png">

Para crear un selector dinámico se deben seguir los siguientes pasos:

1. Se debe crear una variable [ ] que encapsule las alternativas (options) que se usarán en el selector posterior.
2. Cada alternativa debe llevar 2 elementos definidos: option y label. Allowed, como se muestra más adelante, hace alusión a la visibilidad de las opciones del selector, y de no ser definido, se presume como siempre visible (always).
3. El return del selector o materializador debe retornar la variable que encapsula las alternativas con { }, para poder entregarlo al selector en su opción avanzada de desarrollo.

### Notas importantes 

* **Selector Name**: Nombre interno que tendrá el selector para que las visualizaciones llamen a la variable que está seleccionada en el selector.
* **Input Label**: Nombre “secundario” del selector. Es el nombre externo que tendrá el selector para el usuario (“fecha”, “año”, “escala”, etc.)
* **Options**: Opciones disponibles. Existen 2 formas de cargar las opciones: (a) por medio de la opción “Add options”; (b) por medio de entregar un Objeto al selector en la opción avanzada del CMS con el botón de Dynamic Variable.
* **Visible**: Condicional de visibilidad para perfiles con multinivel o con jerarquías (i.e. Geografía: País, Región, Ciudad), donde ciertos elementos del selector no son adecuados, por lo que se puede condicionar su aparición de acuerdo a variables de jerarquía (`isNation: true` ó `isState:false`).

| [¿Qué es el CMS?](https://https://github.com/Datawheel/training-/wiki/Manual-CMS) | [Estructura](https://github.com/Datawheel/training-/wiki/Estructura) | [Elementos](https://github.com/Datawheel/training-/wiki/Elementos) | [Secciones](https://https://github.com/Datawheel/training-/wiki/Secciones) |

