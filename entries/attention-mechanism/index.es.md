Al leer *«El trofeo no cabía en el maletín porque era demasiado grande»*, sabes que lo que era demasiado grande era el trofeo. Para deducirlo, vuelves a las palabras anteriores y valoras cuáles importan. Un mecanismo de atención permite que una red neuronal haga algo parecido.

## El problema que resolvió

Los primeros sistemas de traducción neuronal usaban una [red neuronal recurrente](entry:recurrent-neural-network) para leer una oración entera y comprimirla en un único vector de tamaño fijo. Después generaban la traducción solo a partir de ese vector. Las oraciones largas no cabían. Al llegar al final se habían perdido detalles del principio.

En 2014, Dzmitry Bahdanau, Kyunghyun Cho y Yoshua Bengio permitieron al decodificador volver a consultar *cada* palabra del original en cada paso y aprender cuánto peso darle. La traducción de oraciones largas mejoró mucho. Además, los pesos aprendidos indicaban con bastante precisión qué palabras del original correspondían a cada palabra traducida.

## Cómo funciona

Cada palabra se representa mediante un [vector de representación o *embedding*](entry:embedding), una lista de números. A partir de él, la red calcula tres vectores:

- Una **consulta** indica qué busca la palabra.
- Una **clave** indica qué ofrece a las demás.
- Un **valor** contiene la información que transmite si se selecciona.

Para actualizar la representación de una palabra, el mecanismo compara su consulta con cada clave mediante un producto escalar. Con la función softmax convierte las puntuaciones en pesos que suman uno y calcula la media ponderada de los valores.

```
Attention(Q, K, V) = softmax(Q Kᵀ / √d) V
```

Dividir por `√d`, la raíz cuadrada de la dimensión del vector, evita que las puntuaciones crezcan tanto que softmax elija una sola palabra e ignore las demás.

## La atención es todo lo que necesitas

En 2017, un equipo de Google mostró que un modelo basado en la atención y sin recurrencia traducía mejor y se entrenaba mucho más rápido porque podía procesar todas las palabras en paralelo. Lo llamó [transformer](entry:transformer). Si una secuencia presta atención a sus propios elementos, se habla de [autoatención](entry:self-attention). Si se ejecutan varios cálculos de atención en paralelo y cada uno puede centrarse en relaciones distintas, se habla de atención multicabeza.

Hoy casi todos los [grandes modelos de lenguaje](entry:large-language-model) se componen de capas de transformer apiladas.

## Límites

La atención convencional compara cada palabra con todas las demás. Su coste crece con el cuadrado de la longitud de la secuencia. Buena parte de la investigación busca abaratar el uso de contextos largos. También resulta tentador interpretar los pesos como una explicación de lo que «piensa» el modelo, pero no hay consenso sobre hasta qué punto son fiables para ese fin.
