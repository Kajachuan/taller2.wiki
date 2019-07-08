# Manual de Proyecto

## Objetivo del manual

Dar una descripción de la organización, metodología de trabajo, tecnologías y herramientas que se utilizan en el desarrollo del proyecto **Hypechat**

También los procedimientos para poder instalar y probar el proyecto

## Descripcion general del proyecto Hypechat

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

## Procedimientos de instalación y prueba

## Herramientas utilizadas