This wiki's page is dedicated to the third exercise of the course.

# Goal
The goal of this project is to implement a Local Navigation system using VFF.

## VFF
VFF or Virtual Force Field is a local navigation algorithm. In this exercise it is used to guide a race car along a circuit while avoiding obstacles near it.

To achieve this two vectors are defined:
- **Attraction vector** : points to the target
- **Repuslive vector** : points to the opposite direction of nearest obstacles

By combining both of them with a weighted vectorial sum, the direction to which the robot has to move is obtained (**Total force**).
The *weights* or *scale factors*  

# Defining forces
The first thing in order to implement VFF is define how the obstacles are going to affect to the total force.
