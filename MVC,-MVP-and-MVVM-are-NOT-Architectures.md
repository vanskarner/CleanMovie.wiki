Es común confundir a MVC, MVP y MVVM como arquitecturas de software en lugar de patrones de diseño, tanto en el desarrollo móvil como en el desarrollo web. Por lo tanto, es importante destacar que estos patrones no definen una arquitectura completa, sino que son solo una parte dentro de la arquitectura de un software.

El siguiente diagrama es una representación simplificada de los patrones mas comúnmente usados:

![mvc-mvp-mvvm](https://github.com/vanskarner/CleanMovie/assets/39975255/5ecc14ee-4207-448a-a02e-8f170bc834db)

## Razones de la confusión
Estas son posiblemente las principales razones por las cuales MVC, MVP y MVVM son denominados y considerados erróneamente como arquitecturas:

### Terminología ambigua
La terminología utilizada en el desarrollo de software puede ser confusa y ambigua. A veces, los términos "patrón de diseño" y "arquitectura" se utilizan indistintamente, lo que puede llevar a una interpretación errónea para algunos lectores. Por ejemplo, en los blogs de algunos de los expertos en el campo de desarrollo de software, podemos encontrar lo siguiente:

<blockquote><p>MVP is an architecture that first appeared in IBM and more visibly at Taligent during the 1990's.</p><footer>- Martin Fowler,<cite><a href="https://martinfowler.com/eaaDev/uiArchs.html"> GUI Architectures</a></cite>, 2006</footer></blockquote>

<blockquote><p>It is this layer, for example, that will wholly contain the MVC architecture of a GUI.</p><footer>- Robert C. Martin (Uncle Bob), <cite><a href="https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html">The Clean Architecture</a></cite>, 2012</footer></blockquote>

Si nos enfocamos únicamente en los fragmentos "MVP is an architecture" y "the MVC architecture" de ambas citas, se podría concluir de manera anticipada que los autores se refieren a MVP y MVC como una arquitectura, después de todo. No obstante, es fundamental considerar la idea completa, ya que tanto Martin Fowler como Uncle Bob hacen referencia a la "arquitectura de una GUI" (Graphical User Interface), que constituye un enfoque estructurado para organizar y presentar información en relación con la GUI, representando tan solo una parte del sistema de software.

### Similitudes en la estructura
MVC, MVP y MVVM comparten ciertas características con la bases de la arquitectura, como la separación de responsabilidades y la organización de componentes, representando una guía para estructurar el código en aplicaciones. Estas similitudes pueden llevar a creer erróneamente que estos patrones constituyen una arquitectura completa por sí solos.

# MVC, MVP y MVVM son patrones
En general, podemos considerar a MVC, MVP y MVVM como patrones de diseño utilizados para estructurar y organizar la lógica de presentación y la interacción con los datos en una aplicación. 

Estos patrones están particularmente relacionados con la capa de presentación, por lo que también son llamados patrones de presentación. Por ejemplo, en el libro de Martin Fowler titulado "Patterns of Enterprise Application Architecture" (2002), hay un capítulo llamado "Web Presentation Patterns" donde se aborda el patrón MVC.

A continuación, veamos qué nos dicen los propios creadores sobre sus aportes:

| MVC | MVP | MVVM |
| --- | --- | --- |
|<blockquote><p>I created the Model-View-Controller pattern as an obvious solution to the general problem of giving users control over their information as seen from multiple perspectives.</p><footer>- Trygve M. H. Reenskaug, <cite><a href="https://folk.universitetetioslo.no/trygver/">MVC: Model-View-Controller</a></cite></footer></blockquote>|<blockquote><p>For these reasons, we believe the MVP programming model is a fundamental design pattern for applications development.</p><footer>- Mike Potel, <cite><a href="http://www.wildcrest.com/Potel/Portfolio/mvp.pdf">MVP: Model-View-Presenter The Taligent Programming Model for C++ and Java</a></cite>, 1996</footer></blockquote>|<blockquote><p>Once you've grokked the Model/View/ViewModel pattern any UI problem is quickly stated in its terms.</p><footer>- John Gossman, <cite><a href="https://learn.microsoft.com/en-us/archive/blogs/johngossman/introduction-to-modelviewviewmodel-pattern-for-building-wpf-apps">Introduction to Model/View/ViewModel pattern for building WPF apps</a></cite>, 2005</footer></blockquote>|

# Arquitectura 
Una **arquitectura de un sistema de software** es un conjunto de componentes que interactúan entre sí a través de límites bien definidos, limitando el conocimiento de su existencia entre ellos y de cómo se entregarán las salidas. Esta arquitectura cambia a lo largo del tiempo debido a cambios en los requisitos, criterios de diseño y otros factores, por lo que representa un equilibrio constante.

| Arquitectura y MVC - MVP - MVVM  |
| :---: |
| ![image](https://github.com/vanskarner/CleanMovie/assets/39975255/72311c7b-d5ea-4357-9611-ee917729cd0f) |
| Si bien una arquitectura real puede tener mucho más que solo estos tres componentes, nos sirve para indicar que estos patrones están estrechamente relacionados con el componente de presentación y representan el detalle de solo una parte en la arquitectura. |