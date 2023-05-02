The fact that the project is developed in JAVA allows us to explain this relevant point in this guide.

When referring to context, I'm not talking about the Android framework's Context class 😁, but rather understanding the project's environment to make the most appropriate implementation decisions. To do this, we will focus on the _Package by Component_ approach and the [Code Decoupling – Package by Componente](https://github.com/vanskarner/CleanMovie/wiki/Code-Decoupling#package-by-component) section where it is mentioned:

> The project has an attempt of this approach in its main branch: package_by_component

The word `attempt` is not there by chance, but rather to indicate that it is not possible to achieve the _Package by Component_ goal. Let's analyze the following points:

## Expectation
The expectation is that only the service and its related elements are accessible to the consumer.

| Service as an entry point | Visible to the consumer |
|--|--|
|![PackagePerComponent-Expectation-EXPECTATION](https://user-images.githubusercontent.com/39975255/235013462-afd57454-0da1-4bc2-8063-e9b64f1060c2.png)|![ServiceExposure](https://user-images.githubusercontent.com/39975255/235013928-5f4f438f-af27-44cc-b9e6-ec3d1794e975.png)|

In the package diagram, we observe a part of the project where MovieServices is the entry point to access the movie package services, which must be visible to the consumer as shown in the service exposure image. In the project, errors are wrapped for the app component, as seen [here](https://github.com/vanskarner/CleanMovie/blob/package_per_component/app/src/main/java/com/vanskarner/cleanmovie/errors/ViewErrorTypesModule.java).

## Reality
Reality implies that, apart from the service, some classes and interfaces necessarily have to be visible.

| More than one entry | Classes and interfaces that should be hidden |
|-|-|
|![PackagePerComponent-Reality](https://user-images.githubusercontent.com/39975255/235013420-51ff6d17-e7aa-4883-af01-d4b02c06013c.png)|![image](https://user-images.githubusercontent.com/39975255/235259164-a147c28a-f4af-41bd-97b1-29bd2f085b46.png)|

In the package diagram we can see that the MovieLocalRepository interface is visible, and not only that, if we delve deeper into the code of the movie package we will see that there are more elements within the movie component that should not be visible as shown in the image on the right.

The dagger modules, scopes, qualifiers, and other configuration elements are exceptions because they belong to the [Main Component](https://github.com/vanskarner/CleanMovie/wiki/Main-Component).

## The problem is not Java
The quick answer could be: "Java is the problem because it does not offer more ways to hide elements within the module, unlike Kotlin which offers the 'internal' keyword to specify that a member is visible within the module where it is defined but not outside of it."

The previous statement is not entirely true, although encapsulation in Java 8 (the language used by all modules in the project) has limitations, we could opt for [Java 9 and its module system](https://www.oracle.com/corporate/features/understanding-java-9-modules.html), which guarantees the encapsulation required by the chosen approach. However, the reality is that Android does not support Java 9's module system (at least as of the date of this guide). Understanding the context involves being aware of the most suitable options for the specific environment, such as using Kotlin instead of Java.

In addition to that, with Kotlin, we have a better way of handling asynchronous flows without resorting to external libraries (such as RxJava), among other benefits. This does not mean that Java is useless, as it is widely used in enterprise applications with clean architecture. We could say that _Java is very useful, but not in this context_.

## Pseudosolutions
If, despite knowing the context, we wanted to continue with our current development and comply with the chosen approach, we could consider:

* Use of static analysis tools: Here, the use of these tools would be justified to enforce compliance with the chosen approach.
* Putting all the code in one place: If we put all the code of the "movie" package together, we could only show what is necessary. However, there would be no separation of concerns as established by the _Package by Component_ approach.
* Further modularization: At this level, it is an impractical option.

Although all these alternatives address the problem, they do not solve the underlying problem.
