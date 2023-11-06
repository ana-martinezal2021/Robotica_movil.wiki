
![undefined - Imgur](https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/c98a6620-68ac-46ac-a953-f1a167366491)

## Goal
The objective of this practice is to implement the logic of the VFF navigation algorithm.

Navigation using VFF (Virtual Force Field), consists of:

* Each object in the environment generates a repulsive force towards the robot.

* Destiny generates an attractive force in the robot.

This makes it possible for the robot to go towards the target, distancing itself of the obstacles, so that their address is the vector sum of all the forces. That is, using the programmed algorithm that we are going to have to create using the Unibotics application, where we will have 4 windows:

 * To program the code
 * A terminal to observe the traces
 * The environment simulator with the car and the circuit
 * The map that shows us the citcuit, the location of the car in it and the front car's camera image.

## Development
Before entering the main loop of the program, I have defined a series of functions that I will implement later. These are:

* _laser_vector(laser)_:
This function takes data from the laser as input and calculates an average vector based on this data. Each point in the laser is converted into cartesian coordinates and then averaged to find an average laser position vector. 

* _absolute2relative(x_abs, y_abs, robotx, roboty, robott)_:
This function converts the absolute coordinates of a point into coordinates relative to the robot. It takes the absolute coordinates of the point and the absolute coordinates of the robot, as well as their absolute orientation, and returns the coordinates of the point in the coordinate system relative to the robot.

* _parse_laser_data(laser_data)_:
This function takes laser data in the form of angles and distances, and converts them into a list of shape tuples (distance, angle). The laser data is in the form of an angle and a distance, and this method converts these data into Cartesian coordinates.

In short, the code controls the movement of the robot based on the local target position, laser readings to avoid obstacles and calculated target and obstacle forces. The resulting force is used to determine the robot’s linear and angular speeds in real time. Add that in the code is commented the functionality of things

## Peculiarities
During the development of the practice, due to the use of force vectors, I had to restrict the size of these to be able to control the car well. This is because the force of attraction to the next target is much greater than the force that can generate the obstructions as repulsive force. In addition, I had to test different values to use as multiples of the components x and y of each force until getting an uptime of the car dodging cars during the circuit.

To add that in order to make the route run more smoothly I conditioned the target point to 2. This is because sometimes raising it completely would involve a collision or simply cause the car to brake and accelerate at those points removing all fluidity to the rheumatoid. It is something that I have decided to implement since the objective points are to orient the car towards where it has to go, that is,  they are fucking orientative to relizar the route, not obligatory points that has to pass the car over.

## Simulation in Unibotics

In this section, I show a small sample video of its operation:


https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/6645047a-9249-439f-8cae-b719326bbbc1


