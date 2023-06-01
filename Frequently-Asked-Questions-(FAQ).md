### 1. **Why did the project resort to modularization instead of just using the app module and maintaining separation of concerns within that single module?**

|Package by Layer|Package by Component|
|-|-|
|![image](https://user-images.githubusercontent.com/39975255/236336171-80ff4298-4dbc-48b3-a704-e13b5a4ed7a4.png)|![image](https://user-images.githubusercontent.com/39975255/236336203-0286a9bd-18b1-4286-b0eb-122e7e4c3a59.png)|

The problem with putting all the code in a single module (app) is that it wouldn't be possible to show only what is necessary between components. There could be scenarios where the presenter could directly access the repository without having to navigate through the domain, which means we could skip levels.

Initially, it is recommended to have a project with a single module; however, as it evolves and grows with the involvement of multiple programmers, modularization becomes increasingly important. Therefore, modularization helps improve scalability, code readability, code quality, maintainability, and facilitates separation of concerns.

### 2. **Could the _@Inject_ annotation on classes be considered a form of dependency towards Dagger?**

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/236037283-b1ead30a-df39-44f4-b7a8-4a9b629fac94.png" alt="Descripción de la imagen" style="display: block; margin: auto;">
</p>

No, **_@Inject_**, along with **_@Named_**, **_Provider_** (not to be confused with Dagger's @Provides), **_@Qualifier_**, **_@Scope_**, and **_@Singleton_**, belong to the standard Java extension package known as javax and provide additional functionalities beyond those included in the Java base package.

You can find **_javax.inject_** at: https://mvnrepository.com/artifact/javax.inject/javax.inject

### 3. **Wouldn't it be _"cleaner"_ if classes were not aware of annotations?**

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/236076417-395ec4df-fa7f-45ac-aa26-a765533c2023.png" alt="Inject-Qualifier" style="display: block; margin: auto;">
</p>

The use of these annotations from the **_javax.inject_** package does not violate any rules, although I do consider it would be _"cleaner"_ to place them in configuration modules (Dagger modules). For example, in the given scenario, if we wanted [UpcomingPresenter](https://github.com/vanskarner/CleanMovie/blob/package_per_component/app/src/main/java/com/vanskarner/cleanmovie/features/movie/upcoming/UpcomingPresenter.java) to be unaware of the annotations, we would change from **_@Binds_** to **_@Provides_** in the [UpcomingModule](https://github.com/vanskarner/CleanMovie/blob/package_per_component/app/src/main/java/com/vanskarner/cleanmovie/features/movie/upcoming/UpcomingModule.java) module and define its dependencies as follows:

```java
@Module
public abstract class UpcomingModule {

    @Binds
    @PerFragment
    abstract UpcomingContract.view bindView(UpcomingFragment fragment);

    @Provides
    @PerFragment
    static UpcomingContract.presenter providePresenter(
            UpcomingContract.view view,
            MovieServices movieServices,
            @UpcomingQualifiers.FilterList List<MovieModel> upcomingList,
            @UpcomingQualifiers.FullList List<MovieModel> fullUpcomingList,
            ViewErrorFilter viewErrorFilter) {
        return new UpcomingPresenter(view, movieServices, upcomingList, fullUpcomingList, viewErrorFilter);
    }
   //...
}
```
And thus, the presenter would be free from annotations (the same could be done with use cases, repository implementations, etc.):

```java
class UpcomingPresenter implements UpcomingContract.presenter {

    private final UpcomingContract.view view;
    private final MovieServices movieServices;
    private final List<MovieModel> upcomingList;
    private final List<MovieModel> fullUpcomingList;
    private final ViewErrorFilter viewErrorFilter;

    public UpcomingPresenter(
            UpcomingContract.view view,
            MovieServices movieServices,
            List<MovieModel> upcomingList,
            List<MovieModel> fullUpcomingList,
            ViewErrorFilter viewErrorFilter) {
        this.view = view;
        this.movieServices = movieServices;
        this.upcomingList = upcomingList;
        this.fullUpcomingList = fullUpcomingList;
        this.viewErrorFilter = viewErrorFilter;
    }
}
```
The use of **_@Provides_** allows the Dagger module to be the only one aware of these annotations; however, the reason why **_@Binds_** is recommended is that it generates less code and is more efficient than **_@Provides_**. Additionally, **_@Binds_** is used to indicate to Dagger which implementation should be used for an interface.

Both solutions are valid, although I consider **_@Provides_** to be _"cleaner"_ because it frees the classes from knowing these annotations. However, I would like it to not have these disadvantages.

### 4. **What is the difference between RxJava and Coroutines in the clean architecture?**

RxJava is a library, while Coroutines are a Kotlin extension, and if we recall, clean architecture is characterized by being "Independent of Frameworks". In the case of Coroutines, this is not a problem, whereas integrating RxJava into the architecture does pose a problem because it is a library.

Uncle Bob talks about RxJava (2015) in: https://blog.cleancoder.com/uncle-bob/2015/08/06/LetTheMagicDie.html

### 5. **What happens to applications that integrate RxJava into their architecture?**

The problem with this is that if there is a need to change frameworks or if the framework becomes discontinued, it will require making a significant number of changes throughout the entire project. Therefore, it is important to evaluate whether the cost of the change justifies the benefits obtained.

RxJava is great, as it greatly simplifies the handling of asynchronous flows and saves a lot of time. However, let's not forget the [characteristics of a clean architecture](https://github.com/vanskarner/CleanMovie/wiki/Characteristics-of-a-Modern-Clean-Architecture). With this, I don't mean that you shouldn't use RxJava, but that you can use it on the detail side.

### 6. **What does it mean for an architecture to be tightly coupled or dependent on a framework?**

For example, if in the services of the movie component, I set the functions to return RxJava types, I will be forcing other components that use the movie component to depend on RxJava.

| componentes | código |
|-|-|
|![image](https://user-images.githubusercontent.com/39975255/236359079-02c98c0d-f418-4b79-a795-6d51be3c340f.png)|![image](https://user-images.githubusercontent.com/39975255/236359470-90afac26-3888-404d-90e0-581619f1fc3b.png)|

On the other hand, it is perfectly valid to use libraries or frameworks on the implementation details side without creating a dependency.

### 7. **In the context of Android, how is the idea of "Leveraging the compiler to enforce the chosen approach" interpreted?**

In Android, Gradle is the tool used to build projects and compile the source code of an application into an APK file. Therefore, we can leverage Gradle to enforce the chosen approach. Additionally, we can also rely on language features or capabilities, such as using 'internal' in Kotlin to encapsulate elements within a module.

### 8. **Only one programming paradigm?**

Absolutely not. The idea that everything is an object (object-oriented programming) is a fallacy. In a project, there are times when we need simple data structures, while in other parts, functional programming is more useful. Multiparadigm languages are an example of the need to integrate all these conceptual models.

### 9. **Could the concepts related to clean architecture (SOLID, decoupling of code, etc.) be considered over-engineering and not justify their benefits?**

Certainly not. All the concepts covered in clean architecture aim, in general, to reduce the lifetime cost of the system and increase the productivity of the programmer or development team. The concepts and principles of clean architecture will define the simplicity of our system.

### 10. **What is the importance of testing in the context of clean architecture? Do tests follow the dependency rule?**

Testing helps ensure software quality, validate changes, maintain architectural integrity, and facilitate refactoring; Furthermore, like other components, tests also follow the dependency rule and their role is to support development. The reasons for the importance of tests in a clean architecture can be summarized as follows:

* Functionality verification: The tests allow verifying that the software meets the established functional requirements. Through extensive testing, bugs in the code can be detected and fixed before the system is deployed to production.

* Validation of the integrity of the changes: Testing helps ensure that changes or modifications made to the software do not introduce new bugs or cause unwanted effects in other parts of the system. By running tests after each change, you can verify that the system is still working correctly.

* Maintenance of clean architecture: Testing is an effective tool to ensure that clean architecture remains intact over time. By having unit, integration and acceptance tests, you can identify design problems, violations of principles and bad architectural practices. This helps maintain code modularity, scalability, and readability as the project evolves.

* Living documentation: Tests act as a form of live documentation of the system. They provide concrete examples of how each component is expected to work and how they interact with each other. This makes the system easier for developers, test teams, and other team members to understand.

* Facilitates refactoring: Clean architecture encourages continuous refactoring to improve code quality. Tests allow making changes to the design or implementation without fear of introducing errors. By running tests after refactoring, it can be ensured that the system continues to function correctly.