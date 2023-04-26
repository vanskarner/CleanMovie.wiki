Cuando tenemos que diseñar y organizar el código fuente del proyecto podemos encontrarnos con estos enfoques:

# Package by Layer
Separamos nuestro código fuente en función de lo que realiza desde una perspectiva técnica

Podemos encontrar dos maneras en este enfoque:
1. Paquete by Layer Strict: Las capas dependen únicamente de la siguiente capa inferior adyacente. Las flechas de dependencia siempre deben apuntar hacia abajo.
1. Paquete by Layer: En esta manera las capas depende de las políticas de alto nivel. El proyecto usa esta forma en su rama: [package_per_layer](https://github.com/vanskarner/CleanMovie/tree/package_per_layer)

Pueden que ustedes discrepen de estas formas, pero no olvidemos la idea central de este enfoque: "Separar el código desde una perspectiva técnica", eso justamente lo vemos en cada imagen y como se dividen.

| Package Per Layer Strict | Package Per Layer |
| ------------- | ------------- | 
|![package-per-layer-strict](https://user-images.githubusercontent.com/39975255/234429068-a54a8b42-5655-40b5-bc98-c48ca9532764.png)|![package-per-layer2](https://user-images.githubusercontent.com/39975255/234431797-fdf36d2a-403a-46ea-8c72-6d7a1f504216.png)|

# Package by Feature
Separamos el código fuente basado en las características relacionadas al dominio, también se denomina organización por función del domino.
Todo se coloca en un solo paquete en lugar de dividirse en varios paquetes; todos las clases y módulos en ese paquete realiza una funcionalidad con respecto al domino.

![package-per-feature2](https://user-images.githubusercontent.com/39975255/234435271-dd891761-0c1e-4630-a94e-7231f71a1d55.png)

# Ports and Adapters
Organizamos el código teniendo en cuenta que las bases de código solo se componen de un interior(dominio) y un exterior (infraestructura).
Se parece mucho al enfoque de paquete por capa en su segunda forma, pero esta usa los conceptos de puertos y adaptadores de la [Arquitectura Hexagonal](https://web.archive.org/web/20060711221010/http://alistair.cockburn.us:80/index.php/Hexagonal_architecture)

![port-adapters3](https://user-images.githubusercontent.com/39975255/234438161-adb94608-6847-4977-9d65-93c9e9d449bd.png)

# Package by Component
Separamos el código basado en una perspectiva de accesibilidad del código. Agrupa todas las responsabilidades relacionadas con un solo componente de grano grueso en un solo paquete de Java y mantenemos la interfaz de usuario separada de estos componentes generales.

![package-per-component](https://user-images.githubusercontent.com/39975255/234438354-71404e3f-6682-43ab-9c4f-b39c86803f83.png)
