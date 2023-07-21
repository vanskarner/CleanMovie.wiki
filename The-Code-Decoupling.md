Podemos recurrir a los siguientes enfoques o estilos arquitectónicos para el diseño y la organización del código en un sistema de software:

![CodeDecoupling](https://github.com/vanskarner/CleanMovie/assets/39975255/7a84a011-cbb0-4b8c-8acb-ce81c44c11dc)

# Package by Layer
Separamos nuestro código fuente en función de lo que hace desde una perspectiva técnica. Se distingue 2 formas:

| 1. Package by Layer (Strict) | 2. Package by Layer |
| :---: | :---: | 
| ![ByLayerStrict](https://github.com/vanskarner/CleanMovie/assets/39975255/113b378a-b01b-4017-887a-f6152922f2d8)| ![ByLayer](https://github.com/vanskarner/CleanMovie/assets/39975255/2d58dfbd-81d7-4469-b443-3086eda4e523) |
| Las capas dependen únicamente de la capa inferior adyacente. Las flechas de dependencia siempre apuntan hacia abajo. | Las capas dependen de las políticas de alto nivel. El proyecto utiliza este enfoque en su rama: [package_by_layer](https://github.com/vanskarner/CleanMovie/tree/package_by_layer) |

La idea central de este enfoque es: **"Separar el código desde una perspectiva técnica"**, y eso es precisamente lo que se visualiza en cada diagrama.

# Package by Feature
Separamos el código fuente en función de las características relacionadas con el dominio. Todo se coloca en un solo paquete en lugar de dividirse en múltiples paquetes.

|Package by Feature|
|:---:|
|![ByFeature](https://user-images.githubusercontent.com/39975255/234435271-dd891761-0c1e-4630-a94e-7231f71a1d55.png)|
|Todas las clases y demás elementos en el paquete realizan funciones relacionadas con el dominio.|

# Ports and Adapters
Organizamos el código teniendo en cuenta que el código base solo está compuesto por un interior (dominio) y un exterior (infraestructura).

| Ports and Adapters |
| :---: |
| ![PortsAdapters](https://github.com/vanskarner/CleanMovie/assets/39975255/4a0fdc1e-280e-4377-a5f0-7625f6fabeda) |
| Este ejemplo puede parecer similar al enfoque de paquete por capa en su segunda forma, pero utiliza los conceptos de puertos y adaptadores de la [Arquitectura Hexagonal .](https://web.archive.org/web/20060711221010/http://alistair.cockburn.us:80/index.php/Hexagonal_architecture) |

# Package by Component
Agrupación de todas las responsabilidades relacionadas con un componente en un único paquete, con una visión centrada en el servicio. La lógica de negocio y el código de persistencia residen en un solo componente general, manteniendo la separación de preocupaciones dentro de este componente y separándolo del código relacionado con la interfaz de usuario.

| Package by Component |
| :---: |
|![ByComponent](https://github.com/vanskarner/CleanMovie/assets/39975255/cb104bb7-1f47-4234-a9b7-0b7c9673c3dd)|
| En este ejemplo, tanto la lógica de negocio como el código de persistencia residen en un solo paquete, con el propósito de ofrecer servicios exclusivamente a través de una abstracción (interfaz). Esta interface se puede llamar **componente**, pero también considero valido llamarlo **servicio**, porque eso es justamente lo que ofrece un componente. |

El proyecto tiene un intento de este enfoque en su rama principal: [package_by_component](https://github.com/vanskarner/CleanMovie/tree/package_per_component)

### Observation
Aunque la esencia de este enfoque consiste en **"Agrupar la lógica de negocio y el código de persistencia en un solo componente"**, personalmente considero más apropiado decir **"Agrupar todas las responsabilidades relacionadas en un solo componente, excluyendo todo lo relacionado con la interfaz de usuario y los mecanismos de entrega"**. Menciono esto porque podría haber otros conceptos además del código de persistencia que podrían estar contenidos en ese componente de grano grueso.

# Encapsulation
La idea general de la encapsulación consiste en ocultar los detalles internos y mostrar solo lo necesario. Para ejemplificar esto justamente todos los diagramas anteriores tienen clases e interfaces que tienen un color gris para indicar que no son visibles para otros paquetes. 

Veamos la diferencia entre no aplicar la encapsulación y aplicarla:

| Without Encapsulation | With Encapsulation |
| :---: | :---: | 
| ![WithoutEncapsulation](https://github.com/vanskarner/CleanMovie/assets/39975255/51dea5c6-df1c-48a3-a5a2-8972264fb4f7)| ![WithEncapsulation](https://github.com/vanskarner/CleanMovie/assets/39975255/58163a9f-c709-4d38-ad53-531fe4128756) |
| Si todo se marca como público, cualquier enfoque utilizado será inútil y se reduce a un simple mecanismo de organización en lugar de encapsulación. | Aquí hay un adecuado manejo de lo que se muestra y lo que no se muestra, lo que permite una clara delimitación en cada enfoque. |

## The discipline is not enough
Para hacer cumplir estos enfoques y garantizar que solo ciertas partes del código sean accesibles desde otras partes, necesitamos algo más que disciplina para lograrlo; por ejemplo, especificar que los presentadores no puedan acceder directamente a los repositorios sin antes pasar por los casos de uso. Para lograrlo, contamos con las siguientes opciones:

* Using static analysis tools ([NDepend](https://www.ndepend.com/), [Structure101](https://structure101.com/), [Checkstyle](https://checkstyle.sourceforge.io/), and others).
* Using the compiler. (Preferable)

Se recomienda siempre confiar en el compilador en la medida de lo posible para cumplir con estos enfoques.

# Comparison

| Package by Layer | Package by Feature | Port and Adapters | Package by Component |
| --- | --- | --- | --- | 
| :white_check_mark: Good for small or early stage applications. | :white_check_mark: Directly exposes the purpose of the business domain. | :white_check_mark: Simplicity. | :white_check_mark: Hybrid approach of all the previous ones, minimizing their defects. |
| :x: Difficult to scale. | :white_check_mark: Ease of locating code related to a domain. | :x: The infrastructure code could bypass the domain and call another part of the application code. | :white_check_mark: When you need to use some kind of service, there is only one possible destination. |
| :x: Does not reveal the main purpose of the system. | :x: It is possible to cheat and skip levels.||:white_check_mark: Facilitates code management and maintenance |
| :x: It's easy to introduce undesirable dependencies. ||||