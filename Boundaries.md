Toda buena arquitectura establece límites entre sus partes, evitando que sepan de su existencia entre ellos, lo cual permite aplazar decisiones, ahorrar tiempo y evitar problemas. Una de las claves para lograr un cruce de límites adecuado es gestionar las dependencias del código fuente.

# How to cross the boundaries between layers
Para garantizar la comunicación entre las diferentes capas, se necesita cruzar los límites. Hay 2 formas:

|1. Flow of control crosses the boundary|2. Crossing the boundary against the flow of control|
|:---:|:---:|
|![BorderCrossing1](https://github.com/vanskarner/CleanMovie/assets/39975255/a5a9f57a-6c28-41fb-a75b-42b2a977c008)|![CrossingBoundary2](https://github.com/vanskarner/CleanMovie/assets/39975255/e6027153-f389-4502-9621-15d128e4eb00)|
|Es un cruce simple de un nivel inferior a un nivel superior. En el ejemplo, Customer solicita usar el método de la interfaz Servicio y para usarlo necesita a su vez debe conocer también a Data.|Aquí el limite se cruza contra el flujo de control donde un nivel superior necesita invocar un servicio de nivel inferior. En el ejemplo, la capa de nivel superior declara lo que necesita y la capa de nivel inferior lo implementa|

Aquí no se trata de que una forma sea mejor que la otra, sino de dónde es más adecuado utilizar cada una. Por ejemplo, la primera forma se puede aplicar al Presenter y los casos de uso, mientras que la segunda forma es más apropiada para los casos de uso y la fuente de datos.

## Flujo de control
El flujo de control se refiere a la secuencia de instrucciones que se ejecutan en un sistema, determinando el orden y la forma en que se realizan las operaciones. Por lo tanto, cuando se dice que cruzamos el límite contra el flujo de control, se refiere al ejemplo en el que el flujo de control se produce del nivel superior al nivel inferior :arrow_right:, mientras que el cruce o la dependencia ocurre en dirección opuesta:arrow_left:.

# Threads
El uso de hilos se refiere a la utilización de subprocesos que permiten realizar tareas en paralelo, lo cual mejora el rendimiento y la capacidad de respuesta de la aplicación. Es perfectamente válido que estén presentes tanto en un solo componente como distribuidos en varios componentes, ya que **no representan límites arquitectónicos**.

|Example|
|:---:|
|![imagen](https://user-images.githubusercontent.com/39975255/238496771-c0662f98-0edb-4fb3-aa14-7d3fc8268b2b.png)|
|El uso de subprocesos podrían estar presente en cada componente de la imagen. Por ejemplo, en Java se proporciona soporte integrado para la concurrencia y el manejo de hilos a través de la clase Thread y otras clases relacionadas, como Executor, ThreadPoolExecutor, Future, CompletableFuture, etc|
