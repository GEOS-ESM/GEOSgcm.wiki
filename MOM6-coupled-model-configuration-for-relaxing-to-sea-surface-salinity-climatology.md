All remain the same as in the [sample files](https://github.com/GEOS-ESM/GEOSgcm/wiki/Sample-free-running-MOM6-coupled-model-configuration-files), except in the `input.nml` file, i.e., the ocean model set up is similar to the free running version while it relaxes to SSS climatology.

**Note**: The addition of `MOM_saltrestore` as an option in the setting of `parameter_filename`, see [MOM_saltrestore](https://github.com/NOAA-GFDL/MOM6-examples/blob/dev/gfdl/ice_ocean_SIS2/OM4_025/MOM_saltrestore) for an example.

```
 &MOM_input_nml
         output_directory = './',
         input_filename = 'n'
         restart_input_dir = 'INPUT/',
         restart_output_dir = 'RESTART/',
         parameter_filename = 'MOM_input',
                              'MOM_override',
                              'MOM_saltrestore'/

 &diag_manager_nml
 /

 &coupler_nml
         restart_interval = 0,0,0,3,0,0
```