EN CONSTRUCCIÓN - FALTA CORREGIR IMPRECISIONES

Este tema lo puedes encontrar en el libro Patterns of Enterprise Application Architecture(2002) de Martin Fowler y también aparece como una entrada en su blog titulado [Data Mapper](https://martinfowler.com/eaaCatalog/dataMapper.html).

A grandes rasgos, podemos definir a los mapeadores de datos como una técnica o patrón de diseño que se utiliza para convertir datos de un formato a otro; es decir, funcionan como adaptadores. Su propósito principal es realizar la transformación de datos, separando la responsabilidad del mapeo de los objetos o estructuras de datos originales.

|Ejemplo|
|:---:|
![Mapper](https://github.com/vanskarner/CleanMovie/assets/39975255/16c55af9-2241-4bd6-a9b4-eb33eb514de8) 
|Aquí tenemos una clase llamada Mapper que define un constructor privado y un método estático público llamado `convert()`, este método recibe como parámetro una instancia del tipo A y lo convierte a una del tipo B, aunque también es valido tener otro método que convierta del tipo B al tipo A. El mapper no necesariamente tiene que ser estático como en este ejemplo; se pueden emplear otras formas, siempre y cuando se considere el propósito del mapper.|

Utiliza el mapeador donde necesites convertir datos de un formato a otro. No existe una regla que indique que deba estar presente únicamente en la capa de presentación.