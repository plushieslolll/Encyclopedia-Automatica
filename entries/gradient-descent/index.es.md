Imagina que estás en una ladera cubierta de niebla y quieres llegar al fondo del valle. No ves el valle, pero notas bajo los pies hacia dónde se inclina el terreno. Das un paso cuesta abajo, vuelves a tantear la pendiente y repites. Así funciona el descenso de gradiente.

En aprendizaje automático, la ladera es la [función de pérdida](entry:loss-function). Mide cuánto se equivocan las predicciones del modelo para cada combinación posible de parámetros. Entrenar el modelo consiste en encontrar parámetros con los que la pérdida sea baja.

## Cómo funciona

El **gradiente** de la pérdida es un vector que apunta en la dirección en que la pérdida aumenta más deprisa. El descenso de gradiente avanza en sentido contrario.

$$
\text{parameters} \leftarrow \text{parameters} - \text{learning rate} \times \nabla\,\text{loss}(\text{parameters})
$$

Aquí $\nabla$ («nabla») indica el gradiente. A los parámetros actuales se les resta el gradiente de la pérdida multiplicado por la [tasa de aprendizaje](entry:learning-rate), que controla el tamaño de cada paso.

- Si es **demasiado pequeña**, el entrenamiento avanza a paso de tortuga. Hacen falta miles de pasos diminutos para recorrer una pendiente suave.
- Si es **demasiado grande**, cada paso sobrepasa el fondo del valle. Los parámetros rebotan entre las dos laderas o incluso se alejan sin límite.

Prueba ambos extremos en la demostración de arriba.

En una red neuronal, la [retropropagación](entry:backpropagation) calcula el gradiente aplicando la regla de la cadena capa por capa. Así, calcular el gradiente de millones de parámetros cuesta aproximadamente lo mismo que hacer una pasada adicional por la red.

## Variantes

- El **descenso de gradiente por lotes** calcula el gradiente con todos los datos antes de cada paso. Es preciso, pero lento con conjuntos grandes.
- El **[descenso de gradiente estocástico](entry:stochastic-gradient-descent)** estima el gradiente con una pequeña muestra aleatoria. Cada paso tiene más ruido, pero cuesta mucho menos. El ruido puede incluso ayudar a salir de zonas poco favorables.
- El **momento** mantiene una media móvil de los gradientes recientes, como una bola pesada que sigue rodando. Acelera el avance por valles largos de poca pendiente y amortigua el zigzag en los estrechos de paredes empinadas.
- Los **métodos adaptativos** como [Adam](entry:adam-optimizer) asignan a cada parámetro una tasa de aprendizaje efectiva según la magnitud y la regularidad de sus gradientes anteriores.

## Límites

El descenso de gradiente solo dispone de información local. En una superficie irregular puede acabar en un **mínimo local** o estancarse en una **meseta** o un **punto de silla**. En la práctica, las superficies de pérdida de las grandes redes neuronales resultan sorprendentemente benévolas. Muchos puntos bajos dan resultados similares y los puntos de silla causan más problemas que los mínimos locales.

El método también necesita una pérdida diferenciable. Los problemas con decisiones discretas, como elegir la mejor ruta en un grafo, requieren otras herramientas.
