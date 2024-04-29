## PUEO GA Testing ([Repo](https://github.com/osu-particle-astrophysics/pueo_optimization))

Given the significant computational demands of the PUEO loop, a faster testing mechanism is needed to model the Genetic Algorithm (GA) on a smaller scale for optimization. This entails establishing a testing loop utilizing a less expensive fitness function.

The PUEO optimization repository hosts a Python implementation of our C++ GA, enhanced with additional functionalities like forced diversity, steady state, set initializations, and fixes for potential infinite loops issues. These enhancements let us examine the performance of various genetic algorithms in exploring the constrained parameter space for our horn antennas.

The testing procedure involves importing a randomly generated antenna design as a target antenna. Then, each individual in the population will be assed by how far its genes are from the genes of the target antenna. This simulation emulates the challenge of ascending towards a global maximum, and only one set of genes perfectly matches the target antenna.

Previously, Ryan devised a test loop to optimize the percentages of different operators and selection methods. Though not identical, this testing mechanism could achieve similar results, and we can repurpose its fitness function.

### Normalized, Unitless Euclidean Distance

$$
d_{ANE}^2 = \frac{1}{2N} \sum\limits_{i}^{N} \frac{(u_i - v_i)^2}{u_i^2 + v_i^2}
$$


$$
0 \le d_{ANE} \le 1
$$

and a value of zero denotes a perfect match in all dimensions.
Using this, we can then define a fitness score as:

$$
f(d_{ANE}) = 1 - d_{ANE} 
$$

### Results

`PATH=/users/PAS1960/dylanwells1629/peuo_optimization/RunData2`

These results show the average of 100 trials for 6 different configurations, with each configuration using the same corresponding initial generation for each trial. 

The two different GA architectures in this test are the Generational Genetic Algorithm and the Steady State Genetic Algorithm.
The Gen GA goes through evolution with set generations, creating each from the population of the previous one. However, in Steady State, the population replaces old individuals with new ones one by one. This allows for the genes of new designs to be used in the same "generation", whereas new genetic information has to wait to be uses in a generational GA

![all_comparisons_new](https://github.com/osu-particle-astrophysics/GENETIS_PUEO/assets/105832162/08c325a6-2994-4f0c-945d-86b217d60fe2)


There is a stark difference between the performance of GA's using all selection methods and those with just tournament.

*Additionally, even though the SSGA didn't perform monstrously better in number of evaluations needed compared to the GGA, the loop architecture of a SSGA will have less downtime than a GGA. This allows for the SSGA to perform more evaluations per unit time than the GGA, so it could still improve the efficiency of the loop overall.*


