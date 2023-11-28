***
<img src="https://github.com/CYGNUS-RD/WIKI-documentation/blob/main/cygno.png" align="right" width="200" alt="Project icon">

# Contents 
  * [Useful Links](#Useful-Links)
  * [Experts Contacts](#Expert-Contacts)
  * [Relevant IP addresses](#Relevant-IP)
  * [List of known problems and solutions](#Problems-Solutions)
    * [Boards in error](#Q1)
    * [MIDAS freezed in a transition](#Q2)
    * [SCS3000 not communicating](#Q3)
    * [GasController is dead](#Q4)

***

## Useful Links
<a name="Useful-Links"></a>

* General:
    * [Link to join the Discord Server](https://discord.gg/vu5xECye2A)
    * [Agenda](https://agenda.infn.it/category/1149/)
    * [General meeting (Zoom)](https://cern.zoom.us/j/4683126972)
    * [GitHub](https://github.com/CYGNUS-RD)
    * [Wiki](https://github.com/CYGNUS-RD/WIKI-documentation/wiki)
    * [Grafana web tool](https://grafana.cygno.cloud.infn.it/)
    
* History of data acquisition:
    * [CYGNO Data-Logbook](https://docs.google.com/spreadsheets/d/1y7KhjmAxXEgcvzMv9v3c0u9ivZVylWp7Z_pY3zyL9F8/edit?usp=sharing)
    * [SQL database of the LNGS data](https://grafana.cygno.cloud.infn.it/d/0IJlriT4k/list-of-runs?orgId=1&refresh=5s)
    * [Reconstruction wiki](https://github.com/CYGNUS-RD/reconstruction/wiki/Central-Productions)

* LIME:
    * [LIME instructions](https://docs.google.com/presentation/d/1QnIPXbN3lE8CSkwTv9asPB7hGwgnsgvMC1CWIcbEF0w/edit?usp=sharing)
    * [Shift booking](https://docs.google.com/spreadsheets/d/19SNxoH9F_K1jEaDCTlD8WVaUIhdHYTB7vu7Tv3ypAco/edit?usp=sharing)

## Experts Contacts
<a name="Expert-Contacts"></a>

* Stefano Piacentini [DAQ]
    - Email: stefano.piacentini@uniroma1.it
    - Discord: stefano.piacentini
* Davide Pinci [DAQ, HV]
    - Email: davide.pinci@roma1.infn.it
    - Discord: davide.pinci
* Francesco Renga [Gas System, DAQ] 
    - Email: francesco.renga@roma1.infn.it
    - Discord: renga.f
* Giovanni Mazzitelli [Reconstruction]
    - Email: giovanni.mazzitelli@lnf.infn.it
    - Discord: giovanni.mazzitelli
    
## IP addresses of relevant machines
<a name="Relevant-IP"></a>

* DAQ LNGS: 172.18.9.72
* DAQ LNF: spaip.lnf.infn.it (port 9023)

## List of known problems and solutions
<a name="Problems-Solutions"></a>

### Q1. Boards in error:
<a name="Q1"></a>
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

### Q2. MIDAS freezed in a transition:
<a name="Q2"></a>

**Symptoms**:

* In the MIDAS Status page and the MIDAS Transitions page, the Run status is "Stopping run..." or "Starting run..." for more than 1 minute.

**Fixing procedure**:

Following the order:

0. Try stopping the run and the sequencer from the MIDAS Status and Sequencer page, respectively: if it works skip the next points and, go to point 9.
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

### Q3. SCS3000 not communicating:
<a name="Q3"></a>

**Syntoms**

* WARNING message from the daq-bot on the Discord `#shifters` channels saying:
```WARNING: GasSystemController not communicating in the last xxx s!```
* In the MIDAS History page, click the "Pressure" history: the `Atm. Pressure` and `LIME Pressure (ext.)` readouts are appear constant or missing.

**Fixing Procedure**

Following the order:

1. Write on the Discord `#shifters` channel "<< SCS not communicating. Waiting for the communication to be restored.>>"
2. Wait at least 1h for the communication to be automatically restored. As this happens, the "Pressure" history plots should restart showing meaningful readouts for the `Atm. Pressure` and `LIME Pressure (ext.)`.
3. If the communication is restored within 1h, write on the Discord `#shifters` channel "<< SCS communication restored now. >>"
4. If the communication is not restored within 1h, call the Gas System expert on shift.

### Q4. GasController is dead:
<a name="Q4"></a>

**Syntoms**

* GasController Alarm in MIDAS

**Fixing Procedure**

Following the order:

1. Access the DAQ machine via ssh.
2. `screen -r gasController`
3. Check if the process is running or not. If it's not running, run `python3 /home/standard/daq/online/dev/gasController.py >>  /home/standard/daq/online/log/GC_20230502.log  2>&1`. If otherwise it is still running, call the DAQ expert on shift.
4. To exit the screen shell, type `CTRL+a` followed by `d`
5. Write on the Discord `#shifters` channel "<< GasController crashed. Restarted now. >>"


**WORK IN PROGRESS**
