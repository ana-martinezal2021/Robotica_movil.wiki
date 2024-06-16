
![Screenshot from 2024-06-16 20-35-06](https://github.com/ana-martinezal2021/Robotica_movil/assets/92941166/f20cdc4e-59e2-46db-84b2-8272b9570f85)

## Goal
The objective of this practice is to implement the logic of a Gradient Path Planning (GPP) algorithm. Global navigation through GPP, consists of:
* Selected a destination, the GPP algorithm is responsible for finding the shortest path to it, avoiding, in the case of this practice, everything that is not road.

* Once the path has been selected, the logic necessary to follow this path and reach the objective must be implemented in the robot.

With this, it is possible for the robot to go to the marked destination autonomously and following the shortest path.
## Development

As you can see in the code, my practice is divided into different phases with their respective functions. These phases are as follows:

- Creation of the gradient: The expandGradient() function expands a node in a grid by first checking if the node has already been expanded to avoid duplications. It unpacks the coordinates and cost of the node and then scans its 8 neighbors, making sure they are within the boundaries of the map. It skips the current node and computes the coordinates of the neighbors, checking if they are traversable on the grid. If the neighbor is orthogonally adjacent, it increases the cost by 1; if it is diagonal, it increases the cost by 1.9. It updates the cost in the grid and adds the neighbor to the priority queue if it is not an obstacle; if it is an obstacle, it marks it with a high cost (1000) and adds it to an obstacle list (which should be globally defined).

- Expanding walls: The expandWalls() function takes a list of obstacles and expands their influence in a radius of 3 cells around each one, marking these adjacent cells as inaccessible (with a cost of 1000) in the grid. It makes sure not to modify cells outside the boundaries of the map and avoids repeatedly expanding over the same cells by using an expandedWalls list that tracks the already processed cells.
  
- Navigation: The navigation() function determines the next local target for a vehicle by scanning cells in a radius of 5 around its current position, looking for the cell with the lowest cost that is not an obstacle. It converts this cell into a global target (nextTarget), and then translates it into coordinates relative to the vehicle (local_target). Finally, it returns the local target, the next global target and the current position of the car.

Finally, a while loop is executed until the distance to the final target is less than 2 units. At each iteration, the position of the vehicle is updated, the next local target is determined, and the linear and angular velocities of the vehicle are adjusted. Finally, it calculates the distance to the final target and, once the threshold is reached, stops the vehicle by setting its velocities to 0.

## Peculiarities
The most important problems in the development of the code were the following:
- Having to perform wall/obstacle thickening to avoid collisions and to be able to navigate safely.

- Inverting the coordinates due to the car axes in Gazebo not complying with REP103 or passing the coordinates several times from the map model to the Gazebo world and vice versa.

## Simulation in Unibotics
Below I show two simulations at two different points on the map to demonstrate cab operation with gradient-based global navigation.

[First simulation](https://urjc-my.sharepoint.com/:v:/g/personal/a_martinezal_2021_alumnos_urjc_es/Eb7UQ03EeptDpF-42CZSZi8B0Ry_FjDWZlaNkFScl-QqXw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=OFzTW2)

[Second simulation](https://urjc-my.sharepoint.com/:v:/g/personal/a_martinezal_2021_alumnos_urjc_es/ETvhBJYJ54NKnuLm1Aj2b9UBL6PxxnjiWKe_WxjtdqhkNw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=h8eXbb)



