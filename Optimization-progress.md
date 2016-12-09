This is document the progress made while working on the code. For now it shows results for local only operation. All results below are gathered using this command line:
```
-Disableoutput -Problem=moving_star -Max_level=6 -Stopstep=1 -Xscale=32 \
    -Odt=0.5 -Stoptime=0.1 --hpx:threads=6
```
The results are gathered on a 2 socket Nehalem system, 6 cores each socket. Note that this means all vector operations are limited to using SSE/SSE2 only.

Here is the base line data, [commit 850bf4](https://github.com/STEllAR-GROUP/octotiger/tree/850bf4ec4d5f54662bf70d97164d7233091b99b7), (click on the image to see it full sized):

[![link](data/20161116-850bf4ec4d5f54662bf70d97164d7233091b99b7.png)](https://github.com/STEllAR-GROUP/octotiger/wiki/data/20161116-850bf4ec4d5f54662bf70d97164d7233091b99b7.png)

This clearly shows that the overall runtime is determined by 5 functions:
```
Function	Module	CPU Time
taylor<5,class Vc_1::SimdArray<double,8,class Vc_1::Vector<double,struct Vc_1::VectorAbi::Sse>,2> >::set_basis
grid::compute_boundary_interactions_multipole_multipole
grid::compute_interactions
grid::compute_boundary_interactions_monopole_multipole
grid::compute_boundary_interactions_monopole_monopole
```

After applying some optimizations to the taylor loops, restructuring code by lifting index operations out of loops we get [this (commit 3c24cd)](https://github.com/STEllAR-GROUP/octotiger/tree/3c24cd6cc8cc53a0baf41314089c668e3b3aefce): 

[![link](data/20161118-3c24cd6cc8cc53a0baf41314089c668e3b3aefce.png)](https://github.com/STEllAR-GROUP/octotiger/wiki/data/20161118-3c24cd6cc8cc53a0baf41314089c668e3b3aefce.png)

which is a clear improvement.

The next step focused on reducing the impact of calling `pow` (which is now under the top 5 functions. This mainly involved converting `const` variables and functions to `constexpr` and pre-calculating certain expressions. The result can be seen [here (commit 432888)](https://github.com/STEllAR-GROUP/octotiger/tree/432888e1c5c97842b6a2e87786de877b1dff62e6): 

[![link](data/20161118-432888e1c5c97842b6a2e87786de877b1dff62e6.png)](https://github.com/STEllAR-GROUP/octotiger/wiki/data/20161118-432888e1c5c97842b6a2e87786de877b1dff62e6.png)

Now we do the same for `std::copysign`. The result can be seen [here (commit f846e7)](https://github.com/STEllAR-GROUP/octotiger/tree/f846e7497abfd560c7ed8600596ea24090aeb972): 

[![link](data/20161118-f846e7497abfd560c7ed8600596ea24090aeb972.png)](https://github.com/STEllAR-GROUP/octotiger/wiki/data/20161118-f846e7497abfd560c7ed8600596ea24090aeb972.png)

All of the above changes have improved the overall runtime by almost 30%. 

The next steps should focus on looking into further optimizing the three hotspot functions:
```
Top Hotspots
taylor<5,class Vc_1::SimdArray<double,8,class Vc_1::Vector<double,struct Vc_1::VectorAbi::Sse>,2> >::set_basis 174.351s
grid::compute_boundary_interactions_multipole_multipole 138.763s
grid::compute_interactions 105.589s
```

# APEX measurement of Octotiger on KNL node at Oregon

The following figures are a picture of Octotiger running on the KNL system (1 node) at UO.
HPX was configured with:
```
    cmake \
    -DCMAKE_CXX_COMPILER="icpc" \
    -DCMAKE_C_COMPILER="icc" \
    -DCMAKE_Fortran_COMPILER="ifort" \
    -DCMAKE_LINKER="xild" \
    -DCMAKE_CXX_FLAGS="-xMIC-AVX512 -march=native -fast" \
    -DCMAKE_C_FLAGS="-xMIC-AVX512 -march=native -fast" \
    -DCMAKE_Fortran_FLAGS="-xMIC-AVX512 -march=native -fast" \
    -DCMAKE_BUILD_TYPE=Release \
    -DHPX_WITH_MAX_CPU_COUNT=272 \
    -DBOOST_ROOT=/usr/local/packages/boost/1.61.0-knl \
    -DCMAKE_INSTALL_PREFIX=${startdir}/install-knl \
    -DHPX_WITH_APEX=TRUE \
    -DAPEX_WITH_ACTIVEHARMONY=TRUE \
    -DACTIVEHARMONY_ROOT=${HOME}/install/activeharmony/4.6.0-knl \
    -DAPEX_WITH_OTF2=TRUE \
    -DOTF2_ROOT=${HOME}/install/otf2/2.0-knl \
    -DHPX_WITH_MALLOC=jemalloc \
    -DJEMALLOC_ROOT=${HOME}/install/jemalloc-3.5.1 \
    -DHWLOC_ROOT=${HOME}/install/hwloc-1.8 \
    -DHPX_WITH_TOOLS=ON \
    ${HOME}/src/hpx-lsu
```
Octotiger was configured with:
```
    cmake -DCMAKE_PREFIX_PATH=$HOME/src/tmp/build-knl \
        -DCMAKE_CXX_COMPILER="icpc" \
        -DCMAKE_C_COMPILER="icc" \
        -DCMAKE_AR="xiar" \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_C_FLAGS="-xMIC-AVX512 -march=native -fast" \
        -DCMAKE_Fortran_FLAGS="-xMIC-AVX512 -march=native -fast" \
        -DCMAKE_CXX_FLAGS="-xMIC-AVX512 -march=native -fast" \
        -DOCTOTIGER_WITH_SILO=OFF \
        $HOME/src/octotiger
```
Octotiger was executed with:
```
-Disableoutput -Problem=moving_star -Max_level=4 -Stopstep=1 --hpx:threads=68
```
Here is a view of an OTF2 trace of Octotiger in Vampir 8.5:
[![link](data/vampir-2016-11-21.png)](https://github.com/STEllAR-GROUP/octotiger/wiki/data/vampir-2016-11-21.png)
Here is a zoomed view (~10ms) of an OTF2 trace of Octotiger in Vampir 8.5:
[![link](data/vampir-zoom-2016-11-21.png)](https://github.com/STEllAR-GROUP/octotiger/wiki/data/vampir-zoom-2016-11-21.png)
Here is a view of an APEX concurrency view of the same execution (sampled every 1 second):
[![link](data/concurrency-2016-11-21.png)](https://github.com/STEllAR-GROUP/octotiger/wiki/data/concurrency-2016-11-21.png)

Several questions/observations about this execution:
* I requested two iterations. Why does it look like four? There appears to be a period halfway through an iteration where concurrency drops to near zero.
* One worker (#27) appears to do nothing. That is actually the APEX background task, updating the APEX profile - none of that work is measured by APEX, hence the apparent "idle" thread. That's been fixed. (see below)
* The overall concurrency is poor - the hardware is less than half utilized on average.
* If Vampir zooms in on the trace, concurrency is obviously poor.

##Update Dec. 8, 2016

Here is an updated view of the same problem, with the current code on Dec. 8, 2016:
[![link](data/vampir-2016-12-08_68.png)](https://github.com/STEllAR-GROUP/octotiger/wiki/data/vampir-2016-12-08_68.png)

Here is a comparison view using different amounts of hyperthreads - performance does not improve significantly in any case:
[![link](data/vampir-2016-12-08_68-272.png)](https://github.com/STEllAR-GROUP/octotiger/wiki/data/vampir-2016-12-08_68-272.png)

Observations:
* The concurrency is better, but not good. It maxes out at 80%, and it typically 60%.
* The APEX overheads have been removed.
* System behavior seems to account for the drops in concurrency. I (Kevin) suspect that there is contention between the threads for a constrained resource.
* Next step: try running Octotiger in ThreadSpotter to determine the inefficiencies.