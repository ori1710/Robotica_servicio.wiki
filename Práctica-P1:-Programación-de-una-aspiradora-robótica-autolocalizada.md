# Objetivo

El objetivo de esta práctica es implementar la lógica de un algoritmo de navegación para una aspiradora autónoma haciendo uso de la ubicación del robot. El robot está equipado con un mapa y conoce su ubicación actual en él. El objetivo principal será cubrir la mayor superficie de una casa utilizando el algoritmo programado.

# Representación del mapa Grid

Se nos proporciona una imagen que contiene el mapa del mundo, que erosionándola haremos que los obstáculos y las paredes se ensanchen, así evitando que el robot llegue a pegarse demasiado a estos.

Con nuestro mapa ya erosionado, lo que haremos sera celdillas de 28x28, ni tan grande para que falten zonas por recorrer, ni tan pequeño para que se recorra varias veces la misma zona. Una vez hechas las líneas horizontales y verticales, he decidido que si en la celda hay un 0,001% de negro, ya toda la celda es negra. 

Ahora para definir que celdas ya fueron recorridas y cuales son puntos de retorno he usado los siguientes colores:

(Insertar foto mapa grid)
![](https://github.com/ori1710/Robotica_servicio/blob/main/Recursos/Colores.jpg)

Los puntos de retorno son todos los puntos alrededor de la ubicación del robot que estén disponibles, es decir, que se puedan visitar y no sean obstáculos, sin contar las diagonales. Estos puntos servirán para que una vez que el robot no tenga ninguna dirección disponible alrededor suya, vaya al punto de retorno mas cercano donde volver a empezar con el algoritmo BSA.

# Transformada de gazebo al grid
El punto que se obtiene de gazebo no concuerda con la imagen del mapa, para ello tenemos que hacer una transformación de los puntos mediante una ecuación de ajuste lineal. Para ello me ayude de Geogebra, donde usando varios puntos del mapa, como esquinas y zonas que puedas ser problemáticas, obtuve las ecuaciones para encontrar la x y la y correspondiente al mapa Grid.

(Insertar ecuaciones)
(Insertar imagen de puntos)


# Algortimo de cobertura 
