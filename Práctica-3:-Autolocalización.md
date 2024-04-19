# Práctica de Autolocalización 3D
## Índice
- [Introducción](#introducción)
- [Calibración](#Calibración)
- [Detección de AprilTags](#Detección)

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

Finalmente, se obtienen los parámetros de calibración, como la nueva matriz de la cámara (`K`), los coeficientes de distorsión (`dist_coeffs`) y el error de reproyección RMS. Estos parámetros se utilizan posteriormente para corregir la distorsión en las imágenes capturadas por la cámara.

## Detección de AprilTags <a=Detección>
