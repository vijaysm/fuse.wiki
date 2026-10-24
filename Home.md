# FUSE documentation

**F**lexible, **U**nified, **S**calable **E**xchange: a C++20 library for coupling multiphysics and
multiscale simulations.

You describe a coupled simulation as a graph of components, the fields they exchange and the
transfers between them. FUSE checks the graph, compiles it into an inspectable schedule with exact
rational time and a start-up proof that it cannot deadlock, and runs it on Kokkos: on one process or
many MPI ranks, in one executable or several.

## Where to start

| You want to | Read |
|---|---|
| Build FUSE, run a coupling and learn to read what it prints | [Getting started](Getting-started), then [Quickstart](Quickstart) and [Concepts](Concepts) |
| Do a specific task | [Cookbook](Cookbook), [Examples](Examples), [Troubleshooting](Troubleshooting) |
| Run at scale or reproducibly | [Power-user guide](Power-users), [Placement](Placement), [Build guide](Build) |
| Look up a word | [Glossary](Glossary) |
| Contribute | [CONTRIBUTING](https://github.com/vijaysm/fuse/blob/main/CONTRIBUTING.md) and the [developer guide](Developer-guide) |

## Contents

### User guide

- [User guide](User-guide)
- [Getting started](Getting-started)
- [Concepts](Concepts)
- [Cookbook](Cookbook)
- [Power-user guide](Power-users)
- [Troubleshooting](Troubleshooting)
- [Glossary](Glossary)
- [Building FUSE](Build)
- [Quickstart](Quickstart)
- [A map of the public API](Api-overview)
- [The fluent API and its rules](Fluent-api)
- [Where a component runs](Placement)
- [PE layouts from the command line](Layouts)
- [Geometry and the remap ladder](Geometry)
- [Persisting a transfer map](Transfer-maps)
- [MOAB-free remap for point clouds](Point-cloud-remap)
- [Several sources writing one field](Combining-writers)
- [Working with field data](Field-pipeline)
- [Worked examples](Examples)
- [mms_pair: explicit coupling, verified against a manufactured solution](Mms-pair)
- [dn_heat: implicit coupling, Dirichlet-Neumann, iterated to a fixed point](Dn-heat)
- [petsc_reaction_diffusion: a PETSc-object LinearizationToken](Petsc-reaction-diffusion)
- [Restart-to-disk](Restart)
- [Deciding when a coupled iteration has converged](Convergence)
- [Coupling two clocks over a window, not a tick](Coupling-windows)
- [Consistent interpolation and conservative load transfer on 1D interfaces](Interface-transfer)
- [Gray-Scott: two species, one grid, two clocks](Gray-scott)
- [Brusselator: multirate implicit coupling and separately built executables](Brusselator)
- [FSI channel: an unsteady-Stokes channel with an Euler-Bernoulli wall beam](Fsi-channel)
- [layout_driver: try processor-set layouts from the command line](Layout-driver)
- [Demo B: two unmodified HDF5 programs coupled by interception](Demo-b)
- [Coupling an existing C or C++ code](C-abi)
- [Coupling an existing Fortran code](Fortran)
- [Coupling from Python (`pfuse`)](Python)
- [Writing a provider plugin (C and Fortran)](Providers)
- [LowFive: coupling through intercepted HDF5](Lowfive)
- [Coupling across separately built executables](Multiple-executables)

### Developer guide

- [Developer guide](Developer-guide)
- [Design invariants](Dev-Invariants)
- [Layering](Dev-Layering)
- [Conventions](Dev-Conventions)
- [One interface for linear operations](Dev-Operators)
- [Testing](Dev-Testing)
- [Rank agreement, and why it is an operator](Dev-Rank-agreement)
- [Errors, invariants and debugging](Dev-Debugging)
- [Porting an area from `upstream/`](Dev-Porting)
- [Why the C ABI is one symbol](Dev-Abi-design)
- [Restart-to-disk and field output: design (Stage A) and Slice 1 implementation record (Stage B)](Dev-Restart)
- [Partitioning](Dev-Partitioning)
- [The native distributed mesh](Dev-Native-mesh)
- [The native mesh backend's remap halo](Dev-Native-halo)
- [The MOAB backend's covering-set intersection](Dev-Moab-intersection)
- [Spatial search](Dev-Search)
- [Distributed linear algebra containers](Dev-Linalg-distributed)
- [Native Krylov solvers: PCG and GMRES(m)](Dev-Linalg-krylov)
- [The exact Schur-complement row-band solver](Dev-Schur-slab-solver)
- [The derivative gate (S7.3)](Dev-Derivative-gate)
- [The Newton-Krylov seam (S7.1)](Dev-Newton-krylov)
- [Coupling windows: internals](Dev-Coupling-windows)
- [Nodal fields: sizing, and parallel vertex ownership](Dev-Nodal-fields)
- [The coupler-placement track](Dev-Coupler-placement)
- [The Conformance track](Dev-Conformance)
- [Python bindings (`pfuse`)](Dev-Python-surface)
- [Runner device dispatch: status and handoff](Dev-Runner-device-dispatch)
- [Device-resident execution: arcs, mesh, topology and transport](Dev-Device-resident-arcs)
- [Roadmap](Dev-Roadmap)
- [Soma import: per-file and per-case evidence table](Dev-Soma-import)

### History
