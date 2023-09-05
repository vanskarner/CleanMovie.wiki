<p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/4bbe8a10-66a6-489b-91a7-9dfae047a39f" alt="Testing" style="display: block; margin: auto;"></p>

Toda buena arquitectura dispone de pruebas que ayuden a garantizar la calidad del software, validar los cambios, mantener la integridad de la arquitectura y facilitar la refactorización. En otras palabras, las pruebas, al igual que el código de producción, también se diseñan para generar estructuras de alta cohesión y bajo acoplamiento.

# Aspectos
* Las pruebas, al igual que el código de producción, utilizan los principios de SOLID y los principios de componentes.
* Siguen la regla de dependencia de la Arquitectura Limpia.
* Su función es apoyar el desarrollo y no la operación.
* Una prueba que es difícil de probar generalmente está mal diseñada.
* Todas las pruebas son iguales desde un punto de vista arquitectónico.

# Fases
Toda prueba puede presentar las siguientes fases:

1. Configuración (Setup): Preparación de los recursos y condiciones iniciales necesarios para la prueba, como puede ser la creación de objetos o la configuración del entorno. A estos recursos se les conoce como "Test Fixtures" o simplemente como "Fixtures".
1. Ejecución (Exercise): Ejecución del código o componente que se desea probar. Aquello que se está probando se le conoce como "SUT" (System Under Test), y puede ser una clase o método e inclusive la aplicación completa dependiendo del tipo de prueba que se esté llevando a cabo.
1. Verificación (Verify): Comprobación si el resultado de la acción ejecutada en la fase de anterior coincide con las expectativas y requisitos definidos para la prueba.
1. Limpieza (Teardown): Liberación de recursos o restauración del entorno a su estado original, garantizando que la prueba no tenga efectos secundarios que puedan afectar otras pruebas.

# Convenciones de nomenclatura de pruebas
La siguiente convención difiere sutilmente de la planteada en el libro pero la esencia es la misma:

1. Cuando necesitas agregar contexto: [Método o característica a probar] + [Escenario de prueba] + [Comportamiento esperado]
1. Cuando la prueba es simple: [Método o característica a probar] + [Comportamiento esperado]

# Tipos de pruebas de software
Aunque todas las pruebas son iguales desde un punto de vista arquitectónico, se pueden distinguir diferentes tipos según el contexto:

|Pruebas|Descripción|
|---|---|
|Unitarias|Verificación individual de métodos o funciones de clases, componentes o módulos que usa el software.|
|Integración|Verificación en conjunto de los diferentes módulos o servicios que usa el software.|
|Funcionales|Verificación de los requisitos empresariales, esperando solo el resultado de una acción y dejando de lado los estados intermedios necesarios para completar dicha acción.|
|Integrales|Verificación de los diferentes flujos de usuario, para que funcionen según lo previsto, esto se realiza replicando el comportamiento del usuario con el sistema.|
|Aceptación|Verificación de satisfacción de los requisitos empresariales ejecutando toda la aplicación durante las pruebas, son pruebas que simulan el comportamiento de usuario e incluso miden el rendimiento.|
|Rendimiento|Verificación del rendimiento del sistema con una carga de trabajo determinada para medir su capacidad de respuesta.|
|Humo|Verificación de las principales funciones del sistema para garantizar su funcionamiento según lo previsto a través de pruebas sencillas y rápidas.|

# Tipos de dobles de prueba
Un doble de prueba es una versión de una clase diseñada específicamente para pruebas. Está destinado a reemplazar la versión real de una clase en las pruebas. 

|Tipo|Descripción|
|---|---|
|Fake|Dispone de una implementación funcional para satisfacer solo a la prueba.|
|Mock|Emula el comportamiento y puede pasar o fallar dependiendo de si sus métodos fueron llamados correctamente.|
|Stub|No incluye lógica y solo retorna lo que se ha programado.|
|Dummy|Se necesita solo pasar pero no para ser usado, generalmente como parámetro.|
|Spy|Recaba información adicional, como el número de veces que se llamó a un método en específico.|

# Desarrollo Guiado por Pruebas (TDD)
Definitivamente, al hablar de pruebas de software, el concepto de TDD se hace presente. TDD es una escuela de pensamiento de programación que se basa en escribir primero las pruebas y luego el código para satisfacer esas pruebas, por lo que es común que la primera vez que se ejecuta una prueba falle porque el código necesario para pasar la prueba aún no ha sido escrito.

|Representación|
|---|
|![image](https://github.com/vanskarner/CleanMovie/assets/39975255/b69b871c-7f8f-4053-a8f0-0c71248ab6b4)|
|Este desarrollo continuo y repetitivo garantiza que el código este siempre probado y mantenga la calidad a lo largo del tiempo.|