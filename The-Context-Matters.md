Aquí cobra sentido haber desarrollado el proyecto de ejemplo en JAVA y es justamente para tratar la importancia del contexto. 

Al hablar de contexto no me refiero a la clase Context del framework android 😁 ,sino a conocer el entorno del proyecto para tomar las decisiones de implementación mas adecuadas. Por ejemplo habrán notado que en el capitulo Code Decoupling - Package by Component mencione:

> The project has an attempt of this approach in its main branch: package_per_component

La palabra intento no esta ahi por casualidad, sino para indicar que no es posible cumplir con el objetivo de paquete por componente:

|Expectativa | Realidad |
| ------------- | ------------- | 
|![PackagePerComponent-Expectation-EXPECTATION](https://user-images.githubusercontent.com/39975255/235013462-afd57454-0da1-4bc2-8063-e9b64f1060c2.png)|![PackagePerComponent-Reality](https://user-images.githubusercontent.com/39975255/235013420-51ff6d17-e7aa-4883-af01-d4b02c06013c.png)|

En los diagramas que tomamos de ejemplo la parte del código que hace referencia al repositorio local como MovieLocalRepository no deberia ser visible fuera del componente, lo mismo sucede con el repositorio remoto y otros elementos mas dentro del componente movie. La expectativa es solo que se muestre MovieServices para el consumidor, sin embargo la realidad implica que MovieLocalRepository este visible y no solo eso, si indagamos mas en el código de la rama de paquete por componente veremos que hay mas elementos dentro del componente movie que no deberían estar visibles como:

* bases: contiene las clases base de los casos de uso
* entities: contiene las entidades de negocio
* repository: contiene las abstracciones de la persistencia que usan los casos de uso

Los módulos dagger, los alcances, los calificadores, y otros elementos de configuración tienen su sentido de ser porque pertenecen al componente main. La otra parte visible es el servicio que ofrece el componente y con ello sus elementos relacionados:

![ServiceExposure](https://user-images.githubusercontent.com/39975255/235013928-5f4f438f-af27-44cc-b9e6-ec3d1794e975.png)
Aqui los errores son envueltos en otros para el componente app (realizado por el componente main como se ve aqui)


Entonces las preguntas que saltan alrededor de este tema serian:

1. ¿El Desacoplamiento de código es puro idealismo?
1. ¿Java es el problema?
1. ¿En Android se excluye la Arquitectura Limpia?

Todas las preguntas tienen un NO como respuesta, porque el contexto de cada proyecto es diferente por eso es relevante conocerlo. 

Es muy probable que la gran mayoría culpe a Java por sus limitaciones, pero la verdad es que java tiene un sistema de encapsulamiento modular para cubrir esta necesidades:

[Módulos de Java 9](https://www.oracle.com/corporate/features/understanding-java-9-modules.html)

