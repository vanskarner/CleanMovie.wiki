Este tema esta redactado en base al post del tío Bob (2019) llamado: [Classes vs. Data Structures](https://blog.cleancoder.com/uncle-bob/2019/06/16/ObjectsAndDataStructures.html) y también en base a su libro **Clean Code (2008)** en el capítulo **Objetos y estructuras de datos**.

Es importante conocer y diferenciar el propósito de cada elemento. Para facilitar esto, utilizaremos el siguiente diagrama donde representamos formas geométricas tanto en el contexto de los objetos como en las estructuras de datos:

|Objects and data structures trying to represent the same thing|
|:---:|
|![DataStructureVSObject](https://github.com/vanskarner/CleanMovie/assets/39975255/431242cc-a7a9-4318-9a3d-a517fc6e45cb)|

* **Objetos**: De este lado, notamos que las implementaciones mantienen sus atributos como privados. Aquí es fácil agregar nuevos tipos sin tener que modificar las funciones existentes. Por ejemplo, si deseamos agregar la figura _Triángulo_, solo tendríamos que implementarla de _Shape_, y los datos encapsulados serían la base y la altura necesarios para calcular el área. Sin embargo, es difícil agregar nuevas funciones a un conjunto existente; por ejemplo, si quisiéramos añadir la función `perimeter()` en _Shape_, tendríamos que realizar cambios en cada una de las figuras existentes para implementar dicha función.

* **Estructuras de datos**: De este lado, resulta difícil agregar nuevos tipos de figuras utilizando solo estructuras de datos, ya que implicaría realizar cambios en cada función correspondiente. Por ejemplo, si deseamos agregar un nuevo tipo de figura, como un _Triángulo_, sería necesario modificar la función `area()`. No obstante, resulta sencillo agregar nuevas funciones; por ejemplo, si quisiéramos incorporar la función `perimeter()`, simplemente lo añadiríamos a _Shapes_, sin generar mayores inconvenientes.

Entonces conforme a lo anterior visto, podemos deducir que los dos elementos o conceptos son opuestos, y por lo tanto podemos llegar a estas conclusiones:

|| 📦 Objetos| ℹ️ Estructuras de datos|
|---|---|---|
|Descripción|Es un conjunto de funciones que operan sobre elementos de datos encapsulados, mostrando comportamiento y ocultando sus datos|Es un conjunto cohesivo de elementos de datos que carecen de comportamiento significativo, generalmente usado para el intercambio de información|
|Detalle|Es fácil agregar nuevos tipos sin cambiar las funciones existentes. Sin embargo, es difícil agregar nuevas funciones a un conjunto existente.|Es fácil agregar nuevas funciones, solo se agregan. Sin embargo, es difícil agregar nuevos tipos, porque se debe cambiar cada función.|
|Ejemplos|Casos de uso, Entidades de negocio, etc|DTO, Tablas de base de datos, modelos, etc|