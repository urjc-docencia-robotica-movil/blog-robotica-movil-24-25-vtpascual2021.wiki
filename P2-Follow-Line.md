This wiki's page is dedicated to the second exercise of the course.

# Goal
This project's goal is to implement a **follow-line algorithm** with a **controller** for a race car.

The car should go around the path in the lowest time possible. There are different circuits (4 in total), each of them with its own difficulties.

*NOTE:* the implementation's video at the end of this page shows the performance of the car in the **simple world**.

# Designing the controller

## General overview

The first thought when designing the controller is to determine its type. For this type of exercise, a position controller is the best option, given that the goal is to stay on the line. 

Every controller is made up of 3 components:
- Proportional (*P*): provide a fast response correcting erratic behavior
- Integral (*I*): correcting possible future errors when in stationary state
- Derivative (*D*): smoothing the oscillations in transitory state

Each of this three is represented by a **gain** (*K*), multiplied by the error. Follows the formula:

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p2_images/pid_formula.png)

The gains are obtained by *trial-error* method. 

As a first approach, I set it as a **PD controller**, leaving out the integral part. This is because it is really sensitive and difficult to work with, as well as not always necessary. Therefore, I wanted to first see how it worked without it.

# First trials

During the first executions, the car could not get past the first turn (it continued straight, not paying attention to the line). In case it was an error from the controller, I tried:
- adjusting gains: increasing the P gain (**Kp**), for a faster response.
- adjusting velocities: decreasing the linear velocity (**v**) and increasing the angular velocity (**w**).

Nothing worked. I came to the conclusion that the *problem* was not the controller, but the way in which I *processed the line to follow*.

## Follow-line problem

To decide in which direction the car has to turn, I had the following idea: count the number of pixels in a row (more or less in the center of the image), depending on their position regarding the center column of the image. Once I knew which half of the image (left or right side) had more red pixels, it turned applied a certain *w*, based on the controller.

Although this way of deciding the turning direction is good, it is not enough for tight curves. This is because the line is deviated form the center, making it to not work correctly.

To solve this problem, I implemented a new function to the code. This function, instead of just counting the number of pixels in a single row, counts them in a number of them. Once it knows how many pixels there are in the left and right side, it calculates the average. 

*NOTE:*  by giving the average of red pixels by row, the rest of the code works exactly the same (abstraction), giving the impression of only 1 row being processed.

### Filtering the image

The car has a camera, which provides an image in **BGR** (blue-green-red). Processing the image in this format sometimes can give errors, as it is very limited to only the color channels. Therefore, from a beginning, the code implemented a function to transform the image processing from BGR to **HSV**, making it easier to isolate certain colors. There are 3 different values:

- H, Hue: refers to the type of color, measured in degrees from 0 to 180.
- S, Saturation: intensity of the color, from 0% (gray) to 100% (full color).
- V, Value: refers to the brightness, from 0% (black) to 100% (full brightness).

For making the conversion and processing the image, the library *cv2* was used (**OpenCV**).

The first thing needed is the range of the colors to process. After some investigation, I found out that red has a hue around 0º/180º. This means, 2 different ranges are needed to get the line (the ones defined in this exercise are: from 0 to 8, and from 172 to 179). Also, the values for *saturation* and *value* are:
- in the lower cases (0 and 172), low *s* (100) and low *v* (20)
- in the higher cases (8 and 179), maximum *s* and *v* (255)

This ranges are used to set the *binary mask*. This is used to set the pixels that fall inside the range to white (255) and the ones who do not, to black (0). This mask is applied to the image, keeping the parts where the mask is white (only the red line). If printed out the resulting image, it shows a black background with a white line (corresponds to the red line to follow).

The resulting binary mask is:
![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p2_images/hsv_filter.png)


If applied to the image, the red filter can also be obtained:
![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p2_images/hsv_filter(2).png)

*NOTE:*  as mentioned before, red falls in 2 different ranges, meaning two binary masks are created. Both are later combined, resulting in a final mask where all red pixels, whether light or dark, are highlighted.

# Adjusting velocities

With all, the car follows the line throughout the circuit. The problem now is increasing the speed, as with the velocities used to prove the image filtering and the controller works are really low.

It took almost 700 seconds to complete one lap (more than eleven minutes):

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p2_images/first_lap_complete.png)

To make it faster, I arrived to the conclusion that two different sections were needed:

1. Straight line: when a straight line is detected, apply high linear speed and reduce to 0 the angular speed, reducing the possibility of loosing the line or oscillations.

2. Curves: when turning, make a small increase in the linear velocity (as a big one can make the car to loose the line), and also give a base angular velocity and apply the controller on it.

# Adjusting the controller

After increasing the velocity, something occurred: an offset appeared after making a long turn, stabilizing around it. This meant the integral part of the controller needed to be non-zero, making it a **PID controller**. 

On the first trial, with a very **small** integration gain (**Ki**), it took the car less than half the time to complete one lap. In other words, it was a success.

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p2_images/pid_controller.png)

# Loosing path

When loosing the line, the car makes a recovery maneuver. It enters in **Lost** state, where for 30 iterations, has a constant linear and angular velocity.

Click [here](https://drive.google.com/file/d/1lwVPqc6qoSkisnE6z4MdZOKntdqtyPTo/view?usp=sharing) to see the video in Google Drive of a complete lap where it has lost the line at some point.

# Execution's video

Click [here](https://drive.google.com/file/d/1ANuAekXW97l6wckJ1muW0UWIz_4SH4V0/view?usp=sharing) to see the video in Google Drive where it never enters in *lost* state.