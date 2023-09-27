
![roomba](https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/b4c0b49f-359e-4670-a299-61a9cdf26a43)

## Goal
The main objective will be to cover the largest area of ​​a house implementing the logic of a navigation algorithm for an autonomous vacuum. That is, using the programmed algorithm that we are going to have to create using the Unibotics application, where we will have 4 windows:
 * To program the code
 * A terminal to observe the traces
 * The environment simulator with the robot
 * The map that shows us the surface we are covering.

## Development
Before entering the main loop of the program, I have defined a series of functions that I will implement later. These are:

* _parse_laser_data()_: serves to convert the data that the laser carried by the robot gives us into a vector composed of the distance to an object and the angle at which it is. This will be used to avoid obstacles in the house when we are at a certain distance from them, losing as little surface area as possible.

My algorithm is based on a state machine composed of the following 4 states:

* **State 0** [_Spiral_]: 
* **State 1** [_Reverse_]:
* **State 2** [_Turn_]:
* **State 3** [_Fordward_]:

![Diagrama_de_estados_1](https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/2faf3896-55d3-49b6-91cb-bb159d9af92e)

## Peculiarities

## Simulation in Unibotics
