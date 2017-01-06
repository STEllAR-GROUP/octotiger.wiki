Running the HPX examples on Cori seems to give correct results, but the examples hang on exit. Has anyone already had that problem?

E.g. output for the factorial example (shutdown triggered via CTRL-C)

```
pfandedd@nid09113:~/cori/src/hpx/build/bin> ./factorial             
INFO: Only HBW allocations will be printed. Set AUTO_HBW_LOG to disable/enable.
INFO: Using default values for array size thresholds. Set AUTO_HBW_SIZE=X:Y to change.
INFO: Allocations greater than 1024K will be allocated in HBW. Set AUTO_HBW_SIZE=X:Y to change this limit.
INFO: autohbw.so loaded!
	-HBW int call succeeded
factorial(10) == 3628800
elapsed time == 0.015831 [s]
^C{stack-trace}: 17 frames:
0x2aaaab0ac84e  : hpx::termination_handler(int) + 0x17e in /global/homes/p/pfandedd/cori/src/hpx/build/lib/libhpx.so.1
0x2aaaaff39870  : ??? + 0x2aaaaff39870 in /lib64/libpthread.so.0
0x2aaaaff3603f  : pthread_cond_wait + 0xbf in /lib64/libpthread.so.0
0x2aaaafd138ba  : boost::condition_variable::wait(boost::unique_lock<boost::mutex>&) + 0x8a in /usr/common/software/boost/1.61/hsw/intel/lib/libboost_thread.so.1.61.0
0x2aaaafd0b0bd  : boost::thread::join_noexcept() + 0x6d in /usr/common/software/boost/1.61/hsw/intel/lib/libboost_thread.so.1.61.0
0x2aaaabcb6c1d  : hpx::threads::detail::thread_pool<hpx::threads::policies::local_priority_queue_scheduler<boost::mutex, hpx::threads::policies::lockfree_fifo, hpx::threads::policies::lockfree_fifo, hpx::threads::policies::lockfree_lifo> >::stop(std::unique_lock<boost::mutex>&, bool) + 0x47d in /global/homes/p/pfandedd/cori/src/hpx/build/lib/libhpx.so.1
0x2aaaabd6fcf0  : hpx::threads::threadmanager_impl<hpx::threads::policies::local_priority_queue_scheduler<boost::mutex, hpx::threads::policies::lockfree_fifo, hpx::threads::policies::lockfree_fifo, hpx::threads::policies::lockfree_lifo> >::stop(bool) + 0x270 in /global/homes/p/pfandedd/cori/src/hpx/build/lib/libhpx.so.1
0x2aaaab167947  : hpx::runtime_impl<hpx::threads::policies::local_priority_queue_scheduler<boost::mutex, hpx::threads::policies::lockfree_fifo, hpx::threads::policies::lockfree_fifo, hpx::threads::policies::lockfree_lifo> >::stop(bool) + 0x817 in /global/homes/p/pfandedd/cori/src/hpx/build/lib/libhpx.so.1
0x2aaaab0e011a  : hpx::runtime_impl<hpx::threads::policies::local_priority_queue_scheduler<boost::mutex, hpx::threads::policies::lockfree_fifo, hpx::threads::policies::lockfree_fifo, hpx::threads::policies::lockfree_lifo> >::run(hpx::util::function<int (), false> const&) + 0x2a in /global/homes/p/pfandedd/cori/src/hpx/build/lib/libhpx.so.1
0x2aaaab03589b  : ??? + 0x2aaaab03589b in /global/homes/p/pfandedd/cori/src/hpx/build/lib/libhpx.so.1
0x2aaaab0398c7  : ??? + 0x2aaaab0398c7 in /global/homes/p/pfandedd/cori/src/hpx/build/lib/libhpx.so.1
0x2aaaab02fdf7  : ??? + 0x2aaaab02fdf7 in /global/homes/p/pfandedd/cori/src/hpx/build/lib/libhpx.so.1
0x2aaaab02c43b  : hpx::detail::run_or_start(hpx::util::function<int (boost::program_options::variables_map&), false> const&, boost::program_options::options_description const&, int, char**, std::vector<std::string, std::allocator<std::string> >&&, hpx::util::unique_function<void (), false>, hpx::util::unique_function<void (), false>, hpx::runtime_mode, bool) + 0x5db in /global/homes/p/pfandedd/cori/src/hpx/build/lib/libhpx.so.1
0x40e8b8        : ??? + 0x40e8b8 in ./factorial
0x2aaab2303b05  : __libc_start_main + 0xf5 in /lib64/libc.so.6
0x40e309        : ??? + 0x40e309 in ./factorial
{what}: Interrupt
{config}:
  HPX_HAVE_NATIVE_TLS=ON
  HPX_HAVE_STACKTRACES=ON
  HPX_HAVE_COMPRESSION_BZIP2=OFF
  HPX_HAVE_COMPRESSION_SNAPPY=OFF
  HPX_HAVE_COMPRESSION_ZLIB=OFF
  HPX_HAVE_PARCEL_COALESCING=ON
  HPX_HAVE_PARCELPORT_TCP=OFF
  HPX_HAVE_PARCELPORT_MPI=ON (MPICH V3.2rc1, MPI V3.1)
  HPX_HAVE_VERIFY_LOCKS=OFF
  HPX_HAVE_HWLOC=ON
  HPX_HAVE_ITTNOTIFY=OFF
  HPX_HAVE_RUN_MAIN_EVERYWHERE=OFF
  HPX_PARCEL_MAX_CONNECTIONS=512
  HPX_PARCEL_MAX_CONNECTIONS_PER_LOCALITY=4
  HPX_AGAS_LOCAL_CACHE_SIZE=4096
  HPX_HAVE_MALLOC=jemalloc
  HPX_PREFIX (configured)=unknown
  HPX_PREFIX=unknown
{version}: V1.0.0-trunk (AGAS: V3.0), Git: 8a2375b952
{boost}: V1.61.0
{build-type}: release
{date}: Jan  5 2017 10:08:22
{platform}: linux
{compiler}: Intel C++ C++0x mode version 1700
{stdlib}: GNU libstdc++ version 20150626
Aborted

```