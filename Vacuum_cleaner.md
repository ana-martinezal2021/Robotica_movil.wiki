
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

* **State 0** [_Spiral_]: This is the first state of all, the program starts with a spiral motion to try to cover the largest area around the robot without colliding. The change to the next state occurs when an obstacle is detected within a range of 40° at the front of the robot at less than 0.3 meters distance. This detection is carried out by reading the data recorded by the laser in order to compare them continuously and detect the change of distances.

* **State 1** [_Reverse_]: After performing the spiral we pass to this state in which after having detected an obstacle before, we proceed backwards with a speed of -1.5 and during a time of one second. Enough time to maneuver in the next state and to be able to continue without crashing. After this time, we move to the next state, but not before saving the time in which the change is made.

* **State 2** [_Turn_]: In this third state we perform a turn that will be random (defined in the previous state), so that the robot will turn with an angular velocity that can be between -3 and 3. This will allow it to turn both right and left with different angles each time. In this case to define the turning time we compare the time variable of the previous state with the current time variable of the moment. With this we will know that two seconds will have passed between states and, therefore, the robot will have rotated this time. Once the time has elapsed, the robot stops rotating and moves to the next state.

* **State 3** [_Fordward_]: In the latter state the robot moves forward. During this state more than one aspect is taken into account. On the one hand, it is checking if there are obstacles within 0.3m and goes to the second state if there are any. On the other hand, if it finds no obstructions within 1.5m for a random time between 3 and 6 seconds, it will set both velocities to 0 and go to the spiral state to try to cover the supposed free space.

![Diagrama_de_estados_1](https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/2faf3896-55d3-49b6-91cb-bb159d9af92e)

## Peculiarities

During the development of the practice, as usual, I had to test speeds and detection ranges of the laser in order to achieve an optimal result. In addition, trying to find solutions to cover as much surface as possible, I have implemented the second and third condition of the forward state. Initially the spiral was performed only at the beginning but I saw that doing it on certain occasions was beneficial. In addition, I tried to condition the turning state by comparing the angle 0º and 180º to know where the robot should turn looking for the largest obstacle free space. However, I have not been able to implement the latter because it generated an infinite loop that I have not been able to solve within the time limit of the practice.

Finally, I have to say that my score in a time of about 20 minutes of approximately 80. In this must be taken into account that due to the constant randomness of the robot, not always get the same results, so it is likely that sometimes it does not go as it should.

## Simulation in Unibotics

In this section, I show a small sample video of its operation:

[Demostration.webm](https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/bc0b3b52-92ec-417a-a3ee-412f06b94e3c)
