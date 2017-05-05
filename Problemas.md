##  Problemas

###  Problema dex multiples

Cuando la app y las bibliotecas a las que hace referencia alcanxzan un tamaño determinado, se producen errores de compilación. En mi caso es este: 

<code>
Error:Execution failed for task ':app:transformClassesWithDexForDebug'.
> com.android.build.api.transform.TransformException: com.android.ide.common.process.ProcessException: java.util.concurrent.ExecutionException: com.android.dex.DexException: Multiple dex files define Lorg/hamcrest/Description´´´
</code>

La solución se encuentra en:

[https://developer.android.com/studio/build/multidex.html?hl=es-419](https://developer.android.com/studio/build/multidex.html?hl=es-419)


Error:Execution failed for task ':app:transformClassesWithJarMergingForDebug'.
> com.android.build.api.transform.TransformException: java.util.zip.ZipException: duplicate entry: org/hamcrest/BaseDescription.class