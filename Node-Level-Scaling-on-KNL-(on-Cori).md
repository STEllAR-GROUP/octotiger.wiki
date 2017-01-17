On this page, we track the state of node-level scaling on KNL (on Cori).

## Current state
* Drop in parallel efficiency even for only 2 threads
* Runtime only decreases for ~30 threads, then it starts to increase again
* Level 5 results will be added soon which will also include idle rate measurements

The following graphs display the runtime for different numbers of hpx threads ("-hpx:threads").

For Dominic's model problems:
![total time ](https://github.com/STEllAR-GROUP/octotiger/blob/master/tools/total_time.png)

For the moving star problem:
![total time ](https://github.com/STEllAR-GROUP/octotiger/blob/master/tools/total_time_moving_star.png)

This corresponds to the parallel efficiency displayed in the next graphs.

For Dominic's problem:
![parallel efficieny](https://github.com/STEllAR-GROUP/octotiger/blob/master/tools/parallel_efficiency.png)

For the moving star problem:
![parallel efficieny](https://github.com/STEllAR-GROUP/octotiger/blob/master/tools/parallel_efficiency_moving_star.png)

* Experiment with level 6 and one thread ran out of time, messes up parallel efficiency

Console output to individual experiments can be found [here](https://github.com/STEllAR-GROUP/octotiger/blob/master/tools/node-level-scaling-2017-01-13.tar).

## Reproduce

The following command was used for the moving stars runs:
```
srun numactl -m 1 ./knl-build/octotiger-Release/octotiger \
-Disableoutput -Problem=moving_star -Max_level=${level} \
 -Stopstep=0 --hpx:threads=${threads} \
--hpx:ini=hpx.stacks.small_size=0xC00000 -Ihpx.stacks.use_guard_pages=0 \
--hpx:print-bind --hpx:print-counter /threads{locality#*/total}/idle-rate \ 
> results/${name}_N${SLURM_NNODES}_t${threads}_l${level}_m1 2>&1
```

* These parameters will result in an out-of-memory error for level 5 with MCDRAM and level 6 with DRAM

And for Dominic's problems:
```
srun numactl -m 1 ./knl-build/octotiger-Release/octotiger -Disableoutput -Problem=dwd \
-Max_level=${level} -Xscale=4.0 -Eos=wd -Angcon=1 -Stopstep=0.01 \
--hpx:threads=${threads} -Restart=restart${level}.chk \
--hpx:ini=hpx.stacks.small_size=0xC0000 -Ihpx.stacks.use_guard_pages=0 \
--hpx:print-bind --hpx:print-counter /threads{locality#*/total}/idle-rate \
  > results/${name}_N${SLURM_NNODES}_t${threads}_l${level}_m1 2>&1
```