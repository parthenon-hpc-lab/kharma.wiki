This wiki provides instructions for building and running KHARMA, and documentation of the format of results.  It also provides an overview of KHARMA implementation, and documents some common gotchas when developing with Kokkos and Parthenon.

### Usage

"The world moves on, another day, another drama, drama/But not for me, not for me, all I think about is KHARMA" -- Taylor Swift

[Building KHARMA](https://github.com/AFD-Illinois/kharma/wiki/Building-KHARMA)

[Running KHARMA](https://github.com/AFD-Illinois/kharma/wiki/Running-KHARMA)

When it inevitably crashes somehow: [Troubleshooting KHARMA](https://github.com/AFD-Illinois/kharma/wiki/Troubleshooting-KHARMA)

Full listing of the [Input Parameters](https://github.com/AFD-Illinois/kharma/wiki/Parameters)

[Handling Output](https://github.com/AFD-Illinois/kharma/wiki/Running-KHARMA#outputs)

### Development

"tanquam ex ungue leonHARM" -- Johann Bernoulli, probably

The development documentation assumes some familiarity with GRMHD, for example from reading or running another HARM-based code.  If you need an overview of GRMHD and the HARM algorithm, an excellent example is provided [here](https://github.com/vedantdhruv96/iharm2d_v4/wiki).  That wiki covers the equations being solved, and the general methods used to solve them, with references to the original papers where elements of the scheme are described.  When describing KHARMA's approach, I will often compare and contrast with [`iharm3D`](https://github.com/AFD-Illinois/iharm3d/), or interchangeably [`iharm2d_v4`](https://github.com/vedantdhruv96/iharm2d_v4/) -- two extremely similar C-based implementations of HARM from this group, the latter with good introductory documentation.

There are three key elements specific to KHARMA, which new developers should be aware of so that they can read the code:

1. Use of [Kokkos](https://github.com/AFD-Illinois/kharma/wiki/Kokkos)
2. Use of [Parthenon](https://github.com/AFD-Illinois/kharma/wiki/Parthenon)
3. [Packages](https://github.com/AFD-Illinois/kharma/wiki/Packages) and overall code structure
4. [Conventions](https://github.com/AFD-Illinois/kharma/wiki/KHARMA-Specific-Conventions) and approach

Reading these pages in order should be enough to get you started.  Anyone who has developed Parthenon-based codes before can likely read just the page (3) and (4) and get a fair idea of where to start with KHARMA, though I might also recommend reading (2) as it has brief descriptions of some of KHARMA's wrappers for Parthenon functions and idiosyncratic usage of the framework.

### Lore
Finally, this wiki will grow pages covering specific background information and troubleshooting tips as necessary.  Currently:
1. C++ background [info](https://github.com/AFD-Illinois/kharma/wiki/Fun-with-Cpp-Syntax)
2. Common problems with [Kokkos](https://github.com/AFD-Illinois/kharma/wiki/Kokkos-Caveats) when writing KHARMA-style code