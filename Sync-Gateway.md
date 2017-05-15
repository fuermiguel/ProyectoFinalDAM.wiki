##  SyncGateway

Instalarlo en local o en la nube. Usa puertos especificos para la comunicación con el mundo exterior, mayoritariamente CouchLite databases replica a y desde Sync Gateway. 

<table>
<tr>
<th>Puerto</th>
<th>Descripción</th>
</tr>
<tr>
<td>4984</td>
<td>Puerto público externo HTTP usado para la replicación con la base de datos y acceso de otras aplicaciones a la API REST de internet.</td>
</tr>
<tr>
<td>4985</td>
<td>Puerto restringido interno HTTP para administración e inicio de tareas administrativas.</td>
</tr>
</table>

Para instalarlo en Windows, descargamos el archivo y lo ejecutamos.

    couchbase-sync-gateway-community_1.4.0-2_x86_64.exe

Cuando la instalación se completa sync gateway se instala como un servicio pero está parado por defecto.

Lo iniciamos desde el panel de servicios de windows.

##  Como conectar Sync Gateway al Couchbase Server

-  Descargar e instalar Couchbae Server.
-  Abrir la consola de Couchbase Server en http://localhost:8091.
-  En la barra de herramientas seleccionar la pestaña **Data Buckets** y pulsar el botón **Create New Data Bucket**.
-  Creamos un nuevo Data Bucket. Lo llamamos sync_gateway que es el que usa por defecto Sync Gateway. Si se especifica otro nombre, es necesario especificarlo en el archivo de configuración o via linea de comandos.
-  Especificamos los datos de configuración.

    <div>
<pre>
{
    "log": ["*"],
    "databases": {
        "db": {
            "server": "http://localhost:8091",
            "bucket": "mobile_bucket",
            "users": { "GUEST": { "disabled": false, "admin_channels": ["*"] } }
        }
    }
}
</pre>
</div>

Los archivos de configuración se encuentran en C:\Program Files (x86)\Couchbase\data

**Nota**: No añadir, modificar o borrar datos en el bucket desde el Couchserver, o podria llevar a error al Sync Gateway. Para modificar documentos, se recomienda usar la API REST de Sync Gateway.
Hay que adaptar la configuración del firewall para permitir la conexión a los siguientes puertos: 4369, 8091 al 8094, 9100 al 9105, 9998, 9999, 11209 al 11211, 11214, 11215, 18091 al 18093, y desde 21100 al 21299.

##  Archivo de configuración

Este archivo determina el copmportamiento de Sync Gateway en tiempo de ejecución. Incluye la configuración de la base de datos o conjunto de bases de datos con las que Sync Gateway tiene que interactuar. Todas las propiedades de la configuración tienen valores por defecto.

Cuando se especifica una archivo de configuración, se hace de la siguiente manera:

    sync_gateway [configuration file]

En Sync Gateway el archivo de configuración es un archivo JSON que define su comportamiento en tiempo de ejecución. Las propiedades de la configuración no distinguen entre mayusculas y minusculas. 
Tienen un sintaxis no estandar JSON. 
    
<div>
<pre>
{
  "interface": ":4984",        // Begin server configuration
  "adminInterface": ":4985",
  "log": ["REST"],
  "databases": {               // Begin database configuration
    "sync_gateway": {
    "server": "http://localhost:8091",
    "bucket": "sync_gateway",
    "sync": `function(doc) {channel(doc.channels);}`
    }
  }
}
</pre>
</div>

Las diferentes secciones a configurar son:

-  Configuración del servidor
-  Log Keys
-  Configuración base de datos
-  Configuración de la Autentificación
    -  Configuración de Facebook
    -  Configuración Mozilla Persona
    -  Configuarción CORS
-  Configuración Webhook
    -  Event handling
    -  Webhook event handler
    -  Configuración cache

[El mio](C:\Program Files (x86)\Couchbase)

### Acediendo y modificando bucket de Sync Gateway

Sync Gateway es similar a un servidor de aplicaciones en que se considera el propietario de su bucket y almacena los datos en el bucket usando su propio esquema. Aunque los documentos en el contenedor son documentos JSON normales, Sync Gateway agrega y mantiene sus propios metadatos para rastrear su estado de sincronización y el historial de revisiones.**No añadir, modificar datos en el bucket** usando la API Couchbase o el admin UI, sino Sync Gateway se confundirá. Para modificar documentos usar la API REST de Sync Gateway.

