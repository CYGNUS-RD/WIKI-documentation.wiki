***
 * [How to add images or plots](#HowTo) <img src="https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/cygno.png" align="right" width="200" alt="Project icon"> 
***

[fig1]: https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/Analysis/computing-model.png
[fig2]: https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/Analysis/General/QE.png
[fig3]: https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/Analysis/General/QE_all.png
[fig4]: https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/Analysis/Limits/30m3_3y_1_unzoom_colorblind.pdf
[fig5]: https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/Analysis/Limits/30m3_3y_0.5_SI_colorblind.pdf
[fig6]: https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/Analysis/Limits/30m3_3y_SD_1_unzoom_colorblind.pdf
[fig7]: https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/Analysis/Limits/30m3_3y_SD_0.5_iso_colorblind.pdf


| *Figure* | *caption and notes* |
| -------- | ------------------- |
| [![][fig1]][fig1] | example: computing model | 
| [![][fig2]][fig2] | Quantum efficiency of ORCA Fusion, LIME PMTs superimposed to He:CF4 spectrum |
| [![][fig3]][fig3] | Quantum efficiency of ORCA Fusion, LIME PMTs, ORCA QUEST superimposed to He:CF4 spectrum |
| [![][fig4]][fig4] | Expected SI limits for a CYGNO-like detector of 30m^{3} with 1 keV_{ee} energy threshold and 3 years of exposure time. A directional detector with 100% of HT, 30x30 deg^{2}, 3D vector analysis is considered down to the energy threshold. Profile likelihood method is used for the limit with Bayesian technique. Background model taken flat with, model one taken as WIMP one. Effect of element hit in the gas mixture and angular resolution effect are considered|
| [![][fig5]][fig5] | Expected SI limits for a CYGNO-like detector of 30m^{3} with 0.5 keV_{ee} energy threshold and 3 years of exposure time. Also the prospects of a mixture with 2% isobutane are shown (it corresponds to a 5% methane content). All other variables are estimated as described in fig3|
| [![][fig6]][fig6] | Expected SD DM-proton limits for a CYGNO-like detector of 30m^{3} with 1 keV_{ee} energy threshold and 3 years of exposure time. All other variables are estimated as described in fig4 |
| [![][fig7]][fig7] | Expected SD DM-proton limits for a CYGNO-like detector of 30m^{3} with 0.5 keV_{ee} energy threshold and 3 years of exposure time. Also the prospects of a mixture with 2% isobutane are shown (it corresponds to a 5% methane content). All other variables are estimated as described in fig4 |
|| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |

[//]: # (do not remove the previous blanks! needed for table formatting)

## HowTo
To add a picture or a plot to this list:
1) Upload the figure to GitHub in the repository 
2) Go to the figure and copy the link; is something like "https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/mydir/myfigure.jpeg" depending on where you uploaded it on GitHub
4) Edit this page
3) At the beginning of this page, add a line in the form `[figN]: link` where N is the number for the new figure and link is the link you previously copied
4) At the beginning of the table in this page, add a line in the form:
  `| [![][figN]][figN] | "caption" | `
5) Save