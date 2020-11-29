[lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)

Collectors perform ETL. They download data from websites, clean it, and insert it into the database.

Below are the collectors we have thus far, and a short description of each (with hyperlink)

* [AS Rank](https://github.com/jfuruness/lib_bgp_data/wiki/AS-Rank-Parser): (needs docs) Parses AS Rank data
* [ASN Metadata](https://github.com/jfuruness/lib_bgp_data/wiki/ASN-Metadata-Parser): (needs docs) Parses country, continent, holding organization of an ASN
* [Base](https://github.com/jfuruness/lib_bgp_data/wiki/Base-Parser): Base class for all parsers/collectors
* [BGPStream Website](https://github.com/jfuruness/lib_bgp_data/wiki/BGPStream-Website-Parser): Downloads BGPMon public hijackings, Leaks, and Outages
* [Blacklists](https://github.com/jfuruness/lib_bgp_data/wiki/Blacklists-Parser): (needs docs and merged branch) Downloads ASN and prefix blacklists from multiple sources
* [CDN Whitelist](https://github.com/jfuruness/lib_bgp_data/wiki/CDN-Whitelist-Parser): Downloads ASNs that belong to CDNs
* [Historical ROAs](https://github.com/jfuruness/lib_bgp_data/wiki/Historical-ROAs-Parser): (needs docs and review) Parses historical ROA information
* [Hurricane](https://github.com/jfuruness/lib_bgp_data/wiki/Hurricane-Parser): (needs docs and merged branch) Parses Hurricane data
* [MRT](https://github.com/jfuruness/lib_bgp_data/wiki/MRT): Downloads RIPE, RouteViews, Isolario MRT Rib dumbs
* [Relationships](https://github.com/jfuruness/lib_bgp_data/wiki/Relationships-Parser): Downloads internet topology from Caida
* [ROAs](https://github.com/jfuruness/lib_bgp_data/wiki/ROAs-Parser): Downloads public ROAs
* [RPKI Validator](https://github.com/jfuruness/lib_bgp_data/wiki/RPKI-Validator): Contains RPKI Validator Parser, which inputs MRT announcements and gets out ROA data. Also has a wrapper for the RPKI Validator.