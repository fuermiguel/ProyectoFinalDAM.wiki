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