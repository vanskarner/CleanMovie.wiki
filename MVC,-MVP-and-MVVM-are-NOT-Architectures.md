Es común confundir a MVC, MVP y MVVM como arquitecturas de software en lugar de patrones de diseño, tanto en el desarrollo móvil como en el desarrollo web. Por lo tanto, es importante destacar que estos patrones no definen una arquitectura completa, sino que son solo una parte dentro de la arquitectura de un software.

El siguiente diagrama es una representación simplificada de los patrones mas comúnmente usados:

![MCV-MVP-MVVM](https://user-images.githubusercontent.com/39975255/234143628-43543e3f-8f13-489d-a718-90d107ebeb12.png)

## Razones de la confusión
Estas son posiblemente las principales razones por las cuales MVC, MVP y MVVM son denominados y considerados erróneamente como arquitecturas:

### Terminología ambigua
La terminología utilizada en el desarrollo de software puede ser confusa y ambigua. A veces, los términos "patrón de diseño" y "arquitectura" se utilizan indistintamente, lo que puede llevar a una interpretación errónea para algunos lectores. Por ejemplo, en los blogs de algunos de los expertos en el campo de desarrollo de software, podemos encontrar lo siguiente:

<blockquote><p>MVP is an architecture that first appeared in IBM and more visibly at Taligent during the 1990's.</p><footer>- Martin Fowler,<cite><a href="https://martinfowler.com/eaaDev/uiArchs.html"> GUI Architectures</a></cite>, 2006</footer></blockquote>

<blockquote><p>It is this layer, for example, that will wholly contain the MVC architecture of a GUI.</p><footer>- Robert C. Martin (Uncle Bob), <cite><a href="https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html">The Clean Architecture</a></cite>,2012</footer></blockquote>

Si nos enfocamos únicamente en los fragmentos "MVP is an architecture" y "the MVC architecture" de ambas citas, se podría concluir de manera anticipada que los autores se refieren a MVP y MVC como una arquitectura, después de todo. No obstante, es fundamental considerar la idea completa, ya que tanto Martin Fowler como Uncle Bob hacen referencia a la arquitectura de una GUI (Graphical User Interface), que constituye un enfoque estructurado para organizar y presentar información en relación con la GUI, representando tan solo una parte del sistema.

### Similitudes en la estructura
MVC, MVP y MVVM comparten ciertas características con la "Arquitectura Limpia", como la separación de responsabilidades y la organización de componentes, lo cual brinda una guía para estructurar el código en aplicaciones. Estas similitudes pueden llevar a creer erróneamente que estos patrones constituyen una arquitectura completa por sí solos.

# MVC, MVP y MVVM son patrones
En general, podemos considerar a MVC, MVP y MVVM como patrones de diseño utilizados para estructurar y organizar la lógica de presentación y la interacción con los datos en una aplicación. Estos patrones están particularmente relacionados con la capa de presentación.

A continuación, veamos qué nos dicen los propios creadores sobre sus aportes:

| MVC | MVP | MVVM |
| --- | --- | --- |
|<blockquote><p>I created the Model-View-Controller pattern as an obvious solution to the general problem of giving users control over their information as seen from multiple perspectives.</p><footer>- Trygve M. H. Reenskaug, <cite><a href="https://folk.universitetetioslo.no/trygver/">MVC: Model-View-Controller</a></cite></footer></blockquote>|<blockquote><p>For these reasons, we believe the MVP programming model is a fundamental design pattern for applications development.</p><footer>- Mike Potel, <cite><a href="http://www.wildcrest.com/Potel/Portfolio/mvp.pdf">MVP: Model-View-Presenter The Taligent Programming Model for C++ and Java</a></cite>, 1996</footer></blockquote>|<blockquote><p>Once you've grokked the Model/View/ViewModel pattern any UI problem is quickly stated in its terms.</p><footer>- John Gossman, <cite><a href="https://learn.microsoft.com/en-us/archive/blogs/johngossman/introduction-to-modelviewviewmodel-pattern-for-building-wpf-apps">Introduction to Model/View/ViewModel pattern for building WPF apps</a></cite>, 2005</footer></blockquote>|

# Arquitectura
En base a las siguientes ideas define con tus propias palabras, que es una arquitectura:
La arquitectura de un sistema de software es la forma en la que se divide en componentes, su disposición y la comunicación entre ellos.
Una arquitectura traza limites a los elementos de software, restringiendo el saber la existencia de unos de otros.
La arquitectura de un sistema está definida por un conjunto de componentes de software y los límites que los separan. 
La arquitectura de su sistema debe ser lo más ignorante posible sobre cómo se entregará las salidas.

, que apuntan a facilitar el desarrollo, implementación, operación y mantenimiento. El objetivo final es minimizar el costo de vida útil del sistema y maximizar la productividad del programador.



