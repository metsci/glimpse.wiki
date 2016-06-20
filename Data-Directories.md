Some Glimpse components need a place on disk to store data to be rendered, or to cache temporary data.

### Default Locations
Glimpse will use the following directories by default:

|             | Windows                          | Mac OS                     | Other OSes               |
|-------------|----------------------------------|----------------------------|--------------------------|
| Shared data | `%ALLUSERSPROFILE%\Glimpse\Data` | `/Library/Application Support/Glimpse/Data` | `/var/lib/glimpse/data` |
| User data   | `%LOCALAPPDATA%\Glimpse\Data`    | `~/Library/Glimpse/Data`   | `~/.local/share/glimpse` |
| User cache  | `%LOCALAPPDATA%\Glimpse\Cache`   | `~/Library/Caches/Glimpse` | `~/.cache/glimpse`       |

### Overriding with Environment Variables
To use different locations, set the following environment vars:
* `GLIMPSE_SHARED_DATA`
* `GLIMPSE_USER_DATA`
* `GLIMPSE_USER_CACHE`

When choosing data locations, be aware that data files can get large, depending on what parts of Glimpse you're using (e.g. DNCs). Also, disk performance can have a noticeable effect on the smoothness of some Glimpse functionality.

### Overriding with JVM Properties
To override the locations for a specific run of a program, pass the following JVM props:
* `-Dglimpse.sharedDataDir="..."`
* `-Dglimpse.userDataDir="..."`
* `-Dglimpse.userCacheDir="..."`

If the JVM props are defined, they take precedence over the environment vars above.