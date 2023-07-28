<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Arquitectura-Inicial'>Spanish</a>
</div>
<br>

[Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html), introduced by Uncle Bob in 2012, is a way of conceiving the architecture of a system from a perspective based on horizontal layers, where a horizontal layer represents an area of the software.

So, from this single publication, we can make a first initial definition of architecture:

> The architecture is the separation of concerns into layers that follow the dependency rule to ensure that the system is detail independent and intrinsically testable.

While the definition is not bad, the architecture of a system is thought of as a set of layers that are layered on top of each other. However, we will see later that architecture can be better thought of as a set of components.

The following are the ideas that can be derived and developed from this publication, all in a simplified and practical way:

| [The Beginning](https://github.com/vanskarner/CleanMovie/wiki/The-Beginning) | [Data Flow](https://github.com/vanskarner/CleanMovie/wiki/Data-Flow) | 
| --- | --- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/3a19a632-beba-4d0a-b412-b3e4374c994f" alt="El inicio" style="display: block; margin: auto;"></p> | <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/2f354ecd-a9fc-4612-8d0b-17e09f6b8518" alt="Flujo de datos" style="display: block; margin: auto;"></p> | <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/ce815a2f-e57c-40c4-b14e-7d9e2f0148fb" alt="Layers" style="display: block; margin: auto;"></p> | <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/262b575c-863d-4761-8fea-da98a29a9fa4" alt="Boundaries" style="display: block; margin: auto;"></p> | 
| The central idea of the initial clean architecture is addressed, each layer is discussed and a class diagram that follows the dependency rule is shown. | The data flow in an architecture is briefly explained. |

| [Representative Layers](https://github.com/vanskarner/CleanMovie/wiki/Representative-Layers) | [Boundaries](https://github.com/vanskarner/CleanMovie/wiki/Boundaries) |
| --- |--- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/ce815a2f-e57c-40c4-b14e-7d9e2f0148fb" alt="Layers" style="display: block; margin: auto;"></p> | <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/36f6b381-0311-4d8d-8ea6-ceeca167f01e" alt="Crossing Boundaries" style="display: block; margin: auto;"></p> |
| Horizontal layers can be grouped into more representative horizontal layers. | There is talk of limits in an architecture and how to cross them. |