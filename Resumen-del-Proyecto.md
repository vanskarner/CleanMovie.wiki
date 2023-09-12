_Aclaración: La relevancia de esta wiki y del proyecto no trata de lo que hace este sistema, sino que su creación tiene como objetivo principal demostrar y conectar los conceptos clave de la arquitectura limpia en un sistema funcional._

Este proyecto tiene 4 ramas y representa la forma en la se ha desacoplado el código, pero todos las ramas hacen lo mismo solo que con algunas pequeñas diferencias:

# [Paquete por Componente - Principal](https://github.com/vanskarner/CleanMovie/tree/package_by_component_Main)
Considero que esta rama sobresale ante el resto de las otras.

<p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/8cad1239-89ae-4f1c-a90a-87f9fcb0b5c8" alt="ByComponent_ComponentDiagram" style="display: block; margin: auto;"></p>

En esta rama, adoptamos el enfoque arquitectónico de "paquete por componente". Sin embargo, a diferencia de las otras ramas, los repositorios no tienen ninguna vinculación con los objetos de negocio o las entidades de negocio, sino que solo usan estructuras de datos simples. Esta particularidad elimina la necesidad de realizar mapeos en el componente "movie", que sí se requieren en las demás ramas.

## Componente ui
![ByComponent_ClassDiagram_UI](https://github.com/vanskarner/CleanMovie/assets/39975255/e1ad6138-5ce5-4420-9a52-99c2d6174ee2)

A partir del diagrama podemos especificar lo siguiente:
- La vista no se encuentra representado por los Fragment (FavoritesFragment, UpcomingDetailFragment y UpcomingPresenter) ya que eso pertenece al detalle de implementación y está relacionado al Framework Android. La verdadera representación de la vista está en las abstracciones (FavoritesContractView, UpcomingDetailContractView y UpcomingContractView).
- Si bien la presentación está representada por las abstracciones (FavoritesContractPresenter, UpcomingDetailContractPresenter y UpcomingContractPresenter), en este caso, esto es resultado de mi enfoque personal en la implementación del patrón MVP. Sin embargo, ustedes tienen la opción de utilizar solo concreciones para los presentadores, siempre y cuando estas no tengan dependencias hacia frameworks.
- Empleamos estructuras de datos simples, como MovieDetailModel y MovieModel, para representar los datos. Además, hacemos uso de un Mapper (MovieViewMapper) para realizar la conversión hacia el formato más apropiado.
- Siguiendo un enfoque basado en servicios, las implementaciones de los presentadores utilizan la interfaz MovieServices, que sirve como una abstracción para acceder tanto a las reglas de negocio de la aplicación como a las de la empresa.
- Los errores específicos implementan la interfaz ErrorView para evitar dependencias con Android. Estos errores específicos son utilizados para representar los errores del Componente movie.

## Componente core
![image](https://github.com/vanskarner/CleanMovie/assets/39975255/01eda6c4-3dc6-4d80-a277-b08f30b7a5f4)

A partir del diagrama podemos especificar lo siguiente:

- Es común encontrar un componente denominado "core" en diversos proyectos, aunque también puede recibir otros nombres como "common" o "base". Su propósito principal es alojar los elementos de software compartidos y utilizados por varios componentes del sistema.
- Estamos empleando programación funcional tanto para las operaciones síncronas (Result) como para las operaciones asíncronas (FutureResult y FutureSimpleResult). Estos mecanismos reciben el nombre Monad y encapsulan un valor o una función en un contexto, proporcionando operaciones para trabajar con él de manera modular y funcional, permiten manejar efectos secundarios, representar computaciones con estado o errores, y componer operaciones de manera elegante y segura. 
- Al utilizar abstracciones como FutureResult y FutureSimpleResult para las operaciones asíncronas, tenemos la flexibilidad de cambiar el framework según sea necesario. En este caso, estamos usando RxJava del lado del detalle.
- Aunque la interfaz RxFutureFactory es una abstracción, está relacionada con el detalle, ya que tiene dependencias hacia RxJava y será utilizada específicamente por el detalle, en concreto por las implementaciones MovieRemoteRxRepository y MovieLocalRxRepository.

## Componente movie
![image](https://github.com/vanskarner/CleanMovie/assets/39975255/4152fa7d-de3e-4cac-891b-31db4d0352a5)

A partir del diagrama podemos especificar lo siguiente:


