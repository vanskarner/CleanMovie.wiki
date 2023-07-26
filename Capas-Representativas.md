<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Representative-Layers'>English</a>
</div>
<br>

<p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/ce815a2f-e57c-40c4-b14e-7d9e2f0148fb" alt="Layers" style="display: block; margin: auto;"></p>

Si hacemos cortes horizontales en el diagrama para agrupar capas, podemos encontrar capas más representativas para un sistema en comparación con la forma simplificada del diagrama original.

Es así que podemos distinguir, a partir del diagrama, lo siguiente:

* **Capa de Interfaz de Usuario**: Contiene tanto la infraestructura técnica (UI, Web, Devices) como los adaptadores de interfaz (Controller, Presenter, ViewModel). Aquí se encuentra los patrones MVC, MVP y MVVM, además de los adaptadores. Esta capa también se conoce como **Capa de Presentación** en otros contextos.

* **Capa de Lógica de Negocio**: Contiene las reglas de negocio de la aplicación (Use Cases) y de la empresa (Entities). Esta capa también se conoce como **Capa de Dominio** en otros contextos.

* **Capa de Persistencia**: Contienen tanto los adaptadores de interfaz (Gateways) como la infraestructura técnica (DB) relacionada con las operaciones de datos. Esta capa también se conoce como **Capa de Datos** en otros contextos.

Puedes encontrar una representación de cómo podrían estar dispuestos los elementos dentro de cada capa en la sección de [Boundaries](https://github.com/vanskarner/CleanMovie/wiki/L%C3%ADmites).