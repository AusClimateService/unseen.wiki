A typical workflow would be to use the unseen software package to read in an entire forecast dataset and temporally and/or spatially aggregate the data down to something more manageable.

For instance, in order to calculate the Nino 3.4 index (i.e. spatially aggregate the data) you could use the `fileio` command line tool that comes with unseen. The command would look something like:

```
(unseen) $ fileio /datasets/work/d61-long-la-ninas/worktos_Omon_CanESM5_dcpp.zarr /datasets/work/d61-long-la-ninas/work/nino34_Omon_CanESM5_dcpp.nc --variables tos --lat_bnds -5 5 --lon_bnds 190 240 --spatial_agg mean 
```

You can run `$ fileio -h` to see all the options for this command line program, but it's worth explaining the ones used for Nino3.4 to give you a sense for how it works...

There are two positional arguments that are required:
- `/datasets/work/d61-long-la-ninas/worktos_Omon_CanESM5_dcpp.zarr` is the input file/s to process
- `/datasets/work/d61-long-la-ninas/work/nino34_Omon_CanESM5_dcpp.nc` is the output file

There's then a bunch of optional keyword arguments that I've provided:
- `--variables tos` says we want to process the `tos` variable from each of the input files
- `--lat_bnds -5 5` says we want to select data between the latitudes of 5 North and 5 South
- `--lon_bnds 190 240` says we want to select data between the longitudes of 190 and 240 East
  - (If the input data files had a -180 to 180 longitude axis instead of 0 to 360 we'd have to use `--lon_bnds -170 -120`)
- `--spatial_agg mean` says we want to calculate the mean over the spatial domain that we've selected
