
![formula1_2](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/e582f489-065c-4657-85d5-86690de94079)

# 1. Introducción

Esta práctica consiste en programar un robot capaz de seguir la línea roja utilizando visión artificial, con el objetivo de completar el circuito sin desviarse y en el menor tiempo posible.

# 2. Detectar el centroide

El primer paso es que el robot detecte la línea roja. Para conseguirlo, he realizado un preprocesamiento de la imagen. Primero, he convertido la imagen de BGR a HSV, esto me permite hacer una segmentación más precisa en cuanto al color.  Después, especifico el rango de color rojo que más se ajusta, para obtener una máscara binaria de la línea. A continuación, aplico las operaciones morfológicas de erosión y dilatación para eliminar el ruido y conectar regiones. En la siguiente imagen, se puede ver cómo queda segmentada la línea:

![mascara](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/8e7a8aa6-6c7b-4a09-99dc-730f0e14a6e5)

Una vez tengo la línea, obtengo su centroide. Para ello, encuentro los contornos de la imagen procesada y me quedo con el más grande, que asumo que es la línea roja. Por último, calculo el centroide del contorno, este me permitirá determinar la posición de la línea en la imagen.

![centroid1](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/ce30141a-2878-4b02-af5c-e5ca6301ff86)

# 3. Detectar el centroide de una región de interés

He tomado la decisión de dejar de utilizar el centroide de toda la línea, dado que se encuentra demasiado cerca del coche, y esto, podría afectar negativamente a la capacidad del sistema para anticipar y reaccionar a los cambios en la trayectoria. En su lugar, me he centrado únicamente, en una sección superior de la línea para calcular el centroide.

Con este ajuste, puedo obtener una estimación más precisa de la posición de la línea, lo que mejora la capacidad del robot para anticipar y mantener una trayectoria más estable durante el seguimiento del camino.

![centroid2](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/8049d9e3-5f8a-498e-9cfa-5faafe912508)

# 4. Control del coche

El movimiento del coche depende de la velocidad lineal (v) y la angular (w). La velocidad lineal representa la rapidez con la que el coche se desplaza en línea recta a lo largo de su trayectoria, mientras que la velocidad angular indica la rapidez con la que el coche gira o cambia de dirección. Es decir, la velocidad angular influirá en la dirección en la que el coche se desplaza y, la velocidad lineal determinará la rapidez con la que avanza en esa dirección. 

## 4.1 Velocidad lineal constante

En las primeras versiones, uso una velocidad lineal constante y baja como punto de partida. Esta elección me ha permitido concentrarme en aprender a controlar la velocidad angular.

He obtenido buenos resultados. La elección de una velocidad baja permite que el coche tenga más tiempo para reaccionar ante cambios en la carretera, por lo que sigue la línea de forma robusta y estable. Sin embargo, con esta configuración, el robot ha tardado demasiado en completar el circuito.

## 4.2 Velocidad angular
Para ajustar la velocidad angular, encargada de dirigir el volante, he implementado un controlador proporcional-derivativo (PD).

El objetivo es mantener la posición x del centroide detectado, en la posición central x de la imagen. Para lograr esto, calculo el error como la diferencia entre estas dos posiciones y lo normalizo, garantizando así que la medida del error sea independiente de la escala y comparable en diferentes situaciones.

Utilizo el controlador proporcional (P) para corregir este error (e), aplicando la fórmula: $p = -k_p*e$

A continuación, configuro el controlador D para suavizar las oscilaciones bruscas del coche mediante la fórmula: $d = k_p * \frac{de}{dt}$, siendo $\frac{de}{dt}$ la diferencia entre el error del frame actual y el error del frame anterior.

Finalmente, obtengo la velocidad angular sumando las salidas de los controladores P y D: $w = p + d$

## 4.3 Velocidad lineal final

Para la velocidad lineal he decidido no usar un controlador PD. En su lugar, he optado por establecer una velocidad máxima y mínima entre las cuales se moverá el coche . Para ajustar la velocidad dentro de este rango, he usado la función 
$\frac{1}{|w|*c + 1}$, que depende de la velocidad angular.

![grafica](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/c06c766c-b858-4c49-857e-049f2eee95ee)

Al hacerlo de esta manera, consigo que cuando el error entre la posición del centroide detectado y la posición central deseada sea mínimo, el coche aumente su velocidad. Por otro lado, cuando el error aumenta, la velocidad del coche disminuye. Este enfoque permite una adaptación dinámica de la velocidad del coche en función de la precisión del seguimiento de la línea.

