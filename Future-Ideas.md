# Future Ideas

Ideas to speed up/improve the loop

# PueoSim 

## Split the generation of neutrinos from the detection of neutrinos

If most of the time in the pueoSim code is spent generating neutrinos rather than simulating the antenna response, we could create a database of neutrinos instead of generating them in real-time. This would make it so we would only have to simulate the antenna response against this database of neutrinos for each antenna.

First, we would need to profile the code to figure out where it spends most of the time.

Then, if the time is mostly spent in generating the neutrinos, we can look into how we could go about splitting the code.

## Run pueoSim on GPUs

Running pueoSim on GPUs could possibly increase the number of neutrinos we could generate per antenna in the same amount of time. This would allow us to get more accurate results for the vEffective - increasing the performance of the Genetic Algorithm.

Here are the notes we had on using GPUs with pueoSim:

We will want to have the same code for every neutrino and eliminate any dependencies
between then (such as the bit in the beginning that looks for where to put a CHANCEINHELL
cut).

 You can write the code for each iteration in Cuda, which is NVIDIA’s c++ to program on
NVIDIA devices, creating a kernel.

[According to h%ps://docs.nvidia.com/cuda/cuda-cprogramming-guide/index.html , CUDA C++ extends C++ by allowing the programmer to define
C++ functions, called kernels, that, when called, are executed N times in parallel by N
different CUDA threads, as opposed to only once like regular C++ functions.]. 

You assign different threads to a single routine, sharing the same code but different data outputs.

crRAND library can generate random numbers for each single thread. 

There are examples on NVIDIA. You can generate an array of random numbers that each thread reads in, or you we
might be able to generate the random numbers inline.

You can code things so you can run on CPU, GPU. Both are invoked from the kernel itself… so
you can do a unit test. Kernel code only runs on a GPU.

They were looking at the public AraSim code and saw that we use Boost in and FFT libraries.

They saw our ray tracing code and said NVIDIA has an optics toolkit raytracer. 

Randy was saying we want to group things together with as much coherency as possible. Break it down. Since
FFT is a parallel function itself, so want to put everything up to the FFT in a kernel, then the FFT,
then everything after the FFT in another kernel.

Jacob asked about whether there are other places to go for documentation, e.g. youtube
videos. 

Randy said NVIDIA, SDKs (software development kits) are well documented.
You want all threads executing same instructions but on different data. Want to avoid branches,
but you can just do what you need to do and optimize later. In places where it does branch (if
statements) you might want a different kernels for each choice maybe).

Thank you for the meeting minutes. 
Ron sent me a note this morning about something that occurred to him after the call::

"It is hard to offer advice without a really deep dive into how the software works. My initial impression of the software was far more simplistic than reality. Given that it is not possible to simply compile AraSim with nvcc due to the third party libraries involved (not straightforward to port) and the fact that there are multiple parallel sub-tasks to be carried out (FFT's, ray tracing) on each individual neutrino simulation, I would suggest the following approach:

Profile or otherwise determine what is taking up most of the execution time in the software and tackle the easiest time-consumers first. If, for example, the FFT's are taking up a large percentage of execution time, definitely start there. There is a ready-made FFT library for the NVIDIA GPU's and substituting this for the existing FFT's might be relatively easy and pay huge dividends.

Caveat: moving a lot of data between CPU and GPU can destroy any gains from GPU execution. It is best to minimize such transfers.

Porting the ray tracing to OptiX would be relatively difficult and time-consuming for the inexperienced, so I would postpone that part of the effort until it can be shown that it will be worth the effort.

Also, let us know how it is going. We may be able to offer some hints if you get stuck."


# GA Improvements

## Steady State Genetic Algorithm

Rather than simulating evolution through distinct generations, the Steady State Genetic Algorithm (SSGA) simulates creating and replacing new individuals in the population 1 by 1 - more similar to real life scenarios. 

The steady state genetic algorithm could increase both the efficiency of the loop architecture as well as decreasing the amount of individual's we will need to search through to reach convergence. This method showed great improvements in the Nebulous loop as shown here:

*Add when paper is published and has unlimited release*


## Forced Diversity

Another method from Nebulous that saw great improvements in GA performance was Forced Diversity. This setting made it so that every individual in the population was forced to be unique at all times. This means that there can't be any two of the exact same antenna in the population at once. 

Forced Diversity helps the SSGA maintain genetic diversity while exploring the parameter space, not overwhelming the population with the same individuals made through crossover/reproduction.

*Reproduction is necessarily turned off with Forced Diversity on in a SSGA*