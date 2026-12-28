El perceptrón es el tipo más sencillo de [neurona artificial](entry:artificial-neuron) capaz de aprender. Recibe una lista de números, multiplica cada uno por un peso y suma los productos. Responde sí o no según si el resultado supera un umbral.

Frank Rosenblatt lo presentó en 1958 y lo construyó físicamente. El perceptrón Mark I ocupaba una habitación. Una matriz de 20 × 20 sensores de luz se conectaba a potenciómetros motorizados que almacenaban los pesos. La prensa de la época auguraba que pronto habría máquinas capaces de caminar, hablar y tener conciencia.

## Cómo funciona

Para una entrada `x` con características `x₁ … xₙ`, el perceptrón calcula:

```
salida = 1 si w₁x₁ + … + wₙxₙ + b > 0 y 0 en caso contrario
```

En términos geométricos, los pesos `w` y el sesgo `b` definen una recta en dos dimensiones o un hiperplano en dimensiones superiores. Esa frontera divide el espacio en dos. A un lado, la respuesta es «sí». Al otro, «no».

## La regla de aprendizaje

Durante el entrenamiento se examinan los ejemplos uno a uno:

1. Si el perceptrón acierta, no se cambia nada.
2. Si responde «no» cuando debería decir «sí», se suma el ejemplo a los pesos: `w = w + x`, `b = b + 1`.
3. Si responde «sí» cuando debería decir «no», se resta: `w = w − x`, `b = b − 1`.

Cada corrección ajusta la inclinación y la posición de la recta en función del punto mal clasificado. El **teorema de convergencia del perceptrón** garantiza que, si existe una recta que separe perfectamente las dos clases, la regla encontrará una tras un número finito de errores.

## La dificultad

Si ninguna recta separa las clases, la regla nunca se estabiliza. El ejemplo clásico es el [problema XOR](entry:xor-problem). Los puntos (0,0) y (1,1) pertenecen a una clase y (0,1) y (1,0) a la otra. Prueba a colocar esos cuatro puntos en la demostración.

En su libro *Perceptrons* (1969), Marvin Minsky y Seymour Papert analizaron a fondo limitaciones como esta. A menudo se atribuye a sus críticas el prolongado descenso de la financiación de la investigación en redes neuronales.

La solución ya se conocía en teoría. Consistía en organizar los perceptrones en capas. Un [perceptrón multicapa](entry:multilayer-perceptron) puede delimitar regiones curvas y desconectadas. Para entrenarlo hacía falta una función de activación más suave y una manera de repartir la responsabilidad del error entre las capas ocultas. La [retropropagación](entry:backpropagation), popularizada en 1986, permitió hacerlo.
