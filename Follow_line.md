
![formula1_2](https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/fa86a50d-ab93-4453-9829-0dd6bf217f2e)

## Goal
The goal of this exercise is to perform a PID reactive control capable of following the line painted in the middle of the road of a racing circuit.. That is, using the programmed algorithm that we are going to have to create using the Unibotics application, where we will have 4 windows:
 * To program the code
 * A terminal to observe the traces
 * The environment simulator with the car and the circuit
 * The map that shows us the citcuit, the location of the car in it and the front car's camera image.

## Development
Before entering the main loop of the program, I have defined a series of functions that I will implement later. These are:

* _image_processing(image)_: 

## Peculiarities

During the development of the practice due to the use of PIDs, I had to test values for constants until finding the right ones. On the other hand, in order to obtain the center of the line and thus be able to compare it with the center of the image, I initially tried using cv2.moments. This uses moments to calculate the center of an outline that in our case would be the red line. However, when trying to distinguish between a straight and a curve, I was complicated because I could not get the center in the farthest part of the line to be able to anticipate. That’s why I decided to manually calculate it so I could do it further down the line.

## Simulation in Unibotics

In this section, I show a small sample video of its operation: