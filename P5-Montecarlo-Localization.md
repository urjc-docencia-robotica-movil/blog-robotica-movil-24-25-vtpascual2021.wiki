This wiki's page is dedicated to the last exercise of the course.

# Goal

The aim of this exercise is to develop a localization algorithm based on Montecarlo's particle filter using the robot’s laser.

# Montecarlo Algorithm
The code implements it, basically following 3 phases: 
1. **Initialization** : the particles are initialized following a random distribution inside the map limits.
2. **Propagation** : move the robot inside the world and apply the measured increments in odometry to the particle's position.
3. **Actualization** : update the sensor values to the new position (both, real and observed measures) and obtain the weights used to resample the particle population.

## Particle Initialization

For them to be random within bounds, the random position is added to the minimum possible map value (0,0,0) and multiplied by the possible range.

    x = x_min + random_value * (map_heigth - x_min)


These operations were made in map coordinates and then converted to world coordinates. Also, noise was added to obtain even more randomness.

INSERTAR INIT_CON RUIDO

There was the error of the noise, as adding it made the particles standing in the border obtain values outside map limits. It was also unnecesary as the positions were already random and no noise was needed in this step.

INSERTAR INIT_SIN RUIDO

## Particle Propagation
The propagation method implemented easy operations the obtain the increments. This was calculated by doing the difference between the previous odometry values and the actual ones. The value obtained was then added some *Gaussian Noise* 

> [!NOTE]
> The Gaussian Value added here is also called *Thermal Noise*. It is used to add randomness to the particles and avoid early convergences in the algorithm

## Particle Actualization
This part of the algorithm has different subsections:

- A **virtual laser** is calculated. It contains the supposed laser measurements of each particle. They are used to simulate the 'observed' laser beams. To obtain them, a technique called 'Ray-tracing' is applied. 

Given with the documentation, a method to obtain the virtual distance of a single particle is also given. 
The method is modified so it can proccess a set of particles. Different methods were tried:

A for loop inside the 'main' while loop. This loop called the method for every particle, storing its return value in an array.

Later, I tried operating directly with vectors inside the function (with the *numpy* library). Many errors were raised, so it was discarded.

Therefore, the first option is the one finally used. However, to make it fancier, the loop is called inside the method, returning an array with the laser measurements for each particle.

- The **weigth** is calculated. A method is coded, where two input args are accepted: real laser measurements and observed measures. It returns an array with the weight corresponding to each particle.
