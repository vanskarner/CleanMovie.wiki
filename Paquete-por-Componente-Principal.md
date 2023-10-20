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

El paquete que representa a este componente se encuentra dentro del módulo gradle app llamado main. La relación que tiene el componente main con los demás componentes es representado por la relación que tiene con los otros paquetes main y módulos dagger ubicados en los demás componentes. 

Recordemos que este componente es el más sucio de todos y es el de más bajo nivel, revise la sección [Componente Main](https://github.com/vanskarner/CleanMovie/wiki/Componente-Main).

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/cee67538-f8b0-4471-bc27-0c8dea9e632e" alt="Main Component Configuration" style="display: block; margin: auto;">
</p>

## Componente Movie

El componente movie es representado por el paquete _com.vanskarner.movie_ y se presenta en el siguiente diagrama:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/bc756acb-aad5-448f-a752-6659e8a7e65b" alt="Diagrama de Clases del Paquete Movie" style="display: block; margin: auto;">
</p>

A partir del diagrama se puede distinguir lo siguiente:

- Cada paquete está compuesto por artefactos de software que comparten un propósito y una razón significativa para estar juntos.
- No es necesario un mapper en el paquete _businesslogic_, ya que las reglas de negocio representado por MovieBO es solo un conjunto pequeño encapsulado de reglas comerciales.
- Tanto la persistencia local como la remota dependen del paquete de lógica de negocio, al igual como se muestra en la estructura interna del componente movie en el diagrama de componentes.
- El filtro para los casos de uso esta a cargo de MovieUseCaseFilter, que permite llamar al caso de uso correspondiente pasándole como parámetro la clase del caso de uso que se requiere.
- El filtro para los errores de negocio está a cargo de MovieErrorFilter, que permite llamar al error correspondiente pasándole como parámetro la clase del error que se requiere.
- El filtro para los errores de persistencia remota está a cargo de RemoteDataErrorFilter, que permite llamar al error correspondiente pasándole como parámetro el código en String asociado al error. Esos códigos asociados a los errores están especificados en el [módulo de configuración](https://github.com/vanskarner/CleanMovie/blob/package_by_component_Main/features/movie/src/main/java/com/vanskarner/movie/persistence/remote/MovieRemoteRepositoryModule.java) de ese paquete.
- Aunque no se indica en el diagrama, la parte del componente 'movie' que es visible para los clientes o consumidores es:

![image](https://github.com/vanskarner/CleanMovie/assets/39975255/f8f9e820-a8fb-4ba5-ac91-00b6f0dfc2c0)

### Dependencias con el componente Core

Mediante este diagrama se muestra la dependencia que existe del componente Movie hacia el componente Core:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/be599280-c1c1-43f5-8937-334f1a2ba346" alt="Dependency with the Core Component" style="display: block; margin: auto;">
</p>

### Pruebas

Este primer informe corresponde a aquellas pruebas del componente movie que no necesitan del framework android, conocidas también como pruebas locales que no requieren un emulador ni un dispositivo físico sino que se ejecutan localmente en la JVM de la máquina de desarrollo:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/e15549ab-edc6-49c2-909f-011269b56739" alt="Tests in 'com.vanskarner movie'" style="display: block; margin: auto;">
</p>

Este otro informe corresponde a aquellas pruebas del componente movie que necesitan del framework android, conocidas también como pruebas instrumentadas porque necesitan de dispositivos Android reales o emulados para ser ejecutadas:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/4d81e88b-b36d-4d7a-b0f0-24d163d034c6" alt="Tests in 'com.vanskarner.movie.persistence.local'" style="display: block; margin: auto;">
</p>

## Componentes UI

Los componentes UpcomingUI, UpcomingDetailUI y FavoritesUI estan representados por los paquetes upcoming, upcomingDetail y favorites, respectivamente. Se presenta el siguiente diagrama de la UI en general:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/3cc2f7a6-72a8-4e1a-a90d-61e14ce8276e" alt="UI class diagram" style="display: block; margin: auto;">
</p>

A partir del diagrama se puede especificar lo siguiente:
- Cada componente UI contiene tanto la vista como la presentación y es independiente del detalle.
- Se utiliza un mapper para transformar al formato más conveniente.
- El filtro para los errores está a cargo de ViewErrorFilter, que permite llamar al error correspondiente pasándole como parámetro una instancia de Throwable para vincularlo con el error de la vista correspondiente. Esta vinculación de los errores del componente UI con los errores del componente movie se realiza en el módulo [ViewErrorTypesModule](https://github.com/vanskarner/CleanMovie/blob/package_by_component_Main/app/src/main/java/com/vanskarner/cleanmovie/ui/errors/ViewErrorTypesModule.java), permitiendo que la vista no dependa de esos errores, sino que utilice sus propios errores.

### Dependencias con el componente Movie

Mediante este diagrama se ve la dependencia de los componentes UI hacia el componente Movie:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/e446597d-5204-4278-b8f0-aea44caca83d" alt="Relationship with the Movie Component" style="display: block; margin: auto;">
</p>

### Pruebas

Este primer informe corresponde a las pruebas locales de los presentadores, las cuales no necesitan del framework Android, y por ende son independientes del detalle:

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/23289616-f3cf-4fe0-b43b-8857cbb5c368" alt="Tests in 'com.vanskarner.cleanmovie.ui.movie'" style="display: block; margin: auto;">
</p>

Este otro informe corresponde a las pruebas instrumentadas ya que se necesita del detalle. A este nivel los [tipos de pruebas](https://github.com/vanskarner/CleanMovie/wiki/Pruebas#tipos-de-pruebas-de-software) que se pueden realizar encajan con la descripcion de las pruebas de Integración, Integrales y de Aceptación.

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/088fa8df-b5f4-47b9-a1d7-f568601e00eb" alt="Tests in 'com.vanskarner.cleanmovie.ui.movie'" style="display: block; margin: auto;">
</p>

# Métricas

## Generales

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/cca18288-91f2-450e-bf55-b37286a4bd22" alt="Application Metrics in this Branch" style="display: block; margin: auto;">
</p>

## Gráfico de Inestabilidad/Abstracción

### General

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
Si bien el módulo app se encuentra fuera de la franja verde se podría pensar que algo anda mal con este módulo, sin embargo un módulo gradle no necesariamente significa que representa un componente en la arquitectura de nuestro sistema, de hecho en el modulo gradle app contiene el componente main y los componentes de la UI: upcoming, upcomingDetail y favorites. 

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/3183fc57-a548-4538-9438-1bd1655d8e6f" alt="App Instability/Abstraction Graph" style="display: block; margin: auto;">
</p>

Por lo tanto, una mejor forma de analizarlo sería hacerlo por separado. Para esto, se ha diseñado una regla que permite medir los valores de Inestabilidad, Abstracción y Distancia de la Secuencia principal de cada componente de la UI:

