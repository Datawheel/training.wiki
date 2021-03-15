## Resumen General

En el pasado, hemos tenido varios problemas con la instalación de nuestras tecnologías (Bamboo, Bamboo-CLI, ClickHouse, Tesseract, Tesseract-UI) en nuestros entornos locales de desarrollo y con la realización de tareas de ETL. En esta guía, veremos cómo instalar todo utilizando Docker, de forma que todas las tecnologías funcionen en forma transversal en todos los sistemas operativos y bajo distintas configuraciones locales.

Esta es una pequeña definición de lo que es un [Contenedor de Docker](https://www.docker.com/resources/what-container):

> Un contenedor es una unidad estándar de software que envuelve el código en un paquete junto a sus dependencias, de forma que la aplicación se ejecute rápida y confiablemente desde un entorno computacional a otro. Una imagen de contenedor de Docker es un paquete ejecutable de software, liviano y autónomo, que incluye todo lo necesario para ejecutar una aplicación: código, tiempo de ejecución, herrramientas del sistema, librerías del sistema y configuraciones.

Para nuestra instalación, utilizaremos tres contenedores de Docker:

* **Python 3.8**: Este contenedor será creado a partir de una [imagen de Docker](https://hub.docker.com/_/python) y tendrá una instalación de Python 3.8, donde podremos instalar `bamboo-lib` y `dw-bamboo-cli` sin problemas. Debemos pasar cualquier repositorio de ETL con el que estemos trabajando como un [volumen](https://docs.docker.com/storage/volumes/) (método de preferencia para usar data persistente), y seremos capaces de ingestar en cualquier base de datos (local o remota) desde allí.

* **ClickHouse**: Va a contener la base de datos ClickHouse donde vamos a ingestar los datos, existe una [imagen de Docker](https://hub.docker.com/r/yandex/clickhouse-server) para ella. Es importante publicar los puertos `8123` y `9000` al **host** (tu sistema), de forma que queden expuestos y podamos ingestar los datos. Si miramos desde el host al contenedor, la base de datos se encontrará en `localhost:9000`, pero si quiero mirar al contenedor de la BD desde otro contenedor (Python o Tesseract), se encontrará en `host.docker.internal:9000`.

* **Tesseract**: Para construir la imagen para esto, necesitamos clonar el siguiente [repositorio](https://github.com/tesseract-olap/tesseract). Durante la creación del contenedor, debemos pasar el repositorio de configuración de Tesseract como un volumen, para encontrar el esquema de Tesseract allí, y además publicar el puerto `7777` al host.

Aparte de estos contenedores, creé un proyecto de prueba para que podamos instalar el software necesario, clonar estos repositorios listos, crear y ejecutar los contenedores y visualizar la data resultante en Tesseract-UI.

* **dw-localenv-etl**: Un repositorio de ETL con un pipeline único de Bamboo que ingesta datos de PIB por país y por año.

* **dw-localenv-tesseract**: El repositorio donde se almacena el esquema de Tesseract para la data de PIB.


Además de eso, se asumirá que ya instalaste [Docker](https://www.docker.com/products/docker-desktop) para poder trabajar con los contenedores, [Visual Studio Code](https://code.visualstudio.com/) para escribir código y usar [Git](https://git-scm.com/), [DBeaver](https://dbeaver.io/) para monitorear la base de datos, [`npm` and `node`](https://nodejs.org/en/) son necesarios para utilizar Tesseract-UI en el último paso. No ahondaré en estas instalaciones, dado que son muy directas.

<img style="border:3px solid black;" src="https://i.ibb.co/ZcZp4LH/Screen-Shot-2021-03-08-at-20-52-07.png"/>

## 1. Contenedor de ClickHouse Server

Abre tu terminal e inicia el contenedor con:

```
docker run -d --name clickhouse-local -p 8123:8123 -p 9000:9000 --ulimit nofile=262144:262144 yandex/clickhouse-server:19
```

Si nunca has hecho el pull de la imagen de Docker, el proceso será realizado automáticamente, utilizamos la versión 19.17, la última versión 21.2 no funciona con Tesseract. Nótese como abrimos los puertos 8123 y 9000 con `-p` y también que el contenedor se ejecutará en modo desprendido (`-d`) de forma que no se detenga automáticamente. Una vez que el proceso ha finalizado, puedes abrir Docker Desktop y verificar que tu instancia de ClickHouse está en ejecución.

<img style="border:3px solid black;" src="https://i.ibb.co/NWtkYBk/Screen-Shot-2021-03-08-at-21-16-56.png">

El nombre de usuario por defecto en el servidor es `default` y la contraseña está vacía. En este punto, puedes usar DBeaver para configurar una conexión hacia el servidor y verificar que está vacío. Ahora veamos algunas operaciones básicas que necesitarás para ejecutar un pipeline de ETL o durante el debugging.

### Ingresar al `clickhouse-client`

Necesitas entrar al `clickhouse-client` dentro del contenedor para realizar toda clase de operaciones con bases de datos: realizar queries con SQL, eliminar tablas, crear y eliminar bases de datos, etc. Para poder acceder, se ejecuta el contenedor en modo interactivo:

```
docker exec -it clickhouse-local bash
```

Una vez que hayas ingresado, serás el usuario o usuaria `root` del sistema, teniendo poder absoluto en cada comando que utilices. Ahora podemos acceder al `clickhouse-client`, crear una base de datos llamada `my_test_database` y luego eliminarla. Necesitas salir del `clickhouse-client` y luego salir de nuevo para abandonar el contenedor y volver a tu sistema.

```
clickhouse-client
CREATE DATABASE my_test_database
DROP DATABASE my_test_database
exit
exit
```

Utilizaremos la base de datos `default` en nuestro ejemplo, así que todo está listo para el siguiente paso.


## 2. Contenedor de Python

Para este paso, vamos a prepararnos para clonar el repositorio de ETL. Ve a tu carpeta `CODE` o cualquier directorio en el que guardes tus repositorios y clónalo ahí. Si ingresas estos comandos en una terminal de VSCode podrás abrir el repositorio y trabajar con los archivos de inmediato:

```
cd ~/CODE
git clone https://github.com/innerstage/dw-localenv-etl.git
cd dw-localenv-etl
code -r .
```

Hice una plantilla para las variables de entorno que se requieren para la ingestión en un archivo llamado `template.env`. Recomiendo que la utilices para crear tu propio archivo `.env` con las variables. Necesitas modificar `localhost:9000` en `DB_URL` por `host.docker.internal:9000` para que pueda encontrar la base de datos.

Ahora podemos ejecutar el contenedor de Docker, utilizando el siguiente comando:

```
docker run -it -v ~/CODE/dw-localenv-etl:/dw-localenv-etl --name=python3-local python:3.8 bash
```

Nótese que estoy ejecutándolo en modo interactivo (`-it`) y pasando la carpeta del repositorio en el **host** al contenedor (`-v <host_dir>:<container_dir>`). Cualquier cambio que haga de ahora en adelante en la carpeta del repositorio va a persistir en el contenedor, esto es muy útil para testear, porque puedes editar tus pipelines en VSCode y estos cambios van a estar disponibles de inmediato en el contenedor donde puedes tratar de ejecutar nuevamente. Si no has hecho pull de la imagen `python:3.8` con anterioridad, Docker va a realizar el proceso por ti antes de ejecutar el contenedor. Ahora que ya nos encontramos en el contenedor, podemos chequear que nuestra versión de Python es correcta, y luego instalar las librerías que necesitamos.

```
python -V
pip install bamboo-lib dw-bamboo-cli
```

Digamos que se te olvidó añadir una carpeta necesaria como volumen, o tuviste algún otro problema con tu contenedor de Python, siempre puedes ir a la ventana de Docker Desktop y eliminarlo, luego creas uno nuevo, es la belleza de esto.

Ahora, asumiendo que tus variables de entorno están correctas, podemos continuar e ingestar la data:

```
cd dw-localenv-etl
source .env
bamboo-cli --folder . --entry gdp_fact_pipeline --input-file=gdp-source --output-db=clickhouse-local --ingest=True
```

Puedes revisar en DBeaver, que los datos se ingestaron correctamente en la base de datos. Debería haber dos tablas (`dim_country` y `gdp_fact`) en la base de datos `default`. Ahora estamos listos para el siguiente paso.


## 3. Contenedor de Tesseract

De forma similar, comenzamos preparando este paso con la clonación del repositorio de configuración de Tesseract, el que trae el esquema:

```
cd ~/CODE
git clone https://github.com/innerstage/dw-localenv-tesseract.git
```

Ahora clonamos el repositorio de Tesseract-OLAP para construir la imagen desde la que vamos a ejecutar el contenedor:

```
git clone https://github.com/tesseract-olap/tesseract.git
cd tesseract
docker build -t tesseract:latest .
```

La construcción de la imagen puede tomar un par de minutos, quedas libre para salir a tomar aire fresco, comer un snack, hacer una pausa activa o hidratarte. Cuando vuelvas, no te preocupes si ves un montón de líneas en rojo, la mayoría son advertencias o información de los logs, pero ninguna es un error real. Luego de que la imagen ha sido construida, podemos ejecutar un contenedor de Tesseract, este es un poco más complejo por la cantidad de elementos que se deben cubrir:

* Publicar el puerto 7777 (`-p 7777:7777`).
* Pasar el repositorio de configuración de Tesseract como un volumen (`-v ~/CODE/dw-localenv-tesseract:/dw-localenv-tesseract`).
* Pasar múltiples variables de entorno, dos de ellas obligatorias:
    * URL de la base de datos (`-e TESSERACT_DATABASE_URL='clickhouse://host.docker.internal:9000/default'`)
    * Directorio del esquema (`-e TESSERACT_SCHEMA_FILEPATH='/dw-localenv-tesseract/schema.xml'`)
* Si tu esquema está mal por algún motivo y necesitas hacer debugging, puedes eliminar el contenedor y ejecutar uno nuevo añadiendo estas variables, te van a dar un mayor detalle sobre los errores:
    * Tesseract Debug (`-e TESSERACT_DEBUG=true`)
    * Rust Log (`-e RUST_LOG=info` o `-e RUST_LOG=debug` para mayor detalle)

En conclusión, para ejecutar este contenedor tenemos que hacer algo como esto:

```
docker run -p 7777:7777 -v ~/CODE/dw-localenv-tesseract:/dw-localenv-tesseract -e TESSERACT_DATABASE_URL='clickhouse://default:@host.docker.internal:9000/default' -e TESSERACT_SCHEMA_FILEPATH='/dw-localenv-tesseract/schema.xml' -e TESSERACT_DEBUG=true -e RUST_LOG=debug --name=tesseract-local tesseract:latest
```

Si tu terminal se ve así, Tesseract se está ejecutando correctamente:

<img style="border:3px solid gray;" src="https://i.ibb.co/pJfmrdm/Screen-Shot-2021-03-09-at-20-02-49.png"/>

Usualmente, se utiliza mucho tiempo haciendo debugging sobre un esquema, así que no te desanimes si no funciona inmediatamente cuando trabajes con otro proyecto Una vez que se esté ejecutando, podemos configurar Tesseract-UI para visualizar los datos y tal vez hacer más tests o modificar el esquema.

Para verificar que todo funciona bien y Tesseract se encuentra activo y esperando requests puedes visitar `http://localhost:7777/` en tu navegador y deberías recibir la siguiente respuesta en JSON:

```json
{
    "status": "ok",
    "tesseract_version": "0.14.13"
}
```


## 4. Tesseract-UI

La instalación de Tesseract-UI se realiza a través de `npm`, el instalador va a crear la carpeta del proyecto automáticamente. Para mantener el orden, pongamos el proyecto dentro de la carpeta `CODE`:

```
cd CODE
npm init @datawheel/tesseract-ui dw-localenv-ui
```

El instalador te hará algunas preguntas:

```
? Enter the full URL for the OLAP server › http://localhost:7777
? Where will this instance run? › - Use arrow-keys. Return to submit.
❯   A local computer
```

Si hay algún problema con esta instalación, probablemente se debe a tus versiones de `node` y `npm`, he encontrador que la última versión de `node` funciona bien, siempre puedes eliminarla y luego reinstalar si el problema sigue.

Ahora, continuando, y asumiendo que esta instalación funcionó, podemos iniciar el servidor del front end para visualizar los datos usando:

```
cd dw-localenv-ui
npm start
```

Luego abre la siguiente URL en tu navegador para ver el resultado: `http://localhost:4000`.

<img style="border:3px solid black;" src="https://i.ibb.co/3NVyxDL/Screen-Shot-2021-03-09-at-20-01-12.png"/>

Ahora puedes usar estos contenedores, o nuevos contenedores que tú hayas creado para hacer debug de tus propias pipelines de ETL, ingestar los datos en ClickHouse, testear tu esquema de Tesseract y visualizar tus datos; sin importar tu sistema operativo.

---

Si tienes preguntas, puedes enviarme un correo a mauricio@datawheel.us o enviarme un mensaje en Slack.
