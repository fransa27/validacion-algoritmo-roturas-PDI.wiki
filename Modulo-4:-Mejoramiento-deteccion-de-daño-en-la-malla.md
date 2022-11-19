En el módulo de "Detección de daño en la malla" para el hito 1, se tomó la decisión de orientar el proyecto a un problema de redes neuronales, ya que en la investigación realizada a través de papers se daba a entender que era posible su implementación. Sin embargo, el caso al que se enfrenta la detección de daños implica una base de datos muy grande para todas las posibilidades y hace no factible la integración al proyecto. La finalidad de éste modulo es buscar mejoras en el código ya implementado para la detección de daño en la malla.

* Prueba de mejora de detección de roturas: Se cambió la condición de comparar el tamaño del candidato con su vecino de mayor área por el promedio del área de todos los vecinos. Además, se ajustaron parámetros para conseguir una mejor elección entre los candidatos a roturas.

Antes de la mejora:

![Detection](https://user-images.githubusercontent.com/115955135/202821593-271f22b9-22bc-485b-beb8-8d3081a57455.png)

Después de la mejora.

![Detection2](https://user-images.githubusercontent.com/115955135/202821598-518f996e-691f-4d47-b1e6-0015b4569d6a.png)


Repositorio codigo: https://github.com/fransa27/validacion-algoritmo-roturas-PDI/tree/Modulo_4
