<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Rama:-package_by_component_Secondary'>Spanish</a>
</div>

# Gradle Modules Dependency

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
| !Component Diagram with Main](https://github.com/vanskarner/CleanMovie/assets/39975255/6d542b6d-1042-4447-be61-e38b3778539b) |

## Main Component

The main component is made up of the module configuration and also includes auto-generated code from the dependency injection framework.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/cee67538-f8b0-4471-bc27-0c8dea9e632e" alt="Main Component Configuration" style="display: block; margin: auto;">
</p>

## Movie Component

The Movie component is represented by the _com.vanskarner.movie_ package, as shown in the following diagram:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a3802e2c-5c21-4bea-aa75-666aa102f99c" alt="Movie Package Class Diagram" style="display: block; margin: auto;">
</p>

Note that both local and remote persistence depend on the business logic package, as shown in the internal structure of the Movie component in the component diagram.

### Service Exposure

These are the software artifacts that are visible to the client or consumer of this component:

![Services exhibition](https://github.com/vanskarner/CleanMovie/assets/39975255/f8f9e820-a8fb-4ba5-ac91-00b6f0dfc2c0)

### Movie Dependencies

This diagram shows the dependency of the Movie component on the Core component:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/eda3967d-e31d-467e-945b-6cb0ca1ec32a" alt="Movie Component Dependency" style="display: block; margin: auto;">
</p>

### Testing

#### Locals

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/b71f2317-c16f-4c40-8b18-4878b3e502dc" alt="Tests in com.vanskarner.movie" style="display: block; margin: auto;">
</p>

#### Instrumented

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/e4f5181a-2c7a-4968-9496-c09490d548ec" alt="Tests in com.vanskarner.movie.persistence.local" style="display: block; margin: auto;">
</p>

## UI Components

The UpcomingUI, UpcomingDetailUI and FavoritesUI components are represented by the upcoming, upcomingDetail and favorites packages, respectively:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/3cc2f7a6-72a8-4e1a-a90d-61e14ce8276e" alt="UI class diagram" style="display: block; margin: auto;">
</p>

### UI Dependencies
This diagram shows the dependency of the UI components on the Movie component:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/e446597d-5204-4278-b8f0-aea44caca83d" alt="UI Component Dependency" style="display: block; margin: auto;">
</p>

### Testing

#### Locals

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/c4db61f1-dc36-415f-9a7b-2bed2a2636cc" alt="Local Tests in com.vanskarner.cleanmovie.ui.movie" style="display: block; margin: auto;">
</p>

#### Instrumented

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a1f9638e-0ae6-469f-b0eb-9c9b2fc440eb" alt="Instrumented Tests in 'com.vanskarner.cleanmovie.ui.movie'" style="display: block; margin: auto;">
</p>

# Metrics

## Application

Summary of application metrics.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/6492cbc6-4e35-4027-af58-9b97c95502b6" alt="Application Metrics in this Branch" style="display: block; margin: auto;">
</p>

## Instability/Abstraction Graph

Todos los módulos gradle se ubican en este gráfico.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/8bdeeea4-93c7-403f-9f23-8dbdb3ee457e" alt="Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### Core

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/db6d91ad-cddf-42f1-8226-016f30f036b1" alt="Core Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### Movie

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/73daf744-98ff-4095-accb-e3ac28af393b" alt="Movie Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### App

Although the gradle module "app" is placed outside the green band, it is important to note that a gradle module does not necessarily always represent a single component. In fact, the gradle "app" module houses both the Main component and the UI components, such as: upcoming, upcomingDetail and favorites.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/c53d4f4c-85e6-4815-bab2-6f9c3b0b30bc" alt="App Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

Therefore, each UI component could be analyzed. For this purpose, a rule called _"Distance from main sequence in UI components"_ has been designed to calculate the metrics Instability, Abstraction and Distance from Main Sequence:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/6dd7d0f1-e67d-41a3-abc4-b350bd4cf09f" alt="UI Component Metrics" style="display: block; margin: auto;">
</p>