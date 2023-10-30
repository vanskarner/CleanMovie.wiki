<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Branch:-package_by_component_Secondary'>English</a>
</div>

# Dependencia de Módulos Gradle

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/5aad8bb6-9483-49f0-84a0-eda1010608a7" alt="Gradle Modules Dependency" style="display: block; margin: auto;">
</p>

# Componentes

En todos los diagramas de componentes, el rectángulo denominado 'UI/Presentation' se utiliza simplemente como una forma de agrupar estos componentes relacionados. Por lo que para fines organizativos, se ha simplificado la representación de dependencia de los componentes de 'UI/Presentation' y el componente Core mediante una única línea, ya que hacerlo para cada componente de la UI generaría un gran desorden visual.

| Simplificado | Mostrando Estructura Interna del Componente Movie |
|:---:|:---:|
| ![Simplified component diagram](https://github.com/vanskarner/CleanMovie/assets/39975255/a16ad6fc-ef8f-4d24-9e34-9c3fb77ec9a8) | ![Diagram of components showing internal structure](https://github.com/vanskarner/CleanMovie/assets/39975255/b564c5b1-8308-4a17-b9b8-6f080f927248) |

| Mostrando Componente Main |
|:---:|
| ![Component Diagram with Main](https://github.com/vanskarner/CleanMovie/assets/39975255/6d542b6d-1042-4447-be61-e38b3778539b) |

## Componente Main

El componente main está conformado por la configuración de los módulos e incluye también código autogenerado producto del marco de inyección de dependencia.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/cee67538-f8b0-4471-bc27-0c8dea9e632e" alt="Main Component Configuration" style="display: block; margin: auto;">
</p>

## Componente Movie

El componente Movie es representado por el paquete _com.vanskarner.movie_, tal como se muestra en el siguiente diagrama:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a3802e2c-5c21-4bea-aa75-666aa102f99c" alt="Movie Package Class Diagram" style="display: block; margin: auto;">
</p>

Nótese que tanto la persistencia local como la remota dependen del paquete de lógica de negocio, al igual como se muestra en la estructura interna del componente Movie en el diagrama de componentes.

### Exposición del Servicio

Estos son los artefactos de software que son visibles para el cliente o consumidor de este componente:

![Services exhibition](https://github.com/vanskarner/CleanMovie/assets/39975255/f8f9e820-a8fb-4ba5-ac91-00b6f0dfc2c0)

### Dependencias de Movie

Mediante este diagrama se muestra la dependencia que existe del componente Movie hacia el componente Core:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a37b8465-6aba-4218-9f66-1c17f78e9673" alt="Movie Component Dependency" style="display: block; margin: auto;">
</p>

### Pruebas

#### Locales

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/b71f2317-c16f-4c40-8b18-4878b3e502dc" alt="Tests in com.vanskarner.movie" style="display: block; margin: auto;">
</p>

#### Instrumentadas

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/e4f5181a-2c7a-4968-9496-c09490d548ec" alt="Tests in com.vanskarner.movie.persistence.local" style="display: block; margin: auto;">
</p>

## Componentes UI

Los componentes UpcomingUI, UpcomingDetailUI y FavoritesUI estan representados por los paquetes upcoming, upcomingDetail y favorites, respectivamente:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/6e5a0a49-1112-4277-a4c7-8e6b019dcbf5" alt="UI class diagram" style="display: block; margin: auto;">
</p>

### Dependencias de UI
Mediante este diagrama se muestra la dependencia que existe de los componentes UI hacia el componente Movie:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/e446597d-5204-4278-b8f0-aea44caca83d" alt="UI Component Dependency" style="display: block; margin: auto;">
</p>

### Pruebas

#### Locales

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/c4db61f1-dc36-415f-9a7b-2bed2a2636cc" alt="Local Tests in com.vanskarner.cleanmovie.ui.movie" style="display: block; margin: auto;">
</p>

#### Instrumentadas

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a1f9638e-0ae6-469f-b0eb-9c9b2fc440eb" alt="Instrumented Tests in 'com.vanskarner.cleanmovie.ui.movie'" style="display: block; margin: auto;">
</p>

# Métricas

## Aplicación

Resumen de las métricas de la aplicación.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/6492cbc6-4e35-4027-af58-9b97c95502b6" alt="Application Metrics in this Branch" style="display: block; margin: auto;">
</p>

## Gráfico de Inestabilidad/Abstracción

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

A pesar de que el módulo gradle "app" se sitúa fuera de la franja verde, es importante tener en cuenta que un módulo gradle no siempre representa necesariamente un solo componente. De hecho, el módulo gradle "app" alberga tanto el componente Main como los componentes de la UI, tales como: upcoming, upcomingDetail y favorites. 

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/c53d4f4c-85e6-4815-bab2-6f9c3b0b30bc" alt="App Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

Por lo tanto, se podría analizar cada componente de la UI. Para esto se ha diseñado una regla llamada _"Distance from main sequence in UI components"_ que permite calcular las métricas Inestabilidad, Abstracción y Distancia de la Secuencia Principal:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/6dd7d0f1-e67d-41a3-abc4-b350bd4cf09f" alt="UI Component Metrics" style="display: block; margin: auto;">
</p>