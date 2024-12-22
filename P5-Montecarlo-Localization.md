This wiki's page is dedicated to the last exercise of the course.

# Goal

The aim of this exercise is to develop a localization algorithm based on Montecarlo's particle filter using the robot’s laser.

# Montecarlo Algorithm
The code implements it by basically following 3 steps: 
1. **Initialization** : the particles are initialized following a random distribution inside the map limits.
2. **Propagation** : move the robot inside the world and apply the measured increments in odometry to the particle's position.
3. **Actualization** : update the sensor values to the new position (both, real and observed measures) and obtain the weights used to resample the particle population.

---

## Particle Initialization

For them to be random within bounds, the random position is added to the minimum possible map value (0,0,0) and multiplied by the possible range.

    x = x_min + random_value * (map_heigth - x_min)


These operations were made in map coordinates and then converted to world coordinates. Also, noise was added to obtain even more randomness.

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p5_images/init_con_ruido.png)

However, after thinking it through, the noise addition was not needed. It made the particles standing in the border obtain values outside map limits. It was also unnecesary as the positions were already random, making it redundant.

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p5_images/init_sin_ruido.png)

---

## Particle Propagation
The propagation method implemented easy operations the obtain the increments. This was calculated by doing the difference between the previous odometry values and the actual ones. The value obtained was then added some *Gaussian Noise* 

> [!NOTE]
> The Gaussian Value added here is also called *Thermal Noise*. It is used to add randomness to the particles and avoid early convergences in the algorithm

---

## Particle Actualization
This part of the algorithm has different subsections:

- A **virtual laser** is calculated. It contains the supposed laser measurements of each particle. They are used to simulate the 'observed' laser beams. To obtain them, a technique called 'Ray-tracing' is applied. 

With the documentation, a method to obtain the virtual distance of a single particle is given. 
I modified it, so it could process a set of particles. Different approachs were tried out:

1. First, a for loop inside the 'main' while loop. This loop called the method for every particle, storing its return value in an array. Thinking how it could be improved, it only occurred to me doing it with vector operations:

2. I tried operating directly with vectors inside the function (with the *numpy* library). Many errors were raised, so it was discarded.

Therefore, the first option is the one finally used. To make it fancier, the *for loop* is called inside the method (' *get_virtual_laser()* ' ), returning an array with the laser measurements for each particle. However, I had some problems when managing the index of the array in the function ' *virtual_laser_beam* ', which works in map coordinates. I added a new condition which prevented the array to analyze invalid positions by returning a INVALID_POS value to its caller method. There, when processing a INVALID_POS case, it assigned a very high value for the distance to the equivalent world coordinates, preventing the assignation of high weights to those cells.

- The **weight** is calculated. A method is programmed, where two input arguments are accepted: real laser measurements and observed measures. It returns an array with the weight corresponding to each particle. To do so, the **Manhattan Distance** was obtained for every laser measure for each particle.

Example, 300 particles in total and 3 laser beams makes up to 900 measures. The for every particle, the mean value between the three lasers is obtained, to represent the distance with a float type of data so it can be compared to the other particles.

Once the return values are returned, they are stacked (numpy function ' *column_stack* ' ) to the array containing the particles, so they could be visualized.

Aomw errors were found when implementing this method. First of all, the distances assigned in the previous phase (particles found out of map bounds) were so high that it made the operations impossible to be calculated. Depending on the execution, two errors appeared: the sum was infinite (too high values) ...

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p5_images/weight_inf.png)

... or the total value was too low (making the division when calculating the mean NaN)

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p5_images/weights_nan.png)

The solution I first tried out was to lower the distance value assigned when calculated the beam.

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p5_images/particulas_pesos.png)

However, this seemed a bad approximation and also it did not resolve a very important problem that arose later. The problem in question is that particles that fell on obstacles where also been taken into account when *'resampling'*. this is a very serious problem, as in many executions, the particles converged inside them (big and serious mistake). To solve it, I changed '*update_weights*' to add a condition where, if a particle had 'OBSTACLE_VALUE' in the map or it fell out of bounds, it assigned a very low non-zero weight. This meant that the 'particle' array containing the coordinates was also needed as an input argument.

- The **resampling** is made. The goal of resampling is to obtain the particle that best fits the real robot location. The logic inside the method is done with the **Roulette Algorithm**:

1. The cumulative sum of the particle weights is calculated. Easily done with the numpy function 'cumsum()'.
2. The biggest value of the sum noted. This value matches with the last value in the array, as it is the logic of a cumulative sum.
3. A random value in a uniform distribution (between 0 and 1) is obtained and multiplied by the previous number ('max_val') so it scaled.
4. The particle that has the value in the cumulative sum nearer is inserted in the new set of particles. 

The steps 3 and 4 are repeated for as many particles there are.

The first time running the code with this method this happened:

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p5_images/conerge_en_una.png)

Although far away from the searched position, it did converged. To make it converge closer, the number of laser beams studied in the exercise was doubled (from 3 to 6).

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p5_images/primera_converge.png)

As I saw a big improvement, the number of laser beams was now raised from 6 to 8 and the number. However, the number of operations needed now was too big for the process to do in only one iteration. This made each iteration too long:

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p5_images/tiempos_conv_en_dos.png)

Being the longest ever registered of at least 2 seconds:

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p5_images/no_paralelo.png) 

### Parallelizing

The problem of the iterations been too long is not only the visualization of the code/efficiency but also the accuracy. To decrease it, parallelization had to be done. The question was where. 

To see which part of the code was slower, different time marks were printed out.

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p5_images/buscando_tiempos.png)

The times printed correspond to:
1. Total iteration time
2. Time used in 'propagation'
3. Time used in 'weight calculation'
4. Time used in 'resampling'

It is easily seen that obtaining weights is by far the most expensive operation. This was the method needed to be parallelized.
To do it, a pool of processes was initialized, using every CPU in the computer and the 'parallel_update_weights()' method was created, which called 'update_weights'.

Now, the times measured were:

![](https://github.com/urjc-docencia-robotica-movil/blog-robotica-movil-24-25-vtpascual2021/blob/main/p5_images/si_paralelo.png)

# Execution Videos

To make the robot move in a not-uniform way a **Bump and Go** logic is used. If not, if the robot moves (e.g.) describing circles in a more or less symmetric space, the algorithm can lead to errors. 

For example, in this [video](https://drive.google.com/file/d/1gWkXPyXuPJ07b1951sqgDGw3xZVXkWA0/view?usp=sharing), the algorithm is not able to predict the location.

If another navigation algorithm is used (as the Bump and GO, but its first state is to also describe circumferences) a very good result is obtained, as in this [video](https://drive.google.com/file/d/1WsCbWzO_HGcbgeqLQzVNM5XGYgoG2b90/view?usp=sharing).

Finally, a Bump and Go algorithm, but now the robot does not do circular paths. The final result is shown in this [video](https://drive.google.com/file/d/1RjnZ3WJzACWtn_OnHLRDaTWgZIr3Bk-k/view?usp=drive_link). It is easily observed that this last execution also converges much faster than the previous 2.