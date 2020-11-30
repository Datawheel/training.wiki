Tesseract UI es una tecnología creada por Datawheel que permite acceder a las distintas bases de datos existentes en un proyecto. Su interfaz facilita el acceso y el filtrado de información en base a elementos como drilldowns y cortes. 

**Elementos de Tesseract UI**
1. [[Cubos|Cubos]]
2. [[Query|Query]]
3. [[Drilldowns|Drilldowns]]
4. [[Medidas|Medidas]]
5. [[Cortes|Cortes]]
6. [[Calculadora|Calculadora]]
7. [[Opciones de Tesseract UI|Opciones de Tesseract UI]]


# Tesseract UI

**Tesseract UI** es una tecnología creada por Datawheel que permite acceder a las distintas bases de datos existentes en un proyecto. Su interfaz facilita el acceso y el filtrado de información en base a elementos como drilldowns y cortes.

![tesseract_ciren](https://user-images.githubusercontent.com/7605814/99816856-2da71200-2b1a-11eb-90c5-9c8bf5282c65.gif)

## Elementos de Tesseract UI

Tesseract UI tiene 7 elementos:

**1. Cubes**

El cubo es la fuente principal de datos disponibles para trabajar en el CMS. Tesseract UI permite trabajar de forma dinámica al permitir escoger las variables con las que el usuario desea trabajar (drilldowns). Los drilldowns pueden presentar observaciones con distintas medidas. Además, esta herramienta permite realizar distintos filtros con el objetivo de obtener datos más específicos. 

![cubes](https://user-images.githubusercontent.com/7605814/99817505-03098900-2b1b-11eb-894a-4907c79c95e1.gif)

**2. Query**

Una query es la manera en la que Tesseract UI entrega la información pedida por el usuario, y permite descargar datos en formato CSV, JSON Tidy y JSON Arrays.  Tesseract UI entrega información acerca de los parámetros utilizados en la query (olap-client y query state). Asimismo, contiene dos URL adicionales que específicamente se utilizan como la conexión entre los datos y el trabajo de visualización y creación de contenido en el CMS: 
* Tesseract Aggregate API URL
* Tesseract LogicLayer API URL

![quary](https://user-images.githubusercontent.com/7605814/99818929-d2c2ea00-2b1c-11eb-85f3-acb96129b825.gif)

Tesseract UI incluye opciones que facilitan el manejo de las queries. Estos se pueden colocar al final de una Tesseract LogicLayer API URL. Por ejemplo, a la hora de buscar cuales son los principales productos producidos por una región, es más eficiente llamar a los datos que resultan pertinentes, debido a que una región puede producir muchas variadades, lo que se traduce en una query muy pesada que hace lento al perfil. Algunas de las opciones disponibles son:

* Limit:  `&limit=<value>`, limita la query solo a un número establecido de resultados. Ejemplo: `&limit=5`
* Sort: `&sort = <measure>.<asc/desc>`, ordena los resultados en base a una medida establecida. Ejemplo: `&sort=Production.desc`
* Exclude: `&exclude=<drilldown><value>`, excluye resultados que cumplan con esta característica. Ejemplo: `&exclude=Unit:nx` 
* Time: `&time=year.latest` entrega datos disponibles respecto del año más reciente de datos.
* Debug: `&debug=true`, en caso de que la query no funcione, entrega un registro acerca de por qué no funcionó. 

**3. Dilldrowns**

Los drilldown son las variables que se pueden agregar en la visualización de los datos, además presentan opciones agrupadas las cuales se pueden ir desglosando según el objetivo deseado. Por ejemplo en Geography se puede escoger entre Region, Communa, dependiendo del tipo del cubo utilizado. Es importante destacar que solo se puede escoger solo un nivel por variable. Adicionalmente si se desea conocer todos los niveles de una variable existe la opción Include parent level.

![drilldown_cms](https://user-images.githubusercontent.com/7605814/99821030-81682a00-2b1f-11eb-8bdf-821414f247bf.gif)

**4. Measures**

Cada cubo tiene información que contiene distintos tipos de medidas. La herramienta Measures muestra las distintas medidas que posee las diferentes variables. Es importante seleccionar al menos una para que la herramienta entregue información. Además, es posible ordenar la información por orden Ascendente o Descendente, y el formato para el valor entregado.

![sort_ciren](https://user-images.githubusercontent.com/7605814/99821411-00f5f900-2b20-11eb-8777-cf38f91fc0d9.gif)

**5. Cuts**

Esta herramienta permite filtrar de acuerdo con un tipo de observación deseada relacionada a una variable. A modo ejemplo se podría seleccionar la fecha, luego elegir específicamente el año y así se desplegarán toda la información con respecto al año elegido.

**6. Calculate**

Tesseract UI tiene 3 opciones de cálculo, las cuales se presentan a continuación: 

* Growth: Para realizar cálculos de crecimiento, para utilizar esta herramienta se debe escoger la medida que se quiere analizar y un parámetro de tiempo bajo el cual se quiere comparar, es importante destacar que para realizar este cálculo se debe tener como drilldown la variable tiempo.   

* RCA: No funcional. 
* Top K: No funcional. 

**7. Options**

* Debug MDX: Permite acceder a la función debug, que muestra los errores en caso de que una query no funcione.
* Apply DISTINCT: Filtra IDs duplicados en las queries. 
* Only return non-empty data: Omite los resultados a los que le falten datos.
* Include parent levels: Añade columnas padres respecto de los drilldowns en caso de que existiesen, por ejemplo, para una query que incluya el parámetro Month. 
* Optimize sparse results: Cuando se utiliza esta opción se eliminan las filas donde la measure es cero, por ejemplo, en el caso de traer información de forma mensual y en Marzo no existe data, esta fila no se informa. 

**8. Modos de Tesseract UI**

<img width="596" alt="Screen Shot 2020-11-23 at 9 19 45 AM" src="https://user-images.githubusercontent.com/7605814/99972884-1318a700-2d6d-11eb-872d-8491e32960dd.png">

1. Modo Diurno/Nocturno: Cambia los colores de la interfaz a una paleta de colores claras
u oscuras.
2. Queries destacadas: Repositorio de Queris guardadas previamente.
3. Parámetros de debug: Permite descargar datos en formato CSV, JSON Tidy y JSON
Arrays. Además, entrega información acerca de los parámetros utilizados en la query
como muestra la imagen en la sección olap-client y query state.
4. Copiar al portapapeles: Facilita la copia de la URL, pasándola directo al
portapapeles.
