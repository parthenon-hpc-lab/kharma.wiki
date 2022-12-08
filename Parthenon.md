Note on this page: information on Parthenon can quickly fall out of date. For details & up-to-date info on Parthenon, always consult the Parthenon project [documentation](https://github.com/lanl/parthenon/tree/develop/docs).

## KHARMA and Parthenon

### Source code
KHARMA uses a slightly-customized fork of Parthenon, hosted [here](https://github.com/AFD-Illinois/parthenon).  This is necessary mostly because KHARMA changes the default coordinate system used in compiling Parthenon, from the smaller, Newtonian/Cartesian `UniformCartesian` object to KHARMA's general-relativistic version, called `GRCoordinates` (described later on this page).  Since the coordinate object must be included in a header imported by almost all Parthenon code, there is not (or I do not know of) a good option for injecting user coordinate systems short of just patching the code and maintaining a fork.

### Support
Parthenon is an open-source code developed primarily at Los Alamos National Laboratory. It has a broad community outside of KHARMA: for example, you may want to join the development [matrix room](https://app.element.io/#/room/#parthenon-general:matrix.org), and check the open pull requests and issues for a view of ongoing development.

# KHARMA Structure as a Parthenon Code

Parthenon is a framework, meaning that it controls the flow of the KHARMA executable program, calling into particular functions that KHARMA defines and registers with Parthenon.  Most of these user-defined functions are part of classes called Drivers and Packages.

## Drivers

A Driver represents a fundamental capability of the code.  KHARMA currently has two drivers, `HARMDriver`, which implements the HARM algorithm (and all current supported variations on the scheme, e.g. electrons, magnetic field constraints, fluxes, floors, etc),  and `ImexDriver`, which allows one to pick and choose variables that need to be evolved explicitly or implicitly. Straightforward physics extensions do *not* merit writing a whole new driver as it is quite likely they share too much code to warrant switching out this fundamental piece of the design. If one wishes to add new physics, it is quite likely an existing driver has a `TaskCollection` that handles tasks in the way they'd like it to. Instead, one should try and define a new package that incorporates the new physics and include calls to the tasks in that package in an existing driver at the appropriate place.

However, one could imagine implementing an entirely separate driver to e.g. compute an average over previous snapshot files, or create a ray-traced image -- anything that represents a totally separate mode of operation, with completely different ideas of what "initialization" or "execution" means.

Drivers in KHARMA are discussed in detail [here](https://github.com/AFD-Illinois/kharma/wiki/Drivers).

## Packages

Parthenon (and by extension, KHARMA) is designed to accommodate many different physical processes, while retaining the ability to disable any subset without paying a performance or complexity penalty when they are not in use.  This allows the code to retain any extra capabilities (e.g. Monte Carlo transport, implicit solvers, etc.) while paying little or no performance cost in simpler simulations without these features, and little maintenance cost when making changes to other packages.

This is an ongoing goal for KHARMA -- currently it is difficult to imagine the code functioning without the default "GRMHD" package enabled, but this could be enabled if warranted.  Note that packages will be referred to here by their capitalized string names, defined at the top of each package's `Initialize` function.  Convention is to define each package's functions in a namespace corresponding to this name (e.g. `Electrons` for package "Electrons"), and to keep implementations in a folder with an indicative `snake_case` name, with a main file of the same name (e.g. `electrons/electrons.cpp`).  Supporting files for a package are kept in the same folder.

### GRMHD
The main KHARMA package, "GRMHD", handles the density, internal energy, and velocity primitives and conserved variables as described in Gammie et al. (2003).  It currently requires, but does not itself evolve, the magnetic field.



### B Field
Currently only one working B field package is available for evolving the magnetic field in KHARMA: "B_FluxCT".  It updates a cell-centered representation of the magnetic field, handling both the conversion of primitive to conserved values (i.e. flux <-> field) and updates to the cell-centered values in a way that preserves zero field divergence, using the Flux-CT method of Toth (2000).

A package "B_CT" is planned which will implement face-centered constrained transport with various upwinding schemes, once face-centered fields are better supported in Parthenon.  This scheme will also include prolongation and restriction operations which preserve the field divergence, making possible simulations with both magnetic fields and adaptive or static mesh refinement schemes.

The package "B_CD" implements constraint damping as in Dedner et al (2002), but is useful only in non-relativistic contexts as it does not implement a covariant version of the scheme.  Given KHARMA is a GRMHD code, that makes it fairly useless at present.

### Electrons
The `Electrons` package evolves a set of one or more entropy values corresponding to specifically the electrons in a fluid.  This is fed by a source term which calculates total dissipation and assigns some portion of the value to electron heating.  This is useful because accretion plasmas are likely strongly two-temperature, necessitating some way of determining the electron temperature or likely energy distribution.

The package uses the scheme of Ressler et al. (2015), tracking electrons heated according to any or all of the models from Kawazura (2019) and (2021), Werner (2016), Rowan (2017) and Sharma (2007).

### Others
Small features orthogonal to the rest of KHARMA's code have been split into a number of smaller packages.  These are largely just anything which would clutter `grmhd.{h,c}pp` and `fluxes.{h,c}pp`.
* A "wind" source term with a slew of its own parameters
* Tools to calculate the 4-current, which is computed only for output as a part of dump files
* Tools to calculate other reductions used only for output, e.g. accretion rate, horizon B field flux, etc.

## The `KHARMA` namespace
In addition to package-specific calls, Parthenon allows the user code to register some calls to happen during each step.  KHARMA generally uses these calls to loop through calls of the same name in each package, as well as to update a few global variables, available as parameters of a package called "Globals".

## Coordinates
The `coordinates` folder is *not* a package.  Instead, it implements subclass of the class representing coordinates for Parthenon MeshBlock objects.  An instance is created with each MeshBlock, and destroyed with a deleted MeshBlock (e.g. in AMR).

The more important and more accessible piece of this folder is the GRCoordinate class in `gr_coordinates.{h,c}pp`.  This class more or less takes the role of the `Grid` class in `iharm3D` and similar, with the member arrays of that class replaced by function calls in `GRCoordinates`.

The class includes a member called `coords` which is an instance of a `CoordinateEmbedding`.  An embedding consists of a "base" coordinate system (e.g. Cartesian Minkowski, or Spherical Kerr-Schild coordinates) and a "transformation" to "native" coordinates (potentially nothing, but commonly exponentiating the radial coordinate or otherwise concentrating coordinates around areas of interest).  Note that zones are equally spaced in a logically Cartesian grid in "native" coordinates.

The `CoordinateEmbedding` object handles metric calculations and transformations, and the `GRCoordinates` object caches useful values (metric, connection coefficients) in "native" coordinates, to be used throughout the code.  Perhaps the most intense use of these functions is in the file `prob/bondi.cpp`, which also demonstrates that in the pursuit of generality they are somewhat unwieldy.  More intense use cases might require amendments to particular coordinate systems, or writing syntactic sugar functions in `GRcoordinates` and `CoordinateEmbedding`.

If fate smiles upon you, you will never need to touch the `CoordinateEmbedding` class except:
1. to add new `BaseCoords` and `Transform` options, which can be added just like the existing alternatives to the function `EmplaceSystems`
2. to add syntactic sugar functions described above and implemented in terms of existing functions
The comments document how to make these sorts of additions in good detail, and writing the particular classes for new coordinate systems should be as trivial as transliterating the metric to C.

However, if for some reason you want to redesign the way that KHARMA allows coordinate system selection at runtime... don't.  We use a system based on `std::variant` to fake virtual functions on the device side, and it's quite delicate: it can produce some awful template errors at compile time, and baffling segfaults *after access* at runtime.  If the class needs to be substantially modified for some reason, the most compelling option may be to eliminate it entirely, and make the coordinate system a compile-time option.

## Problems
The `prob` folder is also not a package.  It holds a main C++ file `problem.cpp` and a slew of particular initialization functions, defined in headers or source files as complexity warrants.  Note that initialization is generally done with Kokkos loops, even though it is run only once.  This is just what's proven convenient, frankly, as the bounds checking and flat loop structure make for readable code without manually shuffling data from CPU->GPU memory.  If you would prefer more traditional initialization in designing your problem, consult `iharm_restart.cpp`, which demonstrates correct use of the functions `GetHostMirrorAndCopy()` and `DeepCopy()` in declaring host-accessible versions of Kokkos Views, and transferring the resulting data to the device correctly.

The `prob` folder also contains a file `post_initialize.cpp` with code run after the whole mesh has been filled (it's run directly from `main.cpp`).  This is used mostly to apply and normalize the magnetic field.

# Parthenon Datatypes

Mostly, when writing new code for KHARMA, you won't be dealing with the overall structure above.  Once you have stubs in place and compiling for some new feature, you likely won't need to consult the above again.  Instead, you'll be dealing with Parthenon's utility functions and datatype classes.

## Example function

Remember I said we'd return to our example eventually?  Here we are.  Let's look at `GRMHD::AddSource` again.

```cpp
TaskStatus GRMHD::AddSource(MeshData<Real> *md, MeshData<Real> *mdudt)
{
    FLAG("Adding GRMHD source");
    // Pointers
    auto pmesh = md->GetMeshPointer();
    auto pmb0 = md->GetBlockData(0)->GetBlockPointer();
    // Options
    const Real gam = pmb0->packages.Get("GRMHD")->Param<Real>("gamma");

    // Pack variables
    PackIndexMap prims_map, cons_map;
    auto P = GRMHD::PackMHDPrims(md, prims_map);
    auto dUdt = GRMHD::PackMHDCons(mdudt, cons_map);
    const VarMap m_u(cons_map, true), m_p(prims_map, false);
    // Get sizes
    IndexDomain domain = IndexDomain::interior;
    auto ib = md->GetBoundsI(domain);
    auto jb = md->GetBoundsJ(domain);
    auto kb = md->GetBoundsK(domain);
    auto block = IndexRange{0, P.GetDim(5)-1};

    const auto& G = dUdt.coords;

    pmb0->par_for("grmhd_source", block.s, block.e, kb.s, kb.e, jb.s, jb.e, ib.s, ib.e,
        KOKKOS_LAMBDA_MESH_3D {
            // Then calculate and add the GRMHD source term
            FourVectors Dtmp;
            GRMHD::calc_4vecs(G(b), P(b), m_p, k, j, i, Loci::center, Dtmp);
            GRMHD::add_source(G(b), P(b), m_p, Dtmp, gam, k, j, i, dUdt(b), m_u);
        }
    );

    FLAG("Added");
    return TaskStatus::complete;
}
```
There are many elements of this function you'll see only in Parthenon-based codes.  Let's run through them in order.

### Declaration
* The function returns a `TaskStatus` object.  This is a Parthenon enumerated value with possible values `fail`, `complete`, `incomplete`, `iterate`, `skip`.  You will only commonly need `complete` and `fail`; the others are for running tasks concurrently, or repetition of function calls within a task list.
* It is a member of the namespace `GRMHD`, used to indicate it is part of the "GRMHD" package.
* It takes two MeshData<Real> arguments, representing the fluid state (U) and the calculated full derivative dU/dt (that is, what you would multiply by dt and add to dU in a first-order scheme).  I'll get more into what MeshData means below, but I will mention that "Real" is Parthenon's name for "double."  It is designed to allow for calculations in single precision, but as there is no facility for mixed-precision calculations with e.g. fluid variables as single-precision and magnetic fields as doubles, it is useless to an MHD code.

### Pointers & Options
* The `Mesh` and `MeshBlock` objects hold most important information about the block size, boundaries, coordinates & locations.  Anything you would make global in a single-mesh code is in these objects.  The `MeshBlock` object is also the host of the `par_for` call, so one `MeshBlock` or another is pulled out in some form in nearly every host function.  In this case, we just take the first block in the blocklist kept by `Mesh`, since we'll be launching a kernel over the whole mesh.
* Options in KHARMA are first parsed by Parthenon into a `ParameterInput` object, then selectively copied by packages into their own `StateDescriptor` objects during their `Initialize` functions.  The specific heat ratio, for example, is stored as a part of the "GRMHD" package, and this line demonstrates accessing and assigning it.

### `VariablePack`s
* Generally, variables in KHARMA are added one by one, with separate names ("rho", "B") for flexibility. However, it's clearly more efficient to be able to iterate over a bunch of variables at once, for example when computing fluxes, exchanging boundaries, or in this case just adding a source term to a particular set of variables.  Thus Parthenon allows packing variables `rho(k, j, i)` of zones into a single array `P(p, k, j, i)` indexed by *variable* `p`, followed by zones.  In fact, Parthenon has taken this one step further, allowing packs containing multiple blocks of data, indexed `P(b, p, k, j, i)` by *block*, then variable, then zones[^1].
* Each `VariablePack` generates a `VarMap` indicating which integer index corresponds to which actual variable.  In cases like this source term, when we need to add different terms to different variables, this map is important and must be accessible inside our device function later on.  Parthenon's type for representing this (`PackIndexMap`) is very heavy, so we generate a KHARMA type called a `VarMap` -- a struct with this information, described later in the documentation.
* The Parthenon IndexRange object is just a struct of two integers, beginning and end.  Note *again* that the end is *inclusive*, as [described](https://github.com/AFD-Illinois/kharma/wiki/Kokkos#bounds).  The `MeshData` and `MeshBlockData` objects both carry boundary information. This info is consistent across all `MeshData` because regardless of refinement level, each block is required to be the same shape.
* A GRCoordinates object describing the location of its cells is carried with each MeshBlock.  When packing blocks into a `MeshData` object, coordinates are also packed into a list, available as shown.


***
[^1]: You may also see a block indexed separately, `q = P(b); q(p, k, j, i)`, as in this example where `P(b)` is passed as an argument to a function expecting to index into a single `MeshBlock` of data.

## Further info on Datatypes

For more complete and guaranteed up-to-date info on all of these datatypes, see Parthenon's documentation, notably the pages on the [mesh types](https://github.com/lanl/parthenon/tree/develop/docs/mesh) and [ParArray](https://github.com/lanl/parthenon/blob/develop/docs/parthenon_arrays.md).

For more info on Scratchpads (and the nested loop constructions generally), see the Kokkos documentation on [hierarchical parallelism](https://github.com/kokkos/kokkos/wiki/HierarchicalParallelism).