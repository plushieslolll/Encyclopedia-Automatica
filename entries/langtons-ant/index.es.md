Imagina una hormiga en una cuadrícula infinita de casillas blancas. A cada paso sigue estas reglas:

- En una casilla **blanca**, gira 90° a la derecha, pinta la casilla de negro y avanza una casilla.
- En una casilla **negra**, gira 90° a la izquierda, pinta la casilla de blanco y avanza una casilla.

Eso es todo. Christopher Langton describió esta «hormiga» en 1986 mientras estudiaba la vida artificial. Hoy es un ejemplo clásico de cómo unas reglas locales sencillas pueden dar lugar a comportamientos que nadie sabe predecir sin ejecutar la simulación.

## Tres fases

1. **Simplicidad.** Durante los primeros cientos de pasos, la hormiga dibuja pequeñas figuras, a menudo simétricas.
2. **Caos.** Durante unos diez mil pasos, el dibujo crece hasta formar una mancha irregular sin estructura aparente.
3. **Orden.** Hacia el paso 10 000, la hormiga empieza de pronto a repetir un ciclo de 104 pasos. En cada ciclo se desplaza dos casillas en diagonal. Así construye una **autopista** recta cuyo dibujo se repite sin fin y se aleja hacia el infinito.

Observa las tres fases en la demostración de arriba. La autopista aparece justo cuando se espera.

## Qué sabemos y qué queda por demostrar

- Si todas las casillas empiezan en blanco, la autopista aparece siempre al cabo de unos 10 000 pasos. Como la hormiga es determinista, se trata de un dato sobre un único cálculo.
- Si se parte de *cualquier* disposición finita de casillas negras, todas las simulaciones realizadas hasta ahora también acaban en una autopista. Nadie ha demostrado que ocurra siempre. El problema sigue abierto.
- El teorema de Cohen y Kong sí demuestra que la trayectoria nunca está acotada. La hormiga no puede quedar atrapada para siempre en una región finita.
- Con una configuración inicial adecuada, la hormiga de Langton puede simular circuitos lógicos y realizar cálculos universales. De ahí su relación con problemas indecidibles como el del [castor afanoso](entry:busy-beaver). Puede que ningún algoritmo permita responder a ciertas preguntas sobre su comportamiento a largo plazo.

## Más colores

Para generalizar la regla, se asigna un sentido de giro a cada color y se recorren los colores en orden cíclico. La hormiga clásica sigue la regla «RL» (derecha e izquierda, por sus iniciales en inglés). Con reglas como «LLRR» surgen figuras simétricas que crecen sin fin. Otras llenan cuadrados o triángulos y algunas parecen no estabilizarse jamás. Estas hormigas multicolores son máquinas de Turing bidimensionales, parientes cercanas de los [autómatas celulares](entry:cellular-automaton) como el [Juego de la vida de Conway](entry:conways-game-of-life).
