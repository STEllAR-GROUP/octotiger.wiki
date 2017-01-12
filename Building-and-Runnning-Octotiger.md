# Building HPX on a Desktop/Notebook Machine

In order to use the [Vc](https://github.com/VcDevel/Vc) library with OctoTiger, HPX must be configured using it. OctoTiger will pick up the appropriate settings from the HPX build system:

* Download, build, and install the Vc library as described [here](https://github.com/VcDevel/Vc#building-and-installing-vc). 
* Download, build, and install HPX as described [here](http://stellar-group.github.io/hpx/docs/html/hpx/manual/build_system.html). Please note that you'll need to additionally enable the datapar functionality in HPX:
```
    cmake -DHPX_WITH_DATAPAR_VC=On -DVc_ROOT=<Vc_installation_dir> ...
```
* Build OctoTiger as usual, it should pick up the datapar functionality from HPX's build system

# Build Instructions for HPX (with APEX) and Octotiger on Cori@NERSC for the KNLs

HPX, Vc and octotiger should be built with the script provided by @khuck that can be found in the 
```
/project/projectdirs/xpress/hpx-lsu-cori-II
```
 directory on NERSC resources. See the README there. 

**Warning**: Due to a cori bug, you have to manually `module unload darshan` in every new shell, putting the command in your .bashrc.ext doesn't resolve this issue. If you forget to do this, your applications will link against darshan, which is not available on Cori Phase 2.

Instead of building octotiger with all dependencies, you can also use the built libraries that can be found in the `knl-build` subfolder. However, using them might require some minor changes to the build scripts.

## Running Octotiger (one locality)

Important: If octotiger crashes unexpectedly, it is possible that the thread stack size has to be increased. For that, add the parameter 
```
--hpx:ini=hpx.stacks.small_size=0xC0000
```
to the octotiger command.
The current default stack size is `0xC000` bytes.

To run octotiger with APEX:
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

If APEX insn't enabled:
```
salloc -N 1 -p knl -C knl,quad,flat -t 30:00 -A xpress
(wait for allocation...)
./src/octotiger-build/octotiger -Disableoutput -Problem=moving_star -Max_level=4 -Stopstep=0 --hpx:threads=68
```

Notice that to control the MCDRAM/DRAM of the KNLs, you have to use `numactl`:
```
salloc -N 1 -p knl -C knl,quad,flat -t 30:00 -A xpress
(wait for allocation...)
numactl -m 1 ./src/octotiger-build/octotiger -Disableoutput -Problem=moving_star -Max_level=4 -Stopstep=0 --hpx:threads=68
```
`-m 1` indicates that the MCDRAM should be used. For more, see [the NERSC website](http://www.nersc.gov/users/computational-systems/cori/application-porting-and-performance/example-application-for-emgeo-code/).

## If Octotiger Crashes

If the error message says something with insufficient resources, similar to this:
```
  what():  mmap() failed to allocate thread stack due to insufficient resources, increase /proc/sys/vm/max_map_count or add -Ihpx.stacks.use_guard_pages=0 to the command line: HPX(unhandled_exception)
```
Then add the flag `-Ihpx.stacks.use_guard_pages=0`.

If octotiger crashes with a segfault, it is possible that the stack space is too small. Increase the stack size by adding the parameter `--hpx:ini=hpx.stacks.small_size=0xC0000` (from C000 bytes).
