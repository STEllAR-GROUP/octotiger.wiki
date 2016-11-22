In order to use the [Vc](https://github.com/VcDevel/Vc) library with OctoTiger, HPX must be configured using it. OctoTiger will pick up the appropriate settings from the HPX build system:

* Download, build, and install the Vc library as described [here](https://github.com/VcDevel/Vc#building-and-installing-vc). 
* Download, build, and install HPX as described [here](http://stellar-group.github.io/hpx/docs/html/hpx/manual/build_system.html). Please note that you'll need to additionally enable the datapar functionality in HPX:
```
    cmake -DHPX_WITH_DATAPAR_VC=On -DVc_ROOT=<Vc_installation_dir> ...
```
* Build OctoTiger as usual, it should pick up the datapar functionality from HPX's build system

# NOTE: Vc will not build with Intel 17 compilers on KNL. - Kevin