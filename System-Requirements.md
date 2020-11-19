[lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)

[lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki/Installation)

You will need a database running the latest version of Postgres and python3.8. This software also has only ever been tested on Ubuntu.

As far as hardware goes, it depends on what you want to run. If you want to run the entire internet, that could store close to 500-1000GB of data and take a long time (2-3 days, depending on your hardware). I'd recommend always using over 1000GB of storage.

For a fast database, you will want SSDs. Anything that isn't RAID1 or RAID10 is slower. We don't care about data corruption, so RAID1 is fine (we can regenerate data easily)

For cores, the more the merrier. Multiple processes utilize all 12 on our server, and would do more if they could. That's also not counting Postgres, which also uses all of them. Sometimes these cores result in near linear speedup, so without them processes will vastly slow.

RAM again depends on how much you want to run. The more RAM, the more prefixes the extrapolator can process at once. Our machine uses 80GB and we wish we had more.