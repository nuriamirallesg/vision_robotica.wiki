# 1. Introducción

El objetivo de esta práctica es desarrollar un algoritmo de autolocalización visual 3D basado en balizas. Se busca determinar la posición y orientación relativa  de una cámara con respecto a una baliza en tiempo real. Este algoritmo se basa en la técnica de Perspective-n-Point (PnP), implementada utilizando la librería OpenCV. Se utilizará una baliza de ArUcO como referencia y una webcam.

Para lograr este objetivo, he seguido los siguientes pasos:
1. Calibración de la cámara
2. Detección de la baliza 
3. Localización de la cámara respecto de la baliza
4. Representación 3D

# 2. Calibración de la cámara

El primer paso del algoritmo es la calibración de la cámara. Para ello, he utilizado una plantilla de un tablero de ajedrez de 10x7 con escaques de 25mm proporcionada por OpenCV:

![WhatsApp Image 2024-05-05 at 19 25 27](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/274c79b5-af4f-40fd-8bf4-736523c51f83)

Además, he seguido el [tutorial de OpenCV](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html) para calibrar la cámara, que incluye los siguientes pasos:

- Detectar las esquinas del tablero con la función `cv2.findChessboardCorners()`.
- Dibujar las esquinas del tablero detectadas usando `cv2.drawChessboardCorners()`.
- Obtener la matriz de calibración mediante `cv2.calibrateCamera()`, que proporciona los parámetros intrínsecos de la cámara, así como los vectores de rotación y traslación.

# 3. Detección de la baliza

Con la cámara calibrada, el siguiente paso es detectar la baliza de ArUcO usando las funciones proporcionadas por OpenCV. Primero he inicializado el detector de balizas ArUcO con `cv2.aruco.ArucoDetector()`. Luego he detactado la baliza usando `detectMarkers()`, que devuelve el identificador de la baliza y la poscición de las esquinas. Finalmente, con `drawDetectedMarkers()` he dibujado el perímetro de la baliza.

FOTO -> baliza utilizada

# 4. Localización de la cámara respecto de la baliza

El siguiente paso en encontrar la posición relativa de la cámara respecto de la baliza usando la técnica Perspective-n-Point. Para esto, he empleado la función de OpenCV `cv2.solvePnP()`. Esta función calcula la posición y orientación de la cámara en relación con la baliza, utilizando los puntos 3D conocidos de la baliza y sus correspondientes proyecciones 2D en la imagen.

Una vez que he determinado la posición de la cámara mediante los vectores de traslación y rotación proporcionados por `cv2.solvePnP()`, dibujo los ejes del sistema de referencia sobre la baliza utilizando la función `cv2.drawFrameAxes()`. Estos ejes tienen como origen el centro de la baliza, considerado como (0,0,0).

![WhatsApp Image 2024-05-05 at 19 16 21](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/9e0153c1-34ee-44ef-9d50-9b63885efc45)

# 5. Representación 3D 

Para terminar, he generado una representación en 3D en tiempo real que muestra la posición del perímetro de la baliza y sus ejes de coordenadas.
Además, he incluido la posición de la cámara relativa a la baliza mediante la construcción de una pirámide que apunta hacia la escena, cuya punta representa el centro óptico. Esto ha sido realizado utilizando la biblioteca matplotlib.

![WhatsApp Image 2024-05-05 at 19 16 49](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/204007a8-36bd-43b4-bff7-a90830ee349d)

También, he trazado una estela que visualiza la trayectoria de la posición de la cámara en los últimos 20 frames hasta el frame actual.

![WhatsApp Image 2024-05-05 at 19 17 54](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/61785243-e9b9-4da4-8907-26d546d13dfd)


# 6. Funcionamiento del sistema

Este sistema funciona en tiempo real mediante el uso de una webcam. Cuando se activa la cámara, lo primero que hace es buscar las esquinas del tablero de ajedrez. La detección de la baliza no puede comenzar hasta que la cámara esté calibrada. Si la cámara no detecta el tablero, se muestra en pantalla que necesita ser calibrada:

FOTO -> NEED CALIBRATION
 
Una vez que la cámara encuentra el tablero de ajedrez, comienza la calibración. El código está configurado para que la cámara necesite al menos 10 fotogramas para considerarse calibrada. Durante este proceso, se muestra en pantalla que se está calibrando, junto con el error RMS que se está obteniendo.

FOTO -> CALIBRATION con los corners detectados

Para obtener la mejor calibración posible, se va guardando el resultado que obtiene un error más pequeño. Se logran muy buenos resultados en este proceso, obteniendo un error de `0.1`. Para finalizar la calibración, simplemente se deja de apuntar al tablero.

FOTO -> RMS bajo

Una vez la cámara está calibrada, ya está preparada para la detección de la baliza. En pantalla aperece que la cámara está detectando, buscando la baliza:

FOTO -> DETECTING sin baliza

Cuando consigue detectar la baliza, sobre ella se pintan el sistema de referencia, el identificador y el perímetro de la baliza. Paralelamente se muetra la representación 3D de la posción de la cámara relativa a la valiza en en ese instante.

FOTO -> baliza detectada con el SR y el visor con la posicion de la camara

# 7. Resultados

A continuación, se puede acceder al enlace con el vídeo del resultado:








