Utilicemos el siguiente diagrama como punto de partida para comprender los temas posteriores:

![exampleUML](https://github.com/vanskarner/CleanMovie/assets/39975255/44648a59-6690-4171-9f29-56386266d346)

# Domain (Application Business Rules + Enterprise Business Rules)

El dominio representa el conocimiento y la expertise del negocio en sí mismo, independientemente de cualquier tecnología o infraestructura externa. Podemos distinguir 2 tipos de reglas de negocio:

## Business Entities
Representa las reglas de negocio generales, criticas o independientes de la aplicación. Son reglas que existirían incluso si no existiera un sistema para automatizarlas, contiene un conjunto pequeño de reglas comerciales importantes que operan en datos críticos y se enfoca exclusivamente en el aspecto de negocio.

|Example|
|:---:|
|![BusinessObject](https://github.com/vanskarner/CleanMovie/assets/39975255/849a62be-f3cd-45ae-8352-24eb2af7bf2c)|
|La clase Préstamo es una entidad de negocio que contiene atributos como el monto prestado, la tasa de interés y el plazo en meses. Estos atributos se utilizan para calcular el interés, por lo tanto la entidad expone comportamiento.|

## Use Cases
Representa las reglas de negocio especificas de la aplicación. Son reglas que describen la forma en que se usa un sistema automatizado.

Los casos de uso no se refieren a la apariencia del sistema desde la perspectiva del usuario, sino que definen cómo interactúan los usuarios con las [Entidades](https://github.com/vanskarner/CleanMovie/wiki/Clean-Architecture-Basics#business-entities) involucradas en el sistema

|Example|
|:---:|
|![UseCase](https://github.com/vanskarner/CleanMovie/assets/39975255/2fee830e-4770-4fde-8aff-65d568f7d736)|
|Un caso de uso especifica las entradas necesarias, la salida que devolverá al consumidor y los pasos de procesamiento necesario para producir esa salida; posteriormente, esto se convertirá en un elemento de software llamado **LoginUseCase**.|

Tenga en cuenta los siguientes aspectos sobre los casos de uso:

*  Es irrelevante la forma en que los datos entran y salen del sistema. 
*  Usan estructuras de datos simples para sus entradas
*  Devuelven estructuras de datos simples como salidas.
*  Las Estructuras de datos que usan no deben depender de nada, es decir no deben tener referencias a otros objetos o a [entidades](https://github.com/vanskarner/CleanMovie/wiki/Clean-Architecture-Basics#business-entities).

# Interface adapters
Aquí residen los patrones MVC, MVP y MVVM, también están presentes los adaptadores para transformar datos al formato mas conveniente.

|Example|
|:---:|
|![InterfaceAdaptersUMLpng](https://github.com/vanskarner/CleanMovie/assets/39975255/3c117348-7360-4daa-a850-9451e44f80af)|
|Aquí podemos observar el clásico patrón MVP. Además, delegamos la responsabilidad del formateo de los datos a una clase llamada Mapper, la cual será utilizada por el presentador.|

# Technical Infrastructure
Representa el detalle y se componen de frameworks, librerías y herramientas.

|Example|
|:---:|
|![TI_UML](https://github.com/vanskarner/CleanMovie/assets/39975255/c55a7a06-9564-4d1f-b03e-63c7c34311e7)|
|Un CustomView puede ser una Activity, Fragment u otro tipo. Por otro lado, un CustomRepository podría hacer uso de los métodos proporcionados por RoomDatabase. Ambos elementos forman parte del framework de Android.|

# Objects VS Data Structures
Este tema esta redactado en base al post del tio Bob(2019): [Classes vs. Data Structures](https://blog.cleancoder.com/uncle-bob/2019/06/16/ObjectsAndDataStructures.html) y también sobre el capitulo **Objetos y estructuras de datos** del libro Clean Code(2008).

Es importante conocer y diferenciar el propósito de cada elemento. Para facilitar esto, utilizaremos el siguiente diagrama donde representamos formas geométricas tanto en el contexto de los objetos como en las estructuras de datos.

|Objects and data structures trying to represent the same thing|
|:---:|
|![DataStructureVSObject](https://github.com/vanskarner/CleanMovie/assets/39975255/431242cc-a7a9-4318-9a3d-a517fc6e45cb)|
|Objeto: De este lado notamos que las implementaciones mantienen sus atributos privados. Aquí es fácil agregar nuevos tipos sin cambiar las funciones existentes, si queremos agregar la Figura triangulo, solo implementaríamos de Figura, y los datos encapsulados serian base y altura necesarios para calcular el área. Sin embargo, es difícil agregar nuevas funciones a un conjunto existente, por ejemplo, si quisiéramos agregar la función en Figura llamada perímetro, tendríamos que hacer cambios en cada Figura para implementar dicha función.|
|Estructura de datos:|

Esta es una representación de figuras 

# Data mappers
# How to cross the boundaries between layers
# SOLID Principles
# Presenters and Humble Objects
# Duplication
# How to Request and Respond
# Threads
# Testing and Architecture