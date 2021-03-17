[lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)

[Collectors](https://github.com/jfuruness/lib_bgp_data/wiki/Collectors)

# !WORK IN PROGRESS!

# Short Description
The purpose of this module is to collect and insert into a database blacklisted IPs, ASNs, and ASN+CIDR IP ranges into a database, from various sources as listed in sources.txt.

# Long description
This module downloads and parses various sources for blacklisted IPs, ASNs, or ASN+CIDR range depending on the source. It uses three different files, blacklist_parser.py, blacklist_source.py, and blacklist_sources.py to do so.

* blacklist_parser.py 