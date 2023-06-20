Es probable que te hayas encontrado con publicaciones en la red con títulos similares a estos:

> "El Único Camino a Seguir..."

> "El Camino verdadero..."

> "La Verdadera forma..."

> "La Forma Real..."

Sin embargo, considero que no existe una única forma de hacer las cosas, ya que estas dependen de muchos factores a la hora de llevar a cabo un proyecto. Algunos de estos factores pueden ser:

* Tamaño del equipo de desarrollo
* Nivel del equipo de desarrollo
* Complejidad de la solución
* Tiempo 
* Presupuesto
* Contexto

Así que básicamente, debemos adaptarnos a la situación. Lo importante es tener en cuenta los principios y conceptos centrales de una arquitectura limpia con el objetivo de minimizar el impacto ante los cambios y así buscar la mejora en lugar de la perfección, ya que esta última no existe.

# Variaciones
El código de ambas ramas de este repositorio puede variar o hacerse totalmente diferente. Veamos algunas formas de hacer las cosas de manera diferente:

- Componentes diferentes: En muchos de los ejemplos mostrados en esta guía, habrán notado el uso del componente presentación, sin embargo, esto no necesariamente debe ser así, podrías tener diferentes componentes ligados a este propósito. Por ejemplo, en vez de tener un componente presentación en tu arquitectura, podrías haber un componente llamado WebPresentation y AppPresentation, o si únicamente existe una versión web compuesta por algunas vistas, podrías nombrar estos componentes como tales vistas. Por lo tanto, la decisión de crear componentes también debe responder a tu necesidad actual.

- Variaciones en la implementación del código: El código de ambas ramas del proyecto puede ser implementado de diferente manera. Por ejemplo, algunos de estos cambios pueden ser:
  - Cambiar el mapper estático por una interface genérica con el método `convert()` y tener diferentes implementaciones de la misma de acuerdo a la necesidad.
  - Cambiar la forma en la que se manejan los errores, en vez de que los errores dependan de RuntimeException, se podría crear una clase llamada Fail para que dependan de ella. De esta manera, podríamos manejar los errores inesperados de forma diferente a los errores esperados y comunes en nuestro código.
  - Podrías omitir la interfaz MovieServices y exponer los servicios mostrando directamente los casos de uso. Aunque, el problema es que el consumidor tendría que conocer cada caso de uso del componente; por lo tanto, resulta más fácil y práctico tener un único punto de entrada que liste todos los servicios del componente en lugar de mostrar y conocer a cada caso de uso.
  - En vez de tener 2 repositorios para los casos de uso, se podría utilizar un único repositorio con todas las operaciones donde su implementación aun usaría estos 2 repositorios para su funcionamiento. De hecho el nombre de esa único repositorio a usar por los casos de uso podría llamarse MovieRepository, y las otras interfaces podrían renombrarse como MovieLocalDataSource y MovieRemoteDataSource.

- Variación en los elementos de configuración: Los elementos de configuración se relacionan con el componente Main y pueden variar según su necesidad, por lo que pueden tener diferentes disposiciones.

Llegados a este punto, quiero dar a entender que la implementación puede variar y no representar un problema. Algunas implementaciones serán mejores que otras, y algunas solo serán mejoras en un contexto específico. 

Por lo tanto, es importante tener en cuenta que cualquier cambio o variación que se realice debe considerar los conceptos principales relacionados con la arquitectura limpia. Algunos de estos conceptos se encuentran en la sección "Desglose de la Arquitectura Limpia".

Llegados a este punto, quiero dar a entender que la implementación puede variar y no representar un problema. Algunas implementaciones serán mejores que otras, y algunas solo serán mejoras en un contexto específico. Por lo tanto, es importante tener en cuenta que cualquier cambio o variación que se realice debe considerar los conceptos principales relacionados con la arquitectura limpia, algunos de estos conceptos se encuentran en la sección "Breakdown of the Clean Architecture".