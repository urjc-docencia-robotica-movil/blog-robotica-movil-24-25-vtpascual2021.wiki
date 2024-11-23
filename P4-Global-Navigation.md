This wiki's page is dedicated to the first exercise of the course.

# Goal

This project's goal is to implement a **global navigation algorithm** based on **Gradient Path Planning** (GPP).

To visualize it, a car should move "*autonomously* " between commanded targets thanks to the algorithm.

> **Note** : the implementation's execution video is at the [end]() of this page.

# Gradient Path Planning

Is a method of *Motion Planning*, where a sequence of configurations are found so the robot moves from source to destination. This method in particular works with 'potential fields': navigate through obstacles is really expensive while the target locates in the least expensive point. When combined, a slope-like map is created, giving the robot a short and optimized path towards the target.

It can be implemented in various ways. In this exercise, **Wave Front Algorithm** is used to achieve it.

## Wave Front Algorithm

Based on *Breadth-first search* (BFS), works by giving weights to a cell grid depending to their distance to the target. The target is always assigned cost 0, and the highest cost equals the number of cells between the target and the furthest possible distance (grid's limit).

When seen graphically, the result seems a propagating wave, therefore the name.

## Implementing Wave Front

In the exercise, this is achieved thanks to a **priority queue**: in each iteration a cost is assigned to each cell by adding up 1 (distance between cells) and to the cost of the previous cell. This could also be implemented with a 'normal queue', but the priority queue processes first 'cheaper' cells. 

To analyze each cell, a while loop is done, where the first cell processed is the destination (target), and it continues iterating until the car's position is reached (origin) or until the queue is empty (no more cells left). This last condition is a safety method to avoid infinite iterations when the robot is not found.




