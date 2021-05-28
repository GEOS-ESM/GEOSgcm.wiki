# Overview
The GEOSgcm model can output data directly on the Cubed-Sphere grid via the MAPL History component. Users have multiple options to convert this data to Lat-Lon grids.
# MAPL Option
As part of the build of the GEOSgcm fixture the MAPL library is built which contains a utility to convert GEOS Cubed-Sphere data to Lat-Lon. This does require MPI so it must be run on a compute node at NCCS or NAS if you are at those centers. The directions for use can be found here: https://github.com/GEOS-ESM/MAPL/wiki/Regrid_Util.x-User-Guide

# ESMF Regridding tools
The Cubed-Sphere output can also be regridded using ESMF and the NCO utilities that are part of BASELIBS and can be used without building the GEOSgcm fixture. 
In order to convert the GEOS cubed-sphere files they must be flattened into a 1D format that ncremap understands. This can be done with the ______.py script that can be obtained here _____. Next you must generate the regridding weights with ESMF_RegridWeightGen. This can be done as follows:
```
$BASEDIR/Linux/bin/ESMF_RegridWeightGen -s input_scrip_file.nc4 -d output_ll_grid_descriptor.nc4 -w  weights.nc4 --netCDF4 --check --line_type=greatcircle
``` 
Where input_scrip_file.nc4 is a scrip format file describing the cubed-sphere which can be obtained here ______ and the out_ll_grid_descriptor.nc4 is a cf single tile format file describing the output lat-lon grid and can be obtained here ____. If you desire conservative regridding that can be obtained by add -m conserve and deleting the --line_type.

```
ncremap -i input_file.nc4 -o output_file.nc4 -m weight_file.nc4 --preserve=mean
```
Finally there will be a number of extra variables in the file you do not need. Those can be elimianted by running this ncks command:
```
ncks -C -x -v lon_bnds,lat_bnds,ncol,gw,area input_file.nc4 output_file.nc4
```