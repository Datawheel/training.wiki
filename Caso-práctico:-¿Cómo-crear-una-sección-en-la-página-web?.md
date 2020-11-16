## 1. Obtención de datos con Tesseract UI (cubo de datos)

### 1. Elección de datos para crear una sección para crear una sección nueva en la página web. Para desarrollar este ejemplo utilizamos información sobre el Producto Interno Bruto de México (ver [DataMexico](https://datamexico.org)) con el objetivo de crear una sección sobre el PIB anual y trimestral del país.

El primer paso paso para  identificar dónde se encuentra la información del PIB es **importante** leer el glosario de cubos de este proyecto ([Glosario de Cubos DataMexico](https://docs.google.com/document/d/1rPe3QV6irYRHWSHHwsItS3YRLnagsYGpTcsO-VhJENI/edit)). Luego de identificar en qué cubo se encuentra la información, es posible analizar los datos utilizando la aplicación Tesseract UI. 

Este cubo contiene dos drilldowns (variables): `date` que indica el tiempo en que se requiere ver los datos (anual y trimestral) y `sector` que es un nivel industrial perteneciente a los perfiles de industrias (`Sector`-`Subsector`-`Rama industrial`). Finalmente, la medida de datos en el cubo contiene es el PIB. 

![drilldowns_tesseract](https://user-images.githubusercontent.com/7605814/99280965-f8d84980-27ff-11eb-912e-0de82f5a9d89.gif)

