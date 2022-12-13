Se puede observar en el código entregado por Julio Labra cuales son los métodos utilizados para hacer una segmentación y operaciones morfológicas de cierre, por lo que en esta sección se hará una comparación entre los códigos realizados y el código de Julio y se harán pruebas en el caso que sea necesario.
En primer lugar se puede observar en la imagen siguiente que se utilizó una segmentación con umbral adaptativo, esta permite considerar un grupo pequeño de pixeles vecinos al mismo tiempo, y con el umbral T especifico se aplica en esa área local y luego aplica la segmentación. Esta segmentación puede entregar algunas cosas tales como, obtener una mejor segmentación que usar métodos globales de umbral como algunos básicos tales como, Otsu thresholding, otra ventaja es que evita el consumo de tiempo y evita procesos computacionalmente caros de entrenamientos dedicados a Mask R-CNN o U-net.

![image](https://user-images.githubusercontent.com/102994536/207047003-4a226a3b-68cd-44d7-a486-d095d64acae6.png)

En el código original al utilizar ADAPTIVE_THRESH_MEAN_C y THRESH_BINARY, entregan los siguientes resultados:

![image](https://user-images.githubusercontent.com/102994536/207049937-cc15ffda-bf64-4740-a327-8da9bb68e5b2.png)

Como se observa en la imagen de arriba, el threshold utilizado, tiene algunos problemas con la imagen debido a la ilumnación pero hace la segmentación de la manera mas adecuada, debido a que si utilizamos los métodos cómunes como el otsu obtendremos resultados como el siguiente:

![image](https://user-images.githubusercontent.com/102994536/207051263-c16a4ba8-1130-4cdb-bf6c-9ca8b19ffe94.png)
![image](https://user-images.githubusercontent.com/102994536/207051346-10ff9704-ade4-4ca3-ade1-9608a6ed4466.png)


Como se puede notar en la imagen de arriba, el threshold con el método OTSU no estaría siendo el método más adecuado, por lo que la detección de bordes se podría hacer más complicada.

Ahora se prueba otro método de adaptiveThreshold, el cual utiliza cv2.ADAPTIVE_THRESH_MEAN y cv2.THRESH_BINARY_INV, el ADAPTIVE_THRESH_MEAN_C nos indica que se esta suando una media aritmetica del pixel vecino local para utilizar el threshold y cv2.THRESH_BINARY_INV indica que cada valor de pixel que se pase el threshold test va a tener una salida de 0 y sino tendrá un valor de 255. En la siguiente imagen podemos observar que este último método se queda atrás con respecto a los otros. En la imagen siguiente se observa el resultado:

![image](https://user-images.githubusercontent.com/102994536/207054253-2b265ab4-35e9-46dd-9bdd-31e0e1fe89f6.png)

Ahora si bien el último método no está haciendo el proceso de la manera que se quiere, pero hay dos parámetros dos importantes que son los dos últimos de la función, el quinto parametro es el tamaño del pixel vecino, por lo que si se le da un valor de 21 por ejemplo, significa que se evaluara la intensidad de la escala de grises de cada sub region de 21x21 en la imagen para obtener el threshold. El ultimo argumento es una constante la que ayuda a afinar/mejorar el umbral, por lo que habran momentos en los que el valor de la media no sería suficiente para discriminar entre el background y el foreground, por lo que añadiendo esta constante puede mejorar los resultados del threshold. Por lo que si ponemos los valores de 85 y 0 como los dos ultimos argumentos y además como se esta utilizando el inverso de los binarios la imagen se verá de la siguiente forma:

![image](https://user-images.githubusercontent.com/102994536/207055437-1746e83f-afb3-4a63-89a5-f6b3b6ac4970.png)

![image](https://user-images.githubusercontent.com/102994536/207056884-8b3dd98c-d185-490d-88a6-e43b913e11a0.png)


A pesar de que se ocupa los binarios de forma inversa entrega un resultado igual al que si no fueran inversos de la siguiente manera:

![image](https://user-images.githubusercontent.com/102994536/207055844-18686d92-5aed-4b84-b0b4-9604ca80cec8.png)
![image](https://user-images.githubusercontent.com/102994536/207055896-2a33017c-7b67-41ff-a2b8-b01504a63136.png)

A continuación se probará la versión gaussiana del threshold, para comparar con el proyecto original, para esto se hace cambio del threshold de la siguiente forma:

![image](https://user-images.githubusercontent.com/102995723/207086812-f7319e6d-973d-4870-aadd-aaa05e1f9c63.png)

Este código presenta los siguientes resultados:

![image](https://user-images.githubusercontent.com/102995723/207087056-552cd991-9f39-4029-a39a-c9992a52c5b2.png)

En la imagen de arriba se puede observar al lado derecho el modelo gaussiano y al lado izquierdo el threshold del proyecto original, se pueden observar diferencias pequeñas, pero se puede ver que la segmentación se hace de mejor manera en MEAN_C ya que en el método GAUSSIAN se puede notar que hay mas ruido o manchas detectadas en la malla, lo que puede entregar resultados no adecuados o requeridos. A continuación se mostrará los resultados finales MEAN_C.

![image](https://user-images.githubusercontent.com/102995723/207089052-64addca2-9bbc-4dee-9eb6-3627d0272a38.png)

Las siguientes imágenes son los resultados del threshold gaussiano:

![image](https://user-images.githubusercontent.com/102995723/207090039-fb6bb391-6c3e-417d-9e41-4633f1485e1c.png)

Se puede ver en el resultado, que al utilizar el threshold gaussiano la segmentación de los agujeros esta mejor realizada, ya que elimina mas ruido, pero el cambio es pequeño, por lo que la diferencia entre los dos se nota muy poco, pero se observa que existe una mejora. Por lo que se mostrarán más imágenes y videos para ver como se comporta el threshold gaussiano. A continuación las imágenes y videos:

![image](https://user-images.githubusercontent.com/102994536/207136775-555701b5-f942-4bd8-984d-93dfb8c60036.png)
![image](https://user-images.githubusercontent.com/102994536/207136890-9f5c738f-ba93-4d24-b1e7-ad58f5ff5b6c.png)

En las dos imagenes de arriba se muestra un pantallazo de lo que serian los videos con treshold distintos, la primera imagen utiliza un "cv2.ADAPTIVE_THRESH_MEAN_C" y la segunda imagen representa "cv2.ADAPTIVE_THRESH_GAUSSIAN_C". Se puede observar que el metodo gaussiano cierra de mejor forma los agujeros de la malla, por lo que este se va a implementar en el código del método 5.

También se prueban morfologías diferentes que tienen que ser aplicadas en el siguiente código:

![image](https://user-images.githubusercontent.com/102994536/207139295-6187ef1d-9da9-41bd-83bf-332f21bbcfdf.png)

Se tiene un kernel 1 y un kernel 2 en los cuales se prueba los elementos estructurantes MORPH_RECT, MORPH_CROSS y se prueban diferentes elementos morfológicos como MORPH_OPEN, MORPH_CLOSE, MORPH_GRADIENT. A continuación se muestran las imágenes y la comparación correspondiente: 

![image](https://user-images.githubusercontent.com/102995723/207153845-8a642ee3-d873-4c87-86bc-be9f68a940a6.png)

La imagen de arriba corresponde a una prueba del video 1 de la carpeta data, en esta se utilizan el elemento morfológico CROSS para el kernel 1 y kernel 2, a continuación se mostrará la imagen original y la imagen con la morfología CROSS:

Original
![image](https://user-images.githubusercontent.com/102994536/207196999-42df4abc-2dc5-41ef-a07f-cf01d04676d3.png)

CROSS
![image](https://user-images.githubusercontent.com/102994536/207197023-ba7ca670-39d7-47c5-bfa8-71ac9e4369dc.png)

Se puede observar que no hay gran diferencia al cambiar la morfología a CROSS, donde el original contiene la morfología MORPH_RECT para el kernel 1 y MORPH_CROSS para el kernel 2.

En el segundo ejemplo se utiliza ELIPSE + CROSS para kernel 1 y kernel 2 respectivamente: 

Original
![image](https://user-images.githubusercontent.com/102994536/207196999-42df4abc-2dc5-41ef-a07f-cf01d04676d3.png)

ELIPSE + CROSS
![image](https://user-images.githubusercontent.com/102994536/207197781-b164589f-1d8c-44ae-9175-0aea75e55393.png)

Se puede notar muy poca diferencia pero se ve que al utilizar Elipse y cruz los agujeros tienden a cerrarse de manera mas adecuada.

En el tercer ejemplo se utiliza MORPH_GRADIENT 

![image](https://user-images.githubusercontent.com/102994536/207199216-17b4ba2f-8e65-4e6d-af76-61fa9495b96a.png)

![image](https://user-images.githubusercontent.com/102994536/207199399-c496355d-db43-495b-a647-ed2f7aeb5092.png)

En los dos ejemplos de arriba se utiliza la Morfología Gradiente, en la cual se puede observar que no segmenta de la mejor manera ya que todo se pinta un solo color en ciertas partes, por lo que en este caso seria mas conveniente utilizar el método de apertura u MORPH_OPEN, que segmenta de mejor manera, como se verá en la siguiente imagen:


![image](https://user-images.githubusercontent.com/102994536/207199744-58a05ae7-110a-4fd3-accd-a9371a9d3dae.png)

![image](https://user-images.githubusercontent.com/102994536/207199898-c5573d81-75e1-4f6f-95e1-a8fcbb73d5e1.png)

![image](https://user-images.githubusercontent.com/102994536/207200004-e675b226-36f8-4bde-9b70-b5eb45290185.png)

Al hacer la comparación del código original junto a las nuevas características se obtiene la siguiente conclusión. 
Se puede observar en las tres imágenes de arriba donde se utiliza los elementos estructurante de RECT y CROSS, junto con la morfología MORPH_OPEN y el adaptative treshold gaussian que da los mejores resultados en términos de segmentación, por lo que ayuda a obtener de mejor manera las roturas al mejorar la morfología en el módulo 5, el código de este módulo 5 se encuentra en la rama "Modulo 5", donde se utilizan los archivos llamados "dmg_vid" y dmg_im.






