This wiki's page is dedicated to the third exercise of the course.

# Goal
The goal of this project is to implement a Local Navigation system using VFF.

# VFF
VFF or Virtual Force Field is a local navigation algorithm. In this exercise it is used to guide a race car along a circuit while avoiding obstacles near it.

To achieve this two vectors are defined:
- **Attractive vector** : points to the target
- **Repuslive vector** : points to the opposite direction of nearest obstacle

By combining both of them with a weighted vectorial sum, the direction to which the robot has to move is obtained (**Total force**).

The *weights* or *scale factors* are alpha and beta in the following equation:

<img src="https://github.com/user-attachments/assets/18f6b65a-ecf9-4263-ac21-f0875115fcce" width="300">

However, due to the forces being vectorial, each of the weights has **two different components**:

<img src="https://github.com/user-attachments/assets/9df1fb9c-7372-4ab9-a68d-bd30f670b646" width="200">

# Defining forces

In order to implement VFF, the first (and essential) thing to do is define the different forces:

## Repulsive Force

It is obtained from the distances to the objects nearby and the scale factor. The API in this exercise provides laser data to get the distances. A problem arises, as the data is given as an array of 180 values (corresponding to the range of the sensor) and only 1 measure is needed for the algorithm. Therefore, to obtain a single force, the following code structure is implemented:

Firstly, laser data is parsed, returning 2 arrays with values for each measure: one for the coordinates and one for the distance to each coordinate

Secondly, a list (of 180 elements) is created. In this list, each element contains a pair of values (x, y), result of doing an operation involving both the distance and coordinates obtained in the previous step. They represent the individual (repulsive) force each point in the laser range makes on the car. Many different implementations on ways of how the forces affect the car exist (they depend on how the distance is treated). I tried two:

1. Force depends on the inverse of the distance

2. Force depends on the inverse of the squared root of the distance.

In both approaches, when closer to the obstacle, the resulting *individual* force is bigger. This is important as nearby obstacles are more dangerous (no matter their size) than furthest.

<img src="https://github.com/user-attachments/assets/24696b0e-396f-41e7-b74e-4ae179dee481" width="400">

Although in the previous graph not a big difference is observed, in practice, the purely inverse approach presented a more abrupt reaction when an obstacle was too close. This made the car take more ' *dangerous* ' turns, sometimes resulting in a crash.

As a single repulsive vector is needed, once every force is in the list, their mean is returned.

> [!NOTE]
> The value returned is the mean of the forces, **not** the mean of the distances. If to get the mean force the mean distance is used, small but very close obstacles will not be taken into account.

## Attractive Force

For the car to move through the circuit, the exercise implements a list of targets placed as checkpoints. The attractive force is represented by the vector that joins the actual position of the robot (different in each iteration) and the position of the next target.

In this step, I had some problems due to how I treated the force.

### First Approach

As no operations are needed (except for the scaling part) for this vector I added both forces directly to obtain the total force: the scaled-by-alpha-attractive force and the mean-repulsive force.

When executing the code, the robot had unpredictable behavior. But, after some debugging, realized that the coordinates from target were absolute. This means that the values obtained were in world-reference, and they were needed relative to the robot.

Now, the car advanced through the circuit. However, when arriving to a specific point in the circuit, the robot made an abrupt turn and bumped into the wall. To understand what was happening, first the way the velocities are obtain needs to be explained.

### Applying velocities and Clamping

The method 'direction2vel' implements a way of transforming the *total force vector* (x_f, y_f) into a velocity. Many ways of doing the conversion were tried throughout the process of solving the previous problem.

First, the linear velocity (*v*) was a constant and the angular velocity (*w*) was assigned depending on the value of the arc-tangent (*atg*) of the force. It had the structure of an 'if ... elif' statement, applying directly a predefined w depending of atg. 

After a few trials of changing the possible values of w, the problem persisted. So I changed the way w was assigned.

Now, atg was also calculated and it was assigned to w (scaled by 1,5). This meant that the angle was directly the velocity applied, meaning much smoother transitions (and cleaner code). 

Even so, the problem was still the same. At this point I started focusing on the how the attractive force was calculated putting aside velocities and the repulsive vector. Revising on how the VFF algorithm worked, I bumped into the fact that the attractive vector was not being clamped, provoking that unusual drastic turn. The clamping was necessary as the target was too far away form the actual position of the robot, creating a big attractive force and consequently a even bigger total force. As w was being assigned depending on the atg, it took very high values, resulting in a very big w.

Once this was implemented, the turn was not so sudden. Next, only the scaling factors (alpha and beta) were changed in order to get the desired turn. 

### Oscillatory movements

The car, although it completed the lap, oscillated at some points of the circuit, specially after a curve. After some changes in values, I discovered that this happened because the car took high w values (following the curve) but the linear velocity stayed the same. Therefore, if incremented v, theoretically, the oscillations would be reduced. 

Nevertheless, another problem arose: for big v (necessary to reduce oscillations) the algorithm had no time to avoid obstacles which were close to targets. Therefore, the solution implemented is to apply v proportionally to the distance to the target. This helped with the problem mentioned as, when the car is getting closer to the target, v gets smaller.

> [!NOTE]
> When testing this proportional v, sometimes, when the distance to the target was too big, v was assigned also very big values. this made the car to have trouble avoiding obstacles which were **not close** to targets. This is why a clamping has been also implemented here.

# Execution Video
Click [here](https://drive.google.com/file/d/1E2HzmhC9KAD33EN7COn3UIdU3FmuOuQd/view?usp=sharing) to see the program's execution in Google Drive.
