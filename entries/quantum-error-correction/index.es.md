La **corrección de errores cuánticos** (QEC, por sus siglas en inglés) reúne técnicas para proteger la información cuántica frente al ruido, la decoherencia y las operaciones imperfectas. Al codificar un **cúbit lógico** en varios [cúbits](entry:qubit) físicos, un ordenador cuántico puede detectar y corregir errores sin destruir la [superposición cuántica](entry:quantum-superposition) subyacente.

## Por qué falla la copia clásica

Los ordenadores clásicos pueden proteger bits mediante redundancia. Se copia `0` como `000` y `1` como `111`. Si un bit cambia, se toma el valor mayoritario. Tres obstáculos impiden aplicar directamente esta estrategia a estados cuánticos:

1. **Imposibilidad de clonar.** El teorema de no clonación demuestra que no se puede copiar un estado cuántico arbitrario desconocido $\alpha|0\rangle + \beta|1\rangle$ para obtener $(\alpha|0\rangle + \beta|1\rangle)^{\otimes 3}$.
2. **Colapso al medir.** Medir directamente un cúbit físico para saber si vale `0` o `1` hace colapsar su superposición y borra la información cuántica que almacenaba.
3. **Errores continuos.** Un bit clásico solo puede cambiar entre `0` y `1`. Un cúbit puede sufrir una inversión de bit ($X$), una inversión de fase ($Z$) o cualquier combinación continua de pequeñas rotaciones en la esfera de Bloch.

## Cómo funciona la corrección de errores cuánticos

La corrección cuántica entrelaza varios cúbits físicos para codificar el estado en un subespacio cuidadosamente elegido de su espacio de estados conjunto. Para detectar errores sin leer los datos codificados, el ordenador mide **síndromes de error**. Son resultados de comprobaciones colectivas de paridad sobre subconjuntos de cúbits físicos, a menudo con ayuda de cúbits auxiliares.

El síndrome aporta información sobre el *tipo* de error y su *ubicación* sin revelar las amplitudes lógicas $\alpha$ y $\beta$. Además, la medida del síndrome **discretiza** el ruido continuo. En el caso de una pequeña desviación arbitraria en un cúbit, la medida puede proyectar el estado sobre el caso sin error o sobre un error discreto de Pauli ($X$, $Z$ o $Y = iXZ$) que se puede revertir con una sola puerta correctora.

## El código de nueve cúbits de Shor

En 1995, Peter Shor demostró que era posible corregir errores cuánticos al construir el primer código de este tipo. Codificó un cúbit lógico en nueve cúbits físicos mediante dos niveles concatenados de protección de tres cúbits:

- **Protección contra inversiones de fase.** Codifica $|0\rangle_L$ y $|1\rangle_L$ mediante tres repeticiones de los estados $|+\rangle = \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$ y $|-\rangle = \frac{1}{\sqrt{2}}(|0\rangle - |1\rangle)$, respectivamente.
- **Protección contra inversiones de bit.** Sustituye cada cúbit de la primera capa por una codificación de repetición de tres cúbits. Los estados de la base pasan a ser $|000\rangle$ y $|111\rangle$, lo que da lugar a bloques entrelazados:

$$|0\rangle_L = \frac{(|000\rangle + |111\rangle)^{\otimes 3}}{2\sqrt{2}}, \qquad |1\rangle_L = \frac{(|000\rangle - |111\rangle)^{\otimes 3}}{2\sqrt{2}}$$

El código permite corregir exactamente cualquier inversión de bit, de fase o combinación de ambas que afecte a uno solo de los nueve cúbits físicos. El síndrome permite escoger la corrección adecuada incluso cuando errores equivalentes comparten síndrome.

## Códigos estabilizadores y tolerancia a fallos

En 1997, Daniel Gottesman introdujo el **formalismo de estabilizadores**, un marco algebraico común para el código de nueve cúbits de Shor y otros códigos, como el de siete cúbits de Steane y los códigos topológicos de superficie. Un código estabilizador define su subespacio lógico válido como el espacio propio común de valor propio $+1$ de un subgrupo abeliano $\mathcal{S}$ de operadores de Pauli sobre $n$ cúbits. Para extraer el síndrome se miden los generadores de $\mathcal{S}$.

La corrección por sí sola no basta si sus propios circuitos introducen errores más deprisa de lo que los eliminan. En la corrección **tolerante a fallos**, las puertas y los circuitos de extracción del síndrome se diseñan para impedir que un solo fallo físico se propague hasta convertirse en un error incorregible en varios cúbits.

## Límites y desafíos

La corrección exige **muchos cúbits adicionales**. Según la tasa de error físico y la familia de códigos, un solo cúbit lógico fiable puede requerir desde decenas hasta miles de cúbits físicos. Además, hay que interpretar las medidas de los síndromes y actuar en tiempo real antes de que se acumulen más errores. Por eso, acelerar la decodificación clásica y reducir la tasa de error de las puertas físicas son dos grandes desafíos para construir ordenadores cuánticos a gran escala.
