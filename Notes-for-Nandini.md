A typical workflow would be to use the unseen software package to read in an entire forecast dataset and temporally and/or spatially aggregate the data down to something more manageable.

For instance, in order to read in the entire DCPP dataset for the CanESM5 model and output a single data file containing the monthly Nino3.4 value for each ensemble member, lead time and initial date, you could use the `fileio` command line tool that comes with unseen. The command would look something like:

```
(unseen) $ fileio tos_CanESM5_dcppA-hindcast_files.txt nino34_CanESM5_dcppA-hindcast.nc --forecast --variables tos --lat_bnds -5 5 --lon_bnds 190 240 --spatial_agg mean --lat_dim latitude --lon_dim longitude --agg_y_dim j --agg_x_dim i --n_ensemble_files 20 
```

You can run `$ fileio -h` to see all the options for this command line program, but it's worth explaining the ones used for Nino3.4 to give you a sense for how it works...

The first positional argument is a list of files to process (`tos_CanESM5_dcppA-hindcast_files.txt`). 
```
/g/data/oi10/replicas/CMIP6/DCPP/CCCma/CanESM5/dcppA-hindcast/s1960-r1i1p2f1/Omon/tos/gn/v20190429/tos_Omon_CanESM5_dcppA-hindcast_s1960-r1i1p2f1_gn_19610101-19701231.nc
```

The second positional argument (which I've given the name `nino34_CanESM5_dcppA-hindcast.nc`) is the name of the output file.

There's then a bunch of optional keyword arguments that I've provided:
- `--forecast` tells the program that this is a forecast dataset as opposed to regular time series data
- `--variables tos` says we want to process the `tos` variable from each of the input files
- `--lat_bnds -5 5` says we want to select data between the latitudes of 5 North and 5 South
- `--lon_bnds 190 240` says we want to select data between the longitudes of 190 and 240 East
  - (If the input data files had a -180 to 180 longitude axis instead of 0 to 360 we'd have to use `--lon_bnds -170 -120`)
- `--spatial_agg mean` says we want to calculate the mean over the spatial domain that we've selected
