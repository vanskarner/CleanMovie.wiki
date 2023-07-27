<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Main-Component'>English</a>
</div>
<br>

<p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/46a16878-e807-496d-8158-95fb1e6713e2" alt="Main Component" style="display: block; margin: auto;"></p>

El componente principal se encarga de **establecer las condiciones y configuraciones iniciales**, recopilar todos los recursos externos y luego entregar el control a la política de alto nivel de la aplicación. Este componente está compuesto por todas las fábricas, estrategias, instalaciones globales y marcos de inyección de dependencia.

Es válido tener múltiples componentes de este tipo, ya sea para el desarrollo, producción, pruebas, para un cliente o país específico, entre otros. Por lo tanto, se podría considerar a **Main como un componente de complemento de la aplicación**, ubicado detrás de un límite que permite que los cambios en "Main" no causen que otras partes del sistema se rompan, sino que se reduzcan a cuestiones de configuración.

| Ejemplo |
| --- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/2a0b76c5-70d8-4f17-9ae9-0bb88a1f1005" alt="The Main Component" style="display: block; margin: auto;"></p> |
| **Main** conoce a todos los otros componentes del sistema porque crea las condiciones iniciales, y luego cede el control a los niveles más altos. El componente Main es el de más bajo nivel.|
