Utilicemos el siguiente diagrama como punto de partida para comprender los temas posteriores:

![exampleUML](https://github.com/vanskarner/CleanMovie/assets/39975255/44648a59-6690-4171-9f29-56386266d346)

# Enterprise Business Rules
Contiene las reglas de negocio generales, críticas o independientes de la aplicación, que existirían incluso si no hubiera un sistema para automatizarlas. Estas reglas son representadas por "Entidades", las cuales contienen un conjunto pequeño de reglas comerciales importantes que operan en datos críticos, y se centran exclusivamente en el aspecto de negocio.

| Example |
| :---: |
| ![Enteprise Business Rules](https://github.com/vanskarner/CleanMovie/assets/39975255/5372c2e5-b5a1-4f7a-af3f-77eb1c301f9c) ![BusinessObject](https://github.com/vanskarner/CleanMovie/assets/39975255/849a62be-f3cd-45ae-8352-24eb2af7bf2c) |
| La clase Préstamo es una entidad de negocio que define los atributos como el monto prestado, la tasa de interés y el plazo en meses. Estos atributos son utilizados para el método `calculateInterest()`, por lo tanto la entidad expone comportamiento. Puede recibir el nombre de Business Object (BO) o Business Entity (BE), por consiguiente, la clase puede llamarse **LoanBO** o **LoanBE**. |

# Application Business Rules
Contiene las reglas de negocio específicas de la aplicación que describe cómo se utiliza un sistema automatizado. Estas reglas están representadas por "Casos de Uso" o también conocidos como "Interactores" y especifican cómo los usuarios interactúan con los objetos de negocio y el sistema, sin centrarse en la apariencia del sistema o en detalles específicos.

Se propone que, para acceder a la funcionalidad de los casos de uso, se realice a través de una interfaz de servicio. Esta interfaz reúne la funcionalidad de todos los casos de uso y representa una forma más conveniente en lugar de llamar directamente a cada caso de uso.

| Example |
| :---: |
| ![ApplicationBussinessRules](https://github.com/vanskarner/CleanMovie/assets/39975255/af410fb3-e2bc-45f6-b638-cbbcfb6b7c01) ![UseCase](https://github.com/vanskarner/CleanMovie/assets/39975255/2fee830e-4770-4fde-8aff-65d568f7d736) |
| Un caso de uso especifica las entradas necesarias, la salida que devolverá al consumidor y los pasos de procesamiento necesario para producir esa salida; posteriormente, esto posiblemente se convertirá en una clase llamado **LoginUseCase** o **LoginInteractor**. Un caso de uso no siempre utiliza los objetos de negocio, solo cuando las políticas lo requieran. |

## Aspectos sobre cómo solicitar y responder

* Es irrelevante la forma en que los datos entran y salen del sistema. 
* Utilizan estructuras de datos simples para sus entradas y devuelven estructuras de datos simples como salidas
* Las estructuras de datos que se utilizan no deben depender de algo que viole la regla de dependencia, como por ejemplo, dependencias hacia Objetos de Negocio.

## Similitudes con el dominio
Las reglas de negocio de la aplicación y las reglas de negocio de la empresa integran lo que se conoce como "Dominio" en el sentido de que representan la lógica de negocio, así lo expone Martin Fowler y Eric Evans:

<blockquote>
<p>The remaining piece is the domain logic, also referred to as business logic.</p>
<footer>- Martin Fowler, <cite>Patterns of Enterprise Application Architecture</cite>, 2002</footer>
</blockquote>

<blockquote>
<p>The design and implementation of business logic constitute the domain layer</p>
<footer>- Eric Evans, <cite>Domain-Driven Design: Tackling Complexity in the Heart of Software</cite>, 2003</footer>
</blockquote>

# Interface Adapters
Aquí residen los patrones MVC, MVP y MVVM, también están presentes los adaptadores para transformar datos al formato más conveniente.

| Example |
| --- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/3c117348-7360-4daa-a850-9451e44f80af" alt="Interface Adapters" style="display: block; margin: auto;"></p> |
| Aquí podemos observar el patrón MVP. Además, delegamos la responsabilidad de convertir de un formato a otro a la clase [Mapper](https://github.com/vanskarner/CleanMovie/wiki/Learn-Design-Patterns#assembler-object). |

# Technical Infrastructure
Representa el detalle y se componen de frameworks, librerías y herramientas.

| Example |
| --- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/c55a7a06-9564-4d1f-b03e-63c7c34311e7" alt="Technical Infrastructure" style="display: block; margin: auto;"></p> |
| Por ejemplo, si estamos en Android, un CustomView puede ser una Activity, un Fragment o cualquier otro tipo de vista personalizada, mientras que CustomRepository puede tener dependencias hacia RoomDatabase. |