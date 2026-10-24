# User guide

Pages are grouped by what you are trying to do. [Glossary](Glossary) defines every term used here.

## Start here

| Page | For |
|---|---|
| [Building FUSE](Build) | What to install and which options to turn on |
| [Getting started](Getting-started) | Build, run and read a first coupling |
| [Concepts](Concepts) | The mental model, before you write code |
| [Quickstart](Quickstart) | A complete two-component coupling, with real code |
| [Cookbook](Cookbook) | A recipe for each common task |
| [Troubleshooting](Troubleshooting) | Error codes, debugging and common questions |

## Describing a coupling

[A map of the public API](Api-overview) maps the public namespaces. [The fluent API and its rules](Fluent-api) covers the chaining idiom and its
rules, [Where a component runs](Placement) and [PE layouts from the command line](Layouts) where components run, [Several sources writing one field](Combining-writers) several
sources into one field, and [Working with field data](Field-pipeline) reading field data lazily.

## Meshes and transfers

[Geometry and the remap ladder](Geometry) covers the mesh backends and the remap ladder, [Persisting a transfer map](Transfer-maps) persisting
weights, [MOAB-free remap for point clouds](Point-cloud-remap) remapping scattered points, and [Consistent interpolation and conservative load transfer on 1D interfaces](Interface-transfer) a strongly
coupled interface between differently discretised solvers.

## Time and convergence

[Deciding when a coupled iteration has converged](Convergence) explains how an implicit coupling decides it is done, and
[Coupling two clocks over a window, not a tick](Coupling-windows) couples components that do not share a time grid.

## Bringing your own code

[Coupling an existing C or C++ code](C-abi) and [Coupling an existing Fortran code](Fortran) let an existing code drive FUSE. [Writing a provider plugin (C and Fortran)](Providers) is the other
direction: FUSE driving a plugin you write. [Coupling from Python (`pfuse`)](Python) is the Python module and [LowFive: coupling through intercepted HDF5](Lowfive)
couples two unmodified HDF5 codes. [Coupling across separately built executables](Multiple-executables) splits a coupling across separately
built executables, and [Restart-to-disk](Restart) writes a run's state to disk to resume later.

## Worked examples

[Worked examples](Examples) lists the complete programs: [mms_pair: explicit coupling, verified against a manufactured solution](Mms-pair), [dn_heat: implicit coupling, Dirichlet-Neumann, iterated to a fixed point](Dn-heat), [Gray-Scott: two species, one grid, two clocks](Gray-scott),
[Brusselator: multirate implicit coupling and separately built executables](Brusselator), [FSI channel: an unsteady-Stokes channel with an Euler-Bernoulli wall beam](Fsi-channel), [petsc_reaction_diffusion: a PETSc-object LinearizationToken](Petsc-reaction-diffusion), [layout_driver: try processor-set layouts from the command line](Layout-driver) and
[Demo B: two unmodified HDF5 programs coupled by interception](Demo-b).

## For power users

[Power-user guide](Power-users) covers builds for performance, execution spaces, reproducibility, scale and
diagnostics.


---
*Generated from [`docs/user/index.md`](https://github.com/vijaysm/fuse/blob/main/docs/user/index.md). Edit the repository, not the wiki.*
