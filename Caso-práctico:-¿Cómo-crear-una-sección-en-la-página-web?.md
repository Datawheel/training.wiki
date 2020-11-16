Para desarrollar este ejemplo utilizamos información sobre el Producto Interno Bruto de México (ver [DataMexico](https://datamexico.org)) con el objetivo de crear una sección sobre el PIB anual y trimestral del país.

Para  identificar dónde se encuentra la información del PIB de México es **importante** leer el glosario de cubos de este proyecto ([Glosario de Cubos DataMexico](https://docs.google.com/document/d/1rPe3QV6irYRHWSHHwsItS3YRLnagsYGpTcsO-VhJENI/edit)).  

## 1. Obtención de datos con Tesseract UI (cubo de datos)

**1. Elección de datos** 

Este cubo contiene dos drilldowns (variables): `date` que indica el tiempo en que se requiere ver los datos (`anual` y `trimestral`) y `sector` que es un nivel industrial perteneciente a los perfiles de industrias (`Sector`-`Subsector`-`Rama industrial`). Finalmente, la medida de datos en el cubo contiene es el `PIB`. 

![drilldowns_tesseract](https://user-images.githubusercontent.com/7605814/99280965-f8d84980-27ff-11eb-912e-0de82f5a9d89.gif)

Para visualizar cómo varía el PIB anual por sector industrial, utilizar la variable (**drilldown**) `date` (`year`) y hacer un corte por `Sector` (esto, para sólo incorporar la información por sector), y en un periódo de tiempo. Por ejemplo, el PIB del sector `Agricultura` entre los años 1993-2004.

![pasted image 0](https://user-images.githubusercontent.com/7605814/99282489-bf084280-2801-11eb-82fc-d81fe454ef60.png)

`https://dev-api.datamexico.org/tesseract/data.jsonrecords?Sector=11&Year=1993%2C1994%2C1995%2C1996%2C1997%2C1998%2C1999%2C2000%2C2001%2C2002%2C2003%2C2004&cube=inegi_gdp&drilldowns=Year&measures=GDP&parents=false&sparse=false`

## 2. Crear contenido en la página web utilizando el Content Management System 

Una vez que están seleccionados los datos, ingresar al CMS para crear una sección nueva. Para ello, podemos elegir el perfil en este ejemplo ocupamos un perfil `Unnamed profile`. 

Importante. En el CMS para DataMexico cuenta con el perfil industria, por ello no se utiliza en este ejemplo. 

Luego, creamos una sección en el perfil. A cada sección se le puede agregar Título y distintas características. En este caso, a la sección le damos el nombre de **Producción** y a la visualización **Producto interno bruto**. Una vez creadas las nuevas secciones **Producción** y **Producto interno bruto**, como el “Producto interno bruto” será una visualización de la sección “Producción”, en las opciones de layout, se elige la opción **Grouping** en Producción. Así se incorpora **Producto interno bruto** a la sección **Producción**. 

![pasted image 22](https://user-images.githubusercontent.com/7605814/99284342-23c49c80-2804-11eb-9a62-d1f2c2d5bbf5.png)

Después de haber creado la sección, hay diversas opciones de cómo seguir agregando contenido, en este ejemplo se procederá a crear contenido en orden por sección (Selector, estadísticas, párrafos y visualización).

### Sección Selector

Para comenzar vamos a crear un selector estático. Opciones dinámicas se explican después. Para crear un selector estático vamos a utilizar un materializador. Para ello, se presiona agregar un materializador y luego se le da contenido a la consola. Para este cas, las opciones serán `Anual` y  `Trimestral` ya que, las opciones en **Tesseract UI** para ver el PIB en el tiempo son anuales o trimestrales. Aquí se muestra el **código** en _JavaScript_ que se utiliza para crear las opciones. Una vez generado se guarda y cierra la consola.

![pasted image 33](https://user-images.githubusercontent.com/7605814/99285420-79e60f80-2805-11eb-9329-18b41d60c782.png)

Después de estar creadas las opciones se procede a crear el selector, con las opciones correspondientes. No olvidar agregar una opción por default.

![pasted image 4](https://user-images.githubusercontent.com/7605814/99285523-a1d57300-2805-11eb-97e0-441987b21dfb.png)

Finalmente en la sección de selectores, se agrega el selector creado y queda disponible en la página web.

![pasted image 5](https://user-images.githubusercontent.com/7605814/99285617-c6c9e600-2805-11eb-8282-4ccd5df93b41.png)

### Stats

En esta sección se crean estadísticas. En este ejemplo se utilizará una estadística con el dato más actualizado del producto interno bruto anual. Para esto se requiere crear un generador que retorne esa variable. El primer paso para crear el generador es buscar la API que traiga el dato más actual del PIB, para obtener esa API se entra a la tecnología Tesseract UI y se modifican las opciones para poder extraer este dato, en este ejemplo se sigue utilizando el cubo `inegi_gdp` mencionado anteriormente y se agregan las opciones drilldown: `Year` y Cut: `Sector`. Una vez cargado el cubo con estas opciones se procede a copiar la URL que trae los datos  en la sección de Debug parameters, específicamente en Tesseract LogicLayer API URL.

![pasted image 6](https://user-images.githubusercontent.com/7605814/99285875-1dcfbb00-2806-11eb-838b-db018fe91810.png)

`https://dev-api.datamexico.org/tesseract/data.jsonrecords?Sector=11&cube=inegi_gdp&drilldowns=Year&measures=GDP&parents=false&sparse=false`

Una vez obtenida la URL, se pega en la opción API y se selecciona la opción **Fetch data** para ver la información que trae la API.

![pasted image 7](https://user-images.githubusercontent.com/7605814/99285995-43f55b00-2806-11eb-8275-82e68d882d29.png)

![pasted image 8](https://user-images.githubusercontent.com/7605814/99286220-8b7be700-2806-11eb-9a61-f042ced72fdd.png)

Si se analizan los datos, se puede ver que solo trae información de un sector, y si se utiliza esta URL para crear contenido en los perfiles, solo se mostrará la estadística perteneciente al sector elegido, en este caso al sector 11 ( ver URL), para que no ocurra esto y que cada perfil muestre la información correspondiente, se ocupa el **customAttribute** `hierarchy`, el cual entrega la información correspondiente a cada nivel seleccionado y se cambia Sector=11 por `<hierarchy>=<id>`.

URL a utilizar:

`https://dev-api.datamexico.org/tesseract/data.jsonrecords?<hierarchy>=<id>&cube=inegi_gdp&drilldowns=Sector%2CYear&measures=GDP&parents=false&sparse=false`

![data2](https://user-images.githubusercontent.com/7605814/99286399-caaa3800-2806-11eb-93c7-d1a552ee559b.gif)

Al tener la información correspondiente, se hace el código en la consola utilizando  JS, cabe destacar que este código puede ser de múltiples formas dependiendo del programador. aquí el **código** utilizado para generar una variable que retorne el último valor anual del PIB, el cual se utilizara como estadística en la sección “Producto interno bruto”.

![pasted image 9](https://user-images.githubusercontent.com/7605814/99286471-ed3c5100-2806-11eb-82bf-52d75a2898f2.png)

Como se puede ver en la figura X la variable retornada es “testGDP”, esta variable es la que entrega el último valor del PIB anual(el más actualizado).  Para asegurar que la variable es retornada, se sugiere revisar el generador y ver si se retorna el valor, ejemplificado aquí. Una vez creado el generador, se procede a ocuparlo en la sección Stats, donde se tendrá que “llamar” a la variable “testGdp” .

![pasted image 12](https://user-images.githubusercontent.com/7605814/99286678-2f659280-2807-11eb-9b44-31a14d5ddf4e.png)

Finalmente, el último paso para crear la Estadística, es presionar el botón de agregar Stats y completar la descripción, en donde se llamará a la variable creada como `{{testGDP}}`  y se le aplica el fomatter _pesoMX_, el cual le da formato de pesos a la variable.

![pasted image 321](https://user-images.githubusercontent.com/7605814/99286838-75225b00-2807-11eb-9322-3467d9aafd06.png)

Finalmente la estadística se ve reflejada. 

![pasted image 234](https://user-images.githubusercontent.com/7605814/99286915-8f5c3900-2807-11eb-9774-9ed599b031b0.png)

### Paragraph 

Para crear un párrafo, solo se requiere presionar el boton “add paragraph” y escribir el contenido, en este caso agregaremos una pequeña oración y llamaremos a la variable `testGDP`.

![pasted image 0112](https://user-images.githubusercontent.com/7605814/99287038-be72aa80-2807-11eb-9f6e-8d77824c9332.png)

Finalmente se visualiza el párrafo. 

![pasted image 03334](https://user-images.githubusercontent.com/7605814/99287168-e7933b00-2807-11eb-985a-dc5d74d3d74e.png)

### Vusualización

Para crear una visualización se presiona el botón “add visualization”, y aparecerá el editor de visualizaciones. El primer paso es agregar una API en el “Data endpoint”, para esto buscaremos la API en Tesseract UI, copiaremos la URL desde “Debug parameters”. Como el objetivo es visualizar el producto interno bruto anual por sector industrial, elegiremos el cubo inegi_gdp, drilldown: Year y Cut: sector (explicado anteriormente), donde luego se agregara el customHierarchy como se mostró anteriormente.

**Api**: `https://dev-api.datamexico.org/tesseract/data.jsonrecords?<hierarchy>=<id>&cube=inegi_gdp&drilldowns=Sector%2CYear&measures=GDP&parents=false&sparse=false`

Luego de obtener la API, se elige el tipo de visualización, en este caso será un Lineplot, que se usa para visualizar variaciones en el tiempo, además se elige la opción grouping por sector, para que así la visualización se muestre en cada sector industrial. Por último, se definen las variables X: tiempo  e Y : producto interno bruto.

![pasted image 03243](https://user-images.githubusercontent.com/7605814/99287439-3d67e300-2808-11eb-87e5-d822491a92a2.png)

Una vez rellenado las opciones del editor de la visualización, se genera la visualización.

![pasted image 01232ed](https://user-images.githubusercontent.com/7605814/99287533-5ff9fc00-2808-11eb-840a-d9f809bbca24.png)

Finalmente, la sección completa en la página web, con los elementos creados anteriormente (selector, estadística, párrafo y visualización) se muestran. Donde el producto interno bruto corresponde al Titulo, el selector tiene las opciones de mostrar la información de forma anual y trimestral, ademas se creó la estadística que refleja el PIB del año 2020, también esta el párrafo y por último la visualización que muestra cómo varía el PIB en los años 1993-2020 en el sector Z.
 
![pasted image 0wef3r](https://user-images.githubusercontent.com/7605814/99287646-84ee6f00-2808-11eb-9682-ac43c13a51b7.png)

![pasted image 3ergf3](https://user-images.githubusercontent.com/7605814/99287728-9d5e8980-2808-11eb-8b0a-8fe0bc16a242.png)

| [¿Qué es el CMS?](https://github.com/Datawheel/training-/wiki/Manual-CMS) | [Estructura](https://github.com/Datawheel/training-/wiki/Estructura) | [Elementos](https://github.com/Datawheel/training-/wiki/Elementos) | [Secciones](https://github.com/Datawheel/training-/wiki/Secciones) |