# GA Improvements

## Steady State Genetic Algorithm

Rather than simulating evolution through distinct generations, the Steady State Genetic Algorithm (SSGA) simulates creating and replacing new individuals in the population 1 by 1 - more similar to real life scenarios. 

The steady state genetic algorithm could increase both the efficiency of the loop architecture as well as decreasing the amount of individual's we will need to search through to reach convergence. This method showed great improvements in the Nebulous loop as shown here:

*Add when paper is published and has unlimited release*


## Forced Diversity

Another method from Nebulous that saw great improvements in GA performance was Forced Diversity. This setting made it so that every individual in the population was forced to be unique at all times. This means that there can't be any two of the exact same antenna in the population at once. 

Forced Diversity helps the SSGA maintain genetic diversity while exploring the parameter space, not overwhelming the population with the same individuals made through crossover/reproduction.

*Reproduction is necessarily turned off with Forced Diversity on in a SSGA*