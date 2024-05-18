# Práctica Visual Follow Line
## Índice

1. [Introducción](#introducción)
2. [Preprocesamiento](#preprocesamiento)
    - 2.1 [Formato HSV](#formato-hsv)
    - 2.2 [Detección de la línea roja](#detección-de-la-línea-roja)
    - 2.3 [Detección de píxeles blancos](#detección-de-píxeles-blancos)
    - 2.4 [Detección del centroide](#detección-del-centroide)
3. [Cálculo del error](#cálculo-del-error)
    - 3.1 [Primera versión](#primera-versión)
    - 3.2 [Segunda versión](#segunda-versión)
4. [Prototipo](#prototipo)
    - 4.1 [Máquina de estado](#máquina-de-estado)
    - 4.2 [Controladores PD](#controladores-pd)
5. [Conclusiones](#Conclusiones)
6. [Resultados](#resultados)

----
## Introducción

El objetivo de esta práctica consiste en el desarrollo de un sistema basado en Visión Artificial para la conducción autónoma de un robot de Fórmula 1 a través de varios circuitos identificados por una línea roja central, construidos a partir del software Gazebo y disponibles en la plataforma Unibotics.

## Preprocesamiento

El preprocesamiento de la imagen capturada por el coche consta de los siguientes pasos:

### Formato HSV

A partir de una vista en formato RGB, se realiza un cambio de formato a HSV para aumentar la robustez frente a cambios de iluminación. En dicho formato, los cambios o variaciones de luminosidad suave no se aprecian sobre la imagen.

![HSV](https://github.com/0xEileen/Vision_Robotica/assets/91894754/bfc92695-e373-4c0d-acda-db6c57eacca5)

### Detección de la línea roja

Para detectar la línea roja, se implementa un proceso que consta de los siguientes pasos:
1. Conversión de la imagen a HSV.
2. Filtrado del color rojo de la imagen para generar una máscara binaria que resalte la línea buscada.
3. Recorte de la imagen para quitar el cielo.

![contorno](https://github.com/0xEileen/Vision_Robotica/assets/91894754/0642e46e-ccd4-4c27-8636-79b7f2794925)

### Detección de píxeles blancos

Se detectan los píxeles blancos en un rango de filas (250 a 269) con el objetivo de lograr un punto de referencia alejado (para poder anticipar las curvas) y robusto (de ahí el uso de varias líneas). Para cada fila, se calcula la posición media de los píxeles blancos.

### Detección del centroide

Para obtener el centroide, se realiza el siguiente proceso:
1. Recorte de la mitad inferior de la imagen binaria para descartar información y obtener un centroide más alejado.
2. Búsqueda del contorno de mayor área en la máscara resultante, identificando así el contorno que delinea con mayor precisión la línea roja deseada.

![Centroide](https://github.com/0xEileen/Vision_Robotica/assets/91894754/f39f8a9c-a8be-492f-85ce-d4163c2218dd)

## Cálculo del error
- **Primera versión**:
El error se calcula encontrando los píxeles blancos en el rango de filas específicado anteriormente. Para cada fila en este rango, se calcula el índice medio. Luego, se calcula la diferencia entre este índice medio y el índice central de la imagen (320 al ser el tamaño de la imagen de 640). Si no se encuentran píxeles blancos en una fila, es decir, no se encuentra la línea roja, se asume un valor de error de 320, que es el error máximo. Finalmente, se calcula el promedio de todos estos errores para obtener el error medio.

- **Segunda versión**: 
Una vez obtenido el cálculo del centroide, se toma el índice central de la imagen (320 al ser el tamaño de la imagen de 640) como referencia para el punto ideal. Tras esto, simplemente se toma la diferencia del centroide detectado en el frame con el punto ideal, obteniendo el error.

## Prototipo

Para la implementación del prototipo se exploraron dos enfoques:

### Máquina de estado

La implementación de la máquina de estado se basa en la segmentación de la imagen en regiones para determinar si el Fórmula 1 se encuentra en una recta, una curva ligera o una curva pesada. Esta idea se inspira en el trabajo realizado por [Roberg](https://roberg.github.io/MUVA-Robotica/Practice-1-Followline/).

Este controlador consta de dos partes principales: el controlador de recta y el controlador de curva.

En primer lugar, el controlador de recta se encarga de dar al coche una mayor velocidad cuando está en una recta. Si el error (diferencia entre la posición ideal y la posición actual del coche) está dentro de un rango específico, el controlador considera que el coche está en una recta y ajusta la velocidad de acuerdo a este error.

Por otro lado, el controlador de curva se encarga de manejar las curvas. Se divide en dos subcontroladores: el controlador de curva ligera y el controlador de curva pesada. El primero da una rotación ligera al coche, permitiendo transiciones suaves entre estados, mientras que el segundo proporciona una rotación mayor para enfrentar curvas más cerradas.

La siguiente imagen muestra la segmentación de la imagen, que decidirá la fase del coche fórmula uno. La zona amarilla es la zona del controlador de curva pesada, la zona azul es la zona del controlador de curva ligera, y por último, la zona roja es la zona del controlador recto.

![regiones](https://github.com/0xEileen/Vision_Robotica/assets/91894754/61fca244-212f-43c4-af1b-abb77624b183)
<div style="text-align:center">
    <img src="" width="500">
</div>
El código implementado para este controlador toma el error actual y el error previo como entrada, y según el valor del error determina en qué estado se encuentra el coche (recta, curva ligera, curva pesada o perdido). Luego, ajusta la velocidad y la rotación del coche según el estado determinado.

Sin embargo, este prototipo no ha llegado a dar buenos resultados. Tras un estudio, se determinó que la causa radicaba en cómo se calculaba el error a partir de los píxeles blancos. Por lo que se optó por el cálculo del error a partir del centroide.

### Controladores PD

La estrategia anterior no generaba buenos resultados, por lo que se optó por utilizar un enfoque basado en controladores PD (Proporcional-Derivativo). Se parte del mismo procesamiento de imagen para la detección de la pista, pero esta vez se usa el centroide, el cual se computa en un punto más lejano con respecto a la cámara del coche para evitar oscilaciones y conseguir anticiparse a futuros giros.

Para la definición de los controladores PD, se siguió el enfoque de los apuntes de la asignatura. Este proceso implica el cálculo de un error para cuantificar cuánto está fallando nuestro coche, el almacenamiento del estado anterior para la derivación y el control de los instantes de tiempo cuando se calcula el error.

![309500854-f5182c3b-5da1-41ac-b335-e7ede9c2ffaf](https://github.com/0xEileen/Vision_Robotica/assets/91894754/197e9a23-6000-424a-9368-c827a3aaea6c)

En esta primera versión se llevó a cabo la implementación de un controlador PD para la regulación de la velocidad angular, manteniendo una velocidad lineal baja y constante (de 1) durante todo el recorrido. Tras múltiples ajustes a las variables \( K_p \) y \( K_d \), se consiguió completar el circuito con mucha estabilidad, pero en un tiempo muy amplio. Este primer acercamiento a la solución es prometedor pero no óptimo.

Para mejorar esto, se trató de modular la variable \( v \) a través de un nuevo controlador PD, sin embargo, tras varios intentos en el ajuste de sus constantes, no se logró completar el circuito de manera óptima. Para este segundo PD no basta solo con usar la fórmula básica, revisando la memoria de [Hugogp](https://github.com/Hugogp/blog_robotica_MUVA/wiki/P1-%E2%80%90-Follow-Line), se encuentra la función \( v = \text{max}(1 / (PD + \epsilon), 1) \), que permite resolver el problema contemplando adicionalmente una velocidad mínima de 1 y la suma de un epsilon para estabilizar el cálculo y evitar el 0.

Por último, también se agrega una secuencia de control para controlar el caso de pérdida de la línea. Si no se encuentra la línea en la imagen, el coche deja de avanzar y comienza a dar vueltas hasta encontrarla.

## Conclusiones
Un aumento en los valores de \( K_p \) en el controlador de velocidad angular resulta en giros más pronunciados y, por lo tanto, una mayor oscilación, ya que \( \omega \) aumenta. Por otro lado, valores demasiado bajos pueden hacer que el robot se desvíe fácilmente de la trayectoria esperada durante las curvas. En cuanto a \( K_d \), también genera valores más altos en esta variable.

La idea básica es que \( v \) y \( \omega \) están inversamente relacionados. Velocidades angulares altas implican una mayor desviación de la trayectoria en curva, lo cual requiere velocidades lineales más bajas para evitar que el coche se salga del camino esperado. Por otro lado, velocidades lineales más altas conducirán a una trayectoria más recta, sin necesidad de hacer giros bruscos.

## Resultados

Los resultados obtenidos se muestran en los siguientes vídeos:
- [Simple](https://urjc-my.sharepoint.com/:v:/g/personal/irene_garciar_urjc_es/EUW_gj1CaWpHpa0x9xZUWNMBhg9IEKjjPyYqazL-nkldRA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=qYgt5z)
- [Montmelo](https://urjc-my.sharepoint.com/:v:/g/personal/irene_garciar_urjc_es/EQhZrHrE-TZLpj3R-y5sQL0BnPEWOB__apSFfV4PXDLxHQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=cDzO73)

No ha sido posible obtener un vídeo de los demás circuitos debido a problemas de rendimiento; los recursos no eran suficientes y resultaban excesivamente grandes.
