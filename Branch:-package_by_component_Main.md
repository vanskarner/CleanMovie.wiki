<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Rama:-package_by_component_Main'>Spanish</a>
</div>
<br>

# Gradle Module Dependency

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/5aad8bb6-9483-49f0-84a0-eda1010608a7" alt="Gradle Modules Dependency" style="display: block; margin: auto;">
</p>

# Components

In all component diagrams, the rectangle labeled 'UI/Presentation' is used simply as a way of grouping these related components. So for organizational purposes, the dependency representation of the 'UI/Presentation' components and the Core component has been simplified to a single line, as doing so for each UI component would create a lot of visual clutter.

| Simplified | Showing Internal Structure of the Movie Component |
|:---:|:---:|
| ![Simplified component diagram](https://github.com/vanskarner/CleanMovie/assets/39975255/a16ad6fc-ef8f-4d24-9e34-9c3fb77ec9a8) | ![Diagram of components showing internal structure](https://github.com/vanskarner/CleanMovie/assets/39975255/b564c5b1-8308-4a17-b9b8-6f080f927248) |

| Showing Main Component |
|:---:|
| ![Component diagram with main](https://github.com/vanskarner/CleanMovie/assets/39975255/6d542b6d-1042-4447-be61-e38b3778539b) |

## Main Component

The main component is made up of the module configuration and also includes auto-generated code from the dependency injection framework.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/cee67538-f8b0-4471-bc27-0c8dea9e632e" alt="Main Component Configuration" style="display: block; margin: auto;">
</p>

## Movie Component

The Movie component is represented by the _com.vanskarner.movie_ package, as shown in the following diagram:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/bc756acb-aad5-448f-a752-6659e8a7e65b" alt="Movie Package Class Diagram" style="display: block; margin: auto;">
</p>

Note that both local and remote persistence depend on the business logic package, as shown in the internal structure of the Movie component in the component diagram.

### Service Exposure

These are the software artifacts that are visible to the client or consumer of this component:

![Service Exposure](https://github.com/vanskarner/CleanMovie/assets/39975255/f8f9e820-a8fb-4ba5-ac91-00b6f0dfc2c0)

### Movie Dependencies

This diagram shows the dependency of the Movie component on the Core component:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/be599280-c1c1-43f5-8937-334f1a2ba346" alt="Movie Component Dependency" style="display: block; margin: auto;">
</p>

### Testing

#### Locals

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/d60e79d1-9fb1-4f12-b652-c3f9841c1862" alt="Local Tests in com.vanskarner movie" style="display: block; margin: auto;">
</p>

#### Instrumented

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a3f61623-d6e5-4ea9-ad71-156fe19c974b" alt="Instrumented Tests in com.vanskarner.movie.persistence.local" style="display: block; margin: auto;">
</p>

## UI Components

The UpcomingUI, UpcomingDetailUI and FavoritesUI components are represented by the upcoming, upcomingDetail and favorites packages, respectively:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/3cc2f7a6-72a8-4e1a-a90d-61e14ce8276e" alt="UI class diagram" style="display: block; margin: auto;">
</p>

### UI Dependencies

This diagram shows the dependency of the UI components on the Movie component:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/e446597d-5204-4278-b8f0-aea44caca83d" alt="UI component dependencies" style="display: block; margin: auto;">
</p>

### Testing

#### Locals

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/6f5d15fe-0e49-46f8-8e38-66c8f1a81a22" alt="Local Tests in com.vanskarner.cleanmovie.ui.movie" style="display: block; margin: auto;">
</p>

#### Instrumented

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a00684bb-6d87-4761-bbeb-426f47e09037" alt="Instrumented Tests in com.vanskarner.cleanmovie.ui.movie" style="display: block; margin: auto;">
</p>

# Metrics

## Application

Summary of application metrics.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/cca18288-91f2-450e-bf55-b37286a4bd22" alt="Application Metrics in this Branch" style="display: block; margin: auto;">
</p>

## Instability/Abstraction Graph

All gradle modules are located in this graph.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/d53b82e6-8b1a-4e2f-89e7-8828974283d6" alt="Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### Core

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/f6d4339a-997e-4c23-8570-ef82cfaeac8e" alt="Core Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### Movie

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/53f5f3d3-03be-4f1e-ac50-d4ecca3511ef" alt="Movie Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### App

Although the gradle module "app" is placed outside the green band, it is important to note that a gradle module does not necessarily always represent a single component. In fact, the gradle "app" module houses both the Main component and the UI components, such as: upcoming, upcomingDetail and favorites. 

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/3183fc57-a548-4538-9438-1bd1655d8e6f" alt="App Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

Therefore, each UI component could be analyzed. For this purpose, a rule called _"Distance from main sequence in UI components"_ has been designed to calculate the metrics Instability, Abstraction and Distance from Main Sequence:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/fc118953-41b4-46bf-8e40-38e2f28af772" alt="UI Component Metrics" style="display: block; margin: auto;">
</p>