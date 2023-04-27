<sup>Note: These approaches were adapted according to the project's context.</sup>

When we have to design and apply an architectural style to the project, we can come across these approaches:

# Package by Layer
We separate our source code based on what it does from a technical perspective.

We can find two ways in this approach:
1. Paquete by Layer - Strict: Layers depend only on the adjacent lower layer. Dependency arrows should always point downwards.
1. Paquete by Layer: In this way, layers depend on high-level policies. The project uses this approach in its branch: [package_per_layer](https://github.com/vanskarner/CleanMovie/tree/package_per_layer)

The central idea of this approach is: _"To separate the code from a technical perspective,"_ and that is precisely what is visualized in each diagram.

| Package Per Layer - Strict | Package Per Layer |
| ------------- | ------------- | 
|![package-per-layer-strict3](https://user-images.githubusercontent.com/39975255/234707923-7ff53b7d-d4ac-4d24-b5fd-7927f5d9890c.png)|![package-per-layer3](https://user-images.githubusercontent.com/39975255/234708015-7a72d0fd-33ec-42cf-966b-ce3818d10e0c.png)|

# Package by Feature
We separate the source code based on domain-related characteristics, also known as _"organization by domain function"_. Everything is placed in a single package instead of being divided into multiple packages, and all classes and modules in that package perform domain-related functionality.

![package-per-feature2](https://user-images.githubusercontent.com/39975255/234435271-dd891761-0c1e-4630-a94e-7231f71a1d55.png)

# Ports and Adapters
We organize the code taking into account that the codebase is only composed of an interior (domain) and an exterior (infrastructure). It is very similar to the package-by-layer approach in its second form, but it uses the concepts of ports and adapters from the [Hexagonal Architecture](https://web.archive.org/web/20060711221010/http://alistair.cockburn.us:80/index.php/Hexagonal_architecture)

![port-adapters3](https://user-images.githubusercontent.com/39975255/234708452-c15b68e0-e7c6-4456-bbb6-0c2c2e343e2e.png)

# Package by Component
This approach consists of separating the code based on its accessibility and grouping all responsibilities related to a component in a single Java package. We separate the business logic and persistence code into a single component, while maintaining separation of concerns within the component. 

The code related to the user interface is kept separate from the general components, which facilitates code management and maintenance.

![package-per-component3](https://user-images.githubusercontent.com/39975255/234708582-55110224-dbe3-45c4-a210-61c3397edf68.png)

The project has an attempt of this approach in its main branch: [package_per_component](https://github.com/vanskarner/CleanMovie/tree/package_per_component)

### Observation
Although the essence of this approach consists in: _"Grouping business logic and persistence code into a single component"_, I personally believe it is more appropriate to say: _"Grouping all related responsibilities into a single component, keeping out anything related to the user interface or delivery mechanisms."_ I mention this because there may be other concepts besides persistence code that could be contained in that coarse-grained component.

# Encapsulation
If you have noticed in the previous diagrams, there are classes that have a gray color. This is to highlight that they should not be visible to other packages and thus keep details hidden or only show what is necessary.

If you mark all classes as public types, the approach you use to organize the code will be useless. They will only be mechanisms for organization instead of encapsulation.

| Without Encapsulation | With Encapsulation |
| ------------- | ------------- | 
|![withoutEncapsulation](https://user-images.githubusercontent.com/39975255/234713740-545b7c6f-bdd2-427b-8a77-5e5a6d47732e.png)|![WithEncapsulation](https://user-images.githubusercontent.com/39975255/234709960-034ee398-60ac-4d29-9088-4c9bbbf2845a.png)|

## The discipline is not enough
To meet these approaches and ensure that only certain parts of the code are accessible from others, we need more than just _"discipline"_ to realize this architectural principle. There needs to be a way to specify, for example, that presenters should not be able to directly access repositories. To achieve this, we have the following options:

* Using static analysis tools ([NDepend](https://www.ndepend.com/), [Structure101](https://structure101.com/), [Checkstyle](https://checkstyle.sourceforge.io/), and others). (Not convenient)
* Using the compiler. (Preferable)

It is always recommended to rely on the compiler whenever possible to comply with these architectural principles.

# Comparison
If we compare all the approaches seen, we arrive at this:

| Package by Layer | Package by Feature | Port and Adapters | Package by Component |
| ------------- | ------------- | ------------- | ------------- | 
|:white_check_mark: It is good for applications that are small or in their early stages.|:white_check_mark: Directly exposes the purpose of the business domain.|:white_check_mark: Simplicity in the organization.|:white_check_mark: This is a hybrid approach of all the above, minimizing their shortcomings.|
|:x: Difficult to scale: If the software grows in scale and complexity, it will have to be modularized much more.|:white_check_mark: Ease of locating code related to a domain.|:x: The infrastructure code could bypass the domain and call another part of the application code.|:white_check_mark: When you need to use some kind of service, there is only one possible destination.|
|:x: Does not reveal the main purpose of the system.|❌ It is possible to cheat and skip levels.||:white_check_mark: It is similar to what could end up towards a Service-Oriented Architecture.|
|:x: It's easy to introduce undesirable dependencies.||||
