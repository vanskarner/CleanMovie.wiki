![MCV-MVP-MVVM](https://user-images.githubusercontent.com/39975255/234143628-43543e3f-8f13-489d-a718-90d107ebeb12.png)

Estos conceptos se crearon para separar la lógica de presentación de una aplicación de la lógica y los datos comerciales subyacentes. Podemos referirnos a ellos como patrones de diseño que ofrecen una solución específica a un problema en un contexto, generalmente actividades de presentación o mecanismos de entrega.

De hecho, no es hasta que llegamos al módulo de la aplicación en ambas ramas del proyecto que acabamos de hablar de estos patrones, y es precisamente para resolver el tema de la presentación o entrega de datos que se procesan en capas superiores; podríamos decir que representan sólo una parte del sistema.

## Rastreando las causas
La mayor parte de veces me he topado con grupos de desarrollo que hablan de MVC, MVP y MVVM como si fueran arquitecturas, tanto en el desarrollo móvil como web, cuando en realidad una arquitectura desconoce como entregará o presentara los datos porque están ligados al detalles.


### Descripción de MVC como arquitectura en The Clean Architecture
Humildemente creo que una de las razones que llevó a muchas personas a llamar _"Arquitectura"_ a estos patrones fue la siguiente línea en el tema de los **Adaptadores de Interfaz**

<blockquote><p>It is this layer, for example, that will wholly contain the MVC architecture of a GUI.</p><footer>- Robert C. Martin (Uncle Bob), <cite><a href="https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html">The Clean Architecture</a></cite></footer></blockquote>

Si nos enfocamos únicamente en el fragmento 'the MVC architecture', se podría concluir de manera anticipada que el autor se refiere a MVC como una arquitectura al final de cuentas. Sin embargo, es fundamental considerar la idea completa, es decir, 'the MVC architecture of a GUI', para comprender que se refiere a un enfoque estructurado para organizar y entregar información en relación a la interfaz gráfica de usuario. Dentro del ámbito de la arquitectura de un sistema, esto representa simplemente solo el detalle especifico de una parte del sistema que funciona como un mecanismo de entrega.

Personalmente, pienso que hubiera sido mejor haber elegido otra forma de describir esa parte para evitar generar ambigüedad.

As Uncle Bob says:

![image](https://user-images.githubusercontent.com/39975255/234385258-494ecbd4-f243-4c68-9a3d-30f9687ac705.png)

Source: https://twitter.com/unclebobmartin/status/1586814729653260288