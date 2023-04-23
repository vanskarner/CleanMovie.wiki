If you are already familiar with the UML and the class, package, and component diagrams, you can skip to the following topics.
Here we will take a look at the UML 2.5 standard using the PlantUML tool.

# **CLASS DIAGRAM**
It shows the system classes, their attributes, and the relationships between them to model the static structure of an object-oriented system.

![BasicRepresentations](https://user-images.githubusercontent.com/39975255/233814038-742faec5-f0d9-437f-9d4d-f1c55514512a.png)

### **Relations**
1. **Association**: It represents a semantic relationship that can occur between objects of specific classes, and is represented by lines connecting the classes involved. Each end can have the type of object that is expected at the end of the relationship, can have multiplicity indicating how many objects can participate in the relationship, and can also be unidirectional or bidirectional.

![Association](https://user-images.githubusercontent.com/39975255/233814170-a5f6fb16-348f-4acf-a842-6132fb20fd03.png)

2. **Dependency**: In this type of relationship, a class needs to use the services of another class without there being a structural or state relationship between them, that is, an instance of the class on which it depends is not created. The dependency is represented by a dotted line with an arrow indicating the direction in which the class needs to be used.

![Dependency](https://user-images.githubusercontent.com/39975255/233814172-d49d9254-7142-4c2c-83e4-709322d4951d.png)

3. **Generalization**: it is used to describe the hierarchy between classes or types of objects, and is represented by a solid line and a hollow triangle. This relationship implies that a class or type of object inherits the characteristics and behaviors of a more general class or type of object, that is, it can use the attributes and methods of the parent class.

![Generalization](https://user-images.githubusercontent.com/39975255/233814177-a590927f-57d4-4c62-b02e-9bd037f5c11d.png)

4. **Realization**: This relationship is used to represent the implementation of an interface by a class or component, and is similar to inheritance, but refers to the implementation of interfaces rather than the class hierarchy. This relationship allows code reuse and the clear definition of contracts in software design.

![Realization](https://user-images.githubusercontent.com/39975255/233814181-5e78748b-00cb-4e31-a03e-1cfac05ef54b.png)

# **PACKAGE DIAGRAM**
A package diagram is a graphical representation of how a software system is organized. This type of diagram uses packages to group related elements, which helps to understand the structure of the system and how they relate to each other.

The following diagram shows the same relationship seen in a different way:

![BasicRepresentationDependencies](https://user-images.githubusercontent.com/39975255/233858883-2eaad94a-1179-4e39-a617-b794d833ed34.png)

# **COMPONENT DIAGRAM**
It represents the structure and relationships between the different components of a software system. This diagram shows how components are connected to each other through interfaces and connectors, and is used to visualize the system architecture and show the relationships and communications between components. Additionally, the component diagram can be used in different stages of the software development life cycle to aid in system planning, design, and maintenance.

![BasicRepresentation](https://user-images.githubusercontent.com/39975255/233859153-322cfd1d-be32-4e5d-b56f-1402ce4002ab.png)
![GeneralDependencies](https://user-images.githubusercontent.com/39975255/233859152-3649f432-b423-41a0-ae5d-d50e3ac1468e.png)

The following diagram shows the same as the previous one but showing interfaces:

![DependenciesShowingInterfaces](https://user-images.githubusercontent.com/39975255/233859193-58bcd70b-fab2-4913-aed7-d80d9565657e.png)
