## Prerequisites
First, be sure to check out all of KHARMA's dependencies by running
```bash
$ git submodule update --init --recursive
```
This will grab KHARMA's two main dependencies (as well as some incidental things):
1. The [Parthenon](https://github.com/lanl/parthenon) AMR framework from LANL (accompanying [documentation](https://github.com/lanl/parthenon/tree/develop/docs)).  Note KHARMA actually uses a [fork](https://github.com/AFD-Illinois/parthenon) of Parthenon, see [here](https://github.com/AFD-Illinois/kharma/wiki/Parthenon#source-code).

2. The [Kokkos](https://github.com/kokkos/kokkos) performance-portability library, originally from SNL.  If they are not present here, many common questions and problems can be answered by the Kokkos [wiki](https://github.com/kokkos/kokkos/wiki) and [tutorials](https://github.com/kokkos/kokkos-tutorials).  Parthenon includes a list of the Parthenon-specific wrappers for Kokkos functions in their [developer guide](https://github.com/lanl/parthenon/blob/develop/docs/development.md).

The dependencies KHARMA needs from the system are ~exactly the same as Parthenon and Kokkos:
1. A C++14 compliant compiler with OpenMP (tested on several of GCC >= 8, Intel >= 19, nvc++ (formerly PGI) >= 21.9, clang++ and derivatives >= 12)
2. MPI of some sort
3. Parallel HDF5 compiled against said MPI

And optionally

4. CUDA >= 10.2 and a CUDA-supported C++ compiler

OR

4. Intel oneAPI < 21.4 and a compatible OpenCL compiler for Intel GPUs

All of these should come either as distribution packages for local Linux systems, or as modules on HPC systems, with the exception of parallel HDF5.  Luckily it is quite easy to compile manually (a script is planned to be included with KHARMA soon). Once compiled, the installation location can be specified with the `PREFIX_PATH` variable when building KHARMA, as described below.

## Build system
KHARMA uses `cmake` for building, and has a small set of `bash` scripts to handle loading the correct modules and giving the correct arguments to `cmake` on specific systems.  Contributions with additional machine-specific code are welcome, see the examples in `machines/`.

Generally, on systems with a parallel HDF5 module, one can then run the following to compile for CPU with OpenMP:
```bash
./make.sh clean
```

You *may* be able to use the following to compile for GPU with CUDA:
```bash
./make.sh clean cuda
```

`cmake` will check default directories for each dependency, e.g. `/usr/local`, and provide detailed error messages about which libraries it is missing.  In many cases, you will only need to add the path to your parallel HDF5:
```bash
PREFIX_PATH=/absolute/path/to/phdf5 HOST_ARCH=CPUVER ./make.sh clean
```
If you need to specify multiple custom-installed dependencies (e.g. CUDA), you can set PREFIX_PATH="/path/to/one;/path/to/two".  PREFIX_PATH does not support spaces in paths, because shell escapes are hard.

Several notes:
* After compiling once successfully, you do *not* need to specify `clean` any longer, unless you change the compiler or the location of dependencies. Invocations without `clean` will recompile only the files you've changed in KHARMA.
* Since many `conda` environments include a *serial* version of HDF5, having a `conda` environment loaded can prevent `cmake` correctly finding the parallel version.  Unload your conda environments before compiling code!
* To avoid adding the prefix variables during every compile, create a file `machines/hostname.sh` in the style of other files in that directory, setting any necessary environment variables and/or loading any necessary modules.

### Options

There are two additional useful arguments to `make.sh` (in addition to `clean` and `cuda` described above).
1. `debug` will enable the `DEBUG` flag in the code, and more importantly enable bounds-checking in all Kokkos arrays.  Useful for very weird undesired behavior and segfaults.  Note, however, that most KHARMA checks, prints, and debugging output are actually enabled at *runtime*, under the `<debug>` section of the input deck.
2. `trace` will print each part of a step to `stderr` as it is being run (technically, anywhere with a `FLAG()` statement in the code).  This is useful for pinning down where segfaults are occurring, without manually bisecting the whole code with print statements.

## Optimization
The build script `make.sh` tries to guess an architecture when compiling, defaulting to code which will be reasonably fast on modern machines.  However, you can manually specify a host and/or device architecture.  For example, when compiling for CUDA:

```bash
PREFIX_PATH=/absolute/path/to/phdf5 HOST_ARCH=CPUVER DEVICE_ARCH=GPUVER ./make.sh clean cuda
```

Where `CPUVER` and `GPUVER` are the strings used by Kokkos to denote a particular architecture & set of compile flags, e.g. "SKX" for Skylake-X, "HSW" for Haswell, or "AMDAVX" for Ryzen/EPYC processors, and VOLTA70, TURING75, or AMPERE80 for Nvidia GPUs.  A list of a few common architecture strings is provided in `make.sh`, and a full (usually) up-to-date [list](https://github.com/kokkos/kokkos/wiki/Compiling) is kept in the Kokkos documentation.  (Note `make.sh` needs only the portion of the flag *after* `Kokkos_ARCH_`).

### CUDA-aware MPI
If deploying KHARMA to a machine with GPUs, be careful that the MPI stack you use is CUDA-aware -- this allows direct communication from GPUs to the network without involving CPU and RAM, which is much faster.  There are notes for particular systems on the [machines](https://github.com/AFD-Illinois/kharma/wiki/Machines) page.

## Troubleshooting
### Known Incompatibilities:

KHARMA (or, especially Kokkos and Parthenon) push C++14 to its limits, out where some compiler issues or new & untested backend incompatibilities can be exposed.  Generally, the newest versions of modules and compilers are the most likely to work.  Here's an incomplete list of known bad combinations:

* Particularly old compilers or software stacks will present a much more difficult path to compiling than newer code.  This is particularly true of CentOS 7 and derivatives due to an extremely old default `gcc` and `libstdc++` versions.  If a module or stream/package named `devtoolset` is available, this is likely to help.
* GCC version 7.3.0 exactly has a bug making it incapable of compiling a particular Parthenon function, fixed in 7.3.1 and 8+.  It is for unfathomable reasons very widely deployed as the default compiler on various machines, but if any other stack is available it should be preferred.
* NVHPC toolkit versions 21.1 through 21.7 with the nvc/nvc++ compiler do not compile Parthenon well.  nvc++ works again in v. 21.9+ or so, which are much more commonly deployed as of even 2/2022.  Generally, the newest version of NVHPC is best.
* Intel SYCL backend, any version before 2022.  SYCL is a moving target as of 2/2022, YMMV.  Versions make or break compatibility as the standard/Intel versions solidify their differences.

### Variant won't compile under IBM XLC
Error looks like
```
kharma/external/parthenon/src/../../variant/include/mpark/variant.hpp(1613): error: parameter pack "Ts" was referenced but not expanded
```

This is because of a bug detailed [here](https://github.com/mpark/variant/issues/77) but fixed only for the Intel compiler.  You can monkey-patch a similar change by making the following edit to `external/variant/include/mpark/config.hpp`:

```diff
-#if __has_builtin(__type_pack_element) && !(defined(__ICC))
+//#if __has_builtin(__type_pack_element) && !(defined(__ICC))
+#if 0
 #define MPARK_TYPE_PACK_ELEMENT
 #endif
```

### Variant won't compile under SYCL
This is due to throwing an error, which SYCL disallows in device code.  Removing the throw statement restores the compile, diff soon^TM.

### "Can't fork" errors
KHARMA uses a lot of resources per process, and by default uses a lot of processes to compile (`NPROC` in `make.sh` or machine files, which defaults to the total number of threads present on the system).  This is generally fine for workstations and single nodes, however on popular login nodes or community machines you might see the following (e.g. on Frontera):

```
icpc: error #10103: can't fork process: Resource temporarily unavailable
make[2]: *** [external/parthenon/src/CMakeFiles/parthenon.dir/driver/multistage.cpp.o] Error 1
make[2]: *** Waiting for unfinished jobs....
make[2]: *** [external/kokkos-kernels/src/CMakeFiles/kokkoskernels.dir/impl/generated_specializations_cpp/gauss_seidel_symbolic/Sparse_gauss_seidel_symbolic_eti_DOUBLE_ORDINAL_INT_OFFSET_INT_LAYOUTLEFT_EXECSPACE_OPENMP_MEMSPACE_HOSTSPACE_MEMSPACE_HOSTSPACE.cpp.o] Error 1
make[1]: *** [external/parthenon/src/CMakeFiles/parthenon.dir/all] Error 2
```

This means that `make` can't fork new compile processes, which of course ruins the compile.  You can find a less popular node (e.g. with a development job), or turn down the `NPROC` variable at the top of `make.sh`, or wait until the node is not so in-demand.