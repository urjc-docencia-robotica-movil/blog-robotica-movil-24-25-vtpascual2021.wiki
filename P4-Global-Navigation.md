This wiki's page is dedicated to the first exercise of the course.

# Goal

This project's goal is to implement a **global navigation algorithm** based on **Gradient Path Planning** (GPP).

To visualize it, a car should move "*autonomously* " between commanded targets thanks to the algorithm.

> **Note** : the implementation's execution video is at the [end](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/wiki/P4-Global-Navigation#executions-video) of this page.

# Gradient Path Planning

Is a method of *Motion Planning*, where a sequence of configurations are found so the robot moves from source to destination. This method in particular works with 'potential fields': navigate through obstacles is really expensive while the target locates in the least expensive point. When combined, a slope-like map is created, giving the robot a short and optimized path towards the target.

It can be implemented in various ways. In this exercise, **Wave Front Algorithm** is used to achieve it.

## Wave Front Algorithm

Based on *Breadth-first search* (BFS), works by giving weights to a cell grid depending to their distance to the target. The target is always assigned cost 0, and the highest cost equals the number of cells between the target and the furthest possible distance (grid's limit).

When seen graphically, the result seems a propagating wave, therefore the name.

## Implementing Wave Front

In the exercise, this is achieved thanks to a **priority queue**: in each iteration a cost is assigned to each cell by adding up 1 (distance between cells) and to the cost of the previous cell. This could also be implemented with a 'normal queue', but the priority queue processes first 'cheaper' cells. 

To analyze each cell, a while loop is done, where the first cell processed is the destination (target), and it continues iterating until the car's position is reached (origin) or until the queue is empty (no more cells left). This last condition is a safety method to avoid infinite iterations when the robot is not found.

Note that a while loop was used when creating the grid. The method used to create the grid is also called inside the program's principal while loop. This means there is no reactivity in this part of the program.

When executed, the result was the one shown below:

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p4_images/mapa_wavefront.png)

### Modifications

Once the algorithm works, some modifications were needed.

1. The result shown in the previous image was done by making EVERY cell that was not an obstacle in the map given (obstacle shown black, 0; free space shown white, 255) part of the possible path. However, this is not efficient enough, as it could bump with walls. To avoid it, a condition was added, where every pixel who had an obstacle nearby it was also defined as an obstacle.

The first approach was iterating with a for loop (inside the while loop processing the queue) each possible cell neighboring each pixel, and search it any of them was marked as an obstacle. If that was the case, then the maximum cost was assigned.

However, although theoretically it worked, when more than one 'wall' was found, it entered in an infinite loop (every cell was assigned the maximum cost from then on)

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p4_images/mapa_wavefront_wall_bad.png)

To solve it, a condition was added: whenever a an obstacle has been detected nearby, that pixel is not longer added to the queue. Meaning it will not be processed again in the next iteration.

Now, the grid looked like this:

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p4_images/mapa_wavefront_walls.png)

If the whole map is processed, the final grid is the following:

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p4_images/mapa_enetero.png)

However, by taking a look, it is easily seen the costs are not evenly distributed. This is because, the function used to visualized the grid accepts only *uint8* data, and the grid is made up of *float32* data. To make the conversion between data types it was necessary to normalize the grid.

2. To normalize the grid a method was defined. This method implemented a mathematical equation applied to the whole cost grid:
![](https://github.com/user-attachments/assets/844a9643-0a48-425e-ba4f-476ed4a1250b)

A problem arises as the max value is not 255 (although it is the desired one), but a different number depending on where the target is placed. This makes the normalized grid to change the cost of the obstacles if it is placed far away from the car:

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p4_images/normalize_bad.png)

This change in the costs affects the navigation, as the costs are not well distributed. The correct formula is:

![](https://github.com/user-attachments/assets/aca28241-c016-49d2-ad4e-023697a83571)

where *MaxValue* is the biggest value stored in the grid plus 50 points (so the furthest point in the path is still cheaper than the obstacles). Now, the grid looks like this:

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p4_images/normalizar_bien.png)

Now, the path planning is finished.

# Navigation

To make the robot advance towards the target, the nearest cell with the lowest cost is searched (**map coordinates**). Once it's coordinates are obtained, a constant linear velocity is applied. What varies is the angular velocity, which is equal to three-fourths the relative angle between that cell and the actual robot's position. 

To obtain the relative angle, the arc-tangent is calculated, based on the **world coordinates** of the cell and the robot. 

Two conditions were checked in each iteration:

- Has the robot arrived to its destination? (*world coordinates*), in case this condition was not fulfilled:

- Has the robot arrived to the next target with lowest cost? (*map coordinates*)

# Execution's video

Click [here](https://drive.google.com/file/d/1ZiP2kb74Am789ClnHHfJfQ4KdJTCC-uE/view?usp=sharing) to see the program's execution in Google Drive.