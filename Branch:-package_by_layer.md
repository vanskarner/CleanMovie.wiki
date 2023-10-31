<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Rama:-package_by_layer'>Spanish</a>
</div>

# Gradle Modules Dependency

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a7fdfcab-5c1a-4250-9104-2df4317526ff" alt="Gradle Modules Dependency" style="display: block; margin: auto;">
</p>

# Components

In all component diagrams, the rectangles labeled 'UI/Presentation' and 'Data' are used simply as a way of grouping these related components. So for organizational purposes, the dependency representation of these components and the Core component has been simplified to a single line, as doing so for each component would create a lot of visual clutter.

| Simplified | Showing Main Component |
|:---:|:---:|
| ![Simplified component diagram](https://github.com/vanskarner/CleanMovie/assets/39975255/b6150104-2f58-4fc3-bcf3-a1314bd62308) | ![Component diagram with main](https://github.com/vanskarner/CleanMovie/assets/39975255/2f2d9001-032b-49a2-bbe2-09b05072be92) |

## Main Component

The main component is made up of the module configuration and also includes auto-generated code from the dependency injection framework.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/2ce9c531-653d-4a98-825c-57cf4e519b86" alt="Main Component Configuration" style="display: block; margin: auto;">
</p>

## Domain Component

The Movie component is represented by the _com.vanskarner.domain_ package, as shown in the following diagram:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/90fcd86f-9962-42de-a842-5c8f249b7b67" alt="Class diagram of the Domain component" style="display: block; margin: auto;">
</p>

### Service Exposure

These are the software artifacts that are visible to the client or consumer of this component:

![Service Exposure](https://github.com/vanskarner/CleanMovie/assets/39975255/8a9cb29f-7f85-4ca2-8aea-25f19f6f6127)

### Domain dependencies

This diagram shows the dependency of the Domain component on the Core component:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a61bec11-7b3b-4694-8ead-ea5ca7dc7642" alt="Domain component dependencies" style="display: block; margin: auto;">
</p>

### Testing

#### Locals

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/98581db9-1ac3-495f-a429-26797bf0788b" alt="Local Tests in com.vanskarner movie" style="display: block; margin: auto;">
</p>

## RemoteData Component

The RemoteData component is represented by the _com.vanskarner.remotedata_ package, as shown in the following diagram:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/dec648ca-4fb5-4d13-83ad-a53028b62114" alt="Class diagram of the RemoteData component" style="display: block; margin: auto;">
</p>

### RemoteData Dependencies

This diagram shows the dependency of the RemoteData component on the Domain and Core components:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/ab0c6a52-f5bb-416a-970d-e2afdedf59e1" alt="RemoteData component dependencies" style="display: block; margin: auto;">
</p>

### Testing

#### Locals

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/350f1d7c-4d5f-46c2-9365-19e2734cfe62" alt="Local Tests in com.vanskarner.remotedata.movie" style="display: block; margin: auto;">
</p>

## LocalData Component

The LocalData component is represented by the _com.vanskarner.localdata_ package, as shown in the following diagram:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/585b7fbb-31a0-4917-8d6a-a2ff791d92c2" alt="Class diagram of the LocalData component" style="display: block; margin: auto;">
</p>

### LocalData Dependencies

This diagram shows the dependency of the LocalData component on the Domain and Core components:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/299c4b5e-cc5b-4775-9539-cb86fe12ea7c" alt="LocalData component dependencies" style="display: block; margin: auto;">
</p>

### Testing

#### Locals

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/5f845072-3986-4998-84be-c29f728af0b5" alt="Local Tests in com.vanskarner.localdata.movie" style="display: block; margin: auto;">
</p>

#### Instrumented

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/c2e1743e-c3f9-49da-ba01-bc6401e3300b" alt="Instrumented Tests in com.vanskarner.localdata.movie" style="display: block; margin: auto;">
</p>

## UI Components

The UpcomingUI, UpcomingDetailUI and FavoritesUI components are represented by the upcoming, upcomingDetail and favorites packages, respectively:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/9fbb698d-c6aa-444c-9128-78477af33497" alt="Class diagram of the UI components" style="display: block; margin: auto;">
</p>

### UI Dependencies

This diagram shows the dependency of the UI components on the Domain component:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/da9f0029-91a2-4f89-bbb4-e8a5b74f794e" alt="UI component dependencies" style="display: block; margin: auto;">
</p>

### Testing

#### Locals

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/5ae5350f-649c-42c0-a48b-b14ec1b989dd" alt="Local Tests in com.vanskarner.cleanmovie.ui.movie" style="display: block; margin: auto;">
</p>

#### Instrumented

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/72b0a1e5-e7a9-405c-9ed5-6b8d653a01d8" alt="Instrumented Tests in com.vanskarner.cleanmovie" style="display: block; margin: auto;">
</p>

# Metrics

## Application

Summary of application metrics.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/1ec5fef0-8498-47bb-956b-406f9ce68fad" alt="Application Metrics in this Branch" style="display: block; margin: auto;">
</p>

## Instability/Abstraction Graph

All gradle modules are located in this graph.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/e5892466-3232-4528-abc2-7153119e11b2" alt="Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### Core

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/494e0157-fa33-4072-87f1-39aeaffac170" alt="Core Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### Domain

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/5095d1af-878d-45c3-8dc8-edd859b71101" alt="Domain Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### RemoteData

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/1fdd701b-6c62-4297-9838-9af67e2c518c" alt="RemoteData Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### LocalData

While this component is placed outside the green band, this is expected due to the way this type of approach is decoupled. In fact, the more features that are added, it will be normal to see it within this band; however, it may be undesirable for analysis. Therefore, the best way to analyze it might be separately for each package representing each added feature.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/c5e63ed6-0e2f-4aef-a9e3-da5309364330" alt="LocaData Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### App

Although the gradle module "app" is placed outside the green band, it is important to note that a gradle module does not always represent a component. In fact, the gradle "app" module houses both the Main component and the UI components, such as: upcoming, upcomingDetail and favorites. 

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/43b88b68-5740-4c59-ab86-ec2a6774a2a1" alt="App Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

Therefore, each UI component could be analyzed. For this purpose, a rule called _"Distance from main sequence in UI components"_ has been designed to calculate the metrics Instability, Abstraction and Distance from Main Sequence:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/13d80857-a37b-4956-a36d-df5e7d430b69" alt="UI Component Metrics" style="display: block; margin: auto;">
</p>