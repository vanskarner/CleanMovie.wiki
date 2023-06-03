En mi experiencia, he observado que con frecuencia se produce confusión al tratar a MVC, MVP y MVVM como arquitecturas de software en lugar de patrones de diseño. Lo he visto tanto en el desarrollo móvil como en el desarrollo web. Es importante destacar que estos patrones no definen una arquitectura completa, sino solo son una parte en la arquitectura de un software.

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

Posiblemente una de las razones mas comunes sea una interpretación anticipada de los lectores al leer sobre temas de arquitectura. Por ejemplo, en los blogs de algunos de los expertos en el campo de desarrollo de software, podemos encontrar lo siguiente:

https://martinfowler.com/eaaDev/uiArchs.html#Model-view-presentermvp
### Descripción de MVC como arquitectura en The Clean Architecture
Humildemente creo que una de las razones que llevó a muchas personas a llamar _"Arquitectura"_ a estos patrones fue la siguiente línea en el tema de los **Adaptadores de Interfaz**

<blockquote><p>It is this layer, for example, that will wholly contain the MVC architecture of a GUI.</p><footer>- Robert C. Martin (Uncle Bob), <cite><a href="https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html">The Clean Architecture</a></cite></footer></blockquote>

Si nos enfocamos únicamente en el fragmento 'the MVC architecture', se podría concluir de manera anticipada que el autor se refiere a MVC como una arquitectura al final de cuentas. Sin embargo, es fundamental considerar la idea completa, es decir, 'the MVC architecture of a GUI', para comprender que se refiere a un enfoque estructurado para organizar y entregar información en relación a la interfaz gráfica de usuario. Dentro del ámbito de la arquitectura de un sistema, esto representa simplemente solo el detalle especifico de una parte del sistema que funciona como un mecanismo de entrega.

Personalmente, pienso que hubiera sido mejor haber elegido otra forma de describir esa parte para evitar generar ambigüedad.