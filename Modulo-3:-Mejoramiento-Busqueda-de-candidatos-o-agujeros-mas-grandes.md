Se estudia el código evaluation.py donde se definen distintas funciones, principalmente una que obtiene la distancia euclidiana entre dos puntos la cual es llamada para calcular la distancia entre los cuadrados de la red.
La función mas importante es la de IoU, la cual calcula la intersección de la unión de la zona a estudiar por medio de rectángulos, además en ella se realizan operaciones xor y and en las mascaras y se cargan al resultado.
En la función mainEvaluate se tiene que se crearan directorios para guardar los resultados de la función IoU, además en ella se realizan capturas de frame del video los cuales son procesados por medio de las mascaras, luego se evalúa el resultado y se procede a detectar la distancia de los cuadrados de la malla. Finalmente se escribe en un archivo los resultados y se muestra por pantalla el tiempo de duración de análisis del programa.

Para un mayor análisis se correrá el código y se tendrá en estudio alguna alternativa para calcular si existe agujero o no dentro de la malla.


***
 Para complementar lo anterior se ejecuta el código para la detección de la rotura en imágenes, debido a que el código de evluation.py obtiene la evaluación y medición de los agujeros, la búsqueda del candidato se realiza en cada detección, para ello se calcula la media y la desviación estándar para evaluar. Para probar una alternativa se realiza con la moda y la desviación estándar obteniendo lo siguiente:
Imagen con identificación según la moda: 
![deteccionModaImg](https://user-images.githubusercontent.com/102995723/207126515-01366e61-141e-456f-b289-2b0ef6eb3ad9.png)

Imagen con identificación según el promedio:
![deteccionNormal](https://user-images.githubusercontent.com/102995723/207126530-5ed3f086-1fd0-4b46-afe7-a5084b1d5ed8.png)

Como se puede apreciar con la moda se toman mas puntos, en temas de eficiencia puede ser más ineficiente ya que comienza a buscar y recorrer todas las áreas, utilizando el código en el video se puede apreciar que continuamente va tomando puntos y logra identificar los agujeros en su mayoría.
