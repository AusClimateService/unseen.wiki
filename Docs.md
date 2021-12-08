# Installation

The following packages are dependencies:
- cftime
- cmdline_provenance
- dask
- dask-jobqueue
- geopandas
- gitpython
- matplotlib
- netCDF4
- numpy
- pytest
- pyyaml
- regionmask
- scipy
- xarray
- xclim
- xskillscore
- zarr
- ... plus xks if you're doing similarity testing

All these libraries (except xks) can be installed via conda.
To create a new environment with all the libraries installed,
use either of the following commands: 

```bash
$ conda create -n unseen cftime cmdline_provenance dask dask-jobqueue ...
```
or
```bash
$ conda env create -f environment.yml
```

The `environment.yml` file includes other useful analysis libraries
such as cartopy and jupyter.

The xks package is only needed for similarity testing
(i.e. when using [`similarity.py`](https://github.com/AusClimateService/unseen/blob/master/unseen/similarity.py)).
It isn't available on PyPI,
so in order to install it in your environment you'll need to clone
the xks repository and pip install as follows:

```bash
$ git clone https://github.com/dougiesquire/xks
$ cd xks
$ pip install .
```

# Config files

## Dask

```
LocalCluster: {}
temporary_directory: /g/data/xv83/dbi599/

PBSCluster:
  processes: 1
  walltime: '01:00:00'
  cores: 24
  memory: 48GB
  job_extra:
    - '-l ncpus=24'
    - '-l mem=48GB'
    - '-P ux06'
    - '-l jobfs=100GB'
    - '-l storage=gdata/xv83+gdata/v14+scratch/v14'
  local_directory: $PBS_JOBFS
  header_skip:
    - select
    
SLURMCluster:
  cores: 12
  memory: 72GB
  walltime: '02:00:00'

i.e. keyword arguments to 
- dask.distributed.LocalCluster
- dask_jobqueue.PBSCluster
- dask_jobqueue.SLURMCluster
```

see dask_setup.launch_client(config_file)

## Datasets

Standard variable names: lat, lon, time
see fileio.fix_metadata()
valid_keys = ['rename', 'drop_coords', 'round_coords', 'units']

```
rename:
  precip: pr

units:
  pr: mm/month 

rename:
  precip: pr

units:
  pr: 'mm d-1'
  
rename:
  rain_month: pr
  latitude: lat
  longitude: lon

units:
  pr: mm/month

rename:
  precip: pr
  t_ref_max: tasmax
  u_ref: uas
  v_ref: vas
  rh: hur

drop_coords:
  - average_DT
  - average_T1
  - average_T2
  - zsurf
  - area

round_coords:
  - lat
  
rename:
  initial_time0_hours: time
  TPRAT_GDS0_SFC: pr
  TMAX_GDS4_HTGL: tasmax
  UGRD_GDS0_HTGL: uas
  VGRD_GDS0_HTGL: vas
  RH_GDS0_HTGL: hur
```

## plot params

system-wide Matplotlib runtime configuration file, which is called matplotlibrc. When we import Matplotlib, it uses this file to set the default characteristics of the plot. We can find it on our system by running this command:

```
import matplotlib as mpl
mpl.matplotlib_fname()
```
```
general_utils.set_plot_params(config_file)
```

# Key functions

`array_handling.py`
- `stack_by_init_date`: Stack time series array in initial date / lead time format 
- `reindex_forecast`: Switch out lead_time axis for time axis (or vice versa) in a forecast dataset
- `time_to_lead`: Convert from time to (a newly created) lead_time dimension

`bias_correction.py` (command line program)
- `get_bias`: Calculate forecast bias
- `remove_bias`: Remove model bias

`boostrap.py`
- `n_random_resamples`: Repeatedly randomly resample from provided xarray objects and return the results of the subsampled dataset passed through a provided function

`dask_setup.py`
- `launch_client`: Launch a dask client

`fileio.py`
- `open_file`: create an xarray dataset from a single netCDF or zarr file, with many processing options (spatial/temporal selection and aggregation, unit conversion, etc)
- `open_mfzarr`: open multiple zarr files
- `open_mfforecast`: open multi-file forecast
- `get_new_log`: generate command log for output file
- `to_zarr`: write to zarr file

`general_utils.py`
- `convert_units`: Convert units

`independence.py` (command line program)
- Utilities for independence testing

`indices.py`
- `calc_drought_factor`: Calculate the Drought Factor index
- `calc_FFDI`: Calculate the McArthur Forest Fire Danger Index
- `calc_wind_speed`: Calculate wind speed
- `fit_gev`: Fit a GEV

`similarity.py` (command line program)
- `univariate_ks_test`: Univariate KS test

`spatial_selection.py`
- Utilities for spatial selection (point, box and shapefile)

`time_utils.py`
- Utilities for working with time axes and values

# Workflows

1. Use individual functions in a notebook/script

2. Command line programs

preprocess.py (fileio.open*, indices)  
bias_correct.py (get_bias, remove_bias)  
independence_test.py  
similarity_test.py (univariate_ks_test)  

3. Makefile

 