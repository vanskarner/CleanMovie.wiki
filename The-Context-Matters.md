<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/El-Contexto-Importa'>Spanish</a>
</div>
<br>

The fact that the project is developed in JAVA allows us to explain this relevant point in this guide.

When referring to context, I'm not talking about the Android framework's Context class 😁, but rather understanding the project's environment to make the most appropriate implementation decisions. For this purpose, we will focus on the [_Package by Component_](https://github.com/vanskarner/CleanMovie/wiki/The-Code-Decoupling#package-by-component) approach, where it is mentioned:

> The project has an attempt at this approach in its branches: package_by_component_Main and package_by_component_Secondary

The word _**attempt**_ is not there by chance, but rather to indicate that it is not possible to achieve the _Package by Component_ goal. For this, the package_by_component_Main branch will be analyzed:

## Expectation

The goal of the package by component approach is ideally to deliver only the component's services through a nice clean interface, hiding the unnecessary implementation details behind the services.

| Service as an entry point | Visible to the consumer |
|--|--|
|![Package By Component- Expectation](https://github.com/vanskarner/CleanMovie/assets/39975255/8c1808c1-9003-48aa-8877-5d61698119a8)|![Service Exposure](https://github.com/vanskarner/CleanMovie/assets/39975255/f8f9e820-a8fb-4ba5-ac91-00b6f0dfc2c0)|

In the package diagram, we observe a part of the project where MovieServices is the entry point to access the movie package services, which must be visible to the consumer as shown in the service exposure image. In the project, the service errors are adapted for use in the app module, as seen [here](https://github.com/vanskarner/CleanMovie/blob/package_by_component_Main/app/src/main/java/com/vanskarner/cleanmovie/ui/errors/ViewErrorTypesModule.java).

## Reality
However, reality shows that other elements, apart from service, are visible when they should not be.

| More than one entry | Elements that should be hidden |
|-|-|
|![Package By Component - Reality](https://github.com/vanskarner/CleanMovie/assets/39975255/54a6ae9e-bab9-4294-a3a7-78da31ecd340)|![Artifacts that should be hidden](https://github.com/vanskarner/CleanMovie/assets/39975255/1e867171-01e8-4f0b-918d-f5fbb98c4698)|

In the package diagram, we can see that the MovieLocalRepository interface is visible when in fact it should not be, as well as the MovieRemoteRepository interface. The elements that should not be visible, but because of the context, cannot be hidden, are those in the image marked with a red rectangle.


Dagger modules, scopes, qualifiers and other configuration items are exceptions because they relate to the [Main Component](https://github.com/vanskarner/CleanMovie/wiki/Main-Component).

## The problem is not Java
The quick answer could be: "Java is the problem because it does not offer more ways to hide elements within the module, unlike Kotlin which offers the _internal_ keyword to specify that a member is visible within the module where it is defined but not outside of it."

The above is not entirely true; although encapsulation in Java 8 (the language used by all the modules in this project) has limitations, we could opt for Java 9 and its module system, which guarantees the encapsulation required by the chosen approach. However, the reality is that Android does not support the Java 9 module system. Therefore, understanding the context implies knowing the most appropriate choices for the specific environment, such as using Kotlin instead of Java in this context.

Besides that, with Kotlin we have a better way to handle asynchronous flows without resorting to external libraries, such as RxJava, among other benefits. We could say that Java is very useful, but not so much in this context (Android).

## Pseudosolutions
If, in spite of knowing the context, one would like to continue with the current development and comply with the chosen approach, the following could be considered:

* Use of static analysis tools: Under these conditions, the use of these tools would be justified.
* Putting all the code in one place: If we put all the code of the movie package together, we could only show what is necessary. However, there would be no separation of concerns as established by the _Package by Component_ approach.
* Further modularization:  At this level, it is an impractical option and would no longer be the desired approach. 

Although all these alternatives address the problem, they do not solve the underlying problem.

## Reflexión

With this section, I do not mean to say that context is everything, but rather that in some situations we must carefully consider the options available when faced with a scenario that requires us to anticipate its possible implications for the project.