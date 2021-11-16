Note on this page: information on Parthenon can quickly fall out of date. For details & up-to-date info on Parthenon, always consult the Parthenon project [documentation](https://github.com/lanl/parthenon/tree/develop/docs).

## KHARMA and Parthenon

### Source code
KHARMA uses a slightly-customized fork of Parthenon, hosted [here](https://github.com/AFD-Illinois/parthenon).  This is necessary mostly because KHARMA changes the default coordinate system used in compiling Parthenon, from the smaller, Newtonian/Cartesian `UniformCartesian` object to KHARMA's general-relativistic version, called `GRCoordinates` (described later on this page).  Since the coordinate object must be included as a header in Parthenon code, there is not (or I do not know of) a good option for injecting user coordinate systems, short of patching the original code, which is most easily done by maintaining a fork.  This has the pleasant side effect of letting me control the Parthenon update cadence for different KHARMA versions.

### Support
Parthenon is an open-source code developed primarily at Los Alamos National Laboratory. It has a broad community outside of KHARMA: notably you can find help in their [matrix room](https://app.element.io/#/room/#parthenon-general:matrix.org)

# KHARMA Structure as a Parthenon Code

Parthenon is a framework, meaning that it controls the flow of the KHARMA executable program, calling into particular functions that KHARMA defines and registers with Parthenon.  Most of these user-defined functions are part of classes called Drivers and Packages.

## Drivers

A Driver represents a fundamental capability of the code.  KHARMA currently has one driver, `HARMDriver`, which implements the HARM algorithm (and all current supported variations on the scheme, e.g. electrons, magnetic field constraints, fluxes, floors, etc).  It is likely this will be the code's only driver for the foreseeable future, as straightforward physics extensions do *not* merit writing a whole new driver.  That is, algorithms incorporating e.g. M1 closure, semi-implicit time-stepping, etc. likely share too much code to warrant switching out this fundamental piece of the design.

However, one could imagine implementing an entirely separate driver to e.g. compute an average over previous snapshot files, or create a ray-traced image -- anything that represents a totally separate mode of operation, with completely different ideas of what "initialization" or "execution" means.

## Packages

Parthenon (and by extension, KHARMA) is designed to accommodate many different physical processes, while retaining the ability to disable any subset without paying a performance or complexity penalty when they are not in use.  This allows the code to retain any extra capabilities (e.g. Monte Carlo transport, implicit solvers, etc.) while paying little or no performance cost in simpler simulations without these features, and little maintenance cost when making changes to other packages.

This is an ongoing goal for KHARMA -- currently it is difficult to imagine the code functioning without the default "GRMHD" package enabled, but this is conceivable in the future.  Note that packages will be referred to here by their capitalized string names, defined at the top of each package's `Initialize` function.  Convention dictates each package's functions are defined in a namespace corresponding to this name (e.g. `Electrons` for package "Electrons"), and implementations are kept in a folder and in files with an indicative `snake_case` name (e.g. `electrons/electrons.cpp`).  Supporting files for a package are kept in the same folder.

### GRMHD
The main KHARMA package, "GRMHD", handles the density, internal energy, and velocity primitives and conserved variables as described in Gammie et al. (2003).  It currently requires, but does not itself evolve, the magnetic field.



### B Field
Currently only one working B field package is available for evolving the magnetic field in KHARMA: "B_FluxCT".  It updates a cell-centered representation of the magnetic field, handling both the conversion of primitive to conserved values (i.e. flux <-> field) and updates to the cell-centered values which preserve zero field divergence (using the Flux-CT method of Toth (2000))

A package "B_CT" is planned which will implement face-centered constrained transport with various upwinding schemes, once face-centered fields are better supported in Parthenon.  This scheme will also include prolongation and restriction operations which preserve the field divergence, making possible simulations with both magnetic fields and adaptive or static mesh refinement schemes.

The package "B_CD" implements constraint damping as in Dedner et al (2002), but is useful only in non-relativistic contexts as it does not implement a covariant version of the scheme.  Given KHARMA is a GRMHD code, that makes it fairly useless at present.

### Electrons
The `Electrons` package

### Others
Small features orthogonal to the rest of KHARMA's code have been split into a number of smaller packages.  These are largely just anything which would clutter `grmhd.{h,c}pp` and `fluxes.{h,c}pp`.
* A "wind" source term with a slew of its own parameters
* Tools to calculate the 4-current, which is computed only for output as a part of dump files
* Tools to calculate other reductions used only for output, e.g. accretion rate, horizon B field flux, etc.

## The `KHARMA` namespace
In addition to package-specific calls, Parthenon allows the user code to register some calls to happen during each step.  KHARMA generally uses these calls to loop through calls of the same name in each package, as well as to update a few global variables, available as parameters of a package called "Globals".

## Coordinates
The `coordinates` folder is *not* a package.  Instead, it implements subclass of the class representing coordinates for Parthenon MeshBlock objects.  An instance is created with each MeshBlock, and destroyed with a deleted MeshBlock (e.g. in AMR).

If fate smiles upon you, you will never really need to touch the `CoordinateEmbedding` class.

## Problems
The `prob` folder 

# Parthenon Datatypes

## MeshBlock

## MeshBlockData

## MeshBlockPack (MeshData)

## Scratchpad