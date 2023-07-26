<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Capas-Representativas'>Spanish</a>
</div>
<br>

<p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/ce815a2f-e57c-40c4-b14e-7d9e2f0148fb" alt="Layers" style="display: block; margin: auto;"></p>

If we make horizontal cuts in the diagram to group layers, we can find more representative layers for a system compared to the simplified form of the original diagram.

Thus, we can distinguish, from the diagram, the following:

* **User Interface Layer**: It contains both the technical infrastructure (UI, Web, Devices) and the interface adapters (Controller, Presenter, ViewModel). Here you will find the MVC, MVP and MVVM patterns, as well as the adapters. This layer is also known as **Presentation Layer** in other contexts.

* **Business Logic Layer**: It contains the business rules of the application (Use Cases) and of the company (Entities). This layer is also known as **Domain Layer** in other contexts.

* **Persistence Layer**: They contain both the interface adapters (Gateways) and the technical infrastructure (DB) related to data operations. This layer is also known as **Data Layer** in other contexts.

You can find a representation of how the elements could be arranged within each layer in the [Boundaries](https://github.com/vanskarner/CleanMovie/wiki/Boundaries) section.