There are a few conventions used throughout the KHARMA source that will make reading it much easier.

## Host and Device functions:
Host-side-only functions in KHARMA are named with `InitialCaps`.  They operate either on:
1. Full fluid states of type `std::shared_ptr<MeshBlockData<Real>>& rc`
2. Individual arrays 

The latter are designed to be portable to other Kokkos-based implementations and areas of the code -- the former are explicitly Parthenon-based and used for KHARMA exclusively.

Device-side (technically, host/device) functions are named in `snake_case`, except where doing so conflicts with Parthenon's naming scheme.  Their declarations are prefixed with `KOKKOS_INLINE_FUNCTION` (the equivalent of CUDA's `__host__ __device__ inline` and they almost exclusively in headers.  These are the building blocks used to make each kernel do as much as possible to avoid invocation overhead -- the prime example being the GetFlux "uberkernel" in `fluxes.cpp`, which makes up the bulk of KHARMA's computation time.

## Limitations to device-side functions
Mostly, due to the magic of CUDA 9+, you can write device-side functions as if they were host-side functions, though there are a couple of limitations and conventions to note.

1. You can't necessarily access host pointers.  The most obvious effect is that `cout` and `cerr` don't work, and neither does `fprintf(stderr, etc)`.  Instead, use `printf` directly, where it's absolutely necessary.  But first, consider a function to check the results afterward, as in the examples in `debug.cpp`.  That way, the debugging code can be preserved at no cost to speed (by hiding the entire check behind a runtime flag, rather than including a costly `if` statement in device code).  For an example of device-side objects see the EOS, which is created & destroyed in kernels.

2. Passing large objects to the device by value costs time. This limits access to some large Parthenon objects like parameters & containers -- instead, options are pulled out of the package/global parameters before invoking a kernel, and passed to device-side functions as arguments.

## Loops
When something needs to be done over the whole mesh, instead of directly writing `for` loops to tell the compiler *how* to iterate over each rank, KHARMA operates by telling Parthenon (really Kokkos) *what* to iterate over, and lets Kokkos place the loops in the most efficient order.  In combination with abstract memory management through Parthenon `NDArray`s, this allows writing code once for backends with arbitrary performance characteristics.  You can experiment with the loop orderings .  And speaking of performance: generally, Kokkos manages compile-time performance flags for optimal efficiency, but if you're content with the sometimes-absurd compile times, some experimentation is possible here with the CXX_FLAGs