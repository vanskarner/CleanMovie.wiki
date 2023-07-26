<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Data-Flow'>English</a>
</div>
<br>

<p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/2f354ecd-a9fc-4612-8d0b-17e09f6b8518" alt="Flujo de datos" style="display: block; margin: auto;"></p>

El flujo de datos en una arquitectura se refiere al movimiento y procesamiento de información a través de los diferentes niveles del sistema, desde la entrada de datos hasta su salida o utilización en acciones específicas dentro del sistema. El flujo de datos y la regla de dependencia no son lo mismo.

Por ejemplo, al utilizar una aplicación móvil se puede distinguir este flujo:

1. La interfaz de usuario (UI) llama al método del Presenter o ViewModel.
1. El Presenter o ViewModel ejecuta el caso de uso.
1. El caso de uso para llevar a cabo su tarea llama al repositorio.
1. El repositorio devuelve datos de un origen de datos.
1. La información ya procesada regresa a la interfaz de usuario (UI).