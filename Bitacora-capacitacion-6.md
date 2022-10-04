# Desafio de la capacitacion

Implementar un sistema de autonomia paralela nivel 3 en el duckiebot, la idea es que cuando el robot detecte un pato este se detuviese y solo pueda retroceder

---

# Como se llevo a cabo

Primero se termino el desafio de la capacitacion pasada y se mejoro un poco el codigo referente a detectar el patito cambiando el rango de colores, para el desafio de la capacitacion pasada se calculo la distancia al patito con el teorema de tales, lo que si daba una aproximacion demasiado mala

Para el desafio correspondiente a esta capacitacion se reciclo el codigo referente al control del robot mas la distacia pato-robot, se le cambio un poco la logica a el codigo referente al control para que cuando el duckiebot detectase que esta a menos de 25 milimetros de distancia (recuerdo que el duckiebot mide con mucho error las distancias asi que en la practica son como 10-15 cm) este se detuviese y solo pueda retroceder, para que esto funcionace hay que hacer corres los scripts referntes a la distancia del pato y el recien hecho.

Links de los codigos

https://github.com/rlorcac/desafios_2022/blob/ad5b96b2cdedd647c07940904274a4b18a8996d5/src/clase5.py

https://github.com/rlorcac/desafios_2022/blob/ad5b96b2cdedd647c07940904274a4b18a8996d5/src/clase6.py