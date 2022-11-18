En cuanto a la identificación de agujeros, este módulo es utilizado para obtener todos los agujeros que correspondan en la imagen luego de haber pasado por el módulo de segmentación, en donde los agujeros que tengan parte de sus limites en el borde de la imagen no serán considerados porque tienen que estar completamente en la imagen para el análisis de distancia en los próximos módulos.

En cuanto al código, luego de haberse aplicado el de segmentación, se aplica el código que elimina los agujeros que nos son importantes para el estudio como los que no se ven por completo, en las siguientes imágenes se puede observar cómo se descartan los agujeros que no se necesitan:

![image](https://user-images.githubusercontent.com/102994536/202779173-2bf9620d-39a7-456d-ab7c-ead5d80dc180.png)
![image](https://user-images.githubusercontent.com/102994536/202779227-31f1bdd7-be37-49be-91dc-51af0947770b.png)
