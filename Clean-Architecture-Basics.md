It is necessary to review the following topics before approaching the concept of clean architecture

![example4](https://github.com/vanskarner/CleanMovie/assets/39975255/fe27f99c-c7b7-436e-8a88-6e94c8ef7878)


# Domain

El dominio representa el conocimiento y la expertise del negocio en sí mismo, independientemente de cualquier tecnología o infraestructura externa. En el dominio existe 2 tipos de reglas de negocio:

## Business Entities
Representa las reglas de negocio generales, criticas o independientes de la aplicación. Son reglas que existirían incluso si no existiera un sistema para automatizarlas y contienen datos comerciales críticos.

|Example|
|:---:|
|![BusinessObject](https://github.com/vanskarner/CleanMovie/assets/39975255/849a62be-f3cd-45ae-8352-24eb2af7bf2c)|
|La clase Préstamo es una entidad de negocio que contiene atributos como el monto prestado, la tasa de interés y el plazo en meses. Estos atributos se utilizan para calcular el interés. La entidad es un objeto que contiene un conjunto pequeño de reglas comerciales importantes que operan en datos críticos y se enfoca exclusivamente en el aspecto de negocio.|

## Use Cases
Representa las reglas de negocio especificas de la aplicación. Son reglas que describen la forma en que se usa un sistema automatizado.

|Example|
|:---:|
|![UseCase](https://github.com/vanskarner/CleanMovie/assets/39975255/2fee830e-4770-4fde-8aff-65d568f7d736)|
|Un caso de uso especifica las entradas necesarias, la salida que devolverá al consumidor y los pasos de procesamiento necesario para producir esa salida; posteriormente, esto se convertirá en un objeto con el nombre **LoginUseCase**. Los casos de uso no se refieren a la apariencia del sistema desde la perspectiva del usuario, sino que definen cómo interactúan los usuarios con las [Entidades](https://github.com/vanskarner/CleanMovie/wiki/Clean-Architecture-Basics/_edit#business-entities) involucradas en el sistema|

A continuación, considera los siguientes aspectos relacionados con los casos de uso:

*  Es irrelevante la forma en que los datos entran y salen del sistema. 
*  Usan estructuras de datos simples para sus entradas
*  Devuelven estructuras de datos simples como salidas.
*  Las Estructuras de datos que usan no deben depender de nada, es decir no deben tener referencias a otros objetos o a entidades.


# Interface adapters
Aquí residen los patrones MVC, MVP y MVVM, también están presentes los adaptadores para transformar datos al formato mas conveniente.

|Example|
|:---:|
||
|Aqui vemos el clásico patrón MVP, además delegamos la responsabilidad al formateo de los datos a la clase llamada Mapper|

# Technical Infrastructure
Aqui

# Objects VS Data Strcutures
# Data mappers
# How to cross the boundaries between layers
# SOLID Principles
# Presenters and Humble Objects
# Duplication
# How to Request and Respond
# Threads
# Testing and Architecture