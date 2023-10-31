<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Desacoplamiento-de-C%C3%B3digo'>Spanish</a>
</div>
<br>

We can resort to the following architectural approaches or styles for the design and organization of code in a software system:

![CodeDecoupling](https://github.com/vanskarner/CleanMovie/assets/39975255/7a84a011-cbb0-4b8c-8acb-ce81c44c11dc)

# Package by Layer
The source code is separated according to what it does from a technical perspective. It is distinguished in 2 forms:

| 1. Package by Layer (Strict) | 2. Package by Layer |
| :---: | :---: | 
| ![ByLayerStrict](https://github.com/vanskarner/CleanMovie/assets/39975255/113b378a-b01b-4017-887a-f6152922f2d8)| ![ByLayer](https://github.com/vanskarner/CleanMovie/assets/39975255/2d58dfbd-81d7-4469-b443-3086eda4e523) |
| The layers depend only on the adjacent lower layer. The dependency arrows always point downward. | Layers depend on high-level policies. The project uses this approach in its branch: [package_by_layer](https://github.com/vanskarner/CleanMovie/tree/package_by_layer). |

The central idea of this approach is: **"Separate the code from a technical perspective"**, and that is precisely what is visualized in each diagram.

# Package by Feature
It separates the source code based on domain-related features, putting everything into a single package rather than splitting it into multiple packages. This domain refers to the specific area of activity for which the software has been designed, addressing its particular problems and requirements.

|Package by Feature|
|:---:|
|![ByFeature](https://user-images.githubusercontent.com/39975255/234435271-dd891761-0c1e-4630-a94e-7231f71a1d55.png)|
|All classes and other elements in the package perform domain-related functions. The project uses this approach in its branch: [package_by_feature](https://github.com/vanskarner/CleanMovie/tree/package_by_feature).|

# Ports and Adapters
We organize the code taking into account that the code base is only composed of an inner (domain) and an outer (infrastructure).

| Ports and Adapters |
| :---: |
| ![PortsAdapters](https://github.com/vanskarner/CleanMovie/assets/39975255/4a0fdc1e-280e-4377-a5f0-7625f6fabeda) |
| This example may appear similar to the packet-per-layer approach in its second form, but uses the port and adapter concepts of the [Hexagonal Architecture](https://web.archive.org/web/20060711221010/http://alistair.cockburn.us:80/index.php/Hexagonal_architecture). |

# Package by Component
Grouping of all responsibilities related to a component into a single package, with a service-centric view. Business logic and persistence code reside in a single overall component, maintaining separation of concerns within this component and separating it from UI-related code.

| Package by Component |
| :---: |
|![ByComponent](https://github.com/vanskarner/CleanMovie/assets/39975255/cb104bb7-1f47-4234-a9b7-0b7c9673c3dd)|
| In this example, both the business logic and the persistence code reside in a single package, with the purpose of offering services exclusively through an abstraction (interface). This interface can be called **component**, but I also consider it valid to call it **service**, because that is exactly what a component offers. |

The project has an attempt at this approach in its branches: [package_by_component_Main](https://github.com/vanskarner/CleanMovie/tree/package_by_component_Main) and [package_by_component_Secondary](https://github.com/vanskarner/CleanMovie/tree/package_by_component_Secondary)

### Observation
Although the essence of this approach is to **"Bundle business logic and persistence code into a single component "**, I personally find it more appropriate to say **"Bundle all related responsibilities into a single component, excluding everything related to the user interface and delivery mechanisms "**. I mention this because there could be other concepts besides persistence code that could be contained in that coarse-grained component.

# Encapsulation
The general idea of encapsulation is to hide the internal details and show only what is necessary. To exemplify this, all the diagrams above have classes and interfaces that are grayed out to indicate that they are not visible to other packages. 

Let's look at the difference between not applying encapsulation and applying encapsulation:

| Without Encapsulation | With Encapsulation |
| :---: | :---: | 
| ![WithoutEncapsulation](https://github.com/vanskarner/CleanMovie/assets/39975255/51dea5c6-df1c-48a3-a5a2-8972264fb4f7)| ![WithEncapsulation](https://github.com/vanskarner/CleanMovie/assets/39975255/58163a9f-c709-4d38-ad53-531fe4128756) |
| If everything is marked as public, any approach used will be useless and reduced to a simple organizing mechanism instead of encapsulation. | Here there is an adequate management of what is shown and what is not shown, which allows a clear delimitation in each approach. |

## The discipline is not enough
To enforce these approaches and ensure that only certain parts of the code are accessible from other parts, we need more than discipline to achieve this; for example, specifying that presenters cannot directly access repositories without first going through the use cases. To achieve this, we have the following options:

* Using static analysis tools ([NDepend](https://www.ndepend.com/), [Structure101](https://structure101.com/), [Checkstyle](https://checkstyle.sourceforge.io/), [JArchitect](https://www.jarchitect.com/), and others).
* Using the compiler. (Preferable)

It is always recommended to rely on the compiler as much as possible to comply with these approaches.

# Comparison

| Package by Layer | Package by Feature | Port and Adapters | Package by Component |
| --- | --- | --- | --- | 
| :white_check_mark: Good for small or early stage applications. | :white_check_mark: Directly exposes the purpose of the business domain. | :white_check_mark: Simplicity. | :white_check_mark: Hybrid approach of all the previous ones, minimizing their defects. |
| :x: Difficult to scale. | :white_check_mark: Ease of locating code related to a domain. | :x: The infrastructure code could bypass the domain and call another part of the application code. | :white_check_mark: When you need to use some kind of service, there is only one possible destination. |
| :x: Does not reveal the main purpose of the system. | :x: It is possible to cheat and skip levels.||:white_check_mark: Facilitates code management and maintenance |
| :x: It's easy to introduce undesirable dependencies. ||||