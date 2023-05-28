La duplicación de ciertos elementos de software no necesariamente implican una violación al principio DRY (Don't Repeat Yourself) mencionada en el libro **The Pragmatic Programmer (1999)** de Andrew Hunt and David Thomas. Existen 2 tipos de duplicación:

||Duplicación Verdadera | Duplicación Falsa |
|:---:|---|---|
| Descripción | Cada alteración en una instancia implica la misma alteración en cada duplicado de esa instancia. Esta duplicación se debe eliminar. | Secciones de código aparentemente duplicadas evolucionan de forma divergente, experimentando cambios motivados por razones y velocidades distintas. Esta duplicación es perfectamente válida y no se debe eliminar. |
| Ejemplo | El cálculo del precio de un producto se realiza en diferentes partes del código. Esta duplicación hace que cualquier cambio en el cálculo deba realizarse en varios lugares. | Una estructura de datos en la capa de persistencia y otra en la capa de presentación son similares, pero cambiaran de manera independiente en el futuro. |

Evite caer en la tentación de eliminar automáticamente la duplicación en el código y asegúrese de que sea una duplicación verdadera. De lo contrario, resultará difícil separarlos más adelante.