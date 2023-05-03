1. ¿Tener la anotación inject en las clases se considera una dependencia hacia el framework de dagger?

No, Inject al igual que Named, Provider (No confundir con Provides de dagger), Qualifier, Scope y Singleton, pertenecen al paquete de extensiones estándar de Java conocido como Javax y proporciona funcionalidades adicionales a las incluidas en el paquete base de Java.

Podemos encontrar `javax.inject` en: https://mvnrepository.com/artifact/javax.inject/javax.inject

1. ¿Que diferencia hay entre Rxjava y las Coroutines en la arquitectura limpia?
Rxjava es una librería y las Coroutines son una extensión de kotlin, y en la arquitectura limpia tenemos por característica: "Independiente de Marcos de Trabajo". Esto supone que el uso de Coroutines cumple con esta característica porque es una extensión de kotlin, mientras que Rxjava no lo hace.

Con esto no quiero decir que no uses Rxjava, sino úsalo pero del lado del detalle.