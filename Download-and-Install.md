# Download and Install
## Score-P

First you need to download and install Score-P. On a typically debian based System you simply need to tpye the following in your shell:

```
wget http://www.vi-hps.org/upload/packages/scorep/scorep-4.0.tar.gz
tar -xf scorep-4.0.tar.gz
cd scorep-4.0/
mkdir build
cd build
../configure
make 
sudo make install
```

This will install Score-P into the typical locations on your System.

You can change the install location by specifying

```
../configure --prefix=/some/location/
```

However, please be sure to set the `$LD_LIBRARY_PATH` and `$PATH` adequately.

## Cube

To visualise the profile you might need CUBE. To install please do:

```
wget http://apps.fz-juelich.de/scalasca/releases/cube/4.4/dist/cubegui-4.4.tar.gz
tar -xf cubegui-4.4.tar.gz
cd cubegui-4.4
mkdir build
cd build
../configure
make 
sudo make install
```

This will install Cube into the typical locations on your System.

You can change the install location by specifying

```
../configure --prefix=/some/location/
```

However, please be sure to set the `$LD_LIBRARY_PATH` and `$PATH` adequately.


## Installing the Score-P Python bindings

To install the python bindings you simply need to clone the repository, and install it using pip:

```
git clone https://github.com/score-p/scorep_binding_python
cd scorep_python_bindings/
pip3 install .
```

The bindings are supposed to be python 2.7 compatible. However, I really recommend to use python 3.5 upwards.