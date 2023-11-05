
![F1_p3](https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/7cb6e354-ca94-4035-a6f2-6b21944c292c)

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

* _image_processing(image)_: 

* _control_PID(err_straight, err_curve, pre_err)_:

## Peculiarities


## Simulation in Unibotics

In this section, I show a small sample video of its operation:
