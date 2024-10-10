# Objetivo

El objetivo de esta práctica es implementar la lógica de un algoritmo de navegación para una aspiradora autónoma haciendo uso de la ubicación del robot. El robot está equipado con un mapa y conoce su ubicación actual en él. El objetivo principal será cubrir la mayor superficie de una casa utilizando el algoritmo programado.

# Representación del mapa Grid

Se nos proporciona una imagen que contiene el mapa del mundo, que erosionándola haremos que los obstáculos y las paredes se ensanchen, así evitando que el robot llegue a pegarse demasiado a estos.

Con nuestro mapa ya erosionado, lo que haremos sera celdillas de 28x28, ni tan grande para que falten zonas por recorrer, ni tan pequeño para que se recorra varias veces la misma zona. Una vez hechas las líneas horizontales y verticales, he decidido que si en la celda hay un 0,001% de negro, ya toda la celda es negra. 

![](https://github.com/ori1710/Robotica_servicio/blob/main/Recursos/map_grid.png)

Ahora para definir que celdas ya fueron recorridas y cuales son puntos de retorno he usado los siguientes colores:

![](https://github.com/ori1710/Robotica_servicio/blob/main/Recursos/Colores.jpg)

Los puntos de retorno son todos los puntos alrededor de la ubicación del robot que estén disponibles, es decir, que se puedan visitar y no sean obstáculos, sin contar las diagonales. Estos puntos servirán para que una vez que el robot no tenga ninguna dirección disponible alrededor suya, vaya al punto de retorno mas cercano donde volver a empezar con el algoritmo BSA.

# Transformada de gazebo al grid
El punto que se obtiene de gazebo no concuerda con la imagen del mapa, para ello tenemos que hacer una transformación de los puntos mediante una ecuación de ajuste lineal. Para ello me ayude de Geogebra, donde usando varios puntos del mapa, como esquinas y zonas que puedas ser problemáticas, obtuve las ecuaciones para encontrar la x y la y correspondiente al mapa Grid.

![](https://github.com/ori1710/Robotica_servicio/blob/main/Recursos/Puntos_usados.jpg)

X_grid = -3.55*x_gazebo + 20.05
Y_grid = 3.48*y_gazebo + 14.72

# Algortimo de cobertura 

El algoritmo usado para recorrer el mapa es el algoritmo de BSA, que está basado en prioridades haciendo espirales. En este caso la prioridad está definida principalmente hacia el norte, sino está disponible será hacia el este, sino hacia el sur y por último al oeste. Al final no termina haciendo espirales como tal, sino por cómo está definido las prioridades termina yendo de arriba a abajo como se muestra en la siguiente imagen:

![](https://github.com/ori1710/Robotica_servicio/blob/main/Recursos/BSA.JPG)

De esta manera me he asegurado de limpiar zonas completas antes de abandonarlas. 
Mi forma de ejecutar el algoritmo es ir calculando casilla por casilla viendo hacia que dirección ir, ya que si el mapa fuera dinámico, que los obstáculos cambien por ejemplo, podría evitarlos, para ello también tendría que usar el láser para modificar el mapa y no pasar por esa zona. Si tuviera una ruta ya definida y se me genera un obstáculo al frente tendría que recalcular la ruta para evitarlo.

Una vez llegado a una casilla donde ya no puedo avanzar tendría que ir al punto más cercano que he guardado de los puntos de backtracking (puntos de retorno). Todos estos puntos los voy almacenando en una priority queue, donde la prioridad es la distancia al robot. Al momento de necesitar un punto, actualizo la queue para recalcular las distancias a esos puntos y así obtener el punto más cercano y voy hacia ese punto.

Para llegar al punto de retorno más cercano he utilizado el algoritmo de descenso por gradiente, donde me cree mi mapa de 36x36 donde iré asignando un coste ascendente desde el goal (punto de retorno) hasta que llegue a la posición del robot de esta forma: 

![](https://github.com/ori1710/Robotica_servicio/blob/main/Recursos/Gradiente.png)

Como se observa, la ola se va expandiendo sumando de uno en uno hasta que se llega la posición del robot. El robot para ir por esa ruta irá buscando la posición con el menor coste sin incluir el cero, entonces irá hacia el norte y luego hacia el oeste hasta tener que ir al sur, llegando al punto de retorno y volviendo al algoritmo de BSA.

Para finalizar, dejo un vídeo con todo el recorrido hecho. Probando diferentes parámetros de PID y de velocidades, como máximo  obtuve 28 minutos y como mínimo obtuve 17 minutos, que es el que se muestra en el siguiente vídeo:


(Vídeo)