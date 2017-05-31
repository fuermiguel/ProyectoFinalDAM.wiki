##  Node.js

Es un entorno JavaScript de lado de servidor que utiliza un **modelo asíncrono y dirigido por eventos**. 

##  Conceptos

<pre>
“En programación de computadoras, una devolución de llamada o retrollamada (en
inglés: callback) es una función “A” que se usa como argumento de otra función “B”.
Cuando se llama a “B”, ésta ejecuta “A”. Para conseguirlo, usualmente lo que se pasa
a “B” es el puntero a “A”.”
</pre>

Esto quiere decir, que cuando cierta función termina de realizar todo lo que tiene que hacer, ejecutará una función que le fue pasada como argumento. Este sistema es el primer paso para manejar la asincronía.   

__**La naturaleza de la Asincronía**__

Hasta ahora todo el código que vimos se ejecutaba de una manera lógica, previsible
y secuencial. Cada línea de código era ejecutada después de la anterior, tardara lo
que tardara. Este estilo de programación es ineficiente y bloqueante, lo que en el
mundo de la web es intolerable.
La asincronía es una caracteristica propia de ciertos métodos que permiten su
ejecución en un segundo plano. De tal forma que resulta imposible saber cuando
terminarán y además antes de terminar su ejecucción se ejecutan la siguiente línea
de código.
Cuando en JavaScript se habla de asincronía, lo que realmente esta ocurriendo es que
dejamos de ejecutar partes de nuestro script de manera secuencial. Esto crea un efecto
curioso que tiene como consecuencia, un script muy escalable y rápido, ya que el sistema
no espera a que algo termine para seguir ejecutando el resto del script.
Será el programador quien maneje la asincronía. La asincronía es tan potente, que no existe 
otra forma de trabajar sobre Node.js. Por eso Nodejs está concebido -de principio a fin- como un sistema
asíncrono.

Existen muchas formas de manejar la asincronía.

-  Paso de continuadores (Callbacks). [Ejemplo en pdf pag98-99](http://hotgram1.filmiro.com/53/41/0/4956647114353410056.pdf)
-  Eventos.
-  Promesas (ECMA6 y librerías...).
-  Generadores (ECMA6, Closures, etc


##  Usando el SDK node.js

Bajamos el instalador de la pagina oficial y lo instalamos

###  Instalando el sdk

Iniciar el couchbase server.

Para instalar el SDK, usamos **npm**.(npm es el manejador de paquetes por defecto para Node.js, un entorno de ejecución para JavaScript.)

``` npm install couchbase ```

Para que me funcionase tuve que ejecutar primero ```npm install -g windows-build-tools``` from an elevated PowerShell (run as Administrator).

##  Configuración del proyecto

Debemos configurar el directorio de diseño y **<em>agregar algunas vistas en el servidor</em>** antes de poder empezar a trabajar con el SDK de Node.js y el propio express jade.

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

El <em>js</em> y <em>css</em> dentro de <em>static</em>, se usan para incorporar las librerias de **JQuery** y **TwitterBootstrap**

[ProyectoNodeDAM](https://github.com/fuermiguel/ProyectoNodeDAM)

## Configurando las views

Como la aplicación tiene que mostrar un listado de proyectos por tipo de proyecto. Abrimos la consola de administración de Couchbase Server y pulsamos en **Views** y creamos una **Developement View** para definir la vista(consulta). Necesitamos dar un nombre tanto al **document desing** como al **actual view**

-  Design Document Name: _design/dev_proyecto

-  View Name: by_type

Lo siguiente es definir la map functions. 

    function (doc, meta) {
      if(doc.type && doc.type == "plan_de_emergencia") {
        emit(doc.name, null);
      }
    }

Por último hay que que poner el desing documents en producción. Esto lo hacemos pulsando el botón **Publish**

##  Express

[Express](http://expressjs.com/es/) es una infraestructura de aplicaciones web Node.js mínima y flexible que proporciona un conjunto sólido de características para las aplicaciones web y móviles.

Express.js está basado en Connect, que es un framework extensible de manejo de servidores HTTP, el cual provee plugins de alto rendimiento conocidos como middleware.

Middleware es un software que asiste a una aplicación para interactuar o comunicarse con otras aplicaciones, software, redes, hardware y/o sistemas operativos.

Está compuesto por:

-  Direccionamientos
-  Funciones Middleware

Funciones middleware, son funciones que tienen acceso a:

-  Al objeto solicitus(req)
-  Al objeto respuesta(res)
-  A la siguiente función middleware(next)

Que se puede hacer con estas funciones:

-  Ejecutar cualquier código
-  Realizar cambios en la solicitud y objetos de respuesta.
-  Finalizar el ciclo de solicitud/respuesta.
-  Invocar a la siguiente función middleware.

nota: si no finalizamos un ciclo solicitud/respuesta, hay que llamar a la siguiente función middleware

Tipos de funciones middleware:

-  Nivel de aplicación
-  Nivel de direccionamiento
-  Manejo de errores
-  Incorporado
-  Terceros

[funciones middleware.](http://expressjs.com/es/guide/writing-middleware.html)

##  Jade

Jade es un motor de plantillas de alto rendimiento fuertemente influenciado por Haml y implementado con JavaScript para nodos y navegadores. 

[https://github.com/fuermiguel/ProyectoNodeDAM](https://github.com/fuermiguel/ProyectoNodeDAM)

##  Referencias:

[https://developer.couchbase.com/documentation/server/current/sdk/nodejs/start-using-sdk.html](https://developer.couchbase.com/documentation/server/current/sdk/nodejs/start-using-sdk.html)

[https://developer.couchbase.com/documentation/server/4.0/sdks/node-2.0/introduction.html](https://developer.couchbase.com/documentation/server/4.0/sdks/node-2.0/introduction.html)

[http://docs.couchbase.com/sdk-api/couchbase-node-client-2.0.0/index.html](http://docs.couchbase.com/sdk-api/couchbase-node-client-2.0.0/index.html)

[http://ottocol.github.io/ADI_1516/practicas/2_intro_Node/enunciado.html](http://ottocol.github.io/ADI_1516/practicas/2_intro_Node/enunciado.html)

[http://expressjs.com/es/](http://expressjs.com/es/)

[https://www.npmjs.com/package/jade](https://www.npmjs.com/package/jade)

[http://learnjade.com/](http://learnjade.com/tour/intro/)


