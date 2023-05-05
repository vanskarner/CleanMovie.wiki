¿Tener la anotación inject en las clases se considera una dependencia hacia dagger?

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/236037283-b1ead30a-df39-44f4-b7a8-4a9b629fac94.png" alt="Descripción de la imagen" style="display: block; margin: auto;">
</p>

No, Inject al igual que Named, Provider (No confundir con Provides de dagger), Qualifier, Scope y Singleton, pertenecen al paquete de extensiones estándar de Java conocido como Javax y proporciona funcionalidades adicionales a las incluidas en el paquete base de Java.

Podemos encontrar `javax.inject` en: https://mvnrepository.com/artifact/javax.inject/javax.inject

¿Que diferencia hay entre Rxjava y las Coroutines en la arquitectura limpia?

Rxjava es una librería y las Coroutines son una extensión de kotlin, y la arquitectura limpia tiene por característica: "Independiente de Marcos de Trabajo". En caso de las Coroutines esto no supone un problema, mientras que integrar Rxjava en la arquitectura(como en contratos, servicios o abstracciones) si supone un problema porque es una librería.

El tio bob habla sobre Rxjava(2015) en: https://blog.cleancoder.com/uncle-bob/2015/08/06/LetTheMagicDie.html

¿Que sucede con las apps que integran RxJava en su arquitectura?

El problema con esto es si surge la necesidad de cambiar de framework o si este se descontinúa entonces será necesario realizar una gran cantidad de cambios en todo el proyecto. Por lo tanto, es importante evaluar si el costo del cambio justifica los beneficios obtenidos. Esto por supuesto no te exime del incumplimiento de "Independiente de Marcos de Trabajo".

RxJava es genial, simplifica enormemente el manejo de flujos asíncronos y ahorra muchísimo tiempo, pero no olvidemos las características de una arquitectura limpia. Con esto, no quiero decir que no uses Rxjava, sino que puedes usarlo pero del lado del detalle.

¿No seria más limpio que las clases no conocieran a las anotaciones?

<p align="center">
  <img src="https://user-images.githubusercontent.com/39975255/236076417-395ec4df-fa7f-45ac-aa26-a765533c2023.png" alt="Inject-Qualifier" style="display: block; margin: auto;">
</p>

El uso de estas anotaciones del paquete `javax.inject` no infringe ninguna regla, aunque si considero que seria _"mas limpio"_ que se ubiquen en módulos de configuración (módulos dagger). 

Por ejemplo de la imagen, si quisiéramos que UpcomingPresenter no tenga conocimiento de las anotaciones, cambiamos de @Binds a @Provides en el modulo UpcomingModule y ponemos sus dependencias así:

```java
@Module
public abstract class UpcomingModule {

    @Binds
    @PerFragment
    abstract UpcomingContract.view bindView(UpcomingFragment fragment);

    @Provides
    @PerFragment
    static UpcomingContract.presenter providePresenter(
            UpcomingContract.view view,
            MovieServices movieServices,
            @UpcomingQualifiers.FilterList List<MovieModel> upcomingList,
            @UpcomingQualifiers.FullList List<MovieModel> fullUpcomingList,
            ViewErrorFilter viewErrorFilter) {
        return new UpcomingPresenter(view, movieServices, upcomingList, fullUpcomingList, viewErrorFilter);
    }
   //...
}
```
Y así el presentador quedaría libre de anotaciones (se podría hacer lo mismo con los casos de uso, implementaciones repositorios, etc):

