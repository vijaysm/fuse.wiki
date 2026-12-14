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
| See what FUSE can do, with measured results | [What FUSE can do](Capabilities) |
| Build FUSE, run a coupling and learn to read what it prints | [Getting started](Getting-started), then [Quickstart](Quickstart) and [Concepts](Concepts) |
| Do a specific task | [Cookbook](Cookbook), [Examples](Examples), [Portfolio](Portfolio), [Troubleshooting](Troubleshooting) |
| Run at scale or reproducibly | [Power-user guide](Power-users), [Placement](Placement), [Build guide](Build) |
| Write your own coupled problem | [Graph programming](Graph-programming), [Writing a component](Component-interface), [Drivers](Drivers), [YAML reference](Yaml) |
| Understand what FUSE compiles and runs | [IR and execution plan](Ir), [Runtime](Runtime), [Environment variables](Environment) |
| Couple codes in C, Fortran or Python | [Mixing languages](Mixing-languages), [C ABI](C-abi), [Fortran](Fortran), [Python](Python) |
| Use a Runge-Kutta or Rosenbrock integrator inside a component | [Time integrators](Integrators) |
| Couple fields in single, half, double-double or dual-number precision, or take derivatives through a coupling | [Number types and mixed precision](Number-types), [Working with field data](Field-pipeline) |
| Build a finite-element component | [physics-kit](Physics-kit) |
| Look up a word | [Glossary](Glossary) |
| Contribute | [CONTRIBUTING](https://github.com/vijaysm/fuse/blob/main/CONTRIBUTING.md) and the [developer guide](https://github.com/vijaysm/fuse/blob/main/docs/dev/index.md) |

## Contents

### User guide

- [User guide](User-guide)
- [What FUSE can do](Capabilities)
- [Getting started](Getting-started)
- [Concepts](Concepts)
- [Cookbook](Cookbook)
- [Quickstart](Quickstart)
- [Building FUSE](Build)
- [Building a coupling graph in code](Graph-programming)
- [YAML reference](Yaml)
- [Writing a component](Component-interface)
- [Running a coupling: Runner, components and statistics](Runtime)
- [The operator IR and the execution plan](Ir)
- [Writing a driver: command line, YAML and configuration](Drivers)
- [Environment variables and runtime configuration](Environment)
- [Power-user guide](Power-users)
- [Troubleshooting](Troubleshooting)
- [Glossary](Glossary)
- [A map of the public API](Api-overview)
- [The fluent API and its rules](Fluent-api)
- [Where a component runs](Placement)
- [PE layouts from the command line](Layouts)
- [Meshes, backends and partitioning](Meshes)
- [Geometry and the remap ladder](Geometry)
- [Persisting a transfer map](Transfer-maps)
- [MOAB-free remap for point clouds](Point-cloud-remap)
- [Several sources writing one field](Combining-writers)
- [Working with field data](Field-pipeline)
- [Number types and mixed precision](Number-types)
- [Worked examples](Examples)
- [Example portfolio](Portfolio)
- [mms_pair: explicit coupling, verified against a manufactured solution](Mms-pair)
- [dn_heat: implicit coupling, Dirichlet-Neumann, iterated to a fixed point](Dn-heat)
- [petsc_reaction_diffusion: a PETSc-object LinearizationToken](Petsc-reaction-diffusion)
- [Restart-to-disk](Restart)
- [Deciding when a coupled iteration has converged](Convergence)
- [Coupling two clocks over a window, not a tick](Coupling-windows)
- [Multiscale coupling](Multiscale)
- [Learned models and surrogate components](Surrogates)
- [Linear algebra and Newton-Krylov for users](Linear-algebra)
- [Time integrators](Integrators)
- [physics-kit: finite-element building blocks](Physics-kit)
- [Consistent interpolation and conservative load transfer on 1D interfaces](Interface-transfer)
- [Finite-element field transfer (physics-kit)](Fe-field-transfer)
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
- [Coupling codes written in different languages](Mixing-languages)

### Developer guide


### History
