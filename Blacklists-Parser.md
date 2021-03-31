[lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)

[Collectors](https://github.com/jfuruness/lib_bgp_data/wiki/Collectors)

# !WORK IN PROGRESS!

# Description
This module downloads and parses various sources for blacklisted IPs, ASNs, or ASN+CIDR range depending on the source. It uses three different python files, blacklist_parser.py, blacklist_source.py, and blacklist_sources.py to do so.


# Using from a script:
Basic usage:

`from lib_bgp_data import MRT_Parser`

# Modifying:
Users can add new sources...<things go here>


# Design notes
* Database columns are (asn BIGINT, prefix CIDR, source TEXT). As postgres's CIDR can handle both CIDR and individual IPv4 addresses, both are included in the `prefix` column.
    * `asn` should be self-explanatory. `source` takes the name of the source from the name of the class where the data came from, i.e. all rows generated from the class `UCE1` have source="UCE1".
* Pulling blacklists from SPAMHAUS is rather tricky. SPAMHAUS houses its blacklists on multiple mirrors, accessed vi round-robin DNS. This is usually not an issue, but for whatever reason the mirrors and the formatting of a given blacklists differ from server to server. Some servers return the blacklist as ISO-8859 text, others return a gzip. In order to ensure consistency, an IP is used, however this comes with the tradeoff that if that IP is not used by SPAMHAUS in the future the parser will fail.
* It should be noted that MIT's blacklist is a csv.

# General code documentation
* blacklist_parser.py: Main file containing `class Blacklist_Parser(Parser)`, which houses a single function to gather information for each source as gathered by `Blacklist_Source` in blacklist_source.py.

* blacklist_source.py: Houses three classes to be used as templates for specific sources:
    * `Blacklist_Source`: Base class. On initialization, if a subclass inheriting from `Blacklist_Source` has the attribute `url`, the subclass will be added into a list used by `Blacklist_Parser`. When parsing a given source it will search for ASNs in the format "AS#####" and add all parsed ASNs to the database as [<asn_number>, None, <source>] for each AS from a source.

    * `Blacklist_Source_IP(Blacklist_Source)': Modification of base class to parse IPv4 addresses. Inserts all parsed addresses into the database in the format [None, <ipv4>, <source>] for each IP from a source.

    * `Blacklist_Source_CIDR(Blacklist_Source_IP)`: Modification of `Blacklist_Source_IP` for CIDR prefixes in the format a.b.c.d/x. Inserts all parsed addresses into the database in the format [None, <prefix>, <source>] for each CIDR range from a source.

* blacklist_sources.py: Contains classes to get data from specific blacklists, and also contains parent classes for use by classes getting data from UCEPROTEXT.
    * Each 'blacklist' class has a url in it pointing to the blacklist and has its run function called by `Blacklist_Parser`.
