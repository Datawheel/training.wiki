El CMS está organizado en perfiles independientes. Esto permite la generación de contenido que a lo largo del perfil se mantiene por medio de dimensiones compartidas por los datos y que son definidas por la naturaleza del proyecto. 

![perfiles_cms](https://user-images.githubusercontent.com/7605814/99090706-f5915380-259c-11eb-8bd8-289d2f05a3b3.gif)

La dimensión de datos es un conjunto de atributos que pertenecen a algo de interés. Las dimensiones son cosas como "países", "productos", "universidades", “industrias”, y "años". Para los usuarios del CMS, las dimensiones de datos son puntos de entrada a hechos numéricos (por ejemplo, exportaciones, producción, inversión extranjera, escolaridad, delitos, temperatura) que los usuarios del análisis desean explorar. Una dimensión en el CMS provee la estructura que categoriza los datos para permitir que los usuarios, a través de los perfiles, respondan a sus preguntas.

<img width="650" alt="dimensiones_cms" src="https://user-images.githubusercontent.com/7605814/99091763-50777a80-259e-11eb-85eb-9c5b2a6ca74f.png">

Cada perfil cuenta con generadores, materializadores, selectores y secciones independientes, por lo que la generación de contenido en cada uno de ellos no afecta el contenido del resto de los perfiles. Una excepción a esta regla corresponde a los formateadores (formatters), los cuales son módulos del CMS que permiten evitar tareas repetitivas. Por ejemplo, formato de dólar a valores numéricos (600 → US 600). Los formateadores pueden ser ocupados en distintas partes del CMS. Esto es, pueden aplicarse en los generadores, materializadores, contenido (texto, stats), y las visualizaciones.

<img width="650" alt="est_cms" src="https://user-images.githubusercontent.com/7605814/99092499-35593a80-259f-11eb-8400-b9f78aa4d342.png">

Es importante comprender que el ciclo de carga del CMS a la hora de inicializar cada perfil, comienza con los generadores y luego los materializadores. De estos, se pueden cargar y construir los selectores. Se necesita comprender este ciclo para la documentación presentada a continuación.

| [¿Qué es el CMS?](https://github.com/Datawheel/training-/wiki/Manual-CMS) | Estructura | [Elementos](https://github.com/Datawheel/training-/wiki/Elementos) | [Secciones](https://github.com/Datawheel/training-/wiki/Secciones) | [Caso práctico](https://github.com/Datawheel/training-/wiki/Caso-práctico:-¿Cómo-crear-una-sección-en-la-página-web%3F) |