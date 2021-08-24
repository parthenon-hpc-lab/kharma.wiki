Information on Parthenon can quickly fall out of date. For details & up-to-date info on Parthenon, always consult the Parthenon project documentation [here](https://github.com/lanl/parthenon/tree/develop/docs).

## KHARMA and Parthenon

KHARMA uses a slightly-customized fork of Parthenon, hosted [here](https://github.com/AFD-Illinois/parthenon).  It modifies only the default coordinate system, switching from Parthenon's `UniformCartesian` coordinates to KHARMA's `GRCoordinates`.

## Structure of Parthenon codes

Parthenon is a framework, meaning that it controls the flow of the program, calling into user-defined functions written in a standard form.  These user-defined functions are split into two pieces: Drivers and Packages.

## Drivers

A Driver represents a fundamental capability of the code.  KHARMA currently has one driver, `HARMDriver`, which implements the HARM algorithm (as well as any extensions, subtractions, etc.)  It is likely this will be the code's only driver for the foreseeable future.  However, one could imagine implementing an entirely separate driver to e.g. analyze previous snapshots, or create a ray-traced image.

## Packages

Parthenon (and by extension, KHARMA) is designed to accommodate many different physical processes, while retaining the ability to disable any subset without paying a performance penalty when they are not in use.  This allows the code to retain any extra capabilities (e.g. Monte Carlo transport, implicit solvers, etc.) while guaranteeing no performance cost due to dead code, or maintenance/correctness cost with changes to other packages.

The main KHARMA package, `GRMHD`, handles the density, internal energy, and velocity primitives and conserved variables as described in Gammie et al. (2003).  It requires, but does not itself evolve, the magnetic field.

Field evolution is handled by the `B_FluxCT` package (or in Minkowski space, possibly the B_CD package).

## Package implementation checklist

TBD.  Not too long.