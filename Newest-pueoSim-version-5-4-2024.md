## Why Update

In the pueoSim v1.1.0 version, we had some issues using our custom gains for the simulation. I asked Will about this issue, and he recommended updating to the newest version to get rid of some issues that were present in the old version.

## New Version

With the new version, you need access to more repositories to fully clone the software. Ask pueo people for this if needed.

I ran a couple test runs with the newest version, and found it was significantly slower at the start. Every run, it spends a few minutes calculating the l1 and l2 thresholds, getting the same result each time. For now, I'm just setting those variables to the constant result. I will ask Will on Monday if there is any reason we need to calculate them each time - if it could be dependent on gain?

Additionally, the main neutrino loop seems to run slower as well. From the parallelization elog post, we saw each job able to run about 240 neutrinos per second. The same test job on the newest version of pueoSim was only able to simulate 400,000 neutrinos in 3,489 seconds, or about 115 neutrinos per second.

So, if there is nothing else to be done, we may need to cut back on the number of neutrinos per individual.

