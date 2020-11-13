Existen cuatro elementos en el CMS: generadores, materializadores, selectores, y formateadores. 

![elementos_cms](https://user-images.githubusercontent.com/7605814/99093860-0b087c80-25a1-11eb-921d-d18dcf9319ac.gif)


## Generadores
Los generadores permiten crear variables dinámicas para construir elementos dinámicos dentro del perfil (textos, visualizaciones, selectores, etc). Su construcción, comienza con la creación de un nuevo generador en la pestaña Generators disponible en el sidebar derecho dentro de un perfil en el CMS. 

<img width="406" alt="add_gen" src="https://user-images.githubusercontent.com/7605814/99094325-a863b080-25a1-11eb-849f-3163045e4634.png">


Un generador cuenta con 4 elementos, 2 obligatorios, y 2 opcionales

<img width="983" alt="gen_editor" src="https://user-images.githubusercontent.com/7605814/99094507-e9f45b80-25a1-11eb-8d30-5e6aad89ba1c.png">
 
Name (buena práctica): identifica los elementos disponibles.
Descripción (opcional): determina el uso del generador.
API (obligatorio): dirección (link) o query proveniente de una api disponible (i.e. Tesseract UI); debe corresponder a un Object Array. 

<img width="239" alt="api_str" src="https://user-images.githubusercontent.com/7605814/99095342-05139b00-25a3-11eb-92d9-8a7aff933fa5.png">


Generated variables (obligatorio): Permite el procesamiento de los datos obtenidos desde la api. Se puede construir de forma automática o personalizada. Para una asignación automática, es posible llamar a los datos mediante el botón Fetch data. Para un tratamiento personalizado, es posible habilitar un editor de texto de JavaScript mediante el switch UI mode. 