# 5. Detección de rectas y curvas

En las últimas versiones, mi objetivo era poder distinguir entre una situación de conducción en línea recta y una en curva, para aplicar diferentes controladores proporcional-derivativos (PD) según el caso.

Para lograr esto, He dividido la imagen en varias franjas horizontales, calculando el centroide de cada una de ellas. Posteriormente, he unido los puntos resultantes y he calculado la desviación entre ellos. Esta desviación me ha proporcionado información sobre si el coche se encontraba en una curva o en una línea recta.

A pesar de mis esfuerzos, este enfoque ha presentado algunos problemas y no ha dado los resultados esperados. En lugar de mejorar el seguimiento de la línea, ha provocado cierta inconsistencia y dificultad en la detección del camino. Por lo tanto, tras realizar varias pruebas y análisis, he determinado que obtengo mejores resultados al no diferenciar entre los casos de línea recta y curva.

# 6. Caso extra: El coche pierde la línea

He incorporado un nuevo caso al algoritmo de seguimiento de la línea: la posibilidad de que el robot pierda la línea en un fotograma. Ante esta situación, he implementado una estrategia para resolver el problema de manera eficiente.

La solución consiste en almacenar siempre la última posición del centroide detectado. De esta manera, si en algún momento el robot no consigue detectar la línea en un frame específico, puede recurrir a esta información y dirigirse hacia la posición del último centroide obtenido. Esta técnica proporciona una medida de seguridad adicional, permitiendo al robot mantener su trayectoria.

Esta funcionalidad mejora la robustez y la fiabilidad del sistema de seguimiento de la línea, asegurando que el robot pueda recuperarse rápidamente de situaciones imprevistas.

# 7. Optimización de los parámetros $k_p$ y $k_d$

Una de las partes críticas de esta implementación implica el ajuste óptimo de los parámetros $k_p$ y $k_d$. Este proceso ha sido una de las facetas más desafiantes de la práctica. Para resolverlo, he seguido esta [guía](https://pidexplained.com/how-to-tune-a-pid-controller/) (sin tener en cuenta el controlador I), realizando numerosas iteraciones en el proceso. 

Primero, con el controlador D establecido 0, he ajustado la constante $k_p$. He empezado con un valor reducido hasta que el coche ha empezado a oscilar un poco en la primera recta. Una vez obtenido este valor, lo he dividido entre 2, utilizando este nuevo valor como parámetro inicial para el controlador P. Después he ajustado la constante $k_d$, del controlador D. Partiendo de un valor mínimo, lo he ido incrementando de manera gradual, evitando pasarme, hasta conseguir disminuir las oscilaciones.

# 8. Ejecución en GPU

Mi ordenador no tiene tarjeta gráfica dedicada y, al ser un portátil, no tiene mucha potencia de cálculo. Dado que debe depender de la CPU para realizar las tareas gráficas, la tasa de fotogramas por segundo es notablemente baja. Esta baja tasa, hace que el coche oscile demasiado, lo que dificulta considerablemente el desarrollo de la práctica. Para mejorar esta situación, he intentado ejecutar el programa en un ordenador con GPU sobre WSL2. El problema es que no funciona el passthrough de GPU con este contenedor, aunque he comprobado que con otros si funciona. Por lo que ha sido imposible utilizar la aceleración hardware.

# 9. Resultados

En esta primera versión, el coche ha conseguido recorrer el circuito reazonablemente bien. Se producen pocas oscilaciones, ya que he usado una velocidad bastante baja. Sin embargo, esta baja velocidad también significa que el robot tarda considerablemente en completar el circuito.

El código está ejecutado en mi ordenador, sin aceleración hardware.

[Vídeo 1](https://www.youtube.com/watch?v=izH0iUUJk08)

Finalmente, he conseguido aumentar la velocidad máxima en 7 unidades más que en la versión inicial, reduciendo el tiempo. El coche consigue completar el circuito con pocas oscilaciones. A pesar de usar un equipo más potente en esta vesión, la tasa de fotogramas sigue sin ser estable.

El código está ejecutado en otro ordenador más potente, sin aceleración hardware.

[Vídeo 2](https://www.youtube.com/watch?v=D7_4oVOlJ2s)

