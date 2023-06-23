Esta es la esencia del patrón Humble Object:
<blockquote>
<p>We extract the logic into a separate, easy-to-test component that is decoupled from its environment.</p>
<footer>- Gerard Meszaros, <cite>XUnit Test Patterns: Refactoring Test Code</cite>, 2007</footer>
</blockquote>

Este patrón separa el comportamiento difícil de probar en un objeto humilde y el comportamiento fácil de probar en un objeto comprobable.
El objeto comprobable contiene la lógica de nuestra aplicación que no requiere de recursos externos para ser probada, como el presentador, los casos de uso, entre otros.

El código difícil de probar es aquel que está estrechamente relacionado con algún tipo de framework o libreria, estos pueden ser componentes visuales o componentes transaccionales. En otros casos, los objetos pueden ser difíciles de probar porque se ejecutan de forma asíncrona porque la asincronía de estos objetos introduce incertidumbre

Como funciona
Extraemos la lógica que no depende de recursos externos en un componente comprobable, este componente comprobable implementa una interfaz de servicio que consta de métodos que exponen la lógica del componente no comprobable

el componente Humble Object se convierte en una capa de adaptador muy delgada que contiene muy poco código en relación a la lógica general de la aplicación. El componente Humble Object delega sus responsabilidad al componente comprobable.
 Si el componente comprobable necesita información del contexto, Humble Object es responsable de recuperarla y pasarla al componente comprobable
El código de Humble Object suele ser tan simple que a menudo no nos molestamos en escribir pruebas para él porque puede ser bastante difícil configurar el entorno necesario para ejecutar esas pruebas.

Cuando usarlo
Cuando un componente tiene un lógica no trivial y es dificil instaciarlo porque depende de un marco o solo se puede acceder de forma asincrona.
---
El código del componente humilde es aquel difícil de probar debido a su complejidad o a su dependencia de componentes externos. El codigo dificil de probar normalmente se relaciona con:
- Interacciones con servicios externos:  Si el código realiza llamadas a servicios externos, como bases de datos, APIs web u otros sistemas, estas interacciones pueden ser difíciles de probar debido a la necesidad de configuraciones específicas o a la falta de control sobre los datos proporcionados por el servicio externo.
- Lógica condicional o algoritmos complejos: Si el código contiene lógica condicional compleja o algoritmos sofisticados, puede ser complicado establecer los diferentes escenarios y las condiciones necesarias para cubrir todas las posibilidades durante las pruebas.
- Dependencia de componentes externos: Si el código depende de librerías o frameworks externos, puede resultar difícil de probar debido a la necesidad de configurar y simular adecuadamente esos componentes externos durante las pruebas.
- Código que implica acceso a recursos de hardware o sistemas operativos: Si el código realiza operaciones directas en el hardware o interactúa con el sistema operativo, puede ser complicado replicar y controlar estos recursos durante las pruebas unitarias.

En general, el código que es difícil de probar tiende a ser aquel que tiene dependencias externas, lógica compleja o condiciones difíciles de replicar. Estos son los tipos de código que se encapsulan en el objeto humilde para facilitar las pruebas y mantener una separación clara entre la lógica difícil de probar y la lógica fácil de probar en el objeto principal.
