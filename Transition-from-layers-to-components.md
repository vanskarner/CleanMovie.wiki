Como mencioné anteriormente en el tema de [Transición](https://github.com/vanskarner/CleanMovie/wiki/Explanation-of-the-Cover-Diagram#transition), el uso de capas ayuda enormemente a comprender el propósito de cada nivel en una arquitectura. Sin embargo, resulta más significativo y representativo pensar en la arquitectura de un sistema de software como un conjunto de componentes que interactúan entre sí.

Un componente es la agrupación de clases, módulos u otros artefactos de software que tienen un propósito determinado en un sistema y que se vinculan juntos en un solo ejecutable.

# Principios de Componentes
Uncle Bob, en su libro "Clean Architecture" (2017), menciona que estos principios nos indican "cómo colocar las habitaciones en los edificios", donde el edificio representa el sistema de software y las habitaciones representan los componentes.

## Principles of Component Cohesion
Principios que determinan la asignación de clases u otros artefactos de software en un componente.

### REP: Principio de Equivalencia de Reutilización/Liberación
<blockquote>
<p>The granule of reuse is the granule of release.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture</cite>, 2017</footer>
</blockquote>

Un componente debe estar compuesto por artefactos de software que comparten un propósito y una razón significativa para estar juntos, lo que permite que se publiquen de manera conjunta.

### CCP: Principio Común de Cierre
<blockquote>
<p>Gather into components those classes that change for the same reasons and at the same times. Separate into different components those classes that change at different times and for different reasons.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture</cite>, 2017</footer>
</blockquote>

Un componente debe tener el mínimo de cambios posibles frente a un cambio de requisitos, teniendo en cuenta una estrategia de cierre. 

Este principio es una extensión de SRP, ya que se alinea con la afirmación: _"Un componente no debe tener múltiples razones para cambiar"_. Además, se relaciona con OCP, ya que se alinea con la afirmación: _"Reúne en un mismo componente aquello que esté cerrado a los mismos tipos de cambio"_.

### CRP: Principio Común de Reutilización

## Principles of Component Coupling