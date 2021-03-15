## Resumen General

El área de ETL en Datawheel contempla el análisis de múltiples fuentes de datos para modelar e implementar [Cubos ROLAP](https://es.wikipedia.org/wiki/ROLAP) (Relational Online Analytical Processing), estos cubos de datos se destacan por su velocidad al procesar un alto volumen de datos y son el método preferencial para trabajar con big data. Cada cubo posee observaciones en las que identificamos cantidades que queremos medir y agregar (`measures`), y distintas categorías que queremos utilizar para filtrar las medidas o agruparlas (`dimensions`). El trabajo de ETL sigue una secuencia general:

1. Analizar las distintas fuentes de datos para buscar el mejor diseño de cubos posible. Cada cubo tiene un [modelo de relación](https://es.wikipedia.org/wiki/Esquema_en_estrella) asociado, se requiere que las tablas en la base de datos sigan ese modelo. En este punto el modelo es preliminar, no se opera sobre los datos, sólo se busca sacar el mayor provecho de las fuentes de datos en papel.
2. Diseñar pipelines de ETL (Extracción, Transformación y Carga). Se extraen los datos de las distintas fuentes, y se realizan distintas transformaciones sobre ellos para traerlos al [formato tidy](https://vita.had.co.nz/papers/tidy-data.pdf) y hacer que sigan el modelo de relación de estrella, finalmente son ingestados en una base de datos local o remota. Los pipelines de ETL en Datawheel son scripts de Python 3 que utilizan la librería `bamboo-lib`, y se pueden ejecutar modificando sus parámetros en tiempo real con la herramienta `dw-bamboo-cli`, ambas librerías fueron desarrolladas en Datawheel.
3. Una vez que los datos han sido ingestados siguiendo el modelo de relación, se escribe un esquema de Tesseract. Un archivo `.xml` donde se define un modelo lógico de cubos, dimensiones, jerarquías, niveles, miembros y medidas que se transforma en un modelo físico con la base de datos. Utilizando Tesseract, podemos generar una API donde se nos permite consultar esta base de datos multidimensional y realizar operaciones sobre ella, incluyendo desgloses (`Drilldowns`) y cortes (`Cuts`) sobre sus dimensiones.
4. Otro paso importante del proceso de ETL que a veces se omite es el despliegue o deployment. Cuando se valida el modelo que se ha encontrado, los pipelines de ETL y el esquema de Tesseract, es tiempo de hacer deployment de la aplicación, haciendo que Tesseract funcione desde una máquina virtual con una IP estática y su propio dominio. Este paso contempla todo el proceso de instalación del software necesario en la máquina virtual y la correcta configuración para alimentar alguna solución del front end.


## Entorno de Desarrollo Local

Existen diversos requerimientos para cada parte del software con el que se trabaja en ETL, solo es posible instalar todo directamente en un sistema Linux. Para sobrellevar la limitación del sistema operativo y permitir que usuarios de Windows y MacOS puedan realizar tareas de ETL, el proceso ha sido estandarizado usando Docker:

* [Configuración de un entorno de desarrollo local usando Docker](https://github.com/Datawheel/training/wiki/Entorno-local-de-desarrollo-de-ETL-con-Docker)

## Ejemplo de ETL: Datos de Perú

En este ejemplo se explica en detalle cada uno de los pasos necesarios para el proceso de ETL usando un conjunto de datos de Perú. Este repositorio fue creado antes de estandarizar el proceso con Docker, se sugiere configurar un entorno local con Docker para que todo funcione bien.

1. [Análisis Exploratorio de Datos](https://github.com/Datawheel/training/blob/main/ETL/01_AED.md)
2. [Transformaciones Tidy](https://github.com/Datawheel/training/blob/main/ETL/02_Transformaciones_Tidy.md)
3. [El Modelo Relacional](https://github.com/Datawheel/training/blob/main/ETL/03_El_Modelo_Relacional.md)
4. [El Pipeline de Bamboo](https://github.com/Datawheel/training/blob/main/ETL/04_Pipeline_Bamboo.md)
5. [El Esquema de Tesseract](https://github.com/Datawheel/training/blob/main/ETL/05_Esquema_Tesseract.md)

---

Si tienes preguntas, puedes enviarme un correo a mauricio@datawheel.us o enviarme un mensaje en Slack.