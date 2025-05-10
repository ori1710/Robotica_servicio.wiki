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

La zona de descarga de las estanterías sera las mismas coordeadas reales en "y" pero la "x" será para las primeras 3 -1 yt las otras tres 0, para que queden tres abajo y tres arriba.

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

![shelf_dae](https://github.com/user-attachments/assets/5422c912-3d98-4d19-878b-ce076604a0f9)


