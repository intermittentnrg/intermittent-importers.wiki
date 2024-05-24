## Data sources

Data from two sources with similar structure.

## Current/Archive
https://visualisations.aemo.com.au/aemo/nemweb/index.html#

### Historical archive (older than 1 year)
MMS data model guide: https://visualisations.aemo.com.au/aemo/di-help/Content/Data_Model/MMS_Data_Model.htm?TocPath=_____8


## Datasets
### DISPATCH INTERCONNECTORRES
> DISPATCHINTERCONNECTORRES sets out MW flow and losses on each interconnector for each dispatch period, including fields for the Frequency Controlled Ancillary Services export and import limits and extra reporting of the generic constraints set the energy import and export limits. 

Contains duplicates for multiple region<>region flows which db schema doesn't allow.

### DISPATCH INTERCONNECTION
> Inter-regional flow information common to or aggregated for regulated (i.e. not MNSP) Interconnectors spanning the From-Region and To-Region - NB only the physical run is calculated' 

Missing from MMS dataset

# WEM
https://aemo.com.au/energy-systems/electricity/wholesale-electricity-market-wem/data-wem/market-data-wa
