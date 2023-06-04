Es común confundir a MVC, MVP y MVVM como arquitecturas de software en lugar de patrones de diseño, tanto en el desarrollo móvil como en el desarrollo web. Por lo tanto, es importante destacar que estos patrones no definen una arquitectura completa, sino que son simplemente una parte dentro de la arquitectura de un software.

El siguiente diagrama es una representación simplificada de los patrones mas comúnmente usados:

![MCV-MVP-MVVM](https://user-images.githubusercontent.com/39975255/234143628-43543e3f-8f13-489d-a718-90d107ebeb12.png)

En general, podemos referirnos a MVC, MVP y MVVM como patrones de diseño que se utilizan para estructurar y organizar la lógica de presentación y la interacción con los datos en una aplicación. A continuación, veamos qué nos dicen los propios creadores sobre sus aportes al mundo del software:

# MVC es un patrón
Trygve M. H. Reenskaug, creador de MVC, en su página web personal de la Universidad de Oslo (Noruega), menciona:

<blockquote><p>I created the Model-View-Controller pattern as an obvious solution to the general problem of giving users control over their information as seen from multiple perspectives.</p><footer>- Trygve M. H. Reenskaug, <cite><a href="https://folk.universitetetioslo.no/trygver/">MVC: Model-View-Controller</a></cite></footer></blockquote>

Posteriormente, Trygve M. H. Reenskaug, en un documento para unas conferencias, declara lo siguiente:

<blockquote>
  <p>It is all summarized in a condensed MVC pattern language.</p>
  <footer>- Trygve M. H. Reenskaug, <cite><a href="https://folk.universitetetioslo.no/trygver/2003/javazone-jaoo/HM1A93.html">The Model-View-Controller (MVC ) Its Past and Present</a></cite>, 2003</footer>
</blockquote>

# MPV es un patrón
Mike Potel, creador de MVP, en su artículo, menciona:

<blockquote>
  <p>For these reasons, we believe the MVP programming model is a fundamental design pattern for applications development.</p>
  <footer>- Mike Potel, <cite><a href="http://www.wildcrest.com/Potel/Portfolio/mvp.pdf">MVP: Model-View-Presenter The Taligent Programming Model for C++ and Java</a></cite>, 1996</footer>
</blockquote>

# MVVM es un patrón
John Gossman, principal creador de MVVM, en el título de su artículo prácticamente lo describe como un patrón y declara:

<blockquote>
  <p>Once you've grokked the Model/View/ViewModel pattern any UI problem is quickly stated in its terms.</p>
  <footer>- John Gossman, <cite><a href="https://learn.microsoft.com/en-us/archive/blogs/johngossman/introduction-to-modelviewviewmodel-pattern-for-building-wpf-apps">Introduction to Model/View/ViewModel pattern for building WPF apps</a></cite>, 2005</footer>
</blockquote>

Microsoft aborda en detalle este patrón en el siguiente enlace (2022): https://learn.microsoft.com/en-us/dotnet/architecture/maui/mvvm

## Rastreando las posibles causas
Posiblemente una de las razones mas comunes sea una interpretación anticipada de algunas personas al leer sobre temas de software. Por ejemplo, en los blogs de algunos de los expertos en el campo de desarrollo de software, podemos encontrar lo siguiente:

<blockquote><p>MVP is an architecture that first appeared in IBM and more visibly at Taligent during the 1990's.</p><footer>- Martin Fowler,<cite><a href="https://martinfowler.com/eaaDev/uiArchs.html"> GUI Architectures</a></cite>, 2006</footer></blockquote>

<blockquote><p>It is this layer, for example, that will wholly contain the MVC architecture of a GUI.</p><footer>- Robert C. Martin (Uncle Bob), <cite><a href="https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html">The Clean Architecture</a></cite>,2012</footer></blockquote>

Si nos enfocamos únicamente en los fragmentos "MVP is an architecture" y "the MVC architecture" de ambas citas, se podría concluir de manera anticipada que los autores se refieren a MVP y MVC como una arquitectura, después de todo. No obstante, es fundamental considerar la idea completa, ya que tanto Martin Fowler como Uncle Bob hacen referencia a la arquitectura de una GUI (Graphical User Interface), que constituye un enfoque estructurado para organizar y presentar información en relación con la GUI, representando tan solo una parte del sistema.

