### # Goals/Ideas for the Eurohack
- Create kernels for Reconstruct + Hydro (Kokkos?) _**(Gregor, Dominic)**_
   - Refactor reconstruct
   - Create reconstruct template kernel (to be instanced with either Vc or double for the GPU)
   - Refactor flux
   - Create flux template kernel (to be instanced with either Vc or double for the GPU)
- Port new hydro kernels to the GPU _**(Gregor, Theresa)**_
   - Create infrastructure for the data movement between CPU/GPU (integrate with the current CUDA scheduler
   - Port simple version of those kernels to the GPU
   - Take a look at possible optimizations
   - Take a look whether we should use unified memory instead of our current asynchronous data copies
- Improve and expand the tests _**(Sagiv)**_
   - Create tests that compare the results of the HPC kernels with the current kernels during the execution
       - Create dummy HPC kernels for the parts where we do not have a HPC implementation yet
       - Tests for gravity solver
       - Tests for hydro kernels
       - Tests for radiation kernels
   - Automated performance testing framework on Rostam or the Stuttgart machines?
- Checkout possibility of the integration of Kokkos kernels _**(John, Theresa, Gregor)**_
   - Discuss possibilities here
- Other, general improvements to Octo-Tiger _**(Dominic)**_
   - Improve I/O (Silo or Adios?)
   - Improve compile times (Check whether we can move stuff from the unit tiger header files to cpp files) 

### # ToDo List for the Eurohack

### # Data & Runtimes

### # Useful commands / Run parameters / Scenario files

### # Useful links
- [Repository with the build scripts](https://github.com/diehlpk/PowerTiger)

- [EuroHack Homepage](https://www.cscs.ch/events/upcoming-events/event-detail/eurohack19-gpu-programming-hackathon/)
- [EuroHack GitHub page](https://github.com/vkarak/EuroHack19/wiki)
- [EuroHack Schedule](https://github.com/vkarak/Eurohack19/wiki/Program)

