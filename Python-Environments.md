[lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)

[Installation](https://github.com/jfuruness/lib_bgp_data/wiki/Installation)

Python environments allow you to keep multiple environments in parallel for all your python dependencies. Note that if you are on a machine with SELinux you probably need it.

To install (after installing python version 3.8)
```bash
sudo apt-get install python3-pip
python3.8 -m pip3 install virtualenv 
```

Once you have virtualenv installed, run 
```bash
python3.8 -m venv env
source ./env/bin/activate
```

Now you have activated your environment. To deactivate it, run:
```deactivate```