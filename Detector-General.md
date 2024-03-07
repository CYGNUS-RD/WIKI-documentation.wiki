Page maintained by: Davide Pinci

<img src="https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/cygno.png" align="right" width="200" alt="Project icon"> 

***

# Contents 
  * [LEMON](#lemon-the-large-elliptical-module-for-optical-readout)
  * [LIME](#lime-the-long-imaging-module)
  * [Info on overground data](#overground-data-tackings)
  * [Info on underground data](#underground-data-tackings)
***

## LEMON: the Large Elliptical Module for Optical readout
**History:** Detector designed and realised in 2017

 **Characteristics**:
* Field Cage: elliptical surface 200 x 240 mm<sup>2</sup> - length = 200 mm
* GEM: surface 200 x 240 mm<sup>2</sup> 50 &mu;m think - holes 50 &mu;m diametre, 140 &mu;m pitch
* Camera: [Orca Flash 4](https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/C11440-22CU%20C11440-22CU01%20Instruction%20manual_E_v.1.4.pdf) 2048 x 2048 pixels
* Lens: [Schneider Xenon](https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/XN-0.95-25.pdf) with 25.6 mm focal length and 0.95 aperture;
* Demagnification of the image: 19.25 - [geometrical acceptance](https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/omega.pdf) = 1.8 × 10<sup>−4</sup> - operating distance 525 mm;
* Photomultiplier: one 50×50 mm<sup>2</sup>2, HZC Photonics XP3392

 **Papers**:

* [Identification of low energy nuclear recoils in a gas time projection chamber with optical readout](https://arxiv.org/pdf/2007.12508)
* [A density-based clustering algorithm for the CYGNO data analysis](https://arxiv.org/pdf/2007.01763)
* [Stability and detection performance of a GEM-based Optical Readout TPC with He/CF<sub>4</sub> gas mixtures](https://arxiv.org/pdf/2007.00608)
* [Performance of Prototype of Optically Readout TPC with a <sup>55</sup>Fe source](https://inspirehep.net/files/a6ba8bcbc9cd74d81e99a545d00cba49)
* [Performance of an optically read out time projection chamber with ultra-relativistic electrons](https://arxiv.org/pdf/2005.12272)
* [Performance of Optically Readout GEM-based TPC with a <sup>55</sup>Fe source](https://arxiv.org/pdf/1905.04066)
* [MPGD Optical Read Out for Directional Dark Matter Search](https://arxiv.org/pdf/1901.04192)


**Pictures and Drawings**: [here](https://github.com/CYGNUS-RD/WIKI-documentation/tree/main/LEMON_Figures) main material for slides can be found


## LIME: the Long Imaging ModulE
**History:** Detector designed in 2018 and realised in 2019

 **Characteristics**:
* Field Cage: squared surface 330 x 330 mm<sup>2</sup> - length = 500 mm
* GEM: surface 330 x 330 mm<sup>2</sup> 50 &mu;m think - holes 50 &mu;m diametre, 140 &mu;m pitch
* Camera: [ORCA-Fusion](https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/C14440-20UP_IM_En.pdf), 2304 x 2304 pixels
* Lens: [Schneider Xenon](https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/XN-0.95-25.pdf) with 25.6 mm focal length and 0.95 aperture;
* Demagnification of the image: 39.50 - [geometrical acceptance](https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/omega.pdf) = 1.2 × 10<sup>−4</sup> - operating distance 623 mm;
* (155 x 155) &mu;m <sup>2</sup> per pixel
* Photomultiplier: four 22 mm diameter, Hamamatsu R7378


 **Pictures and Drawings**: 
[here](https://github.com/CYGNUS-RD/WIKI-documentation/tree/main/LIME_Figures) main material for slides can be found

## Overground Data Tackings
The list of all runs taken in last years is [here](https://docs.google.com/spreadsheets/d/1y7KhjmAxXEgcvzMv9v3c0u9ivZVylWp7Z_pY3zyL9F8/edit?usp=sharing)

**waveforms meaning**:

- ch 0: trigger, for timing purpose;
- ch1-ch4: PMTs. PMT1 is up-left and then they go clockwise;
- ch5-ch7: the GEMs. From the closest to the gas volume to the closest to the camera;

**PMT HV supply**:
- the HV values used for the supply of the 4 PMTs are written in columns (AB-AE);
- they usually are: 770V, 935V, 825V, 935V.

**trigger logic**:
- the logic level indicates the minimum number of discriminated channels requested by the coincidence (from Logic Level 1 = "at least 1 PMT over-threshold" to Logic Level 4 = "all the 4 PMT over-threshold");
- runs for analysis were taken with Logic Level 2;
- 15 mV threshold was set;

**rates**:
- trigger and/or PMT rates were recorded on columns AF-AH;

**source position**:
- if it is a multiple of 5 cm it indicates the effective distance from the GEM plane in centimetres;
- it it is 1 cm + a multiple of 5 cm, to get the effective distance from the GEM plane in centimetres, 1 cm should be subtracted;
- if it is 50 cm (aka "parking position") the source is on a metallic screen. It is a no-source run;

**sensor cooling**
- up to September 27, even if differently indicated, sensor was always _air cooled_;

**light condition**
- _dark in lab_ means that all lights in lab were off and the doors closed;




## Underground Data Tackings
The list of all runs taken in last years is [here](https://grafana.cygno.cloud.infn.it/d/0IJlriT4k/list-of-runs?orgId=1)

**waveforms meaning**:

- ch 0: trigger, for timing purpose;
- ch1-ch4: PMTs. PMT1 is up-left and then they go clockwise;
- ch5-ch7: the GEMs. From the closest to the gas volume to the closest to the camera. All GEM signals were amplified by a nominal factor of 10. [Amplifier datasheet](https://cernbox.cern.ch/index.php/s/cn327XwS3j0M0CU)

**PMT HV supply**:
- the HV values used for the supply of the 4 PMTs are written in columns (AB-AE);
- they usually are: 772V, 772V, 800V, 772V.

**trigger logic**:
- the logic level indicates the minimum number of discriminated channels requested by the coincidence (from Logic Level 1 = "at least 1 PMT over-threshold" to Logic Level 4 = "all the 4 PMT over-threshold");
- standard runs were taken with Logic Level 2;
- 2 mV threshold was set;

**source positions**:
- step 1 = 5 cm far from the GEM;
- step 2 = 15 cm far from the GEM;
- step 3 = 25 cm far from the GEM;
- step 4 = 35 cm far from the GEM;
- step 5 = 46.5 cm far from the GEM;

**sensor cooling**
-  sensor was always _water cooled_ at a temperature of about -20 C;

