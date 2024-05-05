# 1. Introducción

El objetivo de esta práctica es desarrollar un algoritmo de autolocalización visual 3D basado en balizas. Se busca determinar la posición relativa (posición y orientación) de una cámara con respecto a una baliza en tiempo real. Este algoritmo se basa en la técnica de Perspective-n-Points (PnP), implementada utilizando la librería OpenCV. Se utilizará una baliza de Aruco como referencia y una webcam.

Para lograr este objetivo, he seguido los siguientes pasos:
- Calibración de la cámara
- Detección de la baliza
-

# 2. Calibración de la cámara

El primer paso del algoritmo es la calibración de la cámara. Para ello, he utilizado una plantilla de un tablero de ajedrez de 10x7 proporcionada por OpenCV:

FOTOOOO -> TABLERO

Además, he seguido el tutorial de OpenCV (enlace) para calibrar la cámara, que incluye los siguientes pasos:

- Detectar las esquinas del tablero con la función `cv2.findChessboardCorners()`.
- Dibujar las esquinas del tablero detectadas usando `cv2.drawChessboardCorners()`.
- Obtener la matriz de calibración mediante `cv2.calibrateCamera()`, que proporciona los parámetros intrínsecos de la cámara, así como los vectores de rotación y traslación.

## 2.1. Procedimiento

Cuando se activa la cámara, lo primero que hace es buscar las esquinas del tablero de ajedrez. La detección de la baliza no puede comenzar hasta que la cámara esté calibrada. Si la cámara no detecta el tablero, se muestra en pantalla que necesita ser calibrada:

FOTO -> NEED CALIBRATION
 
Una vez que la cámara encuentra el tablero de ajedrez, comienza la calibración. El código está configurado para que la cámara necesite al menos 10 fotogramas para considerarse calibrada. Durante este proceso, se muestra en pantalla que se está calibrando, junto con el error RMS que se está obteniendo.

FOTO -> CALIBRATION con los corners detectados

Para obtener la mejor calibración posible, voy guardando los resultados de la calibración que obtiene un error más pequeño. Para finalizar la calibración, simplemente se deja de apuntar al tablero.

# 3. Detección de la baliza






