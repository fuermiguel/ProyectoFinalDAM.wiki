##  Pruebas

##  Tipos de pruebas y ubicación

La ubicación del código de la prueba dependerá del tipo de prueba que se escriba. Android studio proporciona directorios de código fuente para los siguientes tipos de pruebas:

-  pruebas de unidad local

<p align="center">Ubicación: <code>module-name/src/test/java/</code></p>

Estas pruebas se ejecutan en la máquina virtual java de nuestra máquina. 

-  pruebas instrumentadas

<p align="center">Ubicación: <code>module-name/src/androidTest/java/</code></p>

Estas pruebas se ejecutan en u dispositivo o emulador hardware. Recomendado para pruebas de IU funcionales e integradoras para automatizar la interacción de usuarios, o cuando las pruebas tengan dependencias que los objetos ficticios no puedean contemplar.

Debido a que las pruebas instrumentadas se compilan en un APK (por separado del APK de tu app), deben tener su propio archivo AndroidManifest.xml. Sin embargo, Gradle automáticamente genera este archivo durante la compilación para que no se vea en el conjunto de fuentes de tu proyecto. Puedes agregar tu propio archivo de manifiesto si es necesario, por ejemplo, a fin de especificar un valor diferente para `minSdkVersion` o registrar receptores de ejecución solo para tus pruebas. Cuando se compila tu app, Gradle combina varios archivos de manifiesto en un manifiesto.

Referencias:

[https://developer.android.com/studio/test/index.html?hl=es-419](https://developer.android.com/studio/test/index.html?hl=es-419)

[https://developer.android.com/training/testing/start/index.html?hl=es-419](https://developer.android.com/training/testing/start/index.html?hl=es-419)