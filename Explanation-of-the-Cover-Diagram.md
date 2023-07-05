![CleanArchitectureCover](https://user-images.githubusercontent.com/39975255/238495291-b1e694e8-42bc-4d2e-ae50-324b9f883be9.png)

Utilizaré el diagrama mostrado anteriormente para representar el tema de la Arquitectura Limpia. A continuación, se presenta su significado:

# Principal
Esta representación básicamente tiene el mismo significado que el post original del Tío Bob sobre [Arquitectura limpia](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html). Por lo tanto, no hay mucho que agregar, excepto que se han ordenado de forma conveniente los elementos para poder dar pie a los otros diagramas.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/fbafd3e1-2333-47d7-b2c9-7b703f13a1f8" alt="CoverDiagram_Principal" style="display: block; margin: auto;">
</p>

:white_square_button: Capas o Niveles

Las formas rectangulares representan visualmente las capas o niveles en cualquier arquitectura de forma muy simplificada, donde el nivel de abstracción aumenta a medida que se avanza. Por lo tanto, las capas externas tienen un bajo nivel de abstracción, mientras que las internas tienen un alto nivel de abstracción.

:arrow_right: Reglas de dependencia

* Los capas mas externas representa los detalles y las capas internas representan las políticas.
* Las flechas representan las dependencias del código que deben apuntar solo hacia adentro.
* Las capas internas no deben tener conocimiento de los componentes de capas externas, incluyendo los formatos de datos utilizados.

# Data Flow
El flujo de datos en una arquitectura se refiere al movimiento y procesamiento de información a través de los diferentes niveles del sistema, desde la entrada de datos hasta su salida o utilización en acciones específicas dentro del sistema. El flujo de datos y la regla de dependencia no son lo mismo.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/fca2f4e2-58b2-4445-8e78-8f3fca22c08c" alt="CoverDiagram_DataFlow" style="display: block; margin: auto;">
</p>

Por ejemplo, al utilizar una aplicación móvil se puede distinguir este flujo:

1. La interfaz de usuario (UI) llama al método del Presenter o ViewModel.
1. El Presenter o ViewModel ejecuta el caso de uso.
1. El caso de uso para llevar a cabo su tarea llama al repositorio.
1. El repositorio devuelve datos de un origen de datos.
1. La información ya procesada regresa a la interfaz de usuario (UI).

# Layers
Si hacemos un corte horizontal a la representación principal, podemos encontrar capas mas representativas para un sistema en comparación de la forma simplificada del diagrama principal. 

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/be880c89-753f-47a9-b7aa-00c57c5b6004" alt="CoverDiagram_Layers" style="display: block; margin: auto;">
</p>

Podemos distinguir, a partir del diagrama, lo siguiente:

* La **Capa de Presentación** contiene tanto la infraestructura técnica (UI, Web, Devices) como los adaptadores de interfaz (Controller, Presenter, ViewModel). Aquí se encuentra los patrones MVC - MVP y MVVM, además de los adaptadores.

* La **Capa de Dominio** contiene las reglas de negocio de la aplicación (Use Cases) y de la empresa (Entities), también puedes llamarlo **Capa de Lógica de Negocio**.

* La **Capa de Persistencia** contienen tanto los adaptadores de interfaz (Gateways) como la infraestructura técnica (DB).

# Crossing Boundaries
Esta es una representación simplificada de como cruzar los limites entre las capas de presentación, dominio y persistencia.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/97a923f3-c4f0-4762-80ef-6079b433edc3" alt="CoverDiagram_CrossingBoundaries" style="display: block; margin: auto;">
</p>

A partir del diagrama, se puede distinguir que:

* Tanto la capa de presentación :arrow_down: como la capa de persistencia :arrow_up: apunta hacia la capa de dominio.
* Para el intercambio de información, las estructuras de datos cruzan los limites. Esta estructuras de datos no deben contener dependencias que violen la regla de dependencia.
* En lugar de que la capa de presentación llame directamente al caso de uso, se propone realizarlo a través de una abstracción (Services Abstraction), que sigue un enfoque de ejecución basado en servicios.
* La capa de dominio no necesita saber los detalles de implementación de las demás capas, solo expone una interfaz bien definida con los servicios que necesita, como es el caso del repositorio (Repository Abstraction).

# Transition
Todos los diagramas anteriores basados en capas ayudan a entender el propósito y la interacción de cada nivel en un arquitectura; sin embargo, para lograr una representación más apropiada de la arquitectura de un sistema, se requiere emplear un enfoque basado en componentes. De hecho, la descomposición en capas de presentación, dominio y persistencia, pueden ser vistos como componentes.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/ef612009-6deb-43f8-9592-e9e1116da776" alt="CoverDiagram_Transition" style="display: block; margin: auto;">
</p>

A partir de la descripción anterior, se desprende lo siguiente:

* Un componente es una unidad autónoma y reemplazable que encapsula la funcionalidad de una parte específica del sistema. Un enfoque basado en componentes significa:

	* Autonomía: Porque tiene la capacidad de funcionar y ser probado de manera independiente.
	* Reutilización: Porque puede ser usado en múltiples contextos y aplicaciones, sin necesidad de modificaciones significativas.
	* Encapsulación: Porque oculta su implementación interna y expone sus servicios al consumidor a través de interfaces bien definidas.

* Un componente define servicios que ofrece a sus consumidores a través de interfaces proporcionadas, al mismo tiempo que especifica los servicios que requiere a través de interfaces requeridas.
* La regla de dependencia continúa vigente, tanto en las relaciones entre los componentes (conociendo el rol de cada componente en el sistema) como en la organización interna de cada componente (manteniendo la separación de preocupaciones).

# Design
Para el diseño de la arquitectura de un sistema, se necesita aplicar tanto los Principios SOLID a nivel de código como los Principios de Componentes a nivel de las partes del sistema. Los Principios SOLID siguen siendo relevantes actualmente, de hecho muchos de los Principios de Componentes se podrían considerar extensiones de los Principios SOLID.

<p align="center"> <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/fec388b8-5e65-4102-9276-cecb12e43e44" alt="CoverDiagram_Design" style="display: block; margin: auto;"> </p>

Por lo tanto, es importante considerar lo siguiente:

* Uso de Principios SOLID:
  * SRP: Single Responsibility Principle
  * OCP: Open-Closed Principle
  * LSP: Liskov’s Substitution Principle
  * ISP: Interface Segregation Principle
  * DIP: Dependency Inversion Principle
* Uso de Principios de Componentes
  * Principios de Cohesión
    * REP: Principio de Equivalencia de Reutilización/Liberación
    * CCP: Principio Común de Cierre
    * CRP: Principio Común de Reutilización
  * Principios de Acoplamiento
    * ADP: Principio de las Dependencias Acíclicas
    * SDP: Principio de Dependencias Estables
    * SAP: Principio de Abstracciones Estables
* Influencia de los Principios SOLID en los Principios de Componentes:
  * CCP es una extensión de SRP
  * CRP es una extensión de ISP
  * SAP es una extensión de DIP
***
Para obtener un conocimiento mas detallado, te recomiendo revisar el apartado **Breakdown of the Clean Architecture** 😉.