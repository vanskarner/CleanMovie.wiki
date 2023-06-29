Los patrones de diseño se pueden definir como soluciones probadas a problemas comunes de diseño de software. Sin embargo, su utilidad va más allá, ya que también desempeñan un papel importante al transmitir la intención original de un programador a otro que retoma el trabajo en un sistema, manteniendo la coherencia y comprensión en el desarrollo del software, facilitando la colaboración entre programadores y asegurando una continuidad fluida en el proceso de desarrollo.

Se podría considerar que el recurso inicial relacionado con los patrones de diseño es el artículo llamado "Using Pattern Languages for OO Programs" (1987), presentado en el Taller de Programación Orientada a Objetos, Sistemas, Lenguajes y Aplicaciones (OOPSLA), donde se introdujeron varios patrones. Sin embargo, el recurso que realmente popularizó los patrones de diseño fue el libro 'Design Patterns: Elements of Reusable Object-Oriented Software' (1994) y en este libro se presenta 23 patrones de diseño ordenados como se muestra a continuación:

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
Otros recursos para aprender sobre patrones es el libro "Patterns of Enterprise Application Architecture" (2002) de Martin Fowler y el libro "xUnit Test Patterns: Refactoring Test Code" (2007) de Gerard Meszaros. Por ejemplo en estos libros se encuentran algunos patrones que se mencionan en el libro de Clean Architecture como:

## Humble Object
Patrón de diseño que separa el comportamiento difícil de probar (**_objeto humilde_**) del comportamiento fácil de probar (**_objeto inteligente_**), facilitando así las pruebas. 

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
Este patrón separa la lógica dependiente de recursos externos en un componente, módulo o clase considerado como humilde que contendrá todo el código difícil de probar reducido a funciones puntuales; por otro lado, la lógica restante independiente de recursos externos residirá en un componente, módulo o clase considerado como inteligente que contendrá el comportamiento significativo de la aplicación.

El **_objeto humilde_** contiene el código difícil de probar debido generalmente a su dependencia con recursos externos. Este código difícil de probar normalmente se relaciona con:

- Interacciones con servicios externos:  Llamadas a servicios externos como bases de datos, APIs web u otros sistemas.
- Dependencia de componentes externos: Librerías o frameworks.
- Acceso a recursos de hardware o sistemas operativos: Operaciones directas en el hardware o interacción con el sistema operativo.
- Código asíncrono: Si la asincronía no se maneja adecuadamente, genera incertidumbre.

El **_objeto inteligente_** contiene el código fácil de probar que se encuentra más cercano a la lógica de la aplicación. Este código fácil de probar se relaciona con los presentadores, casos de uso, y otros.

## Data Mapper
Patrón de diseño que separa la lógica de transferencia de datos entre una base de datos y una representación de datos en memoria, manteniendo ambas entidades independientes y ajenas entre sí, así como también ajenas al propio Data Mapper.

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
Este patrón se encarga de realizar el mapeo entre la representación de datos en memoria y la base de datos, además de gestionar las operaciones que se deben realizar en la base de datos. 

## Mapper
Patrón que configura una comunicación entre 2 componentes de software independientes.

```mermaid
flowchart TB
    c1-->a2
    subgraph one
    a1-->a2
    end
    subgraph two
    b1-->b2
    end
    subgraph three
    c1-->c2
    end
```

## Assembler Object
Es probable que hayas visto proyectos con clases cuyos nombres terminen con Mapper que se encargan de convertir de un formato a otro, pues esta función corresponde en realidad al Assembler Object que se describe en libro "Patterns of Enterprise Application Architecture" (2002). El nombre de la clase podria ser mejor Assembler pero los desarrolladores prefirieron usar el terminó mapper.

