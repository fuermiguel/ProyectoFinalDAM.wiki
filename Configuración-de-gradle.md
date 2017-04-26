## Configuración de Gradle


![gradle](http://static.couchbaseinc.hosting.ca.onehippo.com/images/mobile/1.4/20170330-182359/android-build-gradle.png)

Se excluyen ciertos archivos para evitar conflictos.

    // workaround for "duplicate files during packaging of APK" issue
    // see https://groups.google.com/d/msg/adt-dev/bl5Rc4Szpzg/wC8cylTWuIEJ
    packagingOptions {
        exclude 'META-INF/ASL2.0'
        exclude 'META-INF/LICENSE'
        exclude 'META-INF/NOTICE'
    }

Añadimos las dependencias de la base de datos:

    compile 'com.couchbase.lite:couchbase-lite-android:1.4.0'

Referencias:

[Usando Gradle](https://developer.couchbase.com/documentation/mobile/1.4/installation/android/index.html?language=ios)