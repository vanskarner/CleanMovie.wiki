<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Pruebas'>Spanish</a>
</div>
<br>

<p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/4bbe8a10-66a6-489b-91a7-9dfae047a39f" alt="Testing" style="display: block; margin: auto;"></p>

Every good architecture has tests that help ensure software quality, validate changes, maintain the integrity of the architecture and facilitate refactoring. 

# Aspects
* Tests, like production code, use SOLID principles and component principles.
* They follow the Clean Architecture dependency rule.
* Its function is to support development and not operation.
* A test that is difficult to prove is generally poorly designed.
* All tests are the same from an architectural point of view.

# Types of software testing
Although all tests are the same from an architectural point of view, different types can be distinguished depending on the context:

|Tests|Description|
|---|---|
|Units|Individual verification of methods or functions of classes, components or modules used by the software.|
|Integration|Joint verification of the different modules or services used by the software.|
|Functional|Verification of business requirements, expecting only the result of an action and neglecting the intermediate states necessary to complete that action.|
|Integrals|Verification of the different user flows, so that they work as intended, this is done by replicating the user's behavior with the system.|
|Acceptance|Verification of satisfaction of business requirements by running the entire application during testing, these are tests that simulate user behavior and even measure performance.|
|Performance|Verification of system performance under a given workload to measure its responsiveness.|
|Smoke|Verification of the main functions of the system to ensure its operation as intended through simple and quick tests.|

# Types of test doubles
A test double is a version of a class designed specifically for testing. It is intended to replace the real version of a class in testing. 

|Type|Description|
|---|---|
|Fake|It has a functional implementation to satisfy only the test.|
|Mock|It emulates the behavior and may pass or fail depending on whether its methods were called correctly.|
|Stub|It does not include logic and only returns what has been programmed.|
|Dummy|It needs only to be passed but not to be used, usually as a parameter.|
|Spy|Collects additional information, such as the number of times a specific method was called.|

# Test Driven Development (TDD)
Definitely, when talking about software testing, the concept of TDD comes to mind. TDD is a school of programming thought based on writing the tests first and then the code to satisfy those tests, so it is common that the first time a test is run it fails because the code needed to pass the test has not yet been written.

|Representation|
|---|
|![image](https://github.com/vanskarner/CleanMovie/assets/39975255/b69b871c-7f8f-4053-a8f0-0c71248ab6b4)|
|This continuous and repetitive development ensures that the code is always tested and maintains quality over time.|