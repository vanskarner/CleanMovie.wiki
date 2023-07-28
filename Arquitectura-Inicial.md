<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Initial-Architecture'>English</a>
</div>
<br>

La [Arquitectura Limpia](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html), presentada por el Tío Bob en el año 2012, es una forma de concebir la arquitectura de un sistema desde una perspectiva basada en capas horizontales, donde una capa horizontal representa a un área del software.

Entonces, a partir de esa única publicación, podemos realizar una primera definición sobre arquitectura:

> La arquitectura es la separación de preocupaciones en capas que siguen la regla de dependencia para garantizar que el sistema sea independiente de los detalles e intrínsecamente comprobable.

Si bien la definición no está mal, se piensa en la arquitectura de un sistema como un conjunto de capas que están superpuestas. Sin embargo, más adelante veremos que se puede pensar mejor en la arquitectura como un conjunto de componentes.

A continuación, se muestran las ideas que se desprenden y que se pueden desarrollar a partir de esa publicación, todo de forma simplificada y práctica.

| [El Inicio](https://github.com/vanskarner/CleanMovie/wiki/El-inicio) | [Flujo de Datos](https://github.com/vanskarner/CleanMovie/wiki/Flujo-de-Datos) | 
| --- | --- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/3a19a632-beba-4d0a-b412-b3e4374c994f" alt="El inicio" style="display: block; margin: auto;"></p> | <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/2f354ecd-a9fc-4612-8d0b-17e09f6b8518" alt="Flujo de datos" style="display: block; margin: auto;"></p> | <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/ce815a2f-e57c-40c4-b14e-7d9e2f0148fb" alt="Layers" style="display: block; margin: auto;"></p> | <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/262b575c-863d-4761-8fea-da98a29a9fa4" alt="Boundaries" style="display: block; margin: auto;"></p> | 
| Se aborda la idea central de la arquitectura limpia inicial, se habla de cada capa y se muestra un diagrama de clases que sigue la regla de dependencia. | Se explica brevemente el flujo de datos en un arquitectura. |

| [Capas Representativas](https://github.com/vanskarner/CleanMovie/wiki/Capas-Representativas) | [Límites](https://github.com/vanskarner/CleanMovie/wiki/L%C3%ADmites) |
| --- |--- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/ce815a2f-e57c-40c4-b14e-7d9e2f0148fb" alt="Layers" style="display: block; margin: auto;"></p> | <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/36f6b381-0311-4d8d-8ea6-ceeca167f01e" alt="Crossing Boundaries" style="display: block; margin: auto;"></p> |
| Las capas horizontales se pueden agrupar en otras capas horizontales más representativas. | Se habla de límites en una arquitectura y cómo cruzarlos |