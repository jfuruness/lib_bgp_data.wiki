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
2. Get the urls from [https://isolar.io/Isolario_MRT_data/](https://isolar.io/Isolario_MRT_data/)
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


# Design Choices
* [Table of contents](#table-of-contents)

# Table Schema
* [Table of contents](#table-of-contents)