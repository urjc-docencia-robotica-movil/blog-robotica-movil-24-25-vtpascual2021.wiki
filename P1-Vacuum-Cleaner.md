This wiki's page is dedicated to the first exercise of the course.

# Goal
In this project, an algorithm (with *FSM*) must be developed so that a robot can access/cover all the spaces in the map of a house.

The robot should be able to cover the maximum percentage of the map's area in the shortest time possible. At the end of the explanation, a video will be displayed, showing the behavior the robot has with my solution.

# First approach 

One of the first problems that arise is that the robot does not know where it is on the map (it does not self-localize), so a *pseudo-random algorithm* must be implemented. The algorithm must follow a **F**inite **S**tate **M**achine (FSM), so its design is the basic priority.

## FSM

The initial diagram (as shown in the image below) had only **3 different states**. Each state made the robot to behave in a certain way:
* TURN: makes a spiral until it bumps with an object
* BUMP: reduces lineal and increases angular velocities in a small period of time (random), so it re-orientates in a different direction. When the time has passed, it changes state.
* STRAIGHT: reduces angular (to 0) and increases lineal velocities in a small period of time (random), to move to another zone of the map.

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p1_images/FSM_1.svg)


When in **BUMP** state, the direction chosen to rotate is:

- If it **hits** it's **left** side, **rotates** to the **right** (positive angular velocity)
- If it **hits** it's **right** side, **rotates** to the **left** (negative angular velocity)
- If it **hits** it's **center**, the direction of the turn is chosen randomly.

## Implementing the algorithm
The project is developed in **Unibotics** platform, so there are certain tools available within (Gazebo, map, console and an API).

To begin, the first thing I did was read the API as well as the hints given by the project itself. It detailed several things:

- Functions to use: with the restriction of not being able to use *sleep* or *getPose*.
  
- Possible implementations: it also explains two fairly useful algorithms to solve the project.
  1. Boustrophedon Motion (S-like shape)
  2. Spiral Motion

I have chosen the second option, as (according to the help section) it yields better results.

Now, some hints are provided. The ones I implemented on my solution are:

- Random Angle Generation: although it suggests two different ways, I used *Random Duration*

- Spiral Movement: to obtain a spiral-like movement, there are two parameters that can be modified (*Linear velocity, v* or *Angular velocity, w*).

## Random Duration for random angle

Implemented on state **BUMP**.
From the beginning, I established a fixed angular velocity for the robot. Therefore, to obtain that searched pseudo-movement, I generated a random integer (*int*) between two different values. This integer represents a counter, which will be used to change state (**STRAIGHT**) when it has a certain value.

Now, every time the robot had to turn, the number of iterations where the wheels obtain the velocity *w* is different.

## Spiral Movement

This type of movement is obtained by 
 1. Decreasing w, or
 2. Increasing v

The one used is '**2**', as not only the robot follows a spiral path, but (after some experiments, discovered) it also increases the velocity with which it makes it. This idea is what guided me when choosing between both, as the program should be as fast as possible.

## Choosing values

The values to be chosen are the velocities (lineal and angular) and the range values for the random number (responsible for the amount of iterations in each state).

The first tries had a small range of values, this caused:
- Small displacement in **STRAIGHT** state, making the robot sweep the same zone for large periods of time
- Very few iterations when in **BUMP** state, so it lasted long in that same state.

Therefore, my first thought was what would happen if the random values' range was bigger. The result was way better. However, in the majority of the experiments the robot got stuck in the '*world's dining table*'.

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p1_images/table_stuck(1).png)

I tried assigning bigger *w* values in **BUMP** state. However, I arrived to the following conclusion: the problem was not the velocity, but the number of iterations in that state. As the **STRAIGHT** state also depended on the number of iterations and they fitted well with the behavior I wanted, I subtracted a constant number to the number of iterations in **BUMP STATE**.

This showed very good results!!

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p1_images/navigate_table(2).png)

Now, the robot could navigate inside small places such as under the table, so there was now no need to use (i.e.) the laser to avoid these zones.

However, it still got stuck sometimes in places like the floor plan corners.

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p1_images/corner_stuck(3).png)

I made some trials where I incremented *w*, so it could take less to come out of these places. At first it seemed to have solve the problem 

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p1_images/w_increment(4).png)

But sometimes it got stuck, this solution was not the optimal.

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p1_images/corner_stuck(5).png)

# Second Approach

After proposing different solutions, I arrived to the conclusion that with the actual **FSM** I could not solve the problem of the robot getting stuck in every possible situation. Meaning another state was needed.

## Final FSM

The new state, **BACK**, makes the robot (every few program loops) to go backwards while rotating.

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p1_images/FSM_2.svg)

Now, the execution looked like this:

*NOTE: this screenshot has been taken after the robot spending some time in the upper left corner. It successfully came out by its own after a few iterations* 

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p1_images/back_state(6).png)

## Final Touches

The navigation algorithm works now so much better than before **BACK** state. 

Finally, to polish the execution and make it faster, the *v* velocity in **STRAIGHT** state is increased.

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p1_images/v_increment(7).png)


# Execution's Video
Click [here](https://drive.google.com/file/d/10I43dUskele78Z7Tb0C3b1ly-yVBcUsm/view?usp=drive_link) to see the video in Google Drive
