After you [setup an AMIP experiment](Setting-up-an-AMIP-Experiment), you will have an experiment directory with many files and subdirectories:

* `AGCM.rc` -- resource file with specifications of boundary conditions, initial conditions, parameters, etc.
* `CAP.rc` -- resource file with run job parameters
* `GEOSgcm.x` -- model executable
* `HISTORY.rc` -- resource file specifying the fields in the model that are output as data
* `RC/` -- contains resource files for various components of the model
* `archive/` -- contains job script for archiving output
* `convert` -- contains job script that converts restarts (initial condition files) from older model versions
* `forecasts/` -- contains scripts used for data assimilation mode
* `fvcore_layout.rc` -- settings for dynamical core
* `gcm_emip.setup` -- script to setup an EMIP experiment (do not run unless you know what you are doing!)
* `gcm_run.j` -- run script
* `logging.yaml` -- settings for MAPL logger
* `plot/` -- contains plotting job script template and .rc file
* `post/` -- contains the script template and .rc file for post-processing model output
* `regress/` -- contains scripts for doing regression testing of model
* `src` -- directory with a tarball of the model version's source code


Before running the model, there is some more setup to be completed.  The run scripts need some environment variables set in `~/.cshrc` (regardless of which login shell you use -- the GEOS scripts use `csh`).  Here are the minimum contents of a `.cshrc`:
```
 umask 0022
 unlimit
 limit stacksize unlimited
```
The `umask 0022` is not strictly necessary, but it will make the various files readable to others, which will facilitate data sharing and user support.  Your home directory `~/$USER` is also inaccessible to others by default; running `chmod 755 ~` is helpful.

Copy the restart (initial condition) files and associated `cap_restart` into `EXPDIR`.  For the example from our [setting up page](Setting-up-an-AMIP-Experiment), we chose `c48`. You can get an arbitrary set of restarts by copying the contents of the directory 

```
/discover/nobackup/mathomp4/Restarts-J10/nc4/Reynolds/c48
```
containing 2-degree cubed sphere restarts from April 14, 2000, and their corresponding `cap_restart`.  

The script you submit, `gcm_run.j`, should be ready to go as is.  The parameter `END_DATE` in `CAP.rc` can be set to the date you want the run to stop.  

At NCCS, you submit the job with
```
sbatch gcm_run.j
```
You can keep track of it with the command:
```
squeue -u USERNAME
``` 
or or follow stdout with:

```
tail -f slurm-JOBID.out
```
`JOBID` being returned by the `sbatch` command and displayed with `squeue`.  

Jobs can be killed with: 
```scancel JOBID
```

At NAS, you submit the job with `qsub gcm_run.j`. You can keep track of it with `qstat`, and jobs can be killed with `qdel JOBID`.
