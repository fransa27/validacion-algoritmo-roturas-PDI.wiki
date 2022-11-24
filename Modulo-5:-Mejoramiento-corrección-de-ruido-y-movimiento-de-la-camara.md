Codigo utilizado para el modulo [aqui](https://github.com/fransa27/validacion-algoritmo-roturas-PDI/tree/Modulo_5):

Lo reducción de ruido se pudo mejorar cambiando el tipo de operación morfológica de Cierre con un elemento estructurante elipse 5x5 y 2 iteraciones la cual fue cambiada a una operación de apertura que con elemento estructurante rectángulo 3x3 con 1 iteración. 

Luego se con el fin de mejorar la detección de roturas se agrego una dilatación a este elemento cruz 5x5 2 iteraciones y una erosión de rectángulo 3x3 con 1 iteración.


![image](https://user-images.githubusercontent.com/67871398/202826800-60b4af48-4a7d-4c53-a741-8ec2eab31027.png)

# Usando un video de prueba se denota que se detecta roturas de mallas en 19 casos los cuales 8 son roturas efectivas:

**NO**

![img1](https://user-images.githubusercontent.com/67871398/202826868-75f0dab7-0a47-4527-a313-5756a265f177.jpg)

**NO**

![img2](https://user-images.githubusercontent.com/67871398/202826869-b4bf8e23-144b-4706-bb20-d96cf326590a.jpg)

**NO**

![img3](https://user-images.githubusercontent.com/67871398/202826870-e72a447d-936d-42f2-a388-f8ccd93f80dd.jpg)

**NO**

![img4](https://user-images.githubusercontent.com/67871398/202826872-1367e53c-023a-4f09-b955-78850360d29a.jpg)

**Si**

![img5](https://user-images.githubusercontent.com/67871398/202827146-a22f421c-6d29-442d-93a2-f525b334fac7.jpg)

**Si**

![img6](https://user-images.githubusercontent.com/67871398/202826876-81369001-4c02-4f38-ab36-f0b7846706b3.jpg)

**Si**

![img7](https://user-images.githubusercontent.com/67871398/202826877-32d197fa-4e5e-470e-b06b-d6563acba2a9.jpg)

**NO**

![img8](https://user-images.githubusercontent.com/67871398/202826879-77e1b5cd-c724-4a41-8a89-92457fe5099d.jpg)

**NO**

![img9](https://user-images.githubusercontent.com/67871398/202826881-d45c0392-d8ff-4098-ac9c-cdde5371c741.jpg)

**NO**

![img10](https://user-images.githubusercontent.com/67871398/202826882-079ae8c2-522f-4bb2-bc24-5e02371c3dcb.jpg)

**Si**

![img11](https://user-images.githubusercontent.com/67871398/202826857-7380e7b9-c9f1-4d02-864e-3de8fa70761f.jpg)


**Si**

![img12](https://user-images.githubusercontent.com/67871398/202827177-a3303460-19f3-4830-93c2-9f4ed11feedb.jpg)

**NO**

![img13](https://user-images.githubusercontent.com/67871398/202826859-317c74ef-2cfa-4e64-b201-ee2ceafd13b3.jpg)


**NO**

![img14](https://user-images.githubusercontent.com/67871398/202827189-622defb5-d112-4aa9-a61c-c5130d034261.jpg)

**NO**

![img15](https://user-images.githubusercontent.com/67871398/202826862-5f1a7009-01d4-4714-90c3-23dac296a1b6.jpg)

**NO**

![img16](https://user-images.githubusercontent.com/67871398/202826863-99faf40f-969b-4534-b396-1247d07dd98c.jpg)

**Si**

![img17](https://user-images.githubusercontent.com/67871398/202826864-9c12190a-2f0f-4b01-ab46-63222aefb353.jpg)

**Si**

![img18](https://user-images.githubusercontent.com/67871398/202826865-171b5939-d39d-48eb-83d9-87cead5976b1.jpg)

**NO**

![img19](https://user-images.githubusercontent.com/67871398/202826866-4681cb0e-99d7-4c3b-95c7-b5f9e794c0c0.jpg)

***

Con el nuevo algoritmo de morfologías resulta, que se redujo la cantidad tu roturas detectadas a 10 en el mismo y video. Sim embargo, 4 de ellas eran roturas efectivas y 6 no. Manteniendo la proporción pero reduciendo las posibles roturas detectadas.

**NO**

![img1](https://user-images.githubusercontent.com/67871398/202827618-cadcee10-2160-4936-984d-3cdd844e0b39.jpg)

**Si**

![img2](https://user-images.githubusercontent.com/67871398/202827619-e92d4889-c54c-4bf9-b8e7-75ebd0e33eaa.jpg)

**Si**

![img3](https://user-images.githubusercontent.com/67871398/202827606-4efbf10c-c389-432d-a85d-803f16de626a.jpg)

**NO**

![img4](https://user-images.githubusercontent.com/67871398/202827608-7bc604a3-a4e8-4b3c-8fea-c76398eaa4a3.jpg)

**NO**

![img5](https://user-images.githubusercontent.com/67871398/202827610-82952197-783d-4571-8636-652d94a93bad.jpg)

**NO**

![img6](https://user-images.githubusercontent.com/67871398/202827611-ca80205c-742c-406e-826e-8fa877774451.jpg)

**NO**

![img7](https://user-images.githubusercontent.com/67871398/202827612-1f8f390f-fd20-4fb2-b63f-a210b0699c07.jpg)

**Si**

![img8](https://user-images.githubusercontent.com/67871398/202827613-087772f9-91c4-49bf-8d01-aea79f87ea6c.jpg)

**Si**

![img9](https://user-images.githubusercontent.com/67871398/202827614-b25e9330-aefb-41ee-a39a-f3ce13638080.jpg)

**NO**

![img10](https://user-images.githubusercontent.com/67871398/202827616-63f1559e-0cd4-45bb-a21a-83cf55edd586.jpg)



Por otra parte el criterio espacio temporal esta bien implementando, este no es necesario llevar a una mejoría y esto se demuestra con el cambio del algoritmo recién implementado. Por conclusión se debe mejorar la segmentación y la corrección de perspectiva y movimiento para que la detección de roturas aumente su eficacia.

