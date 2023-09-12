<div align="right" size="1px">
<a href='https://github.com/vanskarner/CleanMovie/wiki/Component-Principles'>English</a>
</div>
<br>

Los componentes para los principios pueden ser vistos como la agrupación de clases u otros artefactos de software que tienen un único propósito dentro de un sistema y que pueden vincularse con otros componentes. 

Por otro lado, los principios de componentes son indicaciones de cómo construir y relacionar componentes en una arquitectura. Existen dos tipos de principios: los Principios de Cohesión y los Principios de Acoplamiento, cada uno compuesto por tres principios:

# Principio de Cohesión de Componentes
Principios que determinan la asignación de clases u otros artefactos de software en un componente.

## REP: Principio de Equivalencia de Reutilización/Liberación
<blockquote>
<p>El gránulo de la reutilización es el gránulo de la liberación.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture: A Craftsman’s Guide to Software Structure and Design</cite>, 2017</footer>
</blockquote>

Un componente debe estar compuesto por artefactos de software que comparten un propósito y una razón significativa para estar juntos para su publicación.

## CCP: Principio Común de Cierre
<blockquote>
<p>Reúne en componentes aquellas clases que cambian por las mismas razones y en los mismos momentos. Separa en componentes diferentes aquellas clases que cambian en momentos y por motivos distintos.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture: A Craftsman’s Guide to Software Structure and Design</cite>, 2017</footer>
</blockquote>

Un componente debe tener una estrategia de cierre para reducir al mínimo los cambios posibles frente a un cambio de requisitos. 

