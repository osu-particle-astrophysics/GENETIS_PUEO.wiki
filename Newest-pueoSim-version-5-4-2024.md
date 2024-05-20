## Why Update

In the pueoSim v1.1.0 version, we had some issues using our custom gains for the simulation. I asked Will about this issue, and he recommended updating to the newest version to get rid of some issues that were present in the old version.

## New Version

With the new version, you need access to more repositories to fully clone the software. Ask pueo people for this if needed.

I ran a couple test runs with the newest version, and found it was significantly slower at the start. Every run, it spends a few minutes calculating the l1 and l2 thresholds, getting the same result each time. For now, I'm just setting those variables to the constant result. I will ask Will on Monday if there is any reason we need to calculate them each time - if it could be dependent on gain?

Additionally, the main neutrino loop seems to run slower as well. From the parallelization elog post, we saw each job able to run about 240 neutrinos per second. The same test job on the newest version of pueoSim was only able to simulate 400,000 neutrinos in 3,489 seconds, or about 115 neutrinos per second.

So, if there is nothing else to be done, we may need to cut back on the number of neutrinos per individual.

I profiled this version of pueoSim to see exactly what was slower, and I found the main time increases were in the doResponse and addSignal functions.

In the offAxisResponse function, I noticed a large portion of time was spent calculating variables that weren't used.

![Screenshot 2024-05-04 174216](https://github.com/osu-particle-astrophysics/GENETIS_PUEO/assets/105832162/c6ba8449-d5a4-4601-8541-b54a9f1b18ae)

With all variables:
![Screenshot 2024-05-04 174232](https://github.com/osu-particle-astrophysics/GENETIS_PUEO/assets/105832162/c12d3cb1-38dc-46bd-934a-c627e6daef12)

Without unused variables:
![Screenshot 2024-05-04 173459](https://github.com/osu-particle-astrophysics/GENETIS_PUEO/assets/105832162/20817862-0d81-441d-ae18-d6a93eb255dd)

Combining two for loops:
![image](https://github.com/osu-particle-astrophysics/GENETIS_PUEO/assets/105832162/dbd6c4cc-dd57-4b9b-bb7b-bb823fd6f638)


I can't find any more glaring things that could be optimized. I'm going to check if the amplitudes that we evaluate are the same for every event.
It seems like they are. It goes through this loop for every event. Maybe we can just calculate these values for the antenna on the first pass, then simply read them in for the following loops? **This could save about 20%**
![image](https://github.com/osu-particle-astrophysics/GENETIS_PUEO/assets/105832162/03931f4d-75c9-4111-9fa5-05dee02cd374)

They are the same every time! I'll make an the code store and array and simply populate it through the first loop, like it does with gains.

After Removing Calculating every time:
![image](https://github.com/osu-particle-astrophysics/GENETIS_PUEO/assets/105832162/775df2b7-aaf6-467c-86c9-171a8956c53c)


## New Speed
After all of these efficiency improvements and adding in our own gains, I did a test run of 40 threads running 10,000 neutrinos each in a single job script here:

`PATH=/users/PAS1960/dylanwells1629/buildingPueoSim/runOuts`

The result was running 400,000 neutrinos in 2,004 secomds. 

So, we've gone from 115 neutrinos per second per job to 200 neutrinos per second per job!

## UPDATE
`PATH=/fs/ess/PAS1960/PSIMOUTS`

Just pulled a fresh copy on May 12, and it is way faster? Weird

Did the same improvements above for fresh pull (the neutrino's detected on the fresh pull are slightly different. This is true on the unmodified fresh pull. I think it comes from the rayTracer update - always conducting the raytracing. Probably more accurate.)
![image](https://github.com/osu-particle-astrophysics/GENETIS_PUEO/assets/105832162/71353ecc-3ff9-4765-a0bf-9e6689f372f5)

May 12th Version:

Neutrinos per second default: 218

Neutrinos per second with above optimizations: 440 ! woo!