<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/MVC%2C-MVP-and-MVVM-are-NOT-Architectures'>English</a>
</div>
<br>

Es común confundir a MVC, MVP y MVVM como arquitecturas de software en lugar de patrones de diseño, tanto en el desarrollo móvil como en el desarrollo web. Sin embargo, es importante destacar que estos patrones no constituyen una arquitectura completa por sí mismos, sino que representan el detalle dentro de un componente individual en la arquitectura de un software más amplio.

El siguiente diagrama es una representación simplificada de los patrones más comúnmente utilizados:

![MVC-MVP-MVVM](https://github.com/vanskarner/CleanMovie/assets/39975255/270e872e-e6d7-4ba1-9b97-80c43f84bcb4)

# Razones de la confusión
Estas son posiblemente las principales razones por las cuales MVC, MVP y MVVM son denominados y considerados erróneamente como arquitecturas:

## Terminología ambigua
La terminología utilizada en el desarrollo de software puede ser confusa y ambigua. A veces, los términos "patrón de diseño" y "arquitectura" se utilizan indistintamente, lo que puede llevar a una interpretación errónea para algunos lectores. Por ejemplo, en los blogs de algunos de los expertos en el campo de desarrollo de software, podemos encontrar lo siguiente:

<blockquote><p>MVP es una arquitectura que apareció por primera vez en IBM y de forma más visible en Taligent durante la década de 1990.</p><footer>- Martin Fowler,<cite><a href="https://martinfowler.com/eaaDev/uiArchs.html"> GUI Architectures</a></cite>, 2006</footer></blockquote>

<blockquote><p>Es en esta capa, por ejemplo, la que contendrá íntegramente la arquitectura MVC de una GUI.</p><footer>- Robert C. Martin (Uncle Bob), <cite><a href="https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html">The Clean Architecture</a></cite>, 2012</footer></blockquote>

Si nos enfocamos únicamente en los fragmentos "MVP is an architecture" y "the MVC architecture" de ambas citas, se podría concluir de manera anticipada que los autores se refieren a MVP y MVC como una arquitectura, después de todo. No obstante, es fundamental considerar la idea completa, ya que tanto Martin Fowler como Uncle Bob hacen referencia a la "arquitectura de una GUI" (Graphical User Interface), que constituye un enfoque estructurado para organizar y presentar información en relación con la GUI, representando tan solo una parte del sistema de software.

## Similitudes en su base
MVC, MVP y MVVM comparten ciertas características con las bases de la arquitectura, como la separación de responsabilidades y la organización de componentes, representando una guía para estructurar el código en aplicaciones. Estas similitudes pueden llevar a creer erróneamente que estos patrones constituyen una arquitectura completa por sí solos.

# MVC, MVP y MVVM son patrones
En general, podemos considerar a MVC, MVP y MVVM como patrones de diseño utilizados para estructurar y organizar la lógica de presentación y la interacción con los datos en una aplicación. Estos patrones están particularmente relacionados con la capa de presentación, por lo que también son llamados patrones de presentación. Por ejemplo, en el libro de Martin Fowler titulado **Patterns of Enterprise Application Architecture** (2002), hay un capítulo llamado "Web Presentation Patterns" donde se aborda el patrón MVC.

A continuación, veamos qué nos dicen los propios creadores sobre sus aportes:

| MVC | MVP | MVVM |
| --- | --- | --- |
|<blockquote><p>Creé el patrón Modelo-Vista-Controlador como una solución obvia al problema general de dar a los usuarios el control sobre su información vista desde múltiples perspectivas.</p><footer>- Trygve M. H. Reenskaug, <cite><a href="https://folk.universitetetioslo.no/trygver/">MVC: Model-View-Controller</a></cite>, 1979</footer></blockquote>|<blockquote><p>Por estas razones, creemos que el modelo de programación MVP es un patrón de diseño fundamental para el desarrollo de aplicaciones.</p><footer>- Mike Potel, <cite><a href="http://www.wildcrest.com/Potel/Portfolio/mvp.pdf">MVP: Model-View-Presenter The Taligent Programming Model for C++ and Java</a></cite>, 1996</footer></blockquote>|<blockquote><p>Una vez comprendido el patrón Modelo/Vista/VistaModelo, cualquier problema de interfaz de usuario se puede plantear rápidamente en sus términos.</p><footer>- John Gossman, <cite><a href="https://learn.microsoft.com/en-us/archive/blogs/johngossman/introduction-to-modelviewviewmodel-pattern-for-building-wpf-apps">Introduction to Model/View/ViewModel pattern for building WPF apps</a></cite>, 2005</footer></blockquote>|