In order to use the [Vc](https://github.com/VcDevel/Vc) library with OctoTiger, HPX must be configured using it. OctoTiger will pick up the appropriate settings from the HPX build system:

* Download, build, and install the Vc library as described [here](https://github.com/VcDevel/Vc#building-and-installing-vc). 
* Download, build, and install HPX as described [here](http://stellar-group.github.io/hpx/docs/html/hpx/manual/build_system.html). Please note that you'll need to additionally enable the datapar functionality in HPX:
```
    cmake -DHPX_WITH_DATAPAR_VC=On -DVc_ROOT=<Vc_installation_dir> ...
```
* Build OctoTiger as usual, it should pick up the datapar functionality from HPX's build system

# Build instructions for Cori@NERSC with APEX
## Set the environment
```
module swap craype-haswell craype-mic-knl
module swap intel/16.0.3.210 intel/17.0.1.132
module load gcc/4.9.3 
module load boost/1.61
module load cmake/3.3.2
```
## Build Active Harmony (for APEX)
```
cd src
if [ ! -d activeharmony-4.6.0 ] ; then
    if [ ! -f ah-4.6.0.tar.gz ] ; then
        wget http://www.dyninst.org/sites/default/files/downloads/harmony/ah-4.6.0.tar.gz
    fi
    tar -xvzf ah-4.6.0.tar.gz
fi
cd activeharmony-4.6.0

export CC=icc
export CXX=icpc
export CFLAGS=-fPIC
export CXXFLAGS=-fPIC

make clean
make MPICC=mpicc_disabled CC=icc CXX=icpc CFLAGS=-fPIC CXXFLAGS=-fPIC LDFLAGS=-fPIC -j
make MPICC=mpicc_disabled CC=icc CXX=icpc CFLAGS=-fPIC CXXFLAGS=-fPIC LDFLAGS=-fPIC install prefix=/project/projectdirs/xpress/hpx-lsu-cori-II/activeharmony
cd ..
```