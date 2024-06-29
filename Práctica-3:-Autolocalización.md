# Práctica de Autolocalización 3D
## Índice
- [Introducción](#introducción)
- [Calibración](#Calibración)
- [Detección de AprilTags](#AprilTags)
- [Detección de ArUco](#Aruco)
- [Problema PnP](#Problema-PnP)
- [Visualización de resultados](#VR)
- [Ejecución](#Ejecución)
- [Resultado](#Resultado)

---

## Introducción
La práctica aborda el desafío de la autolocalización en entornos dinámicos, proponiendo una solución que emplea la cámara de dispositivos móviles en conjunto con balizas AprilTag y ArUco. Esta práctica se desarrollará para ambas balizas. La autolocalización, esencial para la navegación autónoma de robots, se convierte en un objetivo crucial en diversas aplicaciones. En este contexto, nos enfocaremos en el problema del Perspective-n-Point, donde se busca estimar la posición y orientación de la cámara a partir de puntos de referencia tridimensionales conocidos.

Este problema se descompone en dos etapas. La primera se enfoca en la calibración de la cámara, mientras que la segunda está orientada a la detección de la baliza y localización de la posición de la cámara.

Para la calibración se hará uso de la plantilla de tablero de ajedrez de tamaño de (9x6) mostrada acontinuación.
Las balizas AprilTags empleadas son, concretamente, de la familia tag36h11.

![](https://github.com/0xEileen/Vision_Robotica/blob/main/Autolocalisation/AprilTags.png)

La siguiente imagen muestra cómo son las balizas ArUco.

![](https://github.com/0xEileen/Vision_Robotica/blob/main/Autolocalisation/Aruco%20Template.png)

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

## Detección de AprilTags <a name="AprilTags"></a>
Para detectar etiquetas AprilTag se ha utilizado la librería `robotpy_apriltag`. 

Primero, se inicializan el detector y el estimador de AprilTag utilizando las funciones `AprilTagDetector()` y `AprilTagPoseEstimator()`. 

Luego, se utiliza la función `detect(gray)` para detectar las etiquetas AprilTag en una imagen en escala de grises. 

Posteriormente, se procesan las etiquetas detectadas utilizando la función `process_apriltag(estimator, tag)`, que calcula su ID, pose, centro y esquinas. Este proceso se repite para cada etiqueta detectada en la imagen. 

Finalmente, se dibujan las etiquetas detectadas en la imagen original.

![](https://github.com/0xEileen/Vision_Robotica/blob/main/Autolocalisation/TagDetection.png)

## Detección de ArUco <a name="Aruco"></a>
Para detectar las etiquetas ArUco se utiliza la librería `aruco` de `OpenCV`. 

Primero, se convierte la imagen de entrada a escala de grises utilizando `cv2.cvtColor()`. 

Luego se inicializa el diccionario de ArUco, `aruco.DICT_6X6_50` en este caso, y los parámetros del detector. El diccionario define el tipo de marcadores ArUco que se utilizarán y sus configuraciones predefinidas, mientras que los parámetros del detector permiten ajustar diferentes aspectos del proceso de detección, como la precisión o el tamaño mínimo de los marcadores. 

Después, se llama a la función `aruco.detectMarkers()` para identificar las etiquetas ArUco en la imagen. Esta función devuelve las esquinas de las etiquetas detectadas y sus identificadores. Si se encuentran etiquetas, se dibujan en la imagen original utilizando la función `aruco.drawDetectedMarkers()`. 

Finalmente, la función `detectAruco()` devuelve el frame con las etiquetas detectadas dibujadas, los IDs de las etiquetas detectadas y las esquinas de las etiquetas detectadas, lo que permite su posterior procesamiento o análisis.

![](https://github.com/0xEileen/Vision_Robotica/blob/main/Autolocalisation/Aruco.png)

## Problema PnP V2 (extraordinaria) <a name="Problema-PnP"></a>
El problema PnP (Perspective-n-Point or Pose from N Points) se resuelve utilizando la función `cv2.solvePnP`. Esta función calcula la pose tridimensional de un objeto a partir de un conjunto de puntos 2D en una imagen y sus correspondientes puntos 3D en el mundo real. 

Primero, se definen los puntos 3D del objeto en el mundo real. 
- Puede hacerse tomando la esquina superior izquierda como punto de referencia:
```python
[[0, 0, 0],      # Esquina superior izquierda
[0, size, 0],    # Esquina superior derecha
[size, size, 0], # Esquina inferior derecha
[size, 0, 0]]    # Esquina inferior izquierda
```
- O tomando en centro como punto de referencia:
```python
[(-size/2, size/2, 0),  # Esquina superior izquierda
(size/2, size/2, 0),    # Esquina superior derecha
(size/2, -size/2, 0),   # Esquina inferior derecha
(-size/2, -size/2, 0),] # Esquina inferior izquierda
```
La variable `size` hace referencia al tamaño de la baliza en milímetros.

Luego, se extraen los puntos 2D correspondientes de la imagen capturada por la cámara. 
- La función de detección de arUco devuelve las esquinas en sentido horario, empezando por la esquina superior izquierda. 
- La función de detección de AprilTag devuelve las esquinas en sentido antihorario, empezando por la esquina inferior izquierda.

Estos puntos se pasan como entrada a la función `cv2.solvePnP`, junto con la matriz de la cámara, los coeficientes de distorsión y otros parámetros opcionales. La flag `cv2.SOLVEPNP_IPPE` se utiliza para especificar el método de Estimación Iterativa de Posición de Puntos (IPPE) como estrategia para resolver el PnP.

La función `cv2.solvePnP` utiliza un algoritmo iterativo para calcular la orientación y la posición del objeto en el espacio tridimensional. Devuelve un valor booleano que indica si se pudo encontrar la solución y, de ser así, los vectores de rotación (`rvec`) y traslación (`tvec`) que describen la orientación y la posición del objeto en relación con la cámara, respectivamente.
Para mejorar la precisión de la solución, estos resultados se refinan utilizando el método de Levenberg-Marquardt a través de la función `cv2.solvePnPRefineLM`, utilizando los vectores de rotación y traslación calculados anteriormente como estimaciones iniciales.

Estos vectores de rotación y traslación se pueden utilizar posteriormente para dibujar ejes de coordenadas en la imagen y visualizar la posición del objeto en el espacio tridimensional. Para ello, se hará uso de la función `cv2.drawFrameAxes` de la librería `OpenCV`.

Para las balizas Apriltag.

![Apriltag Ejes 2](https://github.com/0xEileen/Vision_Robotica/assets/91894754/b48fb19d-4ac8-4167-a522-ac64dd59970c)

Y para las balizas ArUco.

![](https://github.com/0xEileen/Vision_Robotica/blob/main/Autolocalisation/ArucoEjes.png)


Un detalle a notar es que, al dibujar los ejes en las balizas, se ha elegido la esquina superior izquierda como punto de referencia para las balizas AprilTag y ArUco.

Otro detalle que salta a la vista es que, cuando la función solvePnP resuelve el problema PnP, genera dos posibles soluciones simétricas: una con el eje Z apuntando hacia arriba (indicando que la cámara está por encima del objeto) y otra con el eje Z hacia abajo (indicando que la cámara está debajo del objeto). La función no puede determinar automáticamente cuál de estas soluciones es la correcta, ya que ambas son igualmente válidas. 

En este caso, para ambas balizas, ha devuelto la solución correcta con el eje Z hacia arriba.

A partir de los vectores de rotación (`rvec`) y traslación (`tvec`) se obtiene el centro óptico de la cámara en el escenario:
```
C = - R.T @ t
```

## Visualización de resultados V2 (extraordinaria) <a name="VR"></a>
Para visualizar los resultados, se crea una representación 3D que muestra la posición de la cámara en relación con un sistema de referencia, así como la trayectoria seguida por la cámara.

Primero, se dibuja una pirámide amarilla desde el centro de la cámara, representando su posición en el espacio. Esto se hace mediante una función que genera los puntos de un cuadrado alrededor del centro de la cámara y luego dibuja líneas entre estos puntos para formar la pirámide.

Además, se traza una línea azul que va desde el centro de la cámara y apunta al centro de los ejes del sistema de referencia. Esto se logra calculando la posición del centro de la cámara en el espacio 3D y trazando una línea entre este punto y un punto auxiliar, que se calcula moviendo el centro de la cámara hacia adelante en la dirección del eje Z. Si el centro de la cámara y sus ejes están bien construidos, el eje Z apuntará al centro del sistema, o sea, a la baliza.

Para representar la trayectoria de la cámara, se crea una estela azul que une las diferentes posiciones por donde ha pasado la cámara.

Para las balizas Apriltag.

![AprilPiramide4](https://github.com/0xEileen/Vision_Robotica/assets/91894754/4f2a53e4-b6fb-4639-9cda-e2bee5100988)


Y para las balizas ArUco.

![](https://github.com/0xEileen/Vision_Robotica/blob/main/Autolocalisation/ArucoPiramide.png)

## Ejecución V2 (extraordinaria) <a name="Ejecución"></a>
La comunicación con la cámara del móvil se ha hecho a través de una aplicación llamada _Droidcam_. 
Esta proporciona una url (dirección ip + puerto) que se ha de pasar al programa.
También se ha de decir si se trata de una baliza ArUco ('aruco') o AprilTag ('apriltag').
Esta información se pasa siguiendo el comando:
```
python path/to/autolocalizacion.py --url <http://IP:port/video> --mode <'marker_name'>
```
Para salir del programa usamos las teclas Esc o 'q'.

La tecla 'c' (capture) se usa para tomar fotos.

- Para la etapa de calibración, será necesario tomar al menos 8 fotos de la plantilla de calibración presionando la tecla 'c'.
- Una vez obtenidos los parámetros de calibrado, ya se pueden mostrar las balizas al algoritmo para su reconocimiento.
- Se mostrará por pantalla un gráfico 3D con la posición de la cámara en todo momento.

## Resultado V2 (extraordinaria) <a name="Resultado"></a>
- El vídeo correspondiente a el resultado de la detección de balizas AprilTag se encuentra en el siguiente enlace: [vídeo 1](https://urjc-my.sharepoint.com/:v:/g/personal/irene_garciar_urjc_es/ESpOdMBUBsFBt7Kbe50baZABVbC6B-vFj7hGrv7BEPtfgw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=cjrBlR), [vídeo 2](https://urjc-my.sharepoint.com/:v:/g/personal/irene_garciar_urjc_es/EQt5qDidxY5Jlkmud7fX968BT4PtWiahxoQj5d-JSyok1Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=kLeMdt).
- El vídeo correspondiente a el resultado de la detección de balizas ArUco se encuentra en el siguiente [enlace](https://urjc-my.sharepoint.com/:v:/g/personal/irene_garciar_urjc_es/EcGLelj4ehNItZj58EUNSpsBx7LaO1vnqOvlBT8spHJr8g?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=qP7Q6w).