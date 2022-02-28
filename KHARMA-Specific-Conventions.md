There are a few conventions used throughout the KHARMA source.  Knowing them will make reading the code much easier.  If you know how to edit other Parthenon-based codes, this is the quick summary to get you started on KHARMA.

As with most Parthenon-based codes, an overview of the algorithm can be gleaned from the Driver class, in this case HARMDriver.  The primary package is "GRMHD", in namespace and folder of the same name, and the reconstruction and Riemann solver are in `fluxes.hpp` (see `GetFlux` section).

## Host and Device functions:
Device-side (technically, host/device) functions are named in `snake_case`, except where doing so conflicts with Parthenon's naming scheme (so far, only in reconstruction implementations).  They are defined almost exclusively in headers, except when they are particular to a single file, and are rarely if ever used host-side.  However, they are still generally namespaced, under the package most relevant to their functionality.

Host-side-only functions in KHARMA are named with `InitialCaps`.  They generally operate on:
1. Block-wise fluid states of type `MeshBlockData<Real> *rc`
or
2. Mesh-wide packed states of type `MeshData<Real> *rc`

These are separated by the boundary exchange: operations before the exchange are defined over MeshData, and after the exchange are defined over MeshBlockData.  This is a consequence of minimizing packing operations while ensuring GetFlux is as fast as possible, and that the less intensive but more complicated operations are still readable.

## Macros and Types
KHARMA has several macros and universal types used throughout the code.  These are defined in `decs.hpp` and `types.hpp`, and largely reflect conventions used in `iharm3D`, some of which were themselves inherited from previous implementations.  Both are short and worth reading in entirety.

### `VarMap`
One struct in particular deserves attention here. To avoid the overhead of dealing with strings on the device side, KHARMA defines a struct with all possible variables as int8 members.  It then defines a constructor which takes the Parthenon PackIndexMap, finding each variable by name and assigning it to its struct member.

Using the VarMap struct allows for code that looks almost readable to `iharm3D` veterans, with the macros e.g. `RHO`, `UU` replaced by map members `m_p.RHO`, `m_p.UU`.  It carries the obvious downside that every possible new variable which needs to be accessible by name from a pack must be included in the `VarMap` struct -- however, truly on-the-fly variables like passives will not need this, and so far plans for KHARMA can balloon the variable count only into the low tens, which is fine for a device transfer per-kernel (at least in KHARMA, where kernel calls can be treated as relatively rare).  I'm sure an option exists to keep a single static global look-up table on the device side, should this really prove necessary.

### `Flag()`
KHARMA also defines a function representing every time the code enters or exits a major operation (most host-side functions).  When the compile-time option `TRACE` is specified (usually by running `./make.sh etc etc trace`), This function prints every operation name as it is reached, useful for chasing down where segfaults or odd behavior originate.

`Flag` can also print a variable over some region on every invocation, to see when a value is first perturbed -- see `types.hpp` for examples.  It could also potentially be used for defining profiling regions or similar "every-function" operations.

### `Real` vs `GReal` vs `double`
Currently, there is very little distinction between `Real`, `GReal` and straight `double` variables in KHARMA -- all map to `double` type when it is compiled. However, in the future, when running on consumer GPUs for example, it may become advantageous to define `Real` as `float` instead, to perform most fluid operations in single-precision.  This would almost certainly be with the exception of the magnetic field, and certainly with the exception of the geometry variables and timestep -- hence using separate `GReal` and `double` declarations for these latter.  The distinction is not tested now, and needn't be kept perfectly yet, but I do code with some eye toward enabling Real == float at some point in the future.

## Variables
KHARMA splits the usual set of 8 primitive variables for GRMHD into four Parthenon fields: scalars "rho" and "u", and 3-vectors "uvec" and "B".  Primitive versions are prefixed with "prims.", and conserved with "cons.".  Choosing fields with the flag "HD" will select the first three, and "MHD" will select all four.  All flag values can be found under "NameFlag" in the "GRMHD" package, and wrappers for packing HD and MHD variables are available as `GRMHD::PackHDPrims`, `GRMHD::PackHDCons`, etc, overloaded between MeshBlockData and MeshData objects. 

Currently the only other user tag is for the entropies used in electron heating, marked with the "Electrons" flag stored as "ElectronsFlag"; new packages should follow similar conventions.

## "Primitive" flag and Metadata::Conserved
New variables which should be advected by KHARMA's `GetFlux` function in `fluxes.hpp` should be marked with the Metadata::Conserved flag (conveniently also the flag used by Parthenon in FluxDivergence, etc).  Primitive versions should be marked with the "Primitive" flag (value stored in the GRMHD package as "PrimitiveFlag") to be available inside that function, and a device-side function `prim_to_flux()` must be defined similarly to the others called in that file.  Provided these conditions are met (along with a suitable primitive recovery function UtoP as a part of the package), new variables can be advected along with existing variables without further changes.

Note that KHARMA treats the conserved variables as fundamental (i.e. `Independent`), but must read both primitive and conserved variables on restarts, since the primitive values from the last step are used to seed the iterative solver which finds primitive values for the current step, and without these values the solver fails to converge.  AFter the boundary exchange, which applies to only the conserved variables, it applies all operations to bulk and ghost zones, relying extensively on parallel evolution of the same zone by multiple nodes.

## `GetFlux`
`GetFlux`, in the file `fluxes.hpp`, performs reconstruction on the primitive variables, converts the values at faces to conserved variables, and applies the LLF or HLLE Riemann solver to calculate the fluxes through faces of all conserved variables.  It does all this in one kernel, which accounts for about 60% of all of KHARMA's runtime.  This is clearly the first kernel to look at for optimization, and the only one for which readability is treated as secondary.

It is in `fluxes.hpp`, despite being a host function, because it is technically a template.  The direction to reconstruct (1,2,3) and reconstruction scheme (e.g. WENO5, linear) are templated parameters and therefore `constexpr` within the function, avoiding some unsightly dispatch overhead and boilerplate when performing reconstruction.  Different reconstruction schemes are simply templated on the same values, and the correct one is compiled in automatically.

Unless you want to go spelunking for cycles (please!) the only interaction most people will have with this file is adding `prim_to_flux` implementation in `flux_functions.hpp`, which should mirror existing statements for magnetic field variables, electrons, etc.

## Coordinates
KHARMA replaces Parthenon's `UniformCoordinates` object with its own subclass, `GRCoordinates`.  `GRCoordinates` objects define several extra functions, in addition to those present in `UniformCartesian`: a translator from zone number `k`, `j`, `i` and Location -> coordinates `x1`, `x2`, `x3` in the native (regular) coordinate system.  It also defines the local metric at several locations in each zone, and connection coefficients at zone centers.  These cached values are carried around as ParArray2D objects (2D since all supported metrics are uniform in X3).

`GRCoordinates` is therefore significantly heavier than `UniformCartesian`, though likely not particularly heavy overall.  There is a compile-time option, `FAST_CARTESIAN`, which prevents geometry caching and returns values of Minkowski space instead