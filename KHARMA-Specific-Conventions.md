There are a few conventions used throughout the KHARMA source.  Knowing them will make reading the code much easier.  If you know how to edit other Parthenon-based codes, this should be all you need to get started.

## Host and Device functions:
Host-side-only functions in KHARMA are named with `InitialCaps`.  They operate either on:
1. Full fluid states of type `std::shared_ptr<MeshBlockData<Real>>& rc`
2. Individual arrays 

The latter are designed to be portable to other Kokkos-based implementations and areas of the code -- the former are explicitly Parthenon-based and used for KHARMA exclusively.

Device-side (technically, host/device) functions are named in `snake_case`, except where doing so conflicts with Parthenon's naming scheme (so far, only in reconstruction implementations).  Their declarations are prefixed with `KOKKOS_INLINE_FUNCTION` (the equivalent of CUDA's `__host__ __device__ inline` and they are defined almost exclusively in headers.  These are the building blocks used to make each kernel do as much as possible to avoid invocation and memory read overhead.

## Macros and Types
KHARMA has several macros and universal types used throughout the code.  These are defined in `decs.hpp` and `types.hpp`, and largely reflect conventions used in `iharm3D`, some of which were themselves inherited from previous implementations.  Both are short and worth reading in entirety.

## Variables
KHARMA splits the usual set of 8 primitive variables for GRMHD into four Parthenon fields: scalars "rho" and "u", and 3-vectors "uvec" and "B".  Primitive versions are prefixed with "prims.", and conserved with "cons.".  Choosing fields with the flag "HD" will select the first three, and "MHD" will select all four.  Flag values can be found under "NameFlag" in the "GRMHD" package.  Currently the only other group is the entropies used in electron heating, marked with the "Electrons" flag stored as "ElectronsFlag"; new packages should follow similar conventions.

## "Primitive" flag and Metadata::Conserved
New variables which should be advected by KHARMA's `GetFlux` function in `fluxes.hpp` should be marked with the Metadata::Conserved flag.  Primitive versions should be marked with the "Primitive" flag (value stored in the GRMHD package as "PrimitiveFlag") to be available inside that function, and a device-side function `prim_to_flux()` must be defined similarly to the others called in that file.  Provided these conditions are met (along with a suitable primitive recovery function UtoP as a part of the package), new variables can be advected along with existing variables without further changes.

## GetFlux

## Coordinates
KHARMA replaces Parthenon's `UniformCoordinates` object with its own subclass, `GRCoordinates`.  `GRCoordinates` objects define several extra functions, in addition to those present in `UniformCartesian`: a translator from zone number `k`, `j`, `i` and Location -> coordinates `x1`, `x2`, `x3` in the native (regular) coordinate system.  It also defines the local metric at several locations in each zone, and connection coefficients at zone centers.  These cached values are carried around as ParArray2D objects (2D since all supported metrics are uniform in X3).

`GRCoordinates` is therefore significantly heavier than `UniformCartesian`, though likely not particularly heavy overall.  There is a compile-time option, `FAST_CARTESIAN`, which prevents geometry caching and returns values ofr Minkowski space instead