Utilicemos el siguiente diagrama como punto de partida para comprender los temas posteriores:

![exampleUML](https://github.com/vanskarner/CleanMovie/assets/39975255/44648a59-6690-4171-9f29-56386266d346)

# Domain
El dominio representa el conocimiento y la expertise del negocio en sí mismo, independientemente de cualquier tecnología o infraestructura externa.

|Example|
|:---:|
|![DomainUML](https://github.com/vanskarner/CleanMovie/assets/39975255/7061706e-91b4-46f2-9d97-6abd7c19e476)|
|El dominio representa las reglas de negocio de la aplicación y las de la empresa. Para acceder a la funcionalidad del caso de uso, se realiza a través de la interface de servicios, lo cual es una mejor forma en vez de llamar directamente al caso de uso.|

Existen 2 tipos de reglas de negocio:

## Business Entities
Representa las reglas de negocio generales, críticas o independientes de la aplicación, que existirían incluso si no hubiera un sistema para automatizarlas. Contiene un conjunto pequeño de reglas comerciales importantes que operan en datos críticos y se enfoca exclusivamente en el aspecto de negocio.

|Example|
|:---:|
|![BusinessObject](https://github.com/vanskarner/CleanMovie/assets/39975255/849a62be-f3cd-45ae-8352-24eb2af7bf2c)|
|La clase Préstamo es una entidad de negocio que define los atributos como el monto prestado, la tasa de interés y el plazo en meses. Estos atributos son utilizados para el método `calculateInterest()`, por lo tanto la entidad expone comportamiento. Puede recibir el nombre de Business Object (BO) o Business Entity (BE), y por lo tanto puede denominarse **LoanBO** o **LoanBE**.|

## Use Cases
Representa las reglas de negocio específicas de la aplicación y describen la forma en que se usa un sistema automatizado. Los casos de uso no se refieren a la apariencia del sistema desde la perspectiva del usuario, sino que especifican cómo interactúan los usuarios con las Business Entities involucradas en el sistema

|Example|
|:---:|
|![UseCase](https://github.com/vanskarner/CleanMovie/assets/39975255/2fee830e-4770-4fde-8aff-65d568f7d736)|
|Un caso de uso especifica las entradas necesarias, la salida que devolverá al consumidor y los pasos de procesamiento necesario para producir esa salida; posteriormente, esto se convertirá en un elemento de software llamado **LoginUseCase** o **LoginInteractor**. Un caso de uso no siempre utiliza las Business Entities, solo cuando las políticas lo requieran.|

En los casos de uso para solicitar y responder, se deben tener en cuenta los siguientes puntos:

* Es irrelevante la forma en que los datos entran y salen del sistema. 
* Utilizan estructuras de datos simples para sus entradas y devuelven estructuras de datos simples como salidas
* Las estructuras de datos que se utilizan no deben depender de nada, es decir, no deben tener referencias a otros objetos ni a Business Entities.

# Interface adapters
Aquí residen los patrones MVC, MVP y MVVM, también están presentes los adaptadores para transformar datos al formato mas conveniente.

|Example|
|:---:|
|![InterfaceAdaptersUMLpng](https://github.com/vanskarner/CleanMovie/assets/39975255/3c117348-7360-4daa-a850-9451e44f80af)|
|Aquí podemos observar el clásico patrón MVP. Además, delegamos la responsabilidad del formateo de los datos a la clase llamada Mapper, la cual es un adaptador y será utilizada por el Presenter.|

# Technical Infrastructure
Representa el detalle y se componen de frameworks, librerías y herramientas.

|Example|
|:---:|
|![TI_UML](https://github.com/vanskarner/CleanMovie/assets/39975255/c55a7a06-9564-4d1f-b03e-63c7c34311e7)|
|Un CustomView puede ser una Activity, Fragment u otro tipo. Por otro lado, un CustomRepository podría hacer uso de los métodos proporcionados por RoomDatabase. En este ejemplo, ambos elementos forman parte del framework de Android.|