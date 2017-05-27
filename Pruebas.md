##  Pruebas

##  Tipos de pruebas y ubicación

La ubicación del código de la prueba dependerá del tipo de prueba que se escriba. Android studio proporciona directorios de código fuente para los siguientes tipos de pruebas:

-  pruebas de unidad local

<p align="center">Ubicación: <code>module-name/src/test/java/</code></p>

Estas pruebas se ejecutan en la máquina virtual java de nuestra máquina. 

-  pruebas instrumentadas

<p align="center">Ubicación: <code>module-name/src/androidTest/java/</code></p>

Estas pruebas se ejecutan en un dispositivo o emulador hardware. Recomendado para pruebas de IU funcionales e integradoras para automatizar la interacción de usuarios, o cuando las pruebas tengan dependencias que los objetos ficticios no puedean contemplar.

Debido a que las pruebas instrumentadas se compilan en un APK (por separado del APK de tu app), deben tener su propio archivo AndroidManifest.xml. Sin embargo, Gradle automáticamente genera este archivo durante la compilación para que no se vea en el conjunto de fuentes de tu proyecto. Puedes agregar tu propio archivo de manifiesto si es necesario, por ejemplo, a fin de especificar un valor diferente para `minSdkVersion` o registrar receptores de ejecución solo para tus pruebas. Cuando se compila tu app, Gradle combina varios archivos de manifiesto en un manifiesto.

    dependencies {
    // Required for local unit tests (JUnit 4 framework)
    testCompile 'junit:junit:4.12'

    // Required for instrumented tests
    androidTestCompile 'com.android.support:support-annotations:24.0.0'
    androidTestCompile 'com.android.support.test:runner:0.5'
    }


## APIs TEST

Loas siguientes son las más comunes APIs para testear apps en android.

###  JUnit

Deberiamos escribir nuestra clase de test unitario o integración como una clase de test **JUnit4**. Este framework ofrece una forma conveniente de opraciones para realizar el test.

Un método de test comienza con la notación <em>@Test</em> y conteniendo el código que verifica una soloa funcionalidad en el componente que queremos testar. Otras notaciones son:

-  @Before: La usamos cuando queremos especificar que un bloque de código contiene operaciones de setup del test.El test llama a este bloque de código antes de cada test.
-  @After: Esta anotación especifica un bloque de código que contiene operaciones de desmontaje de prueba. La clase de prueba llama a este bloque de código después de cada método de prueba. Puede definir múltiples operaciones @After en su código de prueba. Utilice esta anotación para liberar recursos de la memoria.
-  @Test: Utilizar esta anotación para marcar un método de prueba. Una sola clase de prueba puede contener varios métodos de prueba, cada uno prefijado con esta anotación.
-  @Rule:Reglas que nos permiten flexibilidad para añadir o redefinir el comportamiento de cada método del test, es una forma de reusar código. 
-  @BeforeClass:Utilizar esta anotación para especificar métodos estáticos para que cada clase de prueba invoque una sola vez. Esta etapa de prueba es útil para operaciones pesadas como la conexión a una base de datos..
-  @AfterClass:Utilice esta anotación para especificar métodos estáticos para que la clase de prueba invoque sólo después de ejecutar todas las pruebas de la clase. Este paso de prueba es útil para liberar cualquier recurso asignado en el bloque @BeforeClass.Utilice esta anotación para especificar métodos estáticos para que la clase de prueba invoque sólo después de ejecutar todas las pruebas de la clase. Este paso de prueba es útil para liberar cualquier recurso asignado en el bloque @BeforeClass.
-  @Test(timeout=):Algunas anotaciones admiten la posibilidad de pasar elementos en los que puede establecer valores. Por ejemplo, puede especificar un período de tiempo de espera para la prueba. Si la prueba comienza pero no se completa dentro del período de tiempo de espera especificado, automáticamente falla. Debe especificar el período de tiempo de espera en milisegundos, por ejemplo: @Test (timeout = 5000).

###  Assert métodos

Para probar que los componentes de la aplicación devuelven los resultados esperados, utilizamos los métodos junit.Assert para realizar comprobaciones de validación (o afirmaciones) para comparar el estado del componente bajo prueba con algún valor esperado. Para hacer las pruebas más legibles, puede utilizar Hamcrest matchers (como los métodos is () y equalTo () para hacer coincidir el resultado devuelto con el resultado esperado.

https://github.com/hamcrest/JavaHamcrest

[http://hamcrest.org/JavaHamcrest/javadoc/2.0.0.0/](http://hamcrest.org/JavaHamcrest/javadoc/2.0.0.0/)

[http://junit.org/junit4/javadoc/latest/org/junit/Assert.html](http://junit.org/junit4/javadoc/latest/org/junit/Assert.html)

Ejemplo de prueba unitaria:

[ClienteTest](https://github.com/fuermiguel/ProyectoFinalDAM/blob/master/app/src/test/java/com/example/fuerm/gestionoficinatecnica/objetos/ClienteTest.java)

##  Android Testing Support Library

LA librería **Android Testing Support** nos proporciona un conjunto de APIs que nos permite construir rapidamente un codigo de test ejecutable para las apps, incluyendo JUnit4 y test funcionales de IU. La biblioteca incluye las siguientes API basadas en instrumentación que son útiles cuando se desea automatizar las pruebas:

-  **AndroidJUnitRunner**:ejecutor de pruebas compatibles con JUnit 4 para Android. 
-  **Espresso**:Un marco de pruebas de IU; Adecuado para pruebas de interfaz de usuario funcional dentro de una aplicación.
-  **UI Automator**:Un marco de pruebas de interfaz de usuario adecuado para pruebas de interfaz de usuario entre aplicaciones múltiples entre el sistema y las aplicaciones instaladas.

###  AndroidJUnitRunner

Es un ejecutor de pruebas JUnit que permite ejecutar las clases de pruebas de estilo de JUnit3 o JUnit4 en dispositivos Android, incluidos aquellos que usan los frameworks de pruebas **Espresso** e **UI Automator**. El ejecutor de pruebas maneja la carga del paquete de pruebas y la app a prueba con un dispositivo, que ejecuta las pruebas e informa de los resultados de estas. Si creamos una calse de prueba instrumentada JUnit4 para que se ejecute en un dispositivo o emulador, la clase de prueba debe contener un perfijo con la anotación `` @RunWith(AndroidJUnit4.class)``.

[https://developer.android.com/topic/libraries/testing-support-library/index.html?hl=es](https://developer.android.com/topic/libraries/testing-support-library/index.html?hl=es)

 

Referencias:

[https://developer.android.com/studio/test/index.html?hl=es-419](https://developer.android.com/studio/test/index.html?hl=es-419)

[https://developer.android.com/training/testing/start/index.html?hl=es-419](https://developer.android.com/training/testing/start/index.html?hl=es-419)