Welcome to the Instruments wiki!

Connecting to Evora from arbitrary machines:

# Python 2.7
? install libusb: sudo apt-get install libusb-dev
- Install Driver

# Python 3.10
1. Follow directions in [Common Project Development Procedures > Setting up Development Environment for Pybind11](https://github.com/UWMRO/Instruments/wiki/Common-Project-Development-Procedures#setting-up-development-environment-for-pybind11)

2. Issue the following command to install the `evora` Python package:
```
$ cd Instruments/
$ pip install -e evora
```

3. To test out the `evora` package:
```
$ python
>>> from evora.andor import andor_wrapper as aw
>>> aw.initialize('/usr/local/etc/andor')
20002
```
- `20002` translates to `DRV_SUCCESS` (good!)


```
Python 2.7
>>> from evora.evora import Evora
>>> from evora.andor import andor
>>> e = Evora()
>>> e.startup()
```
