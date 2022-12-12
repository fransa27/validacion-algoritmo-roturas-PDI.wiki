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






