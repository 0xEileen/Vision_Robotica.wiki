# Práctica de Reconstrucción 3D
## Índice
- [Introducción](#introducción)
- [Preprocesado de las imágenes](#preprocesado-de-las-imágenes)
- [Retroproyección](#retroproyección)
- [Línea Epipolar](#línea-epipolar)
- [Matching](#matching)
- [Nueva retroproyección](#nueva-retroproyección)
- [Triangulación](#triangulación)

---

## Introducción
En esta práctica se aborda la reconstrucción 3D utilizando un par de cámaras en configuración estéreo. El objetivo es utilizar la información capturada por las cámaras para generar un modelo tridimensional del entorno. Se emplearán técnicas de visión estéreo y procesamiento de imágenes para lograr este propósito.
Las cámaras están calibradas, con los parámetros intrínsecos y extrínsecos disponibles. Se utilizará un entorno Python junto con el entorno Unibotics de Jderobot, que encapsula ROS y Gazebo.

## Preprocesado de las Imágenes
Una vez tomadas las imágenes de cada una de las cámaras haciendo uso de la función getImage() proporcionada por la librería HAL, se aplica un filtro bilateral a cada imagen utilizando la función cv2.bilateralFilter() de la librería OpenCV. 
A partir de estas imágenes obtendremos los puntos característicos usando la función cv2.Canny() de openCV. Canny nos devolverá los bordes de la imagen.
La imagen resultante es la siguiente:

![Imagen de bordes](https://github.com/0xEileen/Vision_Robotica/blob/main/bordes.jpg)

Además, también se convierten las imagenes BGR a formato HSV (Matiz, Saturación, Valor) para ser usadas en la búsqueda del punto homólogo posteriormente.

![Imagenes izquierda y derecha en HSV](https://github.com/0xEileen/Vision_Robotica/blob/main/hsv.jpg)


## Retroproyección
Una vez preprocesadas las imágenes, se procede a la etapa de retroproyección. En esta fase, utilizando el API ofrecido por la plataforma, se mapean los puntos de interés identificados (los bordes) en la imagen de la cámara izquierda a coordenadas ópticas y luego, al espacio tridimensional. Obteniendo, así un punto en 3D.

Las funciones ofrecidas que permiten hacer esto son:
- HAL.graficToOptical(point): Este método convierte un punto 2D en píxeles y coordenadas homogéneas (x, y, 1) a un punto 2D en el plano de la imagen también en coordenadas homogéneas.
- HAL.backproject(pointInOpt): Obtiene un punto 2D en el plano de la imagen en coordenadas homogéneas y devuelve un punto 3D en coordenadas homogéneas (x, y, z, 1). El valor de Z siempre es 240 ya que no podemos recuperar el punto exacto al carecer de la información suficiente.

El resultado de esta operación es un punto (no definido) en el espacio. Este punto, junto con el centro óptico de la cámara, unidos, forman el rayo de retroproyección. Será en este rayo donde se encuentre el punto correspondiente en la otra cámara, el cual se buscará a través de la línea epipolar.

## Calcular Línea Epipolar

Para realizar el emparejamiento entre los puntos de interés de ambas imágenes, se calcula la línea epipolar correspondiente a cada punto. La línea epipolar proporciona una restricción geométrica que limita la búsqueda del punto correspondiente en la otra imagen, lo que facilita el proceso de emparejamiento.

## Matching
Una vez calculadas las líneas epipolares, se procede al proceso de matching para encontrar los puntos homólogos en las imágenes estéreo. Esto implica buscar el punto más cercano a lo largo de la línea epipolar en la otra imagen. Se utilizan técnicas de comparación de características y algoritmos de búsqueda eficientes para realizar este emparejamiento de manera precisa y rápida.

## Nueva Retroproyección

Con los puntos homólogos identificados en ambas imágenes, se realiza una nueva retroproyección para refinar la estimación tridimensional de los puntos del entorno. Se utiliza la información de correspondencia entre los puntos de las imágenes estéreo para mejorar la precisión y la robustez del modelo tridimensional generado.

## Triangulación

Finalmente, se lleva a cabo el proceso de triangulación para reconstruir la forma tridimensional del entorno a partir de los puntos estimados en las imágenes estéreo. Se utiliza la información de la posición relativa de las cámaras y la geometría epipolar para calcular las coordenadas tridimensionales de los puntos del entorno. El resultado es un modelo tridimensional que representa fielmente la estructura del entorno capturado por las cámaras.


