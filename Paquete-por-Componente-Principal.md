# Dependencia de Módulos Gradle

De forma simplificada los módulos Gradle son unidades de organización de código que permiten dividir un proyecto en componentes independientes y reutilizables, simplificando su desarrollo y gestión de dependencias, sin embargo no necesariamente es una fiel representación de un diagrama de componentes, ambos tiene objetivos diferentes.

Un módulo Gradle podría varios componentes, y la relación de dependencia entre módulos en Gradle no necesariamente coincide con la relación de dependencia en un diagrama de componentes. La dependencia entre componentes se determina según la relación de dependencia entre sus artefactos de software subyacentes.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/5aad8bb6-9483-49f0-84a0-eda1010608a7" alt="Gradle Modules Dependency" style="display: block; margin: auto;">
</p>

# Componentes

En todos los diagramas de componentes, el rectángulo denominado 'UI/Presentation' se utiliza simplemente como una forma de agrupar estos componentes relacionados. Por lo que para fines organizativos, hemos simplificado la representación de la relación entre los componentes de 'UI/Presentation' y el componente Core mediante una única línea, ya que hacerlo para cada componente generaría un exceso de desorden visual.


| Simplificado |Mostrando Estructura Interna del Componente Movie |
|:---:|:---:|
| ![Simplified Component Package](https://github.com/vanskarner/CleanMovie/assets/39975255/a16ad6fc-ef8f-4d24-9e34-9c3fb77ec9a8) | ![Package by Component with internal structure](https://github.com/vanskarner/CleanMovie/assets/39975255/b564c5b1-8308-4a17-b9b8-6f080f927248) |

| Mostrando Componente Main |
|:---:|
| ![Package by Component with Main](https://github.com/vanskarner/CleanMovie/assets/39975255/6d542b6d-1042-4447-be61-e38b3778539b) |

Es importante recordar que el componente Core es un componente común que es el mismo para las 4 ramas del proyecto, tal como se detalla en la sección de [Resumen del Proyecto](https://github.com/vanskarner/CleanMovie/wiki/Resumen-del-Proyecto)

## Componente Main

El paquete que representa a este componente se encuentra dentro del módulo gradle app llamado main. La relación que tiene el componente main con los demás componentes es representado por la relación que tiene con los otros paquetes main y módulos dagger ubicados en los demás componentes. 

Recordemos que este componente es el más sucio de todos, tiene el más bajo nivel, y esta compuesto por todas las fábricas, estrategias, instalaciones globales y marcos de inyección de dependencia. Revise la sección [Componente Main](https://github.com/vanskarner/CleanMovie/wiki/Componente-Main).

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/cee67538-f8b0-4471-bc27-0c8dea9e632e" alt="Main Component Configuration" style="display: block; margin: auto;">
</p>

## Componente Movie

El componente Movie es representado por el paquete _com.vanskarner.movie_ en el siguiente diagrama:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/bc756acb-aad5-448f-a752-6659e8a7e65b" alt="Diagrama de Clases del Paquete Movie" style="display: block; margin: auto;">
</p>

Nótese que tanto la persistencia local como la remota dependen del paquete de lógica de negocio, al igual como se muestra en la estructura interna del componente Movie en el diagrama de componentes.

### Exposición del Servicio

Estas son los artefactos de software que son visibles para el cliente o consumidor de este componente:

![image](https://github.com/vanskarner/CleanMovie/assets/39975255/f8f9e820-a8fb-4ba5-ac91-00b6f0dfc2c0)

### Dependencias con el componente Core

Mediante este diagrama se muestra la dependencia que existe del componente Movie hacia el componente Core:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/be599280-c1c1-43f5-8937-334f1a2ba346" alt="Dependency with the Core Component" style="display: block; margin: auto;">
</p>

### Pruebas

#### Locales

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/e15549ab-edc6-49c2-909f-011269b56739" alt="Tests in 'com.vanskarner movie'" style="display: block; margin: auto;">
</p>

#### Instrumentadas

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/4d81e88b-b36d-4d7a-b0f0-24d163d034c6" alt="Tests in 'com.vanskarner.movie.persistence.local'" style="display: block; margin: auto;">
</p>

## Componentes UI

Los componentes UpcomingUI, UpcomingDetailUI y FavoritesUI estan representados por los paquetes upcoming, upcomingDetail y favorites, respectivamente:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/3cc2f7a6-72a8-4e1a-a90d-61e14ce8276e" alt="UI class diagram" style="display: block; margin: auto;">
</p>

### Dependencias con el Componente Movie

Mediante este diagrama se ve la dependencia de los componentes UI hacia el componente Movie:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/e446597d-5204-4278-b8f0-aea44caca83d" alt="Relationship with the Movie Component" style="display: block; margin: auto;">
</p>

### Pruebas

#### Locales

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/088fa8df-b5f4-47b9-a1d7-f568601e00eb" alt="Tests in 'com.vanskarner.cleanmovie.ui.movie'" style="display: block; margin: auto;">
</p>

#### Instrumentadas

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/23289616-f3cf-4fe0-b43b-8857cbb5c368" alt="Tests in 'com.vanskarner.cleanmovie.ui.movie'" style="display: block; margin: auto;">
</p>

# Métricas

## Aplicación

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/cca18288-91f2-450e-bf55-b37286a4bd22" alt="Application Metrics in this Branch" style="display: block; margin: auto;">
</p>

## Gráfico de Inestabilidad/Abstracción

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/d53b82e6-8b1a-4e2f-89e7-8828974283d6" alt="Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### Core
Aquí el módulo gradle "core" está representado al componente Core:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/f6d4339a-997e-4c23-8570-ef82cfaeac8e" alt="Core Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### Movie
Aquí el módulo gradle "movie" está representado al componente Movie:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/53f5f3d3-03be-4f1e-ac50-d4ecca3511ef" alt="Movie Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### App

A pesar de que el módulo "app" se sitúa fuera de la franja verde, es importante tener en cuenta que un módulo Gradle no siempre representa a un componente en la arquitectura de nuestro sistema. De hecho, el módulo 'app' en Gradle alberga tanto el componente Main como los componentes de la UI, tales como: upcoming, upcomingDetail y favorites. 

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/3183fc57-a548-4538-9438-1bd1655d8e6f" alt="App Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

Por lo tanto, se podría analizar cada componente de la UI. Para esto se ha diseñado una regla llamada _"Distance from main sequence in UI components"_ que permite calcular las métricas Inestabilidad, Abstracción y Distancia de la Secuencia Principal:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/fc118953-41b4-46bf-8e40-38e2f28af772" alt="UI Component Metrics" style="display: block; margin: auto;">
</p>

