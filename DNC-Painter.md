Glimpse's DncPainter shows information from Digital Nautical Charts. DNC data for some parts of the world is available for download from the [National Geospatial-Intelligence Agency](http://msi.nga.mil/NGAPortal/DNC.portal). (NOTE: For many parts of the world, only patches are available for download, rather than the full database. For rendering purposes, the full database is required.)

The DNC charts come in a form that isn't well suited to fast rendering. Glimpse addresses this problem in two steps:

1. Convert from the original VPF format to DNC_FLAT format, which allows fast loading
2. Project from DNC_FLAT format to DNC_RENDER format, which allows fast rendering

Glimpse write the DNC_FLAT and DNC_RENDER data to disk. The data can be pretty large (tens of GB), so it is worth thinking through where it will get stored, and possibly overriding the default location (e.g. by setting the appropriate environment variables). Details about DNC data dirs are [here](DNC Data Directories), and more info about Glimpse data dirs in general is [here](Data Directories).

Conversion to DNC_RENDER is done on-the-fly while the painter runs, but conversion to DNC_FLAT has to be done up front.


### DNC Data Directories

By default, DNC data will be stored in the following locations:

|            | Windows                                   | Mac OS                                | Other OSes                        |
|------------|-------------------------------------------|---------------------------------------|-----------------------------------|
| DNC_FLAT   | `%LOCALAPPDATA%\Glimpse\Data\DNC_FLAT`    | `~/Library/Glimpse/Data/DNC_FLAT`     | `~/.local/share/glimpse/DNC_FLAT` |
| DNC_RENDER | `%LOCALAPPDATA%\Glimpse\Cache\DNC_RENDER` | `~/Library/Caches/Glimpse/DNC_RENDER` | `~/.cache/glimpse/DNC_RENDER`     |

If you want to override the default locations, the recommended method is to set the `GLIMPSE_USER_DATA` and `GLIMPSE_USER_CACHE` environment variables. See [here](Data Directories) for more information.

When choosing data locations, be aware that data files can get large -- DNC data, for example, can take up tens of GBs. Also, disk performance can have a noticeable effect on the responsiveness of DNC functionality.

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


### Converting from VPF to DNC_FLAT

To convert from VPF to DNC_FLAT, run the `Vpf2FlatConverter` tool in the glimpse-extras-examples module. You only need to do this once for a given set of DNC databases.

![](images/DncConverter1.png)

In the `VPF Parent` field, enter the path of the parent directory that contains the DNC database directories:

    /home/mike/DNC/
        dnc01/
           a0112483/
           a0112485/
           ...
        dnc02/
        ...

In this case, the parent dir is `/home/mike/DNC`:

![](images/DncConverter2.png)

Select the checkboxes for the DNC databases you wish to convert. There are `Select All` and `Select None` buttons on the right. Here, we will convert DNC01 and DNC02:

![](images/DncConverter3.png)

In the `FLAT Parent` field, enter the path of the destination directory. Typically the default value should be used -- that's where DncPainter will look for the data, by default. Here, we will use the default location for Linux:

![](images/DncConverter4.png)

Click the `Convert` button, and wait for conversion to complete:

![](images/DncConverter6.png)


### Running DncPainterExample

If you wrote the DNC_FLAT data to the default path, just run `DncPainterExample`:

![](images/DncPainterExample.png)

To use a different DNC_FLAT location, run `DncPainterExample` with the the JVM property `-Dglimpse.dnc.flatDir="..."`.