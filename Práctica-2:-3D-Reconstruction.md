# 1. Introducción 

Esta práctica consiste en realizar una reconstrucción 3D de una escena a partir de dos imágenes estéreo. Para conseguir el objetivo he seguido los siguientes pasos:
-	Obtención de los puntos de interés
-	Búsqueda del punto homólogo
-	Triangulación
-	Representación 3D

# 2. Obtención de los puntos de interés

Se parte de estas imágenes estéreo:

![1_img_izq_der](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/1db3519a-7265-4d56-a346-a0a02dfc9e1f)

Una vez que las imágenes están cargadas, el primer paso es detectar los puntos de interés en ambas, los cuales suelen estar ubicados en bordes y esquinas. En este caso, he utilizado el filtro de Canny implementado por OpenCV para detectar los bordes en las imágenes.

![2_filtro_Canny](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/2aabf4b0-9b95-4e9c-86d7-20d1abfb54bf)

## 2.1. Reducción de puntos de interés

Para mejorar el coste computacional del algoritmo, he decido reducir el número de puntos de interés de la imagen derecha a emparejar, tomando solo uno de cada tres puntos encontrados. De esta forma, consigo una mayor velocidad de procesamiento y una clara de representación de la escena.

# 3. Búsqueda del punto homólogo

El siguiente paso consiste en encontrar para cada punto de interés de la imagen izquierda, su punto homólogo en la imagen derecha.

## 3.1. Rayo de retroproyección

El rayo de retroproyección es una recta que conecta el centro óptico de la cámara con un punto 3D de la escena, pasando a través de un píxel. 

Para obtenerlo, primero he convertido el píxel (punto de interés) a coordenadas del sistema de referencia de la cámara. Después, he calculado el vector director de la recta que pasa por el centro óptico de la cámara de la derecha y este punto 2D. Esto me proporciona dos puntos 3D que se encuentran en el rayo de retroproyección.

## 3.2. Línea epipolar

Por la restricción epipolar, se deduce que el punto homólogo buscado se encuentra en la línea epipolar correspondiente. 

Una vez que obtenidos los puntos 3D del rayo, los he proyectado en la cámara de la derecha para obtener la línea epipolar. Luego, he convertido los puntos 2D resultantes a coordenadas en el sistema de referencia de la imagen, y con estos dos puntos ya puedo construir la línea epipolar. Por último, ajusto la recta obtenida entre los dos puntos al tamaño de la imagen.

![3_linea_epipolar](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/bcf2d90f-6490-48ba-964e-1b7277b89f85)

En la siguiente imagen se puede observar la línea epipolar calculada en la imagen derecha a partir de un punto de interés:

![3_linea_epipolar](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/0e6d7ebc-bb0b-4e08-b108-5abdf3bc39cd)

## 3.3. Matching

El último paso es buscar el punto homólogo. Primero, he recortado la imagen desde la posición de la coordenada y mínima de la línea epipolar hasta la y máxima. En la siguiente imagen se puede ver un ejemplo de una linea epipolar en diagonal:

![recorte1](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/68c9c6ca-125b-49fd-b008-4b042f023ffa)

Probablemente el punto homólogo no se encuentra exactamente en la línea epipolar debido a la calibración de la cámara, por lo que he decidido buscarlo en la franja epipolar. Para lograr esto, he agregado un margen superior e inferior a la línea epipolar.

Después, he aplicado una máscara para que no busque en toda la imagen recortada, sino que solo mire en la franja epipolar. 

![recorte2](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/fa320638-4b82-402a-aa08-b8746e81bacf)

Finalmente, para realizar el matching, he usado la función matchTemplate() de la librería OpenCV. Aplicando estos pasos he consiguido optimizar el código consiguiendo un aumento de la velocidad.

# 4. Triangulación

Una vez que se ha identificado el punto homólogo del punto de interés, he calculado su rayo de retroproyección utilizando el mismo método descrito en la sección 3.1, pero usando el centro óptico de la cámara de la derecha.

Después, calculando la intersección entre los dos rayos de retroproyección (el correspondiente al punto de interés de la imagen izquierda y el de su homólogo en la imagen derecha) se obtiene la proyección del punto de interés 2D en la escena. 

Sin embargo, puede que las dos rectas no se crucen en un punto en concreto, por lo que he calculado la distancia mínima entre las dos rectas ([procedimiento](https://math.stackexchange.com/questions/1414285/shortest-distance-between-vecv-1-and-vecv-2-with-d-frac-vecv-1)) y, el punto medio es mi proyección 3D.

![triangulacion](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/b2e67795-6f1e-4620-9a15-dd50f4cabe10)

# 5. Representación 3D

Para terminar he pintado los puntos 3D en la escena añadiendo su color.

![resul1](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/2cb6ce51-eaee-4ba8-836c-bde9b094b5a1)

![resul2](https://github.com/nuriamirallesg/vision_robotica/assets/149503438/9a72b3de-6a29-4438-a8aa-0ad048cdeb1b)

# 6. Resultados

Como se puede observar tanto en las imágenes anteriores como en el siguiente video, he logrado obtener puntos 3D con diversas profundidades. Además, gracias a las optimizaciones implementadas, el algoritmo se ejecuta en aproximadamente 20 segundos.

[Vídeo](https://youtu.be/2d8vCzEsJag)



