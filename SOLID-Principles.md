Son pautas de diseño a nivel de código para escribir software que promueven la modularidad, extensibilidad y mantenibilidad. Existen 5 principios:

# Single Responsibility Principle
Establece que cada clase, módulo o componente de software debe tener una única responsabilidad clara y específica, esto implica que no debe tener dependencias o responsabilidades adicionales que no estén relacionadas con su propósito principal.

|Ejemplo Incorrecto|Ejemplo Correcto|
|:---:|:---:|
|![S-Incorrect](https://github.com/vanskarner/CleanMovie/assets/39975255/49fdc520-71a9-4aea-9a61-67340be57e13)|![S-Correct](https://github.com/vanskarner/CleanMovie/assets/39975255/ec5bdfe5-0c4f-400f-9f4b-61b365d12de1)|
|La clase Worker define los métodos `generateReport()` y `calculateSalary()`, los cuales aportan mas de una responsabilidad y no se relacionan directamente con su propósito principal|Para cumplir este principio, se delegó la responsabilidad a las clases ReportGenerator y CompensationCalculator para tratar esos métodos. Ahora cada clase tiene una única responsabilidad clara y específica.|


# Open-Closed Principle
Establece como objetivo la extensión de comportamiento de una manera fácil, sin tener un alto impacto frente al cambio o sin modificar el código existente.

|Ejemplo Incorrecto|Ejemplo Correcto|
|:---:|:---:|
|![O-Incorrect](https://github.com/vanskarner/CleanMovie/assets/39975255/55115359-effb-40f1-bc5d-97a5ce60c109)|![O-Correct](https://github.com/vanskarner/CleanMovie/assets/39975255/f2e3dea0-6345-4328-874f-d659f27a4c0b)|
|La clase Specification define los atributos y métodos para cada modelo de iPhone. El problema surge si se requieren nuevas especificaciones diferentes a las establecidas, ya que implicaría modificar el código, violando el principio.|Para cumplir este principio, se ha creado la interfaz Model. Luego, cada vez que aparezca un nuevo modelo, solo debe implementar de la interfaz Model, como se observa en los modelos Plus y Pro.|

