[materializadores](https://github.com/Datawheel/training-/wiki/Materializadores), [selectores](https://github.com/Datawheel/training-/wiki/Selectores), y [formateadores](https://github.com/Datawheel/training-/wiki/formateadores)
 
**Generadores**

Los generadores permiten crear variables dinámicas para construir elementos dinámicos dentro del perfil (textos, visualizaciones, selectores, etc). Su construcción, comienza con la creación de un nuevo generador en la pestaña Generators disponible en el sidebar derecho dentro de un perfil en el CMS. 

<img width="280" alt="add_gen" src="https://user-images.githubusercontent.com/7605814/99094325-a863b080-25a1-11eb-849f-3163045e4634.png">   

***

El generador cuenta con 4 elementos: Name, Description, API, y Generated variables

<img width="400" alt="gen_ed" src="https://user-images.githubusercontent.com/7605814/99096957-eb735300-25a4-11eb-95a2-574d59664d1e.png">

**Name**   
identifica los elementos disponibles.   

**Descripción** (opcional)   
determina el uso del generador.    

**API**    
dirección (link) o query proveniente de una api disponible (i.e. Tesseract UI); debe corresponder a un Object Array. 

<img width="200" alt="api_str" src="https://user-images.githubusercontent.com/7605814/99095342-05139b00-25a3-11eb-92d9-8a7aff933fa5.png">

**Generated variables**  
Permite el procesamiento de los datos obtenidos desde la api. Se puede construir de forma automática o personalizada. Para una asignación automática, es posible llamar a los datos mediante el botón Fetch data. 

![fetch_data](https://user-images.githubusercontent.com/7605814/99096498-540e0000-25a4-11eb-99d2-8a4a48ba14b6.gif)

***

Para un tratamiento personalizado, es posible habilitar un editor de texto de JavaScript mediante el switch UI mode. 

![iu_mode](https://user-images.githubusercontent.com/7605814/99097686-f5e21c80-25a5-11eb-8414-82099abc2dbd.gif)

Para acceder a los datos, es necesario inicializar el editor de texto con la asignación de la respuesta correspondiente a una variable. Es importante que cada generador retorne un objeto que contenga las variables correspondientes. 

***

Un generador permite desarrollar contenido dinámico dentro del perfil. Es importante recordar que los generadores de un perfil no están disponibles para otros perfiles, porque las variables predefinidas (en la carga de cada perfil) provienen de un generador fijo (primer generador) denominado Atributos (Attributes).

![attribute_cms](https://user-images.githubusercontent.com/7605814/99103764-131ae900-25ae-11eb-8b45-ef7d0105bf42.gif)

Las variables que están en la sección de Atributos corresponden a valores precargados disponibles para la generación de contenido. Estas variables pueden ser utilizadas para la construcción de la api de cada generador, o en el preprocesamiento de dichos datos. Los generadores pueden responder de forma dinámica a las variables creadas en Atributos. Para ello, es necesario incluir dichos valores entre angle brackets (<>):

`/api/trade/data?<hierarchy>=<id>&Year=2018&cube=inegi_denue&drilldowns=Company+Size&measures=Companies`

En caso de ser requeridos en el editor de código, es necesario inicializar dichas variables con:

`const {hierarchy, id} = variables;`

### Notas importantes (Generadores) 
* Dada la estructura de carga de un generador, **NO** es posible utilizar variables retornadas en un generador en la construcción de otro generador. Esta nota aplica tanto a la generación del api link como a la generación de variables dentro del editor de código relacionado.
* Una llamada incorrecta de datos, aplicada a una autogeneración de variables, puede provocar una inestabilidad importante dentro del CMS, causando problemas en el navegador web del creador de contenido. Favor usar esta funcionalidad solo en el caso en que las variables retornadas sean un valor reducido.
* Dos variables retornadas por generadores **NO** pueden compartir un mismo nombre. Lo anterior generará un conflicto entre las variables generadas y por ende un conflicto en las secciones posteriores en donde estas son utilizadas. En caso de ocurrir una sobreasignación de variables a un mismo nombre, el CMS resaltará los elementos en conflicto y que requieren una revisión por parte del generador de contenido.
* Los generadores corresponden al primer punto de carga de todo perfil, por lo que es relevante que la llamada de datos asociada sea justa y necesaria y no realice una excesiva llamada de datos que puedan afectar el rendimiento del perfil.
* Si se utiliza el editor de código para la creación de variables en un generador, es importante estar **SEGUROS** de que el tratamiento relacionado dentro del editor de texto posea siempre un retorno válido y no genere conflictos durante el proceso. Un ejemplo recurrente, es retornar el primer elemento de los datos recibidos o data[0], elemento que no existe si el retorno de la llamada de datos es un arreglo vacío.
* Un generador **NO** debe retornar un elevado número de variables de no ser necesario. Un elevado número de variables retornadas genera problemas de rendimiento dentro del CMS y del sitio en desarrollo. En casos excepcionales, retornos demasiado largos, pueden provocar una pérdida en la obtención del resto de los generadores, lo cual puede afectar el proyecto en desarrollo en su totalidad.
* De ser posible, es importante analizar los datos obtenidos de cada generador, de modo de evitar realizar múltiples llamadas a un mismo api link.

| [¿Qué es el CMS?](https://https://github.com/Datawheel/training-/wiki/Manual-CMS) | [Estructura](https://github.com/Datawheel/training-/wiki/Estructura) | [Elementos](https://github.com/Datawheel/training-/wiki/Elementos) | [Secciones](https://https://github.com/Datawheel/training-/wiki/Secciones) |

