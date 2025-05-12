
**Proyecto:** VinilosMobileApp
**Versión:** Feature/micro-optimizaciones


Este documento resume las micro‑optimizaciones implementadas en el proyecto *VinilosMobileApp*, siguiendo las buenas prácticas recomendadas en la guía de [[The Software Design Lab](https://thesoftwaredesignlab.github.io/SE4MACodelabs/android-microoptimizations/index.html#0)].

## 1. Eliminación de recursos e imports innecesarios

**Descripción:** Conforme a la recomendación de eliminar código muerto y recursos no usados, se procedió a:

* Quitar cadenas no utilizadas (`hello_blank_fragment`, `txt_no_collectors`, `txt_no_albums`) en `res/values/strings.xml`.
* Eliminar directivas `import` no usadas en `NetworkServiceAdapter.kt`.

**Beneficio:** Reduce el tamaño final del APK y evita cargas innecesarias de memoria en instalación y ejecución.

## 2. Optimización de parsing de JSON

**Descripción:** Para mitigar la creación de objetos temporales en cada iteración de parseo:

* Se extrajo la variable `item: JSONObject` fuera del bucle `for` para reutilizar la misma instancia.
* Se eliminaron variables intermedias (`rating`, `description`), accediendo directamente a `item.getInt("rating")` y `item.getString("description")`.

**Beneficio:** Disminuye la presión sobre el recolector de basura y mejora la latencia al procesar respuestas.

## 3. Simplificación de ciclos y concatenaciones en CommentsViewModel

**Descripción:** Los métodos `printByRating` y `printListOfCommentsStartingUpper` fueron refactorizados:

* Se reemplazaron bucles basados en índices (`for (i in 0 until list.size)`) por iteradores y funciones de extensión (`forEach`, `filter`), aprovechando implementaciones internas más eficientes.
* Se eliminó el uso de `StringBuffer`, prefiriendo concatenación directa en una variable `String`.

**Beneficio:** Reduce la creación de objetos de corta vida y mejora la legibilidad y mantenibilidad del código.

## Referencias

* Guía de micro‑optimizaciones: [https://thesoftwaredesignlab.github.io/SE4MACodelabs/android-microoptimizations/index.html#0] ([thesoftwaredesignlab.github.io](https://thesoftwaredesignlab.github.io/SE4MACodelabs/android-microoptimizations/index.html))