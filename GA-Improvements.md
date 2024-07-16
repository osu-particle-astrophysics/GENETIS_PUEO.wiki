# GA Improvements

## Steady State Genetic Algorithm

Rather than simulating evolution through distinct generations, the Steady State Genetic Algorithm (SSGA) simulates creating and replacing new individuals in the population 1 by 1 - more similar to real life scenarios. 

The steady state genetic algorithm could increase both the efficiency of the loop architecture as well as decreasing the amount of individual's we will need to search through to reach convergence. This method showed great improvements in the Nebulous loop as shown here:

*Add when paper is published and has unlimited release*

### Drawbacks of steady state

The SSGA, while fast, is a very "hill-climby" evolutionary algorithm. It can be prone to getting stuck in local maxima more so than a traditional GA. To combat this issue while maintaining the rapid evolutions, we can use some more intelligent methods.

The best one found so far by Nebulous is the ALPS algorithm designed by Gregory Hornby (one of the original authors of ST5, the original project designing antennas with genetic algorithms.)

## Notes from Nebulous ALPS Implementation:

### Key Properties of the ALPS Algorithm:

- Aimed to improve the robustness of the algorithm, increasing the reliability of finding the global optima
- Key properties:
  - Several instances of the algorithm are run in parallel, each in its own age-layer
  - Each age-layer has a maximum age and it may not contain individuals older than that maximum age
  - The age of individuals is based on when the original genetic material was created from random
  - The search algorithm in a given age-layer can look at individuals in its own population and at the populations in younger age layers, but it can only replace individuals in its own population. (tournament sees the given layer and younger layers to select parents from?)
  - At regular intervals, the search algorithm in the first age-layer is restarted

### Settings:
The ALPS algorithm adds some additional hyperparameters that can be tested for performance impacts:
- Number of Layers
- Aging Scheme (linear, polynomial, exponential)
- Age Gap (Set the scale of the aging scheme)
- Inheritance Method (Do Children inherit the age of the older or younger parent)
- Move Up Replacement Method (Do we replace the worst individual or a random individual in the next layer?)
- Crossover Parent Selection  (Both tournament, or first tournament, second random?)


### ALPS Nebulous Psuedocode:

- Initialize n islands with npop/num_islands population size
- Loop
  - Pick a random island
  - Pick a random index for the island, i
  - While unique indiv is false
    - Choose an operator
    - If no valid parents (happens if all individuals in 1st layer are older than limit)
      - Reinitialize first layer
      - Try to move up each individual as they're reinitialized
    - Select first parent from tournament (Parents can be from this island and next lower island) (maybe try all lower islands?)
    - Select second parent from random if crossover (test both ways? make a setting.) (BOTH tournament performed better)
    - Make a new child
  - Evaluate new child
  - Try to move up individual in slot i
  - Place new child into slot i
  
### Try Move Up(i):
An individual i can replace an individual j in the next layerif (1 or 2) and (3) are True:

1. individual j is too old for its island

2. individual i has a higher fitness than individual j

3. individual j has not been moved up to its layer in the past npop evaluations

- If an individual j exists
  - Try to move up j
  - Place individual i into j's slot


***



*NOTES ON IMPLEMENTATION:*

**ONLY INDIVIDUALS UNDER THE LAYER'S AGE LIMIT CAN BE SELECTED AS PARENTS (NOT MENTIONED IN PAPER, BUT FOUND IN SOURCE CODE)**

**ALGORITHM DOESN'T USE INJECTION THROUGHOUT THE RUN, ONLY IN RESTARTING THE FIRST POPULATION**


## Forced Diversity

Another method from Nebulous that saw great improvements in GA performance was Forced Diversity. This setting made it so that every individual in the population was forced to be unique at all times. This means that there can't be any two of the exact same antenna in the population at once. 

Forced Diversity helps the SSGA maintain genetic diversity while exploring the parameter space, not overwhelming the population with the same individuals made through crossover/reproduction.

*Reproduction is necessarily turned off with Forced Diversity on in a SSGA*