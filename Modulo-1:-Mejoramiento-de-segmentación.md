En este modulo se espera implementar el mejoramiento del existente en el proyecto de los memoristas, revisando el caso en el que la exposición de luz es mayor y el reconocimiento de la malla es complejo, por lo que dificulta la detección de los agujeros; por otro lado, se tiene la presencia de los salmones, los cuales es posible que se crucen y no se realice un buena segmentación, en donde puede ser clasificado como fondo, por ende se toma como agujero.

El código existente realiza la segmentación binaria mediante adaptiveThreshold, el cual adapta el threshold en razón a un área pequeña que rodee a pixel a analizar, lo cual es muy útil el imágenes de luz variable.

Los parametros que nos interesan de adaptiveThreshold son:
> adaptiveMethod, el cual define el metodo a relacionar el pixel con el area aledaña para calcular el threshold (MEAN or GAUSIAN)

> blockSize, cantidad de pixeles para calcular el threshold