[API REST](https://developer.couchbase.com/documentation/server/3.x/admin/REST/overview-rest-api.html)

## Administrando las API REST

Sync Gateway nos provee de las siguientes APIs REST:

-  La API REST pública, que es usada para la replicación del cliente. El **puerto** por defecto es el **4984**.
-  La API REST de administración, que es usada para adminitrar las cuentas y roles de los usuarios. Se puede usar también para mirar el contenido de la base de datos en modo superusuario. el **puerto** por defecto es el **4985**. Este puerto solo es accesible desde el localhost por motivos de seguridad.

##  Manejando la API Access

Se accede a las APIs en diferentes puertos TCP, lo que facilita la exposición de la API REST pública en el puerto 4984 a los puntos finales mientras mantiene la API Admin REST en el puerto 4985 protegida detrás del firewall.

Si desea cambiar los puertos, puede hacerlo en el archivo de configuración.

-  Para cambiar el puerto de la API REST pública, establezca la propiedad <code>iterfaz</code> en el archivo de configuración.

-  Para cambiar el puerto Admin REST API, establezca la propiedad <code>adminInterface</code> en el archivo de configuración.

El valor de la propiedad es una cadena que consta de dos puntos seguido de un número de puerto (por ejemplo,: 4985). También puede añadir un nombre de host o una dirección IP numérica antes de los dos puntos para enlazar sólo a la interfaz de red con esa dirección.

Como un caso especial útil, la dirección IP 127.0.0.1 se enlaza a la interfaz de bucle invertido, haciendo que el puerto sea inaccesible desde cualquier otro host. Esta es la configuración predeterminada para la interfaz de administración.

## Manejando el acceso como invitado

Sync Gateway no permite el acceso anónimo o invitado por defecto. Un nuevo servidor es accesible a través de la sync API REST solo después de activar el acceso como invitado o creando alguna cuenta de usuario. También se puede editar el archivo de configuración antes de arrancar el servidor usando la Admin REST API.

## Autorizando usuarios

Se pueden autorizar usuarios y controlar sus accesos a la base de datos, creando cuentas de usuario y asignando roles a los usuarios.
La URL para la cuenta de usuario es `/databasename/_user/name`, donde el database name es el nombre de la base de datos y el name es el nombre de usuario. 

-  `admin_channels`: Lista e channels a las que el usuario tiene garantizado el acceso por el administrador. El valor es un array de nombres de channels.
-  `admin_roles` : Los roles con los que el usuario tiene explicitamente garantizado el acceso  a través de la Admin REST API. Contiene un array de nombres.
-  `all_channels`: Al igual que la propiedad admin_channels, también incluye channels a los que el usuario tiene acceso mediante otros documentos a través de una función sync. Esta es una propiedad derivada y los cambios que se hacen en ella se ignoran.
-  `disable` : Desactiva el acceso a la cuenta.
-  `email`: La direción de email del usuario(opcional)
-  `name`: El nombre de usuario (el mismo nombre utilizado en la ruta URL). Los caracteres válidos para un nombre de usuario son caracteres ASCII alfanuméricos y el carácter de subrayado. La propiedad name se requiere en una solicitud POST. No es necesario incluirlo en una solicitud PUT porque el nombre de usuario se especifica en la URL.
-  `password`: En una solicitud PUT o POST, se puede incluir el password con esta propiedad. No es retornado por la solicitud GET.
-  `roles`: Al igual que la propiedad admin_roles, también incluye funciones a las que el usuario tiene acceso por otros documentos a través de una función sync. Esta es una propiedad derivada y los cambios que se hacen en ella se ignoran. Contiene una matriz de cadenas de nombre de función.

Los roles son denominados colecciones de channels. Una cuenta de usuario puede ser asignada a cero o muchos roles. Un usuario hereda el acceso al channel de todos los roles a los que pertenece. 

Se accede a los roles a través de la API Admin REST de la misma forma que se accede a los usuarios, a través de las URL del formulario `/dbname/_role/name`. Los recursos de rol tienen un subconjunto de las propiedades que los usuarios hacen: nombre, admin_channels, all_channels.

Los roles tienen un espacio de nombres independiente de los usuarios, por lo que es legal tener un usuario y un rol con el mismo nombre.

##  Bi-Direccional replicación de datos(Push and Pull)

Podemos replicar datos a lños dispositovos moviles usando PULL o replicar datos a la nube usando PUSH. LA lógica de replicación de datos tiene ciertas consideraciones:

-  La replicación puede estar basada en invocación desde un método donde sucede **una sola vez**, o puede ser **continua**. Si es continua se genera un hilo independiente para invocar continuamente al método de replicación.

-  La repliación **PUSH** sucede desde el dispositivo movil al servidor Couchbase. Couchbase Lite en el dispositivo movil señala nuevos datos o cambios en los documentos existentes para ser replicados al SyncGateway.
-  La repliación **PULL** sucede desde el Couchbase Server al dispositivo movil. Sync Gateway tiene listeners avanzados que están observando cambios en el Couchbase Server y tras los cambios replicará datos al Sync Gateway. 

Para incorporar caracteristicas de replicación, primero necesitamos configurar android correctamente en el AndroidManifiest.xml

    <uses-permission  android:name="android.permission.INTERNET"/>

Tenemos que crear una URL de sincronismo para que sea usada por la API de Couchbase Lite. Tipo http://10.0.2.2:4984/nombre_base_de_datos

Ambas replicaciones PUSH y PULL necesitan esta URL de sincronización, Por lo que podemos hacer un método tipo factory que se encarge de crearla.

<pre>
 private URL createSyncURL(boolean isEncrypted){
    URL syncURL = null;
    //el 10.0.2.2 es la dirección que usa el emulador para acceder a localhost.
    String host = "https://10.0.2.2";
    String port = "4984";
    String dbName = "couchbaseevents";
    try {
        syncURL = new URL(host + ":" + port + "/" + dbName);
    } catch (MalformedURLException me) {
        me.printStackTrace();
    }
    return syncURL;
 }
</pre>

El método de replicación continua podría quedar como esto:

<pre>
 private void startReplications() throws CouchbaseLiteException {
    Replication pull = this.getDatabaseInstance().createPullReplication(this.createSyncURL(false));
    Replication push = this.getDatabaseInstance().createPushReplication(this.createSyncURL(false));
    pull.setContinuous(true);
    push.setContinuous(true);
    pull.start();
    push.start();
 }
</pre>

##  Añadiendo autorizaciones a Sync Gateway

Muchos casos de uso requieren de una politica de autorización para la replicación de los datos. Sync Gateway nos provee de un mecanismo para hacerlo.

-  Podemos añadir una capa e seguridad al syncGateway,tanto en la capa de servidor como dentro de nuestro código.
-  Con el fin de lograr esto, tenemos que tomar una serie de pasos, comenzando con la detención del Sync Gateway server.
-  Entonces necesitamos configurar nuestra seguridad. Buscar el archivo config.json y modificar dentro del campo users en el usuario GUEST poner la clave "disable" a true. Al hacer esto obligamos a autentificarnos.

<pre>
 {
  "databases": {
    "mydatabase": {
      "users": {
        "GUEST": {"disabled": true},
        "john": {"password": "pass"}
      }
    }
  }
 }
</pre>

El nombre de usuario y password para autentificar a un usuario puede especificarse de dos formas que describimos a continuación.


###  Authenticator

El nombre y password añadido es el que será necesario para autentificarse desde el código de android usando la API `com.couchbase.lite.auth.Authenticator.

<pre>
 private void startReplications() throws CouchbaseLiteException {
    Replication pull = this.getDatabaseInstance().createPullReplication(this.createSyncURL(false));
    Replication push = this.getDatabaseInstance().createPushReplication(this.createSyncURL(false));
    Authenticator authenticator = AuthenticatorFactory.createBasicAuthenticator("laurent8", "meher056");
    pull.setAuthenticator(authenticator);
    push.setAuthenticator(authenticator);
    pull.setContinuous(true);
    push.setContinuous(true);
    pull.start();
    push.start();
 }
</pre>

###  Replication URL

Con este método, podemos incluir el username y password en la replicación URL con la siguiente sintaxis. `https://username:password@example.com/database.


Podemos usar el interface admin REST de Sync Gateway(puerto 4985) para añadir un usuario. Vamos a hacer esto abriendo el terminla de windows y usando el comando <code>curl</code>

<pre>
 curl -X POST http://127.0.0.1:4985/couchbaseevents/_user/ \
 -d '{"name":"couchbase_user", "password":"mobile"}' \
 -H "Content-Type: application/json"
</pre>


##  Función Sync

La **Función Sync** es el nucleo de la API que interactúa con Sync Gateway. Para una aplicación sencilla solo es necesarios escribir el código del lado servidor. Para aplicaciones más complejas sigue siendo un punto de contacto primario para gestionar el enrutamiento de datos y el control de acceso.

La función sync es una función JavaScript cuyo código fuente es almacenado en el archivo e configuración de la base de datos de Sync Gateway. Cada vez que un nuevo documento, revisión o borrado es añadido a la base de datos, la función sync es llamada y se le da la oportunidad de examinar el documento. Puden suceder las siguientes cosas:

-  **Validar el documento:** Si el documento tiene contenido invalido, la función puede lanzar una exepción para rechazarlo. el documento no será añadido a la base  de datos, y Sync Gateway retornará un mensaje de error.
-  **Cambio de autorización:** La función puede llamar a `requireUser()` o `requireRole()` para especificar que usuario(s) tienen permiso para modificar el documento.Si el usuario que realiza el cambio no está en la lista, una exception es lanzada y el cambio es rechazado con un mensaje de error. De manera similar, `requireChannels`requiere que el usuario que haga el cambio tenga acceso a alguno de los channels listados.
-  **Asignar el documento a los channels:** Basandose en el contenido del documento, la función sync puede llamar a `channel()` para añadir el documento a uno o más channels. Esto hace que quede accesible a los usuarios que pueden acceder a esos channels y que se sincronice con ellos.
-  **Conceder a los usuarios acceso a los channels:** Llamando a àccess(user, channel) se concede  acceso a un usuario  a un channel. Esto permite que los documentos actúen como listas de miembros o listas de control de acceso.

[Ejemplo función sync](http://labs.couchbase.com/couchbase-mobile-portal/get-started/what-is-sync-gateway/index.html)

##   Data routing con "channels".

Sync Gateway usa channels para hacer más facil compartir la base de datos entre diferentes usuarios y controlar el acceso a la base de datos. Channels son los intermediarios entre documentos y usuarios. Cada documento en la base de datos pertenece a un conjunto de channels, y a cada usuario se le permite acceder a un conjunto de channels. 

Se usarán los channels para:

-  Conjunto de particiones de datos.
-  Autorizar el acceso de usuarios a documentos.
-  Minimizar la cantidad de datos necesarias para sincronizar los dispositivos.

Los channels tienen la relación entre usuarios y documentos.

-  Cada documento está asociado a un conjunto de channels. Desde la perspectiva del docuemnto, los channels son como etiquetas que pueden ser usadas para identificar el tipo, propósito y accesibilidad, etc. La función de sincronización definida por la aplicación es responsable de asignar a cada revisión de documento entrante un conjunto de channels a medida que se guarda en la base de datos.
-  Cada usuario y role tienen un conjunto de channels que tienen permitido leer. Un usuario solo puede leer documentos que están en al menos en uno de los channels de usuario(o en los channels de roles que el usuario tiene). Chanels de acceso User/Role pueden ser asignados directamente a través de la API admin, o víafunción sync cuando el docuemnto es actualizado.
-  Una replicación "pull" en Couchbase Lite puede opcionalamente especificar desde que channels quiere recibir documentos, sino se especifica ninguno se recibirá de todos los channels a los que el uuario tiene acceso. Las apps pueden usar esta posibilidad para sincronizar con un subconjunto de documentos de la base de datos.

No hay mucho para un canal además de su nombre. Los canales no tienen que estar preconfigurados; Un canal entra en existencia simplemente por ser asignado a un documento o un usuario/rol. Los nombres de los canales son una secuencia de una o más letras (Unicode), dígitos y cualquiera de los caracteres de puntuación - + = / _. @. Los nombres de los canales distinguen entre mayúsculas y minúsculas.

Hay un nombre de channel especial * que se trata como comodín:

-  Un documento marcado con * es legible por cualquier usuario.
-  Un usuario/role con acceso a * puede leer cualquier documento de la base de datos.
-  Una petición del cliente para sincronizar con * significa recibir documentos en todos los canales disponibles para el usuario (lo cual es lo mismo que no especificar ninguno).

##  Desarrollando Channels

###  Usando propiedad channels

Añadiendo una propiedad `channels` a cada documento es la manera más facil de mapear documentos a channels. La propiedad `channels`es un array de Strings que contiene los nombres de los channels a los que pertenece el documento. Si no se incluye la propiedad `channels` en un documento, el documento no aparecerá en ningún channel.

###  Usando la función sync

Crear una función sync es la manera más flexible de mapear documentos a channels. Una `función sync` es una función javaScript que toma el cuerpo del documento como entrada y basandose en el contenido, decide que channels se asignan al documento. La función sync debe retornar el mismo resultado cada vez que es llamada con la misma entrada.

Hay que especificar la funcion sync en el archivo de configuración de la base de datos. Cada función sync se aplica a una base de datos.

Para añadir el docuemnto actual a un channel, la función sync llama a una función especial `channel`, la cual toma uno o más nombres de channels(o un array de nombres de channels) como argumentos. Por conveniencia, `channels` ignora los valores de los argumentos `null`o `undefined`. 

Definiendo una función sync que sobrescribe el mecanismo de mapeo por defecto(La propiedad `channels`del docuemnto es ignorada). El mecanismo por defecto es equivalente a la siguiente función sync:

<pre>
 function (doc) {
 channel (doc.channels);
 }
</pre>

##  Replicando channels a Couchbase Lite

Si Couchbase Lite no especifica ningún canal para replicar, obtiene todos los canales a los que tiene acceso su cuenta de usuario. Debido a este comportamiento, la mayoría de las aplicaciones no tienen que especificar un filtro de canales, sino que sólo pueden realizar la configuración sync por defecto predeterminada en la URL de la base de datos Sync Gateway sin filtro en el orden a replicar los canales de interés.

Para replicar channels en Coucbase Lite, se configurará la replicación usando un filtro llamado `sync_gateway/bychannel` con un parámetro para el filtro llamado 'channels`. El valor de el parámetro `channels`es una lista separada por comas de channels a usar. La replicación de Sync Gateway ahora sólo pull documentos etiquetados con esos channels.

Un documento puede ser eliminado de un channel sin ser eliminado. Por ejemplo, esto puede ocurrir cuando una nueva revisión no se agrega a uno o más channels en los que estaba la revisión anterior. Los suscriptores (las bases de datos descendentes que se extraen de esta base de datos) deberían saber sobre este cambio, pero no es exactamente lo mismo que una eliminación.

La propiedad _changes de SyncGateway incluye una revisión más de un documento después de que deje de emparejarse con un channel. Agrega una propiedad `removed` a la entrada donde sucede esto.

El efecto en Couchbase Lite es que después de una réplica ve la próxima revisión del documento (la que hace que ya no coincida con el canal). No obtendrá más revisiones hasta la siguiente en que haga que el documento coincida de nuevo.

Este algoritmo garantiza que cualquier vista que se ejecute en Couchbase Lite no incluya una revisión obsoleta. El código de la aplicación debe utilizar vistas para filtrar los resultados en lugar de suponer que todos los documentos de su base de datos local son relevantes.

Si el acceso de un usuario a un channel se revoca o Couchbase Lite detiene la sincronización con un canal, los documentos que ya han sido sincronizados no se eliminan del dispositivo del usuario.









Referencias:

[https://www.couchbase.com/downloads#couchbase-mobile](https://www.couchbase.com/downloads#couchbase-mobile)

[https://developer.couchbase.com/documentation/mobile/1.4/installation/sync-gateway/index.html?language=ios](https://developer.couchbase.com/documentation/mobile/1.4/installation/sync-gateway/index.html?language=ios)

[https://developer.couchbase.com/documentation/mobile/1.2/develop/guides/sync-gateway/configuring-sync-gateway/config-properties/index.html](https://developer.couchbase.com/documentation/mobile/1.2/develop/guides/sync-gateway/configuring-sync-gateway/config-properties/index.html)

[https://developer.couchbase.com/documentation/mobile/1.2/develop/guides/sync-gateway/administering-sync-gateway/administering-the-rest-apis/index.html](https://developer.couchbase.com/documentation/mobile/1.2/develop/guides/sync-gateway/administering-sync-gateway/administering-the-rest-apis/index.html)

[http://labs.couchbase.com/couchbase-mobile-portal/develop/training/build-first-android-app/add-sync-gateway.xml/index.html](http://labs.couchbase.com/couchbase-mobile-portal/develop/training/build-first-android-app/add-sync-gateway.xml/index.html)
