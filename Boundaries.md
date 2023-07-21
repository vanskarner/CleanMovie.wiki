![CrossingBoundaries](https://github.com/vanskarner/CleanMovie/assets/39975255/36f6b381-0311-4d8d-8ea6-ceeca167f01e)

Toda buena arquitectura establece límites entre sus componentes, evitando que sepan de su existencia entre ellos, lo cual permite aplazar decisiones, ahorrar tiempo y evitar problemas. 

# How to cross the boundaries
Una de las claves para lograr un cruce de límites adecuado es gestionar las dependencias del código fuente, por lo que podemos distinguir 2 formas:

| Way 1: Flow of control crosses the boundary | Way 2: Crossing the boundary against the flow of control |
| :---: | :---: |
| ![BorderCrossing1](https://github.com/vanskarner/CleanMovie/assets/39975255/a5a9f57a-6c28-41fb-a75b-42b2a977c008)|![CrossingBoundary2](https://github.com/vanskarner/CleanMovie/assets/39975255/d4635f7c-a7b8-4658-b0ba-9d4b16dcb2ca) |
| Es un cruce simple de un nivel inferior a un nivel superior. En el ejemplo, Customer solicita usar el método de la interfaz Servicio y para usarlo necesita a su vez debe conocer también a Data.| Aquí el límite se cruza contra el flujo de control donde un nivel superior necesita invocar un servicio de nivel inferior. En el ejemplo, el nivel superior declara lo que necesita y el nivel inferior lo implementa |

Aquí no se trata de que una forma sea mejor que la otra, sino de dónde es más adecuado utilizar cada una. Por ejemplo, la primera forma se puede aplicar cuando el Presenter usa los servicios de los casos de uso, mientras que la segunda forma es más apropiada para los casos de uso y la base de datos.

## Flujo de control
El flujo de control se refiere a la secuencia de instrucciones que se ejecutan en un sistema, determinando el orden y la forma en que se realizan las operaciones. 

Si ejecutamos el código del diagrama llamado forma 2, el orden de ejecución se produce del nivel superior al nivel inferior :arrow_right:, mientras que el cruce o la dependencia ocurre en dirección opuesta :arrow_left:, por eso se dice que cruzamos el límite contra el flujo de control.

# Threads
El uso de hilos se refiere a la utilización de subprocesos que permiten realizar tareas en paralelo, lo cual mejora el rendimiento y la capacidad de respuesta de la aplicación. Es perfectamente válido que el uso de subprocesos esté presente tanto en un solo componente como distribuido en varios componentes, ya que **no representa límites arquitectónicos**.

Por ejemplo, en Java se proporciona soporte integrado para la concurrencia y el manejo de hilos a través de la clase Thread y otras clases relacionadas, como Executor, ThreadPoolExecutor, Future, CompletableFuture, etc