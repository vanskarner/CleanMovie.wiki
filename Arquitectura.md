La arquitectura de un sistema de software es la forma que se le da a un sistema dividido en componentes, especificando su disposición e interacción entre estos componentes. Esta arquitectura no es rígida y cambia a lo largo del tiempo debido a cambios en los requisitos, criterios de diseño y otras circunstancias, por lo que representa un equilibrio constante.

## Aspectos de una arquitectura
- Soporta el ciclo de vida del sistema y apunta a facilitar sus fases de desarrollo, despliegue, operación y mantenimiento.
- Guarda poca relación con el funcionamiento del sistema, solo a un nivel pasivo y cosmético.

## Relación con el ciclo de vida del sistema
- Desarrollo
  - Una arquitectura descompone el sistema en componentes: Esta descomposición garantiza la estabilidad y la integridad del sistema, al tiempo que permite a los equipos trabajar de forma independiente en cada uno de los componentes.

- Despliegue
  - Una arquitectura considera los desafíos del despliegue desde la etapa inicial: La elección de un alto nivel de despliegue sin haber considerado previamente todos los aspectos puede resultar en un despropósito.
  - Una arquitectura facilita el despliegue inmediato: La arquitectura no depende de los archivos de configuración ni tampoco de la organización de directorios o archivos. 

- Operación
  - La operación se puede analizar desde 2 perspectivas: rendimiento de la operación y esfuerzo cognitivo.
    - Una arquitectura tiene poca relación con el rendimiento de la operación: La optimización del rendimiento es un detalle que pueden permitirse los componentes bien aislados, y se puede solucionar agregando más hardware y cambiando entre las distintas estrategias de despliegue a medida que cambien las necesidades operativas del sistema.
    - Una arquitectura se relaciona más con el esfuerzo cognitivo: Entender lo que hace el sistema es parte crítica a nivel de operación e implica destacar casos de uso, funciones y comportamientos clave, visibles para los desarrolladores.

- Mantenimiento
  - Una arquitectura reduce el riesgo al agregar funciones o reparar defectos: La descomposición en componentes bien aislados facilita las tareas de mantenimiento. 
-------------------

## Ejemplo
El siguiente ejemplo es una representación simplificada de un pequeño sistema para el departamento de cobranzas:

```mermaid
flowchart TB
    WebPresentation -.-> Acreedor
    Acreedor -.-> Cartera
    Cartera -.-> Deuda
    Deuda -.-> Deudor
    Deuda -.-> Producto
    Deuda -.-> Actividad
    Cartera -.-> Cobranza
    Cobranza -.-> Actividad

    WebPresentation["«component»
    Web Page"]
    Acreedor["«component»
    Creditor"]
    Cartera["«component»
    Portfolio"]
    Deuda["«component»
    Debt"]
    Deudor["«component»
    Debtor"]
    Actividad["«component»
    Activity"]
    Cobranza["«component»
    Collection"]
    Producto["«component»
    Product"]
```
- El desacoplamiento de los casos de uso y las capas también ofrece un alto grado de flexibilidad en la implementación
- Una buena arquitectura permitirá que un sistema pase de monolito, luego crezca hasta convertirse en un conjunto de unidades implementables de forma independiente y finalmente a microservicios, como tambien la arquitectura permitira la reversión hasta el nivel de monolito.
- La arquitectura permite que las implementaciones grandes puedan usar un modo, mientras que las implementaciones pequeñas pueden usar otro.

### Predominio del concepto de negocio
Esta arquitectura enfatiza globalmente su propósito, cualquier desarrollador sabe la finalidad de ese sistema con solo ver sus componentes.
El hecho de que el sistema se entregue en la web usando algunos de los patrones vistos anteriormente es un detalle, ya que su arquitectura no se orientado a satisfacerlo.
La arquitectura no se ve influida por cómo se entregue el sistema
Esta arquitectura admite la organización de equipo de componentes.