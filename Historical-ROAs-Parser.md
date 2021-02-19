# Table of Contents
* [lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)
* [Collectors](https://github.com/jfuruness/lib_bgp_data/wiki/Collectors)
* [Short Description](#short-description)
* [Long Description](#long-description)
* [Usage](#usage)
* [Design Choices](#design-choices)
* [Table Schema](#table-schema)

# Short Description
The purpose of this module is to download route origin authorization data from https://ftp.ripe.net/rpki/ and insert it into the database. Either all of the data can be downloaded, or just the data for one particular date can be downloaded.
# Long Description
[Table of contents](#table-of-contents)

The purpose of this class is to download route origin authorization data and insert the data into a database. This is done through a series of steps.

1. Get the paths to all of the selected CSVs on the FTP server.
    * If all of the data is desired, a depth-first search is performed to find all paths that lead to a CSV file. All CSVs that exist under the rpki directory are named ```roas.csv```, which contain the ROA data.
    * If a date is selected, a depth-first search is not needed. Instead, 11 possible paths are constructed and checked for existence. There is a subdirectory for each internet registry. Then, each date-part (year-month-day) is a subdirectory, and finally ```roas.csv``` is added to complete the path. E.g. https://ftp.ripe.net/rpki/afrinic.tal/2019/08/01/roas.csv
    * We parse the HTML instead of using Python's built-in FTP server library because it's faster. lxml parser is also faster than html.parser.
2. File paths are checked against the running list of files already processed to avoid re-doing work. The parsed paths are recorded in the ```historical_roas_parsed``` table in the database.
3. The paths are created locally for downloading.
4. Multiprocess the downloading, reformatting, and database insertion.
5. The following edits are done to reformat the CSVs:
    * Delete the first row which are the column names.
    * Delete the first column which was the URI (unnecessary data).
    * Delete the prefix "AS" for every ASN (for compliance with Postgres bigint data type).
    * Add the csv's date (useful).
    * Make it tab-delimited (our utils.csv_to_db function uses tab-delimited CSVs).
# Usage
[Table of contents](#table-of-contents)
## From the Command Line
Best way:
```bash
lib_bgp_data --historical_roas_parser
```
For debugging:
```bash
lib_bgp_data --historical_roas_parser --debug
```
This example must be run over the package, so cd into one directory above that package
```bash
python3 -m lib_bgp_data --historical_roas_parser
```
## From a Script:
Initializing the Historical ROAs Parser:
The Defaults for the Historical ROAs are:

| Parameter    | Default                             | Description                                                                                                       |
|--------------|-------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| name         | ```self.__class__.__name__```     | The purpose of this is to make sure when we clean up paths at the end it doesn't delete files from other parsers. |
| path         | ```"/tmp/bgp_{}".format(name)```     | Not used                                                                                         |
| csv_dir      | ```"/dev/shm/bgp_{}".format(name)``` | Path for CSV files, located in RAM                                                                                |
| stream_level | ```logging.INFO```                        | Logging level for printing                                                                                        |
| section | ```"bgp"  ```                      | database section to use                                                                                      |
> Note that any one of the above attributes can be changed or all of them can be changed in any combination


To initialize Historical_ROAs_Parser with default values:
```python
from lib_bgp_data import Historical_ROAs_Parser
hist_roas_parser = Historical_ROAs_Parser()
```                 
To initialize Historical_ROAs_Parser with custom path, CSV directory, and logging level and database section:
```python
from logging import DEBUG
from lib_bgp_data import Historical_ROAs_Parser
hist_roas_parser = Historical_ROAs_Parser(path="/my_custom_path",
                                          csv_dir="/my_custom_csv_dir",
                                          stream_level=DEBUG,
                                          section="mydatabasesection")
```
Running the Historical_ROAs_Parser:

To run the Historical_ROAs_Parser with defaults:
```python
from lib_bgp_data import Historical_ROAs_Parser
Historical_ROAs_Parser().run()
```
To run the Historical_ROAs_Parser for a specific date:
```python
from datetime import date
from lib_bgp_data import Historical_ROAs_Parser
Historical_ROAs_Parser().run(date(2019, 8, 1))
```

# Design Choices
[Table of contents](#table-of-contents)
* CSV insertion is done because ROA data is hosted as csv files and it's fast for Postgres insertion.
* Parsing HTML instead of FTP server interactions, using sed and cut, and multiprocessing all help to reduce the running time.
* CSVs are edited to remove unwanted information, make it friendly for Postgres data types, and adding the date is useful.

# Table Schema
[Table of contents](#table-of-contents)
* These tables contains information on the route origin authorization data retrieved from https://ftp.ripe.net/rpki/
* Unlogged tables are used for speed
#### historical_roas Table Schema:

* Contains data for route origin authorizations
* asn: Autonomous System Number *(bigint)*
* prefix: IP address prefix *(cidr)*
* maxlen: maximum prefix length allowed *(smallint)* (https://labs.ripe.net/Members/AlexBand/using-the-maximum-length-option-in-roas)
* notbefore: Beginning of the authorization period *(timestamp)*
* notafter: End of the authorization period *(timestamp)*
* date_added: Date ROA was added *(date)*
* Create Table SQL:
    ```
    CREATE UNLOGGED TABLE IF NOT EXISTS {self.name} (
                  asn bigint,
                  prefix cidr,
                  maxlen smallint,
                  notbefore timestamp,
                  notafter timestamp,
                  date_added date);
    ``` 
#### historical_roas_parsed Table Schema:

* For remembering all the files we've already parsed
* file: file path *(text)*
* Create Table SQL:
    ```
    CREATE UNLOGGED TABLE IF NOT EXISTS {self.name} (
                    file text
                    );
    ``` 