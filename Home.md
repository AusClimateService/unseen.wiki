## Relevant code and packages

- https://github.com/dougiesquire/unseen_bushfires
- https://github.com/dougiesquire/hydro_tasmania/tree/main/2020
- [ClimPred](https://climpred.readthedocs.io/en/stable/)

## Relevant papers

- Kelder, T., Müller, M., Slater, L.J. et al. Using UNSEEN trends to detect decadal changes in 100-year precipitation extremes. npj Clim Atmos Sci 3, 47 (2020). https://doi.org/10.1038/s41612-020-00149-4
- Thompson, V., Dunstone, N.J., Scaife, A.A. et al. High risk of unprecedented UK rainfall in the current climate. Nat Commun 8, 107 (2017). https://doi.org/10.1038/s41467-017-00275-3

## Data for playing around

Project `xv83` on NCI (zarr format), e.g:  
`/g/data/xv83/ds0092/CAFE/forecasts/f6/WIP/c5-d60-pX-f6-19841101/ZARR/atmos_isobaric_daily.zarr.zip`

The control run that the simulation branched from (`c5`), data assimilation method (`d60`), perturbation method (`pX`) are indicated. They are the defining features of the `f5` dataset.

The `f5` dataset has 10 ensemble members and was run over a longer period of time, whereas `f6` has 96 members over a shorter period. 

## Processing steps

### Step 1: Pre-processing

* Data extraction (for examples see Dougie's `prepare*.ipynb` files)
* Region extraction (using [regionmask](https://regionmask.readthedocs.io/en/stable/))
* Index calculation (possibly with ability to pass a custom function)
* Bias correction (additive or multiplicative method)

```python
get_data(files, region)
get_index()
bias_correct(model_data, obs_data, method="additive")
```

Some of these functions might need to write to file,
because dask gets confused if many operations pile up.
Outputs are typically a single zipped zarr file. 

### Step 2: Fidelity testing

Returns a mask (to remove gird points that fail the test) or a test statistic/s for each grid point corresponding to different alpha levels (e.g. 0.99, 0.95) that a mask could be created from.

Dougie's paper applies the Kolmogorov–Smirnov test (the 1D function comes from SciPy, the 2D he wrote himself) and other papers apply the Multiple-ooment test (1D only). 

An issue is data selection where you want the same number of samples for each lead time (e.g. for a dataset where 10-year forecasts are initiated every year from 2005-2020, you don't get full overlap until 2014). Dougie has written a function `stack_super_ensemble` to subset the overlap data, but it's inefficient.

```python
ks_test_1d()
ks_test_2d()
moment_test()
```

### Step 3: The easier stuff

i.e. counting to determine the likelihood of a particular event.

## Development notes

#### Patch extraction

A common operation involves taking observational datasets and
converting the time axis to a dual initial date / lead time coordinate.
This basically involves duplicating the data via overlapping windows,
which is analogous to a process in image processing (to make images more blurry)
called [patch extraction](https://realpython.com/numpy-array-programming/).
You can use either [`skimage.util.view_as_windows`](https://scikit-image.org/docs/dev/api/skimage.util.html#view-as-windows)
or [`numpy.lib.stride_tricks.sliding_window_view`](https://numpy.org/doc/stable/reference/generated/numpy.lib.stride_tricks.sliding_window_view.html).
The latter doesn't seem to be available with the latest version of `numpy`,
but it has been implemented as
[`dask.array.overlap.sliding_window_view`](https://docs.dask.org/en/latest/_modules/dask/array/overlap.html).

A more convenient option might be
[`xarray.core.rolling.DataArrayRolling.construct`](http://xarray.pydata.org/en/stable/generated/xarray.core.rolling.DataArrayRolling.construct.html)?

#### Making functions dask-aware

Use `apply_ufunc`. Here's some examples:
- https://github.com/dougiesquire/xspharm/  
- https://github.com/dougiesquire/xeof/


