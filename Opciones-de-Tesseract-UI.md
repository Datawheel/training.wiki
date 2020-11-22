**OPCIONES**

**a) Debug MDX:** Permite acceder a la función debug, que muestra los errores en caso de que una query no funcione.

**b) Apply DISTINCT:** Filtra IDs duplicados en las queries. 

**c) Only return non-empty data:** Omite los resultados a los que le falten datos.

**d) Include parent levels:** Añade columnas padres respecto de los drilldowns en caso de que existiesen, por ejemplo, para una query que incluya el parámetro Month:
IMAGEN
Agregando sus parents (year y quarter), la visualización es así:
IMAGEN

**e) Optimize sparse results:** Cuando se utiliza esta opción se eliminan las filas donde la measure es cero, por ejemplo, en el caso de traer información de forma mensual y en Marzo no existe data, esta fila no se informa. 
IMAGEN
En la figura, específicamente en la esquina superior derecha, existen 4 opciones: 
IMAGEN

**f) Modo Diurno/Nocturno:** Cambia los colores de la interfaz a una paleta de colores claras u oscuras.

**g) Queries destacadas:** Repositorio de Queris guardadas previamente.

**Parámetros de debug: **Permite descargar datos en formato CSV, JSON Tidy y JSON Arrays.  Además, entrega información acerca de los parámetros utilizados en la query como muestra la imagen en la sección olap-client y query state. 
Por otra parte, en esta opción se encuentran dos URL adicionales que se utilizan en el trabajo en CMS: 
Tesseract Aggregate API URL
Tesseract LogicLayer API URL

**e) Copiar al portapapeles:** Facilita la copia de la URL, pasándola directo al portapapeles.

Tesseract UI incluye opciones que facilitan el manejo de las queries. Estos se pueden colocar al final de una Tesseract LogicLayer API URL. Por ejemplo, a la hora de buscar cuales son los principales productos exportados por un país, no es conveniente traer toda la data, debido a que el país puede exportar muchos productos, lo que se traduce en una query muy pesada que ralentiza todo el perfil. Algunas de las opciones disponibles son:

**h) Limit:**  &limit=<value>, limita la query solo a un número establecido de resultados. Ejemplo: &limit=5

**i) Sort:** &sort = <measure>.<asc/desc>, ordena los resultados en base a una medida establecida. Ejemplo: &sort=Trade+Value.desc

**j) Exclude:** &exclude = <drilldown><value>, excluye resultados que cumplan con esta característica. Ejemplo: &exclude=Unit:nx 

**k)Time:** &time=year.latest entrega datos disponibles respecto del año más reciente de datos.

**l) Debug:** &debug=true, en caso de que la query no funcione, entrega un registro acerca de por qué no funcionó. 


