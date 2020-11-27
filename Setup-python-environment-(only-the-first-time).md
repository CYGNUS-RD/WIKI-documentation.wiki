# PYTHON LIBRARIES

While python 3.8 is installed centrally, the libraries that we use are not. 
They should be installed with pip3.8 by all the users. They have to be installed in /nfs, even if the default puts them in the home (~/.local), but the home is under AFS, and the AFS token is not passed to the batch queues.
In case one wants to use the batch system, it is needed to install them under NFS. 

If you have installed the libraries before with pip, first remove them (mv ~/.local ~/backup_dotlocal).
Then, only for the first time:

`pip3.8 config set global.target /nfs/cygno/users/$USER/local/lib/python3.8/site-packages/`

`export PYTHONPATH=$PYTHONPATH:/nfs/cygno/users/$USER/local/lib/python3.8/site-packages/`

Also ROOT environment variables are needed to install root_numpy:

`source /nfs/cygno/software/root-v6-22-02-py38-install/bin/thisroot.sh`

Do not use --local to install the libraries. "pathlib" is only needed to install root_numpy, but it breaks matplotlib. So black magic is to install it, then install root_numpy and finally uninstall it.

`pip3.8 install numpy scipy matplotlib=3.1.1 scikit-learn scikit-image mahotas pathlib`

`pip3.8 install root-numpy`

`pip3.8 uninstall pathlib`

To check the installed libraries, one can do `pip3.8 list`


# NORMAL WORK
At this point, to setup the environment to run the reconstruction after login, it is sufficient to source:

`source scripts/activate_cygno_lngs.sh`

in the reconstruction repository.


