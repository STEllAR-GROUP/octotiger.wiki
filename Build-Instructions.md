In order to use the [Vc](https://github.com/VcDevel/Vc) library with OctoTiger, HPX must be configured using it. OctoTiger will pick up the appropriate settings from the HPX build system:

* Download, build, and install the Vc library as described [here](https://github.com/VcDevel/Vc#building-and-installing-vc). 
* Download, build, and install HPX as described [here](http://stellar-group.github.io/hpx/docs/html/hpx/manual/build_system.html). Please note that you'll need to additionally enable the datapar functionality in HPX:
```
    cmake -DHPX_WITH_DATAPAR_VC=On -DVc_ROOT=<Vc_installation_dir> ...
```
* Build OctoTiger as usual, it should pick up the datapar functionality from HPX's build system

# Build instructions for HPX (with APEX) and Octotiger on Cori@NERSC for the KNLs

We are currently in the process of updating the build instructions. For now, please also have a look at instructions at the [NERSC site](http://www.nersc.gov/users/software/programming-models/hpx/stellar-hpx/).

The following instructions are also in the /project/projectdirs/xpress/hpx-lsu-cori-II directory on NERSC resources. See the README there.  If you have access to that directory, you shouldn't need to build any of the dependent libraries, just HPX and Octotiger (if those).

These instructions will build everything in one subdirectory.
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
cd ../..
```
## Build OTF2 (for APEX)
```
cd src
if [ ! -d apex-otf2 ] ; then
    git clone git@github.com:nchaimov/apex-otf2.git
fi
cd apex-otf2
git pull
git clean -f
git reset --hard
export CC=icc
export CXX=icpc
./configure CFLAGS=-fPIC CXXFLAGS=-fPIC CC=icc CXX=icpc --prefix=/project/projectdirs/xpress/hpx-lsu-cori-II/otf2 --enable-shared
make 
make install
cd ../..
```
## Build Hwloc (for HPX)
```
cd src
if [ ! -d hwloc-1.11.5 ] ; then
    if [ ! -f hwloc-1.11.5.tar.bz2 ] ; then
        wget https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-1.11.5.tar.bz2
    fi
    tar xvjf hwloc-1.11.5.tar.bz2
fi

mkdir -p hwloc-1.11.5/build
cd hwloc-1.11.5/build
../configure --prefix=/project/projectdirs/xpress/hpx-lsu-cori-II/hwloc
make -j8
make install
cd ../..
```
## Build Vc (for HPX)
```
cd src
if [ ! -d Vc ] ; then
    git clone git@github.com:VcDevel/Vc.git
fi
cd Vc
git pull
cd ..

rm -rf Vc-build
mkdir -p Vc-build
cd Vc-build
export CC=icc
export CXX=icpc
export FC=ifort
flags="-xmic-avx512 -D__CRAYXC -D__CRAY_MIC_KNL -D__CRAYXT_COMPUTE_LINUX_TARGET -fPIC -Ofast"
cmake \
-DCMAKE_CXX_COMPILER="icpc" \
-DCMAKE_C_COMPILER="icc" \
-DCMAKE_C_FLAGS="$flags" \
-DCMAKE_Fortran_FLAGS="$flags" \
-DCMAKE_CXX_FLAGS="$flags" \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=. \
-DBUILD_TESTING=OFF \
/project/projectdirs/xpress/hpx-lsu-cori-II/src/Vc

make VERBOSE=1
make install
cd ../..
```
## Build gperftools (for HPX - tcmalloc)
```
cd src
if [ ! -d gperftools-2.5 ] ; then
    if [ ! -f gperftools-2.5.tar.gz ] ; then
        wget https://github.com/gperftools/gperftools/releases/download/gperftools-2.5/gperftools-2.5.tar.gz
    fi
    tar xvzf gperftools-2.5.tar.gz
fi

cd gperftools-2.5
export CC=icc
export CXX=icpc
export CFLAGS="-axMIC-AVX512 -fPIC"
export CXXFLAGS="-axMIC-AVX512 -fPIC"
make clean
./configure --prefix=/project/projectdirs/xpress/hpx-lsu-cori-II/gperftools --enable-shared=yes --enable-static=no
make -j8
make install
cd ../..
```
## Build HPX
```
cd src
if [ ! -d hpx ] ; then
    git clone git@github.com:STEllAR-GROUP/hpx.git
fi
cd hpx
git checkout knl_build
git pull
cd ..
rm -rf hpx-build
mkdir -p hpx-build
cd hpx-build
cmake \
-DCMAKE_TOOLCHAIN_FILE=/project/projectdirs/xpress/hpx-lsu-cori-II/src/hpx/cmake/toolchains/CrayKNL.cmake \
-DCMAKE_BUILD_TYPE=Release \
-DBOOST_ROOT=$BOOST_ROOT \
-DHPX_WITH_MALLOC=tcmalloc \
-DTCMALLOC_ROOT=/project/projectdirs/xpress/hpx-lsu-cori-II/gperftools \
-DHWLOC_ROOT=/project/projectdirs/xpress/hpx-lsu-cori-II/hwloc \
-DCMAKE_INSTALL_PREFIX=. \
-DHPX_WITH_APEX=TRUE \
-DHPX_WITH_APEX_NO_UPDATE=TRUE \
-DAPEX_WITH_ACTIVEHARMONY=TRUE \
-DACTIVEHARMONY_ROOT=/project/projectdirs/xpress/hpx-lsu-cori-II/activeharmony \
-DAPEX_WITH_OTF2=TRUE \
-DOTF2_ROOT=/project/projectdirs/xpress/hpx-lsu-cori-II/otf2 \
-DHPX_WITH_DATAPAR_VC=On \
-DVc_ROOT=/project/projectdirs/xpress/hpx-lsu-cori-II/src/Vc-build \
/project/projectdirs/xpress/hpx-lsu-cori-II/src/hpx

make -j8 core components examples
cd ../..
```
## Build Octotiger!
```
cd src
if [ ! -d octotiger ] ; then
    git clone git@github.com:STEllAR-GROUP/octotiger.git
fi
cd octotiger
git pull
cd ..

rm -rf octotiger-build
mkdir -p octotiger-build
cd octotiger-build
#-DHPX_IGNORE_COMPILER_COMPATIBILITY=ON \
cmake \
-DCMAKE_TOOLCHAIN_FILE=/project/projectdirs/xpress/hpx-lsu-cori-II/src/hpx/cmake/toolchains/CrayKNL.cmake \
-DCMAKE_PREFIX_PATH=/project/projectdirs/xpress/hpx-lsu-cori-II/src/hpx-build \
-DHPX_WITH_MALLOC=tcmalloc \
-DCMAKE_BUILD_TYPE=RelWithDebInfo \
-DOCTOTIGER_WITH_SILO=OFF \
/project/projectdirs/xpress/hpx-lsu-cori-II/src/octotiger

make -j8
cd ../..
```
## Running Octotiger (one locality)
```
salloc -N 1 -p knl -C knl,quad,flat -t 30:00 -A xpress
(wait for allocation...)
rm -rf *.chk
rm -rf step.dat
rm -rf OTF2_archive
export APEX_OTF2=1  # enables OTF2 output
export APEX_PROC_STAT=0  # disables background checking of system counters (there's a bug Kevin needs to fix)
export APEX_PROCESS_ASYNC_STATE=0  # reduces overhead of APEX from ~1.5% to even less than that
./src/octotiger-build/octotiger -Disableoutput -Problem=moving_star -Max_level=4 -Stopstep=0 --hpx:threads=68
```