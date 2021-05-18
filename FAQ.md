[lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)

Q: I don't understand BGP, ROV, inter-domain routing, etc.?

A: It is unfortunately beyond what I can explain in a wiki. I would recommend buying inter networking with TCP/IP by Douglas E. Comer (latest edition) and reading it through. Afterwards, contact me and I will provide you with some links to some papers detailing more research in this specific area

Q: What is the fastest way to dump these tables?

A: pgdump bgp | pigz -p <numthreads> > jdump.sql.gz I have tested all of the different possibilities, and this is the fastest for dumping and reuploading for our tables. Note that indexes do not get dumped and must be recreated.

Q: How to reupload tables?

A: zcat db.sql.gz | psql bgp