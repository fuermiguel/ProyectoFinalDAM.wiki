##  Usando el SDK PHP

Nos permite conectarnos al cluster de Coucbase server desde PHP.
El Couchbase PHP SDK es compatible con ambos PHP 5.6 y 7.0.

##  Instalandolo en Windows

Cando usamos windows podemos descargar un archivo binario [Archivo](http://windows.php.net/download/), que coincida con nuestro entorno en [PECL](http://pecl.php.net/package/couchbase)

**PECL** es un repositorio para extensiones PHP, nos proporciona un directorio de todas las extensiones conocidas listas para descargar.El empaquetado y sistema de distribución usado es el de **PEAR**

1.  Localizamos el archivo php.ini
2.  Insertamos la siguiente linea en la sección [PHP] <code>extension=php_couchbase.dll</code>
3.  copiamos el contenido del archivo descargado de PECL en la carpeta **ext** que se encuentra en el directorio de PHP

No olvidarnos de añadir el directorio de php a la variable de entorno PATH

**Nota:** __No vamos a usar este SDK porque consideramos más optimo usar el de node, que trabaja mejor con los archivos Json__.

Referencias:

[https://developer.couchbase.com/documentation/server/current/sdk/php/start-using-sdk.html](https://developer.couchbase.com/documentation/server/current/sdk/php/start-using-sdk.html)