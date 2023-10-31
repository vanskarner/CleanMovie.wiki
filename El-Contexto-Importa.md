<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/The-Context-Matters'>English</a>
</div>
<br>

El hecho de que el proyecto esté desarrollado en JAVA nos permite explicar este punto tan relevante en esta guía.

Al referirme al contexto, no estoy hablando de la clase Context del framework de Android 😁, sino de entender el entorno del proyecto para tomar las decisiones de implementación más adecuadas. Para ello, nos centraremos en el enfoque [_Paquete por Componente_](https://github.com/vanskarner/CleanMovie/wiki/Desacoplamiento-de-C%C3%B3digo#paquete-por-componente), donde se menciona:

> El proyecto tiene un intento de este enfoque en su ramas : package_by_component_Main y package_by_component_Secondary

La palabra _**intento**_ no está ahí por casualidad, sino para indicar que no es posible alcanzar el objetivo de _Paquete por Componente_. Para abordar este tema, analizaremos la rama package_by_component_Main:

## Expectativa

El objetivo del enfoque paquete por componentes es idealmente ofrecer únicamente los servicios del componente a través de una interfaz limpia y agradable, ocultando los detalles innecesarios de la implementación que están detrás de los servicios.

| Servicio como punto de entrada | Visible para el consumidor |
|--|--|
|![PackagePerComponent-Expectation-EXPECTATION](https://github.com/vanskarner/CleanMovie/assets/39975255/8c1808c1-9003-48aa-8877-5d61698119a8)|![ServiceExposure](https://github.com/vanskarner/CleanMovie/assets/39975255/f8f9e820-a8fb-4ba5-ac91-00b6f0dfc2c0)|

En el diagrama de paquetes, observamos una parte del proyecto donde MovieServices es el punto de entrada para acceder a los servicios del paquete Movie, que deben ser visibles para el consumidor como se muestra en la imagen de exposición de servicios. Adicionalmente, los errores de servicio se adaptan para su uso en el módulo app, como se ve [aquí](https://github.com/vanskarner/CleanMovie/blob/package_by_component_Main/app/src/main/java/com/vanskarner/cleanmovie/ui/errors/ViewErrorTypesModule.java).

## Realidad
Sin embargo, la realidad muestra que otros elementos, aparte del servicio, son visibles cuando no deberían serlo.

| Mas de una entrada | Elementos que deberian ocultarse |
|-|-|
|![PackagePerComponent-Reality](https://github.com/vanskarner/CleanMovie/assets/39975255/267f4b76-e993-4cf5-9a3b-858669c4a4f4)|![Artifacts that should be hidden](https://github.com/vanskarner/CleanMovie/assets/39975255/1e867171-01e8-4f0b-918d-f5fbb98c4698)|

En el diagrama de paquete, podemos ver que la interfaz MovieLocalRepository es visible cuando en realidad no debería serlo, como también sucede con la interfaz MovieRemoteRepository. Estos elementos debido al contexto no se pueden ocultar y están marcados en la imagen con un rectángulo rojo.

Los módulos de dagger, los ámbitos, los calificadores y otros elementos de configuración son excepciones porque se relacionan con el [Componente Main](https://github.com/vanskarner/CleanMovie/wiki/Componente-Main).

## El problema no es Java

La respuesta rápida podría ser: "Java es el problema porque no ofrece más formas de ocultar elementos dentro del módulo, a diferencia de Kotlin que ofrece la palabra clave _internal_ para especificar que un miembro es visible dentro del módulo donde está definido pero no fuera de él."

Lo anterior no es del todo cierto; aunque la encapsulación en Java 8 (lenguaje utilizado por todos los módulos de este proyecto) tiene limitaciones, podríamos optar por Java 9 y su sistema de módulos, que garantiza la encapsulación requerida por el enfoque elegido. Sin embargo, la realidad es que Android no soporta el sistema de módulos de Java 9. Por lo tanto, entender el contexto implica conocer las opciones más apropiadas para el entorno específico, como utilizar Kotlin en lugar de Java en este contexto.

Además de eso, con Kotlin tenemos una mejor forma de manejar flujos asíncronos sin recurrir a librerías externas, como RxJava, entre otros beneficios. Podríamos decir que Java es muy útil, pero no tanto en este contexto (Android).

## Pseudosoluciones
Si, a pesar de conocer el contexto, se quisiera continuar con el desarrollo actual y cumplir con el enfoque elegido, se podría considerar lo siguiente:

* Uso de herramientas de análisis estático: En estas condiciones, el uso de estas herramientas estaría justificado.
* Poner todo el código en un solo lugar: Si pusiéramos todo el código del paquete movie junto, podríamos mostrar solo lo necesario. Sin embargo, no habría la separación de preocupaciones que establece el enfoque _Paquete por Componente_.
* Mayor modularización: A este nivel, es una opción poco práctica, además de que dejaría de ser el enfoque que se quiere cumplir.

Aunque todas estas alternativas abordan el problema, no resuelven el problema de fondo.

## Reflexión

Con esta sección, no pretendo decir que el contexto lo sea todo, sino más bien que en algunas situaciones debemos considerar detenidamente las opciones disponibles frente a un escenario que requiere anticipar sus posibles implicaciones en el proyecto.