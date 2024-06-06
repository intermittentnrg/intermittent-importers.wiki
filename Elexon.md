# Datasets

### Generation per fuel type and transmission
Resolution: 5 minutes

https://bmrs.elexon.co.uk/api-documentation/endpoint/datasets/FUELINST

### Generation per type
https://bmrs.elexon.co.uk/api-documentation/endpoint/datasets/AGPT

This dataset is preferred as it splits out onshore/offshore wind and includes solar.

But wind data is very strange at high resolution, like 2 datasets interleaved together.

### Capacity per type
https://bmrs.elexon.co.uk/api-documentation/endpoint/datasets/IGCA

splits out onshore/offshore wind and include solar.

### Load
Resolution: 30 minutes

ATL only has data after 2021, has gaps.
https://bmrs.elexon.co.uk/api-documentation/endpoint/demand/actual/total

https://bmrs.elexon.co.uk/api-documentation/endpoint/datasets/ATL

Contains duplicate rows per startTime, first row encountered seems to be latest data.

### Generation per unit
https://bmrs.elexon.co.uk/api-documentation/endpoint/datasets/B1610

### Capacity per unit
https://bmrs.elexon.co.uk/api-documentation/endpoint/datasets/IGCPU

### Temperature
https://bmrs.elexon.co.uk/api-documentation/endpoint/temperature