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

El uso de estas anotaciones del paquete `javax.inject` no infringe ninguna regla, aunque si considero que seria mas limpio que se ubiquen en módulos de configuración (módulos dagger). 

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
Y así el presentador quedaría libre de anotaciones(incluyendo inject), esto también se puede aplicar para los demás componentes(casos de uso, implementaciones de repositorios,etc):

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
El uso de @Provides permite que el módulo Dagger sea el único que conozca estas anotaciones; sin embargo, la razón por la que se recomienda @Binds es porque genera menos código y es más eficiente que @Provides. Además, se usa para indicarle a Dagger qué implementación debería tener una interfaz, como se detalla aquí.

Personalmente me inclino más por @Provides, ya que libera a las clases de conocer estas anotaciones, aunque me gustaría que no tuviera esas desventajas.