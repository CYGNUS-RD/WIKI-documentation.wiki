
`# login to cygno-login.lngs.infn.it (through VPN or linux.lngs.infn.it)`

`ssh <YOUR_USERNAME>@cygno-login.lngs.infn.it`

`# clone the official repository`

`git clone git@github.com:CYGNUS-RD/reconstruction.git`

`cd reconstruction`

`# add your fork, and push the lime_2020 branch to it`

`git remote add origin git@github.com:YOUR_GITHUB_REPOSITORY/reconstruction.git`

`git push -u origin lime_2020`

`# suggestion: "watch" the CYGNUS-RD/reconstruction repository, so you will be notified of changes, pull-request, discussions, etc.`

`# get the correct environment`

`source scripts/activate_cygno_lngs.sh`

`# ONLY FOR THE FIRST TIME (NEW USER AT LNGS), install the needed python libraries:`

`source scripts/pysetup.sh`

`# run the code:`

`python3.8 reconstruction.py configFileNeutrons7030.txt -r <RUN_NUMBER> -j <N_CORES>`
