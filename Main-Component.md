<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Componente-Main'>Spanish</a>
</div>
<br>

<p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/46a16878-e807-496d-8158-95fb1e6713e2" alt="Main Component" style="display: block; margin: auto;"></p>

The main component is responsible for **establishing the initial conditions and configurations**, gathering all external resources and then handing over control to the application's high-level policy. This component is composed of all factories, strategies, global facilities and dependency injection frameworks.

It is valid to have multiple components of this type, whether for development, production, testing, for a specific customer or country, among others. Therefore, one could consider **Main as an application add-on component**, located behind a boundary that allows changes in "Main" not to cause other parts of the system to break, but to be reduced to configuration issues.

| Example |
| --- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/2a0b76c5-70d8-4f17-9ae9-0bb88a1f1005" alt="The Main Component" style="display: block; margin: auto;"></p> |
| **Main** knows all the other components of the system because it creates the initial conditions, and then relinquishes control to the higher levels. The Main component is the lowest level component.|
