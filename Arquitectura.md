La arquitectura de un sistema de software es la forma que se le da a un sistema dividido en componentes, especificando su disposición e interacción entre estos componentes. Esta arquitectura no es rígida y cambia a lo largo del tiempo debido a cambios en los requisitos, criterios de diseño y otras circunstancias, por lo que representa un equilibrio constante.

# Aspectos
- **Soporta el ciclo de vida del sistema**: Apunta a facilitar las fases de desarrollo, despliegue, operación y mantenimiento.
- **No se enfoca en los detalles operativos del sistema**: Guarda poca relación con el funcionamiento del sistema, solo a un nivel pasivo y cosmético.
- **Mantiene las opciones abiertas**: Ante los objetivos cambiantes, podemos recurrir a los principios de diseño (principios SOLID y principios de componentes) para mantener tantas opciones abiertas como sea posible.

# Relación con el Ciclo de Vida del Sistema
## Desarrollo
- **Una arquitectura descompone el sistema en componentes**: Esta descomposición garantiza la estabilidad y la integridad del sistema, al tiempo que permite a los equipos trabajar de forma independiente en cada uno de los componentes.

## Despliegue
- **Una arquitectura considera los desafíos del despliegue desde la etapa inicial**: La elección de un alto nivel de despliegue sin haber considerado previamente todos los aspectos puede resultar en un despropósito.

- **Una arquitectura facilita el despliegue inmediato**: La arquitectura no depende de los archivos de configuración ni tampoco de la organización de directorios o archivos. 

## Operación
La operación se puede analizar desde 2 perspectivas: rendimiento de la operación y esfuerzo cognitivo.
- **Una arquitectura tiene poca relación con el rendimiento de la operación**: La optimización del rendimiento es un detalle que pueden permitirse los componentes bien aislados, y se puede solucionar agregando más hardware y cambiando entre las distintas estrategias de despliegue a medida que cambien las necesidades operativas del sistema.
- **Una arquitectura se relaciona más con el esfuerzo cognitivo**: Entender lo que hace el sistema es parte crítica a nivel de operación e implica destacar casos de uso, funciones y comportamientos clave, visibles para los desarrolladores.

## Mantenimiento
- **Una arquitectura reduce el riesgo al agregar funciones o reparar defectos**: La descomposición en componentes bien aislados facilita las tareas de mantenimiento. 

# División del Sistema
Una arquitectura divide el sistema en capas horizontales y verticales para:
- Promover el desarrollo independiente: Permite la organización de equipos de desarrollo para abordar cada componente de forma independiente.
- Promover la implementación independiente: Permite cambiar capas horizontales o capas verticales(casos de uso) de manera simple.

![Divison del sistemav2](https://github.com/vanskarner/CleanMovie/assets/39975255/87dd10df-55b9-4de1-907d-4e93c850afc0)

# Estrategias de Despliegue
Una arquitectura no son detalles de despliegue, los componentes pueden estar desacoplados a tal grado que puedan cambiar entre los distintos niveles. Por lo tanto, una buena arquitectura permitirá avanzar y retroceder entre los distintos niveles mostrados.

En otras palabras, si creías que los monolitos, las unidades desplegables, la Arquitectura Orientada a Servicios (aunque no debería llamarse arquitectura) y los microservicios son arquitecturas o forman parte de tu arquitectura, déjame decirte que no lo son. En realidad, actúan más como medios para respaldar la demanda que requiere el sistema, es decir, estrategias de despliegue.

![image](https://github.com/vanskarner/CleanMovie/assets/39975255/771881f5-d77e-4953-a252-077d9a0283a8)
