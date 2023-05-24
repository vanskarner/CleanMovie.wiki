Utilicemos el siguiente diagrama como punto de partida para comprender los temas posteriores:

![exampleUML](https://github.com/vanskarner/CleanMovie/assets/39975255/44648a59-6690-4171-9f29-56386266d346)

# Domain (Application Business Rules + Enterprise Business Rules)

El dominio representa el conocimiento y la expertise del negocio en sí mismo, independientemente de cualquier tecnología o infraestructura externa. Podemos distinguir 2 tipos de reglas de negocio:

## Business Entities
Representa las reglas de negocio generales, criticas o independientes de la aplicación. Son reglas que existirían incluso si no existiera un sistema para automatizarlas, contiene un conjunto pequeño de reglas comerciales importantes que operan en datos críticos y se enfoca exclusivamente en el aspecto de negocio.

|Example|
|:---:|
|![BusinessObject](https://github.com/vanskarner/CleanMovie/assets/39975255/849a62be-f3cd-45ae-8352-24eb2af7bf2c)|
|La clase Préstamo es una entidad de negocio que contiene atributos como el monto prestado, la tasa de interés y el plazo en meses. Estos atributos se utilizan para calcular el interés, por lo tanto la entidad expone comportamiento.|

## Use Cases
Representa las reglas de negocio especificas de la aplicación y describen la forma en que se usa un sistema automatizado. Los casos de uso no se refieren a la apariencia del sistema desde la perspectiva del usuario, sino que especifican cómo interactúan los usuarios con las [Entidades](https://github.com/vanskarner/CleanMovie/wiki/Clean-Architecture-Basics#business-entities) involucradas en el sistema

|Example|
|:---:|
|![UseCase](https://github.com/vanskarner/CleanMovie/assets/39975255/2fee830e-4770-4fde-8aff-65d568f7d736)|
|Un caso de uso especifica las entradas necesarias, la salida que devolverá al consumidor y los pasos de procesamiento necesario para producir esa salida; posteriormente, esto se convertirá en un elemento de software llamado **LoginUseCase**.|

Tenga en cuenta los siguientes aspectos sobre los casos de uso:

*  Es irrelevante la forma en que los datos entran y salen del sistema. 
*  Usan estructuras de datos simples para sus entradas
*  Devuelven estructuras de datos simples como salidas.
*  Las Estructuras de datos que usan no deben depender de nada, es decir no deben tener referencias a otros objetos o a [entidades](https://github.com/vanskarner/CleanMovie/wiki/Clean-Architecture-Basics#business-entities).

# Interface adapters
Aquí residen los patrones MVC, MVP y MVVM, también están presentes los adaptadores para transformar datos al formato mas conveniente.

|Example|
|:---:|
|![InterfaceAdaptersUMLpng](https://github.com/vanskarner/CleanMovie/assets/39975255/3c117348-7360-4daa-a850-9451e44f80af)|
|Aquí podemos observar el clásico patrón MVP. Además, delegamos la responsabilidad del formateo de los datos a la clase llamada Mapper, la cual es un adaptador y será utilizada por el presentador.|

# Technical Infrastructure
Representa el detalle y se componen de frameworks, librerías y herramientas.

|Example|
|:---:|
|![TI_UML](https://github.com/vanskarner/CleanMovie/assets/39975255/c55a7a06-9564-4d1f-b03e-63c7c34311e7)|
|Un CustomView puede ser una Activity, Fragment u otro tipo. Por otro lado, un CustomRepository podría hacer uso de los métodos proporcionados por RoomDatabase. En este ejemplo, ambos elementos forman parte del framework de Android.|

# Objects VS Data Structures
Este tema esta redactado en base al post del tio Bob(2019): [Classes vs. Data Structures](https://blog.cleancoder.com/uncle-bob/2019/06/16/ObjectsAndDataStructures.html) y también sobre el capitulo **Objetos y estructuras de datos** del libro Clean Code(2008).

Es importante conocer y diferenciar el propósito de cada elemento. Para facilitar esto, utilizaremos el siguiente diagrama donde representamos formas geométricas tanto en el contexto de los objetos como en las estructuras de datos:

|Objects and data structures trying to represent the same thing|
|:---:|
|![DataStructureVSObject](https://github.com/vanskarner/CleanMovie/assets/39975255/431242cc-a7a9-4318-9a3d-a517fc6e45cb)|

* Objetos: De este lado, notamos que las implementaciones mantienen sus atributos como privados. Aquí es fácil agregar nuevos tipos sin tener que modificar las funciones existentes. Por ejemplo, si deseamos agregar la figura "triángulo", solo tendríamos que implementarla de Figura y los datos encapsulados serían la base y la altura necesarios para calcular el área. Sin embargo, es difícil agregar nuevas funciones a un conjunto existente. Por ejemplo, si quisiéramos añadir la función "perímetro" en "Figura", tendríamos que realizar cambios en cada una de las figuras existentes para implementar dicha función.

* Estructuras de datos: De este lado, resulta difícil agregar nuevos tipos de figuras utilizando solo estructuras de datos, ya que implicaría realizar cambios en cada función correspondiente. Por ejemplo, si tenemos dos tipos de figuras, como un círculo y un cuadrado, y deseamos agregar un nuevo tipo, como un triángulo, sería necesario modificar la función de cálculo del área. Esta situación se volvería aún más problemática si tuviéramos muchas más funciones relacionadas. No obstante, resulta sencillo agregar nuevas funciones. Siguiendo el ejemplo, si quisiéramos incorporar el cálculo del perímetro, simplemente lo añadiríamos a Figura, sin generar mayores inconvenientes.

Entonces conforme a lo anterior visto, podemos deducir que los dos elementos o conceptos son opuestos, y por lo tanto podemos resumirlo en esta tabla:

|| 📦 Objetos| ℹ️ Estructuras de datos|
|---|---|---|
|**Descripcion**|Es un conjunto de funciones que operan sobre elementos de datos encapsulados, mostrando comportamiento y ocultando sus datos|Es un conjunto cohesivo de elementos de datos que carecen de comportamiento significativo, generalmente usado para el intercambio de información|
|**Detalle**|Es fácil agregar nuevos tipos sin cambiar las funciones existentes. Sin embargo, es difícil agregar nuevas funciones a un conjunto existente.|Es fácil agregar nuevas funciones, solo se agregan. Sin embargo, es difícil agregar nuevos tipos, porque se debe cambiar cada función.|
|**Ejemplos**|Casos de uso, Entidades de negocio, etc|DTO, Tablas de base de datos, modelos, etc|

# Data mappers
Este tema lo puedes encontrar en el libro Patterns of Enterprise Application Architecture(2002) de Martin Fowler y también aparece como una entrada en su blog titulado [Data Mapper](https://martinfowler.com/eaaCatalog/dataMapper.html).

A grandes rasgos podemos definir a los mapeadores de datos como una técnica o patrón de diseño que se utiliza para convertir datos de un formato a otro, es decir, es un adaptador. Su propósito es realizar la transformación de datos, separando la responsabilidad de mapeo de los objetos o estructuras de datos originales.

|Example|
|:---:|
![Mapper](https://github.com/vanskarner/CleanMovie/assets/39975255/16c55af9-2241-4bd6-a9b4-eb33eb514de8) 
|Aquí tenemos una clase llamada Mapper que tiene un constructor privado y un método estático público, donde recibe como parámetro una instancia del tipo A y lo convierte a una del tipo B, también es valido tener ambos métodos: [A -> B] y [B -> A]. El mapper no necesariamente tiene que ser estático como en este ejemplo; se pueden emplear otras formas, siempre y cuando se considere el propósito del mapper.|

Usa el mapper donde tengas la necesidad de convertir de un formato a otro. Por ejemplo, en las dos ramas de este repositorio, notaran que el mapper no solo se limita al modulo de presentación(app) sino también esta presente en los otros módulos.

# How to cross the boundaries between layers
Para garantizar la comunicación entre las diferentes capas, se necesita cruzar los límites. Tenemos 2 formas:

|Flow of control crosses the boundary|Crossing the boundary against the flow of control|
|:---:|:---:|
|![BorderCrossing1](https://github.com/vanskarner/CleanMovie/assets/39975255/a5a9f57a-6c28-41fb-a75b-42b2a977c008)|![CrossingBoundary2](https://github.com/vanskarner/CleanMovie/assets/39975255/e6027153-f389-4502-9621-15d128e4eb00)|
|Es un cruce simple de un nivel inferior a un nivel superior. En el ejemplo, Customer solicita usar el método de la interfaz Servicio y para usarlo necesita a su vez debe conocer también a Data.|Aquí el limite se cruza contra el flujo de control donde un nivel superior necesita invocar un servicio de nivel inferior. En el ejemplo, la capa de nivel superior declara lo que necesita y la capa de nivel inferior lo implementa|

Aqui no se trata que una forma sea superior a la otra, sino de dónde se deben utilizar. Por ejemplo, la primera forma podría emplearse con el Presenter y los casos de uso, mientras que la segunda forma se puede usar con los casos de uso y la fuente de datos.

## Flujo de control
El flujo de control se refiere a la secuencia de instrucciones que se ejecutan en un sistema, determinando el orden y la forma en que se ejecutan las operaciones. Por lo tanto, cuando se dice que cruzamos el límite contra el flujo de control, se refiere en el ejemplo que el flujo de control se produce del nivel superior al nivel inferior :arrow_right:, mientras que el cruce o dependencia va en dirección opuesta :arrow_left:.

# SOLID Principles
Son **pautas de diseño a nivel de código** para escribir software que promueven la modularidad, extensibilidad y mantenibilidad. Tenemos 5 principios:

## Single Responsibility Principle
Establece que cada clase, modulo o componente de software debe tener una única responsabilidad clara y específica, esto implica que no debe tener dependencias o responsabilidades adicionales que no estén relacionadas con su propósito principal.

|Incorrect example|Correct example|
|:---:|:---:|
|![S-Incorrect](https://github.com/vanskarner/CleanMovie/assets/39975255/49fdc520-71a9-4aea-9a61-67340be57e13)|![S-Correct](https://github.com/vanskarner/CleanMovie/assets/39975255/ec5bdfe5-0c4f-400f-9f4b-61b365d12de1)|
|Aqui la clase Trabajador tiene métodos que le dan más de una responsabilidad y que no están directamente relacionados con su propósito principal, como es el caso de los metodos generar reporte y calcular salario.|Para cumplir este principio, se ha delegado la responsabilidad a las clases Generador de reportes y Calculadora de Compensación que dependerán de la clase Worker para ejecutar sus respectivos métodos. Ahora cada clase tiene una única responsabilidad clara y especifica|

## Open-Closed Principle
Establece como objetivo extender el comportamiento de una manera fácil, sin tener un alto impacto frente al cambio o sin modificar el código existente.

|Incorrect example|Correct example|
|:---:|:---:|
|![O-Incorrect](https://github.com/vanskarner/CleanMovie/assets/39975255/55115359-effb-40f1-bc5d-97a5ce60c109)|![O-Correct](https://github.com/vanskarner/CleanMovie/assets/39975255/f2e3dea0-6345-4328-874f-d659f27a4c0b)|
|Tenemos relacionadas la clase Iphone y Especificacion, a su vez Especificacion cuenta con atributos propios de cada modelo de Iphone y del metodo mostrar especificaciones. El problema aquí radica si se requiere nuevas especificaciones diferentes a las establecidas (como tipo de cámara, resistencia al agua, etc.), entonces habría que realizar modificaciones al código, violando este principio|Para cumplir este principio, se ha creado la interface Model que tiene el método mostrar especificaciones, luego cada vez que aparezca un nuevo modelo solo debe implementar de Model como se ve en los modelos Plus y Pro|

## Liskov’s Substitution Principle
El objetivo del principio es asegurar que una subclase pueda usarse como su superclase sin generar efectos indeseables o errores en el comportamiento del programa en su conjunto.

|Incorrect example|Correct example|
|:---:|:---:|
|![L-Incorrect](https://github.com/vanskarner/CleanMovie/assets/39975255/7fbeea31-cccf-43cc-a676-4cc1cc2271b9)|![L-Correct](https://github.com/vanskarner/CleanMovie/assets/39975255/e4263512-39b6-4338-9efd-fb2fb50eb405)|
|Disponemos de la representación de aves y sus métodos mas comunes, a simple vista se obtiene el comportamiento esperado del método volar cuando el tipo de Ave es Paloma o Cuervo, pero si es Pingüino entonces se produce un comportamiento inesperado ya que la clase Pingüino no debería tener implementado el método volar. Se incumple el hecho de que una subclase(pinguino) pueda usarse como su superclase(Ave).|Para cumplir este principio, se ha añadido la interface Ave Voladora que contiene el método volar y ahora solo las aves que posean la capacidad de volar implementarian esta interface, por otro lado, la clase Pingüino solo implementaría de Ave|

## Interface Segregation Principle
Este principio establece que las interfaces deben ser específicas y coherentes para cada cliente, evitando la inclusión de funcionalidades innecesarias o confusas.

|Incorrect example|Correct example|
|:---:|:---:|
|![I-Incorrect](https://github.com/vanskarner/CleanMovie/assets/39975255/6f660c49-d0a3-4aeb-bf76-d41b9112f254)|![I-Correct](https://github.com/vanskarner/CleanMovie/assets/39975255/f6f2907b-1ddc-49b6-b80e-e1c2b44f83ec)|
|En el ejemplo, tenemos la interface Repositorio y dos clases que implementan esta interface, sin embargo, el método getRemoteItems no se usa en LocalRepository y el metodo getLocalItems no se usa en RemoteRepository, esto denota un incumplimiento de este principio|Para cumplir este principio, es necesario crear otra interface para dividir mejor las funcionalidades para cada implementación. Ahora tenemos la interface Repositorio Local y Reposito Remoto y sus implementaciones con sus métodos son específicos y coherentes.|

## Dependency Inversion Principle
Este principio establece que las reglas de negocio no deben depender directamente de aquellos módulos o componentes encargados de detalles de implementación.

|Incorrect example|Correct example|
|:---:|:---:|
|![D-Incorrect](https://github.com/vanskarner/CleanMovie/assets/39975255/abbd4482-73ab-4013-a6bd-89efb36f5734)|![D-Correct](https://github.com/vanskarner/CleanMovie/assets/39975255/d01e2151-7aad-4706-b220-c0fe2ef3488e)|
|En el ejemplo, el caso de uso llama directamente a CustomRemoteRepository y al hacerlo es consciente de sus detalles de implementación como el uso frameworks o librerías para llevar a cabo sus funciones, violando este principio.|Para cumplir este principio, usamos una interface RemoteRepository como abstracción para evitar depender de los detalles y ahora son los detalles como CustomRemoteRepository que dependen de la política de alto nivel.|

# Presenters and Humble Objects
# Duplication
La duplicación de ciertos elementos de software no necesariamente implican una violacion al principio DRY mencionada en el libro The Pragmatic Programmer(1999) de Andrew Hunt and David Thomas. Existen 2 tipos de duplicación:

||Duplicacion Verdadera|Duplicacion Falsa|
|:---:|---|---|
|Descripcion|Cada alteración en una instancia implica la misma alteración en cada duplicado de esa instancia. Esta duplicación se debe eliminar.|Secciones de código aparentemente duplicadas evolucionan de forma divergente, experimentando cambios motivados por razones y velocidades distintas. Esta duplicación es perfectamente válida y no se debe eliminar.|
|Ejemplo|El cálculo del precio de un producto se realiza en diferentes partes del código. Esta duplicación hace que cualquier cambio en el cálculo deba realizarse en varios lugares.|Una estructura de datos en la capa de persistencia y otra en la capa de presentación son similares, pero cambiaran de manera independiente en el futuro.|

Evite caer en la tentación de eliminar automáticamente la duplicación en el código y asegúrese de que sea una duplicación verdadera. De lo contrario, resultará difícil separarlos más adelante.

# Testing
Toda buena arquitectura dispone de pruebas que ayuden a garantizar la calidad del software, validar los cambios, mantener la integridad de la arquitectura y facilitar la refactorización. Las pruebas al igual que otro componente sigue la reglas de dependencia y su función es apoyar el desarrollo.

## Tipos de pruebas de software
A nivel general contamos con los siguientes tipos:

|Pruebas|Descripcion|
|---|---|
|Unitarias|Verificación individual de métodos o funciones de clases, componentes o módulos que usa el software.|
|Integración|Verificación en conjunto de los diferentes módulos o servicios que usa el software.|
|Funcionales|Verificación de los requisitos empresariales, esperando solo el resultado de una acción y dejando de lado los estados intermedios necesarios para completar dicha acción.|
|Integrales|Verificación de los diferentes flujos de usuario, para que funcionen según lo previsto, esto se realiza replicando el comportamiento del usuario con el sistema.|
|Aceptación|Verificación de satisfacción de los requisitos empresariales ejecutando toda la aplicación durante las pruebas, son pruebas que simulan el comportamiento de usuario e incluso miden el rendimiento.|
|Rendimiento|Verificación del rendimiento del sistema con una carga de trabajo determinada para medir su capacidad de respuesta.|
|Humo|Verificación de las principales funciones del sistema para garantizar su funcionamiento según lo previsto a través de pruebas sencillas y rápidas.|

## Tipos de dobles de prueba
Un doble de prueba es una versión de una clase diseñada específicamente para pruebas. Está destinado a reemplazar la versión real de una clase en las pruebas. 

|Tipo|Descripcion|
|---|---|
|Fake|Dispone de una implementación funcional para satisfacer solo a la prueba.|
|Mock|Emula el comportamiento y puede pasar o fallar dependiendo de si sus métodos fueron llamados correctamente.|
|Stub|No incluye lógica y solo retorna lo que se ha programado.|
|Dummy|Se necesita solo pasar pero no para ser usado, generalmente como parámetro.|
|Spy|Recaba información adicional, como el número de veces que se llamó a un método en específico.|

## TDD (Test Driven Development)
Definitivamente, al hablar de pruebas de software, el concepto de TDD se hace presente. TDD es una escuela de pensamiento de programación que se basa en escribir primero las pruebas y luego el código para satisfacer esas pruebas, por lo que es común que la primera vez que se ejecuta una prueba falle porque el código necesario para pasar la prueba aún no ha sido escrito.

|Representacion|
|---|
|![image](https://github.com/vanskarner/CleanMovie/assets/39975255/b69b871c-7f8f-4053-a8f0-0c71248ab6b4)|
|Este desarrollo continuo y repetitivo garantiza que el código este siempre probado y mantenga la calidad a lo largo del tiempo.|