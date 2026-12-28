Imagina el ordenador más sencillo posible. Una [máquina de Turing](entry:turing-machine) tiene una cinta infinita de celdas en blanco (0) o marcadas (1), un cabezal que lee una celda cada vez y unos pocos estados internos. Cada regla da instrucciones como «en el estado A, si lees 0, escribe 1, avanza a la derecha y pasa al estado B». Una transición especial indica que la máquina debe *detenerse*.

Entre todas las máquinas de *n* estados que empiezan con la cinta en blanco y acaban deteniéndose, ¿cuál funciona durante más tiempo? Ese número máximo de pasos es el número del **castor afanoso**, BB(n). Tibor Radó lo definió en 1962.

## Los valores conocidos

| Estados | Ejecución más larga antes de detenerse |
|---|---|
| 1 | 1 paso |
| 2 | 6 pasos |
| 3 | 21 pasos |
| 4 | 107 pasos |
| 5 | 47 176 870 pasos |
| 6 | Desconocida e inimaginablemente larga |

Allen Brady determinó el valor para 4 estados en 1983. Resolver el caso de 5 estados llevó otras cuatro décadas. En 2024, el proyecto colaborativo en línea **bbchallenge** terminó de clasificar todas las máquinas de 5 estados y verificó la demostración con el asistente de pruebas Coq. La campeona, descubierta por Heiner Marxen y Jürgen Buntrock en 1989, ejecuta 47 176 870 pasos y deja 4098 unos en la cinta. Puedes ejecutarla en la demostración de arriba.

Se conocen máquinas de 6 estados que se detienen tras un número de pasos tan grande que no se puede escribir en notación ordinaria. Se necesitan torres de exponentes que superan con creces el número de átomos del universo.

## Por qué no se puede calcular en general

Para hallar BB(n) hay que examinar todas las máquinas de n estados y decidir si llegan a detenerse. Es fácil identificar las que se detienen pronto. Lo difícil es demostrar que las demás *nunca* se detienen. En general, ese es el [problema de la parada](entry:halting-problem), para el que Alan Turing demostró que no existe una solución algorítmica.

Si conocieras BB(n), podrías resolver el problema de la parada para cualquier máquina de n estados que partiera de una cinta en blanco. Bastaría con ejecutarla durante BB(n) pasos. Si para entonces no se hubiera detenido, jamás lo haría. Por tanto, BB no es computable. Además, crece más deprisa que **cualquier** función computable, incluidas las exponenciales, las torres de exponenciales y cualquier función que pudieras programar.

## Máquinas pequeñas, grandes preguntas

Algunas máquinas de 6 estados aún sin clasificar se comportan de forma parecida a la [conjetura de Collatz](entry:collatz-conjecture). Determinar si se detienen exigiría resolver un problema abierto de teoría de números. También se han construido máquinas de unas decenas a unos cientos de estados que se detienen precisamente cuando falla cierta afirmación matemática. Hay una para la conjetura de Goldbach y otra que solo se detiene si la teoría de conjuntos habitual es inconsistente. Así, con relativamente pocos estados, determinar BB(n) puede llegar a ser imposible de demostrar dentro de las matemáticas habituales.
