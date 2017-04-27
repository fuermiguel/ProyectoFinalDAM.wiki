##  Desarrollo

##  Crear una nueba base de datos
El punto de entrada al SDK  de Cuchbase Lite es la clase Manager. No hay límite en el número de bases de datos que pueden ser creadas o abiertas en el dispositivo. En nuestro caso solo usaremos una base de datos a la que llamaremos **proyectos**

##  Manager

Un Manager es el Objeto inicial que maneja una colección de instancias a Bases de datos Couchbse Lite. Necesitamos crear una intancia de Manager antes de poder trabajar con Objetos Couchbase Lite en las aplicaciones.

##  Creando un Manager

Creamos un Objeto Manager llamando al constructor o inicializando una clase Manager.

    AndroidContext androidContext = new AndroidContext(getApplicationContext());
    manager = new Manager(androidContext, Manager.DEFAULT_OPTIONS);

Nosotros usaremos el patrón de diseño singleton para manejar la base de datos.

##  Patrón singleton

Lo que hace, básicamente, es mantener un objeto de una clase vivo durante todo el transcurso del ciclo de vida de la ejecución, desde la primera vez que se instancia la clase.

En matemáticas, un singleton es una secuencia de un solo elemento o un conjunto unitario, es decir, con un solo miembro en el conjunto. Y esa es la función básica de una clase de tipo singleton, que solo produce un único objeto: siempre el mismo objeto.

![singleton](Imagenes/singleton.png)

En nuestro código queda de la siguiente manera:

    [https://github.com/fuermiguel/ProyectoFinalDAM/blob/master/app/src/main/java/com/example/fuerm/primeracouchbaseapp/SingletonDB.java](https://github.com/fuermiguel/ProyectoFinalDAM/blob/master/app/src/main/java/com/example/fuerm/primeracouchbaseapp/SingletonDB.java)

Referencias:
[https://applecoding.com/guias/patrones-diseno-software-singleton](https://applecoding.com/guias/patrones-diseno-software-singleton)




