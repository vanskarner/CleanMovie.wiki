Cuando tenemos que diseñar y aplicar un estilo arquitectónico al proyecto, podemos encontrarnos con estos enfoques:

# Package by Layer
Separamos nuestro código fuente en función de lo que hace desde una perspectiva técnica. Se distingue 2 formas:

| 1. Package by Layer (Strict) | 2. Package by Layer |
| :---: | :---: | 
| ![ByLayerStrict](https://github.com/vanskarner/CleanMovie/assets/39975255/113b378a-b01b-4017-887a-f6152922f2d8)| ![ByLayer](https://github.com/vanskarner/CleanMovie/assets/39975255/2d58dfbd-81d7-4469-b443-3086eda4e523) |
| Las capas dependen únicamente de la capa inferior adyacente. Las flechas de dependencia siempre apuntan hacia abajo. | Las capas dependen de las políticas de alto nivel. El proyecto utiliza este enfoque en su rama: [package_by_layer](https://github.com/vanskarner/CleanMovie/tree/package_by_layer) |

La idea central de este enfoque es: "Separar el código desde una perspectiva técnica", y eso es precisamente lo que se visualiza en cada diagrama.

# Package by Feature
Separamos el código fuente en función de las características relacionadas con el dominio, también conocido como **organización por función de dominio** . Todo se coloca en un solo paquete en lugar de dividirse en múltiples paquetes.

|Package by Feature|
|:---:|
|![ByFeature](https://user-images.githubusercontent.com/39975255/234435271-dd891761-0c1e-4630-a94e-7231f71a1d55.png)|
|Todas las clases y demás elementos en el paquete realizan funciones relacionadas con el dominio.|

# Ports and Adapters
Organizamos el código teniendo en cuenta que el código base solo está compuesto por un interior (dominio) y un exterior (infraestructura).

|Ports and Adapters|
|:---:|
|![PortsAdapters](https://github.com/vanskarner/CleanMovie/assets/39975255/4a0fdc1e-280e-4377-a5f0-7625f6fabeda)|
|Este ejemplo es similar al enfoque de paquete por capa en su segunda forma, pero utiliza los conceptos de puertos y adaptadores de la [arquitectura hexagonal .](https://web.archive.org/web/20060711221010/http://alistair.cockburn.us:80/index.php/Hexagonal_architecture)|

# Package by Component
Este enfoque consiste en separar el código en función de su accesibilidad y agrupar todas las responsabilidades relacionadas con un componente en un único paquete Java. Separamos la lógica empresarial y el código de persistencia en un solo componente, mientras mantenemos la separación de preocupaciones dentro del componente.

El código relacionado con la interfaz de usuario se mantiene separado de los componentes generales, lo que facilita la gestión y el mantenimiento del código.

| Package by Component |
| :---: |
|![ByComponent](https://github.com/vanskarner/CleanMovie/assets/39975255/cb104bb7-1f47-4234-a9b7-0b7c9673c3dd)|
| El paquete movie contiene las reglas de negocio y el código de persistencia, y para ofrecer servicios se realiza por medio de una abstraccion que es la unica |

The project has an attempt of this approach in its main branch: [package_per_component](https://github.com/vanskarner/CleanMovie/tree/package_per_component)

### Observation
Although the essence of this approach consists in: _"Grouping business logic and persistence code into a single component"_, I personally believe it is more appropriate to say: _"Grouping all related responsibilities into a single component, keeping out anything related to the user interface or delivery mechanisms."_ I mention this because there may be other concepts besides persistence code that could be contained in that coarse-grained component.

# Encapsulation
If you have noticed in the previous diagrams, there are classes that have a gray color. This is to highlight that they should not be visible to other packages and thus keep details hidden or only show what is necessary.

If you mark all classes as public types, the approach you use to organize the code will be useless. They will only be mechanisms for organization instead of encapsulation.

| Without Encapsulation | With Encapsulation |
| ------------- | ------------- | 
|![withoutEncapsulation](https://user-images.githubusercontent.com/39975255/234713740-545b7c6f-bdd2-427b-8a77-5e5a6d47732e.png)|![WithEncapsulation](https://user-images.githubusercontent.com/39975255/234709960-034ee398-60ac-4d29-9088-4c9bbbf2845a.png)|

## The discipline is not enough
To meet these approaches and ensure that only certain parts of the code are accessible from others, we need more than just _"discipline"_ to realize this architectural principle. There needs to be a way to specify, for example, that presenters should not be able to directly access repositories. To achieve this, we have the following options:

* Using static analysis tools ([NDepend](https://www.ndepend.com/), [Structure101](https://structure101.com/), [Checkstyle](https://checkstyle.sourceforge.io/), and others). (Not convenient)
* Using the compiler. (Preferable)

It is always recommended to rely on the compiler whenever possible to comply with these architectural principles.

# Comparison
If we compare all the approaches seen, we arrive at this:

| Package by Layer | Package by Feature | Port and Adapters | Package by Component |
| ------------- | ------------- | ------------- | ------------- | 
|:white_check_mark: It is good for applications that are small or in their early stages.|:white_check_mark: Directly exposes the purpose of the business domain.|:white_check_mark: Simplicity in the organization.|:white_check_mark: This is a hybrid approach of all the above, minimizing their shortcomings.|
|:x: Difficult to scale.|:white_check_mark: Ease of locating code related to a domain.|:x: The infrastructure code could bypass the domain and call another part of the application code.|:white_check_mark: When you need to use some kind of service, there is only one possible destination.|
|:x: Does not reveal the main purpose of the system.|❌ It is possible to cheat and skip levels.||:white_check_mark: Facilitates code management and maintenance|
|:x: It's easy to introduce undesirable dependencies.||||