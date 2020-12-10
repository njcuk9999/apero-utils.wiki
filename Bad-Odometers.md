## Management
Bad odometers that were manually flagged can be found in [this Google sheet](https://docs.google.com/spreadsheets/d/13idu6tx-Zvzp-G9cjOSz-y5FH3E4a0T4Sdlw0235CNs/edit#gid=0).

A [separate document](https://docs.google.com/spreadsheets/d/1gvMp1nHmEcKCUpxsTxkx-5m115mLuQIGHhxJCyVoZCM/edit#gid=0) is used to facilitate the interaction of the code with this list. The synchronization of this document with the manually flagged odometers is done with the [manual_to_auto.py](https://github.com/njcuk9999/apero-utils/blob/master/spirou/sandbox/bad_odo_list/manual_to_auto.py) script.

## Removing bad Odometers in CCF Calculations
The `check_blacklist.py` in [ccf_tools](https://github.com/njcuk9999/apero-utils/tree/master/spirou/sandbox/ccf_tools) can be used to remove these odometers when computing RV timeseries. The file is used by the `getrv.py` script, but can also be used separately with custom arguments allowing to use a local file or another Google sheet as the odometer list.