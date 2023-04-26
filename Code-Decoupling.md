Cuando tenemos que diseñar y aplicar un estilo al código fuente del proyecto podemos encontrarnos con estos enfoques:

# Package by Layer
Separamos nuestro código fuente en función de lo que realiza desde una perspectiva técnica

Podemos encontrar dos maneras en este enfoque:
1. Paquete by Layer Strict: Las capas dependen únicamente de la siguiente capa inferior adyacente. Las flechas de dependencia siempre deben apuntar hacia abajo.
1. Paquete by Layer: En esta manera las capas depende de las políticas de alto nivel. El proyecto usa esta forma en su rama: [package_per_layer](https://github.com/vanskarner/CleanMovie/tree/package_per_layer)

Pueden que ustedes discrepen de estas formas, pero no olvidemos la idea central de este enfoque: "Separar el código desde una perspectiva técnica", eso justamente lo vemos en cada imagen y como se dividen.

| Package Per Layer Strict | Package Per Layer |
| ------------- | ------------- | 
|![package-per-layer-strict3](https://user-images.githubusercontent.com/39975255/234707923-7ff53b7d-d4ac-4d24-b5fd-7927f5d9890c.png)|![package-per-layer3](https://user-images.githubusercontent.com/39975255/234708015-7a72d0fd-33ec-42cf-966b-ce3818d10e0c.png)|



# Package by Feature
Separamos el código fuente basado en las características relacionadas al dominio, también se denomina organización por función del domino.
Todo se coloca en un solo paquete en lugar de dividirse en varios paquetes; todos las clases y módulos en ese paquete realiza una funcionalidad con respecto al domino.

![package-per-feature2](https://user-images.githubusercontent.com/39975255/234435271-dd891761-0c1e-4630-a94e-7231f71a1d55.png)

# Ports and Adapters
Organizamos el código teniendo en cuenta que las bases de código solo se componen de un interior(dominio) y un exterior (infraestructura).
Se parece mucho al enfoque de paquete por capa en su segunda forma, pero esta usa los conceptos de puertos y adaptadores de la [Arquitectura Hexagonal](https://web.archive.org/web/20060711221010/http://alistair.cockburn.us:80/index.php/Hexagonal_architecture)

![port-adapters3](https://user-images.githubusercontent.com/39975255/234708452-c15b68e0-e7c6-4456-bbb6-0c2c2e343e2e.png)


# Package by Component
Consiste en separar el código en función de su accesibilidad y agrupar todas las responsabilidades relacionadas con un componente en un solo paquete de Java. Este enfoque implica separar la lógica empresarial y el código de persistencia en un componente único, manteniendo la separación de preocupaciones dentro del componente. De esta manera, la interfaz de usuario se mantiene separada de los componentes generales y se facilita la gestión y mantenimiento del código.

![package-per-component3](https://user-images.githubusercontent.com/39975255/234708582-55110224-dbe3-45c4-a210-61c3397edf68.png)

### Observación
Si bien la esencia de este enfoque consiste en: _"Agrupar la lógica empresarial y el código de persistencia en un solo componente"_. 

Personalmente creo que se ajusta mejor decir: _"Agrupar todas las responsabilidades relacionadas en un solo componente, manteniendo fuera lo relacionado con la interfaz de usuario o los mecanismos de entrega"_ . Básicamente menciono esto porque se puede considerar otros conceptos aparte del código de persistencia que podría contener ese componente de grano grueso.

## Encapsulación
Si te has fijado en los diagramas anteriores hay clases que tiene un color plomo, esto es para destacar que no deberían ser visibles para otros paquetes y así mantener los detalles ocultos o solo mostrar lo necesario.

Si marcas todas las clases como tipos públicos no servirá de nada el enfoque que utilices para organizar el código, solo serán mecanismos de organización en lugar de encapsulación.

| Sin Encapsulación | Con Encapsulación|
| ------------- | ------------- | 
|![withoutEncapsulation](https://user-images.githubusercontent.com/39975255/234713740-545b7c6f-bdd2-427b-8a77-5e5a6d47732e.png)|![WithEncapsulation](https://user-images.githubusercontent.com/39975255/234709960-034ee398-60ac-4d29-9088-4c9bbbf2845a.png)|