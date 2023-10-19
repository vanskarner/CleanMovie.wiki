# Dependencia de Módulos Gradle

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/5aad8bb6-9483-49f0-84a0-eda1010608a7" alt="Gradle Modules Dependency" style="display: block; margin: auto;">
</p>

# Componentes

En todos los diagramas de componentes, el rectángulo denominado 'UI/Presentation' se utiliza simplemente como una forma de agrupar estos componentes relacionados. Lo ideal sería que cada componente dentro de este se relacionara con el componente 'Core'. No obstante, eso ocasionaría que las relaciones entre componentes se vean demasiado desordenadas.

| Simplificado |Mostrando Estructura Interna del Componente Movie |
|:---:|:---:|
| ![Simplified Component Package](https://github.com/vanskarner/CleanMovie/assets/39975255/a16ad6fc-ef8f-4d24-9e34-9c3fb77ec9a8) | ![Package by Component with internal structure](https://github.com/vanskarner/CleanMovie/assets/39975255/b564c5b1-8308-4a17-b9b8-6f080f927248) |

| Mostrando Componente Main |
|:---:|
| ![Package by Component with Main](https://github.com/vanskarner/CleanMovie/assets/39975255/6d542b6d-1042-4447-be61-e38b3778539b) |

Es así que a partir de los diagramas podemos identificar los siguientes componentes:

## Componente Main

El paquete que representa a este componente se encuentra dentro del módulo gradle app llamado main. La relación que tiene el componente main con los demás componentes es representado por la relación que tiene con los otros paquetes main y módulos dagger ubicados en los demás componentes. Recordemos que este componente es el más sucio de todos y es el de más bajo nivel, revise la sección [Componente Main](https://github.com/vanskarner/CleanMovie/wiki/Componente-Main).

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/cee67538-f8b0-4471-bc27-0c8dea9e632e" alt="Main Component Configuration" style="display: block; margin: auto;">
</p>

## Componente Movie

### Contenido del componente Movie

El componente movie es representado por el paquete _com.vanskarner.movie_ y se presenta en el siguiente diagrama:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/bc756acb-aad5-448f-a752-6659e8a7e65b" alt="Diagrama de Clases del Paquete Movie" style="display: block; margin: auto;">
</p>

A partir del diagrama se puede ver que tanto la persistencia local y remota son las que dependen del paquete de reglas de negocio

### Dependencias con el componente Core

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/be599280-c1c1-43f5-8937-334f1a2ba346" alt="Dependency with the Core Component" style="display: block; margin: auto;">
</p>

### Pruebas

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/e15549ab-edc6-49c2-909f-011269b56739" alt="Tests in 'com.vanskarner movie'" style="display: block; margin: auto;">
</p>

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/4d81e88b-b36d-4d7a-b0f0-24d163d034c6" alt="Tests in 'com.vanskarner.movie.persistence.local'" style="display: block; margin: auto;">
</p>

## Componentes UI

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/3cc2f7a6-72a8-4e1a-a90d-61e14ce8276e" alt="UI class diagram" style="display: block; margin: auto;">
</p>

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/e446597d-5204-4278-b8f0-aea44caca83d" alt="Relationship with the Movie Component" style="display: block; margin: auto;">
</p>

### Pruebas

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/088fa8df-b5f4-47b9-a1d7-f568601e00eb" alt="Tests in 'com.vanskarner.cleanmovie.ui.movie'" style="display: block; margin: auto;">
</p>

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/23289616-f3cf-4fe0-b43b-8857cbb5c368" alt="Tests in 'com.vanskarner.cleanmovie.ui.movie'" style="display: block; margin: auto;">
</p>

# Métricas

## Generales

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/cca18288-91f2-450e-bf55-b37286a4bd22" alt="Application Metrics in this Branch" style="display: block; margin: auto;">
</p>

## Gráfico de Inestabilidad/Abstracción

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/d53b82e6-8b1a-4e2f-89e7-8828974283d6" alt="Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/f6d4339a-997e-4c23-8570-ef82cfaeac8e" alt="Core Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/53f5f3d3-03be-4f1e-ac50-d4ecca3511ef" alt="Movie Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/3183fc57-a548-4538-9438-1bd1655d8e6f" alt="App Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>