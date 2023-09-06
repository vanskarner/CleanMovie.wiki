<p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/4bbe8a10-66a6-489b-91a7-9dfae047a39f" alt="Testing" style="display: block; margin: auto;"></p>

Toda buena arquitectura dispone de pruebas que ayuden a garantizar la calidad del software, validar los cambios, mantener la integridad de la arquitectura y facilitar la refactorización. En otras palabras, las pruebas, al igual que el código de producción, también se diseñan para generar estructuras de alta cohesión y bajo acoplamiento.

# Aspectos
* Las pruebas, al igual que el código de producción, utilizan los principios de SOLID y los principios de componentes.
* Siguen la regla de dependencia de la Arquitectura Limpia.
* Su función es apoyar el desarrollo y no la operación.
* Una prueba que es difícil de probar generalmente está mal diseñada.
* Todas las pruebas son iguales desde un punto de vista arquitectónico.

# Fases
Toda prueba puede presentar las siguientes fases:

1. Configuración (Setup): Preparación de los recursos y condiciones iniciales necesarios para la prueba, como puede ser la creación de objetos o la configuración del entorno. A estos recursos y condiciones iniciales se les conoce como "Test Fixtures" o simplemente como "Fixtures".
1. Ejecución (Exercise): Ejecución del código o componente que se desea probar. Aquello que se está probando se le conoce como "SUT" (System Under Test), y puede ser una clase o método e inclusive la aplicación completa dependiendo del tipo de prueba que se esté llevando a cabo.
1. Verificación (Verify): Comprobación del comportamiento o resultado de la acción ejecutada en la fase de anterior satisfaga las expectativas y requisitos definidos para la prueba.
1. Limpieza (Teardown): Liberación de recursos o restauración del entorno a su estado original, garantizando que la prueba no tenga efectos secundarios que puedan afectar otras pruebas.

## Ejemplo
1. Usando sólo métodos de prueba: Cada método de prueba crea o delega la creación de sus propios accesorios (fixtures) y es independiente de las otras pruebas. Estos métodos de prueba deben incluir, en la medida de lo posible, solo las particularidades necesarias para su propósito.

| Ventajas | Desventajas |
| --- | --- |
| - Pruebas independientes: Cada prueba no depende de las otras por lo que no causarán problemas | - Código repetitivo: Es evidente la cantidad de código repetitivo en la creación de los accesorios <br> - Pruebas lentas: Como cada prueba crea sus accesorios hace que sea lenta la ejecución de la clase de prueba. |

En el ejemplo la ejecución de las pruebas no es un problema, pero se puede hacer mejor porque es evidente la cantidad de código repetitivo.

```java
public class CheckItemUsecaseTest {

    @Test
    public void execute_withValidID_itemExists() throws Exception {
        //Fase de Configuración        
        Item item = createSampleItem();
        ExecutorService executorService = TestExecutorServiceFactory.create();
        Repository fakeRepository = FakeRepositoryFactory.createRepository();
        fakeRepository.saveItem(item).await();
        CheckItemUsecase useCase = new CheckItemUsecase(executorService,fakeRepository);
        //Fase de Ejecución
        boolean exists = useCase.execute(item.id).get();
        //Fase de Verificación
        assertTrue(exists);
        //Fase de Limpieza
        usecase.clear();
    }

    @Test
    public void execute_withInvalidID_itemNotExists() throws Exception {
        //Fase de Configuración
        ExecutorService executorService = TestExecutorServiceFactory.create();
        Repository fakeRepository = FakeRepositoryFactory.createRepository();
        CheckItemUsecase useCase = new CheckItemUsecase(executorService,fakeRepository);
        //Fase de Ejecución
        boolean exists = useCase.execute(666).get();
        //Fase de Verificación
        assertFalse(exists);
        //Fase de Limpieza
        usecase.clear();
    }

    //...

}
```
2. Usando la configuración y limpieza implícita: Dependiendo de la herramienta que utilices para las pruebas, tendrás la capacidad de agrupar las fases de configuración y limpieza de accesorios esenciales y comunes para varias pruebas, de modo que cada prueba llamara a la fase de configuración y a la fase de limpieza.

