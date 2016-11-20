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


