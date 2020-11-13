Existen cuatro elementos en el CMS: generadores, materializadores, selectores, y formateadores. 

![elementos_cms](https://user-images.githubusercontent.com/7605814/99093860-0b087c80-25a1-11eb-921d-d18dcf9319ac.gif)
  
  

## Generadores

Los generadores permiten crear variables dinámicas para construir elementos dinámicos dentro del perfil (textos, visualizaciones, selectores, etc). Su construcción, comienza con la creación de un nuevo generador en la pestaña Generators disponible en el sidebar derecho dentro de un perfil en el CMS. 

<img width="300" alt="add_gen" src="https://user-images.githubusercontent.com/7605814/99094325-a863b080-25a1-11eb-849f-3163045e4634.png">  
     
Un generador cuenta con 4 elementos, 3 obligatorios, y 1 opcional.

<img width="600" alt="gen_ed" src="https://user-images.githubusercontent.com/7605814/99096957-eb735300-25a4-11eb-95a2-574d59664d1e.png"> 
  
  
### Name
identifica los elementos disponibles.

### Descripción (opcional)
determina el uso del generador.

### API 
dirección (link) o query proveniente de una api disponible (i.e. Tesseract UI); debe corresponder a un Object Array. 

<img width="239" alt="api_str" src="https://user-images.githubusercontent.com/7605814/99095342-05139b00-25a3-11eb-92d9-8a7aff933fa5.png">

### Generated variables 

Permite el procesamiento de los datos obtenidos desde la api. Se puede construir de forma automática o personalizada. Para una asignación automática, es posible llamar a los datos mediante el botón Fetch data. 

![fetch_data](https://user-images.githubusercontent.com/7605814/99096498-540e0000-25a4-11eb-99d2-8a4a48ba14b6.gif)

Para un tratamiento personalizado, es posible habilitar un editor de texto de JavaScript mediante el switch UI mode. 

![iu_mode](https://user-images.githubusercontent.com/7605814/99097686-f5e21c80-25a5-11eb-8414-82099abc2dbd.gif)
