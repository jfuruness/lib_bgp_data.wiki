[lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)

Collectors perform ETL. They download data from websites, clean it, and insert it into the database.

Below are the collectors we have thus far, and a short description of each (with hyperlink)

* Base Parser: Base class for all parsers/collectors below
* MRT: Downloads RIPE, RouteViews, Isolario MRT Rib dumbs
* Relationships: Downloads internet topology from Caida
* ROAs: Downloads public ROAs
* BGPStream Website: Downloads BGPMon public hijackings, Leaks, and Outages
* CDN Whitelist: Downloads ASNs that belong to CDNs
* Blacklists: Downloads ASN and prefix blacklists from multiple sources