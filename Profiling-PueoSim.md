# Profiling PueoSim

Before we add the capacity for GPUs or split neutrino creation from antenna responses, we need to profile pueoSim to see where it spends most of the computation time.

## gprof profiling

```granularity: each sample hit covers 2 byte(s) for 6.65% of 0.15 seconds

index % time    self  children    called     name
                0.10    0.00     117/117         TObject::TObject() [2]
[1]     66.7    0.10    0.00     117         TStorage::UpdateIsOnHeap(unsigned int const volatile&, unsigned int volatile&) [1]
-----------------------------------------------
                                                 <spontaneous>
[2]     66.7    0.00    0.10                 TObject::TObject() [2]
                0.10    0.00     117/117         TStorage::UpdateIsOnHeap(unsigned int const volatile&, unsigned int volatile&) [1]
-----------------------------------------------
                                                 <spontaneous>
[3]     33.3    0.05    0.00                 std::map<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current>, double, std::less<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> >, std::allocator<std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double> > >::~map() [3]
                0.00    0.00     630/630         frame_dummy [4]
-----------------------------------------------
                0.00    0.00     630/630         std::map<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current>, double, std::less<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> >, std::allocator<std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double> > >::~map() [3]
[4]      0.0    0.00    0.00     630         frame_dummy [4]
-----------------------------------------------
                0.00    0.00    1260/1260        std::map<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current>, double, std::less<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> >, std::allocator<std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double> > >::map(std::initializer_list<std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double> >, std::less<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> > const&, std::allocator<std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double> > const&) [45]
[11]     0.0    0.00    0.00    1260         std::_Rb_tree<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current>, std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double>, std::_Select1st<std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double> >, std::less<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> >, std::allocator<std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double> > >::_M_get_insert_hint_unique_pos(std::_Rb_tree_const_iterator<std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double> >, std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const&) [11]
-----------------------------------------------
                0.00    0.00     945/945         std::map<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current>, double, std::less<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> >, std::allocator<std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double> > >::map(std::initializer_list<std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double> >, std::less<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> > const&, std::allocator<std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double> > const&) [45]
[12]     0.0    0.00    0.00     945         std::_Rb_tree<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current>, std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double>, std::_Select1st<std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double> >, std::less<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> >, std::allocator<std::pair<std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const, double> > >::_M_get_insert_unique_pos(std::pair<nicemc::Neutrino::L, nicemc::Interaction::Current> const&) [12]
-----------------------------------------------
                0.00    0.00       1/1           __libc_csu_init [54]
[13]     0.0    0.00    0.00       1         _GLOBAL__sub_I_main [13]
-----------------------------------------------
                0.00    0.00       1/1           __libc_csu_init [54]
[14]     0.0    0.00    0.00       1         __static_initialization_and_destruction_0(int, int) [clone .constprop.0] [14]
-----------------------------------------------
                0.00    0.00       1/1           std::_Sp_counted_base<(__gnu_cxx::_Lock_policy)2>::_M_release() [40]
[15]     0.0    0.00    0.00       1         std::_Sp_counted_ptr_inplace<pueoSim::Pueo, std::allocator<pueoSim::Pueo>, (__gnu_cxx::_Lock_policy)2>::_M_dispose() [15]
-----------------------------------------------

```

Doesn't seem to helpful. Trying another profiler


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
