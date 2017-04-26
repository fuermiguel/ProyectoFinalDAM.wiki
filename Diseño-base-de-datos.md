## Diseño base de datos

Nos basamos en el siguiente documento.

[EspecificacionesTecnicas.pdf](Archivos/EspecificacionesTecnicas.pdf)

##  Modelado de los datos

El ejemplo que vamos a modelar es el siguiente:

![Modelo Entidad/Relacion](https://github.com/fuermiguel/Imagenes/blob/master/EntidadRelacion.PNG)

Tenemos un **Cliente** con sus atributos que puede contratar uno o más proyectos con sus propios atributos y que por último se genera una factura con sus propios atributos. Este sería el punto iicial que puede expandirse en cualquier momento sin tener que suponer un problema (escalable).

##  De tablas a JSON

En Couchbase Mobile se almacenan los datose en documentos y no en tablas y filas. Un Documento es un objeto JSON que contiene un número de pares Keyvalue. Esto significa que puede tomar las formas validas pra JSON.

Mostramos en el recuadro un ejemplo de formato JSON:

Cliente:

![jsonCliente](https://github.com/fuermiguel/Imagenes/blob/master/jsonCliente.PNG)

Proyecto:

![jsonProyecto](https://github.com/fuermiguel/Imagenes/blob/master/jsonProyecto.PNG)

**Nota**: Usamos propiedad "type" para almacenar el tipo de entidad en cada documento.
Formato para tiempo será el ISO-8601 format(YYYY-MM-DDThh:mm:ssZ)
El ID del documento puede ser predefinido por la aplicación o automaticamente generado por la base de datos.

## Relaciones entre entidades

En nuestro caso tenemos las siguientes relaciones:
-  Uno a muchos entre cliente y proyecto.
-  Uno a muchos entre proyecto y facturas.

Hay dos maneras de afrontar estas relaciones:
-  Por referencia : colocamos una referencia dentro del documento, al estilo referencial;
-  Por inclusión : incluimos la información en el documento.

El enfoque de documento incrustado reduce la cantidad de trabajo que debe realizar la aplicación para trabajar con los objetos Factura y Proyecto, no hay ninguna consulta adicional necesaria para recuperar la información incrustada.

Hay escenarios donde el enfoque de documentos incrustados no es ideal, incluyendo:

-  Gran número de entidades relacionadas. La incorporación de un gran número de entidades relacionadas produce un documento grande. Esto puede resultar en un manejo más lento del documento, ya que todo el documento necesita ser pasado alrededor al hacer actualizaciones.
-  Concurrencia. Cuando varios usuarios están trabajando en un solo documento, existe un mayor riesgo de que se introduzcan conflictos. Se pueden usar documentos relacionados para aislar las actualizaciones realizadas por diferentes usuarios.

En nuestro proyecto podemos elegir el **enfoque de documento inscrustado** para la mejora de rendimiento de la aplicación, ya que no tenemos muchas entidades relacionadas y solo vamos a tener un usuario.

Nuestros archivos Json quedarían de la siguiente manera:

Proyecto:

![jsonProyecto](https://github.com/fuermiguel/Imagenes/blob/master/proyecto01.PNG)

Factura:

![jsonFactura](https://github.com/fuermiguel/Imagenes/blob/master/factura01.PNG)

##  archivos adjuntos

Los adjuntos también son almacenados a disco y sincronizados con el documento. 
La manera de hacerlo se describe a continuación:

    "_attachments":{"photo":{...}}

**Nota**: todos los campos que comienzan con "_" son especificos de Couchbase (ejemplo: <code>_id</code>,<code>_attachments</code>).
