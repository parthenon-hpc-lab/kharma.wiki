One of the very common but hard to debug errors possible with Kokkos is the inadequate capture of pointers in C++ Lambda functions.

The issue is documented well here: [Lambda Dispatch](https://github.com/kokkos/kokkos/wiki/Lambda-Dispatch)

Basically, the C++14 Lambda captures pointers by their value, but *not* the things they point to.  For Kokkos, this means that any pointers used in a KOKKOS_LAMBDA function will still point to the *host* memory address, which at best crashes the code in place, and at worst corrupts device memory so that it crashes *later*, in a perfectly benign kernel.

This issue is most pernicious with the this-> pointer, which is added implicitly to member functions & member variables of objects.  Be *very careful* writing or modifying object-oriented code which calls device-side code, or is intended to run device-side itself.  A decent (or at least working) example of a host-side object with device-side functions and calls is the Grid object.  When it is captured by value, ideally all of its members should be accessible device-side and host-side equivalently.

Note that if you do want to write new objects, you cannot use virtual functions/inheritance. See the relevant [Kokkos page](https://github.com/kokkos/kokkos/wiki/Kokkos-and-Virtual-Functions)