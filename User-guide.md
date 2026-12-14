# User guide

Pages are grouped by what you are trying to do. [Glossary](Glossary) defines every term used here.

## Start here

| Page | For |
|---|---|
| [What FUSE can do](Capabilities) | Every capability area with a measured result and its figure |
| [Building FUSE](Build) | What to install and which options to turn on |
| [Getting started](Getting-started) | Build, run and read a first coupling |
| [Concepts](Concepts) | The mental model, before you write code |
| [Quickstart](Quickstart) | A complete two-component coupling, with real code |
| [Cookbook](Cookbook) | A recipe for each common task |
| [Writing a component](Component-interface) | The contract a component implements |
| [Writing a driver: command line, YAML and configuration](Drivers) | Writing your own executable: command line, YAML, configuration |
| [Troubleshooting](Troubleshooting) | Error codes, debugging and common questions |

## Describing a coupling

[Building a coupling graph in code](Graph-programming) is the complete guide to building a coupling graph in code and
[YAML reference](Yaml) the reference for the same graph as a file. [A map of the public API](Api-overview) maps the public namespaces. [The fluent API and its rules](Fluent-api) covers the chaining idiom and its
rules, [Where a component runs](Placement) and [PE layouts from the command line](Layouts) where components run, [Several sources writing one field](Combining-writers) several
sources into one field, [Working with field data](Field-pipeline) reading field data lazily, and [Number types and mixed precision](Number-types)
fields in single, half, posit, double-double or dual-number types.

## Compiling and running

[The operator IR and the execution plan](Ir) explains the operator IR and the execution plan that FUSE compiles a graph into, and how
to read, diff and extend them. [Running a coupling: Runner, components and statistics](Runtime) covers the Runner, its configuration, stepping and
statistics, and [Environment variables and runtime configuration](Environment) every environment variable and runtime option.

## Meshes and transfers

[Meshes, backends and partitioning](Meshes) covers mesh backends, generated meshes and partitioning. [Geometry and the remap ladder](Geometry) covers the mesh backends and the remap ladder, [Persisting a transfer map](Transfer-maps) persisting
weights, [MOAB-free remap for point clouds](Point-cloud-remap) remapping scattered points, and [Consistent interpolation and conservative load transfer on 1D interfaces](Interface-transfer) a strongly
coupled interface between differently discretised solvers.

## Time, convergence and scales

[Deciding when a coupled iteration has converged](Convergence) explains how an implicit coupling decides it is done,
[Coupling two clocks over a window, not a tick](Coupling-windows) couples components that do not share a time grid, and
[Linear algebra and Newton-Krylov for users](Linear-algebra) covers the solvers behind Newton-Krylov coupling and [Time integrators](Integrators) the
Runge-Kutta and Rosenbrock time integrators a component can step with. [physics-kit: finite-element building blocks](Physics-kit) is the
optional finite-element library for writing a discretisation-based component. [Multiscale coupling](Multiscale) covers
multiscale coupling and [Learned models and surrogate components](Surrogates) learned models as components.

## Bringing your own code

[Coupling an existing C or C++ code](C-abi) and [Coupling an existing Fortran code](Fortran) let an existing code drive FUSE. [Writing a provider plugin (C and Fortran)](Providers) is the other
direction: FUSE driving a plugin you write. [Coupling from Python (`pfuse`)](Python) is the Python module and [LowFive: coupling through intercepted HDF5](Lowfive)
couples two unmodified HDF5 codes. [Coupling across separately built executables](Multiple-executables) splits a coupling across separately
built executables, [Coupling codes written in different languages](Mixing-languages) says which combinations work together and how, and
[Restart-to-disk](Restart) writes a run's state to disk to resume later.

## Worked examples

[Worked examples](Examples) lists the complete programs: [mms_pair: explicit coupling, verified against a manufactured solution](Mms-pair), [dn_heat: implicit coupling, Dirichlet-Neumann, iterated to a fixed point](Dn-heat), [Gray-Scott: two species, one grid, two clocks](Gray-scott),
[Brusselator: multirate implicit coupling and separately built executables](Brusselator), [FSI channel: an unsteady-Stokes channel with an Euler-Bernoulli wall beam](Fsi-channel), [petsc_reaction_diffusion: a PETSc-object LinearizationToken](Petsc-reaction-diffusion), [layout_driver: try processor-set layouts from the command line](Layout-driver) and
[Demo B: two unmodified HDF5 programs coupled by interception](Demo-b). [Example portfolio](Portfolio) tours them in a reading order, with a capability matrix and a
"learn X, read Y" index.

## For power users

[Power-user guide](Power-users) covers builds for performance, execution spaces, reproducibility, scale and
diagnostics.


---
*Generated from [`docs/user/index.md`](https://github.com/vijaysm/fuse/blob/main/docs/user/index.md). Edit the repository, not the wiki.*
