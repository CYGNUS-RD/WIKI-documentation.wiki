# Analysis 
Page maintained by: Davide Pinci

***
## Instructions to correct groups of reco files 

Please refer to the detailed [instructions](https://github.com/piacent/merge-recofile) prepared by Stefano on how to hadd groups of reco files and correct for map-corrections

## XY Correction Map
From the study of the response of not-collimated 55Fe source spots (runs 34908-35169) a post-reco correction map was obtained to equalise the response of LIME. You can download the [rootfile](https://cernbox.cern.ch/index.php/s/gmNo0Wjky82Aosz) and use the **hman** histogram to correct the value of sc_integral by using (Root-like instructions)


> float corr = hman->GetBinContent((int)(0.125x(2304-sc_ymean[jSc])), (int)(0.125x(2304-sc_xmean[jSc])));
> sc_integral_corr = sc_integral/corr;

![map-final](https://github.com/CYGNUS-RD/WIKI-documentation/assets/65357406/de2b4209-d249-4c5b-bed4-040f5120ba89)


***

<!--

## XY Correction Map (after re-reco)
From the study of the response of not-collimated 55Fe source spots (runs 34908-35169) a post-reco correction map was obtained to equalise the response of LIME. You can download the [rootfile](https://cernbox.cern.ch/index.php/s/9got60KOguYg8WO) and use the **hman** histogram to correct the value of sc_integral by using (Root-like instructions):


> float corr = hman->GetBinContent((int)(0.25x(2304-sc_ymean[jSc])), (int)(0.25x(2304-sc_xmean[jSc])));
> sc_integral_corr = sc_integral/corr;

![map-re-final](https://github.com/CYGNUS-RD/WIKI-documentation/assets/65357406/459796d2-3db4-418a-9112-5e19086efa4c)

***
:-->

## LY equalization table for RUN3 (after re-reco)
From the study of the behavior the the LY30 variable w.r.t. the 55Fe peak (when available) an average LY value was evaluated for every runs of RUN3. 

![correction-values](https://github.com/CYGNUS-RD/WIKI-documentation/assets/65357406/62c202e2-ed17-4366-91d9-e9e3075dc82a)

You can download the [csv-table](https://cernbox.cern.ch/index.php/s/7VScdmW06UgBBHK) and then for each run (as indicated on the first column) evaluate sc_integral_corr = sc_integral * 1e4/corr where "corr" is the value on the third column. This sc_integral_corr should not be used to evaluate the energy densities (e.g. sc_integral/sc_nhits). For those, it is better to still use the raw sc_integral.
More details on the slides from Rita A. [here](https://cernbox.cern.ch/index.php/s/OJPU5rFGcZvt9V5)


