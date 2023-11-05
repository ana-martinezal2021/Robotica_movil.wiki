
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

As its name indicates, it faces to perform the processing of the image that comes to us from the car camera. This consists of taking the image of the camera and on it, creating a mask where only the colors closest to the red are taken. This is because we want to focus on catching the red line of the track. 

Then we convert the pixels that are within the red color range and turn them white leaving the rest black. In this way our image becomes only the blank line. I also calculate the center of the line in the part near its horizon to calculate the error with respect to the center of the image.  I calculate two different errors in two different zones, one as a generic error for IDPs and another more distant zone to know when there is a curve and to be able to anticipate it. This function returns both errors and the filtered image.

* _control_PID(err_straight, err_curve, pre_err)_:

This function controls linear and angular speeds via PID controllers. A PID controller is based on three basic feedback controllers: proportional, derivative and integral.

For each of these is necessary a constant, each of which have to be corrected until finding the right combination to control, in this case, speeds. The formula of a PID controller is as follows and has been used in this function:

![PID+equation](https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/6e28842a-7373-44cb-a939-ac73613166cf)

This function returns the linear and angular speed corrected according to the PID or if the car is on a straight or a curve. To know the latter, we compare before making the correction if the error of the line with respect to the center of the image is greater than a range between -15 and 15. This range has been adjusted as for higher values the car is not straight or at least not straight enough.

In the main loop of the program what I do is take the image from the camera and pass it to the filtering function. Then, the error and output that returns this function I use to pass them to the PID function and to show the filtered image respectively. Finally, I control the speeds that the controller returns to the car’s engines and update variables that need to be updated at that time. These are the error before the present and the time before the present.

## Peculiarities

During the development of the practice due to the use of PIDs, I had to test values for constants until finding the right ones. On the other hand, in order to obtain the center of the line and thus be able to compare it with the center of the image, I initially tried using cv2.moments. This uses moments to calculate the center of an outline that in our case would be the red line. However, when trying to distinguish between a straight and a curve, I was complicated because I could not get the center in the farthest part of the line to be able to anticipate. That’s why I decided to manually calculate it so I could do it further down the line.

Something to keep in mind is that when testing the program in the Unibotics application, it does not always run in the same way even if it is the same code. The saturation of the application when using it remotely and the computer or laptop from where it is tested, affects the performance of the program. In my case the uploaded programs and videos will have been tested on the computers of the university since there was too much difference with my laptop.

## Simulation in Unibotics

In this section, I show a small sample video of its operation:

* This video shows a better lap time but with not so precise control due to the higher speed:

[Grabación de pantalla desde 10-15-2023 09:55:42 PM.webm](https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/92e33914-ad4d-4845-a818-9b304cee3e05)

* This video shows a worse lap time but with more precise control because the speed in curve is lower:

[Grabación de pantalla desde 10-15-2023 10:07:08 PM.webm](https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/fbb205f7-af69-4a50-9d97-1ec2eae674aa)
