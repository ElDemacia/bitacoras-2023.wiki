Esta semana nos centramos en terminar el desafío de la semana anterior que no pudimos finalizar. Lo que no nos dejo finalizar nuestro desafío anterior es que nuestro duckiebot no recibía realmente el cálculo de la distancia para frenar, lo que tuvimos que hacer para arreglarlo es simplemente agregar "data." antes del dato de la distancia, de esta forma si se podía extraer el número de la distancia. 

Ya en el desafío de esta semana, el cual consistía en realizar el detector de patos por medio de machine learning, para esto se nos proporcionaba un template, el cual realizaba un reconocimiento de imágenes mediante el método de cascada. En primer lugar definimos a quien se suscribiria, donde publicaría y mediante la libreria de opencv definimos el archivo donde procesa el método de cascada, quedando algo como lo siguiente:

		self.sub = rospy.Subscriber("/duckiebot/camera_node/image/raw", Image, self.callback)
		self.detector = cv2.CascadeClassifier("cascade3_LBP.xml")
		self.pub = rospy.Publisher("/duckiebot/detectado", Image, queue_size=10)

Se suscribe a la cámara y publica en el nodo "detectado" el cual se encarga de detectar al pato.

Luego pasamos la imagen a grises para seguir con el proceso

		image_gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

		dets = self.detector.detectMultiScale(image_gray, 1.3 , 10)


En dets se detecta al pato, para luego pasar a un for que dice por cada pato detectado generar un rectángulo en cada uno.

		for patos in dets:
			x,y,w,h=patos
			area = 2000 
			if w*h>area:
				cv2.rectangle(image, (x,y), (x+w,y+h), (0,0,255), 2)



Los conceptos vistos en clases fueron muy útiles, pues nos permitió tener una introducción a lo que es el machine learning y sus funciones.

Lo mas complejo del desafío fue identificar a quien se suscribía y publicaba, siento que nos falta comprender mejor todo lo relacionado a esto, pero pudimos identificarlo igualmente.

En conclusión, gracias al desafío y lo visto en clases pudimos comprender un poco de machine learning y el procesamiento de imágenes por cascada.