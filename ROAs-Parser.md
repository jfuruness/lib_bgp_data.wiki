# DO NOT USE!!! This appears to be very different from the roas we get when we use the actual RPKI validator. I don't know if this is due to differences in tals, etc. But DO NOT TRUST THIS SOURCE!
#### This is left only as an example of how to build a parser, since it is incredibly simple






# Table of Contents
* [lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)
* [Collectors](https://github.com/jfuruness/lib_bgp_data/wiki/Collectors)
* [Short Description](#short-description)
* [Long Description](#long-description)
* [Usage](#usage)
* [Design Choices](#design-choices)
* [Table Schema](#table-schema)

# Short Description
The purpose of this submodule is to parse Roa data received from https://rpki-validator.ripe.net/api/export.json, converting this data into csvs and inserting this data into the database.

# Long Description
* [Table of contents](#table-of-contents)

The purpose of this parser is to download ROAs from rpki and insert them into a database. This is done through a series of steps.

1. Clear the Roas table
   * Handled in the parse_roas function
2. Make an API call to https://rpki-validator.ripe.net/api/export.json
   * Handled in the _get_json_roas function
   * This will get the json for the roas
3. Format the roa data for database insertion
   * Handled in the _format_roas function
4. Insert the data into the database
   * Handled in the utils.rows_to_db
    * First converts data to a csv then inserts it into the database
    * CSVs are used for fast bulk database insertion
5. An index is created on the roa prefix
    * The purpose of this is to make the SQL query faster when joining with the mrt announcements

# Usage
* [Table of contents](#table-of-contents)

## From the Command Line
```lib_bgp_data --roas_parser```

For debugging:
```bash
lib_bgp_data --roas_parser --debug
```

The other way you can run it is with:
```python3 -m lib_bgp_data --roas_parser```
## From a Script:
Initializing the ROAs_Parser:


| Parameter    | Default                             | Description                                                                                                       |
|--------------|-------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| name         | ```self.__class__.__name__```     | The purpose of this is to make sure when we clean up paths at the end it doesn't delete files from other parsers. |
| path         | ```"/tmp/bgp_{}".format(name)```     | Not used                                                                                         |
| csv_dir      | ```"/dev/shm/bgp_{}".format(name)``` | Path for CSV files, located in RAM                                                                                |
| stream_level | ```logging.INFO```                        | Logging level for printing                                                                                        |
| section | ```"bgp"  ```                      | database section to use                                                                                      |
> Note that any one of the above attributes can be changed or all of them can be changed in any combination

To initialize ROAs_Parser with default values:
```python
from lib_bgp_data import ROAs_Parser
roas_parser = ROAs_Parser()
```                 
To initialize ROAs_Parser with custom path, CSV directory, and logging level and section:
```python
from logging import DEBUG
from lib_bgp_data import ROAs_Parser
roas_parser = ROAs_Parser(path="/my_custom_path",
                          csv_dir="/my_custom_csv_dir",
                          stream_level=DEBUG,
                          section="mydatabasesection")
```
To run the ROAs_Parser with defaults (there are no optional parameters):
```python
from lib_bgp_data import ROAs_Parser
ROAs_Parser().parse_roas()
```

# Design Choices
* [Table of contents](#table-of-contents)
* CSVs are used for fast database bulk insertion
* An index on the prefix is created on the roas for fast SQL joins     
# Table Schema
* [Table of contents](#table-of-contents)
* This table contains information on the ROAs retrieved from the https://rpki-validator.ripe.net/api/export.json
* Unlogged tables are used for speed
* asn: The ASN of an AS *(bigint)*
* prefix: The prefix of an AS *(CIDR)*
* max_length: Max length specified by roa (*bigint)*
* Create Table SQL:
    ```
    CREATE UNLOGGED TABLE IF NOT EXISTS
        roas (
            asn bigint
            prefix cidr,
            max_length integer
        );
    ```