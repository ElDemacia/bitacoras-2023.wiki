El desafío de esta semana consistía en:
Implementar un sistema de autonomía paralela de nivel 3


Para esto, lo que debíamos hacer es realizar un programa que detectara cuando nuestro duckiebot esta cerca de un patito, para poder así detenerlo antes que lo atropelle.

Al respecto, lo que hicimos para poder cumplir este objetivo fue generarnos un nodo llamado "controller", para esto nuevamente reutilizamos un código, esta vez el de "joy challenge". En el joy_challenge original cambiamos la ruta a los nodos a los que esta publicando, puesto que debíamos de hacer que publique en el "controller", ya que este se encargaría de decidir si es que el duckiebot avance o no, para esto, a su vez el "controller" debía de suscribirse y recibir información del tópico distancia, ya que de esta forma se podría saber si es que el duckiebot esta a una distancia muy lejana del patito. Una vez todos los tópicos y nodos preparados, lo que hicimos fue que el "controller" tomara toda esta información y en base a que distancia está del pato, pudiera seguir avanzando y conduciéndose o frenar completamente, cambiando las variables 


        self.twist.omega 
        self.twist.v 

 
El twist v hicimos que fuera 0, sin embargo, el twist omega no hicimos que fuera 0, puesto que en un futuro la idea es que el auto gire para poder esquivar al patito.
A su vez, nuestro controller debía de publicar en el tópico de las ruedas, para así poder hacerlo frenar o avanzar dependiendo del caso.

Para todo esto lo visto en clase nos fue muy útil, puesto que se nos proporcionaba una idea de que hacer con los nodos y tópicos para poder provocar que nuestro duckiebot recopilara toda la información y pudiera frenar en caso que estuviera cerca del pato.

Lo que a mi parecer fue mas complejo del desafío fue poder hacer que nuestro controller se suscribiera a dos tópicos, es decir, se suscribiera al "joy challenge" y a "distancia", puesto que esto nos genera un problema con el callback, de hecho, esto no pudimos solucionarlo, por lo tanto, no pudimos finalizar el desafío de esta semana. Lo que provoco que no finalizáramos a mi parecer fue que tuvimos que utilizar funciones de ros que no conocíamos anteriormente, por lo tanto, no supimos como utilizarlas muy bien, esperamos poder finalizar todo esta semana.

Gracias a la clase y al desafío pude aprender muchas cosas, como por ejemplo, los niveles de autonomía que hay respecto a automóviles y en que nivel estamos con la tecnología actual, asi como también los tipos de autonomía y el como poder generar que nuestro duckiebot se detenga mediante el uso de tópicos y nodos en ROS.