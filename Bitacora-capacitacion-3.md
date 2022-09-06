# Desafío de la semana

En esta semana el desafío fue el de la creación de un nodo de ROS en donde se suscriba al tópico en donde publica el joystick y publique en el tópico de las ruedas, esto con el objetivo de que el robot pudiese avanzar, rotar, girar y cuando se pulsase B se detuviese.

El objetivo de la creación de este nodo era pasar el test de manejo donde debía poner a prueba todo eso.


***

# ¿Cómo se abordo el desafío?

A raiz de los resultados obtenidos en el desafio anterior ya se tenia el mapeo listo de antemano, solo se cambiaban los parametros, lo que restaba hacer era publicar en las ruedas, que siguiendo las indicaciones dadas en la clase se pudo realizar sin mayores complicaciones, el robot se mapeo de la siguiente manera, el eje y del analogico izquierdo determinaba la velocidad de avance/retroceso del duckiebot, el eje x del analogico derecho determinaba la velocidad angular del duckiebot y B activaba el freno de emergencia, se cambiaron los parametros tal que las velocidades fuesen comodas de usar y se puso el duckiebot a prueba en el test de manejo.

Videos del duckiebot manejando

https://user-images.githubusercontent.com/111832420/188532791-03d4dc9c-80a4-4daa-ba68-bc1301a4e5f4.mp4


https://user-images.githubusercontent.com/111832420/188532793-51c7b1dc-8733-4492-9d7d-952d3041ead3.mp4

