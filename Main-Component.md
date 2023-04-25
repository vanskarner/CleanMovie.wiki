Let's locate ourselves in the branch: [package_per_layer](https://github.com/vanskarner/CleanMovie/tree/package_per_layer).

Here we have the Gradle module dependency and the component diagram of the package-by-layer project branch (Let's ignore the core module for the moment).

| Gradle Modules Dependency | Component Diagram |
| ------------- | ------------- | 
| ![gmd-layer](https://raw.githubusercontent.com/vanskarner/CleanMovie/package_per_component/diagrams_main_concepts/per_layer/gmd-layer.png) | ![perLayer_ComponentDiagram](https://user-images.githubusercontent.com/39975255/234137255-72c9cf1c-e119-4f08-af89-f6cff3f37523.png)|

Why is this dependency different from the component diagram? If in the end the app Gradle module ends up using software elements from the localData and remoteData modules, as shown in the code:

```java
package com.vanskarner.cleanmovie.di; // Here we are in the app module
import com.vanskarner.localdata.LocalDataModule; // Here is a dependency
import com.vanskarner.remotedata.RemoteDataModule; // Here is a dependency

@Singleton
@Component(modules = {
        ProjectParametersModule.class,
        CoreModule.class,
        DomainModule.class,
        LocalDataModule.class, 
        RemoteDataModule.class,
        ViewModule.class
})
public interface AppComponent extends AndroidInjector<App> {

    @Component.Factory
    interface Factory {
        AppComponent create(@BindsInstance Context context);
    }

}
```
The answer is that the MAIN component is missing from the diagram.

![SecondaryComponentDiagram-COMPONENT_DIAGRAM_WITH_MAIN](https://user-images.githubusercontent.com/39975255/234411779-c2cae123-4731-47fe-a49d-434eef474eb8.png)

Also, let's remember that the Gradle module dependencies don't always represent the dependencies in the components; they are different approaches.

## Concept
The Main Component is responsible for setting up initial conditions and configurations, gathering all external resources, and then handing control over to the high-level policy of the application.

## Content
This component is composed of all the factories, strategies, global installations, and dependency injection frameworks used in the project. Therefore, the modules and the generated code are this component in action. Another point to consider is that they are not only found in the production code, but also in the test code.

| Dependency injection frameworks | Core | Domain |
| ------------- | ------------- |  ------------- |
|![MainComponent-COMPONENT_MAIN](https://user-images.githubusercontent.com/39975255/234414290-b888c427-08f9-4f69-bf5c-65fe1ca9f235.png) |![MainCore](https://user-images.githubusercontent.com/39975255/234415367-96b40b87-442f-4263-ab5e-1f0a8f022dad.png)|![MainDomain](https://user-images.githubusercontent.com/39975255/234415284-effc1a7d-814a-479d-afd7-063daac99b72.png)|

| RemoteData | LocalData | App |
| ------------- | ------------- |  ------------- |
|![MainRemoteData](https://user-images.githubusercontent.com/39975255/234414928-379b65a8-8394-4572-a388-5a1282e7fbc4.png)|![MainLocalData](https://user-images.githubusercontent.com/39975255/234415078-eb0abc65-60b2-42ca-a3dc-57fe3a7063c0.png)|![MainApp](https://user-images.githubusercontent.com/39975255/234415506-4486f7af-9a8e-40e8-a313-856208a48930.png)|

It is valid to have multiple Main Components, one for each application configuration, such as for development, production, and testing. It is even possible to have one for each country, jurisdiction, or customer.

## Conclusion
When considering Main as a plug-in component that lies behind an architectural boundary, the configuration problem becomes more manageable.