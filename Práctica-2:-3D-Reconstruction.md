# Práctica de Reconstrucción 3D
## Índice
- [Introducción](#introducción)
- [Preprocesado de las imágenes](#preprocesado-de-las-imágenes)
- [Retroproyección](#retroproyección)
- [Línea Epipolar](#línea-epipolar)
- [Matching](#matching)
- [Triangulación](#triangulación)
- [Resultado](#resultado)

---

## Introducción
En esta práctica se aborda la reconstrucción 3D utilizando un par de cámaras en configuración estéreo. El objetivo es utilizar la información capturada por las cámaras para generar un modelo tridimensional del entorno. Se emplearán técnicas de visión estéreo y procesamiento de imágenes para lograr este propósito.
Las cámaras están calibradas, con los parámetros intrínsecos y extrínsecos disponibles. Se utilizará un entorno Python junto con el entorno Unibotics de Jderobot, que encapsula ROS y Gazebo.

## Preprocesado de las Imágenes
Una vez tomadas las imágenes de cada una de las cámaras haciendo uso de la función getImage() proporcionada por la librería HAL, se aplica un filtro bilateral a cada imagen utilizando la función cv2.bilateralFilter() de la librería OpenCV. 
A partir de estas imágenes obtendremos los puntos característicos usando la función cv2.Canny() de openCV. Canny nos devolverá los bordes de la imagen.
La imagen resultante es la siguiente:

![Imagen de bordes](https://github.com/0xEileen/Vision_Robotica/blob/main/3Dreconstruction/bordes.jpg)

Además, también se convierten las imagenes BGR a formato HSV (Matiz, Saturación, Valor) para ser usadas en la búsqueda del punto homólogo posteriormente.

![Imagenes izquierda y derecha en HSV](https://github.com/0xEileen/Vision_Robotica/blob/main/3Dreconstruction/hsv.jpg)


## Retroproyección
Una vez preprocesadas las imágenes, se procede a la etapa de retroproyección. En esta fase, utilizando el API ofrecido por la plataforma, se mapean los puntos de interés identificados (los bordes) en la imagen de la cámara izquierda a coordenadas ópticas y luego, al espacio tridimensional. Obteniendo, así un punto en 3D.

Las funciones ofrecidas que permiten hacer esto son:
- **HAL.graficToOptical(point)**: Este método convierte un punto 2D en píxeles y coordenadas homogéneas (x, y, 1) a un punto 2D en el plano de la imagen también en coordenadas homogéneas.
- **HAL.backproject(pointInOpt)**: Obtiene un punto 2D en el plano de la imagen en coordenadas homogéneas y devuelve un punto 3D en coordenadas homogéneas (x, y, z, 1). El valor de Z siempre es 240 ya que no podemos recuperar el punto exacto al carecer de la información suficiente.

El resultado de esta operación es un punto en el espacio. Este punto, junto con el centro óptico de la cámara, forman el rayo de retroproyección. Será en este rayo donde se encuentre el punto correspondiente (homólogo) en la otra cámara, el cual se buscará a través de la línea epipolar.

## Línea Epipolar
Para realizar el emparejamiento entre los puntos de interés de ambas imágenes, se calcula la línea epipolar correspondiente a cada punto. La línea epipolar proporciona una restricción geométrica que limita la búsqueda del punto correspondiente en la otra imagen, lo que facilita el proceso de emparejamiento.

La línea epipolar es la proyección del rayo de proyección desde un punto en una de las cámaras (la cámara izquierda en este caso) en la otra cámara (cámara derecha). Dado que proyectar una línea es difícil, para calcular la línea epipolar se hace uso del punto de interés 3D calculado anteriormente y del centro óptico de la cámara izquierda. Ya que para calcular una línea, todo lo que se necesita son 2 puntos. Además, el centro óptico de una cámara proyectado en la otra da como resultado un punto llamado epipolo, por el que pasa la línea epipolar.

### Proyección
Para proyectar los puntos 3D en coordenadas del mundo en un píxel de la imagen derecha, se debe usar la operación de proyección.

- **HAL.project('left', point3d)**: Convierte un punto 3D en coordenadas homogéneas del mundo (x, y, z, 1) en un punto del plano de la imagen. Devuelve un punto 2D en el plano de la imagen en coordenadas homogéneas (x, y, 1).

- **HAL.opticalToGrafic('left', point2d)**: Este método pasa de un punto 2D en el plano de la imagen a un punto 2D en píxeles.

### Cálculo de la Línea Epipolar

Una vez los dos puntos están en coordenadas de píxeles, se obtiene la ecuación de la línea recta 2D, es decir, la ecuación de la línea epipolar.
Para ello se hace uso de la ecuación de una recta:

**y = m*x + b**

Siendo las coordenadas de un punto (x1, y1) y las del otro (x2, y2), la pendiente se calcula como:

**m = <sup>y2 - y1</sup>&frasl;<sub>x2 - x1</sub>**

y la ordenada en el origen "b" se calcula utilizando uno de los puntos, por ejemplo (x1, y1):

**b = y1 - m&times;x1**

Obtenidos los parámetros m y b, se puede obtener la línea epipolar en la imagen de la cámara derecha.

![Línea Epipolar](https://github.com/0xEileen/Vision_Robotica/blob/main/3Dreconstruction/epipolar%20line.jpg)

### Cálculo de la Línea Epipolar v2 (extraordinaria)

1. **Cálculo del Vector de la Línea Epipolar:**
   - Se obtienen dos puntos 2D en la imagen derecha.
   - Se calcula el vector director de la línea epipolar como: `epipolar_vector = point2D_2 - point2D`.

2. **Ecuación de la Línea Epipolar:**
   - Para encontrar cualquier punto en la línea epipolar en la imagen derecha, se usa la ecuación de la recta en su forma paramétrica: $$y = mx + b$$
   - La pendiente `m` de la línea epipolar se calcula como la relación entre las componentes y y x del vector de la línea epipolar: $$m = \frac{vector[1]}{vector[0]}$$
   - El término `b` se obtiene al reordenar la ecuación de la recta para que pase por el punto inicial de la línea: $$b = point[1] - m \cdot point[0]$$
   - Por lo tanto, la ecuación completa para cualquier coordenada y en la línea epipolar dada una coordenada x es: $$y = \left(\frac{vector[1]}{vector[0]}\right) \cdot (x - point[0]) + point[1]$$

![epipolar_line](https://github.com/0xEileen/Vision_Robotica/assets/91894754/37003ed4-a5da-4839-89ac-a10c609217b5)

Esta fórmula permite calcular el valor de y en la línea epipolar para cualquier valor de x, proporcionando la posición precisa en la imagen donde se debe buscar el punto correspondiente en la imagen derecha.

### Franja epipolar
Ya tenemos la recta epipolar. Lo que se quiere ahora es obtener, en la imagen derecha, el mismo punto de interés (el homólogo) que se tiene en la izquierda.
Se sabe que este punto ha de estar a lo largo de la recta epipolar, pues esta es la proyección del rayo de proyección calculado con el punto de interés.

Sin embargo, debido a errores introducidos en el paso de calibración, los parámetros intrínsecos y extrínsecos pueden no ser perfectos, por lo que podría suceder que el punto buscado no esté a lo largo del epipolar sino unos pocos píxeles por encima o por debajo de esta línea.

Para evitar estos problemas, se aplica un método que consiste en definir una anchura, de modo que en lugar de realizar la búsqueda sobre la línea epipolar, se llevará a cabo sobre una franja epipolar. Para ello, se localizan los puntos de intersección de la línea epipolar con los bordes de la imagen y se genera una máscara utilizando esta recta, a la cual se le asigna la anchura.

![Máscara Epipolar](https://github.com/0xEileen/Vision_Robotica/blob/main/3Dreconstruction/epipolar%20mask.jpg)

### Franja epipolar V2 (extraordinaria)
La franja epipolar es una región en la imagen derecha donde se busca el punto correspondiente a un punto dado en la imagen izquierda. La franja epipolar se basa en la geometría epipolar y facilita la búsqueda al reducir el área donde se debe buscar el punto correspondiente. A continuación, se explica cómo se obtiene esta franja.

1. **Puntos Extremos de la Línea Epipolar:**
   - Se calcula la coordenada y de la línea epipolar para los extremos izquierdo (`x = 0`) y derecho (`x = ancho de la imagen`) de la imagen.
   - La función que se utiliza para calcular estas coordenadas y se basa en la ecuación de la línea epipolar explicada anteriormente.

2. **Generación de la Máscara:**
   - Se crea una máscara del mismo tamaño que la imagen derecha, inicializada a ceros.
   - Se dibuja una línea en la máscara desde el punto mínimo hasta el punto máximo con un grosor definido por el tamaño del bloque (`block`).

3. **Aplicación de la Máscara:**
   - La máscara creada se multiplica por la imagen derecha, lo que resulta en una imagen donde solo la franja epipolar tiene valores no nulos.

En el siguientente vídeo se muestan las franjas epipolares obtenidas:

https://github.com/0xEileen/Vision_Robotica/assets/91894754/81c573bb-af8a-4fc7-955d-53f81201099e


### Restricción atentiva
Para optimizar aún más el proceso de búsqueda y el tiempo de ejecución, se aplica otra restricción.
Esta se basa en la concepción de que, además de que el punto homólogo se ha de hallar en la franja epipolar, este punto ha de ser considerado de interés por Canny, es decir, ha de ser un borde de la imagen de la derecha.

De esta forma, en lugar de abarcar toda la franja epipolar como espacio de búsqueda, realizamos la intersección entre los puntos de interés de la imagen derecha y los píxeles que conforman la franja epipolar. Luego, creamos una vecindad alrededor de cada uno de estos píxeles resultantes de la intersección.

Unión de la franja epipolar y de la imagen de bordes:

![](https://github.com/0xEileen/Vision_Robotica/blob/main/3Dreconstruction/join.jpg)

Máscara de la Intersección:

![](https://github.com/0xEileen/Vision_Robotica/blob/main/3Dreconstruction/interseccion.jpg)


### Restricción atentiva V2 (extraordinaria)
1. **Dibujo de la Línea Epipolar en la Imagen HSV:**
   - Se dibuja una línea epipolar en una imagen en formato HSV.
   - Esta línea conecta el punto mínimo y el punto máximo de la franja epipolar.

2. **Normalización de la Imagen de Bordes:**
   - La imagen de bordes se normaliza dividiendo por 255 para escalar los valores entre 0 y 1.
   - Luego, se combina esta imagen normalizada con la imagen en HSV, replicando la imagen de bordes a tres canales para que coincida con la estructura de la imagen HSV.

3. **Combinación de la Línea Epipolar y la Imagen de Bordes:**
   - Se multiplica la línea epipolar por la imagen de Bordes normalizada para identificar los píxeles que coinciden en ambas.
   - Se obtienen las coordenadas de los píxeles donde la combinación resulta en un valor de 1, es decir, blanco, lo que indica que ambos contienen la línea epipolar y son relevantes en la imagen de Bordes.

4. **Creación de la Máscara de Restricción:**
   - Se inicializa una máscara de ceros del mismo tamaño que la imagen en HSV.
   - Para cada píxel relevante identificado, se obtiene un rectángulo centrado en ese píxel con un tamaño definido por el bloque (`block`).

5. **Aplicación de la Máscara:**
   - La máscara creada se multiplica por la imagen en formato HSV para restringir la imagen a las áreas de interés identificadas. Esto resulta en una imagen donde solo las regiones relevantes dentro de la franja epipolar son consideradas para la búsqueda de puntos correspondientes.

La restricción atentiva permite focalizar la búsqueda de puntos homólogos, el siguiente [**vídeo**](https://urjc-my.sharepoint.com/:v:/g/personal/irene_garciar_urjc_es/EbWKKCYMmshCiKTqMbPkpqwBC7GZOA3f9wVln6ytMRGAvQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=bjtOf0) muestra los resultados.

## Matching
Una vez calculadas las líneas epipolares, se procede al proceso de matching para encontrar los puntos homólogos en las imágenes estéreo. Esto implica buscar el punto más cercano a lo largo de la línea epipolar en la otra imagen.

Los pasos que se siguen para realizar la correspondencia son:

1. **Definición de la región de la plantilla:** Se establece una región de interés alrededor del punto de interés en la imagen izquierda, utilizando un tamaño de plantilla especificado por el parámetro `block`. La plantilla tendrá un tamaño de 11x11.
![](https://github.com/0xEileen/Vision_Robotica/blob/main/3Dreconstruction/template.jpg)

2. **Preprocesamiento de la plantilla y la intersección:** Se divide la plantilla y la máscara de intersección en los canales de matiz (H) y saturación (S) y se normalizan los valores de píxeles para ambos canales.

3. **Búsqueda del punto homólogo:** Se utiliza la función propia para buscar el punto homólogo en la imagen derecha, teniendo en cuenta la línea epipolar y la vecindad alrededor de cada punto de intersección. Para esto, se itera sobre una serie de posibles puntos en la imagen derecha, calculando la diferencia entre el parche alrededor de cada punto y la plantilla de la imagen izquierda. El punto en la imagen derecha con la menor diferencia se considera el punto homólogo más cercano al punto de la imagen izquierda. Esta función utiliza la suma de las diferencias absolutas (SAD) como medida de similitud.

4. **Retorno del punto homólogo:** Se devuelve el punto homólogo encontrado en la imagen derecha, desplazado por el tamaño del `block` para ajustar las coordenadas.

![](https://github.com/0xEileen/Vision_Robotica/blob/main/3Dreconstruction/matching.jpg)

## Matching V2 (extraordinaria)
1. **Extracción de la Región de Búsqueda o _template_:**
   - Se define una región de búsqueda alrededor del píxel de interés. Esta región se delimita por un tamaño de bloque (`block`) especificado.
   - Se extrae esta región de la imagen en formato HSV donde se realizará la búsqueda de la mejor coincidencia.

2. **Normalización de los Canales HS:**
   - Se divide el canal H (tono) por 180 y el canal S (saturación) por 255 para normalizar los valores a un rango entre 0 y 1.

3. **Aplicación de `cv2.matchTemplate`:**
   - Se utiliza `cv2.matchTemplate` de la librería _OpenCV_ con el método `cv2.TM_CCOEFF_NORMED`, que calcula la correlación cruzada normalizada entre la plantilla (la región normalizada de `img_HSV`) y la franja epipolar con la restricción atentiva (también normalizada y en HS).
   - Este método compara la similitud estructural entre las dos imágenes evaluando cómo se correlacionan sus intensidades de píxeles.

4. **Selección del Mejor Punto de Coincidencia:**
   - Se determina el máximo valor de coincidencia (`max_val`) y su ubicación (`max_loc`) dentro del resultado de `cv2.matchTemplate`.
   - Para obtener la ubicación final del punto de coincidencia respecto al píxel central de la región de búsqueda, se corrigen las coordenadas sumando el tamaño del bloque.

Se puede ver el resultado del proceso de _matching_ en el siguiente [**vídeo**](https://urjc-my.sharepoint.com/:v:/g/personal/irene_garciar_urjc_es/Eb4h2q2KKHxPnoXbqGeRGgIBLB8clWvoUGgd9c7ku7r_wA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=3qVTRy).

## Triangulación
Finalmente, se lleva a cabo el proceso de triangulación para reconstruir la forma tridimensional del entorno a partir de los puntos estimados en las imágenes estéreo.

Para obtener la posición tridimensional del píxel en la escena, se calculan los rayos de retroproyección del punto de interés de la imagen izquierda y su homólogo en la imagen derecha.

Sin embargo, debido al sesgo que se ha acumulado durante el proceso, es probable que las dos rectas no se crucen exactamente en un solo punto. Por lo tanto, el problema se convierte en la resolución de un sistema de mínimos cuadrados.

![](https://github.com/0xEileen/Vision_Robotica/blob/main/3Dreconstruction/triangulacion.png)

Se resuelve el sistema  `Ax = t` o `(left_ray + normal_vector - right_ray)x = t (distance)`.
Donde:
- **A**: matriz compuesta de los vectores directores de los rayos de proyección y su normal. La normal se obtiene haciendo uso de la función _np.cross()_ de la librería Numpy. Es deicr, se puede calcular la normal como el producto vectorial de ambos rayos.
- **t**: distancia entre los centros ópticos de las cámaras.
- **x**: solución al sistema.

Al resolver el sistema usando la función _np.linalg.lstsq()_, se obtiene un valor b. Este indica la distancia entre los rayos, por lo que se usa como valor umbral para filtrar soluciones incorrectas. Si el valor de b es excesivamente grande, se considera que el emparejamiento no tiene sentido geométrico y el punto se descarta.

## Resultado V2 (extraordinaria)

Para determinar el valor del píxel, se obtiene el color de ese punto específico en la imagen original, es decir, la imagen izquierda.
Y se transforman los puntos 3D obtenidos con la función API:
- **HAL.project3DScene(point3d)**: Para transformar el espacio de puntos 3D después de la triangulación al visualizador de puntos 3D.

El vídeo de la reconstrucción se puede encontrar [**aquí**](https://urjc-my.sharepoint.com/:v:/g/personal/irene_garciar_urjc_es/EcgrUt_Jqs5JgCfEUvks_DEBBaMqjiX6m1lrmxr7jkR1zA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=dQyxQm).

## Pruebas
- Se trató de calcular la epipolar usando el rayo de proyección en vez de dos puntos.
- Se trató de calcular la epipolar usando el punto de interés y un múltiplo.
- Se trató de calcular la epipolar usando en centró óptico (y no el centro multiplicado por 2 como se hace finalmente).
- Se trató de encontrar los homólogos recorriendo la epipolar sin ninguna otra restricción.
- Se trató de encontrar los homólogos recorriendo una franja epipolar ampliada para añadir robustez a pequeños errores sin ninguna otra restricción.
- Se trató de encontrar los homólogos recorriendo la franja epipolar sin ninguna otra restricción.
- Se trató de encontrar los homólogos haciendo uso de imágenes BGR.
- Se trató de encontrar los homólogos haciendo uso de imágenes HSV.
- Se trató de encontrar los homólogos haciendo uso de la función cv.matchTemplate().
- Se trató de encontrar los homólogos haciendo uso de diversas funciones propias.
- Se trató de hacer la triangulación usando la fórmula left_ray + normal_vector - right_ray = t (distance).
- Se trató de hacer la triangulación usando [la fórmula](https://math.stackexchange.com/questions/28503/how-to-find-intersection-of-two-lines-in-3d).
- Se trató de hacer la triangulación suponiendo un [plano 2D](https://stackoverflow.com/a/20679579).