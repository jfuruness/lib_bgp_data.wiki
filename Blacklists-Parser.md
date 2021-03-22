[lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)

[Collectors](https://github.com/jfuruness/lib_bgp_data/wiki/Collectors)

# !WORK IN PROGRESS!

# Short Description
The purpose of this module is to collect and insert into a database blacklisted IPs, ASNs, and ASN+CIDR IP ranges into a database, from various sources as listed in sources.txt.

# Long description
This module downloads and parses various sources for blacklisted IPs, ASNs, or ASN+CIDR range depending on the source. It uses three different files, blacklist_parser.py, blacklist_source.py, and blacklist_sources.py to do so.


# Using from a script:


# Design notes
* Database columns are (asn BIGINT, prefix CIDR, source TEXT). As postgres's CIDR can handle both CIDR and individual IPv4 addresses, both are included in the `prefix` column.
    * `asn` should be self-explanatory. `source` takes the name of the source from the name of the class where the data came from, i.e. all rows generated from the parsed 

# Design documentation
* blacklist_parser.py: Main file containing `class Blacklist_Parser(Parser)`, which houses a single function to gather information for each source as gathered by `Blacklist_Source` in blacklist_source.py.

* blacklist_source.py: Houses three classes to be used as templates for specific sources:
    * `Blacklist_Source`: Base class. On initialization, if a subclass inheriting from `Blacklist_Source` has the attribute `url`, the subclass will be added into a list used by `Blacklist_Parser`. When parsing a given source it will search for ASNs in the format "AS#####" and add all parsed ASNs to the database as [<asn_number>, None, <source>] for each AS from a source.

    * `Blacklist_Source_IP(Blacklist_Source)': Modification of base class to parse IPv4 addresses. Inserts all parsed addresses into the database in the format [None, <ipv4>, <source>] for each IP from a source.

    * `Blacklist_Source_CIDR(Blacklist_Source_IP)`: Modification of `Blacklist_Source_IP` for CIDR prefixes in the format a.b.c.d/x. Inserts all parsed addresses into the database in the format [None, <prefix>, <source>] for each CIDR range from a source.
