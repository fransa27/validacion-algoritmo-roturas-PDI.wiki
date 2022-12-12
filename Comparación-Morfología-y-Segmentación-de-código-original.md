Se puede observar en el código entregado por Julio Labra cuales son los métodos utilizados para hacer una segmentación y operaciones morfológicas de cierre, por lo que en esta sección se hará una comparación entre los códigos realizados y el código de Julio y se harán pruebas en el caso que sea necesario.
En primer lugar se puede observar en la imagen siguiente que se utilizó una segmentación con umbral adaptativo, esta permite considerar un grupo pequeño de pixeles vecinos al mismo tiempo, y con el umbral T especifico se aplica en esa area local y luego aplica la segmentación. Esta segmentación puede entregar algunas cosas tales como, obtener una mejor segementación uqe usar metodos globales de umbral como algunos básicos tales como, Otsu thresholding, otra ventaja es que evita el consumo de tiempo y evita proceos computacionalmente caros de entrenamientos dedicados a Mask R-CNN o U-net.
![image](https://user-images.githubusercontent.com/102994536/207047003-4a226a3b-68cd-44d7-a486-d095d64acae6.png)

En el código original al utilizar ADAPTIVE_THRESH_MEAN_C y THRESH_BINARY, entregan los siguientes resultados:

![image](https://user-images.githubusercontent.com/102994536/207049937-cc15ffda-bf64-4740-a327-8da9bb68e5b2.png)

Como se observa en la imagen de arriba, el threshold utilizado, tiene algunos problemas con la imagen debido a la ilumnación pero hace la segmentación de la manera mas adecuada, debido a que si utilizamos los métodos cómunes como el otsu obtendremos resultados como el siguiente:

![image](https://user-images.githubusercontent.com/102994536/207051263-c16a4ba8-1130-4cdb-bf6c-9ca8b19ffe94.png)
![image](https://user-images.githubusercontent.com/102994536/207051346-10ff9704-ade4-4ca3-ade1-9608a6ed4466.png)


Como se puede notar en la imagen de arriba, el threshold con el método OTSU no estaría siendo el método más adecuado, por lo que la detección de bordes se podría hacer más complicada.

