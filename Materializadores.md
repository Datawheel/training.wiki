[generadores](https://github.com/Datawheel/training-/wiki/Generadores), [selectores](https://github.com/Datawheel/training-/wiki/Selectores), y [formateadores](https://github.com/Datawheel/training-/wiki/formateadores)

**Maerializadores**

Los materializadores, a diferencia de los generadores, son elementos estáticos dentro del CMS, los cuales no constan/necesitan de una query o llamado de datos. Esto les permite cargar elementos que son válidos para cualquier nivel de jerarquía en un perfil. 
Esta herramienta comparte 2 elementos en común con un generador:
1. **Name**   
Nombre del materializador. Utilizado para identificar de forma preliminar los elementos disponibles dentro de cada materializador.
2. **Description**   
Breve descripción del materializador para determinar con mayor profundidad el uso del materializador construido.
Además, por como el CMS carga los perfiles, es posible llamar a elementos creados en un generador en un materializado, pudiendo crear contenido “dinámico” respecto a lo disponible en la query realizada anteriormente. 

<img width="500" alt="materilizador_cms" src="https://user-images.githubusercontent.com/7605814/99105476-99382f00-25b0-11eb-8b7e-556e429902f4.png">

***

Además, por la forma en la que el CMS carga los perfiles, es posible llamar a elementos creados en un generador a un materializador. Esto permite crear contenido “dinámico” respecto a los datos relacionados con la query realizada. En este ejemplo, se realiza una llamada a las variables {name1, name2, id1, id2} con el fin de crear nuevas variables relacionadas llamadas {linkedName}, las cuales quedan a disposición del usuario en el perfil.

<img width="500" alt="materializer_editor" src="https://user-images.githubusercontent.com/7605814/99105864-4743d900-25b1-11eb-920c-3898617d3cea.png">

***

### Notas importantes
Una **buena práctica** a la hora de crear un materializador con base en un generador, es que el nombre del materializador guarde una relación cercana al generador con los datos que están siendo utilizados, a modo de facilitar la validación del contenido al interior del CMS.
**NO** puedes llamar a las variables creadas o a los resultados (return) de un materializador en otro materializador, porque crea problemas en la construcción de perfiles a la hora de cargar las páginas.

| [¿Qué es el CMS?](https://https://github.com/Datawheel/training-/wiki/Manual-CMS) | [Estructura](https://github.com/Datawheel/training-/wiki/Estructura) | [Elementos](https://github.com/Datawheel/training-/wiki/Elementos) | [Secciones](https://https://github.com/Datawheel/training-/wiki/Secciones) |
