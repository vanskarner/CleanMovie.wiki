Los patrones de diseño se pueden definir como soluciones probadas a problemas comunes de diseño de software. Sin embargo, su utilidad va más allá, ya que también desempeñan un papel importante al transmitir la intención original de un programador a otro que retoma el trabajo en un sistema, facilitando la colaboración entre distintos programadores y asegurando una continuidad fluida en el proceso de desarrollo.

Se podría considerar que el recurso inicial relacionado con los patrones de diseño es el artículo llamado **Using Pattern Languages for OO Programs** (1987) de Kent Beck y Ward Cunningham, presentado en el Taller de Programación Orientada a Objetos, Sistemas, Lenguajes y Aplicaciones (OOPSLA), donde se introdujeron varios patrones. Sin embargo, el recurso que popularizó los patrones de diseño es el libro **Design Patterns: Elements of Reusable Object-Oriented Software** (1994) de Gamma Erich, Helm Richard, Johnson Ralph y Vlissides John
, y en este libro se presenta 23 patrones de diseño ordenados como se muestra a continuación:

```mermaid
graph TD;
    CreationalItems["- Abstract Factory
    - Builder
    - Factory Method
    - Prototype
    - Singleton"]
    StructuralItems["- Adapter
    - Bridge
    - Composite
    - Decorator
    - Facade
    - Flyweight
    - Proxy"]
    BehavioralItems["- Chain of Responsibility
    - Command
    - Interpreter
    - Iterator
    - Mediator
    - Memento
    - Observer
    - State
    - Strategy
    - Template Method
    - Visitor"]

    A[Design Patterns] --> B[Creational];
    A --> C[Structural];
    A --> D[Behavioral];

    B --> CreationalItems;
    C--> StructuralItems;
    D--> BehavioralItems;
```

# Otros patrones

Otros recursos para aprender sobre patrones es el libro **Patterns of Enterprise Application Architecture** (2002) de Martin Fowler y el libro **XUnit Test Patterns: Refactoring Test Code** (2007) de Gerard Meszaros. En estos libros se encuentran algunos patrones que se mencionan en el libro "Clean Architecture: A Craftsman's Guide to Software Structure and Design" y a los cuales he adaptado su contenido solo un poco (casi nada) para relacionarlos con el tema en cuestión. Por ejemplo:

## Humble Object
Patrón de diseño que separa el comportamiento difícil de probar (**_objeto humilde_**) del comportamiento fácil de probar (**_objeto inteligente_**), facilitando así las pruebas. Este patrón se encuentra en el libro **XUnit Test Patterns: Refactoring Test Code**.

```mermaid
flowchart LR
    DifficultComponentToTest["<font color=black>Difficult component
    to test"]
    Humble["<font color=black>Hard to test behavior
    (Humble)"]
    Smart["Easy to test behavior
    (Smart)"]

    DifficultComponentToTest --> Humble
    Humble -.-> Smart

    style DifficultComponentToTest fill:#CFE4FF
    style Humble fill:#CFE4FF 
```
El **_objeto humilde_** contiene el código difícil de probar debido generalmente a su dependencia con recursos externos. Este código difícil de probar normalmente se relaciona con:

- Interacciones con servicios externos:  Llamadas a servicios externos como bases de datos, APIs web u otros sistemas.
- Dependencia de componentes externos: Librerías o frameworks.
- Acceso a recursos de hardware o sistemas operativos: Operaciones directas en el hardware o interacción con el sistema operativo.
- Código asíncrono: Si la asincronía no se maneja adecuadamente en las pruebas, genera incertidumbre.

El **_objeto inteligente_** contiene el código fácil de probar que se encuentra más cercano a la lógica de la aplicación. Este código fácil de probar se relaciona con los presentadores, casos de uso, y otros.

Este patrón separa la lógica dependiente de recursos externos en un componente, módulo o clase considerado como humilde que contendrá todo el código difícil de probar reducido a funciones puntuales; por otro lado, la lógica restante independiente de recursos externos residirá en un componente, módulo o clase considerado como inteligente que contendrá el comportamiento significativo de la aplicación.

## Mapper
Patrón que establece un objeto que configura una comunicación entre dos objetos independientes. Este patrón se encuentra en el libro **Patterns of Enterprise Application Architecture**.

```mermaid
flowchart LR
 Service
 Fee
 PaymentMapper[Payment Mapper]
 PaymentPackage["Payment Package"]

 PaymentMapper --> Service
 PaymentMapper --> Fee
 PaymentMapper --> PaymentPackage
```
Este patrón permite establecer comunicaciones entre dos subsistemas sin crear dependencias directas entre ellos. Un tipo de este mapper que probablemente que hayas visto en varios proyectos es:

- Assembler Object: Es un mapeador entre el objeto de transferencia de datos (DTO) y los objetos de lógica de negocio; sin embargo, nos enfocaremos en la función central de este elemento, que es convertir un tipo a otro, ya que también se utiliza en otras partes del sistema. Es importante aclarar que aunque este tipo se llama "Assembler", muchos desarrolladores prefieren referirse a él simplemente como "Mapper".

```mermaid
classDiagram
 Mapper ..> DTO
 Mapper ..> DomainObject

 class Mapper{
   + convert(DomainObject): DTO
   + convert(DTO): DomainObject
 }
 class DTO
 class DomainObject
```

## Data Mapper
Patrón de diseño que separa la lógica de transferencia de datos entre una base de datos y una representación de datos en memoria, manteniendo ambas entidades independientes y ajenas entre sí, así como también ajenas al propio Data Mapper. Este patrón se encuentra en el libro **Patterns of Enterprise Application Architecture**.

```mermaid
classDiagram
  direction LR
    Student <.. StudentDataMapper 
    StudentDataMapper ..> DatabaseApi

    class Student{
        + firstName: String
        + lastName: String
        + major: Major
    }
    class StudentDataMapper{
        + insert()
        + update()
        + delete()
    }
    class DatabaseApi
```
Este patrón es un tipo de [Mapper](https://github.com/vanskarner/CleanMovie/wiki/Learn-Design-Patterns#mapper) que se orienta hacia la capa de datos y se encarga de realizar el mapeo entre la representación de datos en memoria y la base de datos, además de gestionar las operaciones a realizar en la base de datos.

## Repository
Patrón de diseño que establece un objeto como intermediario entre la lógica de negocio y las capas de mapeo de datos mediante el uso de una interfaz que se asemeja a una colección para acceder a los objetos de la lógica de negocio. Este patrón se encuentra en el libro **Patterns of Enterprise Application Architecture**.

```mermaid
flowchart LR
BusinessLogic[Business Logic]
Persistence[Persistence]
Repository[Repository]
DataMapper[Data Mapper]
BusinessLogic <-- Persist / Recover  --> Repository
Repository <-- Persist / Recover  --> Persistence
Repository -- Maps --> DataMapper
```

### Diferencias con Uncle Bob
Es común observar en la implementación de este patrón que se incluya una interfaz con un nombre similar a "SomeRepository". A esta interfaz, Uncle Bob la llama "Database Gateway" (por favor, note que no mencioné solo "Gateway") y proporciona la siguiente definición:

<blockquote>
<p>These gateways are polymorphic interfaces that contain methods for every create, read, update, or delete operation that can be performed by the application on the database.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture: A Craftsman’s Guide to Software Structure and Design</cite>, 2017</footer>
</blockquote>