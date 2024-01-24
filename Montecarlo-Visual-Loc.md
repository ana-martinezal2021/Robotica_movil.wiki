## Goal
The objective of this practice is to implement probabilistic localization to estimate the position of the robot and the model of the surrounding environment:

A. Probabilistic motion model. Due to various sources of noise (bumps, friction, imperfections of the robot, etc.) it is very difficult to predict the movement of the robot accurately. Therefore, it would be more convenient to describe this movement by means of a probability function, which will move with the robot’s movements [1].

B. Probabilistic model of sensory observation. It is related to the sensor measurements at each instant of time. This model is built by taking observations at known positions in the environment and calculating the probability that the robot is in each of these positions [2].

C. Probability fusion. This consists of accumulating the information obtained at each time instant, something that can be done using Bayes’ theorem. This fusion achieves that in each observation some modes of the probability function go up and others go down, so that as the number of iterations advances, the probability will be concentrated in only one of the modes, which will indicate the position of the robot [3].

![image](https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/20ba04c5-4862-4a86-b470-a5fa0fb045d0)



## Development
For the development we have implemented in particular the Monte Carlo algorithm which follows the following structure:

At the beginning of the program, the robot does not know where it is. However, the actual samples are evenly distributed and all weights of importance are equal. After a long time, samples closer to the current position become more likely, while samples further away become less likely. The basic algorithm is as follows:

A set of samples is initialized. These positions are equally distributed and have the same weights.

At the beginning of the program, the robot does not know where it is. However, the actual samples are evenly distributed and all weights of importance are equal. After a long time, samples closer to the current position become more likely, while samples further away become less likely. The basic algorithm is as follows:

1. Inicializar el conjunto de muestras. Sus ubicaciones están distribuidas uniformemente y tienen los mismos pesos.

2. Repetir para cada muestra hasta: 

* Mover el robot a una distancia fija y leer el sensor. 

* Para cada partícula, actualizar la ubicación. 

* Asignar los pesos de importancia de cada partícula a la probabilidad de ese sensor y leer esa nueva ubicación.

3. Crear una colección de muestras, mediante muestreo con sustitución del conjunto actual de muestras, en función de sus pesos de importancia.

4. Que el grupo se convierta en la ronda actual de muestras.

![image](https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/e454dae3-9ae4-4d39-994d-64fd2260c59e)


## Peculiarities

For a better optimization of the code I have used multiprocessing and reduce the number of laser beams that are compared to reduce the processing of data not so necessary for its correct operation. Below I show how I have done both things:

- Multiprocessing:
With this method we make sure to use all the CPUs of the computer increasing the performance of the program.

``` Python

def compute_particle_weights(laser_data, particles):
    weights = []

    with mp.Pool(N_PROCESSES) as pool:
        # Use extend instead of append to avoid creating nested lists
        weights = pool.starmap(updateWeights, zip(repeat(laser_data), particles))
    return np.array(weights)

def updateWeights(laser_data, particle):
    weigths = []
       
    particle = MAP.worldToMap(particle[0],particle[1],particle[2])

    if particle[0] < 0 or particle[1] < 0 or particle[0] >= MAP.MAP_WIDTH or particle[1] >= MAP.MAP_HEIGHT:
        weigths.append(0)
        return 0

    elif mapa[particle[1]][particle[0]] == 0:

        weigths.append(0)
        return 0

    else:
            
        particle_data = getLaserDataForParticles(particle)
        laser_data_fil = laser_data[::8]
        particle_laser_array = np.array(particle_data)
        error = np.sum(abs(np.subtract(particle_laser_array,laser_data_fil)))
        if error == 0:
            error = 0.0001
        weigths.append(1/error)
        
    return 1/error
```

- Particle Laser:
 ``` Python
def getLaserDataForParticles(particle):
    """ Returns the laser measurements for a set of particles.
        Returns a list of lists, where each inner list contains
        (x, y) points in global world coordinates for each particle.
    """  

    start_x, start_y, particle_yaw_map = particle[0], particle[1], particle[2]
    laser_distance_cells = MAX_LASER_DISTANCE * MAP.MAP_SCALE
    virtual_laser_xy = []
            
    for beam_angle in range(0, 180, 8):
        angle = particle_yaw_map + np.radians(beam_angle) - np.pi/2
        end_x = start_x + laser_distance_cells * np.cos(angle)
        end_y = start_y + laser_distance_cells * np.sin(angle)
        laser_x, laser_y = particle_virtual_laser_beam(start_x, start_y, end_x, end_y)
        virtual_laser_xy.append((laser_x, laser_y, 0))
        
    world_laser_xy = MAP.mapToWorldArray(np.array(virtual_laser_xy))
    
    return world_laser_xy

```

## Simulation

In this section, I show a small sample video of its operation:

* This video shows how the implemented algorithm is able to locate the robot using 300 particles:

[Grabación de pantalla desde 24-01-24 20:51:07.webm](https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/e797354a-9e23-48e4-a843-1a83f94297af)
