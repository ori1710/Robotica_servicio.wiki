# Objetivo

El objetivo de esta práctica es implementar la lógica que permite a un robot logístico entregar estanterías en el lugar requerido utilizando su ubicación. El robot cuenta con un mapa y conoce su ubicación actual en él. El objetivo principal será encontrar el camino más corto para completar la tarea.

# Escenario
El robot que se usa es un robot de tracción diferencial y dispone de una plataforma elevadora que mide 0.3x0.3 metros que se encuentra en el almacén 1 que consta con 6 estanterías ubicadas en las siguientes coordenadas con su correspondientes coordenadas en píxeles de la imagen del mapa dado:
<div align="center">

| Coordenadas Reales (x, y) | Coordenadas Pixel (x, y) |
|---------------------------|---------------------------|
| (3.728, 0.579)            | (196, 64)                 |
| (3.728, -1.242)           | (231, 64)                 |
| (3.728, -3.039)           | (268, 64)                 |
| (3.728, -4.827)           | (304, 64)                 |
| (3.728, -6.781)           | (343, 64)                 |
| (3.728, -8.665)           | (381, 64)                 |

</div>

La zona de descarga de las estanterías será las mismas coordeadas reales en "y" pero la "x" será para las primeras 3 "-1" y las otras tres "0", para que queden tres abajo y tres arriba.

# Open Motion Planning Library

OMPL es una biblioteca para la planificación de movimiento basada en muestreo, que ofrece muchos algoritmos de planificación de última generación como PRM, RRT, KPIECE, etc. En nuestro caso hemos usado SORRTstar. Donde algunas claves de este son State Validaty Checker, Planner y el Path que lo obtenemos con lo siguiente:

```py
def isStateValid(state):
    pos_x = int(state.getX())
    pos_y = int(state.getY())

    col = pos_x if pos_x < map_width else map_width - 1
    row = pos_y if pos_y < map_height else map_height - 1

    if image[row, col] <= 250:
        return False

    radius = robot_size
    x_start = max(0, col - radius)
    x_end = min(map_width, col + radius)
    y_start = max(0, row - radius)
    y_end = min(map_height, row + radius)

    for xi in range(x_start, x_end):
        for yi in range(y_start, y_end):
            dx = xi - col
            dy = yi - row
            if dx * dx + dy * dy <= radius * radius:
                if image[yi, xi] == 0:
                    return False

    return True


def plan(target, size):
    robot_size = size
    dimensions = [0, 0, map_width, map_height]
    space = ob.SE2StateSpace()
    bounds = ob.RealVectorBounds(2)
    bounds.setLow(0, dimensions[0])
    bounds.setLow(1, dimensions[1])
    bounds.setHigh(0, dimensions[2])
    bounds.setHigh(1, dimensions[3])
    space.setBounds(bounds)
    si = ob.SpaceInformation(space)
    si.setStateValidityChecker(ob.StateValidityCheckerFn(isStateValid))
    pdef = ob.ProblemDefinition(si)

    start = ob.State(space)
    start().setX(robot_position[0])
    start().setY(robot_position[1])
    start().setYaw(robot_position[2])
    goal = ob.State(space)
    goal().setX(target[0])
    goal().setY(target[1])
    goal().setYaw(np.pi)
    pdef.setStartAndGoalStates(start, goal)
    pdef.setOptimizationObjective(ob.PathLengthOptimizationObjective(si))
    planner = og.SORRTstar(si)
    planner.setRange(30)
    planner.setProblemDefinition(pdef)
    planner.setup()
    solved = planner.solve(1.0)

    if solved:
        sol_path = pdef.getSolutionPath()
        return create_numpy_path(sol_path.printAsMatrix())
    return None
```

Con esto obtenemos una secuencia de coordenadas a seguir para llegar al destino, asegurandonos de no ir por zonas donde nuestro robot no puede pasar, por ejemplo entre las patas de los estantes que es muy cerrado haciendonos ir por un lateral.

<div align="center">

![shelf_dae](https://github.com/user-attachments/assets/5422c912-3d98-4d19-878b-ce076604a0f9)
</div>

# Máquina de estados

Para resolver esta práctica se ha usado una máquina de estados que son los siguientes:
* GET_PATH_TO_PALET 
* GO_TO_PALET
* LOAD_PALET 
* LEAVING_LOADING_ZONE 
* GET_PATH_TO_UNLOADING_ZONE
* GO_TO_UNLOADING_ZONE
* UNLOAD_PALET

#### GET_PATH_TO_PALET / UNLOADING_ZONE

En estos estados se obtiene la ruta hasta el objetivo, uno será un estante y otro un punto en la zona de descarga. En el caso de TO_PALET siempre se hace que el robot mire hacia el norte antes de obtener la ruta, ya que asi puede calcular la ruta mas óptima ya que las rutas que calcula no hace que gire sobre si mismo haciendo que tenga que desplazarse mas.

#### GO_TO_PALET / UNLOADING_ZONE

El código de estos dos estados es el mismo pero dependiendo de en que estado este el siguiente será LOAD_PALET o UNLOAD_PALET. En este estado lo que se hace es ir recorriendo todos los puntos obtenidos en el path del estado anterior, se va comprobando en todo momento la cercania a cada punto hasta estar lo suficientemente cerca para ir al siguiente punto; Cuando ya es el último punto, ya pasamos al siguiente estado.

#### LOAD_PALET / UNLOAD_PALET

Sube o baja la plataforma para mover la estantería. Antes se subir la plataforma nos aseguramos de mirar hacia el sur para evitar girar el estante o elevar el estante desde otro ángulo y poder andar con el de forma más segura. Al dejar el estante en la zona de descarga da igual en que orientación quede aunque las primeras tres quedan medianamente verticales y las otras tres horizontales.

#### LEAVING_LOADING_ZONE 

Este estado hace que el robot avance hacia delante sin tener en cuenta el mapa ya que si le ponemos que calcule la ruta desde donde alza el estante, hace que rodee los puntos del mapa (que serian las patas del estante), haciendo que se desplace más y haciendo que pueda chocar la estantería que tenemos con la de al lado. Si nos movemos un poco hacia delante podemos evitar giros y desplazarnos demás.

# Conclusión

El sistema de conseguir el path no siempre acierta y da muchos fallos, sobre todo al calcular el destino final, que aunque se imprima siempre el mismo punto final, el calculador no hace bien el path:

<div align="center">

![correcion](https://github.com/user-attachments/assets/c16761bb-4fef-4954-a0dc-fdd890b3e977)
</div>

Por este mismo problema, en el mejor de los casos podía mover dos o tres estanterías, aunque no siempre calcula tampoco la mejor ruta. Además, mientras carga con los estantes, estos se van moviendo poco a poco por el andar brusco del robot y que no logra centrarse en el centro de la estanteria antes de elevarla, haciendo que cuando deje el estante en la zona de descarga tenga que moverla manualmente, ya que si tuviera laser por ejemplo podría esquivar las patas de los estantes al dejarlo o actualizar el mapa para poder calcular una ruta mejor.

https://github.com/user-attachments/assets/9638ffdd-429d-4128-9583-ae43c3cdeb39

https://github.com/user-attachments/assets/001baffc-81ec-4a0b-bc9f-c4499ea221f8

https://github.com/user-attachments/assets/c03dedfb-61c0-48f0-85a7-cfccba5bbac0

https://github.com/user-attachments/assets/a2ebf634-8353-4ede-879d-d1ccaff85bfa



