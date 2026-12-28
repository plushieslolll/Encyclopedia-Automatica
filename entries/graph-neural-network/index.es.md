Una molécula es más que una lista de átomos. Sus propiedades dependen en parte de qué átomos comparten un enlace químico. Las redes neuronales de grafos (GNN, por sus siglas en inglés) son una familia de [redes neuronales](entry:neural-network) diseñadas para aprender de relaciones como estas. Combinan información sobre los objetos individuales y sus conexiones, de modo que la predicción puede depender tanto de cada objeto como de su entorno.

## La información viaja por las conexiones

Un [grafo](entry:graph-theory) consta de nodos (objetos) y aristas (conexiones). En un grafo molecular, los nodos representan átomos y las aristas, enlaces. Cada nodo puede tener características numéricas, como una codificación del elemento químico. Las aristas también pueden tener características, como el tipo de enlace.

Muchas GNN emplean un proceso llamado paso de mensajes. En cada capa, cada nodo recibe mensajes basados en las características actuales de sus vecinos. Los combina en un solo vector de números y actualiza su propio vector. Todos los nodos usan los valores de la capa anterior, lo que evita que se actualicen unos a otros en un orden arbitrario. Después de dos capas, la información de nodos situados a dos aristas de distancia puede influir en la representación de un nodo.

## Un modelo matemático sencillo

Un ejemplo de capa de paso de mensajes es

$$
h_v^{(k+1)}=\sigma\left(W_s h_v^{(k)}+W_n\sum_{u\in N(v)} h_u^{(k)}\right).
$$

Aquí $h_v^{(k)}$ es el vector de características del nodo $v$ tras la capa $k$ y $N(v)$ es el conjunto de sus vecinos. El índice $u$ recorre esos vecinos. Las matrices $W_s$ y $W_n$ contienen los pesos aprendidos para el propio nodo y sus vecinos, respectivamente. La función de activación $\sigma$ introduce la no linealidad. La suma combina los datos de los vecinos sin depender de su orden. Para un nodo sin vecinos, la suma vale cero.

Otros modelos utilizan medias, sumas ponderadas o funciones de mensaje más complejas. La ecuación ilustra una arquitectura posible. Cada GNN puede seguir otras reglas. Durante el entrenamiento se ajustan los pesos para reducir los errores de predicción, normalmente mediante [descenso de gradiente](entry:gradient-descent) y sus variantes.

## Ejemplo resuelto

Considera tres nodos en cadena, A–B–C. Asigna a cada uno una característica escalar inicial de 1, 2 y 4, respectivamente. Fija ambos pesos de la ecuación en 1 y usa como activación la función identidad, que deja intacta la entrada. En la primera capa se obtiene lo siguiente:

- A suma a su propio 1 el 2 de B y obtiene 3.
- B suma a su propio 2 el 1 de A y el 4 de C y obtiene 7.
- C suma a su propio 4 el 2 de B y obtiene 6.

En la segunda capa, el valor de A pasa a ser $3+7=10$. Cambiar la característica inicial de C ya afectaría a A en este paso, aunque ninguna arista los una directamente. Así, las capas sucesivas amplían la porción del grafo que puede aprovechar cada nodo. Los modelos reales suelen aprender vectores y pesos en lugar de usar estos números fijos.

## ¿Qué puede predecir una GNN?

Un modelo que trabaje con nodos puede clasificar un artículo en una red de citas. Uno que trabaje con enlaces puede estimar si dos objetos deberían estar conectados. Para predecir una propiedad de todo el grafo, por ejemplo una propiedad molecular, el modelo combina las representaciones de los nodos en una sola representación global.

En 2017, Gilmer y sus colaboradores reunieron varias arquitecturas de aprendizaje sobre grafos en un marco común de paso de mensajes neuronales y lo aplicaron a la química cuántica. El grafo describe las relaciones que se proporcionan al modelo. Las propiedades que se predicen se aprenden a partir de ejemplos y no se deducen automáticamente de las leyes de la química.

## Límites y malentendidos

Añadir capas no garantiza mejores predicciones. Al mezclar repetidamente las características de los nodos, pueden volverse tan parecidas que resulte difícil distinguirlos. Este problema se conoce como suavizado excesivo. También puede ser difícil transmitir información entre partes distantes del grafo a través de unas pocas conexiones.

El paso de mensajes no siempre permite distinguir dos grafos. Supongamos que las características iniciales son idénticas y usamos la actualización por suma del ejemplo anterior. Dos grafos regulares con el mismo número de nodos y el mismo grado producirán vectores de nodo idénticos en cada capa aunque sus conexiones sean distintas. El grado es el número de vecinos de un nodo. Una suma sobre todo el grafo tampoco distinguirá esos grafos. Xu y sus colaboradores estudiaron formalmente esta limitación de la capacidad expresiva en relación con la prueba de [isomorfismo de grafos](entry:graph-isomorphism) de Weisfeiler y Lehman.

Las GNN son útiles cuando las relaciones contienen información que ayuda a predecir. Una conexión por sí sola no establece causalidad y nada garantiza que una predicción aprendida siga siendo válida en grafos desconocidos.
