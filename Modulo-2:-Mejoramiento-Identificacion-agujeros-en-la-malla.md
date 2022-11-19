En cuanto a la identificación de agujeros, este módulo es utilizado para obtener todos los agujeros que correspondan en la imagen luego de haber pasado por el módulo de segmentación, en donde los agujeros que tengan parte de sus limites en el borde de la imagen no serán considerados porque tienen que estar completamente en la imagen para el análisis de distancia en los próximos módulos.

En cuanto al código, luego de haberse aplicado el de segmentación, se aplica el código que elimina los agujeros que no son importantes para el estudio como los que no se ven por completo, en las siguientes imágenes se puede observar cómo se descartan los agujeros que no se necesitan:

![image](https://user-images.githubusercontent.com/102994536/202779173-2bf9620d-39a7-456d-ab7c-ead5d80dc180.png)
![image](https://user-images.githubusercontent.com/102994536/202779227-31f1bdd7-be37-49be-91dc-51af0947770b.png)

Luego se calcula la media y desviación estándar de los agujeros encontrados, esta sección es super importante debido a que se necesitan estos datos para el módulo 3 de selección de candidatos. En esta parte se puede obtener mas o menos cual será el área estándar o el área que tienen la mayoría de los agujeros, con esta información se procede a realizar el módulo 3. El código aparece en la siguiente imagen: 

![image](https://user-images.githubusercontent.com/102994536/202782758-c477fd02-f876-4bc2-bc1c-840ba7c20c45.png)

El código a continuación es para video:

![image](https://user-images.githubusercontent.com/102994536/202783332-30fc0ddf-70de-4fcc-898f-fd0a1759a6cf.png)

La importancia de realizar esto es poder descartar toda la información no necesaria para luego poder hacer un mejor análisis y ejecución del código, ya que analizar agujeros incompletos puede ser una tarea mas difícil, ya que en esos casos no se obtiene el área completa de cada agujero. Intentar calcular o predecir el área de un agujero con menos de 4 vértices puede ser una tarea complicada, por lo que no se intenta complejizar mas el código de lo que ya está.
Esta parte del código seguirá en constante análisis a medida que se siga trabajando en el proyecto para ver nuevas posibilidades, por ahora se mantendrá de la misma forma ya que el código funciona de manera correcta y cumple su función de eliminar los agujeros incompletos o cortados por el borde de la imagen y según lo conversado con Julio Labra se mantendrá el foco en la mejora de la segmentación y detección de roturas.
