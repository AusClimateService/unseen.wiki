## Regions

The Australian Bureau of Agricultural and Resource Economics and Sciences (ABARES) defines a set of Australian broadacre zones and regions. (Download shapefiles [here](https://www.agriculture.gov.au/abares/research-topics/surveys/farm-survey-data).) They are referred to as the Australian Agricultural and Grazing Industries Survey (AAGIS) zones and regions (see [here](https://www.awe.gov.au/abares/research-topics/surveys/farm-definitions-methods#regions)).

From the ABARES regions we define three regions on the CAFE grid.
See [`ag_regions.ipynb`](https://github.com/AusClimateService/unseen/blob/master/notebooks/ag_regions.ipynb).

[Here's an image](https://www.agriculture.gov.au/sites/default/files/images/ag-snapshot-2021-2-01.jpg)
showing how vegetation maps onto the wheat/sheep region.

We could possibly produce a weighted average rainfall, which each grid point is weighted by the density of dryland cropping (for instance) in that grid point. Data about the predominant land use across Australia can be found at: https://doi.org/10.25814/aqjw-rq15

## Variables of interest

The variable to start with is rainfall/drought.
Use observations from the
[Australian Gridded Climate Data (AGCD)](http://www.bom.gov.au/climate/austmaps/about-agcd-maps.shtml) dataset
to find a time period / historical event of interest (e.g. 3 year accumulated rainfall).
The millennium drought or the more recent one around 2017 could be good candidates.

It would be worth looking at annual rainfall as well as growing season only (April-October everywhere),
although rainfall outside growing season (especially in the north east) is important too. 

The historical drought of interest would ideally correspond to a period low grain yield.
Rebecca has a colleague who might be able to provide an analysis of
[grain yield data](https://www.indexmundi.com/agriculture/?country=au&commodity=wheat&graph=production)
with non-climate related factors removed.

If we were interested in a multi-variate/compound analysis down the track,
temperature extremes (< 0C or > 32C) during the growing season would be the other variable besides drought.
Frost during flowering (Aug-Oct?) is especially bad,
but frost is a particularly tricky variable to work with.

## Results

The last four very dry years across the wheat-sheep region in AWAP (see [`ag_analysis.ipynb`](https://github.com/AusClimateService/unseen/blob/master/notebooks/ag_analysis.ipynb)) line up really well with the last four times Australia had to import grain (1994-95, 2002-03, 2006-07, 2019-20; see [ABC](https://www.abc.net.au/news/rural/2019-05-15/australia-approves-grain-imports/11113320), [Guardian](https://www.theguardian.com/australia-news/2019/may/15/australia-to-import-wheat-for-first-time-in-12-years-as-drought-eats-into-grain-production)).

It might be worth trying to find data on grain imports and/or total grain yields. The [ABARES data page](https://www.agriculture.gov.au/abares/research-topics/agricultural-outlook/data) might have the yields. [IndexMundi](https://www.indexmundi.com/agriculture/?country=au&commodity=wheat&graph=imports) has imports data but I'm not sure how accurate they are because they have non-zero values for many years (although 2019 is a huge outlier).  