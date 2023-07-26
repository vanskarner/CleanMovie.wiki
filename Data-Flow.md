<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Flujo-de-Datos'>Spanish</a>
</div>
<br>

<p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/2f354ecd-a9fc-4612-8d0b-17e09f6b8518" alt="Flujo de datos" style="display: block; margin: auto;"></p>

The flow of data in an architecture refers to the movement and processing of information through the different levels of the system, from the input of data to its output or use in specific actions within the system. The data flow and the dependency rule are not the same.

For example, when using a mobile application, this flow can be distinguished:

1. The User Interface (UI) calls the method of the Presenter or ViewModel.
1. The Presenter or ViewModel executes the use case.
1. The use case to perform its task calls the repository.
1. The repository returns data from a data source.
1. The processed information is returned to the User Interface (UI).