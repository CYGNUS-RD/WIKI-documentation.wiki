# Analysis <img src="https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/cygno.png" align="right" width="200" alt="Project icon">
Page maintained by: xxx?

***
## XY Correction Map
From the study of the response of not-collimated 55Fe source spots (runs 34908-35169) a post-reco correction map was obtained to equalise the response of LIME. You can download the [rootfile](https://cernbox.cern.ch/index.php/s/qYVAUPukGpPUk00) and use the **hman** histogram to correct the value of sc_integral by using (Root-like instructions):


> float corr = hman->GetBinContent((int)(0.125(2304-sc_ymean[jSc])), (int)(0.125(2304-sc_xmean[jSc])));
> sc_integral_corr = sc_integral/corr;


![map-final](https://github.com/CYGNUS-RD/WIKI-documentation/assets/65357406/8d391974-dcc4-4fc8-a3c8-c13b2b1ad27a)

***