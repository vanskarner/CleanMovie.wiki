<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Principios-de-Componentes'>Spanish</a>
</div>
<br>

Components for principles can be viewed as the grouping of classes or other software artifacts that have a single purpose within a system and can be linked to other components. 

On the other hand, component principles are indications of how to build and relate components in an architecture. There are two types of principles: Cohesion Principles and Coupling Principles, each composed of three principles:

# Principles of Component Cohesion
Principles that determine the assignment of classes or other software artifacts in a component.

## REP: Reuse/Release Equivalence Principle
<blockquote>
<p>The granule of reuse is the granule of release.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture: A Craftsman’s Guide to Software Structure and Design</cite>, 2017</footer>
</blockquote>

A component must be composed of software artifacts that share a purpose and a meaningful reason to be together for release.

## CCP: Common Closure Principle
<blockquote>
<p>Gather into components those classes that change for the same reasons and at the same times. Separate into different components those classes that change at different times and for different reasons.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture: A Craftsman’s Guide to Software Structure and Design</cite>, 2017</footer>
</blockquote>

A component must have a closure strategy to minimize possible changes in the face of a change in requirements. 

This principle is an extension of [SRP](https://github.com/vanskarner/CleanMovie/wiki/SOLID-Principles#single-responsibility-principle), as it aligns with the description: _"A component should not have multiple reasons to change"_. Furthermore, it is related to [OCP](https://github.com/vanskarner/CleanMovie/wiki/SOLID-Principles#open-closed-principle), as it aligns with the description: _"Bring together in the same component that which is closed to the same types of change"_.

## CRP: Common Reuse Principle
<blockquote>
<p>Don’t force users of a component to depend on things they don’t need.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture: A Craftsman’s Guide to Software Structure and Design</cite>, 2017</footer>
</blockquote>

A component should contain software artifacts that tend to be reused together, while those that are not closely linked to each other should not be part of the component.

This principle is an extension of [ISP](https://github.com/vanskarner/CleanMovie/wiki/SOLID-Principles#interface-segregation-principle), as it aligns with the description: "Do not depend on components that have classes or modules that you do not need".

## Tension Diagram of the Cohesion Principles

The following diagram was created based on the one presented in the book **Clean Architecture: A Craftsman's Guide to Software Structure and Design** (2017) and only a few elements were added.

| Diagram |
| --- |
| This diagram represents the conflicting effects of the 3 cohesion principles when structuring components and helps us to identify and balance certain architectural concerns. For example, if we focus only on the CCP and CRP principles, the result will be a component that is difficult to reuse. It is also noted that following the REP and CCP principles increases the size of the component, while following the CRP principle does the opposite. |
|![TensionDiagramCohesionPrinciples](https://github.com/vanskarner/CleanMovie/assets/39975255/6571f418-2417-44e4-8b82-1d52c891e8e1)|

It is important to note that the structure of the components must respond to the current need, which is more related to the way the project is developed and used than to its actual functionality. Therefore, components will be placed in different positions in the diagram as the software system evolves and matures over time.

# Principles of Component Coupling
Principles that define how the components are related.

## ADP: Acyclic Dependencies Principle
<blockquote>
<p>Allow no cycles in the component dependency graph.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture: A Craftsman’s Guide to Software Structure and Design</cite>, 2017</footer>
</blockquote>

The dependency between components must be free of cycles, either by creating a new component or by applying dependency inversion to break the cycles.

| ADP Violation | Solution 1: Create a new component |
| --- | --- |
| We can see that there is a cycle represented by red arrows between the User, Project and Authorization components, which is a violation of this principle. | To break this cycle, a new component can be created in which the common elements for Project and Authorization would be placed. In this way, both components would depend on the new component Permissions |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/9b14979e-2c5c-4608-aae6-f14c517bda33" alt="ADP Violation" style="display: block; margin: auto;"></p> | <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/bbb278f7-cf96-460d-b1ed-aa20acb641d3" alt="ADP Solution 1" style="display: block; margin: auto;"></p> |

| Solution 2: Dependency inversion |
| --- |
| Another way to break this cycle is to resort to dependency inversion. For example, the Project component declares the services it needs, as in the case of Permissions, and the Authorization component implements that service. |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/62bb88d2-fb9d-4b90-b58d-cc4ac7c6dd3d" alt="ADP Solution 2" style="display: block; margin: auto;"></p> |

## SDP: Stable Dependencies Principle
<blockquote>
<p>Depend in the direction of stability.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture: A Craftsman’s Guide to Software Structure and Design</cite>, 2017</footer>
</blockquote>

Any volatile component should not depend on another component that is difficult to change, as it will also become complicated to change. 

SDP aims at stability, where a component is considered stable when several other components depend on it, while it is considered unstable when it has no components that use it. 

| Example: Stable and Unstable Component |
| :---: |
| ![image](https://github.com/vanskarner/CleanMovie/assets/39975255/4f75d249-c96a-4d96-907b-6b14197080bc) |

### Metrics in SDP
SDP has a formula called _**Instability (I)**_ and states that the metric _**I**_ of a component must be greater than the metric _**I**_ of the components on which it depends.

| Formula | Description |
| --- | --- |
| $I=\displaystyle\frac{Fan-out}{Fan-in + Fan-out}$ | **I**: Instability <br> **Fan-in**: Number of external classes with incoming dependencies <br> **Fan-out**: Number of internal classes with outgoing dependencies<br><br>**Where**: <br>I : range [0,1] <br> I = 0 : Maximum stable component <br> I = 1 : Maximum unstable component |

| Example: Calculating the metric in the User component |
| --- |
| Metrics in Component User::<br>The value of **Fan-in** is 3<br>The value of **Fan-out** is 1<br>Therefore:  $I=\displaystyle\frac{1}{3 + 1}$ = $\displaystyle\frac{1}{4}$ = 0.25 <br><br>It is useful when diagramming to place the changeable (unstable) components at the top, as shown with the Presentation and Persistence components, because if we notice arrows pointing upwards, they would imply a violation of the SDP and also of ADP. This is because stable components should not depend on unstable components. |
| ![ApplyingSDP](https://github.com/vanskarner/CleanMovie/assets/39975255/7e3c67ac-f3d0-4e81-9043-3eadbb584472) |

| PDS violation |
| --- |
| In this case, the Authentication component is designed to be easily modified (unstable) when necessary. However, someone in charge of the User component has established a dependency on Authentication, which causes any changes to Authentication to impact User and its dependents. Furthermore, if we compare the metrics of 0.33 for User and 1 for Authentication, this indicates an SDP violation. |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/16b4cce7-e5b5-41d0-b741-6b58bf169d0b" alt="SDP Violation" style="display: block; margin: auto;"></p> |

| Solution to the above problem |
| --- |
| We can solve this problem by applying dependency inversion, which would result in the creation of a new abstract component called GeneralServices. In this abstract component, we place the abstraction that will use User and the one that will implement Authentication, so that the metrics for each component match. These abstract components are a common tactic in statically typed languages such as C# and Java, but do not exist in dynamically typed languages such as JavaScript and Python, as they do not require it. |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/37c59b92-2ba7-4f90-b52d-4bf9188b7966" alt="SDP Solution" style="display: block; margin: auto;"></p> |

## SAP: Stable Abstractions Principle
<blockquote>
<p>A component should be as abstract as it is stable.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture: A Craftsman’s Guide to Software Structure and Design</cite>, 2017</footer>
</blockquote>

A stable component must be abstract to allow its extension through the use of interfaces, abstract classes or other abstract artifacts, and is oriented to encapsulate high-level policies. On the other hand, an unstable component must be concrete and include volatile software that can be easily changed. 

This principle in conjunction with SDP is an extension of [DIP](https://github.com/vanskarner/CleanMovie/wiki/SOLID-Principles#dependency-inversion-principle) for components.

### Metrics in SAP
SAP has the _**Abstractness (A)**_ formula and its value represents the ratio of interfaces and abstract classes in a component to the total number of classes in the component.

| Formula | Description |
| --- | --- |
| $A=\displaystyle\frac{Na}{Nc}$ | **A**: Abstractness<br> **Na**: Number of abstract classes and interfaces in the component <br> **Nc**: Number of classes in total of the component<br><br>**Where**: <br>A : range [0,1] <br> A = 0 : Maximum concrete component <br> A = 1 : Maximum abstract component |

| Example: Calculating the metric in the User component |
| --- |
| Metrics in Component User:<br>The value of **Na** is 3<br>The value of **Nc** is 6<br>Therefore:  $A=\displaystyle\frac{3}{6}$ = 0.5 <br><br>It can be observed that the User and Publication components are as stable as they are abstract. This abstraction allows them to be extended and, in addition, these components include high-level policies. |
| ![SAP_Example](https://github.com/vanskarner/CleanMovie/assets/39975255/db40aecd-d8b9-4d4c-a716-c7eac29154df) |


## Instability/Abstractness Graph
The following graphic is based on the one shown in the book **Clean Architecture: A Craftsman's Guide to Software Structure and Design** (2017). It helps us identify the areas to target (green zone) and the areas to avoid (red zone) when distributing the metrics shown in SDP and SAP for each component.

<p align="center">
<img src="https://github.com/vanskarner/CleanMovie/assets/39975255/aa2c97a8-0ad0-46f4-a76a-ed717a829c3d" alt="Instability/Abstractness Graph" style="display: block; margin: auto;">
</p>

:red_square: **Exclusion Zones**: In general, avoid having your components in the zone of pain and in the zone of futility.
* Pain zone: The components located here are difficult to change and extend. In this area you can find database schemas, utility libraries, among others.
* Zone of Uselessness: The components located here are unused software elements because they are very abstract and without dependencies. Interfaces or abstract classes that were never implemented can be found in this area.

:green_square: **The Main Sequence**: This is the most desirable area where the components should be located. We should aim at the ends of the main sequence (green dots) or close to it (green line).

| Example: Locating components on the Instability/Abstraction Graph |
| --- |
| It is essential to emphasize that this example is merely illustrative. To achieve a more adequate representation, it would be necessary to include many more components, and within these components, many more software elements. |
| ![SDP_SAP_LocationDiagram](https://github.com/vanskarner/CleanMovie/assets/39975255/e123fff3-bbb8-4297-b17d-296049c208ff) |


### Main Sequence Distance Metric
This metric represents how far a component is from the Main Sequence. If the D metric of a component is not close to zero, it is advisable to review it and, if necessary, restructure it.

| Formula | Description |
| --- | --- |
| $D= \left\|A+I-1\right\|$ | **D**: Main Sequence Distance <br> **A**: SAP Metric<br>**I**: SDP Metric<br><br>**Where**: <br>D : range [0,1] <br> D = 0 : The component is directly in the main sequence <br> D = 1 : The component is as far away from the main sequence as possible. |

| Example: Calculating D in the User Component  |
| --- |
| Metrics in Component User:<br>The value of **A** is 0.5<br>The value of **I** is 0.25<br>Therefore: $D= \left\|0.5+0.25-1\right\|$ = $\left\|0.75-1\right\|$ = 0.25 |
| ![DInComponents](https://github.com/vanskarner/CleanMovie/assets/39975255/9e413863-d50f-49dd-9fb4-e3c3300e8590) |

| Example: User Component Tracking |
|---|
| We can apply control limits when analyzing the versions of a component and its Main Sequence Distance metrics. For example, let's imagine that the User component has several versions, as shown in the image; in this case, we can notice that the control limit is exceeded in version 2.2, so it would be desirable to analyze this version. |
| ![DVersionesUser](https://github.com/vanskarner/CleanMovie/assets/39975255/1163e505-490c-4edf-8162-28c40f2a9975) |

## Metrics are Referential

All the metrics presented are not absolute laws, they are simply references to be taken into account when analyzing the components of an architecture. Also, all the examples presented are merely illustrative, as they should include many more software elements.