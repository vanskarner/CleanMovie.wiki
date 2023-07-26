<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Principios-SOLID'>Spanish</a>
</div>
<br>

They are code-level design guidelines for writing software that promote modularity, extensibility and maintainability. Although they are code-level principles, they have a strong influence on component principles, so their concepts reflect that as well.

There are 5 principles:

# Single Responsibility Principle
It establishes that each class, module or software component must have a single clear and specific responsibility, which implies that it must not have additional dependencies or responsibilities that are not related to its main purpose.

| Incorrect Example | Correct Example |
|:---:|:---:|
|![S-Incorrect](https://github.com/vanskarner/CleanMovie/assets/39975255/49fdc520-71a9-4aea-9a61-67340be57e13)|![S-Correct](https://github.com/vanskarner/CleanMovie/assets/39975255/ec5bdfe5-0c4f-400f-9f4b-61b365d12de1)|
| The Worker class defines the methods `generateReport()` and `calculateSalary()`, which provide more than one responsibility and are not directly related to its main purpose. | To comply with this principle, the ReportGenerator and CompensationCalculator classes were delegated responsibility for handling these methods. Now each class has a single clear and specific responsibility. |


# Open-Closed Principle
It aims at extending behavior in an easy way, without having a high impact in the face of change or without modifying the existing code.

|Incorrect Example|Correct Example|
|:---:|:---:|
|![O-Incorrect](https://github.com/vanskarner/CleanMovie/assets/39975255/55115359-effb-40f1-bc5d-97a5ce60c109)|![O-Correct](https://github.com/vanskarner/CleanMovie/assets/39975255/f2e3dea0-6345-4328-874f-d659f27a4c0b)|
| The Specification class defines the attributes and methods for each iPhone model. The problem arises if new specifications different from the established ones are required, since it would imply modifying the code, violating the principle. | To comply with this principle, the Model interface has been created. Then, each time a new model appears, you only have to implement it from the Model interface, as seen in the Plus and Pro models. |

# Liskov’s Substitution Principle
The aim of the principle is to ensure that a subclass can be used as its superclass without generating undesirable effects or errors in the program behavior.

|Incorrect Example|Correct Example|
|:---:|:---:|
|![L-Incorrect](https://github.com/vanskarner/CleanMovie/assets/39975255/7fbeea31-cccf-43cc-a676-4cc1cc2271b9)|![L-Correct](https://github.com/vanskarner/CleanMovie/assets/39975255/e4263512-39b6-4338-9efd-fb2fb50eb405)|
| We have the representation of birds and their most common methods. The behavior of the `fly()` method is expected in birds such as Pigeon and Crow, but is unexpected in the case of Penguin, since it should not have such a method implemented. This violates the principle, since the subclass (Penguin) cannot be used as its superclass (Bird). | To comply with this principle, the _FlyingBird_ interface has been added which contains the `fly()` method and now only birds that have the ability to fly would implement this interface, on the other hand, the Penguin class would only implement of Bird |

# Interface Segregation Principle
This principle establishes that interfaces must be specific and consistent for each client, avoiding the inclusion of unnecessary or confusing functionalities.

|Incorrect Example|Correct Example|
| :---: | :---: |
| ![I-Incorrect](https://github.com/vanskarner/CleanMovie/assets/39975255/6f660c49-d0a3-4aeb-bf76-d41b9112f254) | ![I-Correct](https://github.com/vanskarner/CleanMovie/assets/39975255/f6f2907b-1ddc-49b6-b80e-e1c2b44f83ec) |
|  We have the _Repository_ interface and two classes that implement it; however, the `getRemoteItems()` method is not used in _LocalRepository_ and the `getLocalItems()` method is not used in _RemoteRepository_. This indicates a non-compliance with this principle. | To fulfill this principle, it is necessary to create another interface to better divide the functionalities for each implementation. We now have the _LocalRepository_ and _RemoteRepository_ interface, along with their respective implementations, where the methods are specific and consistent. |

# Dependency Inversion Principle
This principle states that high-level policies should not depend directly on low-level details, but on abstractions.

|Incorrect Example|Correct Example|
|:---:|:---:|
|![D-Incorrect](https://github.com/vanskarner/CleanMovie/assets/39975255/abbd4482-73ab-4013-a6bd-89efb36f5734)|![D-Correct](https://github.com/vanskarner/CleanMovie/assets/39975255/d01e2151-7aad-4706-b220-c0fe2ef3488e)|
| The use case calls _CustomRemoteRepository_ directly, which implies that it is aware of the implementation details of that class, such as the use of frameworks or libraries to carry out its functions. This violates the principle. | To fulfill this principle, we use a _RemoteRepository_ interface as an abstraction to avoid relying on implementation-specific details. Now it is the details, such as _CustomRemoteRepository_, that depend on the high-level policy. |