Elige un entero positivo. Si es par, divídelo por dos. Si es impar, multiplícalo por tres y suma uno. Repite la operación con el resultado y sigue así. Según la **conjetura de Collatz**, elijas el número que elijas acabarás llegando a 1. A partir de ahí se repite indefinidamente el ciclo 1 → 4 → 2 → 1.

Lothar Collatz planteó la conjetura en 1937. También se conoce como el problema 3x + 1 y quizá sea el problema matemático abierto más fácil de enunciar. Se cuenta que Paul Erdős dijo que tal vez las matemáticas aún no estuvieran preparadas para problemas así.

## Números de granizo

Las trayectorias son muy irregulares. Suben y bajan como granizos en una nube antes de caer. Desde 6 hacen falta 8 pasos: 6, 3, 10, 5, 16, 8, 4, 2, 1. Desde 27, apenas una unidad menos que 28, hacen falta **111 pasos** y se llega hasta 9232 antes de bajar. Números consecutivos pueden comportarse de maneras muy distintas. En eso reside parte de la dificultad. Prueba con varios en la demostración de arriba.

## Por qué parece plausible

Una intuición aproximada es que la mitad de los números son pares y se dividen por dos. Los impares se multiplican aproximadamente por 3 y el resultado, al ser par, se divide por dos al menos una vez. Si contamos las divisiones sucesivas, el factor de cambio típico de un impar al siguiente ronda los 3/4. Cabría esperar una tendencia descendente. Pero una tendencia media no basta para demostrar que *todos* los números bajan. Un solo número que creciera indefinidamente o un solo ciclo que evitara el 1 refutaría la conjetura.

## Qué se sabe

- Se han comprobado por ordenador todos los números iniciales hasta aproximadamente 2,95 × 10²⁰. Todos llegan a 1.
- Cualquier ciclo distinto de 1 → 4 → 2 → 1 tendría que durar muchos miles de millones de pasos.
- En 2019, Terence Tao demostró que *casi todos* los números iniciales, en un sentido preciso basado en la densidad, acaban alcanzando valores casi acotados. Es uno de los resultados más sólidos hasta la fecha, pero aún no demuestra la conjetura completa.
- En 1972, John Conway demostró que una generalización natural del problema es indecidible. Ningún algoritmo resuelve todos sus casos. Eso no implica que la conjetura original sea indecidible, pero da una pista sobre su resistencia a los métodos habituales y la relaciona con el [problema de la parada](entry:halting-problem) y el [castor afanoso](entry:busy-beaver).

## Una advertencia

Este problema es famoso por consumir mucho tiempo de personas con talento a cambio de muy poco. Circulan muchas «demostraciones» por internet. Ninguna ha sido aceptada.