Este principio es una extensión de [SRP](https://github.com/vanskarner/CleanMovie/wiki/Principios-SOLID#principios-de-responsabilidad-%C3%BAnica), ya que se alinea con la descripción: _"Un componente no debe tener múltiples razones para cambiar"_. Además, se relaciona con [OCP](https://github.com/vanskarner/CleanMovie/wiki/Principios-SOLID#principio-abierto---cerrado), ya que se alinea con la descripción: _"Reúne en un mismo componente aquello que esté cerrado a los mismos tipos de cambio"_.

## CRP: Principio Común de Reutilización
<blockquote>
<p>No obligues a los usuarios de un componente a depender de cosas que no necesitan.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture: A Craftsman’s Guide to Software Structure and Design</cite>, 2017</footer>
</blockquote>

Un componente debe contener artefactos de software que tiendan a ser reutilizados juntos, mientras que aquellos que no estén vinculados estrechamente entre sí no deben formar parte del componente.

Este principio es una extensión de [ISP](https://github.com/vanskarner/CleanMovie/wiki/Principios-SOLID#principio-de-segregaci%C3%B3n-de-interfaces), ya que se alinea con la descripción: _"No dependan de componentes que tienen clases o módulos que no necesite"_.

## Diagrama de Tensión de los Principios de Cohesión

El siguiente diagrama se creó en base al que se presenta en el libro **Clean Architecture: A Craftsman’s Guide to Software Structure and Design** (2017) y solo se añadió algunos elementos. 

| Diagrama |
| --- |
| Este diagrama representa los efectos conflictivos de los 3 principios de cohesión a la hora de estructurar componentes y nos sirve para identificar y equilibrar ciertas preocupaciones arquitectónicas. Por ejemplo, si nos centramos únicamente en los principios de CCP y CRP, el resultado será un componente difícil de reutilizar. También se destaca que seguir los principios de REP y CCP aumentan el tamaño del componente, mientras que seguir el principio de CRP hace lo opuesto. |
|![TensionDiagramCohesionPrinciples](https://github.com/vanskarner/CleanMovie/assets/39975255/6571f418-2417-44e4-8b82-1d52c891e8e1)|

Es importante destacar que la estructura de los componentes deben responder a la necesidad actual que esta mas relacionada con la forma en que se desarrolla y utiliza el proyecto que con su funcionalidad real. Por lo tanto, los componentes se ubicarán en diferentes posiciones del diagrama a medida que el sistema de software evolucione y madure con el tiempo.

# Principios de Acoplamiento de Componentes
Principios que definen como se relacionan los componentes.

## ADP: Principio de las dependencias acíclicas
<blockquote>
<p>No permita ciclos en el gráfico de dependencia de componentes.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture: A Craftsman’s Guide to Software Structure and Design</cite>, 2017</footer>
</blockquote>

La dependencia entre componentes debe estar libre de ciclos, ya sea mediante la creación de un nuevo componente o aplicando la inversión de dependencias para romper los ciclos.

| Violación de ADP | Solución 1: Crear un nuevo componente |
| --- | --- |
| Podemos observar que existe un ciclo representado por flechas rojas entre los componentes User, Project y Authorization, por lo que supone una violación a este principio. | Para romper este ciclo, se puede crear un nuevo componente en el cual se ubicarían los elementos comunes para Project y Authorization. De esta manera, ambos componentes dependerían del nuevo componente Permissions |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/9b14979e-2c5c-4608-aae6-f14c517bda33" alt="ADP Violation" style="display: block; margin: auto;"></p> | <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/bbb278f7-cf96-460d-b1ed-aa20acb641d3" alt="ADP Solution 1" style="display: block; margin: auto;"></p> |

| Solución 2: Inversión de dependencias |
| --- |
| Otra forma de romper este ciclo es recurrir a la inversión de dependencias. Por ejemplo, el componente Project declara los servicios que necesita, como en el caso de Permissions, y el componente Authorization implementa ese servicio. |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/62bb88d2-fb9d-4b90-b58d-cc4ac7c6dd3d" alt="ADP Solution 2" style="display: block; margin: auto;"></p> |

## SDP: Principio de dependencias estables
<blockquote>
<p>Dependa en la dirección de la estabilidad.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture: A Craftsman’s Guide to Software Structure and Design</cite>, 2017</footer>
</blockquote>

Cualquier componente volátil no debería depender de otro componente difícil de cambiar, ya que también se volverá complicado cambiarlo. 

SDP apunta a la estabilidad, donde un componente se considera estable cuando varios otros componentes dependen de él, mientras que se considera inestable cuando no tiene componentes que lo utilicen. 

| Ejemplo: Componente Estable e Inestable |
| :---: |
| ![image](https://github.com/vanskarner/CleanMovie/assets/39975255/4f75d249-c96a-4d96-907b-6b14197080bc) |

### Métrica en SDP
SDP cuenta con la fórmula llamada _**Inestabilidad (I)**_ y establece que la métrica _**I**_ de un componente debe ser mayor que la métrica _**I**_ de los componentes de los cuales depende.

| Fórmula | Descripción |
| --- | --- |
| $I=\displaystyle\frac{Fan-out}{Fan-in + Fan-out}$ | **I**: Inestabilidad <br> **Fan-in**: Número de clases externas con dependencias entrantes <br> **Fan-out**: Número de clases internas con dependencias salientes<br><br>**Donde**: <br>I : rango [0,1] <br> I = 0 : Componente Máximamente Estable <br> I = 1 : Componente Máximamente Inestable |

| Ejemplo: Calculando la métrica en el componente User |
| --- |
| Métrica en Componente User:<br>El valor de **Fan-in** es 3<br>El valor de **Fan-out** es 1<br>Por lo tanto:  $I=\displaystyle\frac{1}{3 + 1}$ = $\displaystyle\frac{1}{4}$ = 0.25 <br><br>Es útil al diagramar ubicar los componentes cambiables (inestables) en la parte superior, como se muestra con los componentes de Presentación y Persistencia, porque si notamos flechas que apuntan hacia arriba, supondrían una violación al SDP y también de ADP. Esto se debe a que los componentes estables no deberían depender de componentes inestables. |
| ![ApplyingSDP](https://github.com/vanskarner/CleanMovie/assets/39975255/7e3c67ac-f3d0-4e81-9043-3eadbb584472) |

| Violación de SDP |
| --- |
| En este caso, el componente Authentication está diseñado para ser fácilmente modificable (inestable) cuando sea necesario. Sin embargo, alguien a cargo del componente User ha establecido una dependencia hacia Authentication, lo cual provoca que cualquier cambio en Authentication tenga un impacto en User y en sus dependientes. Además, si comparamos las métricas de 0.33 para User y de 1 para Authentication, esto indica una violación de SDP |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/16b4cce7-e5b5-41d0-b741-6b58bf169d0b" alt="SDP Violation" style="display: block; margin: auto;"></p> |

| Solución al problema anterior |
| --- |
| Podemos solucionar este problema aplicando la inversión de dependencias, lo que resultaría en la creación de un nuevo componente abstracto llamado GeneralServices. En este componente abstracto, colocamos la abstracción que utilizará User y la que implementará Authentication, de manera que las métricas para cada componente concuerdan. Estos componentes abstractos son una táctica común en lenguajes de tipado estático como C# y Java, pero no existen en lenguajes de tipado dinámico como JavaScript y Python, ya que no lo requieren. |
| <p align="center"><img src="https://github.com/vanskarner/CleanMovie/assets/39975255/37c59b92-2ba7-4f90-b52d-4bf9188b7966" alt="SDP Solution" style="display: block; margin: auto;"></p> |

## SAP: Principio de abstracciones estables
<blockquote>
<p>Un componente debe ser tan abstracto como estable.</p>
<footer>- Robert C. Martin (Uncle Bob), <cite>Clean Architecture: A Craftsman’s Guide to Software Structure and Design</cite>, 2017</footer>
</blockquote>

Un componente estable debe ser abstracto para permitir su extensión a través del uso de interfaces, clases abstractas u otros artefactos abstractos, y está orientado a encapsular políticas de alto nivel. Por otro lado, un componente inestable debe ser concreto e incluir el software volátil que se puede cambiar fácilmente. 

Este principio en conjunto con SDP son una extensión de [DIP](https://github.com/vanskarner/CleanMovie/wiki/Principios-SOLID#principio-de-inversi%C3%B3n-de-dependencias) para los componentes.

### Métrica en SAP
SAP cuenta con la fórmula _**Abstracción (A)**_ y su valor representa la proporción de interfaces y clases abstractas en un componente en relación al número total de clases en el componente.

| Fórmula | Descripción |
| --- | --- |
| $A=\displaystyle\frac{Na}{Nc}$ | **A**: Abstracción<br> **Na**: Número de clases abstractas e interfaces en el componente <br> **Nc**: Número de clases concretas en el componente<br><br>**Donde**: <br>A : rango [0,1] <br> A = 0 : Componente Máximamente Concreto  <br> A = 1 : Componente Máximamente Abstracto|

| Ejemplo: Calculando la métrica en el componente User |
| --- |
| Métrica en Componente User:<br>El valor de **Na** es 3<br>El valor de **Nc** es 6<br>Por lo tanto:  $A=\displaystyle\frac{3}{6}$ = 0.5 <br><br>Se puede observar que los componentes User y Publication son tan estables como abstractos. Esta abstracción les permite ser extendidos y además, estos componentes incluyen las políticas de alto nivel. |
| ![SAP_Example](https://github.com/vanskarner/CleanMovie/assets/39975255/db40aecd-d8b9-4d4c-a716-c7eac29154df) |

## Gráfico de Inestabilidad/Abstracción
El siguiente gráfico está basado al mostrado en el libro **Clean Architecture: A Craftsman’s Guide to Software Structure and Design** (2017). Nos ayuda a identificar las zonas a las que debemos apuntar (zona verde) y las zonas que debemos evitar (zona roja) al distribuir las métricas mostradas en SDP y SAP de cada componente.

<p align="center">
<img src="https://github.com/vanskarner/CleanMovie/assets/39975255/aa2c97a8-0ad0-46f4-a76a-ed717a829c3d" alt="Instability/Abstractness Graph" style="display: block; margin: auto;">
</p>

:red_square: **Zonas de Exclusión**: Por lo general, evite que sus componentes se encuentren en la zona de dolor y en la zona de inutilidad.
* Zona de dolor: Los componentes ubicados aquí son difíciles de cambiar y extender. En esta área se pueden encontrar esquemas de bases de datos, bibliotecas de utilidades, entre otros.
* Zona de Inutilidad: Los componentes ubicados aquí son elementos de software sin usar porque son muy abstractos y sin dependientes. En esta área pueden encontrarse interfaces que nunca fueron implementadas.

:green_square: **La Secuencia Principal**: Es la zona más deseable donde se deben ubicar los componentes. Debemos apuntar a los extremos de la secuencia principal (puntos verdes) o cerca de esta (línea verde).

| Ejemplo: Ubicando componentes en el gráfico de Inestabilidad/Abstracción |
| --- |
| Es fundamental destacar que este ejemplo es meramente ilustrativo. Para lograr una representación más adecuada, sería necesario incluir muchos más componentes, y dentro de estos componentes, muchos más elementos de software. |
| ![SDP_SAP_LocationDiagram](https://github.com/vanskarner/CleanMovie/assets/39975255/e123fff3-bbb8-4297-b17d-296049c208ff) |

### Métrica de la Distancia de la Secuencia Principal
Esta métrica representa cuán alejado está un componente de la Secuencia principal. Si la métrica D de un componente no es cercana a cero, es recomendable revisarlo y, de ser necesario, reestructurarlo.

| Fórmula | Descripción |
| --- | --- |
| $D= \left\|A+I-1\right\|$ | **D**: Distancia de la Secuencia Principal <br> **A**: Métrica SAP<br>**I**: Métrica SDP<br><br>**Donde**: <br>D : rango [0,1] <br> D = 0 : El componente está directamente en la secuencia principal <br> D = 1 : El componente está lo más lejos posible de la secuencia principal |

| Ejemplo: Calculando D en el Componente User  |
| --- |
| Métrica en Componente User:<br>El valor de **A** es 0.5<br>El valor de **I** es 0.25<br>Por lo tanto: $D= \left\|0.5+0.25-1\right\|$ = $\left\|0.75-1\right\|$ = 0.25 |
| ![DInComponents](https://github.com/vanskarner/CleanMovie/assets/39975255/9e413863-d50f-49dd-9fb4-e3c3300e8590) |

|Ejemplo: Seguimiento del Componente User |
|---|
| Podemos aplicar límites de control al analizar las versiones de un componente y sus métricas de Distancia de la Secuencia Principal. Por ejemplo, imaginemos que el componente User tiene varias versiones, como se muestra en la imagen; en este caso, podemos notar que se sobrepasa el límite de control en la versión 2.2, por lo que sería deseable analizar dicha versión |
| ![DVersionesUser](https://github.com/vanskarner/CleanMovie/assets/39975255/1163e505-490c-4edf-8162-28c40f2a9975) |

## Las métricas son referencias

Todas las métricas presentadas no son leyes absolutas, son simplemente referencias a tener en cuenta al analizar los componentes de una arquitectura. Asimismo, todos los ejemplos presentados son meramente ilustrativos, ya que deberían incluir muchos más elementos de software.