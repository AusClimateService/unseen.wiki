```python
def random_mean_ensemble_correlation(ds, n_init_dates, n_ensembles):
    """Mean correlation between a random selection of samples"""
    
    n_init_dates = len(ds['init_date'])
    n_ensembles = len(ds['ensemble'])
    sample_size = n_init_dates * n_ensembles
    ds_random_sample = random_sample(ds, 'sample', sample_size)
    
    index = pd.MultiIndex.from_product([range(n_init_dates), range(n_ensembles)],
                                       names=['init_date', 'ensemble'])
    ds = ds.assign_coords({'sample': index}).unstack()
    mean_corr = mean_ensemble_correlation(ds, dim=dim)
    
    return float(mean_corr.values)


def random_sample(ds, sample_dim, sample_size):
    """Take random sample along a given dimension.
    
    Args:
      ds (xarray Dataset or DataArray)
      sample_dim (str) : Dimension along which to sample
      sample_size (int) : Number of points to sample along sample_dim
    """
    
    n_population = len(ds[dim])
    random_indexes = np.random.choice(n_population, size=sample_size, replace=True)
    random_indexes.sort()
    ds_random_sample = ds.isel({dim: random_indexes})

    return ds_random_sample

da_cafe_may_detrended_stacked = da_cafe_may_detrended.stack(sample=('init_date', 'lead_time', 'ensemble'))
n_init_dates = len(da_cafe_may_detrended['init_date'])
n_ensembles = len(da_cafe_may_detrended['ensemble'])


null_correlations = []
for repeat in range(n_repeats):
    mean_corr = dask.delayed(random_mean_ensemble_correlation)(ds, n_init_dates, n_ensembles)
    null_correlations.append(mean_corr)
null_correlations = dask.compute(null_correlations)[0]
null_correlations = np.array(null_correlations)
```