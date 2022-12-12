# Al unir las mejoras de criterio espacio temporal y el mejoramiento de deteccion de malla se pudo obtener un resultado mas optimo que el original en 3 videos de prueba.

Los cambios que se hicieron fueron los siguientes:

1. Se ajustaron el numero de vecinos a una posible rotura a 8.

![image](https://user-images.githubusercontent.com/67871398/206885302-0f928b9b-d5a3-40b1-b445-5ebd9d0a3488.png)

2. La reducción de ruido con la operacion morfologica de apertura fue disminuido de 2 iteraciones a 1 iteracion.

![image](https://user-images.githubusercontent.com/67871398/206885348-0415b75f-f4f0-4176-8da5-62e8876eb9d2.png) 


El resto de las decisiones tomadas en el modulo 4 y 5 se mantuvieron con el fin de mantuvieron.

Los resultados fueron los siguientes:

# Video 1: 

## _Algoritmo original_(5 de 5 roturas efectivas: 100%)

Si

![img1](https://user-images.githubusercontent.com/67871398/206885743-aea99543-c3bb-4ed1-9f09-acb59552ae2e.jpg)

Si

![img2](https://user-images.githubusercontent.com/67871398/206885744-20ba2627-834a-45e4-afa5-9fdab657c46f.jpg)

Si

![img3](https://user-images.githubusercontent.com/67871398/206885739-f245315b-3f01-4d98-a11c-5136baafb37e.jpg)

Si

![img4](https://user-images.githubusercontent.com/67871398/206885740-b4e5515f-59c5-42f8-87bb-0a4c73d0ff66.jpg)

Si

![img5](https://user-images.githubusercontent.com/67871398/206885741-e2bf1466-6d8d-46ed-be49-b2a5933a19eb.jpg)


## _Algoritmo mejorado_(4 de 4 roturas efectivas: 100%)


Si

![img1](https://user-images.githubusercontent.com/67871398/206885803-9743de92-8829-4ef7-bd25-cb33bfa920ac.jpg)

Si

![img2](https://user-images.githubusercontent.com/67871398/206885798-2b300a9a-49d7-447d-8865-019e87b236ba.jpg)

Si

![img3](https://user-images.githubusercontent.com/67871398/206885800-efa90cd3-4318-4a12-87a7-05d183a3a95d.jpg)

Si

![img4](https://user-images.githubusercontent.com/67871398/206885802-c1d58f1b-3a54-49d1-ba61-33fc89aa2679.jpg)



# Video 2: 

## _Algoritmo original_(4 de 4 roturas efectivas: 100%)



Si

![img1](https://user-images.githubusercontent.com/67871398/206885921-f51f3dda-c2bb-45da-bb04-e215755b08ba.jpg)

Si

![img2](https://user-images.githubusercontent.com/67871398/206885922-7a38d40a-3fc4-44ab-bd5f-a4f5c2fc895f.jpg)

Si

![img3](https://user-images.githubusercontent.com/67871398/206885925-8e7272ba-5ab3-4289-b30a-3b7692223f9f.jpg)

Si

![img4](https://user-images.githubusercontent.com/67871398/206885927-2389d3d7-cfe1-415a-9d75-15f9187b47f2.jpg)



## _Algoritmo mejorado_(8 de 8 roturas efectivas: 100%)


Si

![img1](https://user-images.githubusercontent.com/67871398/206885892-03b32537-23e6-48c4-a61c-c5851a946534.jpg)

Si

![img2](https://user-images.githubusercontent.com/67871398/206885893-90afd1e2-5d28-4892-a1a5-f7b443e8834a.jpg)

Si

![img3](https://user-images.githubusercontent.com/67871398/206885896-52bb35b4-b00e-41e1-aa13-33e0f578f678.jpg)

Si

![img4](https://user-images.githubusercontent.com/67871398/206885898-d418fc51-7370-469a-83af-fa998d59d253.jpg)

Si

![img5](https://user-images.githubusercontent.com/67871398/206885899-71a6c320-be75-4476-a082-810429ef5e59.jpg)

Si

![img6](https://user-images.githubusercontent.com/67871398/206885902-8f6240f9-6177-4b89-b46d-05a96614d50e.jpg)

Si

![img7](https://user-images.githubusercontent.com/67871398/206885904-01074d54-84ed-45f1-9755-e0b1e6c70476.jpg)

Si

![img8](https://user-images.githubusercontent.com/67871398/206885889-7af87471-90db-474e-a29f-60e06d6a57ca.jpg)


# Video 3:


## _Algoritmo original_(9 de 19 roturas efectivas: 47%)

No

![img1](https://user-images.githubusercontent.com/67871398/206885977-da16db4e-5952-4276-a841-49835d652e61.jpg)

No

![img2](https://user-images.githubusercontent.com/67871398/206885979-5615dd14-4c6a-485b-8b8f-ebee0ba0417a.jpg)

No

![img3](https://user-images.githubusercontent.com/67871398/206885981-44d0d8ef-535e-480b-9314-b45e41efb0fe.jpg)

Si

![img4](https://user-images.githubusercontent.com/67871398/206885982-3e90303b-0cc4-4e65-a64f-41c67ac12f7e.jpg)

Si

![img5](https://user-images.githubusercontent.com/67871398/206885984-46993b48-7922-4d52-86de-c0c4bae3c450.jpg)

Si

![img6](https://user-images.githubusercontent.com/67871398/206885987-53f553c2-460d-402a-98c7-53499b548532.jpg)

Si

![img7](https://user-images.githubusercontent.com/67871398/206885988-4b186faa-b497-4c17-9e1d-e0c91adc9a63.jpg)

No

![img8](https://user-images.githubusercontent.com/67871398/206885961-e0cab7d4-656b-435d-9980-848a199a8ca2.jpg)

Si

![img10](https://user-images.githubusercontent.com/67871398/206885963-e7ad0864-f7ce-40bb-a13c-1c46e4e127fe.jpg)

Si

![img11](https://user-images.githubusercontent.com/67871398/206885964-a1bd0f6e-b69d-4c69-bfec-07c86a8d641b.jpg)

No

![img12](https://user-images.githubusercontent.com/67871398/206885965-7d8045e7-cafd-415b-8f2d-e2b7f3a0dc49.jpg)

No

![img13](https://user-images.githubusercontent.com/67871398/206885966-2286d1bb-cc9b-4cca-801d-2ee6228b66e2.jpg)

No

![img14](https://user-images.githubusercontent.com/67871398/206885968-761b54e7-14f8-4199-956b-8bcc9ec10750.jpg)

Si

![img15](https://user-images.githubusercontent.com/67871398/206885970-d07b5a0e-bfe9-4464-9ec0-a7f4d808ad0b.jpg)

No

![img16](https://user-images.githubusercontent.com/67871398/206885971-ddb98459-9ee2-42d8-96f5-22a6f3e520b3.jpg)

Si

![img17](https://user-images.githubusercontent.com/67871398/206885972-01f9bf45-03f3-48b4-b191-f7c97929fbf4.jpg)

Si

![img18](https://user-images.githubusercontent.com/67871398/206885974-d2b99a22-a902-49ef-a6ab-5e86e51c2014.jpg)

No

![img19](https://user-images.githubusercontent.com/67871398/206885976-b24db721-6b20-4ff6-8226-422d49c4c65c.jpg)


## _Algoritmo mejorado_(14 de 19 roturas efectivas: 74%)

No

![img1](https://user-images.githubusercontent.com/67871398/206886119-f75fb759-fbe3-4933-bc6f-c46b90bfa4c8.jpg)

Si

![img2](https://user-images.githubusercontent.com/67871398/206886120-19599e48-b542-46fb-a19f-e727866c5c15.jpg)

Si

![img3](https://user-images.githubusercontent.com/67871398/206886122-f5de49e4-8197-4b9f-979f-2a0b4d30a0d0.jpg)

No

![img4](https://user-images.githubusercontent.com/67871398/206886124-ab5fc4fb-0e47-4825-bb20-84d8d9772986.jpg)

Si

![img5](https://user-images.githubusercontent.com/67871398/206886125-b208224c-ab7a-4889-b4ae-3ab57fe42580.jpg)

Si

![img6](https://user-images.githubusercontent.com/67871398/206886126-32fc803f-a34a-4849-8c5d-5207f79daa44.jpg)

Si

![img7](https://user-images.githubusercontent.com/67871398/206886127-153b3649-7a3e-4c58-8399-59fe7a3dc291.jpg)

Si

![img8](https://user-images.githubusercontent.com/67871398/206886128-59481742-6e70-46ca-b0d2-6cbcfa929f67.jpg)

Si

![img9](https://user-images.githubusercontent.com/67871398/206886129-37c63e79-4c44-45ee-81ac-87673d6a6f0e.jpg)

Si

![img10](https://user-images.githubusercontent.com/67871398/206886130-44e45940-4bab-4880-8379-751d1d8a4ac2.jpg)

Si

![img11](https://user-images.githubusercontent.com/67871398/206886134-1642015b-d492-46c5-be18-3d68da53c864.jpg)

No

![img12](https://user-images.githubusercontent.com/67871398/206886135-bd90b780-bb5f-48da-a43b-aade6a0727d2.jpg)

No

![img13](https://user-images.githubusercontent.com/67871398/206886136-9c4e4851-7049-45c4-90bb-a4a4d36f3cb0.jpg)

No

![img14](https://user-images.githubusercontent.com/67871398/206886137-254aefdd-344a-40f0-ad38-a26becd94ec1.jpg)

Si

![img15](https://user-images.githubusercontent.com/67871398/206886138-0384ff51-1d09-4a26-98c7-378889697a8f.jpg)

Si

![img16](https://user-images.githubusercontent.com/67871398/206886139-02f9ffae-fdff-4562-9a8a-63d1f3718188.jpg)

Si

![img17](https://user-images.githubusercontent.com/67871398/206886141-0a5142a7-ef2a-4075-9f4b-f5b3211a3b1d.jpg)

Si

![img18](https://user-images.githubusercontent.com/67871398/206886142-418ad4da-cf37-45b1-883b-c75e59315116.jpg)

Si

![img19](https://user-images.githubusercontent.com/67871398/206886118-72a6ce70-76e2-409e-8d84-fa2e82128929.jpg)


# Por lo tanto a la hora de detectar roturas en peores condiciones como es en el caso del video 3, la mejora del criterio espacio-temporal y detección de roturas combinados es considerablemente mejor que el algoritmo original sin mejorar.

# Aparte se pudo mejorar considerable la detección de roturas al combinar los 2 módulos, por que al comparar los casos de prueba del modulo 5 aislado, que en el video 3 solo obtuvo una tasa de aciertos del 40%, es mas, en el modulo 5 solo detecto 10 posibles casos y en el combinado 19. También aumento la cantidad de veces que se detectó una rotura efectiva, de 4 aciertos de 10, mejoró a 14 aciertos de 19.
