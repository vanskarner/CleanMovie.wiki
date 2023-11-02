<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Resumen-del-Proyecto'>Spanish</a>
</div>
<br>

_Clarification: The relevance of this wiki and the project is not about what this system does, but its creation is primarily about demonstrating and connecting the key concepts of clean architecture into a functional system._

# Basic information

- IDE: Android Studio Giraffe | 2022.3.1
- Language: Java
- Compatibility: API 21 (5.0) - API 31 (13.0)
- Description: This project aims to demonstrate the different ways to implement the clean architecture in a functional system. These implementations are designed to ensure that the proposed solutions or features are compatible from the minimum version to the latest version, while maintaining an overall focus on their applicability.

# Branches

This project has 4 branches and represents the way the code has been decoupled, but all the branches do the same thing only with some small differences:

## Package by Component - Main
You can see the diagrams, tests and metrics of this branch [here](https://github.com/vanskarner/CleanMovie/wiki/Branch:-package_by_component_Main).

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/6d542b6d-1042-4447-be61-e38b3778539b" alt="Package By Component - Main" style="display: block; margin: auto;">
</p>

This branch follows the architectural approach: "Package by Component", and differs from the other branches in the sense that the repository changes from being a collection of business objects to a collection of business critical data, where the repository no longer has dependencies to business objects, but instead, to simple data structures. This feature eliminates the need for mappings in the Movie component.

I believe that this branch stands out from the rest of the others and is best suited to the concept of the company's business rules as a small encapsulated set of business rules.

## Package by Component - Secondary

You can see the diagrams, tests and metrics of this branch [here](https://github.com/vanskarner/CleanMovie/wiki/Branch:-package_by_component_Secondary).

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/6d542b6d-1042-4447-be61-e38b3778539b" alt="Package By Component - Secondary" style="display: block; margin: auto;">
</p>

This branch follows the architectural approach: "Package by Component". Here the repositories have dependencies with the business objects, being necessary a mapper between the business objects and the data structures. The intention of this approach is to expose the business rules services.

## Package by Feature

You can see the diagrams, tests and metrics of this branch [here](https://github.com/vanskarner/CleanMovie/wiki/Branch:-package_by_feature).

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/2558784a-876b-4834-9079-35e2f02a75b6" alt="Package By Feature" style="display: block; margin: auto;">
</p>

This branch follows the architectural approach: "Package by Feature". Here the repositories have dependencies with the business objects, being necessary a mapper between the business objects and the data structures. The intention of this approach is not to expose the services as it does package by component but to expose the presentation services.

The AndroidView component is a specific component that consumes the services of the Movie component and does not condition the architecture, since this is independent of the detail.

## Package by Layer

You can see the diagrams, tests and metrics of this branch [here](https://github.com/vanskarner/CleanMovie/wiki/Branch:-package_by_layer).

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/2f2d9001-032b-49a2-bbe2-09b05072be92" alt="Package By Layer" style="display: block; margin: auto;">
</p>

This branch follows the architectural approach: "Package per Layer". Here the repositories have dependencies with the business objects being necessary a mapper between the business objects and the data structures. The intention of this approach is the separation from a technical perspective of the components.

# Common Components in Any Project

## Core Component

It is common to find a component called "core" in any project, although it can also be called by other names such as "common" or "base". Its main purpose is to host shared software artifacts that are used by various components in the system.

In this project, the core component is the same for all branches:

![Core Component](https://github.com/vanskarner/CleanMovie/assets/39975255/a9358a83-e6e1-4253-b98a-51ffd8a5049e)

In relation to the function that this component addresses in the project, it is important to highlight the following:

- It uses functional programming for both synchronous operations (Result) and asynchronous operations (FutureResult and FutureSimpleResult). These mechanisms are called Monad and encapsulate a value or a function in a context, providing operations to work with it in a modular and functional way, to handle side effects, to represent computations with state or errors, and to compose operations in an elegant and safe way.

- It uses abstractions such as FutureResult and FutureSimpleResult for asynchronous operations, this allows the flexibility to change the framework as needed. In this case, we are using RxJava on the detail side.

- Although the RxFutureFactory interface is an abstraction, it is related to the detail, since it has dependencies to RxJava and will be used only by the detail, specifically by the MovieRemoteRxRepository and MovieLocalRxRepository implementations of each branch.

### Testing
These are the core component tests and are the same in all branches:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/29da291d-9439-40e1-ab36-67b85bf6aaed" alt="Local Tests in com.vanskarner.core" style="display: block; margin: auto;">
</p>

## Main Component

Any project has a Main component, which is in charge of establishing the conditions and configurations of the project.

In this project, the Main component in all the branches is represented by the main package located inside the gradle module "app" and the dependency relationships are represented by the dependency that this package has with the other main packages and dagger modules located in the other components. While the difference of the component in the different branches lies in how this configuration has been arranged. 

This component is also composed of all factories, strategies, global facilities and dependency injection frameworks. Review the [Main Component](https://github.com/vanskarner/CleanMovie/wiki/Main-Component) section.

# Analysis
The static analysis tool for Java code called [**JArchitect**](https://www.jarchitect.com/) in its version _2023.1.0_ has been used. This tool offers a set of predefined rules, metrics and graphs useful for analysis, providing a comprehensive view of the state of a project.

Each branch has the results of its own analysis located in the root of the project, inside the _architecture_resources_ folder in which there is a compressed file with a name similar to: **_MetricsBy..._**.rar. This compressed file contains:

- _**MetricsBy...**_.jdproj: This is the file provided by JArchitect when saving the analysis of a project. Use the JArchitect tool on your computer to open this file type.

- _**QueryResultBy...**_.htm: This file contains the rules in CQLinq syntax used in the project analysis. The rules in this file are not checked here, but in the HTML report generated when analyzing the project, as this file only contains the set of rules used.

- _**JArchitectOutBy...**_: This folder contains the result of the analysis made by the JArchitect tool, here you can also find the html report called: _**JArchitectReport.html**_, which contains all the metrics, charts and graphs about the project.

## Other Concepts

I have found it useful to include information on these additional concepts, which you will find when viewing the report or using **JArchitect** and which are not found in the book Clean Architecture: A Craftsman's Guide to Software Structure and Design.

### Relational Cohesion
One of the first books to address cohesion in the field of software engineering is **Structured Design: Fundamentals of a Discipline of Computer Program and Systems Design** (1979) by Edward Yourdon and Larry L. Constantine.

This cohesion refers to the degree to which all the elements of a component are related to each other. In other words, a component has high relational cohesion if all its component elements are strongly related.

The following formula has been extracted from Jarchitect's [Definition of Metrics](https://www.jarchitect.com/Metrics)

| Formula | Description |
| --- | --- |
| $H=\displaystyle\frac{(R+1)}{N}$ | **H**: Relational Cohesion <br> **R**: Number of type relationships that are internal to the component <br> **N**: Number of component types |

The suggested ideal range for this metric is: 1.5 < H < 4.0

In my perspective this metric can help to understand if the artifacts contained in a component share a meaningful reason to be together. However, keep in mind that a metric is only a reference, and in some cases, it may be necessary to adjust the scale or formula according to the specific needs of the project.

### Technical Debt
 
For a better understanding of this concept, we recommend reading Martin Fowler's article available at: [TechnicalDebt](https://martinfowler.com/bliki/TechnicalDebt.html).

In a simplified form, technical debt represents the future cost associated with choosing quick fixes or shortcuts in software development instead of following good development practices that would require more time or resources in the short term. This technical debt can accumulate as developers make decisions that, for example, may involve poorly structured code, lack of documentation, omission of quality testing, among others. Over time, this debt can make the code more difficult to maintain and extend, resulting in increased costs in the long run.

JArchitect measures this debt by specifying the following:
<blockquote>
<p>Both the technical-debt and annual-interest of an issue are measured in man-time.</p>
<ul>
  <li>The technical-debt is the estimated man-time that would take to fix the issue.</li>
  <li>The annual-interest is the estimated man-time consumed per year if the issue is left unfixed. This provides an estimate of the business impact of the issue.</li>
</ul>
<footer>- JArchitect, <a href="https://www.jarchitect.com/Doc_TechnicalDebt">Compute and Manage the Technical Debt with JArchitect</a></footer>
</blockquote>

The formula in charge of the technical debt is specific to the tool, this tool classifies which types of failures are considered as Technical Debt based on its rules to calculate its estimation. Additionally, the configuration of this debt can be adjusted from JArchitect > Project Properties > Issues and Debt.

# Variations

Don't just follow the proposed solutions in all the branches available in the project, since there are multiple valid ways to implement the code. For example, they are free to change the error handling or propagation, the use of the Value Objects pattern, the use of a single repository (whose implementation uses the existing ones) or even vary the layout of the configuration elements of the Main component. The essential thing is that any modification or variation they make must remain aligned with the main concepts of the clean architecture.