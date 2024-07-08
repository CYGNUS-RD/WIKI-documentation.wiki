***
<img src="https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/cygno.png" align="right" width="200" alt="Project icon">

# Contents 
  * [Useful Links and information](#Useful-Links)
    * [General](#Useful-Links-General)
    * [History of data acquisition](#Useful-Links-History)
    * [LIME](#Useful-Links-LIME)
        * [LIME instructions](#Useful-Links-LIME-instructions)
        * [Shift booking](#Useful-Links-LIME-shifters)
        * [Stepper motor positions](#Useful-Links-LIME-steppermotor)
        * [MIDAS Equipments](#Useful-Links-LIME-equips)
    * [RUN5 "good" run list](#Useful-Links-RUN5)
  * [Experts Contacts](#Expert-Contacts)
  * [Relevant IP addresses](#Relevant-IP)
  * [List of known problems and solutions](#Problems-Solutions)
    * [Boards in error](#Q1)
    * [MIDAS freezed in a transition](#Q2)
    * [SCS3000 not communicating](#Q3)
    * [Stepper Motor stuck](#Q4)


Page maintained by: Stefano Piacentini
***

<a name="Useful-Links"></a>
## Useful Links

<a name="Useful-Links-General"></a>
* General:
    * [Link to join the Discord Server](https://discord.gg/vu5xECye2A)
    * [Agenda](https://agenda.infn.it/category/1149/)
    * [General meeting (Zoom)](https://cern.zoom.us/j/4683126972)
    * [GitHub](https://github.com/CYGNUS-RD)
    * [Wiki](https://github.com/CYGNUS-RD/WIKI-documentation/wiki)
    * [Grafana web tool](https://grafana.cygno.cloud.infn.it/)
    
<a name="Useful-Links-History"></a>
* History of data acquisition:
    * [CYGNO Data-Logbook](https://docs.google.com/spreadsheets/d/1y7KhjmAxXEgcvzMv9v3c0u9ivZVylWp7Z_pY3zyL9F8/edit?usp=sharing)
    * [SQL database of the LNGS data](https://grafana.cygno.cloud.infn.it/d/0IJlriT4k/list-of-runs?orgId=1&refresh=5s)
    * [Reconstruction wiki](https://github.com/CYGNUS-RD/reconstruction/wiki/Central-Productions)
    
<a name="Useful-Links-LIME"></a>
* LIME:
    <a name="Useful-Links-LIME-instructions"></a>
    * [LIME instructions](https://docs.google.com/presentation/d/1QnIPXbN3lE8CSkwTv9asPB7hGwgnsgvMC1CWIcbEF0w/edit?usp=sharing)
    <a name="Useful-Links-LIME-shifters"></a>
    * [Shift booking](https://docs.google.com/spreadsheets/d/1UJraIy2IcLaS0REGNV2ex3bZGZZBqPHkW7gYBxNnwO8/edit?usp=sharing)
    <a name="Useful-Links-LIME-steppermotor"></a>
    * Stepper motor positions:

| step number | `source_position`        | stepper motor units | Distance from GEMs [cm] |
| :-------: | :--------: | :---------: | :-----------:|
| 1 | 3.5 | 60 | 4.76 |
| 6 | 7 | 125 | 9.92 |
| 2 | 10.5 | 190 | 15.1 |
| 7 | 14 | 253 | 20.1 |
| 3 | 17.5 | 316 | 25.1 |
| 8 | 21 | 379 | 30.1 |
| 4 | 24.5 | 442 | 35.1 |
| 9 | 28.5 | 502 | 39.8 |
| 5 | 32.5 | 591 | 46.9 |

* LIME: MIDAS Equipments:
<a name="Useful-Links-LIME-equips">


| `event_id` | Equipment name |
| :-------: | :--------: |
| 1 | Trigger |
| 2 | `None` |
| 3 | HV |
| 4 | CATHODE |
| 5 | Environment |
| 6 | Gas System |
| 7 | Camera Status |
| 8 | Trigger Module |
| 9 | Source Motor |

<a name="Useful-Links-RUN5"></a>
* RUN5 "good" run list:
    * [Last update: 20/06/2024](https://s3.cloud.infn.it/v1/AUTH_2ebf769785574195bde2ff418deac08a/cygno-analysis/Operation/LIME/RUN5_goodruns.csv)
    * Position on the cloud: `cygno-analysis/Operation/LIME/RUN5_goodruns.csv`
    * The above `.csv` file contains, for each RUN5 run, a flag which is equal to `1` if the run can be considered as "good" for the analysis, and it is equal to `0` if:
        * the run is a pedestal
        * the run is a calibration run
        * the run has parameters (humidity and pressure) outside the good-operation range

<a name="Expert-Contacts"></a>
## Experts Contacts

* Stefano Piacentini [DAQ]
    - Email: stefano.piacentini@uniroma1.it
    - Discord: `stefano.piacentini`
* Davide Pinci [DAQ, HV]
    - Email: davide.pinci@roma1.infn.it
    - Discord: `davide.pinci`
* Francesco Renga [Gas System, DAQ] 
    - Email: francesco.renga@roma1.infn.it
    - Discord: `renga.f`
* Giovanni Mazzitelli [Reconstruction, Cloud]
    - Email: giovanni.mazzitelli@lnf.infn.it
    - Discord: `giovanni.mazzitelli`
* Igor Abritta Costa [Reconstruction, Cloud]
    - Email: igor.abrittacosta@lnf.infn.it
    - Discord: `igorabritta`
* Giorgio Dho [Reconstruction, Cloud]
    - Email: giorgio.dho@lnf.infn.it , giorgio.dho@gssi.it
    - Discord: `Giorgio Dho`
    
<a name="Relevant-IP"></a>
## IP addresses of relevant machines

* DAQ LNGS: 172.18.9.72
* DAQ LNF: spaip.lnf.infn.it (port 9023)

<a name="Problems-Solutions"></a>
## List of known problems and solutions

<a name="Q1"></a>
### Q1. Boards in error:
**Symtoms**:

* Warning on the Messages page in the MIDAS control panel the saing `Errors during Digitizer Initialization, board number 0.` and/or `Errors during Digitizer Initialization, board number 1.` whenever the `cygnus_daq` process is restarted.
* It happened after a crash of the `cygnus_daq` process. A crash of the `cygnus_daq` process is usually (but not always) caused by a `dcamwait_timeout` warning, visible in the Messages page in the MIDAS control panel. 

**Fixing procedure**:

Following the order:

0. Stop the sequencer or any pending transition. If the "Stopping run" transition is hanged, see [Q2](#Q2).
1. Restart the `cygnus_daq` (boards will give an error message, just ignore it for now) from the MIDAS Programs page.
2. Start manually a run in the MIDAS Status page by clicking the "Start" button, and by specifying the following parameters when asked:
    * `Write data`: no
    * `Run description`: test
    * `Exposure`: leave unchanged
    * `Freerunning`: no
    * `MaxEvents`: -1
    * `Pedestal`: no
    * `pmt_acquisition`: yes
    * `run_type`: -1
    * `source_type`: leave unchanged
    * `source_position`: leave unchanged
3. After 10 seconds, stop manually the run in the MIDAS Status page by clicking the "Stop" button.
4. Stop and restart `cygnus_daq`.
5. If the procedure is successfull (no `Errors during Digitizer Initialization [...]` message on the MIDAS Messages page after the restart), write on the Discord `#shifters` channel "<< Boards in errors. Fixed with the standard procedure. >>"
6. If the procedure is not successfull, call the DAQ expert on shift.

<a name="Q2"></a>
### Q2. MIDAS freezed in a transition:

**Symptoms**:

* In the MIDAS Status page and the MIDAS Transitions page, the Run status is "Stopping run..." or "Starting run..." for more than 1 minute.

**Fixing procedure**:

Following the order:

0. Try stopping the run and the sequencer from the MIDAS Status and Sequencer page, respectively: if it works skip the next points and go to point 9.
1. Access the DAQ machine via ssh.
2. `cd daq/online/`
3. `./kill_daq.sh` (after this command the MIDAS control page will be unresponsive)
4. `./start_daq.sh`
5. Go to the MIDAS Status page and stop the run if not already stopped.
6. Go to the MIDAS Sequencer page and stop the sequence if not already stopped.
7. Go the MIDAS Programs page and restart all the "red" processes. We expect only the `cygnus_daq` and the `SC Frontend` processes to be "red" at this point: if you notice any other "red" process restart it and communicate it on the Discord `#shifters` channel.
8. Restart the sequence from the MIDAS Sequencer page and wait for a couple of runs to be collected.
9. If the procedure is successfull (the data taking flow is regular), write on the Discord `#shifters` channel "<< MIDAS freezed in a transition. Fixed with the standard procedure. >>"
10. If the procedure is not successfull, call the DAQ expert on shift.

<a name="Q3"></a>
### Q3. SCS3000 not communicating:

**Syntoms**

* WARNING message from the daq-bot on the Discord `#shifters` channels saying:
```WARNING: GasSystemController not communicating in the last xxx s!```
* In the MIDAS History page, click the "Pressure" history: the `Atm. Pressure` and `LIME Pressure (ext.)` readouts appear constant or missing.

**Fixing Procedure**

Following the order:

1. Write on the Discord `#shifters` channel "<< SCS not communicating. Waiting for the communication to be restored.>>"
2. Wait at least 1h for the communication to be automatically restored. As this happens, the "Pressure" history plots should restart showing meaningful readouts for the `Atm. Pressure` and `LIME Pressure (ext.)`.
3. If the communication is restored within 1h, write on the Discord `#shifters` channel "<< SCS communication restored now. >>"
4. If the communication is not restored within 1h, call the Gas System expert on shift.

<a name="Q4"></a>
### Q4. Stepper Motor is stuck:

**Syntoms**

* Within MIDAS, the motor current position is "Nan" since more than 1 minute

**Fixing Procedure**

Following the order:

0. Stop the sequence by "Stop immediately".
1. Stop the `scfe` process via the MIDAS Programs page
2. On the terminal, in the DAQ machine, type `screen /dev/ttyACM0 9600`
3. Execute the `v` command to re-activate verbose mode
4. Try to execute `r1` command: \
    4.1 if a `End  stop is triggered` warning is shown, repeat the `r1` command (it could be needed to repeat the command more than 2 times) \
    4.2 if nothing is printed on screen, execute the `a` command: if the printed position is 60, go to point 5. Otherwise: call the DAQ expert on shift
5. Execute the `c` command to bring the stepper motor back to the parking position.
6. Execute the `v` command to de-activate verbose mode.
7. Press `ctrl+a` followed by `k` to kill the `screen`. Type `y` to confirm.
8. Restart the `scfe` process via the MIDAS Programs page.
