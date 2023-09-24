Esta semana se nos presentaron los siguientes desafíos:
 
1- Estimar la distancia del robot al objeto detectado

2- Mejorar el detector para otro (2+) tipo de objetos (o colores)

3- Calibrar la cámara del robot

Al respecto logramos realizar solo los primeros dos. Para primero lograr estimar la distancia del objeto lo que hicimos fue, dentro del mismo template utilizado la semana pasada, generar un tópico que fuera informando la distancia a la que se encontraba este mismo, ¿por que utilizamos este mismo código? pues nuestro objetivo es saber la distancia desde un pato al robot, y por lo observado en las capacitaciones debemos de saber la altura virtual de este pato, a su vez, nuestro robot en este código es capaz de reconocer la altura del pato a través de la imagen, por lo tanto, podemos reutilizar este código para poder hacer uso del reconocimiento de la altura del objeto.
Luego generamos un tópico que llamamos "distancia" el cual proporcionaría la información de la distancia al objeto, hicimos pruebas luego haciendo un echo del mismo.

Para esta parte de la distancia nos fue muy útil lo visto en clases, pues nos proporcionaba ya la fórmula para poder estimar nuestro cálculo, a su vez, nos permitió comprender más como funcionan las cámaras y su posicionamiento en el espacio a través de vectores.

Ahora, para el desafío número 2 lo que hicimos fue nuevamente reutilizar el código anterior, puesto que con este nuestro robot detectaba el pato a través de su color. En este contexto, simplemente lo que hicimos fue elegir otro objeto al que nuestro pato debería reconocer, una vez seleccionado buscamos su color en HSV, para esto como no teníamos muy claro el color, nos complicamos un poco mas y le sacamos una fotografía a través del duckiebot al objeto, luego esta imagen la colocamos en un editor de imágenes, para así poder obtener directamente su color. 
Una vez obtenido el color del objeto fuimos a nuestro código y agregamos otro lower_limit y upper_limit, y todo lo demás también lo duplicamos para poder detectar este nuevo objeto, es decir, básicamente copiamos el código y le cambiamos el nombre a las variables para poder diferenciar el pato de este nuevo objeto (obviamente con diferente color), de esta forma el duckiebot pudo reconocer ambos objetos puestos a la cámara, así como también diferenciarlos.

Lastimamente no logramos calibrar nuestra cámara, esperamos poder hacerlo la próxima clase. Al respecto, creo que no nos dio el tiempo debido a que demoramos muchos en comenzar y pensar bien como realizar el desafío, puesto que estamos aprendiendo y vamos a nuestro tiempo.

Lo más complejo de este desafío, a mi parecer, fue poder hacer que nuestro duckiebot diferenciara los objetos, esto porque cometimos un par de errores y muchas veces detectaba los objetos como iguales, entre otras cosas.

Finalmente, al finalizar la clase pude aprender respecto a como hacer que un robot pueda realizar una aproximación respecto a la distancia de un objeto con la cámara, así como también el funcionamiento de estas mismas, así como también, el funcionamiento de una calibración y su finalidad, así como también su importancia.