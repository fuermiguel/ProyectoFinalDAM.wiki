##  Control de acceso a los documentos

Utilizaremos el framework security para el control de acceso a los datos.
Las reglas de seguridad son usadas para determinar quien tiene acceso de lectura y escritura a la base de datos. Estas reglas están en el servidor y en el Sync Gateway, siendo consultadas todas las veces que se accede a la base de datos.

Para nuestra aplicación los controles de acceso serán los siguientes:(Solo un usuario)

- Un tipo de usuario con lectura y escritura

## Enrutamiento

Sync Gateway proporciona la posibilidad de asignar documentos a algo que llama channels. Controla la asignación de documentos a los canales a través de la función de sincronización. (Funcion sync)
Se añade el objeto al canal de la siguiente manera:

    =>chanel("entidad.id")

##  Acceso de lectura

Para un único usuario.
Una vez el documento es mapeado al canal se le puede dr acceso al usuario. Este usuario tendrá acceso de lectura a todos los documentos del canal.
Se da acceso al canal de la siguiente manera:

    =>channel("entidad.id"), access("usuario", "id_del_canal")

**Nota**: Se puede enrutar documentos de diferente tip0 al mismo canal.

##  Multiples usuarios

Si queremos compartir proyectos con multiples usuarios. No se hace sobre el modelo y habrá que hacerlo en la aplicación. En la aplicación no hay límite de usuarios que puedan acceder al proyecto.

##  Acceso de escritura.

Reglas de acceso de seguridad para proteger la base de datos.

Para un usuario se haría de la siguiente manera.

    => requireUser("usuario")

Referencias:
[https://developer.couchbase.com/documentation/mobile/1.4/training/design/security/index.html?language=ios](https://developer.couchbase.com/documentation/mobile/1.4/training/design/security/index.html?language=ios)

