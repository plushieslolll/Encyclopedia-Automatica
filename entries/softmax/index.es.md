Cuando una red neuronal debe elegir entre varias opciones, como identificar una cifra en una imagen o predecir la siguiente palabra de una oración, suele generar al final una puntuación bruta por opción. Estas puntuaciones, llamadas **logits**, pueden ser negativas, enormes o diminutas. Softmax las convierte en probabilidades. Cada valor queda entre 0 y 1, todos suman 1 y las puntuaciones mayores reciben una proporción más grande.

## Cómo funciona

Para las puntuaciones $z_1, \dots, z_n$, softmax asigna a la opción $i$ la probabilidad

$$
\operatorname{softmax}(z)_i = \frac{e^{z_i}}{e^{z_1} + e^{z_2} + \dots + e^{z_n}}
$$

La exponencial convierte todas las puntuaciones en valores positivos y la división por el total hace que sumen uno. Como la exponencial crece tan deprisa, una opción que aventaje en unos puntos a las demás puede concentrar casi toda la probabilidad. De ahí el nombre. Es una versión suave (*soft*) de la selección del máximo.

De aquí se desprenden dos propiedades útiles:

- **Solo importan las diferencias.** Sumar la misma constante a todas las puntuaciones no altera las probabilidades. Las implementaciones aprovechan esta propiedad para restar la puntuación máxima antes de calcular las exponenciales y evitar desbordamientos.
- **Es diferenciable.** Pequeños cambios en las puntuaciones producen pequeños cambios en las probabilidades. Esto permite entrenar redes mediante [descenso de gradiente](entry:gradient-descent). Softmax casi siempre se combina con la pérdida de [entropía cruzada](entry:cross-entropy).

## Temperatura

Dividir las puntuaciones por un número positivo `T` antes de aplicar softmax modifica el grado de concentración de las probabilidades.

- **T menor que 1** acentúa las diferencias y la mejor opción puede llevarse casi todo.
- **T mayor que 1** aplana la distribución y da más oportunidades a las opciones poco probables.
- **T cercana a 0** equivale en el límite a elegir siempre la puntuación más alta si el máximo es único.

Los modelos de lenguaje aprovechan este efecto al generar texto. Con una [temperatura](entry:temperature-sampling) baja, el resultado es predecible y repetitivo. Con una alta, es más variado y más propenso a errores. Pruébalo en la demostración de arriba.

## Dónde se usa

- En la capa de salida de la mayoría de los clasificadores, donde extiende la [regresión logística](entry:logistic-regression) de dos clases a muchas.
- En los [grandes modelos de lenguaje](entry:large-language-model), para convertir las puntuaciones finales del vocabulario en probabilidades del siguiente elemento.
- En el [mecanismo de atención](entry:attention-mechanism), para convertir las similitudes entre consultas y claves en pesos que combinan información de distintas palabras.

## Límites

Softmax siempre produce una distribución de probabilidades, incluso para entradas muy distintas de las del entrenamiento. Las cifras pueden transmitir una seguridad engañosa y no miden de forma fiable cuánto sabe el modelo. Muchas redes muestran **exceso de confianza**. La mayor probabilidad supera la frecuencia real de aciertos. Existen técnicas de calibración para corregirlo.
