##  Varios

##  Como agilizar la carga de imagenes en las listas.

Glide es un marco de carga y gestión de imágenes de código abierto rápido y eficiente para Android que envuelve a la decodificación de medios, la memoria y el almacenamiento en caché de disco y la agrupación de recursos en una interfaz sencilla y fácil de usar.

El objetivo principal de Glide es hacer que cualquier tipo de lista de imágenes se muestre tan suave y rápido como sea posible, pero Glide también es efectivo para casi cualquier caso en el que necesite buscar, cambiar el tamaño y mostrar una imagen remota.

    dependencies {
      ...
      compile 'com.github.bumptech.glide:glide:3.6.1'
    }

como usarlo:

```java
 imagenCoche.setImageResource(item.getIdDrawable());
```

```java
 Glide.with(imagenCoche.getContext())
            .load(item.getIdDrawable())
            .into(imagenCoche);
```

[http://www.hermosaprogramacion.com/2015/07/tutorial-para-crear-un-gridview-en-android/](http://www.hermosaprogramacion.com/2015/07/tutorial-para-crear-un-gridview-en-android/)

##  Android Json form wizard

Es una librería para crear asistentes basados en formularios dentro de la aplicación, unicamente definiendo un archivo en formato Json.

[https://github.com/vijayrawatsan/android-json-form-wizard](https://github.com/vijayrawatsan/android-json-form-wizard)

[Ejemplo](http://www.programcreek.com/java-api-examples/index.php?source_dir=android-json-form-wizard-master/library/src/main/java/com/vijay/jsonwizard/)

Hay que tener encuenta algunos aspectos para hacerlo funcionar.

-  Hay que añadir un repositorio de maven y una dependencia----
[https://android-arsenal.com/details/1/1848](https://android-arsenal.com/details/1/1848)
-  Hay que anular el estilo de la app antes de llamar al asistente, porque sino da problemas de actionbars duplicadas.
Definimos dos estilos, uno con ActionBar y otro sin el. Los temas los aplicamos desde el manifest.xml----
[http://stackoverflow.com/questions/27784886/this-activity-already-has-an-action-bar-supplied-by-the-window-decor-feature-ac](http://stackoverflow.com/questions/27784886/this-activity-already-has-an-action-bar-supplied-by-the-window-decor-feature-ac)
-  Hay que colocar como recurso en assents\font los archivos Roboto-Bold.ttf y Roboto-Regular.ttf----
[https://github.com/google/fonts/tree/master/apache/roboto](https://github.com/google/fonts/tree/master/apache/roboto)

**Nota:** Tener cuidado de la versión que compilamos, si compilas la 1.0 el spinner no funciona ya que el gradle utilizado no está actualizado. Yo usé la versión 1.1.1

[https://github.com/vijayrawatsan/android-json-form-wizard/issues/23](https://github.com/vijayrawatsan/android-json-form-wizard/issues/23)

[https://android-arsenal.com/details/1/1848#!package](https://android-arsenal.com/details/1/1848#!package)

##  Mockups

Representación estática de un diseño en calidad media o alta

–  Representa la estructura de la información, visualiza el contenido y demuestra las funcionalidades básicas de una manera estática
–  Permite revisar la parte visual real del proyecto

El entregable es una imagen. [EDT](https://github.com/fuermiguel/ProyectoFinalDAM/wiki/Planificaci%C3%B3n)

![mockup.png](Imagenes/mockup.png)

[https://balsamiq.com/products/mockups/](https://balsamiq.com/products/mockups/)

[http://www.otherwiseonline.net/diferencias-entre-sketch-mockup-wireframe-prototipo/](http://www.otherwiseonline.net/diferencias-entre-sketch-mockup-wireframe-prototipo/)






