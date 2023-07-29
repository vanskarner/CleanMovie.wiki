<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/UML-B%C3%A1sico'>Spanish</a>
</div>
<br>

If you are already familiar with the UML and the class, package, and component diagrams, you can skip to the following topics.
Here we will see the UML 2.5 standard represented by the [PlantUML](https://plantuml.com/en/) tool.

# **Class Diagram**
It is a visual representation that shows the classes of a system and the relationships between them.

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/233814038-742faec5-f0d9-437f-9d4d-f1c55514512a.png" alt="Basic Class Diagram Representation" style="display: block; margin: auto;">
</p>

## **Relations**
1. **Association**: It represents a semantic relationship that can occur between objects of specific classes, and is represented by lines connecting the classes involved. Each end can have the type of object that is expected at the end of the relationship, can have multiplicity indicating how many objects can participate in the relationship, and can also be unidirectional or bidirectional.

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/233814170-a5f6fb16-348f-4acf-a842-6132fb20fd03.png" alt="Association Representation" style="display: block; margin: auto;">
</p>

2. **Dependency**: Indicates that a class (called client) uses the services or depends on the elements of another class (called provider) in some respect. This implies that any changes made to the provider may affect the client.

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/233814172-d49d9254-7142-4c2c-83e4-709322d4951d.png" alt="Dependency Representation" style="display: block; margin: auto;">
</p>

3. **Generalization**: Describes the hierarchy between classes or types of objects, represented by a solid line and a hollow triangle. This relationship allows the inheritance of characteristics and behaviors.

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/233814177-a590927f-57d4-4c62-b02e-9bd037f5c11d.png" alt="Generalization Representation" style="display: block; margin: auto;">
</p>

4. **Realization**: It represents the implementation of an interface by a class, and is similar to inheritance, but refers to the implementation of interfaces instead of the class hierarchy. This relationship allows code reuse and the clear definition of contracts in software design.

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/233814181-5e78748b-00cb-4e31-a03e-1cfac05ef54b.png" alt="Realization Representation" style="display: block; margin: auto;">
</p>

# **Package Diagram**
A graphical representation of how a software system is organized. This type of diagram uses packages to group related elements, which helps to understand the structure of the system and how they relate to each other.

The following diagram shows the same relationship seen in a different way:

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/233858883-2eaad94a-1179-4e39-a617-b794d833ed34.png" alt="Basic Package Diagram Representation" style="display: block; margin: auto;">
</p>

# **Component Diagram**
It represents the structure and relationships between the components of a software system, showing how they are connected through interfaces and connectors. Its purpose is to visualize the system architecture, relationships and communications between components at different stages of the software system life cycle.

| Representation | Simple Dependency Relationship |
| :---:| :---: |
|![BasicRepresentation](https://user-images.githubusercontent.com/39975255/233859153-322cfd1d-be32-4e5d-b56f-1402ce4002ab.png)|![GeneralDependencies](https://user-images.githubusercontent.com/39975255/233859152-3649f432-b423-41a0-ae5d-d50e3ac1468e.png)|

The following diagram shows the same as the diagram called "Simple Dependency Relationship", but showing interfaces:

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/233859193-58bcd70b-fab2-4913-aed7-d80d9565657e.png" alt="Component dependencies showing interfaces" style="display: block; margin: auto;">
</p>