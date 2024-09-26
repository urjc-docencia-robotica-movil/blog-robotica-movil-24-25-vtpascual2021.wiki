# Vacuum Cleaner

This wiki's page is dedicated to the first exercise of the course.


## Goal
In this project, an algorithm (with *FSM*) must be developed so that a robot can access/cover all the spaces in the map of a house.

The robot should be able to cover the maximum percentage of the map's area in the shortest time possible. At the end of the explanation, a video will be displayed, showing the behavior the robot has with my solution.


## First approach 

One of the first problems that arise is that the robot does not know where it is on the map (it does not self-localize), so a *pseudo-random algorithm* needs to be implemented.

The project is developed on the **Unibotics** platform, so there are certain tools available within it.

## Initial Ideas
To begin, the first thing I did was read the **help?** section of the project itself. It details several things:

- Functions to use: with the restriction of not being able to use *sleep* or *getPose*.
  
- Possible implementations: it also explains two fairly useful algorithms to solve the project.
  1. What was it???
  2. Moving in spirals

For now, I have chosen the second option, as (according to the help section) it yields better results.
