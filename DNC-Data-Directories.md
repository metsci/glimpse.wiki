### Default Locations

By default, DNC data will be stored in the following locations:

|            | Windows                                   | Mac OS                                | Other OSes                        |
|------------|-------------------------------------------|---------------------------------------|-----------------------------------|
| DNC_FLAT   | `%LOCALAPPDATA%\Glimpse\Data\DNC_FLAT`    | `~/Library/Glimpse/Data/DNC_FLAT`     | `~/.local/share/glimpse/DNC_FLAT` |
| DNC_RENDER | `%LOCALAPPDATA%\Glimpse\Cache\DNC_RENDER` | `~/Library/Caches/Glimpse/DNC_RENDER` | `~/.cache/glimpse/DNC_RENDER`     |


### Overriding Glimpse Data Locations

To override the default locations for all Glimpse data (not just DNC data), set the `GLIMPSE_USER_DATA` and `GLIMPSE_USER_CACHE` environment variables. See [here](Data Directories) for more information.

When choosing data locations, be aware that Glimpse data files can get large -- DNC data, for example, can take up tens of GBs. Also, disk performance can have a noticeable effect on the responsiveness of DNC functionality.


### Storing DNC Data Separately

For unusual cases where the DNC data needs to be kept separate from the Glimpse data directories, the locations for DNC data can be overridden with the following environment variables:

|            | Environment Variable |
|------------|----------------------|
| DNC_FLAT   | `GLIMPSE_DNC_FLAT`   |
| DNC_RENDER | `GLIMPSE_DNC_RENDER` |

To override the DNC data locations for a specific run of a program, pass the following JVM props:

|            | JVM Property                    |
|------------|---------------------------------|
| DNC_FLAT   | `-Dglimpse.dnc.flatDir="..."`   |
| DNC_RENDER | `-Dglimpse.dnc.renderDir="..."` |

JVM properties take precedence over environment variables.