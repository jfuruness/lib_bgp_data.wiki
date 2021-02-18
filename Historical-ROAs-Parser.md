# Table of Contents
* [lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)
* [Collectors](https://github.com/jfuruness/lib_bgp_data/wiki/Collectors)
* [Short Description](#short-description)
* [Long Description](#long-description)
* [Usage](#usage)
* [Design Choices](#design-choices)
* [Table Schema](#table-schema)

# Short Description
The purpose of this module is to download route origin authorization data from https://ftp.ripe.net/rpki/ and insert it into the database. Either all of the data can be selected, or just the data for one particular date can be selected.
# Long Description
The purpose of this class is to download route origin authorization data and insert the data into a database. This is done through a series of steps.

1. Get the paths to all the selected csvs on the FTP server.
    * If all is selected, a depth-first search is performed to find all paths with the csv file extension.
    * If a date is selected, a depth-first search is not needed. Instead, the paths are constructed using each internet registry's directory name, followed by the date and ```roas.csv```. Then just check that a path for that date exists.
    * We parse the HTML instead of using Python's built-in FTP server library because it's faster.
    * lxml parser is faster than html.parser
2. The paths are created locally for downloading.
3. Multiprocess the download, reformatting, and insertion.
4. For reformatting the csvs:
    * Delete the first row which are the column names.
    * Delete the first column which was the URI.
    * Delete the prefix "AS" for every ASN.
    * Add the csv's date
    * Make it tab-delimited
# Usage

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
Initializing the Relationships Parser:
The Defaults for the Relationships Parser are:

| Parameter    | Default                             | Description                                                                                                       |
|--------------|-------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| date         | ```None```     | Pass a datetime object to only download for the given date. Otherwise, default to downloading all data. |
| path         | ```"/tmp/bgp_{}".format(name)```     | Not used                                                                                         |
| csv_dir      | ```"/dev/shm/bgp_{}".format(name)``` | Path for CSV files, located in RAM                                                                                |
| stream_level | ```logging.INFO```                        | Logging level for printing                                                                                        |
| section | ```"bgp"  ```                      | database section to use                                                                                      |
> Note that any one of the above attributes can be changed or all of them can be changed in any combination


To initialize Relationships_Parser with default values:
```python
from lib_bgp_data import Relationships_Parser
relationships_parser = Relationships_Parser()
```                 
To initialize Relationships_Parser with custom path, CSV directory, and logging level and database section:
```python
from logging import DEBUG
from lib_bgp_data import Relationships_Parser
relationships_parser = Relationships_Parser(path="/my_custom_path",
                                            csv_dir="/my_custom_csv_dir",
                                            stream_level=DEBUG.
                                            section="mydatabasesection")
```
Running the Relationships_Parser:

To run the Relationships Parser with defaults:
```python
from lib_bgp_data import Relationships_Parser
Relationships_Parser().run()
```
To run the Relationships Parser for with a specific URL:
```python
from lib_bgp_data import Relationships_Parser
Relationships_Parser().run(url="my_specific_url")
```

# Design Choices
* CSV insertion is done because ROA data is hosted as csv files.
* Parsing HTML instead of FTP server interactions, using sed and cut, and multiprocessing all help to reduce the running time.
* CSVs are edited to remove unwanted information, make it friendly for Postgres data types, and adding the date is useful.

# Table Schema
* [Table of contents](#table-of-contents)
* These tables contains information on the relationship data retrieved from http://data.caida.org/datasets/as-relationships/serial-2/
* Unlogged tables are used for speed
#### provider_customers Table Schema:
* [Relationships Table Schema](#table-schema)

* Contains data for customer provider pairs
* asn: Autonomous System Number *(bigint)*
* prefix: routing prefix *(cidr)*
* maxlen: max length *(smallint)*
* notbefore: Beginning of the authorization *(timestamp)*
* notafter: End of the authorization *(timestamp)*
* date_added: date of authorization *(date)*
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
#### peers Table Schema:
* [Relationships Table Schema](#table-schema)

* Contains data for peer pairs
* peer_as_1: An ASN that is a peer *(bigint)*
* peer_as_2: An ASN that is another peer *(bigint)*
* Create Table SQL:
    ```
    CREATE UNLOGGED TABLE IF NOT EXISTS
        peers (
            peer_as_1 bigint,
            peer_as_2 bigint
        );
    ```
#### ASes Table Schema:
* [Relationships Table Schema](#table-schema)

* Contains data for peer pairs
* asn: An ASN *(bigint)*
* as_type: An AS type to indicate policy it adopts, such as ROV, ROV++, etc. Used for ROV++. Numbers are from an enum called Policies. Numbers are used for faster SQL joins *(bigint)*
* Create Table SQL:
    ```
        CREATE UNLOGGED TABLE IF NOT EXISTS ases AS (
                 SELECT customer_as AS asn, 'bgp' AS as_type,
                    FALSE AS impliment FROM (
                     SELECT DISTINCT customer_as FROM provider_customers
                     UNION SELECT DISTINCT provider_as FROM provider_customers
                     UNION SELECT DISTINCT peer_as_1 FROM peers
                     UNION SELECT DISTINCT peer_as_2 FROM peers) union_temp
                 );
    ```
##### as_connectivity Table Schema:
* [Relationships Table Schema](#table-schema)

* Contains connectivity information for all ASes
* asn: An ASes ASN *(bigint)*
* connectivity: number of customers + number of peers *(integer)*
* Create Table SQL:
    ```
    CREATE UNLOGGED TABLE IF NOT EXISTS
              rovpp_as_connectivity AS (
              SELECT ases.asn AS asn,
              COALESCE(cp.connectivity, 0) + 
                COALESCE(p1.connectivity, 0) + 
                COALESCE(p2.connectivity, 0)
                  AS connectivity
              FROM rovpp_ases ases
              LEFT JOIN (SELECT cp.provider_as AS asn,
                         COUNT(cp.provider_as) AS connectivity
                         FROM rovpp_customer_providers cp
                         GROUP BY cp.provider_as) cp
              ON ases.asn = cp.asn
              LEFT JOIN (SELECT p.peer_as_1 AS asn,
                         COUNT(p.peer_as_1) AS connectivity
                         FROM rovpp_peers p GROUP BY p.peer_as_1) p1
              ON ases.asn = p1.asn
              LEFT JOIN (SELECT p.peer_as_2 AS asn,
                         COUNT(p.peer_as_2) AS connectivity
                         FROM rovpp_peers p GROUP BY p.peer_as_2) p2
              ON ases.asn = p2.asn
              );
    ```    