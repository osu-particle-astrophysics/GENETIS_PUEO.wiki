# Profiling PueoSim

Before we add the capacity for GPUs or split neutrino creation from antenna responses, we need to profile pueoSim to see where it spends most of the computation time.


## Intel Vtune profiling

Main Time-Consuming Functions In nicemc::EventGenerator::generate

* 27.7% nicemc::Crust::IceVolumeWithinHorizon

* 22.7% pueoSim::Pueo::AddNoise

* 14.2% pueoSim::Pueo::doResponse

* 13.2% TTree::Fill

* 6.9% nicemc:EventGenerator::delayAndAddSignalToEachRX


### **nicemc::EventGenerator::generate**

![image](https://github.com/osu-particle-astrophysics/GENETIS_PUEO/assets/105832162/3231b97d-bce8-4d96-aeec-685aa03b8d0b)

*About 90% of the time is spent in the detector portion of the EventGenerator, so it might not be useful to split the event generation from detector response as event generation is so comparatively fast.*

### **Caller/Callee Sorted by CPU Time**

![image](https://github.com/osu-particle-astrophysics/GENETIS_PUEO/assets/105832162/bfbfc928-ab14-4a77-86ff-62a0fede11f4)


### How to view this profiling on OSC

* Open a vdi on OSC

* Add this path to your PATH variable: `users/PAS1960/dylanwells1629/intel/oneapi/vtune/2024.1/bin64`
  * i.e. add the following line to your ~/.bashrc: `PATH=$PATH:"users/PAS1960/dylanwells1629/intel/oneapi/vtune/2024.1/bin64"`

* Source your bashrc: `source ~/.bashrc`

* Open the Intel Vtune Gui: `vtune-gui`

* Open the project at `/fs/ess/PAS1960/buildingPueoSim/pueoBuilder/peuoSimProfiler2`
  * The previous section is from the r003hs analysis

The tutorial in the vtune gui is pretty good to figure out how to run your own analysis as well. Make sure to compile and c++ source files with the -g flag to add debugging information if you want the compiler to find source files.


## Newest version of puoeSim 05/04/2024
![Screenshot 2024-05-04 165526](https://github.com/osu-particle-astrophysics/GENETIS_PUEO/assets/105832162/65311245-7fcd-4ed0-ad30-a85379a15fcc)

### Calls in Event Generator by CPU time

![image](https://github.com/osu-particle-astrophysics/GENETIS_PUEO/assets/105832162/ed9d1849-b2f1-4abe-a30d-8d3cf42d4831)
