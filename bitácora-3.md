Esta semana lo que se tuvo que hacer fue comenzar a realizar el código para que pueda controlarse el duckiebot a través de un control de Xbox, para esto tuvimos que hacer uso de nuestros aprendizajes respecto a nodos y tópicos en ROS. 

Durante la clase se nos enseñó un poco de más sobre tópicos y nodos, el como hacer que un nodo realice una publicación y que se suscriba a un tópico, en este caso, se formulaba un nodo que debía de suscribirse en el joystick para poder visualizar los botones que se apretaban, y a su vez, que fuera publicando en las ruedas para que de esta forma comenzara a moverse el duckiebot.

En esta actividad lo que más nos complico fue encontrar bien quien era el tópico que debía recibir correctamente el mensaje del nodo, pero luego de encontrarlo solo nos quedo configurar el control. Para hacer que nuestro duckiebot se moviera tuvimos que pensar el como queríamos que lo hiciera, es decir, con que botones o de que forma se movería respecto al control. Lo que pensamos fue en hacerlo parecido a los controles para mover los autos en el juego gta. Luego, para pasar este tipo de movimiento al control lo que hicimos fue leer la publicación del nodo perteneciente al control, de esta forma, identificamos que botón era cada uno, en el código colocamos en el x el análogo del joystick y el z, z1 como el RT y LT respectivamente, quedando algo como:

        x = msg.axes[0]
        z = (1 - msg.axes[5])/2 #boton RT
        z2 = (1 - msg.axes[2])/2 #boton LT

el z y z2 tienen esta forma ya que decidimos hacerlo de forma que el auto tuviera una velocidad respecto a como se aprieta el gatillo del RT Y LT, es decir, mientras mas fuerte apretaras al RT, mas rápido iría el auto, y con el LT es lo mismo puesto que tiene la misma idea.

Así, el movimiento quedo definido por:

        self.twist.omega = -x * 10
        self.twist.v = z - z2

el x esta multiplicado por 10 para hacer que el giro no sea muy brusco, por otro lado, la velocidad es la resta de los RT y LT, como cada botón lanza un numero entre 1 y -1, el código podría detectar cuando queremos avanzar y cuando queremos retroceder según la resta al apretar cada botón.

Fue bastante útil lo visto en clases para poder comprender el como configurar y utilizar un tópico y un nodo, así como también el como suscribirse y publicar.

Aprendí bastante respecto a la función y utilidad de un nodo y un tópico, así como también pude observar un poco más de código de ROS para configurar estos mismos, además de las publicaciones y suscripciones.