```java
class UpcomingPresenter implements UpcomingContract.presenter {

    private final UpcomingContract.view view;
    private final MovieServices movieServices;
    private final List<MovieModel> upcomingList;
    private final List<MovieModel> fullUpcomingList;
    private final ViewErrorFilter viewErrorFilter;

    public UpcomingPresenter(
            UpcomingContract.view view,
            MovieServices movieServices,
            List<MovieModel> upcomingList,
            List<MovieModel> fullUpcomingList,
            ViewErrorFilter viewErrorFilter) {
        this.view = view;
        this.movieServices = movieServices;
        this.upcomingList = upcomingList;
        this.fullUpcomingList = fullUpcomingList;
        this.viewErrorFilter = viewErrorFilter;
    }
}
```
El uso de @Provides permite que el módulo Dagger sea el único que conozca estas anotaciones; sin embargo, la razón por la que se recomienda @Binds es porque genera menos código y es más eficiente que @Provides. Además, se usa para indicarle a Dagger qué implementación debería tener una interfaz.

Ambas soluciones son válidas, pero prefiero @Provides porque libera a las clases de conocer estas anotaciones, aunque me gustaría que no tuviera esas desventajas.

¿Por qué en el proyecto recurriste a la modularización en vez de solo usar el modulo app y mantener la separación preocupaciones dentro de este único modulo?

|Package by Layer|Package by Component|
|-|-|
|![image](https://user-images.githubusercontent.com/39975255/236336171-80ff4298-4dbc-48b3-a704-e13b5a4ed7a4.png)|![image](https://user-images.githubusercontent.com/39975255/236336203-0286a9bd-18b1-4286-b0eb-122e7e4c3a59.png)|

El problema de poner todo el código en un solo modulo(app) es que no podríamos mostrar solo lo necesario entre componentes. Tendríamos escenarios donde el presentador pueda acceder directamente al repositorio y esto sin navegar por el dominio, es decir, podríamos saltarnos niveles.

Aunque es recomendable comenzar un proyecto con un solo módulo, a medida que este evoluciona y crece con la participación de múltiples programadores, se vuelve cada vez más importante la modularización. Por lo tanto, la modularización ayuda a mejorar la escalabilidad, legibilidad, calidad del código, capacidad de mantenimiento y apoya con la separación de preocupaciones. 

¿Una arquitectura utiliza solo un un paradigma de programación?

Absolutamente no. La idea de que todo es un objeto (programación orientada a objetos) es una falacia, en el proyecto a veces necesitamos simples estructuras de datos y en otras partes es mas útil usar la programación funcional. Los lenguajes multiparadigma son un ejemplo de la necesidad de integrar todos estos modelos conceptuales.

¿Podemos considerar que los conceptos ligados(SOLID, desacoplamiento de código, etc) a una arquitectura limpia se consideren como sobreingeniería y no justifiquen su beneficio?

WTF!😖, por supuesto que no. Todos los conceptos tratados en la arquitectura limpia apuntan, en general, a reducir el costo de vida útil del sistema y aumentan la productividad del programador o del equipo de desarrollo.

Podemos resumirlo a: "La simplicidad es importante, pero no siempre es la mejor solución a largo plazo".

En el contexto de Android, ¿Cómo se interpreta la idea "Apoyarse en el compilador para cumplir con el enfoque elegido"?

En Android, Gradle es la herramienta utilizada para construir proyectos y compilar el código fuente de una aplicación en un archivo APK. Por lo tanto, podemos utilizar Gradle para cumplir con el enfoque elegido, pero también podemos recurrir a las características o capacidades del lenguaje, como el uso de 'internal' en Kotlin para encapsular elementos dentro de un módulo.

¿Que significa que una arquitectura esta acoplada o dependa de un framework?

Por ejemplo, si en los servicios del componente movie establezco que las funciones devuelvan tipos de Rxjava, estaré obligando a los componentes que usen movie a depender de RxJava:

| componentes | código |
|-|-|
|![image](https://user-images.githubusercontent.com/39975255/236359079-02c98c0d-f418-4b79-a795-6d51be3c340f.png)|![image](https://user-images.githubusercontent.com/39975255/236359470-90afac26-3888-404d-90e0-581619f1fc3b.png)|

Por otro lado, es perfectamente valido usar librerías o framework del lado del detalle y no representar una dependencia, como por ejemplo en implementaciones.