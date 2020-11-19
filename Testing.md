[lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)

NOTE: Along with everything else in this package, you must have your python environment activated before running any of these commands.

NOTE: Due to the size of the data, if you run all these tests, it will take a long time.


Run tests on install by doing:
```pip3 install lib_bgp_data --force --install-option test```
This will install the package, force the command line arguments to be installed, and run the tests

You can test the package if in development by moving/cd into the directory where setup.py is located and running:
```python3 setup.py test```

To test a specific submodule, run pytest --markers. Then you can run pytest -m <submodule_name> and only tests from that submodule will be run.

Also note that (relatively) slow tests are marked as slow. So you can not run slow tests by doing pytest -m "not slow".

All the skipped tests are for the new hires to fill in.