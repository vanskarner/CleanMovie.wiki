<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Branch:-package_by_component_Main'>English</a>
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
| ![Component diagram with main](https://github.com/vanskarner/CleanMovie/assets/39975255/6d542b6d-1042-4447-be61-e38b3778539b) |

## Componente Main

El componente main está conformado por la configuración de los módulos e incluye también código autogenerado producto del marco de inyección de dependencia.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/cee67538-f8b0-4471-bc27-0c8dea9e632e" alt="Main Component Configuration" style="display: block; margin: auto;">
</p>

## Componente Movie

El componente Movie es representado por el paquete _com.vanskarner.movie_, tal como se muestra en el siguiente diagrama:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/bc756acb-aad5-448f-a752-6659e8a7e65b" alt="Movie Package Class Diagram" style="display: block; margin: auto;">
</p>

Nótese que tanto la persistencia local como la remota dependen del paquete de lógica de negocio, al igual como se muestra en la estructura interna del componente Movie en el diagrama de componentes.

### Exposición del Servicio

Estos son los artefactos de software que son visibles para el cliente o consumidor de este componente:

![Service Exposure](https://github.com/vanskarner/CleanMovie/assets/39975255/f8f9e820-a8fb-4ba5-ac91-00b6f0dfc2c0)

### Dependencias de Movie

Mediante este diagrama se muestra la dependencia que existe del componente Movie hacia el componente Core:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/be599280-c1c1-43f5-8937-334f1a2ba346" alt="Movie Component Dependency" style="display: block; margin: auto;">
</p>

### Pruebas

#### Locales

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/d60e79d1-9fb1-4f12-b652-c3f9841c1862" alt="Local Tests in com.vanskarner movie" style="display: block; margin: auto;">
</p>

#### Instrumentadas

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a3f61623-d6e5-4ea9-ad71-156fe19c974b" alt="Instrumented Tests in com.vanskarner.movie.persistence.local" style="display: block; margin: auto;">
</p>

## Componentes UI

Los componentes UpcomingUI, UpcomingDetailUI y FavoritesUI estan representados por los paquetes upcoming, upcomingDetail y favorites, respectivamente:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/97a4d30a-4b1c-49ab-af9e-02ff9dfb4d95" alt="UI class diagram" style="display: block; margin: auto;">
</p>

### Dependencias de UI

Mediante este diagrama se muestra la dependencia que existe de los componentes UI hacia el componente Movie:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/e446597d-5204-4278-b8f0-aea44caca83d" alt="UI component dependencies" style="display: block; margin: auto;">
</p>

### Pruebas

#### Locales

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/6f5d15fe-0e49-46f8-8e38-66c8f1a81a22" alt="Local Tests in com.vanskarner.cleanmovie.ui.movie" style="display: block; margin: auto;">
</p>

#### Instrumentadas

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a00684bb-6d87-4761-bbeb-426f47e09037" alt="Instrumented Tests in com.vanskarner.cleanmovie.ui.movie" style="display: block; margin: auto;">
</p>

# Métricas

## Aplicación

Resumen de las métricas de la aplicación.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/cca18288-91f2-450e-bf55-b37286a4bd22" alt="Application Metrics in this Branch" style="display: block; margin: auto;">
</p>

## Gráfico de Inestabilidad/Abstracción

Todos los módulos gradle se ubican en este gráfico.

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

A pesar de que el módulo gradle "app" se sitúa fuera de la franja verde, es importante tener en cuenta que un módulo gradle no siempre representa necesariamente un solo componente. De hecho, el módulo gradle "app" alberga tanto el componente Main como los componentes de la UI, tales como: upcoming, upcomingDetail y favorites. 

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/3183fc57-a548-4538-9438-1bd1655d8e6f" alt="App Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

Por lo tanto, se podría analizar cada componente de la UI. Para esto se ha diseñado una regla llamada _"Distance from main sequence in UI components"_ que permite calcular las métricas Inestabilidad, Abstracción y Distancia de la Secuencia Principal:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/fc118953-41b4-46bf-8e40-38e2f28af772" alt="UI Component Metrics" style="display: block; margin: auto;">
</p>