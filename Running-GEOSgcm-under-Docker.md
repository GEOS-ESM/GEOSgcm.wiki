The GEOSgcm has a *limited* capability for running GEOSgcm under Docker. Below we detail an example on how to run
a c12 experiment *without* ExtData. To make the Docker image smaller, we do not include all 
of the emissions data.

## Obtaining the Docker image

The GEOSgcm Docker images are hosted on the Github Package Registry:

https://github.com/GEOS-ESM/GEOSgcm/pkgs/container/geosgcm

We currently build `ifort`, `gcc` and `ifx` images, though the `ifx` 
images should be considered experimental.

You can obtain the v11.7.1 image built with `ifort` by running:

```bash
docker pull ghcr.io/geos-esm/geosgcm:11.7.1-ifort
```

## Running the Docker image

You should run GEOSgcm interactively with the following command:

```bash
docker run --rm -i -t --shm-size=4g ghcr.io/geos-esm/geosgcm:11.7.1-ifort bash
```

This will give you a bash shell inside the container. 

### Running the Docker image on Arm Macs

The GEOSgcm image was built on x86 chips. If you are running on an Arm Mac, you
will need to run the image with `--platform linux/amd64`:

```bash
docker run --rm -i -t --shm-size=4g --platform linux/amd64 ghcr.io/geos-esm/geosgcm:11.7.1-ifort bash
```

## Creating an experiment

We recommend using the `create_expt.py` helper script to create an experiment.

For example, to make a c12 experiment:

```bash
cd /GEOSgcm/install/bin/
/TinyBCs-GitV10/scripts/create_expt.py test-c12 --expdir ~/Experiments --horz c12
```

When you do this, `create_expt.py` will output some information on your
experiment:
```bash
You are calling create_expt.py from a portable BCs. Setting portable to true
Using account s1873
Using BACM_1M moist physics
Horizontal resolution c12 passed in
Using c12 horizontal resolution
Using default for hydrostatic dynamics: True
Assuming default vertical resolution of 72
Using 72 vertical resolution
Assuming ocean o1
Using history: HISTORY.AGCM.rc.tmpl
Portable option passed in with horizontal resolution of c12. Using o1 ocean
Using o1 ocean resolution
Using emissions AMIP
Using Icarus-NLv3 land surface BCs
Using Catchment land surface model
Using BACM_1M default heartbeat of 450 seconds
Using actual aerosols
Using gocart input with landsurf
 Running gcm_setup...done.

Experiment is located in directory: /root/Experiments/test-c12
```

## Running the experiment

To run the experiment, `cd` to it and use the `makeoneday.bash` script:

```bash
cd ~/Experiments/test-c12
/TinyBCs-GitV10/scripts/makeoneday.bash noext allhis
```

We passed two options to `makeoneday.bash`:

- `noext` - This tells the script to not use ExtData. By default it will
  try and use ExtData and the run will fail
- `allhis` - This tells the script to output "all" the History. By default,
  GEOSgcm History is set up for mainly monthly output. But in Docker, you
  will generally not run for months at a time

Now you can run the GCM:

```bash
./gcm_run.j |& tee 1day.log
```
