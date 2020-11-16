[generadores](https://github.com/Datawheel/training-/wiki/Generadores), [selectores](https://github.com/Datawheel/training-/wiki/Selectores), y [materializadores](https://github.com/Datawheel/training-/wiki/Materializadores)

A diferencia de los elementos anteriormente mencionados, los formateadores son fórmulas/funciones que pueden ser llamadas para que realicen cambios a una variable de una forma deseada.

Los elementos que componen un formateador se puede ver en la figura 12 y se describen a continuación:

**Name**  
Nombre del formateador. Es el nombre por el cual se puede llamar el formateador al interior del CMS para que realice los cambios esperados.

**Description** (opcional)  
Descripción del formateador. Utilizado para comentar brevemente qué operación realiza en concreto el formateador, de manera que los usuarios no deban entrar al código para averiguarlo.

<img width="550" alt="formateadores" src="https://user-images.githubusercontent.com/7605814/99120670-4159f200-25c9-11eb-92e2-ae973aa49fe8.png">

***

### Notas importantes

* Los formateadores, a diferencia de los otros elementos mencionados para la construcción de contenido del CMS, son cargados con anterioridad a los generadores, materializadores y selectores, por lo cual pueden ser llamados desde cualquier elemento que permita texto al interior del CMS. Esto es, desde un mismo generador, como un texto, título o incluso una estadística.   
* Dado que los formateadores son funciones, retornan valores asociados para lo que fueron construidos. Por ello, usarlos en variables inapropiadas puede tener como consecuencia generar N/A en textos donde se esperaban valores, o propiciar textos mal escritos por la sintaxis misma de lo escrito.   
* Un formateador puede ser llamado directamente al elemento deseado por medio de: `variables.nombreFormatter(n)`, siendo n el elemento que se quiere transformar.

| [¿Qué es el CMS?](https://https://github.com/Datawheel/training-/wiki/Manual-CMS) | [Estructura](https://github.com/Datawheel/training-/wiki/Estructura) | [Elementos](https://github.com/Datawheel/training-/wiki/Elementos) | [Secciones](https://https://github.com/Datawheel/training-/wiki/Secciones) |