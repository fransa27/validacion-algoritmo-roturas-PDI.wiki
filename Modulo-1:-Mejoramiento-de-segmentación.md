En este modulo se espera implementar el mejoramiento del existente en el proyecto de los memoristas, revisando el caso en el que la exposición de luz es mayor y el reconocimiento de la malla es complejo, por lo que dificulta la detección de los agujeros; por otro lado, se tiene la presencia de los salmones, los cuales es posible que se crucen y no se realice un buena segmentación, en donde puede ser clasificado como fondo, por ende se toma como agujero.

El código existente realiza la segmentación binaria mediante adaptiveThreshold, el cual adapta el threshold en razón a un área pequeña que rodee a pixel a analizar, lo cual es muy útil el imágenes de luz variable.

Los parametros que nos interesan de adaptiveThreshold son:
> adaptiveMethod, el cual define el metodo a relacionar el pixel con el area aledaña para calcular el threshold (MEAN or GAUSIAN)

> blockSize, cantidad de pixeles para calcular el threshold

MEAN blockSize = 9
![image](https://user-images.githubusercontent.com/81101883/202827112-d07781e2-523c-4788-8893-be71645f6b64.png)

MEAN blockSize = 75
![image](https://user-images.githubusercontent.com/81101883/202826987-4692d8ef-d9c1-4d24-8cb5-e3f31f96a126.png)

MEAN blockSize = 201
![image](https://user-images.githubusercontent.com/81101883/202827191-5ddb5d11-e500-4d50-bf9f-a47864d321d5.png)

GAUSIAN blockSize = 9
![image](https://user-images.githubusercontent.com/81101883/202827584-4fd4b160-5860-4414-8632-a90f7ca78380.png)

GAUSIAN blockSize = 75
![image](https://user-images.githubusercontent.com/81101883/202827041-0976b95b-ae96-4be5-80f6-4b09968e50ac.png)

GAUSIAN blockSize = 201
![image](https://user-images.githubusercontent.com/81101883/202827701-1fea03e0-9f68-4b69-94a5-adeed5fce655.png)

Como es posible notar, a diferentes combinaciones la segmentación varia, segmentando en ciertos casos el agujero y el otros creando agujeros que no existen. Esto nos hace pensar que se puedan manipular estos parámetros para optimizar la segmentación según el nivel de luz y variación de colores en la imágenes a analizar.