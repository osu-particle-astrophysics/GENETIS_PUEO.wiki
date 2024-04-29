# PUEO GA Testing ([Repo](https://github.com/osu-particle-astrophysics/pueo_optimization))

Given the significant computational demands of the PUEO loop, a faster testing mechanism is needed to model the Genetic Algorithm (GA) on a smaller scale for optimization. This entails establishing a testing loop utilizing a less expensive fitness function.

The PUEO optimization repository hosts a Python implementation of our C++ GA, enhanced with additional functionalities like forced diversity, steady state, set initializations, and fixes for potential infinite loops issues. These enhancements let us examine the performance of various genetic algorithms in exploring the constrained parameter space for our horn antennas.

The testing procedure involves importing a randomly generated antenna design as a target antenna. Then, each individual in the population will be assed by how far its genes are from the genes of the target antenna. This simulation emulates the challenge of ascending towards a global maximum, and only one set of genes perfectly matches the target antenna.

Previously, Ryan devised a test loop to optimize the percentages of different operators and selection methods. Though not identical, this testing mechanism could achieve similar results, and we can repurpose its fitness function.

## Normalized, Unitless Euclidean Distance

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

## Results

`PATH=/users/PAS1960/dylanwells1629/peuo_optimization/RunData`

These results show the average of 100 trials for 6 different configurations, with each configuration using the same corresponding initial generation for each trial. 

The two different GA architectures in this test are the Generational Genetic Algorithm and the Steady State Genetic Algorithm.
The Gen GA goes through evolution with set generations, creating each from the population of the previous one. However, in Steady State, the population replaces old individuals with new ones one by one. This allows for the genes of new designs to be used in the same "generation", whereas new genetic information has to wait to be uses in a generational GA

![all_comparisons_new](https://github.com/osu-particle-astrophysics/GENETIS_PUEO/assets/105832162/08c325a6-2994-4f0c-945d-86b217d60fe2)


There is a stark difference between the performance of GA's using all selection methods and those with just tournament.

*Additionally, even though the SSGA didn't perform monstrously better in number of evaluations needed compared to the GGA, the loop architecture of a SSGA will have less downtime than a GGA. This allows for the SSGA to perform more evaluations per unit time than the GGA, so it could still improve the efficiency of the loop overall.*


### How good are certain fitness scores?

The goal of the fitness function for these runs was to get the genes to match those of this randomly generated antenna design:

`PATH=/users/PAS1960/dylanwells1629/peuo_optimization/comparisons/comparison1.txt`

[23.97720363179070446, 161.8512752808303219, 4.111407522039558948, 0.4203605077123629963, 68.77210547042868427, 15.46895966212682971, 0.2992187362967511088, 0.1650156190118197419, 0.9644092822789789299]

Here are some sample fitness scores alongside their respective genes:

| Fitness Score | Genes |
|---------------|-------|
| 0.8377        | [23.1188, 121.3653, 4.1046, 0.6527, 31.5315, 24.4416, 0.4347, 0.0673, 0.8150] |
| 0.9042        | [24.5535, 121.4432, 4.0330, 0.3798, 62.0393, 17.6226, 0.5132, 0.2074, 1.5402] |
| 0.9588        | [18.2193, 163.8586, 4.9332, 0.4671, 67.3576, 15.2641, 0.3042, 0.1570, 0.9691] |
| 0.9913        | [23.8601, 163.7533, 4.1524, 0.4215, 64.2368, 15.4869, 0.3058, 0.1647, 0.9572] |
| 0.9999        | [23.9790, 161.9147, 4.1103, 0.4203, 68.7804, 15.4725, 0.2992, 0.1650, 0.9655] |
| 1.0 (Target)  | [23.9772, 161.8513, 4.1114, 0.4204, 68.7721, 15.4690, 0.2992, 0.1650, 0.9644] |
