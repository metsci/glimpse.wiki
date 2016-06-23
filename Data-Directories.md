Some Glimpse components need a place on disk to store data to be rendered, or to cache temporary data.


### Data vs. Cache

"Cache" directories can be freely deleted when not in use by a running program. They will be repopulated the next time the program runs.

"Data" directories contain permanent data, which is hard or impossible to regenerate, and should not be deleted (unless it is no longer needed).


### User vs. Shared

"User" directories are generally assumed to be readable and writable by the current user.

"Shared" directories are assumed to be read-only to multiple users.


### Default Locations

Glimpse will use the following directories by default:

|             | Windows                          |
|-------------|----------------------------------|
| Shared data | `%ALLUSERSPROFILE%\Glimpse\Data` |
| User data   | `%LOCALAPPDATA%\Glimpse\Data`    |
| User cache  | `%LOCALAPPDATA%\Glimpse\Cache`   |

|             | Mac OS                                      |
|-------------|---------------------------------------------|
| Shared data | `/Library/Application Support/Glimpse/Data` |
| User data   | `~/Library/Glimpse/Data`                    |
| User cache  | `~/Library/Caches/Glimpse`                  |

|             | Other OSes               |
|-------------|--------------------------|
| Shared data | `/var/lib/glimpse/data`  |
| User data   | `~/.local/share/glimpse` |
| User cache  | `~/.cache/glimpse`       |


### Overriding with Environment Variables

To use different locations, set the following environment vars:

|             | Environment Variable  |
|-------------|-----------------------|
| Shared data | `GLIMPSE_SHARED_DATA` |
| User data   | `GLIMPSE_USER_DATA`   |
| User cache  | `GLIMPSE_USER_CACHE`  |

When choosing data locations, be aware that data files can get large, depending on what parts of Glimpse you're using (DNC data, for example, can take up tens of GBs). Also, disk performance can have a noticeable effect on the smoothness of some Glimpse functionality.


### Overriding with JVM Properties

To override the locations for a specific run of a program, pass the following JVM props:

|             | JVM Property                    |
|-------------|---------------------------------|
| Shared data | `-Dglimpse.sharedDataDir="..."` |
| User data   | `-Dglimpse.userDataDir="..."`   |
| User cache  | `-Dglimpse.userCacheDir="..."`  |

JVM properties take precedence over environment variables.