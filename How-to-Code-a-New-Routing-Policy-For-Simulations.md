# Table of Contents
* [lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)
* [Simulations](https://github.com/jfuruness/lib_bgp_data/wiki/Simulations)
* [Short Description](#short-description)
* [Long Description](#long-description)

# Short Description
How to create a new routing policy to run during the simulations

# Long Description
* [Table of contents](#table-of-contents)

To start with, add a new policy entry to  [routing policies enum](https://github.com/jfuruness/lib_bgp_data/blob/ab44b5eb94b49ea5063d97ccbc079dc1f34e4c7c/lib_bgp_data/simulations/enums.py#L19). This will signify your new routing policy.

Afterwards, you need to modify the [bgp-extrapolator](https://github.com/c-morris/BGPExtrapolator) to run this policy. Unfortunately I am not in charge of that tool, so I do not have the documentation to do this.

After that it's simply a matter of running the [simulator](https://github.com/jfuruness/lib_bgp_data/wiki/Simulator). Everything else is taken care of behind the scenes to make it easier for new developers.