| Ventajas | Desventajas |
| --- | --- |
| - Mayor legibilidad: Al disponer de los accesorios necesarios pero irrelevantes para comprender la prueba en otro lugar, esta se vuelve más fácil de entender. <br>  - Eliminación de duplicación de código: Gran parte de la duplicación de código producto de la fase de configuración y limpieza desaparece. | - Posibilidad de pruebas oscuras: Son pruebas que resultan difíciles de comprender a primera vista, y esto ocurre cuando los accesorios específicos (no comunes) de una prueba no son visibles para entender dicha prueba en particular. <br> - Posibilidad de pruebas frágiles: Ocurre cuando hay pruebas que realmente no requieren accesorios idénticos y cuando se modifica un accesorio común para adaptarse a una nueva prueba, varias otras pruebas fallan. |

En el siguiente ejemplo, se utiliza correctamente la configuración y limpieza implícita con JUnit 4.0. Esta versión de JUnit cuenta con la etiqueta @Before para la fase de configuración y la etiqueta @After para la fase de limpieza. Por lo tanto, el método execute_withValidID_itemExists primero invocará a setup, luego ejecutará su contenido y, finalmente, llamará a tearDown, proceso que se repetirá en los demás métodos.

```java
public class CheckItemUsecaseTest {
    Repository fakeRepository;
    CheckItemUsecase useCase;

    @Before
    public void setUp() {
        //Fase de Configuración
        ExecutorService executorService = TestExecutorServiceFactory.create();
        fakeRepository = FakeRepositoryFactory.createRepository();
        useCase = new CheckItemUsecase(executorService,fakeRepository);
    }

    @After
    public void tearDown() {
        //Fase de Limpieza
        usecase.clear();
    }

    @Test
    public void execute_withValidID_itemExists() throws Exception {
        //Fase de Configuración
        Item item = createSampleItem();
        fakeRepository.saveItem(item).await();
        //Fase de Ejecución
        boolean exists = useCase.execute(item.id).get();
        //Fase de Verificación
        assertTrue(exists);
    }

    @Test
    public void execute_withInvalidID_itemNotExists() throws Exception {
        //Fase de Ejecución
        boolean exists = useCase.execute(666).get();
        //Fase de Verificación
        assertFalse(exists);
    }

    //...

}
```

3. Usando configuración y Limpieza en conjunto de accesorios: Dependiendo de la herramienta que utilices para las pruebas, puedes agrupar la fase de configuración y limpieza de aquellos accesorios compartidos esenciales que solo necesitan ejecutarse una vez. De esta forma, la fase de configuración se ejecutará solo una vez para todas las pruebas, y la fase de limpieza se realizará únicamente al finalizar la última prueba.

Ventajas
- Pruebas más rápidas: Al configurar los accesorios de suite una vez para todas las pruebas en lugar de hacerlo repetidamente para cada prueba, se ahorra tiempo y recursos, lo que puede acelerar la ejecución de las pruebas.
- Mantiene la consistencia: Garantiza que todas las pruebas en la suite se ejecuten en un estado consistente y reduce errores de configuración.

Desventajas
- Mayor complejidad inicial: Configurar los accesorios de suite puede requerir más esfuerzo y planificación inicial, especialmente cuando se tienen pruebas con diferentes requerimientos de accesorios.
- Potencial para efectos secundarios no deseados: Si no se maneja adecuadamente, el uso de accesorios compartidos puede llevar a efectos secundarios no deseados entre pruebas, lo que puede dificultar la detección y corrección de errores.
- Pruebas frágiles: Al compartir accesorios entre pruebas, existe la posibilidad de que una prueba afecte accidentalmente el estado de los accesorios de otra prueba, lo que puede dificultar el aislamiento de las pruebas y conducir a fallos.

