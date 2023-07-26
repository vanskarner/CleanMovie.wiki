<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Arquitectura-Actualizada'>Spanish</a>
</div>
<br>

Viewing the architecture of a software system as layers is not a meaningful way at the architectural level, it is an understatement. That is just what a part of , in my view, the book **Clean Architecture: A Craftsman's Guide to Software Structure and Design** (2017) tries to specify.

This is not to say that all of the above is wrong, in fact, everything else is retained and serves as the basis for all subsequent topics. The intention is to change the way we look at the architecture of a software system, as well as to address other concepts that are not directly addressed in the original clean architecture.

In order to address this topic, the following concepts are presented:

| [Transition](https://github.com/vanskarner/CleanMovie/wiki/Transition) | [The Meaning of Architecture](https://github.com/vanskarner/CleanMovie/wiki/The-Meaning-of-Architecture) |
| --- | --- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/d7055fa8-f14e-4445-890a-d242940b94e4" alt="Transition" style="display: block; margin: auto;"></p> | <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/32e0b6ea-389b-4b0c-b761-5d67d48202c9" alt="System Division and Deployment Strategy Independent" style="display: block; margin: auto;"></p> |
| Instead of a layer-based approach, it adopts a component-based approach. | A more adequate definition of what architecture means is presented, as well as how to think about the division of a system and how this architecture is not limited to a deployment strategy. |

| [Code Decoupling](https://github.com/vanskarner/CleanMovie/wiki/The-Code-Decoupling) |
| --- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/7a84a011-cbb0-4b8c-8acb-ce81c44c11dc" alt="Code Decoupling" style="display: block; margin: auto;"></p> |
| Learn how to separate the different parts of the code so that they work independently and are not strongly interconnected. |

| [Main Component as Plugin](https://github.com/vanskarner/CleanMovie/wiki/Main-Component) | [Testing](https://github.com/vanskarner/CleanMovie/wiki/Testing)|
| --- | --- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/46a16878-e807-496d-8158-95fb1e6713e2" alt="Main Component" style="display: block; margin: auto;"></p> | <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/4bbe8a10-66a6-489b-91a7-9dfae047a39f" alt="Testing" style="display: block; margin: auto;"></p> |
| If changes to files or configuration items affect your system architecture, you are doing it wrong. | Here it is emphasized that tests are also other components that follow the dependency rule. In addition, we describe the types of tests and talk a little about TDD. |