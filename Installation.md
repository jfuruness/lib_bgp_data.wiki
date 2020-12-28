[lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)

* Disclaimer *: NOTE - this doc will get edited before stable release in 2021. Until then, if you need help and aren't a part of our team please feel free to email jfuruness@gmail.com.

1. Ensure you meet the following [System Requirements](https://github.com/jfuruness/lib_bgp_data/wiki/System-Requirements)

2. You must get the following dependencies:
```bash
sudo apt-get install python-psycopg2
sudo apt-get install libpq-dev
```

3. You must [install the latest version of Postgresql](https://github.com/jfuruness/lib_bgp_data/wiki/Installing-Postgres)

4. Download and install python3.8 and up

5. If you are on a machine that has SELinux, you are going to need to run this in a [python environment](https://github.com/jfuruness/lib_bgp_data/wiki/Python-Environments). NOTE: We are currently working on fixing permissions, but until we do that we need to be a super user for everything.

6. To install

   * for development (until stable release in feb 2021, do this):
```bash
git clone https://github.com/jfuruness/lib_bgp_data.git
cd lib_bgp_data
pip3 install wheel --upgrade
python3 setup.py develop
```
   * For permanent install
```bash
pip3 install wheel --upgrade
pip3 install lib_bgp_data --upgrade
```

7. Optional [testing](https://github.com/jfuruness/lib_bgp_data/wiki/Testing) that will take a while. NOTE: until stable release in Feb 2021, this won't work.