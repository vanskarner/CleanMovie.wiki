<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/The-Context-Matters'>English</a>
</div>
<br>

El hecho de que el proyecto esté desarrollado en JAVA nos permite explicar este punto tan relevante en esta guía.

Al referirme al contexto, no estoy hablando de la clase Context del framework de Android 😁, sino de entender el entorno del proyecto para tomar las decisiones de implementación más adecuadas. Para ello, nos centraremos en el enfoque [_Paquete por Componente_](https://github.com/vanskarner/CleanMovie/wiki/Desacoplamiento-de-C%C3%B3digo#paquete-por-componente), donde se menciona:

> El proyecto tiene un intento de ese enfoque en su rama principal: package_by_component

La palabra _**intento**_ no está ahí por casualidad, sino para indicar que no es posible alcanzar el objetivo de _Paquete por Componente_. Analicemos los siguientes puntos:

## Expectativa
El objetivo del paquete por componentes es que sólo el servicio y sus elementos más cercanos sean accesibles al consumidor.

| Servicio como punto de entrada | Visible para el consumidor |
|--|--|
|![PackagePerComponent-Expectation-EXPECTATION](https://user-images.githubusercontent.com/39975255/235013462-afd57454-0da1-4bc2-8063-e9b64f1060c2.png)|![ServiceExposure](https://user-images.githubusercontent.com/39975255/235013928-5f4f438f-af27-44cc-b9e6-ec3d1794e975.png)|

En el diagrama de paquetes, observamos una parte del proyecto donde MovieServices es el punto de entrada para acceder a los servicios del paquete de películas, que deben ser visibles para el consumidor como se muestra en la imagen de exposición de servicios. En el proyecto, los errores de servicio se adaptan para su uso en el módulo app, como se ve [aquí](https://github.com/vanskarner/CleanMovie/blob/package_per_component/app/src/main/java/com/vanskarner/cleanmovie/errors/ViewErrorTypesModule.java).

## Realidad
Sin embargo, la realidad muestra que otras clases e interfaces, aparte del servicio, son visibles cuando no deberían serlo.

| Mas de una entrada | Clases e interfaces que deberian ocultarse |
|-|-|
|![PackagePerComponent-Reality](https://user-images.githubusercontent.com/39975255/235013420-51ff6d17-e7aa-4883-af01-d4b02c06013c.png)|![image](https://user-images.githubusercontent.com/39975255/235259164-a147c28a-f4af-41bd-97b1-29bd2f085b46.png)|

En el diagrama de paquete, podemos ver que la interfaz MovieLocalRepository es visible. Además, si profundizamos en el código del paquete movie, veremos que hay más elementos dentro del componente movie que no deberían ser visibles, como se muestra en la imagen con los elementos marcados con rectángulos rojos.

Los módulos de dagger, los ámbitos, los calificadores y otros elementos de configuración son excepciones porque pertenecen al [Componente principal](https://github.com/vanskarner/CleanMovie/wiki/Main-Component).

## El problema no es Java
La respuesta rápida podría ser: "Java es el problema porque no ofrece más formas de ocultar elementos dentro del módulo, a diferencia de Kotlin que ofrece la palabra clave _internal_ para especificar que un miembro es visible dentro del módulo donde está definido pero no fuera de él."

Lo anterior no es del todo cierto; aunque la encapsulación en Java 8 (lenguaje utilizado por todos los módulos de este proyecto) tiene limitaciones, podríamos optar por Java 9 y su sistema de módulos, que garantiza la encapsulación requerida por el enfoque elegido. Sin embargo, la realidad es que Android no soporta el sistema de módulos de Java 9. Por lo tanto, entender el contexto implica conocer las opciones más apropiadas para el entorno específico, como utilizar Kotlin en lugar de Java en este contexto.

Además de eso, con Kotlin tenemos una mejor forma de manejar flujos asíncronos sin recurrir a librerías externas, como RxJava, entre otros beneficios. Podríamos decir que Java es muy útil, pero no tanto en este contexto (Android).

## Pseudosoluciones
Si, a pesar de conocer el contexto, se quisiera continuar con el desarrollo actual y cumplir con el enfoque elegido, se podría considerar lo siguiente:

* Uso de herramientas de análisis estático: En estas condiciones, el uso de estas herramientas estaría justificado.
* Poner todo el código en un solo lugar: Si pusiéramos todo el código del paquete movie junto, podríamos mostrar solo lo necesario. Sin embargo, no habría la separación de preocupaciones que establece el enfoque _Paquete por Componente_.
* Mayor modularización: A este nivel, es una opción poco práctica.

Aunque todas estas alternativas abordan el problema, no resuelven el problema de fondo.