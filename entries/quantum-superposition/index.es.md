La **superposición cuántica** es un principio fundamental de la mecánica cuántica. Si un sistema físico puede estar en varios estados distintos, también puede encontrarse en una combinación lineal de esos estados. En la incertidumbre clásica, el objeto tiene un estado definido y simplemente desconocemos cuál es. En una superposición, las componentes pueden interferir entre sí.

## Una imagen intuitiva

Piensa en las ondas de un estanque y compáralas con una moneda oculta bajo una taza. La moneda ha caído de cara o de cruz. Que no sepamos el resultado no permite que cara y cruz se anulen. En cambio, cuando dos ondas de agua llegan al mismo punto, sus alturas se suman. Dos crestas producen una ola más alta y una cresta y un valle de igual amplitud dejan la superficie plana.

En el [experimento de la doble rendija](entry:double-slit-experiment), los electrones llegan uno a uno al detector como partículas localizadas. Sin embargo, el conjunto de impactos dibuja franjas claras y oscuras de interferencia. Al abrir ambas rendijas, los dos caminos posibles interfieren. Por eso algunos puntos de la pantalla reciben *menos* electrones que con una sola rendija abierta.

## Definición matemática

En mecánica cuántica, un estado puro de un sistema aislado se representa mediante un vector unitario $|\psi\rangle$ de un espacio de Hilbert complejo. Dada una base ortonormal de resultados observables $\{|0\rangle, |1\rangle, \dots, |n-1\rangle\}$, un estado puro general se escribe como una superposición:

$$|\psi\rangle = \sum_{k=0}^{n-1} c_k |k\rangle, \qquad \sum_{k=0}^{n-1} |c_k|^2 = 1$$

Cada coeficiente $c_k \in \mathbb{C}$ es una **amplitud de probabilidad** con módulo y fase. Según la **regla de Born**, al medir el sistema en esa base se obtiene el resultado $|k\rangle$ con probabilidad $P(k) = |c_k|^2$.

En un sistema de dos estados, un [cúbit](entry:qubit), todo estado puro es una superposición de $|0\rangle$ y $|1\rangle$:

$$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle, \qquad |\alpha|^2 + |\beta|^2 = 1$$

Como $\alpha$ y $\beta$ son números complejos, importa su **fase relativa**. Los estados $|+\rangle = \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$ y $|-\rangle = \frac{1}{\sqrt{2}}(|0\rangle - |1\rangle)$ dan las mismas probabilidades, un 50 % para cada resultado, al medirlos en la base $\{|0\rangle, |1\rangle\}$. Sin embargo, sus comportamientos pueden ser opuestos al interferir o al aplicar una rotación.

## Aplicaciones

- **Computación cuántica.** Los algoritmos manipulan superposiciones de estados de [cúbits](entry:qubit) para que las contribuciones de caminos de cálculo equivocados interfieran de forma destructiva y las de la respuesta correcta se refuercen. Proteger estas delicadas superposiciones del ruido requiere [corrección de errores cuánticos](entry:quantum-error-correction).
- **Interferometría y metrología.** Los relojes atómicos y los interferómetros de ondas de materia preparan átomos o fotones en una superposición de dos niveles internos de energía o de dos trayectorias espaciales. La diferencia de fase resultante permite medir el tiempo, la gravedad o la rotación con enorme precisión.

## Decoherencia y confusiones frecuentes

- **«Ambos a la vez» y mezcla clásica.** La superposición $\frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$ no equivale a lanzar una moneda equilibrada sin mirar el resultado. La moneda se describe mediante una mezcla estadística clásica sin coherencia de fase. La superposición tiene una fase relativa definida que produce interferencia observable.
- **Por qué no vemos superposiciones macroscópicas.** Los objetos grandes interactúan sin cesar con fotones, moléculas de aire y vibraciones térmicas del entorno. El sistema se entrelaza con su entorno y la interferencia entre estados macroscópicamente distintos se atenúa con rapidez. Este proceso, llamado **decoherencia**, hace que el sistema se comporte como una mezcla clásica.
