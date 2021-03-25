Most of the code interacting with Google spreadsheets in `apero-utils` uses `gspread_pandas`, which facilitates the interaction between Google sheets and pandas dataframes.

## Quickly loading a public Google sheet.
As explained below, interacting with Google sheets that have non-public permissions requires some configuration. However, to quickly read a public google sheet, the following should do:
```
import requests
from astropy.table import Table

base_url = 'https://docs.google.com/spreadsheets/d/{}/gviz/tq?tqx=out:csv&sheet={}'
sheet_id = <ID HERE>  # ID of the Google sheet
worksheet = 0  # Tab index
sheet_url = base_url.format(sheet_id, worksheet)
rawdata = requests.get(url)
table = Table.read(rawdata.text, format='ascii')
```
This will load the data in an `astropy` table.

## Gspread/gspread-pandas configuration
Instructions to configure the google API with gspread pandas can be found in the [gspread-pandas documentation](https://gspread-pandas.readthedocs.io/en/latest/getting_started.html) (see also the [configuration page](https://gspread-pandas.readthedocs.io/en/latest/configuration.html)). You can use an already existing Google account, or create a separate one to use with Python specifically. The credentials can then be synced between workstations by copying the directory generated.

## Implementation in apero-utils
Three utilities in `apero-utils` use Google sheets with python:
  - [Object ID sheet](https://github.com/njcuk9999/apero-utils/tree/master/general/object_id) (see [Wiki page](https://github.com/njcuk9999/apero-utils/wiki/APERO-Object-Identification))
  - [Bad odometer list](https://github.com/njcuk9999/apero-utils/tree/master/spirou/sandbox/bad_odo_list) (see [Wiki page](https://github.com/njcuk9999/apero-utils/wiki/Bad-Odometers))
  - [CCF calculation tool](https://github.com/njcuk9999/apero-utils/tree/master/spirou/sandbox/ccf_tools).