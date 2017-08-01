Se realiza el reconocimiento de imágenes en una Raspberry Pi 3, a través de la biblioteca Face recognizer de 
# Programa de reconocimiento de imágenes 
Open CV.
<br> Primero se capturan todas las fotos, segundo, se entrena con la BD de dichas fotos, dejando una para las pruebas, finalmente se realiza el reconocimiento de las imágenes, teniendo como respuesta un porcentaje de reconocimiento.
## Open CV
Open CV es una biblioteca de visión artificial multiplataforma, se centra en el procesamiento de imágenes en tiempo real e incluye implementaciones libres de patentes de los últimos algoritmos de visión computarizada.
<br> Instalación de Open CV en la Raspi [Instalación de OpenCV](https://geekytheory.com/opencv-en-linux)
<br> Más info. [Open CV](http://opencv.org/)
## Face Recognizer
Todos los modelos de reconocimiento facial en OpenCV se derivan de la clase base abstracta FaceRecognizer, esta proporciona un acceso unificado a todos los algoritmos de reconocimiento de cara en OpenCV.
<br> Más info. [Face Recognizer](http://docs.opencv.org/2.4/modules/contrib/doc/facerec/facerec_api.html#)
> Para realizar el proyecto se deben tener conocimientos básicos de python y de la minicomputadora Raspberry pi 3
## Codificación 
1. Se generó la base de datos con las caras de los integrantes del equipo de trabajo (Daniela, Alberto y Brenda) con distintas emociones: (happy, sad, bored, etc).
* La base de datos se integró por tres fotos por tres emociones, una para cada integrante del equipo, las emociones fueron: feliz, triste y aburrido, en formato .jpg. La nomenclatura utilizada para almacenar cada foto fue: 
Sujeto<numero>.<expresión_facial>, por ejemplo Subject01.happy

2. Posteriormente se ejecutó el programa para detectar solo las caras en las imágenes de la base de dato y utilizarlas para entrenar el reconocimiento de caras.
* El reconocimiento de cara se realizó con la librería OpenCv mediante la utilería cascada de Haar localizada en el directorio </data/haarcascades> utilizando <haarcascade_frontalface_default.xml
* Quedando codificado como 
2.1. CascadePath = “haarcascade_frontalface_default.xml”
2.2. FaceCascade = cv2.CascadeClassifier(cascadePath);

* El objeto reconocedor de cara fue realizado con las funciones: <FaceRecognizer.train> para realizar el entrenamiento, <FaceRecognizer.predict> haciendo uso de createEigenFaceRecognizer(), createFisherFaceRecognizer(), así como createLBPHFaceRecognizer() para obtener los patrones binarios de reconocimiento de Rostro.
* Recognizer=cv2.createLBPHFaceRecognizer()
* Mediante <get_images_and_labels> se toma la ruta absoluta de la base de datos de imágenes, mientras que con <CascadeClassifier.detectMultiScale> se detecta los rostros, almacenado el listado de caras, devueltas en cada cara un rectángulo de pixeles.
* Mediante la función <get_images_and_labels> se prepararon las imágenes en el conjunto de entrenamiento
* Haciendo uso de la función <FaceRecognizer.train> en donde se solicita dos parámetros: las imágenes de las caras y las etiquetas asignadas a las mismas, siendo el número asignado al tomar la foto.


3. Finalmente se ejecuta el programa para realizar la prueba de reconocimiento de cara para reconocer las caras para las que fue entrenado.
* Con la función recognizer.train(images, np.array(labels) se añadieron todos los nombres de imagen con la extensión del tipo de emoción por ejemplo .sad en una lista de image_paths, despúes cada imagen de la lista fue leída en formato de escala de grises y es allí donde se detecta la cara.
* Nuevamente con <FaceRecognizer.predict> se asigna mediante la función <nbr_predicted> el nivel de confianza obtenido gracias al valor devuelto de la función <predict_image[imagen correspondiente]> en donde existe una comparación entre el nbr_predicted contra el nbr_actual, la nbr_actual se extrae utilizando el módulo os.
* Finalmente, al ejecutar el programa de pruebas, muestra el número de sujeto, así como el valor de confianza en una escala de 0.0 al 100%, en donde el valor más alto indica el reconocimiento perfecto.

### Captura de fotos 
Para el reconocimiento facial se utilizaron las siguientes librerías en Python:
* Cv2: Módulo de OpenCV que contiene las funciones para detección y reconocimiento de rostros.
* Os: Módulo para manipular nombres de imagen y directorio.
* Image: Utilizado para lectura en escala de grises.
* Numpy: Las imágenes son almacenadas en matrices numpy.
### Código completo para reconocimiento de rostros
La BD para este proyecto fueron realizadas por los autores del mismo: AC, EDMC, BPC. 
<br> Cada persona debe tomarse varias fotos con diferentes expresiones, si se tienen varias expresiones el porcentaje de reconocimiento será mayor que con una BD de pocas expresiones. 
<br>En el código se solicita el nombre y el tipo de expresión (extensión), ambos datos se concatenan con un ".jpg" que será el nombre con el que se guardará la foto.
> Para reconocer correctamente el rostro la persona debe estar totalmente de frente a la cámara de la Raspi, de lo contrario puede no reconocer bien la cara y no asignarle ningún dato a la matriz que se generará.

`````
# Librerias necesarias para la captura y reconocimiento de rostro
import picamera
from datetime import datetime
import numpy as np
import cv2
import pylab

camara = picamera.PiCamera()
nombre = raw_input("Ingresa nombre de usuario: ")
extension = raw_input("Ingrese tipo de expresión: ")
camara.capture(nombre + "-" + extension+ ".jpg")
camara.close())

# Llamado de archivo haarcascades (reconocimiento)
face_cascade = cv2.CascadeClassifier("/home/pi/Downloads/opencv-3.2.0/data/haarcascades/haarcascade_frontalface_default.xml")
ruta = "/home/pi/comades/python/"+str(hora+".jpg")
foto = cv2.imread(ruta)

# Se reconoce la cara ajustándose a un rectángulo paara luego guardarla
gris = cv2.cvtColor(foto,cv2.COLOR_BGR2GRAY)	
faces = face_cascade.detectMultiScale(gris,1.3,5)
print faces # Se realiza la impresión para verificar que se esta capturando bien la foto. 
            # Si sale vacío es porque se está capturando mal la foto
for (x,y,w,h) in faces:
        print ('La matriz de la foto es != null') # Verificación de matriz con contenido de datos
        cv2.rectangle(foto,(x,y),(x+w,y+h),(255,0,0),2)
        rol_gray = gris[y:y+h,x:x+w]
        cv2.imwrite("/home/pi/comades/python/Fotos_Comparacion/pruebaCara.jpg",rol_gray)                
	rol_color = foto[y:y+h,x:x+w]
        print "Foto tomada"


`````
Al terminar las capturas se ejecuta el siguiente código para renombrar las extensiones y poder llamar correctamente las fotos en el entrenamiento.
``````
import os
ruta= "/home/pi/comades/python/Reconocimiento/Fotos"
c=0

for fn in os.listdir(ruta):
        if fn[-4:] == ".jpg":
                nombre=fn[0:-4:]
                os.rename(ruta + os.path.sep + fn, ruta + os.path.sep + nombre)
                c=c+1
print "Archivos renombrados"
print c

``````
Ejemplo de capturas tomadas para el proyecto
<br>
![Extensión Happy](https://github.com/DanielaMerchan/ReconocimientoFacial/blob/master/subject01.jpg)
<br>
![Extensión Boring](https://github.com/DanielaMerchan/ReconocimientoFacial/blob/master/subject02.jpg)
<br>
![Extensión Sad](https://github.com/DanielaMerchan/ReconocimientoFacial/blob/master/subject03.jpg)
### Entrenamiento con base de datos 
> Se utilizó como guía la BD encontrada en el siguiente enlace:
[Reconocimiento facial usando Python y Open CV](http://hanzratech.in/2015/02/03/face-recognition-using-opencv.html)
Luego de ejecutar varias veces el código anterior para las capturas de fotos y tener una BD de fotos con mínimo 5 expresiones (triste, enojado, feliz, aburrido, sorprendido, entre otros) se realiza el entrenamiento.
 
`````
#!/usr/bin/python

# Import the required modules
import cv2, os
import numpy as np
from PIL import Image

# For face detection we will use the Haar Cascade provided by OpenCV.
cascadePath = "haarcascade_frontalface_default.xml"
faceCascade = cv2.CascadeClassifier(cascadePath)

# For face recognition we will the the LBPH Face Recognizer 
recognizer = cv2.createLBPHFaceRecognizer()

def get_images_and_labels(path):
    # Append all the absolute image paths in a list image_paths
    # We will not read the image with the .sad extension in the training set
    # Rather, we will use them to test our accuracy of the training
    image_paths = [os.path.join(path, f) for f in os.listdir(path) if not f.endswith('.happy')]
    # images will contains face images
    images = []
    # labels will contains the label that is assigned to the image
    labels = []
    for image_path in image_paths:
        # Read the image and convert to grayscale
        image_pil = Image.open(image_path).convert('L')
        # Convert the image format into numpy array
        image = np.array(image_pil, 'uint8')
        # Get the label of the image
        nbr = int(os.path.split(image_path)[1].split(".")[0].replace("subject", ""))
        # Detect the face in the image
        faces = faceCascade.detectMultiScale(image)
        # If face is detected, append the face to images and the label to labels
        for (x, y, w, h) in faces:
            images.append(image[y: y + h, x: x + w])
            labels.append(nbr)
            cv2.imshow("Adding faces to traning set...", image[y: y + h, x: x + w])
            cv2.waitKey(50)
    # return the images list and labels list
    return images, labels

# Path to the Yale Dataset
path = './Fotos'
# Call the get_images_and_labels function and get the face images and the 
# corresponding labels
images, labels = get_images_and_labels(path)
cv2.destroyAllWindows()

# Perform the tranining
recognizer.train(images, np.array(labels))

`````
### Test de reconocimiento
Siguiendo con el programa, se tiene la segunda parte: las pruebas en las que se verifica el % de reconocimiento del rostro. 
``````
# Append the images with the extension .sad into image_paths
image_paths = [os.path.join(path, f) for f in os.listdir(path) if f.endswith('.happy')]
for image_path in image_paths:
    predict_image_pil = Image.open(image_path).convert('L')
    predict_image = np.array(predict_image_pil, 'uint8')
    faces = faceCascade.detectMultiScale(predict_image)
    for (x, y, w, h) in faces:
        nbr_predicted, conf = recognizer.predict(predict_image[y: y + h, x: x + w])
        nbr_actual = int(os.path.split(image_path)[1].split(".")[0].replace("subject", ""))
        if nbr_actual == nbr_predicted:
            print "{} es correctamente reconococido con una precisión de: {}".format(nbr_actual, (100-conf))
        else:
            print "{} no es correctamente reconocido {}".format(nbr_actual, nbr_predicted)
        cv2.imshow("Recognizing Face", predict_image[y: y + h, x: x + w])
        cv2.waitKey(1000)

``````
