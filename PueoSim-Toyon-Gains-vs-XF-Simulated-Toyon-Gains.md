## Simulating the Toyon in XF:
We're seeing weird things happen with all our antennas outperforming the toyon in pueoSim. So, maybe the way we simulate antennas in XF is different from the gain files we're comparing against?

Alex ran the Toyon Antenna's XF file with our frequency range through the xsolver simulation to retrieve gain and phase data.

`PATH=/fs/scratch/PAS1960/PUEO_Antenna`

Then, I ran the XFintoPueo script for the toyon to get the gain files in the pueoSim format to compare to the toyon's gain files that are natively in pueoSim.

`PATH=/users/PAS1960/dylanwells1629/temp_toyons2`

## Comparing the Results

### 300 MHz
|          | PSIM Toyon | XF Toyon |  Randomly Generated Design (`/fs/ess/PAS1960/HornEvoTesting2/Run_Outputs/MayTenTw3/Gain_Files/0/0`) |
|----------|----------|----------|----------|
|  vv_0_Toyon  |  0.3116  | 0.0001084   |  0.0001736    |
| vv_el_Toyon 10 degrees   | 0.9932 | 0.0001075   |   0.0006360   |
| vv_el_Toyon 40 degrees     | 0.8444   |  0.01443  | 0.002090   |
| vv_az_Toyon 10 degrees     | 0.9867   |  0.0001075 | 0.002090   |
| vv_az_Toyon 40 degrees     | 0.8152   |  0.01443  | 0.002090   |
|  hh_0_Toyon  |  0.3275  | 0.0001084   |    0.0001736   |
| hh_el_Toyon 10 degrees     | 0.9867 | 4.856   |    1.060e-10    |
| hh_el_Toyon 40 degrees     | 0.8151   |  2.378 |   3.002e-11        |
| hh_az_Toyon 10 degrees     | 0.9932 |  4.856   |    1.060e-10    |
| hh_az_Toyon 40 degrees     | 0.8444   |  2.378 |   3.002e-11        |

1000 neutrinos each same seed (probably not high enough to actually say anything about):

Toyon PSIM
2572.00886589 km^3 sr

Toyon XF
0 km^3 sr

Random
0.00924181356527 km^3 sr


