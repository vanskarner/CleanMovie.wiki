Al hablar de contexto no me refiero a la clase Context del framework android 😁 ,sino a conocer el entorno del proyecto para tomar las decisiones de implementación mas adecuadas. Por ejemplo en la sección de [Code Decoupling - Package by Component](https://github.com/vanskarner/CleanMovie/wiki/Code-Decoupling#package-by-component), mencione:

> The project has an attempt of this approach in its main branch: package_per_component

La palabra intento no esta ahí por casualidad, sino es para indicar que no es posible cumplir con el objetivo de paquete por componente:

|Expectativa | Realidad |
| ------------- | ------------- | 
|![PackagePerComponent-Expectation-EXPECTATION](https://user-images.githubusercontent.com/39975255/235013462-afd57454-0da1-4bc2-8063-e9b64f1060c2.png)|![PackagePerComponent-Reality](https://user-images.githubusercontent.com/39975255/235013420-51ff6d17-e7aa-4883-af01-d4b02c06013c.png)|

Este diagrama hace referencia a solo una parte del proyecto, aquí la expectativa es solo que se muestre MovieServices para el consumidor, sin embargo la realidad implica que MovieLocalRepository este visible y no solo eso, si indagamos mas en el código de la rama de paquete por componente veremos que hay mas elementos dentro del componente movie que no deberían estar visibles. Veamos el siguiente cuadro:

|Expectativa: Service exposure| Reality: not possible to hide some classes and interfaces |
| ------------- | ------------- |
|![ServiceExposure](https://user-images.githubusercontent.com/39975255/235013928-5f4f438f-af27-44cc-b9e6-ec3d1794e975.png)|![image](https://user-images.githubusercontent.com/39975255/235259164-a147c28a-f4af-41bd-97b1-29bd2f085b46.png)|

La expectativa de exponer el servicio significa mostrar las funcionalidades, las estructuras de datos y los posibles errores (dominio y técnicos) para que sean usados por el consumidor, ocultando los detalles que hay detrás del servicio. Sin embargo, la realidad implica que algunas clases que se suponen pertenece al detalle 

Lo servicios que ofrece el componente movie es lo que debe ser accesible para el consumidor. También encontramos Aquí los errores son envueltos en otros para el componente app (realizado por el componente main como se ve aqui)

Los módulos dagger, los alcances, los calificadores, y otros elementos de configuración tienen su sentido de ser porque pertenecen al componente


Entonces las preguntas que saltan alrededor de este tema serian:

1. ¿El Desacoplamiento de código es puro idealismo?
1. ¿Java es el problema?
1. ¿En Android se excluye la Arquitectura Limpia?

Todas las preguntas tienen un NO como respuesta, porque el contexto de cada proyecto es diferente por eso es relevante conocerlo. 

Es muy probable que la gran mayoría culpe a Java por sus limitaciones, pero la verdad es que java tiene un sistema de encapsulamiento modular para cubrir esta necesidades:

[Módulos de Java 9](https://www.oracle.com/corporate/features/understanding-java-9-modules.html)

