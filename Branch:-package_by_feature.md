<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Rama:-package_by_feature'>Spanish</a>
</div>

# Gradle Modules Dependency

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/50dbce9b-2082-4b4e-b100-3ff831554c80" alt="Gradle Modules Dependency" style="display: block; margin: auto;">
</p>

# Components

| Simplified | Showing Internal Structure of the Movie Component |
|:---:|:---:|
| ![simplified component diagram](https://github.com/vanskarner/CleanMovie/assets/39975255/8adbf0e1-e0e3-4159-a8c9-ce1c70fe3953) | ![Component diagram with internal structure](https://github.com/vanskarner/CleanMovie/assets/39975255/3aba219c-e679-438c-bab5-fa544c6a074c) |

| Showing Main Component |
|:---:|
| ![Component diagram with Main](https://github.com/vanskarner/CleanMovie/assets/39975255/2558784a-876b-4834-9079-35e2f02a75b6) |

## Main Component

The main component is made up of the module configuration and also includes auto-generated code from the dependency injection framework.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/b342e68f-f7d5-466a-9186-c562476f1c13" alt="Main Component Configuration" style="display: block; margin: auto;">
</p>

## Movie Component

The Movie component is represented by the _com.vanskarner.movie_ package, as shown in the following diagram:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/2b2ed062-30f4-43ab-9ca6-c1eb6a7c928e" alt="Movie Package Class Diagram" style="display: block; margin: auto;">
</p>

Note that both local and remote persistence depend on the business logic package, as shown in the internal structure of the Movie component in the component diagram.

### Service Exposure

These are the software artifacts that are visible to the client or consumer of this component:

![Service Exposure](https://github.com/vanskarner/CleanMovie/assets/39975255/6429a86b-c85b-4740-8db3-10f09b64c1b5)

### Movie Dependencies

This diagram shows the dependency of the Movie component on the Core component:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a37b8465-6aba-4218-9f66-1c17f78e9673" alt="Movie Component Dependency" style="display: block; margin: auto;">
</p>

### Testing

#### Locals

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/94e097df-b34e-4541-ae07-5108c757163e" alt="Local Tests in com.vanskarner movie" style="display: block; margin: auto;">
</p>

#### Instrumented

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/1e851426-6d1c-432a-81da-417aa21a40e4" alt="Instrumented Tests in com.vanskarner.movie.persistence.local" style="display: block; margin: auto;">
</p>

## AndroidView Component

This component contains the detail of the view in Android. It is a maximally concrete component (A = 0) and is the one that consumes the presentation services of the Movie component. However, from an architectural perspective, it does not represent the view, since the view is actually the abstraction implemented by the fragments.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/eee7b3d2-333d-4ee9-8319-3810cc6b8d61" alt="Android View Component Class Diagram" style="display: block; margin: auto;">
</p>

### AndroidView Dependencies

This diagram shows the dependency of the AndroidView component on the Movie component:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/7dc5c2d1-7642-4151-acfd-bd94b86b247c" alt="AndroidView Component Dependencies" style="display: block; margin: auto;">
</p>

### Testing

#### Locals

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/0a30be61-b9fa-4ab6-8a88-6814bb6fd5fa" alt="Local Tests in 'com.vanskarner.cleanmovie.ui.movie'" style="display: block; margin: auto;">
</p>

#### Instrumented

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/ffb2df7d-efd9-4bcb-8b4c-0e407e8d8354" alt="Instrumented Tests in 'com.vanskarner.cleanmovie.ui.movie'" style="display: block; margin: auto;">
</p>

# Metrics

## Application

Summary of application metrics.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/39d8c9d5-f690-4d3a-8031-0fa5892774bb" alt="Application Metrics in this Branch" style="display: block; margin: auto;">
</p>

## Instability/Abstraction Graph

All gradle modules are located in this graph.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/22887188-0561-482d-9fbc-d59ead3d4b68" alt="Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### Core

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/4fcbd38a-d851-4d4d-b2e0-01bf40cd2174" alt="Core Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### Movie

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/8d15e4b4-2b5c-4196-a811-fda91e0c5a46" alt="Movie Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### App

It is important to note that a gradle module does not always necessarily represent a single component. In fact, the gradle module "app" hosts both the Main component and the AndroidView component.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/75d0a229-3481-4872-802c-06ba41f4b75c" alt="App Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

It may not be necessary to show here the metrics of the upcoming, upcomingDetail and favorites package dependencies, but I show them for illustrative purposes only:

![Metrics for the packages of the AndroidView component](https://github.com/vanskarner/CleanMovie/assets/39975255/7f701134-a8f2-4e15-ad8a-8d1bec1719f4)