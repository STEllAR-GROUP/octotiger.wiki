### Part 1 Prepare Octo-Tiger for Kokkos:
  - [x] Adapt toolchain (use spack)
  - [x] Adapt Octotiger to compile with Kokkos (split main file, host-only blacklist, patch nvcc_wrapper, ...)
  - [x] Remodel GPU kernel buffer management (create memory pools for arbitrary host/gpu/kokkos data - avoid device malloc)
  - [x] Remodel GPU execution management (go from thread_local cuda_streams to executor pools - avoid stream creations)
  - [x] Adapt CPU/GPU launch inteface for the pools
  - [x] Remove Vc from headers
  - [ ] Make Kokkos work with HPX ACTIONS?
### Part 2 Port Gravity Module to Kokkos
  - [x] Remove old CUDA management
  - [x] Remove all thread_local workarounds in the gravity module
  - [x] Adapt current CUDA implementation to work with the memory and executor pools (keeps those working with the rest)
  - [x] Create Kokkos Kernel for the Monopole Interactions
  - [ ] Adapt Mikaels Kokkos executors and create unified interface for launching Kokkos Kernels on the CPU and GPU (~ 1 week including 
cleanup)
  - [ ] Create Kokkos Kernel for the Multipole Interactions (~ 1-2 weeks)
  - [ ] Evaluate Kokkos vs Cuda performance (Concern: Needless fencing in Kokkos) (~1 day)
  - [ ] Bonus: Test on AMD
  - [ ] Merge back into master (note: Pool dependency needs cleaning up first, provide fallback in case it should work without the Pools) (~1-2 days)
### Part 3 Port Reconstruct method ( ~ 1 month?)
  - [ ] Refactor reconstruct to more easily use the available parallelism (at least 2 weeks given my experience trying to port the last reconstruct, better to plan for extra time)
  - [ ] Create Basic reconstruct Kokkos kernel
  - [ ] Interface reconstruct kernel with the existing Kokkos Infracstructure (see part 2)
  - [ ] Evaluate need for optimizations (too little work for device? -> add explicit work aggregation)
### Part 4 Port flux method ( ~ 2-4 weeks? Less if the reconstruct went well and I can rely on the same patterns!)