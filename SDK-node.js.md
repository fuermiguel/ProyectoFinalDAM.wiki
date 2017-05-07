##  Usando el SDK node.js

Bajamos el instalador de la pagina oficial y lo instalamos

###  Instalando el sdk

Iniciar el couchbase server.

Para instalar el SDK, usamos **npm**.(npm es el manejador de paquetes por defecto para Node.js, un entorno de ejecución para JavaScript.)

``` npm install couchbase ```

Para que me funcionase tuve que ejecutar primero ```npm install -g windows-build-tools``` from an elevated PowerShell (run as Administrator).

##  Configuración del proyecto

Debemos configurar el directorio de diseño y **<em>agregar algunas vistas en el servidor</em>** antes de poder emèzar a trabajar con el SDK de Node.js y el propio express jade.

##  Creando el esqueleto del directorio de proyecto

<code><pre>
$ mkdir Proyectos 
$ cd Proyectos 
$ mkdir views 
$ mkdir views/proyecto 
$ mkdir static 
$ mkdir static/js 
$ mkdir static/css
</pre></code>

El ``js`` y ``css`` dentro de ``static``, se usan para incorporar las librerias de **JQuery** y **TwitterBootstrap**

## Configurando las views

Como la aplicación tiene que mostrar un listado de proyectos por tipo de proyecto. Abrimos la consola de administración de Couchbase Server y pulsamos en **Views** y creamos una **Developement View** para definir la vista(consulta). Necesitamos dar un nombre tanto al **document desing** como al **actual view**

-  Design Document Name: _design/dev_beer

-  View Name: by_name


##  Creando Views para la consulta de la base de datos

Para crear las views(consultas) manualmente, utilizamos la consola de administración de Couchbase server. En el bucket correspondiente pulsamos el botón Views y dentro de la pantalla view pulsamos el botón **Create Developmnet View**, le damos nombre a la view y definimos la fución correspondiente.

Referencias:

[https://developer.couchbase.com/documentation/server/current/sdk/nodejs/start-using-sdk.html](https://developer.couchbase.com/documentation/server/current/sdk/nodejs/start-using-sdk.html)

[https://developer.couchbase.com/documentation/server/4.0/sdks/node-2.0/introduction.html](https://developer.couchbase.com/documentation/server/4.0/sdks/node-2.0/introduction.html)



