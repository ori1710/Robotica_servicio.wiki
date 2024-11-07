# Objetivo

El objetivo de esta práctica es implementar la lógica de un algoritmo de navegación para un vehículo automatizado. El vehículo debe encontrar una plaza de aparcamiento y aparcar correctamente. Para realizar la práctica, he hecho una máquina de estados que se distribuye de la siguiente forma:

1. Encontrar un hueco libre
2. Acercarse al hueco libre
3. Empezar maniobras de aparcamiento
4. Posicionarse bien y aparcar

# Encontrar hueco libre

Para esta parte solo tenemos que ir avanzando hasta encontrar un hueco libre, en nuestro caso a la derecha, que sea lo suficientemente grande para que entre el coche y haya un espacio suficiente entre los coches que tengamos delante y atrás.

Para saber que estamos ante un hueco libre, tenemos que ver que nos dice el laser. Uno de los tres laser que tenemos es el RightLaser que nos permite ver todo a nuestro lado derecho, así que si vemos entre 60 y 120 grados podemos ver si hay espacio suficiente. Si dentro de ese rango el valor mínimo es mayor a 5 metros diremos que esta libre el hueco (comprobando también que el valor esta dentro del rango valido de datos).

Una vez encontrado hueco pasamos al siguiente estado que es el de acercarnos al hueco disponible.

# Acercarse al hueco libre

En este paso, sin importar si hay coches o no, lo que haremos sera girar a la derecha y acercarnos lo mayor posible a la derecha, si hay un coche delante del hueco lo que hará sera, una vez este a 1,5 metros del coche girara a la izquierda, pero si no hay coche delante del hueco,cuando este a 7,5 metros del coche que está detrás del hueco libre girara a la izquierda. Una vez el coche este mas o menos recto y a 9,4 metros del coche que está detrás del hueco empezara a maniobrar para entrar al hueco libre.

# Empezar maniobras de aparcamiento

Para entrar en el espacio libre lo dividimos en dos partes: giro a 135 grados a la derecha yendo hacia atrás y luego giro a la izquierda al maximo hasta que este recto o este a 0,8 metros de un coche.



