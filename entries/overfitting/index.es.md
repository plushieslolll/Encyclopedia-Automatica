Hay sobreajuste cuando un modelo memoriza los datos de entrenamiento en vez de aprender el patrón que los explica. Obtiene resultados excelentes con los ejemplos que ya ha visto y malos con los nuevos, justo lo contrario de lo que se busca.

## Un ejemplo

Imagina que la relación real sigue una curva suave y dispones de diez mediciones con algo de ruido aleatorio. Una recta no puede seguir la curva. Hay **subajuste**. Una curva suave de la forma adecuada recoge la tendencia e ignora el ruido. Una curva más sinuosa, con suficiente libertad, puede pasar *exactamente* por los diez puntos y dar un error nulo en todos ellos. Pero entre los puntos y más allá de ellos oscila de forma exagerada porque ha tratado el ruido como si fuera señal.

Prueba a aumentar el grado en la demostración de arriba. El error de entrenamiento nunca aumenta, mientras que el error en puntos de prueba nuevos baja, alcanza un mínimo y vuelve a subir.

## Por qué ocurre

La capacidad del modelo supera lo que los datos permiten determinar. Puede haber demasiados parámetros, pocos ejemplos o un entrenamiento demasiado largo. En términos del [equilibrio entre sesgo y varianza](entry:bias-variance-tradeoff), un modelo muy flexible tiene poco sesgo y mucha varianza. Basta con entrenarlo de nuevo con una muestra algo distinta para obtener un ajuste muy diferente.

## Cómo detectarlo

Nunca evalúes un modelo solo con los datos que usaste para entrenarlo. Reserva un **conjunto de validación** (o usa [validación cruzada](entry:cross-validation)) y compara el rendimiento en entrenamiento y validación. Si la diferencia crece, es señal de sobreajuste.

## Cómo prevenirlo

- **Más datos**. Acotan lo que puede aprender el modelo mejor que cualquier truco.
- **Modelos más sencillos**, con menos parámetros o de menor grado.
- **[Regularización](entry:regularization)** para penalizar los pesos grandes y conservar solo los patrones bien respaldados.
- **Parada temprana** para interrumpir el entrenamiento cuando empieza a subir el error de validación.
- **[Dropout](entry:dropout)** y aumento de datos en redes neuronales.

## Un hallazgo reciente

Las redes neuronales muy grandes tienen muchos más parámetros que ejemplos de entrenamiento. Pueden memorizar etiquetas aleatorias y aun así suelen generalizar bien con datos reales. Se ha observado un **doble descenso**. Al aumentar el tamaño del modelo más allá del punto en que ajusta exactamente los datos de entrenamiento, el error de prueba puede bajar por segunda vez. Se sigue investigando por qué ocurre.
