# Table of Contents
* [lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)
* [Collectors](https://github.com/jfuruness/lib_bgp_data/wiki/Collectors)
* [MRT](https://github.com/jfuruness/lib_bgp_data/wiki/MRT)
* [Short Description](#short-description)
* [Long Description](#long-description)
* [Usage](#usage)
* [Design Choices](#design-choices)
* [Table Schema](#table-schema)

# Short Description
The purpose of this submodule is to parse MRT files received from Ripe, Routeviews, and Isolario to obtain the prefix, origin, time, and AS path, and insert this information into the database.

# Long Description
* [Table of contents](#table-of-contents)

This submodule downloads and parses MRT Files. This is done through a series of steps.
1. Make an api call to https://bgpstream.caida.org/broker/data
    * Handled in _get_mrt_urls function
    * This will return json for rib files which contain BGP announcements
    * From this we parse out urls for the BGP dumps
    * This only returns the first dump for the time interval given
        * However, we only want one dump, multiple dumps would have data that conflicts with one another
        * For longer intervals use one BGP dump then updates
2. Get the urls from [https://www.isolario.it/Isolario_MRT_data/](https://www.isolario.it/Isolario_MRT_data/)
    * Handled in _get_mrt_urls function
    * By using the custom naming scheme we can get all the MRT files for the relevant time period
3. Then all the mrt files are downloaded in parallel
    * Handled in MRT_Parser class
    * This instantiates the MRT_File class with each url
        * utils.download_file handles downloading each particular file
    * Four times the CPUs is used for thread count since it is I/O bound
        * Mutlithreading with GIL lock is better than multiprocessing since this is just intensive I/O in this case
    * Downloaded first so that we parse the largest files first
    * In this way, more files are parsed in parallel (since the largest files are not left until the end)
4. Then all mrt_files are parsed in parallel
    * Handled in the MRT_Parser class
    * The mrt_files class handles the actual parsing of the files
    * CPUs - 1 is used for thread count since this is a CPU bound process
    * Largest files are parsed first for faster overall parsing
    * bgpscanner is the fastest BGP dump scanner so it is used for tests
    * Note that for our process, bgpscanner is modified to include malformed announcements. We include these because they are present in the actual MRT files so they must be present on the internet
    * bgpdump is kept for unit testing, and is an optional parameter for this step
    * sed is used because it is cross compatible and fast
        * Must use regex parser that can find/replace for array format
        * AS Sets are not parsed because they are unreliable, these are less than .5% of all announcements
5. Parsed information is stored in csv files, and old files are deleted
    * This is handled by the MRT_File class
    * This is done because there is thirty to one hundred gigabytes
        * Fast insertion is needed, and bulk insertion is the fastest
    * CSVs are chosen over binaries even though they are slightly slower
        * CSVs are more portable and don't rely on postgres versions
        * Binary file insertion relies on specific postgres instance
    * Old files are deleted to free up space
6. CSV files are inserted into postgres using COPY, and then deleted
    * This is handled by MRT_File class
    * COPY is used for speedy bulk insertions
    * Files are deleted to save space
    * Duplicates are not deleted because this is an intensive process
        * There are not a lot of duplicates, so it's not worth the time
        * The overall project takes longer if duplicates are deleted
        * A duplicate has the same AS path and prefix
7. VACUUM ANALYZE is then called to analyze the table for statistics

# Usage
* [Table of contents](#table-of-contents)

## From the Command Line
Best way:
```bash
lib_bgp_data --mrt_parser
```
For debugging:
```bash
lib_bgp_data --mrt_parser --debug
```
This example must be run over the package, so cd into one directory above that package
```bash
python3 -m lib_bgp_data --mrt_parser
```
## From a Script:
Initializing the MRT Parser:

**Please note that for all of these examples - your python env MUST still be activated.**


The Defaults for the MRT Parser are the same as the [base parser's](base-parser-usage) it inherits:

| Parameter    | Default                             | Description                                                                                                       |
|--------------|-------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| name         | ```self.__class__.__name__```     | The purpose of this is to make sure when we clean up paths at the end it doesn't delete files from other parsers. |
| path         | ```"/tmp/bgp_{}".format(name)```     | Not used                                                                                         |
| csv_dir      | ```"/dev/shm/bgp_{}".format(name)``` | Path for CSV files, located in RAM                                                                                |
| stream_level | ```logging.INFO```                        | Logging level for printing                                                                                        |
| section | ```"bgp"  ```                      | database section to use                                                                                      |
> Note that any one of the above attributes can be changed or all of them can be changed in any combination

To initialize MRT_Parser with default values:
```python
from lib_bgp_data import MRT_Parser
mrt_parser = MRT_Parser()
```

To initialize MRT_Parser with custom path, CSV directory, section, and logging level:
```python
from logging import DEBUG
from lib_bgp_data import MRT_Parser
mrt_parser = MRT_Parser(path="/my_custom_path",
                        csv_dir="/my_custom_csv_dir",
                        stream_level=DEBUG,
                        section="mydbsection")
```

Running the MRT Parser:

Note that only the first MRT file is collected between the start and end times

| Parameter    | Default                             | Description                                                                                                       |
|--------------|-------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| start         | ```utils.get_default_start()```     | This is an epoch timestamp specifying the start time for which to collect MRT Files|
| end         | ```utils.get_default_end()```     |This is the end time for which to stop collecting MRT files                                                            |
| api_param_mods      | ```{}``` | Optional parameters to pass to Caida API, should be used when trying to limit input. See [https://bgpstream.caida.org/docs/api/broker#Data-API](https://bgpstream.caida.org/docs/api/broker#Data-API) for all possible parameters, and further usage examples below.                                                                               |
| download_threads | ```None```                        | Number of threads to download files. Later gets changed to cpu_count * 4 since this is mostly an I/O bound process                                                                                       |
| parse_threads | ```None```                        | Number of threads to parse files. Later gets changed to cpu_count. This is because for each thread, a bgpscanner thread, sed thread, csv writing thread are all spawned. Probably should optimize this.                                                                                        |
| IPV4 | ```True```                        | Keep IPV4 prefixes                                                                                        |
| IPV6 | ```False```                        | Keep IPV6 prefixes. False by default since the extrapolator cannot handle them, and discards them anyways.                                                                                        |
| bgpscanner | ```True```                        | Use bgpscanner for parsing. If false uses bgpdump, which is slower and is only used for unit testing                                            |
| Sources | ```MRT_Sources.__members__.values()``` | A list of possible sources for MRT Files to be parsed from. Currently listed at the time of writing are MRT_Sources.RIPE, MRT_Sources.ROUTE_VIEWS, and MRT_Sources.ISOLARIO. See example usage below if you'd like to exclude some.

> Note that any one of the above attributes can be changed or all of them can be changed in any combination

API params that cannot be changed:

```python
{'human': True,  # This value cannot be changed
'intervals': ["{},{}".format(start, end)],  # This value cannot be changed
'types': ['ribs']
}
```

To run the MRT Parser with defaults:
```python
from lib_bgp_data import MRT_Parser
MRT_Parser().run()
```
To run the MRT Parser with specific time intervals:
```python
from lib_bgp_data import MRT_Parser
MRT_Parser().run(start=1558974033, end=1558974033)
```
To run the MRT Parser with custom api parameters:

See: [https://bgpstream.caida.org/docs/api/broker](https://bgpstream.caida.org/docs/api/broker) for full listof API Parameters. Note that these params are only added to a dictionary of:
 {'human': True,  'intervals': ["{},{}".format(start, end)]}
In this example we get all RIB files from a specific collector, route-views2. Note that we will still get all the MRT files from isolario, since we did not exclude them in the sources.
```python
from lib_bgp_data import MRT_Parser
MRT_Parser().run(api_param_mods={"collectors[]": ["route-views2", "rrc03"]})
```

To run the MRT Parser with custom api parameters, and exclude Isolario collectors:

See: [https://bgpstream.caida.org/docs/api/broker](https://bgpstream.caida.org/docs/api/broker) for full listof API Parameters. Note that these params are only added to a dictionary of:
 {'human': True,  'intervals': ["{},{}".format(start, end)]}
In this example we get all RIB files from a specific collector, route-views2. We also only include RIPE and ROUTE_VIEWS (Discluding ISOLARIO)

```python
from lib_bgp_data import MRT_Parser, MRT_Sources
MRT_Parser().run(api_param_mods={"collectors[]": ["route-views2", "rrc03"]},
                 sources=[MRT_Sources.RIPE, MRT_Sources.ROUTE_VIEWS])
```

To run the MRT Parser with specific time intervals and bgpdump (this will be much slower):
```python
from lib_bgp_data import MRT_Parser
MRT_Parser().run(start=1558974033,
                 end=1558974033,
                 bgpscanner=False)
```

To run the MRT Parser with specific time intervals and IPV4 and IPV6 data:
```python
from lib_bgp_data import MRT_Parser
MRT_Parser().run(start=1558974033,
                 end=1558974033,
                 IPV4=True,
                 IPV6=True)
```
To run the MRT Parser with specific time intervals and different number of threads:
```python
from multiprocessing import cpu_count
from lib_bgp_data import MRT_Parser
MRT_Parser().run(start=1558974033,
                 end=1558974033,
                 download_threads=cpu_count(),
                 parse_threads=cpu_count()//4)
```

# Design Choices
* [Table of contents](#table-of-contents)
* We only want the first BGP dump
    * Multiple dumps have conflicting announcements
    * Instead, for longer intervals use one BGP dump and updates (not yet implimented)
* Due to I/O bound downloading:
    * Multithreading is used over multiprocessing for less memory
    * Four times CPUs is used for thread count
* Downloading is done and completed before parsing
    * This is done to ensure largest files get parsed first
    * Results in fastest time
    * Inexistent files from Isolario are not downloaded. Caida API silently ignores these.
* Downloading completes 100% before parsing because synchronization primitives make the program slower if downloading is done until threads are available for parsing
* Largest files are parsed first because due to the difference in file size there is more parallelization achieved when parsing largest files first resulting in a faster overall time
* CPUs - 1 is used for thread count since the process is CPU bound
    * For our machine this is the fastest, feel free to experiment
* Data is bulk inserted into postgres
    * Bulk insertion using COPY is the fastest way to insert data into postgres and is neccessary due to massive data size
* Parsed information is stored in CSV files
    * Binary files require changes based on each postgres version
    * Not as compatable as CSV files
* Duplicates are not deleted to save time, since there are very few
    * A duplicate has the same AS path and prefix
* bgpscanner is the fastest BGP dump scanner so it is used
* bgpdump used to be the only parser that didn't ignore malformed announcements, but now with a change bgpscanner does this as well
    * This was a problem because some ASes do not ignore these errors
* sed is used for regex parsing because it is fast and portable
* AS Sets are not parsed because they are unreliable, and are only .5% of all announcements
# Table Schema
* [Table of contents](#table-of-contents)
    * This table contains information on the MRT Announcements retrieved from the https://bgpstream.caida.org/broker/data and https://isolar.io/Isolario_MRT_data/
    * Unlogged tables are used for speed
    * prefix: The prefix of an AS *(CIDR)*
    * as\_path: An array of all the AS numbers in the   AS Path (*bigint ARRAY)*
    * origin: The origin AS *(bigint)*
    * time: Epoch Time that the announcement was first seen *(bigint)*
    * Create Table SQL:
        ```
        CREATE UNLOGGED TABLE IF NOT EXISTS
            mrt_announcements (
                prefix cidr,
                as_path bigint ARRAY,
                origin bigint,
                time bigint
            );
        ```