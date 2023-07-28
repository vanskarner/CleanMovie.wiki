<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Updated-Architecture'>English</a>
</div>
<br>

Ver la arquitectura de un sistema de software como capas no es una forma significativa a nivel arquitectónico, se queda corto. Eso es justamente lo que trata de especificar una parte , bajo mi perspectiva, el libro **Clean Architecture: A Craftsman’s Guide to Software Structure and Design** (2017).

Esto no quiere decir que todo lo anterior esté mal, de hecho, todo lo demás se mantiene y sirve como base para todos los temas posteriores. La intención es cambiar la forma de cómo ver la arquitectura de un sistema de software, además de tratar otros conceptos que no se tratan directamente en la arquitectura limpia original.

Entonces para abordar este tema se presenta los siguientes conceptos:

| [Transición](https://github.com/vanskarner/CleanMovie/wiki/Transici%C3%B3n) | [El Significado de Arquitectura](https://github.com/vanskarner/CleanMovie/wiki/El-Significado-de-Arquitectura) |
| --- | --- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/d7055fa8-f14e-4445-890a-d242940b94e4" alt="Transition" style="display: block; margin: auto;"></p> | <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/32e0b6ea-389b-4b0c-b761-5d67d48202c9" alt="System Division and Deployment Strategy Independent" style="display: block; margin: auto;"></p> |
| En vez de un enfoque basado en capas adopta un enfoque basado en componentes | Se presenta una definición más adecuada de lo que significa arquitectura, además de cómo pensar sobre la división de un sistema y cómo esta arquitectura no se limita a una estrategia de despliegue. |


| [Desacoplamiento de Código](https://github.com/vanskarner/CleanMovie/wiki/Desacoplamiento-de-C%C3%B3digo) |
| --- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/7a84a011-cbb0-4b8c-8acb-ce81c44c11dc" alt="Code Decoupling" style="display: block; margin: auto;"></p> |
| Conoce cómo separar las distintas partes del código para que trabajen de manera independiente y no estén fuertemente interconectadas |

| [Componente Main como complemento](https://github.com/vanskarner/CleanMovie/wiki/Componente-Main) | [Pruebas](https://github.com/vanskarner/CleanMovie/wiki/Pruebas)|
| --- | --- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/46a16878-e807-496d-8158-95fb1e6713e2" alt="Main Component" style="display: block; margin: auto;"></p> | <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/4bbe8a10-66a6-489b-91a7-9dfae047a39f" alt="Testing" style="display: block; margin: auto;"></p> |
| Si los cambios en los archivos o elementos de configuración afectan a la arquitectura de tu sistema, lo estás haciendo mal. | Aquí se enfatiza que las pruebas también son otros componentes que siguen la regla de dependencia. Además, se describe los tipos de pruebas y se habla un poco de TDD. |
