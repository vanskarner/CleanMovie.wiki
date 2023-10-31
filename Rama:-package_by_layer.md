<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Branch:-package_by_layer'>English</a>
</div>

# Dependencia de Módulos Gradle

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a7fdfcab-5c1a-4250-9104-2df4317526ff" alt="Gradle Modules Dependency" style="display: block; margin: auto;">
</p>

# Componentes

En todos los diagramas de componentes, los rectángulos denominados 'UI/Presentation' y 'Data' se utilizan simplemente como una forma de agrupar estos componentes relacionados. Por lo que para fines organizativos, se ha simplificado la representación de dependencia de estos componentes y el componente Core mediante una única línea, ya que hacerlo para cada componente generaría un gran desorden visual.

| Simplificado | Mostrando Componente Main |
|:---:|:---:|
| ![Simplified component diagram](https://github.com/vanskarner/CleanMovie/assets/39975255/b6150104-2f58-4fc3-bcf3-a1314bd62308) | ![Component diagram with main](https://github.com/vanskarner/CleanMovie/assets/39975255/2f2d9001-032b-49a2-bbe2-09b05072be92) |

## Componente Main

El componente main está conformado por la configuración de los módulos e incluye también código autogenerado producto del marco de inyección de dependencia.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/2ce9c531-653d-4a98-825c-57cf4e519b86" alt="Main Component Configuration" style="display: block; margin: auto;">
</p>

## Componente Domain

El componente Movie es representado por el paquete _com.vanskarner.domain_, tal como se muestra en el siguiente diagrama:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/90fcd86f-9962-42de-a842-5c8f249b7b67" alt="Class diagram of the Domain component" style="display: block; margin: auto;">
</p>

### Exposición del Servicio

Estos son los artefactos de software que son visibles para el cliente o consumidor de este componente:

![Service Exposure](https://github.com/vanskarner/CleanMovie/assets/39975255/8a9cb29f-7f85-4ca2-8aea-25f19f6f6127)

### Dependencias de Domain

Mediante este diagrama se muestra la dependencia que existe del componente Domain hacia el componente Core:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a61bec11-7b3b-4694-8ead-ea5ca7dc7642" alt="Domain component dependencies" style="display: block; margin: auto;">
</p>

### Pruebas

#### Locales

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/98581db9-1ac3-495f-a429-26797bf0788b" alt="Local Tests in com.vanskarner movie" style="display: block; margin: auto;">
</p>

## Componente RemoteData

El componente RemoteData es representado por el paquete _com.vanskarner.remotedata_, tal como se muestra en el siguiente diagrama:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/dec648ca-4fb5-4d13-83ad-a53028b62114" alt="Class diagram of the RemoteData component" style="display: block; margin: auto;">
</p>

### Dependencias de RemoteData

Mediante este diagrama se muestra la dependencia que existe del componente RemoteData hacia los componentes Domain y Core:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/ab0c6a52-f5bb-416a-970d-e2afdedf59e1" alt="RemoteData component dependencies" style="display: block; margin: auto;">
</p>

### Pruebas

#### Locales

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/350f1d7c-4d5f-46c2-9365-19e2734cfe62" alt="Local Tests in com.vanskarner.remotedata.movie" style="display: block; margin: auto;">
</p>

## Componente LocalData

El componente LocalData es representado por el paquete _com.vanskarner.localdata_, tal como se muestra en el siguiente diagrama:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/585b7fbb-31a0-4917-8d6a-a2ff791d92c2" alt="Class diagram of the LocalData component" style="display: block; margin: auto;">
</p>

### Dependencias de LocalData

Mediante este diagrama se muestra la dependencia que existe del componente LocalData hacia los componentes Domain y Core:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/299c4b5e-cc5b-4775-9539-cb86fe12ea7c" alt="LocalData component dependencies" style="display: block; margin: auto;">
</p>

### Pruebas

#### Locales

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/5f845072-3986-4998-84be-c29f728af0b5" alt="Local Tests in com.vanskarner.localdata.movie" style="display: block; margin: auto;">
</p>

#### Instrumentadas

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/c2e1743e-c3f9-49da-ba01-bc6401e3300b" alt="Instrumented Tests in com.vanskarner.localdata.movie" style="display: block; margin: auto;">
</p>

## Componentes UI

Los componentes UpcomingUI, UpcomingDetailUI y FavoritesUI estan representados por los paquetes upcoming, upcomingDetail y favorites, respectivamente:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/9fbb698d-c6aa-444c-9128-78477af33497" alt="Class diagram of the UI components" style="display: block; margin: auto;">
</p>

### Dependencias de UI

Mediante este diagrama se muestra la dependencia que existe de los componentes UI hacia el componente Domain:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/da9f0029-91a2-4f89-bbb4-e8a5b74f794e" alt="UI component dependencies" style="display: block; margin: auto;">
</p>

### Pruebas

#### Locales

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/5ae5350f-649c-42c0-a48b-b14ec1b989dd" alt="Local Tests in com.vanskarner.cleanmovie.ui.movie" style="display: block; margin: auto;">
</p>

#### Instrumentadas

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/72b0a1e5-e7a9-405c-9ed5-6b8d653a01d8" alt="Instrumented Tests in com.vanskarner.cleanmovie" style="display: block; margin: auto;">
</p>

# Métricas

## Aplicación

Resumen de las métricas de la aplicación.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/1ec5fef0-8498-47bb-956b-406f9ce68fad" alt="Application Metrics in this Branch" style="display: block; margin: auto;">
</p>

## Gráfico de Inestabilidad/Abstracción

Todos los módulos gradle se ubican en este gráfico.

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

Si bien este componente se sitúa fuera de la franja verde, esto es algo esperado debido a la forma en que se desacopla este tipo de enfoque. De hecho, cuanto más características sean añadidas, será normal verlo dentro de esta franja; sin embargo, puede resultar no deseable para el análisis. Por lo tanto, la mejor forma de analizarlo podría ser por separado para cada paquete que represente cada característica añadida

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/c5e63ed6-0e2f-4aef-a9e3-da5309364330" alt="LocaData Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

### App

A pesar de que el módulo gradle "app" se sitúa fuera de la franja verde, es importante tener en cuenta que un módulo gradle no siempre representa a un componente. De hecho, el módulo gradle "app" alberga tanto el componente Main como los componentes de la UI, tales como: upcoming, upcomingDetail y favorites. 

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/43b88b68-5740-4c59-ab86-ec2a6774a2a1" alt="App Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

Por lo tanto, se podría analizar cada componente de la UI. Para esto se ha diseñado una regla llamada _"Distance from main sequence in UI components"_ que permite calcular las métricas Inestabilidad, Abstracción y Distancia de la Secuencia Principal:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/13d80857-a37b-4956-a36d-df5e7d430b69" alt="UI Component Metrics" style="display: block; margin: auto;">
</p>