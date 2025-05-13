# Objetivo

El objetivo de esta práctica es implementar la lógica que permite a un robot logístico entregar estanterías en el lugar requerido utilizando su ubicación. El robot cuenta con un mapa y conoce su ubicación actual en él. El objetivo principal será encontrar el camino más corto para completar la tarea.

# Escenario
El robot que se usa es un robot de tracción diferencial y dispone de una plataforma elevadora que mide 0.3x0.3 metros. Se encuentra en el almacén 1, el cual consta de 6 estanterías ubicadas en las siguientes coordenadas, con sus correspondientes coordenadas en píxeles en la imagen del mapa dado:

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

La zona de descarga de las estanterías será la misma coordenada real en "y", pero la "x" será "-1" para las tres primeras y "0" para las otras tres, de modo que queden tres estanterías abajo y tres arriba.

# Open Motion Planning Library

OMPL es una biblioteca para la planificación de movimiento basada en muestreo, que ofrece muchos algoritmos de planificación de última generación como PRM, RRT, KPIECE, etc. En nuestro caso hemos usado SORRTstar, cuyas claves principales son el State Validity Checker, el Planner y el Path, que lo obtenemos con lo siguiente:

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

Con esto obtenemos una secuencia de coordenadas a seguir para llegar al destino, asegurándonos de no pasar por zonas donde nuestro robot no puede circular, por ejemplo, entre las patas de los estantes, que es un espacio muy estrecho. Por eso se opta por ir por un lateral.

<div align="center">

![shelf_dae](https://github.com/user-attachments/assets/5422c912-3d98-4d19-878b-ce076604a0f9)
</div>

# Máquina de estados

Para resolver esta práctica se ha usado una máquina de estados, que son los siguientes:
* GET_PATH_TO_PALET 
* GO_TO_PALET
* LOAD_PALET 
* LEAVING_LOADING_ZONE 
* GET_PATH_TO_UNLOADING_ZONE
* GO_TO_UNLOADING_ZONE
* UNLOAD_PALET

#### GET_PATH_TO_PALET / UNLOADING_ZONE

En estos estados se obtiene la ruta hasta el objetivo: uno será un estante y otro un punto en la zona de descarga. En el caso de TO_PALET, siempre se hace que el robot mire hacia el norte antes de obtener la ruta, ya que así puede calcular una ruta más óptima. Esto se debe a que los caminos generados no implican que el robot gire sobre sí mismo, evitando desplazamientos innecesarios.

#### GO_TO_PALET / UNLOADING_ZONE

El código de estos dos estados es el mismo, pero dependiendo del estado actual, el siguiente será LOAD_PALET o UNLOAD_PALET. En este estado, se recorre cada punto obtenido en el path del estado anterior. Se va comprobando en todo momento la cercanía a cada punto hasta estar lo suficientemente cerca como para avanzar al siguiente. Cuando ya se ha alcanzado el último punto, se pasa al siguiente estado.

#### LOAD_PALET / UNLOAD_PALET

Este estado sube o baja la plataforma para mover la estantería. Antes de subir la plataforma, nos aseguramos de que el robot mire hacia el sur, para evitar girar el estante o elevarlo desde otro ángulo, lo que permite transportarlo de forma más segura. Al dejar el estante en la zona de descarga, no importa en qué orientación quede, aunque las tres primeras quedan medianamente verticales y las otras tres, horizontales.

#### LEAVING_LOADING_ZONE 

Este estado hace que el robot avance hacia delante sin tener en cuenta el mapa, ya que si le indicamos que calcule la ruta desde donde alza el estante, tenderá a rodear los puntos del mapa (que serían las patas del estante), lo que genera desplazamientos innecesarios y puede provocar choques con las estanterías cercanas. Si nos movemos un poco hacia delante, podemos evitar estos giros y desplazamientos extra.

# Conclusión

El sistema de obtención del path no siempre acierta y presenta muchos fallos, sobre todo al calcular el destino final. Aunque se imprima siempre el mismo punto final, el planificador no genera correctamente el path:

<div align="center">

![correcion](https://github.com/user-attachments/assets/c16761bb-4fef-4954-a0dc-fdd890b3e977)
</div>

Por este mismo problema, en el mejor de los casos se lograba mover dos o tres estanterías, aunque no siempre se calculaba la mejor ruta. Además, mientras se transportan los estantes, estos se van moviendo poco a poco debido al andar brusco del robot, que tampoco logra centrarse adecuadamente en el centro de la estantería antes de elevarla. Esto provoca que al dejar el estante en la zona de descarga, haya que moverlo manualmente. Si el robot tuviera, por ejemplo, un láser, podría esquivar las patas de los estantes al dejarlos o actualizar el mapa para poder calcular una mejor ruta.

https://github.com/user-attachments/assets/9638ffdd-429d-4128-9583-ae43c3cdeb39

https://github.com/user-attachments/assets/001baffc-81ec-4a0b-bc9f-c4499ea221f8

https://github.com/user-attachments/assets/c03dedfb-61c0-48f0-85a7-cfccba5bbac0

https://github.com/user-attachments/assets/a2ebf634-8353-4ede-879d-d1ccaff85bfa