```java
public class MovieRemoteRxRepositoryTest {
    static TestSimulatedServer simulatedServer;
    static TestJsonParser jsonService;
    static CompositeDisposable compositeDisposable;
    static String baseImageUrl = "https://image.tmdb.org/t/p/w500";
    static MovieRemoteRxRepository repository;

    @BeforeClass
    public static void setupClass() throws IOException {
        //Fase de Configuración
        simulatedServer = TestSimulatedServerFactory.create(MovieRemoteRxRepositoryTest.class);
        jsonService = TestJsonParserFactory.create(MovieRemoteRxRepositoryTest.class);
        compositeDisposable = new CompositeDisposable();
        simulatedServer.start(1010);
        repository = createRepository(compositeDisposable,simulatedServer.url());
    }

    @AfterClass
    public static void tearDownClass() throws IOException {
        //Fase de Limpieza
        simulatedServer.shutdown();
    }

    @After
    public void tearDown() {
        //Fase de Limpieza
        compositeDisposable.clear();
    }

    @Test
    public void getMovies_whenHttpIsOK_returnList() throws Exception {
        //Fase de Configuración
        String fileName = "upcoming_list.json";
        simulatedServer.enqueueFrom(fileName, HttpURLConnection.HTTP_OK);
        MoviesResultDTO expectedList = jsonService.from(fileName, MoviesResultDTO.class);
        //Fase de Ejecución
        List<MovieDS> actualList = repository.getMovies(1).get().list;        
        //Fase de Verificación
        assertEquals(expectedList.results.size(), actualList.size());
    }

    //Aqui la Fase de Verificación se realiza en: "(expected = MovieRemoteError.ServiceUnavailable.class)"
    @Test(expected = MovieRemoteError.ServiceUnavailable.class)
    public void getMovies_whenHttpUnavailable_throwServiceUnavailable() throws Exception {
        //Fase de Configuración
        simulatedServer.enqueueEmpty(HttpURLConnection.HTTP_UNAVAILABLE);
        //Fase de Ejecución
        repository.getMovies(1).get();
    }

    //Aqui la Fase de Verificación se realiza en: "(expected = MovieRemoteError.Unauthorised.class)"
    @Test(expected = MovieRemoteError.Unauthorised.class)
    public void getMovies_whenHttpUnauthorized_throwUnauthorised() throws Exception {
        //Fase de Configuración
        simulatedServer.enqueueEmpty(HttpURLConnection.HTTP_UNAUTHORIZED);
        //Fase de Ejecución
        repository.getMovies(1).get();
    }

    //...

}
```

# Entendiendo las pruebas
Independiente de las herramientas que estés utilizando para las pruebas puedes entender lo siguiente:


# Convenciones de nomenclatura de pruebas
La siguiente convención difiere sutilmente de la planteada en el libro pero la esencia es la misma:

1. Cuando necesitas agregar contexto: [Método o característica a probar] + [Escenario de prueba] + [Comportamiento esperado]
1. Cuando la prueba es simple: [Método o característica a probar] + [Comportamiento esperado]

# Conceptos básicos

# Tipos de pruebas de software
Aunque todas las pruebas son iguales desde un punto de vista arquitectónico, se pueden distinguir diferentes tipos según el contexto:

|Pruebas|Descripción|
|---|---|
|Unitarias|Verificación individual de métodos o funciones de clases, componentes o módulos que usa el software.|
|Integración|Verificación en conjunto de los diferentes módulos o servicios que usa el software.|
|Funcionales|Verificación de los requisitos empresariales, esperando solo el resultado de una acción y dejando de lado los estados intermedios necesarios para completar dicha acción.|
|Integrales|Verificación de los diferentes flujos de usuario, para que funcionen según lo previsto, esto se realiza replicando el comportamiento del usuario con el sistema.|
|Aceptación|Verificación de satisfacción de los requisitos empresariales ejecutando toda la aplicación durante las pruebas, son pruebas que simulan el comportamiento de usuario e incluso miden el rendimiento.|
|Rendimiento|Verificación del rendimiento del sistema con una carga de trabajo determinada para medir su capacidad de respuesta.|
|Humo|Verificación de las principales funciones del sistema para garantizar su funcionamiento según lo previsto a través de pruebas sencillas y rápidas.|

# Tipos de dobles de prueba
Un doble de prueba es una versión de una clase diseñada específicamente para pruebas. Está destinado a reemplazar la versión real de una clase en las pruebas. 

|Tipo|Descripción|
|---|---|
|Fake|Dispone de una implementación funcional para satisfacer solo a la prueba.|
|Mock|Emula el comportamiento y puede pasar o fallar dependiendo de si sus métodos fueron llamados correctamente.|
|Stub|No incluye lógica y solo retorna lo que se ha programado.|
|Dummy|Se necesita solo pasar pero no para ser usado, generalmente como parámetro.|
|Spy|Recaba información adicional, como el número de veces que se llamó a un método en específico.|

# Desarrollo Guiado por Pruebas (TDD)
Definitivamente, al hablar de pruebas de software, el concepto de TDD se hace presente. TDD es una escuela de pensamiento de programación que se basa en escribir primero las pruebas y luego el código para satisfacer esas pruebas, por lo que es común que la primera vez que se ejecuta una prueba falle porque el código necesario para pasar la prueba aún no ha sido escrito.

|Representación|
|---|
|![image](https://github.com/vanskarner/CleanMovie/assets/39975255/b69b871c-7f8f-4053-a8f0-0c71248ab6b4)|
|Este desarrollo continuo y repetitivo garantiza que el código este siempre probado y mantenga la calidad a lo largo del tiempo.|