Los patrones de diseño se pueden definir como soluciones probadas a problemas comunes de diseño de software. Sin embargo, su utilidad va más allá, ya que también desempeñan un papel importante al transmitir la intención original de un programador a otro que retoma el trabajo en un sistema, manteniendo la coherencia y comprensión en el desarrollo del software, facilitando la colaboración entre programadores y asegurando una continuidad fluida en el proceso de desarrollo.

Se podría considerar que el recurso inicial relacionado con los patrones de diseño es el artículo llamado "Using Pattern Languages for OO Programs" (1987), presentado en el Taller de Programación Orientada a Objetos, Sistemas, Lenguajes y Aplicaciones (OOPSLA), donde se introdujeron varios patrones. Sin embargo, el recurso que realmente popularizó los patrones de diseño fue el libro 'Design Patterns: Elements of Reusable Object-Oriented Software' (1994); en este libro se presenta 23 patrones de diseño ordenados como se muestra en la imagen:

```mermaid
graph TD;
    A[Design Patterns] --> B[Creational];
    A --> C[Structural];
    A --> D[Behavioral];

    B-->B1[Abstract Factory];
    B-->B2[Builder];
    B-->B3[Factory Method];
    B-->B4[Prototype];
    B-->B5[Singleton];

    C-->C1[Adapter];
    C-->C2[Bridge];
    C-->C3[Composite];
    C-->C4[Decorator];
    C-->C5[Facade];
    C-->C6[Flyweight];
    C-->C7[Proxy];

    D-->D1[Chain of Responsibility];
    D-->D2[Command];
    D-->D3[Interpreter];
    D-->D4[Iterator];
    D-->D5[Mediator];
    D-->D6[Memento];
    D-->D7[Observer];
    D-->D8[State];
    D-->D9[Strategy];
    D-->D10[Template Method];
    D-->D11[Visitor];
```
```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart LR
    markdown["`This **is** _Markdown_`"]
    newLines["`Line1Line 2Line 3`"]
    markdown --> newLines
```