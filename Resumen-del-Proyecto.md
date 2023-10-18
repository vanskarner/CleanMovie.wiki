_Aclaración: La relevancia de esta wiki y del proyecto no trata de lo que hace este sistema, sino que su creación tiene como objetivo principal demostrar y conectar los conceptos clave de la arquitectura limpia en un sistema funcional._

# Información Inicial del Proyecto
Estas son las condiciones iniciales sobre las cuales se llevó a cabo el proyecto:

- IDE: Android Studio Giraffe | 2022.3.1
- Lenguaje: Java
- Compatibilidad: API 21 (5.0) - API 31 (13.0)
- Prioridad: Las soluciones o características planteadas deberán ser compatibles desde la mínima versión hasta la última versión, tendiendo a ser generales.

# Ramas

Este proyecto tiene 4 ramas y representa la forma en la se ha desacoplado el código, pero todos las ramas hacen lo mismo solo que con algunas pequeñas diferencias:

## Paquete por Componente - Principal

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/a16ad6fc-ef8f-4d24-9e34-9c3fb77ec9a8" alt="Package per Component - Main" style="display: block; margin: auto;">
</p>

Esta rama sigue el enfoque arquitectónico: "Paquete por Componente”, y se distingue de las demás ramas en el sentido de que los repositorios no tienen dependencias hacia los objetos o entidades de negocio, limitándose en su lugar a emplear estructuras de datos simples. Esta particularidad elimina la necesidad de efectuar mapeos en el componente Movie. 

Considero que esta rama sobresale ante el resto de las otras y se adapta mejor al concepto de las reglas de negocio de la empresa como un conjunto pequeño encapsulado de reglas comerciales.

## Paquete por Componente - Secundario

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/66b24d35-881b-416b-8960-fcaae7b79d75" alt="Package per Component - Secondary" style="display: block; margin: auto;">
</p>

Esta rama sigue el enfoque arquitectónico: "Paquete por Componente”. Aquí los repositorios tienen dependencias con los objetos o entidades de negocio siendo necesario un mapeador entre los objetos de negocio y las estructuras de datos. La intención de este enfoque es exponer los servicios de las reglas de negocio.

## Paquete por Característica

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/7405f437-2f2d-4fe3-8fda-83a07e9ed030" alt="Package Per Feature" style="display: block; margin: auto;">
</p>

Esta rama sigue el enfoque arquitectónico: "Paquete por Característica”. Aquí los repositorios tienen dependencias con los objetos o entidades de negocio siendo necesario un mapeador entre los objetos de negocio y las estructuras de datos. La intención de este enfoque no es exponer los servicios como lo hace paquete por componente sino es exponer los servicios de presentación.

Si bien la arquitectura debe ser independiente del detalle, el componente llamado AndroidView se puso en el diagrama sólo para fines ilustrativos para demostrar quién utilizaría los servicios del componente Movie. 

## Paquete por Capa

<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/dccae6ad-a11e-42b6-bc27-2dcebe618cf7" alt="Package per Layer" style="display: block; margin: auto;">
</p>

Esta rama sigue el enfoque arquitectónico: "Paquete por Capa”. Aquí los repositorios tienen dependencias con los objetos o entidades de negocio siendo necesario un mapeador entre los objetos de negocio y las estructuras de datos. La intención de este enfoque es la separación desde una perspectiva técnica de los componentes.

# Sobre el Componente Core

Independientemente de la rama, el componente core es el mismo para todas ellas.

![CoreComponent](https://github.com/vanskarner/CleanMovie/assets/39975255/a9358a83-e6e1-4253-b98a-51ffd8a5049e)

Es común encontrar un componente denominado "core" en diversos proyectos, aunque también puede recibir otros nombres como "common" o "base". Su propósito principal es alojar artefactos de software compartidos que son utilizados por varios componentes en el sistema.

Sobre la funcionalidad que aborda este componente podemos especificar lo siguiente:

- Emplea programación funcional tanto para las operaciones síncronas (Result) como para las operaciones asíncronas (FutureResult y FutureSimpleResult). Estos mecanismos reciben el nombre Monad y encapsulan un valor o una función en un contexto, proporcionando operaciones para trabajar con él de manera modular y funcional, permiten manejar efectos secundarios, representar computaciones con estado o errores, y componer operaciones de manera elegante y segura.

- Al utilizar abstracciones como FutureResult y FutureSimpleResult para las operaciones asíncronas, tenemos la flexibilidad de cambiar el framework según sea necesario. En este caso, estamos usando RxJava del lado del detalle.

- Aunque la interfaz RxFutureFactory es una abstracción, está relacionada con el detalle, ya que tiene dependencias hacia RxJava y justamente será utilizada solo por el detalle, en concreto por las implementaciones MovieRemoteRxRepository y MovieLocalRxRepository.


