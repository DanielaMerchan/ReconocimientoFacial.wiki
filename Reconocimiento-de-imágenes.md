Se realiza el reconocimiento de imágenes en una Raspberry Pi 3, a través de la biblioteca Face recognizer de Open CV.
<br> Primero se capturan todas las fotos, segundo, se entrena con la BD de dichas fotos, dejando una para las pruebas, finalmente se realiza el reconocimiento de las imágenes, teniendo como respuesta un porcentaje de reconocimiento.
# Open CV
Open CV es una biblioteca de visión artificial multiplataforma, se centra en el procesamiento de imágenes en tiempo real e incluye implementaciones libres de patentes de los últimos algoritmos de visión computarizada.
<br> Más info. [Open CV](http://opencv.org/)
# Face Recognizer
Todos los modelos de reconocimiento facial en OpenCV se derivan de la clase base abstracta FaceRecognizer, esta proporciona un acceso unificado a todos los algoritmos de reconocimiento de cara en OpenCV.
<br> Más info. [Face Recognizer](http://docs.opencv.org/2.4/modules/contrib/doc/facerec/facerec_api.html#)
> Para realizar el proyecto se deben tener conocimientos básicos de python y de la minicomputadora Raspberry pi 3
# Programa de reconocimiento de imágenes 
### Captura de fotos 
Para el reconocimiento facial se utilizaron las siguientes librerías en Python:
* Cv2: Módulo de OpenCV que contiene las funciones para detección y reconocimiento de rostros.
* Os: Módulo para manipular nombres de imagen y directorio.
* Image: Utilizado para lectura en escala de grises.
* Numpy: Las imágenes son almacenadas en matrices numpy.
** Código para la captura de foto
´´´´
import picamera
from datetime import datetime
import numpy as np
import cv2
import pylab

hora = datetime.now().strftime('%H:%M:%S.%f')[:-3]
camara = picamera.PiCamera()
camara.capture(hora + ".jpg")
camara.close()
´´´´
### Entrenamiento con base de datos 
bla bla bla 
### Test de reconocimiento 
bla bla bla
## Conclusión
bla bla bla