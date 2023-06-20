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
Veamos algunas formas de hacer las cosas de manera diferente:

- Componentes diferentes: En muchos de los ejemplos mostrados en esta guía, habrán notado el uso del componente presentación, sin embargo, esto no necesariamente debe ser así, podrías tener diferentes componentes ligados a este propósito. Por ejemplo, en vez de tener un componente presentación en tu arquitectura, podrías haber un componente llamado WebPresentation y AppPresentation, o si únicamente existe una versión web compuesta por algunas vistas, podrías nombrar estos componentes como tales vistas. Por lo tanto, la decisión de crear componentes también debe responder a tu necesidad actual.

- Variaciones en la implementación del código: El código de ambas ramas del proyecto puede ser implementado de diferente manera. Por ejemplo, en vez de un Mapper estático pueden emplear una interface genérica con el método `convert()` y tener diferentes implementaciones deacuerdo a su necesidad, tambien en vez de usar el manejo de errores mostrado en el proyecto pueden usar otro 