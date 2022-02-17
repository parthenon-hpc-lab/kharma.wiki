## Summit

The KHARMA scripts on Summit do not load or unload modules, because issues with version numbers etc are very hard to debug when `make.sh` is trying to be "automagic" and failing.  I (Ben) compile KHARMA with the following modules loaded on Summit:

```
Currently Loaded Modules:
  1) lsf-tools/2.0   3) darshan-runtime/3.3.0-lite   5) DefApps        7) cuda/nvhpc    9) hdf5/1.10.7
  2) hsi/5.0.2.p5    4) xalt/1.2.1                   6) cmake/3.21.3   8) nvhpc/21.11  10) spectrum-mpi/10.4.0.3-20210112
```

This will load the `nvcc` and `nvc++` compilers from Nvidia, which are what KHARMA uses by default for compiles on Summit.  Other compilers can be enabled by passing `gcc` or `xl` to `make.sh`, if of course they are loaded first.  YMMV.

One important [incompatibility](https://github.com/AFD-Illinois/kharma/wiki/Building-KHARMA#known-incompatibilities) to note: `nvhpc` versions on Summit before 21.11 will not be able to compile Parthenon.  As a general rule when choosing modules for other compilers/stacks, the newest version is probably the best for KHARMA, even if it is not default.