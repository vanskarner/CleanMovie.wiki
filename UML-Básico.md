<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Basic-UML'>English</a>
</div>
<br>

Si ya está familiarizado con UML y los diagramas de clases, paquetes y componentes, puede pasar a los siguientes temas.
Aquí veremos el estándar UML 2.5 representado por la herramienta [PlantUML](https://plantuml.com/en/).

# **Diagrama de Clase**
Es una representación visual que muestra las clases de un sistema y las relaciones entre ellas.

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/233814038-742faec5-f0d9-437f-9d4d-f1c55514512a.png" alt="Basic Class Diagram Representation" style="display: block; margin: auto;">
</p>

## **Relaciones**
1. **Asociación**: Representa una relación semántica que puede darse entre objetos de clases específicas, y se representa mediante líneas que conectan las clases implicadas. Cada extremo puede tener el tipo de objeto que se espera al final de la relación, puede tener multiplicidad que indica cuántos objetos pueden participar en la relación, y también puede ser unidireccional o bidireccional.

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/233814170-a5f6fb16-348f-4acf-a842-6132fb20fd03.png" alt="Association Representation" style="display: block; margin: auto;">
</p>

2. **Dependencia**: Indica que una clase (llamada cliente) utiliza los servicios o depende de los elementos de otra clase (llamada proveedor) en algún aspecto. Esto implica que cualquier cambio realizado en el proveedor puede afectar al cliente.

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/233814172-d49d9254-7142-4c2c-83e4-709322d4951d.png" alt="Dependency Representation" style="display: block; margin: auto;">
</p>

3. **Generalización**: Describe la jerarquía entre clases o tipos de objetos, representada por una línea continua y un triángulo hueco. Esta relación permite la herencia de características y comportamientos.

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/233814177-a590927f-57d4-4c62-b02e-9bd037f5c11d.png" alt="Generalization Representation" style="display: block; margin: auto;">
</p>

4. **Realización**: Representa la implementación de una interfaz por parte de una clase, y es similar a la herencia, pero se refiere a la implementación de interfaces en lugar de la jerarquía de clases. Esta relación permite la reutilización de código y la definición clara de contratos en el diseño de software.

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/233814181-5e78748b-00cb-4e31-a03e-1cfac05ef54b.png" alt="Realization Representation" style="display: block; margin: auto;">
</p>

# **Diagrama de Paquetes**
Representación gráfica de cómo está organizado un sistema de software. Este tipo de diagrama utiliza paquetes para agrupar elementos relacionados, lo que ayuda a comprender la estructura del sistema y cómo se relacionan entre sí.

El siguiente diagrama muestra las mismas relaciones vistas de una forma diferente:

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/233858883-2eaad94a-1179-4e39-a617-b794d833ed34.png" alt="Basic Package Diagram Representation" style="display: block; margin: auto;">
</p>

# **Diagrama de Componentes**
Representa la estructura y las relaciones entre los componentes de un sistema de software, mostrando cómo están conectados a través de interfaces y conectores. Su finalidad es visualizar la arquitectura del sistema, las relaciones y las comunicaciones entre los componentes en las distintas fases del ciclo de vida del sistema de software.

| Representación | Relación de Dependencia Simple |
| :---:| :---: |
|![BasicRepresentation](https://user-images.githubusercontent.com/39975255/233859153-322cfd1d-be32-4e5d-b56f-1402ce4002ab.png)|![GeneralDependencies](https://user-images.githubusercontent.com/39975255/233859152-3649f432-b423-41a0-ae5d-d50e3ac1468e.png)|

El siguiente diagrama muestra lo mismo que el diagrama llamado "Relación de dependencia simple", pero mostrando interfaces:

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/233859193-58bcd70b-fab2-4913-aed7-d80d9565657e.png" alt="Component dependencies showing interfaces" style="display: block; margin: auto;">
</p>