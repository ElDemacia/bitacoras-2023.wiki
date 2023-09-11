Esta semana lo que se tuvo que hacer es realizar un código para que nuestro duckiebot comenzara a reconocer y procesar imágenes, básicamente nuestro objetivo era programar un detector de patos por color. 

Durante la clase se nos mostraron ejemplos sobre lo realizado años anteriores en el curso, así como también se nos hablo sobre procesamiento de imágenes, la visión computacional sobre esto y sobre deep learning. Se nos definió lo que es una imagen y sus espacios de colores, asi como también las diversas operaciones o acciones que se pueden realizar sobre esto. Toda esta información fue de mucha utilidad para el desafío, puesto que nos permitió comprender mejor lo que es una imagen y el como poder operar en base a esta.

Ya respecto al desafío, lo primero que hicimos fue adentrarnos en el template que se nos brindaba y luego definir sobre que formato de color queríamos trabajar, así que optamos por HSV, por lo tanto, definimos que nuestra imagen de salida estaría en este formato de la siguiente forma:

		image_out = cv2.cvtColor(image, cv2.COLOR_BGR2HSV) 

Luego fuimos a definir los tópicos que recibirían la información y los nodos, para esto simplemente buscamos la carpeta correspondiente gracias a rostopic list y una vez encontrada la colocamos en nuestro template de la siguiente forma:

		self.Sub_Cam = rospy.Subscriber("/duckiebot/camera_node/image/raw", Image, self.procesar_img)
		self.pub_img = rospy.Publisher("/duckiebot/detector", Image, queue_size = 1)

Luego pasamos a definir la mascara, para esto fuimos a buscar el color del pato en formato HSV, una vez encontrado los rangos lo fuimos a colocar en el lower y upper limit, donde las primeras variables de la lista es el color, y la segunda y tercera ya correspone a opacidad y otras cosas.

		lower_limit = np.array([20,140,180])
		upper_limit =np.array([38,255,255])

Una vez ya en esta parte definimos nuestro kernel relacionado a la imagen, asi como tambien el erode y el dilate, esto en un inicio no es tan relevante, sin embargo, después al comenzar a realizar pruebas todo debe de ir siendo cambiado y probado para poder mejorar la toma de imagen del pato.

		kernel = np.ones((4 , 4), np.uint8)
		img_erode = cv2.erode(mask, kernel, iterations=2) #Erosion
		img_dilate = cv2.dilate(img_erode, kernel, iterations=2) #Dilatar

Con esto ya deberíamos de poder identificar al pato, por lo tanto, solo nos queda poder encerrarlo en un rectángulo, una buena parte del código ya esta listo en el template, por lo que nosotros simplemente tuvimos que definir la altura y ancho de este mismo, así como también identificar a que componente refiere cada variable de la función.

		for cnt in contours:
			AREA = cv2.contourArea(cnt)
			if AREA>10: #Filtrar por tamano de blobs
				x,y,w,h = cv2.boundingRect(cnt)
				cv2.rectangle(image, (x,y), (x+w,y+h), (180,105,255), 5)
			else:
				None

notemos que se tiene x+w e y+h ya que se genera un vector que corresponderá al contorno del rectángulo.

Lo mas complejo del desafío fue poder eliminar el ruido y otras cosas que detectaba la camara, esto significo jugar mucho con las iteraciones del erode e ir probando a variar algo el upper y lower limit, es decir, lo que complico más fue que pudiera detectar bien al pato, sin que se detectara otras cosas con el color o saliera "ruido" en la imagen. 

En esta clase aprendí mucho respecto a lo que es una imagen y su procesamiento, asi como también lo que es una mascara, sus operaciones y espacios de colores.
