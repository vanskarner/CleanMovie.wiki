Es común confundir a MVC, MVP y MVVM como arquitecturas de software en lugar de patrones de diseño, tanto en el desarrollo móvil como en el desarrollo web. Por lo tanto, es importante destacar que estos patrones no definen una arquitectura completa, sino que son solo una parte dentro de la arquitectura de un software.

El siguiente diagrama es una representación simplificada de los patrones mas comúnmente usados:

![MVC-MVP-MVVM](https://github.com/vanskarner/CleanMovie/assets/39975255/270e872e-e6d7-4ba1-9b97-80c43f84bcb4)

# Razones de la confusión
Estas son posiblemente las principales razones por las cuales MVC, MVP y MVVM son denominados y considerados erróneamente como arquitecturas:

## Terminología ambigua
La terminología utilizada en el desarrollo de software puede ser confusa y ambigua. A veces, los términos "patrón de diseño" y "arquitectura" se utilizan indistintamente, lo que puede llevar a una interpretación errónea para algunos lectores. Por ejemplo, en los blogs de algunos de los expertos en el campo de desarrollo de software, podemos encontrar lo siguiente:

<blockquote><p>MVP is an architecture that first appeared in IBM and more visibly at Taligent during the 1990's.</p><footer>- Martin Fowler,<cite><a href="https://martinfowler.com/eaaDev/uiArchs.html"> GUI Architectures</a></cite>, 2006</footer></blockquote>

<blockquote><p>It is this layer, for example, that will wholly contain the MVC architecture of a GUI.</p><footer>- Robert C. Martin (Uncle Bob), <cite><a href="https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html">The Clean Architecture</a></cite>, 2012</footer></blockquote>

Si nos enfocamos únicamente en los fragmentos "MVP is an architecture" y "the MVC architecture" de ambas citas, se podría concluir de manera anticipada que los autores se refieren a MVP y MVC como una arquitectura, después de todo. No obstante, es fundamental considerar la idea completa, ya que tanto Martin Fowler como Uncle Bob hacen referencia a la "arquitectura de una GUI" (Graphical User Interface), que constituye un enfoque estructurado para organizar y presentar información en relación con la GUI, representando tan solo una parte del sistema de software.

## Similitudes en su base
MVC, MVP y MVVM comparten ciertas características con las bases de la arquitectura, como la separación de responsabilidades y la organización de componentes, representando una guía para estructurar el código en aplicaciones. Estas similitudes pueden llevar a creer erróneamente que estos patrones constituyen una arquitectura completa por sí solos.

# MVC, MVP y MVVM son patrones
En general, podemos considerar a MVC, MVP y MVVM como patrones de diseño utilizados para estructurar y organizar la lógica de presentación y la interacción con los datos en una aplicación. 

Estos patrones están particularmente relacionados con la capa de presentación, por lo que también son llamados patrones de presentación. Por ejemplo, en el libro de Martin Fowler titulado **Patterns of Enterprise Application Architecture** (2002), hay un capítulo llamado "Web Presentation Patterns" donde se aborda el patrón MVC.

A continuación, veamos qué nos dicen los propios creadores sobre sus aportes:

| MVC | MVP | MVVM |
| --- | --- | --- |
|<blockquote><p>I created the Model-View-Controller pattern as an obvious solution to the general problem of giving users control over their information as seen from multiple perspectives.</p><footer>- Trygve M. H. Reenskaug, <cite><a href="https://folk.universitetetioslo.no/trygver/">MVC: Model-View-Controller</a></cite>, 1979</footer></blockquote>|<blockquote><p>For these reasons, we believe the MVP programming model is a fundamental design pattern for applications development.</p><footer>- Mike Potel, <cite><a href="http://www.wildcrest.com/Potel/Portfolio/mvp.pdf">MVP: Model-View-Presenter The Taligent Programming Model for C++ and Java</a></cite>, 1996</footer></blockquote>|<blockquote><p>Once you've grokked the Model/View/ViewModel pattern any UI problem is quickly stated in its terms.</p><footer>- John Gossman, <cite><a href="https://learn.microsoft.com/en-us/archive/blogs/johngossman/introduction-to-modelviewviewmodel-pattern-for-building-wpf-apps">Introduction to Model/View/ViewModel pattern for building WPF apps</a></cite>, 2005</footer></blockquote>|

# Arquitectura 
La arquitectura de un sistema de software es la forma que se le da a un sistema dividido en componentes, especificando su disposición e interacción entre estos componentes. Esta arquitectura no es rígida y cambia a lo largo del tiempo debido a cambios en los requisitos, criterios de diseño y otras circunstancias, por lo que representa un equilibrio constante.

## Aspectos de una arquitectura
- Soporta el ciclo de vida del sistema y apunta a facilitar sus fases de desarrollo, despliegue, operación y mantenimiento.
- Guarda poca relación con el funcionamiento del sistema, solo a un nivel pasivo y cosmético.

| Desarrollo | Despliegue | Operación | Mantenimiento |
| --- | --- | --- | --- |
| | | |


## Relación con el ciclo de vida del sistema
- Un arquitectura facilita el desarrollo:
  Porque aplica la descomposición del sistema en componentes que asegura una vida larga y saludable para el sistema y permite a los equipos formados trabajarlos de forma independiente.

- Un arquitectura facilita el despliegue:
  - Una arquitectura considera los desafíos del despliegue desde la etapa inicial: La elección de un alto nivel de despliegue sin haber considerado previamente todos los aspectos puede resultar en un despropósito.
  - Una arquitectura facilita el despliegue inmediato: La arquitectura no depende de los archivos de configuración ni tampoco de la organización de directorios o archivos. 

- Un arquitectura facilita el operación:
  - La operación se puede analizar desde 2 perspectivas:
    - Una arquitectura tiene poca relación con el rendimiento de la operación: La optimización del rendimiento es un detalle que pueden permitirse los componentes bien aislados, agregando más hardware y cambiando entre las distintas estrategias de despliegue a medida que cambie las necesidades operativas del sistema.
    - Una arquitectura se relaciona más con el esfuerzo cognitivo: Entender lo que hace el sistema es parte crítica a nivel de operación e implica destacar casos de uso, funciones y comportamientos clave, visibles para los desarrolladores.

- Un arquitectura facilita el mantenimiento:
  - Al separar el sistema en componentes y aislar esos componentes a través de interfaces estables se mitiga el riesgo de romper algo al agregar funcionalidades o reparar defectos.
-------------------
----
Desarrollo:
- Descomposición del sistema en componentes: Asegura una vida larga y saludable para el sistema y permite a los equipos formados trabajarlos de forma independiente.
Despliegue:
- Considerar los desafíos del despliegue desde la etapa inicial: La consideración de la estrategia de despliegue desde el inicio del desarrollo es crucial para evitar complicaciones futuras.
- Despliegue inmediato del sistema: La arquitectura no depende de los archivos de configuración ni tampoco de la organización de directorios o archivos.
- Operación:
  - Revelar la operación: Resaltar y enfocarse en los casos de uso, las funciones y los comportamientos esenciales del sistema, considerándolos como elementos fundamentales y visibles para los desarrolladores.
  - Mantener los componentes aislados de los detalles del funcionamiento operativo del sistema
- Los componentes son ajenos al funcionamiento operativo del sistema: Los componentes bien aislados y que no asumen los medios de comunicación les permite durante su operación cambiar entre las distintas estrategias de despliegue.
Mantenimiento:
Al separar el sistema en componentes y aislar esos componentes a través de interfaces estables se mitiga el riesgo de romper algo al agregar funcionalidades o reparar defectos.



## Ejemplo
El siguiente ejemplo es una representación simplificada de un pequeño sistema para el departamento de cobranzas:

```mermaid
flowchart TB
    WebPresentation -.-> Acreedor
    Acreedor -.-> Cartera
    Cartera -.-> Deuda
    Deuda -.-> Deudor
    Deuda -.-> Producto
    Deuda -.-> Actividad
    Cartera -.-> Cobranza
    Cobranza -.-> Actividad

    WebPresentation["«component»
    Web Page"]
    Acreedor["«component»
    Creditor"]
    Cartera["«component»
    Portfolio"]
    Deuda["«component»
    Debt"]
    Deudor["«component»
    Debtor"]
    Actividad["«component»
    Activity"]
    Cobranza["«component»
    Collection"]
    Producto["«component»
    Product"]
```
### Estrategia de despliegue
Si bien el ejemplo anterior demuestra un predominio de la lógica de negocio, puede cambiar con el tiempo e incluir muchos más cosas. Además, no siempre se tienen claros los objetivos para comenzar de ese modo.

| A nivel de fuente | A nivel de implementación | A nivel de servicios |
| :---: | :---: | :---: |
| imagen | A nivel de implementación | A nivel de servicios |


, la realidad es otra y nos enfrentamos a diferentes circunstancias.

- el desacoplamiento que hicimos por el bien de los casos de uso también ayuda con las operaciones
-Siempre que las capas y los casos de uso estén desacoplados, la arquitectura del sistema admitirá la organización de los equipos, independientemente de si están organizados como equipos de funciones, equipos de componentes, equipos de capas o alguna otra variación.
-El desacoplamiento de los casos de uso y las capas también ofrece un alto grado de flexibilidad en la implementación 
- problemas de desarrollo, implementación y operación
- Una buena arquitectura permitirá que un sistema pase de monolito, luego crezca hasta convertirse en un conjunto de unidades implementables de forma independiente y finalmente a microservicios, como tambien la arquitectura permitira la reversión hasta el nivel de monolito.
- La arquitectura permite que las implementaciones grandes puedan usar un modo, mientras que las implementaciones pequeñas pueden usar otro.

### Predominio del concepto de negocio
Esta arquitectura enfatiza globalmente su propósito, cualquier desarrollador sabe la finalidad de ese sistema con solo ver sus componentes.
El hecho de que el sistema se entregue en la web usando algunos de los patrones vistos anteriormente es un detalle, ya que su arquitectura no se orientado a satisfacerlo.
La arquitectura no se ve influida por cómo se entregue el sistema
Para hacerlo viable es necesario desarrollar una estrategia para evitar 
Este componentes bien aislados se pueden asignar a equipos para que lo puedan trabajar de forma independiente.
Esta arquitectura admite la organización de equipo de componentes.