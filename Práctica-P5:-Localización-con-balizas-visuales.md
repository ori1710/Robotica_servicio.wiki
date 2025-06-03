# Objetivo

El objetivo de este ejercicio es estimar la posición y la orientación (pose) de un robot en un espacio 2D mediante la detección y el análisis de marcadores visuales, específicamente AprilTags. Este proceso implica el uso de visión artificial para identificar las etiquetas en el entorno del robot y métodos matemáticos para derivar su pose relativa a las etiquetas detectadas.

El robot verde representa la posición real. El robot azul representa la posición obtenida mediante la odometría (con ruido). El robot rojo representa la posición estimada por el usuario.

# Escenario

![Scene](https://github.com/user-attachments/assets/7e27f1e9-62b5-4d1e-9e18-06ad07789d9a)

Para esta práctica, el escenario es una casa donde se disponen 8 AprilTags repartidos por la planta baja de esta. El robot usado es uno pequeño que dispone de una cámara con las siguientes características dadas:

``` py   
size = image.shape
focal_length = size[1]
center = (size[1] / 2, size[0] / 2)

matrix_camera = np.array(
    [[focal_length, 0, center[0]], [0, focal_length, center[1]], [0, 0, 1]],
    dtype="double",
)

dist_coeffs = np.zeros((4, 1))
```
Los AprilTags están situadas a 0,8 metros de altura y tienen un tamaño de 0,3 x 0,3 metros (la parte negra mide 0,24 x 0,24 metros).

# Movimiento del robot

Como en esta práctica lo importante es ubicarnos viendo los AprilTags, el movimiento del robot es simple, solo hacemos que avance y gire por un tiempo, haciendo un círculo. Si tuvieramos algún otro sensor, pudieramos hacer un choca-gira para hacer el movimiento más random. 

# Obtención de la posición

Para obtener la posición se tienen que seguir los siguientes pasos:
1. Detectar e identificar las balizas.
2. Usar PnP (Perspective-n-Point) de OpenCV para estimar la posición relativa 3D entre la cámara y la baliza observada.
3. Construir una matriz de transformación homogénea que representa la pose (posición y orientación) del tag en el mundo (mapa).
4. Conseguimos la matriz de transformación del mapa a la cámara obteniendo posición y orientación del robot.

### 1. Detectar e identificar las balizas.

Este es el paso más sencillo donde solo tenemos qui obtener la imagen, transformarla a escala de grises y usar ```detector.detect(gray)```, que en caso de ver alguna baliza nos devolverá los datos del AprilTag.

### 2. Usar PnP (Perspective-n-Point) de OpenCV para estimar la posición relativa 3D entre la cámara y la baliza observada.

Una vez detectado un tag, usamos `solvePnP` de OpenCV para estimar la pose de la cámara con respecto al tag:

```py
success, rvec, tvec = cv2.solvePnP(object_points, image_points, matrix_camera, dist_coeffs, flags=cv2.SOLVEPNP_IPPE_SQUARE)
```

Donde `object_points` son las coordenadas 3D de las esquinas del tag (en el sistema local del tag):
```py
# Parámetros del tag
tag_size = 0.24 # metros
half_size = tag_size / 2
object_points = np.array([
    [-half_size,  half_size, 0],
    [ half_size,  half_size, 0],
    [ half_size, -half_size, 0],
    [-half_size, -half_size, 0],
], dtype="double")
```

La variable `image_points` contiene las coordenadas 2D donde esas esquinas se ven en la imagen de la cámara:
```py
ptA, ptB, ptC, ptD = r.corners
image_points = np.array([ptA, ptB, ptC, ptD], dtype="double")
```
Además, usamos `cv2.SOLVEPNP_IPPE_SQUARE` que es un algoritmo especializado para objetos cuadrados planos.

Al usar `cv2.solvePnP`, este nos devuelve dos vectores, rvec y tvec, rotación y traslación, con la cual construimos la matriz RT de la cámara al tag, que para hacerlo, primero tenemos que convertir el vector de rotación a una matriz cuadrada de 3x3 con `cv2.Rodrigues(rvec)`y nos aseguramos que el vector tvec tiene la forma (3, 1), ya con esto hacemos la matriz `T_cam_tag`

### 3. Construir una matriz de transformación homogénea que representa la pose (posición y orientación) del tag en el mundo (mapa).

Esta matriz se hace con los datos del tag visto:
``` py 
tag_id = r.tag_id
tag_key = f"tag_{tag_id}"
if tag_key not in tags:
    continue

x_tag, y_tag, z_tag, yaw_tag = tags[tag_key]["position"]
```
Ya con esto simplemente hacemos la matriz `T_map_tag` pero dejamos fija siempre la altura en z de 0.8, que es el dato que se nos da de los AprilTag:

```py
T_map_tag = np.array([
    [np.cos(yaw_tag), -np.sin(yaw_tag), 0, x_tag],
    [np.sin(yaw_tag),  np.cos(yaw_tag), 0, y_tag],
    [0, 0, 1, 0.8],
    [0, 0, 0, 1]
])
```

### 4. Conseguimos la matriz de transformación del mapa a la cámara obteniendo posición y orientación del robot.



# Conclusión
[final_1.webm](https://github.com/user-attachments/assets/a39837be-cf00-4d8f-94b3-a7a361aa6e22)

[final_2.webm](https://github.com/user-attachments/assets/fbac1c29-7fdd-4059-a2ac-8c3ae03fd457)
