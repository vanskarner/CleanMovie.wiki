El componente principal se encarga de **establecer las condiciones y configuraciones iniciales**, recopilar todos los recursos externos y luego entregar el control a la política de alto nivel de la aplicación. Este componente está compuesto por todas las fábricas, estrategias, instalaciones globales y marcos de inyección de dependencia.



| Example |
| --- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/4a827d13-4da6-42e3-889d-7ecb07a85f55" alt="The Main Component" style="display: block; margin: auto;"></p> |
|En el ejemplo, **Main** conoce a todos los otros componentes del sistema porque crea las condiciones iniciales, y luego cede el control a los niveles más altos. El componente Main es el de mas bajo nivel.|

# Main como Complemento
Es válido tener múltiples Componentes Principales, uno para cada configuración de la aplicación, como para desarrollo, producción y pruebas; incluso, es posible tener uno para cada país, jurisdicción o cliente. Por lo tanto, se podría considerar a **Main como un componente de complemento de la aplicación** que se encuentra detrás de un límite arquitectónico.

| Example |
| --- |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/731df626-04ca-4887-8b02-05262795457d" alt="Main as Plugin" style="display: block; margin: auto;"></p> |
| Al tratar al componente main como un plugin el problema de la configuración se hace mas manejable. Los cambios en Main no causarán que otras partes del sistema se rompan, sino que solo serán cuestiones de configuración. |
