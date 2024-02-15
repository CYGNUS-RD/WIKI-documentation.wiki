# Analysis <img src="https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/cygno.png" align="right" width="200" alt="Project icon">
Page maintained by: xxx?

***
## XY Correction Map
From the study of the response of not-collimated 55Fe source spots (runs 34908-35169) a post-reco correction map was obtained to equalise the response of LIME. You can download the [rootfile](https://cernbox.cern.ch/index.php/s/qYVAUPukGpPUk00) and use the **hman** histogram to correct the value of sc_integral by using (Root-like instructions):


> float corr = hman->GetBinContent((int)(0.125x(2304-sc_ymean[jSc])), (int)(0.125x(2304-sc_xmean[jSc])));
> sc_integral_corr = sc_integral/corr;

![map-final](https://github.com/CYGNUS-RD/WIKI-documentation/assets/65357406/de2b4209-d249-4c5b-bed4-040f5120ba89)


***

## XY Correction Map (after re-reco)
From the study of the response of not-collimated 55Fe source spots (runs 34908-35169) a post-reco correction map was obtained to equalise the response of LIME. You can download the [rootfile](https://cernbox.cern.ch/index.php/s/6aAcMS2cUfpUlGk) and use the **hman** histogram to correct the value of sc_integral by using (Root-like instructions):


> float corr = hman->GetBinContent((int)(0.25x(2304-sc_ymean[jSc])), (int)(0.25x(2304-sc_xmean[jSc])));
> sc_integral_corr = sc_integral/corr;

![map-re-final](https://github.com/CYGNUS-RD/WIKI-documentation/assets/65357406/459796d2-3db4-418a-9112-5e19086efa4c)

***

