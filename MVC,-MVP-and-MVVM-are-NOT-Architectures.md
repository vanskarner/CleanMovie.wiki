<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/MVC,-MVP-y-MVVM-NO-son-Arquitecturas'>Spanish</a>
</div>
<br>

It is common to confuse MVC, MVP and MVVM as software architectures rather than design patterns in both mobile and web development. However, it is important to note that these patterns do not constitute a complete architecture on their own, but represent the detail within an individual component in a larger software architecture.

The following diagram is a simplified representation of the most commonly used patterns:

![MVC-MVP-MVVM](https://github.com/vanskarner/CleanMovie/assets/39975255/270e872e-e6d7-4ba1-9b97-80c43f84bcb4)

# Reasons for confusion
These are possibly the main reasons why MVC, MVP and MVVM are erroneously named and considered as architectures:

## Ambiguous terminology
The terminology used in software development can be confusing and ambiguous. Sometimes, the terms "design pattern" and "architecture" are used interchangeably, which can lead to misinterpretation for some readers. For example, in the blogs of some of the experts in the field of software development, we can find the following:

<blockquote><p>MVP is an architecture that first appeared in IBM and more visibly at Taligent during the 1990's.</p><footer>- Martin Fowler,<cite><a href="https://martinfowler.com/eaaDev/uiArchs.html"> GUI Architectures</a></cite>, 2006</footer></blockquote>

<blockquote><p>It is this layer, for example, that will wholly contain the MVC architecture of a GUI.</p><footer>- Robert C. Martin (Uncle Bob), <cite><a href="https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html">The Clean Architecture</a></cite>, 2012</footer></blockquote>

If we focus only on the "MVP is an architecture" and "the MVC architecture" excerpts in both quotes, one might conclude in advance that the authors are referring to MVP and MVC as an architecture after all. However, it is essential to consider the whole idea, as both Martin Fowler and Uncle Bob refer to the "architecture of a GUI" (Graphical User Interface), which is a structured approach to organizing and presenting information in relation to the GUI, representing just one part of the software system.

## Similarities in its base
MVC, MVP and MVVM share certain characteristics with the foundations of the architecture, such as the separation of responsibilities and the organization of components, representing a guide for structuring code in applications. These similarities can lead one to mistakenly believe that these patterns constitute a complete architecture on their own.

# MVC, MVP and MVVM are patterns
In general, we can consider MVC, MVP and MVVM as design patterns used to structure and organize the presentation logic and interaction with data in an application. These patterns are particularly related to the presentation layer, so they are also called presentation patterns. For example, in Martin Fowler's book **Patterns of Enterprise Application Architecture** (2002), there is a chapter called "Web Presentation Patterns" where the MVC pattern is discussed.

Next, let's see what the creators themselves have to say about their contributions:

| MVC | MVP | MVVM |
| --- | --- | --- |
|<blockquote><p>I created the Model-View-Controller pattern as an obvious solution to the general problem of giving users control over their information as seen from multiple perspectives.</p><footer>- Trygve M. H. Reenskaug, <cite><a href="https://folk.universitetetioslo.no/trygver/">MVC: Model-View-Controller</a></cite>, 1979</footer></blockquote>|<blockquote><p>For these reasons, we believe the MVP programming model is a fundamental design pattern for applications development.</p><footer>- Mike Potel, <cite><a href="http://www.wildcrest.com/Potel/Portfolio/mvp.pdf">MVP: Model-View-Presenter The Taligent Programming Model for C++ and Java</a></cite>, 1996</footer></blockquote>|<blockquote><p>Once you've grokked the Model/View/ViewModel pattern any UI problem is quickly stated in its terms.</p><footer>- John Gossman, <cite><a href="https://learn.microsoft.com/en-us/archive/blogs/johngossman/introduction-to-modelviewviewmodel-pattern-for-building-wpf-apps">Introduction to Model/View/ViewModel pattern for building WPF apps</a></cite>, 2005</footer></blockquote>|