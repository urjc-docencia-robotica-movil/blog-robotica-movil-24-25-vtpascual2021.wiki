This wiki's page is dedicated to the second exercise of the course.

# Goal
This project's goal is to implement a **follow-line algorithm** with a **controller** for a race car.

The car should go around the path in the lowest time possible. There are different circuits (x in total), each of them with its own difficulties.

*NOTE:* the implementation's video at the end of this page shows the performance of the car in the **simple world**.

# Designing the controller

## General overview

The first thought when designing the controller is to determine its type. For this type of exercise, a position controller is the best option, given that the goal is to stay on the line. 

The controller is made up of 3 components:
- Proportional (*P*): provide a fast response correcting erratic behavior
- Integral (*I*): correcting possible future errors when in stationary state
- Derivative (*D*): smoothing the oscillations in transitory state

Each of this three components is represented by a **gain** (*K*), multiplied by the error. Follows the formula:

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p2_images/pid_formula.png)

The gains are obtained by *trial-error* method. 

## First trials

On this first approach, I set it as a **PD controller**, leaving out the integral part. This is because it is really sensitive and difficult to work with, as well as not always necessary. Therefore, I wanted to first see how it worked without it.

