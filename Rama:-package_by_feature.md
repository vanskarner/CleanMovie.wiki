<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Branch:-package_by_feature'>English</a>
</div>

# Dependencia de Módulos Gradle

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/50dbce9b-2082-4b4e-b100-3ff831554c80" alt="Gradle Modules Dependency" style="display: block; margin: auto;">
</p>

# Componentes

| Simplificado | Mostrando Estructura Interna del Componente Movie |
|:---:|:---:|
| ![simplified component diagram](https://github.com/vanskarner/CleanMovie/assets/39975255/8adbf0e1-e0e3-4159-a8c9-ce1c70fe3953) | ![Component diagram with internal structure](https://github.com/vanskarner/CleanMovie/assets/39975255/3aba219c-e679-438c-bab5-fa544c6a074c) |

| Mostrando Componente Main |
|:---:|
| ![Component diagram with Main](https://github.com/vanskarner/CleanMovie/assets/39975255/2558784a-876b-4834-9079-35e2f02a75b6) |

## Componente Main

El componente main está conformado por la configuración de los módulos e incluye también código autogenerado producto del marco de inyección de dependencia.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/b342e68f-f7d5-466a-9186-c562476f1c13" alt="Main Component Configuration" style="display: block; margin: auto;">
</p>

## Componente Movie

El componente Movie es representado por el paquete _com.vanskarner.movie_, tal como se muestra en el siguiente diagrama:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/2b2ed062-30f4-43ab-9ca6-c1eb6a7c928e" alt="Movie Package Class Diagram" style="display: block; margin: auto;">
</p>

Nótese que los componentes UI, persistencia local y persistencia remota dependen de la lógica de negocio, tal como se muestra en la estructura interna del componente 'Movie' en el diagrama de componentes.

### Exposición del Servicio

Estos son los artefactos de software que son visibles para el cliente o consumidor de este componente:

![Service Exposure](https://github.com/vanskarner/CleanMovie/assets/39975255/6429a86b-c85b-4740-8db3-10f09b64c1b5)

### Dependencias de Movie

Mediante este diagrama se muestra la dependencia que existe del componente Movie hacia el componente Core:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a37b8465-6aba-4218-9f66-1c17f78e9673" alt="Movie Component Dependency" style="display: block; margin: auto;">
</p>

### Pruebas

#### Locales

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/94e097df-b34e-4541-ae07-5108c757163e" alt="Local Tests in com.vanskarner movie" style="display: block; margin: auto;">
</p>

#### Instrumentadas

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/1e851426-6d1c-432a-81da-417aa21a40e4" alt="Instrumented Tests in com.vanskarner.movie.persistence.local" style="display: block; margin: auto;">
</p>

## Componente AndroidView

Este componente contiene el detalle de la vista en Android. Es un componente máximamente concreto (A = 0) y es el que consume los servicios de presentación del componente Movie. Sin embargo, desde una perspectiva arquitectónica, no representa a la vista, ya que la vista es en realidad la abstracción implementada por los fragments.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/e584b4b2-20eb-46f6-a277-182028a05a1a" alt="Android View Component Class Diagram" style="display: block; margin: auto;">
</p>

### Dependencias de AndroidView
Mediante este diagrama se muestra la dependencia que existe del componente AndroidView hacia el componente Movie:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/7dc5c2d1-7642-4151-acfd-bd94b86b247c" alt="AndroidView Component Dependencies" style="display: block; margin: auto;">
</p>

### Pruebas

#### Locales

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/0a30be61-b9fa-4ab6-8a88-6814bb6fd5fa" alt="Local Tests in 'com.vanskarner.cleanmovie.ui.movie'" style="display: block; margin: auto;">
</p>

#### Instrumentadas

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/ffb2df7d-efd9-4bcb-8b4c-0e407e8d8354" alt="Instrumented Tests in 'com.vanskarner.cleanmovie.ui.movie'" style="display: block; margin: auto;">
</p>

# Métricas

## Aplicación

Resumen de las métricas de la aplicación.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/39d8c9d5-f690-4d3a-8031-0fa5892774bb" alt="Application Metrics in this Branch" style="display: block; margin: auto;">
</p>

## Gráfico de Inestabilidad/Abstracción

Todos los módulos gradle se ubican en este gráfico.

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

Es importante tener en cuenta que un módulo gradle no siempre representa necesariamente un solo componente. De hecho, el módulo gradle "app" aloja tanto el componente Main como el componente AndroidView.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/75d0a229-3481-4872-802c-06ba41f4b75c" alt="App Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

Tal vez no sea necesario mostrar aquí las métricas de las dependencias de los paquetes upcoming, upcomingDetail y favorites, pero las muestro solo con fines ilustrativos:

![Metrics for the packages of the AndroidView component](https://github.com/vanskarner/CleanMovie/assets/39975255/7f701134-a8f2-4e15-ad8a-8d1bec1719f4)