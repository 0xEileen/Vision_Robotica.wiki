# Práctica de Autolocalización 3D
## Índice
- [Introducción](#introducción)
- [Calibración](#Calibración)
- [Detección de AprilTags](#Detección)
- [Problema PnP](#Problema-PnP)
- [Ejecución](#Ejecución)

---

## Introducción
La práctica aborda el desafío de la autolocalización en entornos dinámicos, proponiendo una solución que emplea la cámara de dispositivos móviles en conjunto con balizas AprilTag. La autolocalización, esencial para la navegación autónoma de robots, se convierte en un objetivo crucial en diversas aplicaciones. En este contexto, nos enfocaremos en el problema del Perspective-n-Point, donde se busca estimar la posición y orientación de la cámara a partir de puntos de referencia tridimensionales conocidos.

Este problema se descompone en dos etapas. La primera se enfoca en la calibración de la cámara, mientras que la segunda está orientada a la detección de la baliza y localización de la posición de la cámara.

Para la calibración se hará uso de la plantilla de tablero de ajedrez de tamaño de (9x6) mostrada acontinuación.
Las balizas empleadas son AprilTags, concretamente de la familia tag36h11.

![](https://github.com/0xEileen/Vision_Robotica/blob/main/Autolocalisation/AprilTags.png)

## Calibración
Para abordar el desafío de la autolocalización, el primer paso crítico implica la calibración precisa de la cámara, permitiendo la asociación adecuada entre puntos del espacio tridimensional y píxeles en la imagen capturada. En este sentido, nos basamos en los fundamentos proporcionados por _José Buenaposada_ en el contexto del curso de _Visión Tridimensional_. Además, se ha realizado la adquisición de un conjunto de 8 imágenes de una plantilla de calibración desde múltiples posiciones y ángulos, asegurando una representación exhaustiva de las diferentes perspectivas. La utilización de un conjunto más amplio de tomas mejorará la calibración y disminuirá el error RMS. Sin embargo, se ha comprobado experimentalmente que con solo 8 tomas ya se consigue un RMS menor a 1.

![](https://github.com/0xEileen/Vision_Robotica/blob/main/Autolocalisation/plantilla.png)

El proceso de calibración implica los siguientes pasos:

1. **Generación de puntos de objeto:** Se generan puntos de objeto en un sistema de coordenadas tridimensional que representan las esquinas del patrón de tablero de ajedrez. Estos puntos se utilizan como referencia para la calibración de la cámara.

2. **Detección de esquinas del tablero de ajedrez:** Se detectan las esquinas del tablero de ajedrez en las imágenes capturadas utilizando la función `cv2.findChessboardCorners()`. Este paso identifica las esquinas del tablero de ajedrez en cada imagen.

3. **Refinamiento de esquinas:** Las esquinas detectadas se refinan para mejorar la precisión utilizando `cv2.cornerSubPix()`.

4. **Estimación de parámetros de calibración:** Se utiliza la función `cv2.calibrateCamera()` para estimar los parámetros de calibración de la cámara, como la matriz de la cámara (`K`) y los coeficientes de distorsión, utilizando los puntos de objeto y las esquinas detectadas en las imágenes.

5. **Optimización de la nueva matriz de cámara:** Se obtiene una nueva matriz de cámara optimizada y una región de interés utilizando `cv2.getOptimalNewCameraMatrix()`.

Finalmente, se obtienen los parámetros de calibración, como la nueva matriz de la cámara (`K`), los coeficientes de distorsión y el error de reproyección RMS. Estos parámetros se utilizan posteriormente para corregir la distorsión en las imágenes capturadas por la cámara.

![](https://github.com/0xEileen/Vision_Robotica/blob/main/Autolocalisation/Corners.png)

## Detección de AprilTags <a name="Detección"></a>
Para detectar etiquetas AprilTag se ha utilizado la librería `robotpy_apriltag`. 

Primero, se inicializan el detector y el estimador de AprilTag utilizando las funciones `AprilTagDetector()` y `AprilTagPoseEstimator()`. 

Luego, se utiliza la función `detect(gray)` para detectar las etiquetas AprilTag en una imagen en escala de grises. 

Posteriormente, se procesan las etiquetas detectadas utilizando la función `process_apriltag(estimator, tag)`, que calcula su ID, pose, centro y esquinas. Este proceso se repite para cada etiqueta detectada en la imagen. 

Finalmente, se dibujan las etiquetas detectadas en la imagen original.

![](https://github.com/0xEileen/Vision_Robotica/blob/main/Autolocalisation/TagDetection.png)

## Problema PnP
El problema PnP (Perspective-n-Point or Pose from N Points) se resuelve utilizando la función `cv2.solvePnP`. Esta función calcula la pose tridimensional de un objeto a partir de un conjunto de puntos 2D en una imagen y sus correspondientes puntos 3D en el mundo real. 

Primero, se definen los puntos 3D del objeto en el mundo real y se extraen los puntos 2D correspondientes de la imagen capturada por la cámara. Estos puntos se pasan como entrada a la función `cv2.solvePnP`, junto con la matriz de la cámara, los coeficientes de distorsión y otros parámetros opcionales.

La función `cv2.solvePnP` utiliza un algoritmo iterativo para calcular la orientación y la posición del objeto en el espacio tridimensional. Devuelve un valor booleano que indica si se pudo encontrar la solución y, de ser así, los vectores de rotación (`rvec`) y traslación (`tvec`) que describen la orientación y la posición del objeto en relación con la cámara, respectivamente.

Estos vectores de rotación y traslación se pueden utilizar posteriormente para dibujar ejes de coordenadas en la imagen y visualizar la posición del objeto en el espacio tridimensional.





A partir de los vectores de rotación (`rvec`) y traslación (`tvec`) se obtiene el centro óptico de la cámara en el escenario:
```
C = - R.T @ t
```

## Ejecución
La comunicación con la cámara del móvil se ha hecho a través de una aplicación llamada _Droidcam_. 
Esta proporciona una url (dirección ip + puerto) que se ha de pasar al programa siguiendo el comando:
```
python path/to/autolocalizacion.py --url <http://IP:port/video>
```
Para salir del programa usamos las teclas Esc o 'q'.

La tecla 'c' (capture) se usa para tomar fotos.

- Para la etapa de calibración, será necesario tomar al menos 8 fotos de la plantilla de calibración presionando la tecla 'c'.
- Una vez obtenidos los parámetros de calibrado, ya se pueden mostrar las balizas al algoritmo para su reconocimiento.
- Se mostrará por pantalla un gráfico 3D con la posición de la cámara en todo momento.

![](https://github.com/0xEileen/Vision_Robotica/blob/main/Autolocalisation/Figure_4.png)