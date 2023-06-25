<p align="center">
  <img src="https://github.com/vanskarner/CleanMovie/assets/39975255/86e0b759-227a-4ed6-8aa4-a97bee26ab0b" alt="Humble Object Pattern" style="display: block; margin: auto;">
</p>

Patrón de diseño que separa el comportamiento difícil de probar (**_objeto humilde_**) del comportamiento fácil de probar (**_objeto inteligente_**).

El **_objeto humilde_** contiene el código difícil de probar debido generalmente a su dependencia con recursos externos. Este código difícil de probar normalmente se relaciona con:

- Interacciones con servicios externos:  Llamadas a servicios externos como bases de datos, APIs web u otros sistemas.
- Lógica condicional o algoritmos complejos: Código externo con algoritmos sofisticados que conduce a la necesidad de probar diferentes escenarios y condiciones.
- Dependencia de componentes externos: Librerías o frameworks.
- Acceso a recursos de hardware o sistemas operativos: Operaciones directas en el hardware o interacción con el sistema operativo.
- Código asíncrono: Si la asincronía no se maneja adecuadamente, genera incertidumbre.

El **_objeto inteligente_** contiene el código fácil de probar que se encuentra más cercano a la lógica de la aplicación. Este código fácil de probar se relaciona con los presentadores, casos de uso, y otros.

# Funcionamiento a grandes rasgos

Separa la lógica dependiente de recursos externos en un componente, módulo o clase considerado como humilde que contendrá todo el código difícil de probar reducido a funciones puntuales. Por otro lado, la lógica restante independiente de recursos externos residirá en un componente, módulo o clase considerado como inteligente que contendrá el comportamiento significativo de la aplicación.

|Ejemplo|
| --- |
| Posiblemente ya estés usando este patrón en el código de tu proyecto. Por ejemplo, una posible implementación MVP como se muestra en la imagen aplica este patrón y se puede distinguir lo siguiente: <br>- Vista: Es el objeto humilde porque contiene el código difícil de probar debido a su dependencia con recursos externos(Framework Android) <br>-Presentador: Es el objeto inteligente porque contiene el código fácil de probar y su lógica se relaciona con aceptar datos de la aplicación y formatearlos para la presentación <br>En este ejemplo el objetivo es obtener toda la lógica en el objeto inteligente y mantenerlo fuera de la vista.|
||

# Beneficios
- El código relacionado con el objeto humilde requiere pocas o casi ninguna prueba, ya que se reduce a funciones puntuales.
- Permite una fácil realización de pruebas y mantiene una clara separación entre la lógica difícil de probar y la lógica fácil de probar.
- Obtenemos un mayor control al proporcionar al objeto humilde solo la información que necesita en el momento adecuado.