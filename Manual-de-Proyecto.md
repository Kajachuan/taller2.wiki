# Manual de Proyecto

## Objetivo del manual

Dar una descripción de la organización, metodología de trabajo, tecnologías y herramientas que se utilizan en el desarrollo del proyecto **Hypechat**

También los procedimientos para poder instalar y probar el proyecto

## Descripcion general del proyecto Hypechat

Hypechat es una aplicacion Android de mensajeria, que cuenta con una application server que maneja toda la logica de la aplicacion y una interfez WEB con la que se puede administrar los recursos (mensajes, usuarios, organizaciones, canales)

Para mas informacion de todos los features consultar el [README del repositorio](https://github.com/Kajachuan/taller2/blob/master/README.md) y el [Manual de usuario](https://github.com/Kajachuan/taller2/wiki/Manual-de-Usuario)

## Organización del proyecto

El proyecto cuenta con un [repositorio principal](https://github.com/Kajachuan/taller2) donde se encuentra el código fuente de la Application server, su respectiva interfaz WEB y la aplicacion Android.

Y un [repositorio secundario](https://github.com/Kajachuan/hypechat-bot) donde se encuentra el codigo fuente del Bot-Tito

El application server se encuentra deployado en Heroku

* [Application server (Produccion)](https://dashboard.heroku.com/apps/hypechat-taller2)

* [Application server (Desarrollo)](https://dashboard.heroku.com/apps/hypechat-taller2-staging)

## Metodología de desarrollo

La metodologia que se utilizo en el desarrollo del Application server es Git Flow, donde el branch master representa el ambiente de produccion y staging representa el ambiente de desarrollo.

Pasos seguidos

* **Feature branch** desde staging
* Crear un **pull request** a staging una vez que se termino el feature
* Los demas miembros del grupo realizan un code review y si es necesario se realizan cambios
* Con cada push a staging se realiza un deploy al ambiente de heroku de desarrollo
* Al final de cada checkpoint se realiza un merge a master teniendo asi la ultima version de la aplicacion en el ambiente de produccion 

## Procedimientos de instalación y prueba

#### Application server
Para instalar el proyecto se necesita tener instalado [Python 3](https://www.python.org/download/releases/3.0/), [Pip](https://pypi.org/project/pip/) y [MongoDB](https://docs.mongodb.com/?_ga=2.242005442.1754009017.1562633399-1220794598.1562633399)

* Usar el comando: `pip install -r requirements.txt` para instalar todas las dependencias del proyecto

Para iniciar el servidor localmente usar: `bash start.sh`

Para correr los test usar: `bash test.sh`

Alternativamente se puede usar la imagen Docker

#### Aplicación Android

Instalar en un dispositivo Android la [APK](https://github.com/Kajachuan/taller2/blob/feature/android_client/AndroidClient/app-debug.apk), para mas informacion consultar el [Manual de usuario](https://github.com/Kajachuan/taller2/wiki/Manual-de-Usuario)

## Herramientas y tecnologias utilizadas

#### Application Server
* Python 3
* Gunicorn como servidor HTTP y flask como framework
* MongoDB como base de datos y mongoengine como libreria para trabajar con mongoDB desde Python
* [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging?hl=es-419) como servicio para enviar mensajes y notificaciones desde la API a la aplicacion Android

#### Aplicacion Android
* Java

#### Bot-tito
* NodeJS