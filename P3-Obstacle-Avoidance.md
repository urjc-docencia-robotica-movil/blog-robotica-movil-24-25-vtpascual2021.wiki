This wiki's page is dedicated to the third exercise of the course.

# Goal
The goal of this project is to implement a Local Navigation system using VFF.

## VFF
VFF or Virtual Force Field is a way of making the robot go towards a target. To achieve this two vectors are defined:
- attraction vector (points to the target)
- repuslive vector (points to the opposite direction of the nearest obstacle)

by combining both of them, the direction to which the robot has to move is obtained.

# Defining forces
The first thing in order to implement VFF is define how the obstacles are going to affect to the total force.
