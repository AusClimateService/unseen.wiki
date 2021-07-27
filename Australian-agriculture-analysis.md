## Regions

The Australian Bureau of Agricultural and Resource Economics and Sciences (ABARES) defines a set of Australian broadacre zones and regions. (Download shapefiles [here](https://www.agriculture.gov.au/abares/research-topics/surveys/farm-survey-data).)

[Here's an image](https://www.agriculture.gov.au/sites/default/files/images/ag-snapshot-2021-2-01.jpg)
showing how vegetation maps onto the wheat/sheep region:

From the ABARES regions we define three regions on the CAFE grid.
See [`ag_regions.ipynb`](https://github.com/AusClimateService/unseen/blob/master/notebooks/ag_regions.ipynb).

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