Existen cuatro elementos en CMS: (1) generadores; (2) materializadores; (3) selectores, y; (4) formateadores. 

![elementos_cms](https://user-images.githubusercontent.com/7605814/99093860-0b087c80-25a1-11eb-921d-d18dcf9319ac.gif)


1. Generadores
Los generadores permiten crear variables dinámicas para construir elementos dinámicos dentro del perfil (textos, visualizaciones, selectores, etc). Su construcción, comienza con la creación de un nuevo generador en la pestaña Generators disponible en el sidebar derecho dentro de un perfil en el CMS. 

Un generador cuenta con 4 elementos, 2 obligatorios, y 2 opcionales: 
Name (buena práctica): identifica los elementos disponibles.
Descripción (opcional): determina el uso del generador.
API (obligatorio): dirección (link) o query proveniente de una api disponible (i.e. Tesseract UI); debe corresponder a un Object Array (figura 3). 

Generated variables (obligatorio): Permite el procesamiento de los datos obtenidos desde la api. Se puede construir de forma automática o personalizada. Para una asignación automática, es posible llamar a los datos mediante el botón Fetch data. Para un tratamiento personalizado, es posible habilitar un editor de texto de JavaScript mediante el switch UI mode. 
