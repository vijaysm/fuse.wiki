# Example portfolio

A curated tour of the programs in `examples/`, ordered so that each one adds a single capability to
the one before it. Read it when you know *what* you want to couple but not *which* example is closest.
It is the companion to two other pages: [Worked examples](Examples) lists the same programs with their flags and
`ctest` rows, and [Cookbook](Cookbook) is organised by task rather than by example. Every program here is a
complete coupling that `ctest` runs and gates on a physics or correctness property, not on "did not
crash".

## A reading order

Each step is a working program you can build and run; later steps assume the vocabulary of the
earlier ones. Build options are summarised in [Worked examples](Examples#the-examples) and covered in full in
[Building FUSE](Build).

1. **[mms_pair: explicit coupling, verified against a manufactured solution](Mms-pair)** -- the smallest complete coupling. Two in-process components, one field,
   explicit (lagged) exchange, verified against a closed-form solution. No MPI, no MOAB, no Eigen.
   Start here, right after [Quickstart](Quickstart).
2. **[dn_heat: implicit coupling, Dirichlet-Neumann, iterated to a fixed point](Dn-heat)** -- turn the explicit exchange into an *implicit* one. A Dirichlet-Neumann loop
   iterated to a fixed point, with a two-field convergence criterion and a choice of accelerators
   (Aitken, IQN-ILS, Newton). Also shows checkpoint-restore and restart hooks.
3. **[Gray-Scott: two species, one grid, two clocks](Gray-scott)** -- two components that keep *two different clocks*. Multirate coupling,
   subcycling and a `DtPolicy`, still on one shared grid. Needs the Eigen backend.
4. **[Brusselator: multirate implicit coupling and separately built executables](Brusselator)** -- give each component its *own* native mesh and a conservative supermesh
   remap between them, then split the coupling across separately built C and Fortran executables over
   coupling windows. The most feature-complete example.
5. **[FSI channel: an unsteady-Stokes channel with an Euler-Bernoulli wall beam](Fsi-channel)** -- a strongly coupled fluid-structure interface on a *non-matching* mesh,
   where the added-mass effect makes a naive fixed-point iteration diverge and the accelerators earn
   their keep.
6. **[petsc_reaction_diffusion: a PETSc-object LinearizationToken](Petsc-reaction-diffusion)** -- hand the Newton solve to PETSc through a `Mat`/`Vec`
   `LinearizationToken`, paired with a native-substrate twin so the two agree.
7. **[layout_driver: try processor-set layouts from the command line](Layout-driver)** and **[Demo B: two unmodified HDF5 programs coupled by interception](Demo-b)** -- the plumbing examples: processor-set placement
   and mesh migration from the command line, and two *unmodified* HDF5 programs coupled by LowFive
   interception across a process boundary.

## If you want to learn...

| You want to learn | Read |
|---|---|
| How a coupling is built, lowered, scheduled and run | [mms_pair: explicit coupling, verified against a manufactured solution](Mms-pair) |
| How to read the compiled IR and execution plan (`--dump`) | [mms_pair: explicit coupling, verified against a manufactured solution](Mms-pair), [dn_heat: implicit coupling, Dirichlet-Neumann, iterated to a fixed point](Dn-heat) |
| Explicit (lagged) coupling and what the lag costs | [mms_pair: explicit coupling, verified against a manufactured solution](Mms-pair) |
| Implicit coupling iterated to a fixed point | [dn_heat: implicit coupling, Dirichlet-Neumann, iterated to a fixed point](Dn-heat) |
| Choosing and comparing accelerators (Aitken, IQN-ILS, Newton) | [dn_heat: implicit coupling, Dirichlet-Neumann, iterated to a fixed point](Dn-heat), [FSI channel: an unsteady-Stokes channel with an Euler-Bernoulli wall beam](Fsi-channel) |
| Components with different time steps (multirate, subcycling) | [Gray-Scott: two species, one grid, two clocks](Gray-scott) |
| Coupling clocks that share no useful period (windows) | [Brusselator: multirate implicit coupling and separately built executables](Brusselator) |
| Conservative remap between non-matching meshes | [Brusselator: multirate implicit coupling and separately built executables](Brusselator), [FSI channel: an unsteady-Stokes channel with an Euler-Bernoulli wall beam](Fsi-channel) |
| A strongly coupled interface between different discretisations | [FSI channel: an unsteady-Stokes channel with an Euler-Bernoulli wall beam](Fsi-channel), [Consistent interpolation and conservative load transfer on 1D interfaces](Interface-transfer) |
| Driving the Newton solve with PETSc objects | [petsc_reaction_diffusion: a PETSc-object LinearizationToken](Petsc-reaction-diffusion) |
| Splitting a coupling across separately built executables | [Brusselator: multirate implicit coupling and separately built executables](Brusselator), [Coupling across separately built executables](Multiple-executables) |
| Mixing C, Fortran and C++ participants | [Brusselator: multirate implicit coupling and separately built executables](Brusselator), [Coupling codes written in different languages](Mixing-languages) |
| Processor-set placement and mesh migration | [layout_driver: try processor-set layouts from the command line](Layout-driver), [Where a component runs](Placement) |
| Coupling unmodified HDF5 codes | [Demo B: two unmodified HDF5 programs coupled by interception](Demo-b), [LowFive: coupling through intercepted HDF5](Lowfive) |
| Checkpoint-restore and restart hooks | [dn_heat: implicit coupling, Dirichlet-Neumann, iterated to a fixed point](Dn-heat), [Restart-to-disk](Restart) |

## Capability matrix

What each program exercises. A dash means the capability is out of scope for that example, not that
FUSE lacks it.

| Capability | mms_pair | dn_heat | gray_scott | brusselator | fsi_channel | petsc_rd | layout_driver | demo_b |
|---|---|---|---|---|---|---|---|---|
| Explicit (lagged) coupling | x | | | | | | | |
| Implicit iteration to a fixed point | | x | x | x | x | x | | |
| Accelerators (Aitken / IQN-ILS / Newton) | | x | x | x | x | x | | |
| Multirate / subcycling | x | | x | x | | | | |
| Coupling windows | | | | x | | | | |
| Conservative remap, non-matching meshes | | | | x | x | | | |
| Independent native meshes | | | | x | | | x | |
| PETSc substrate | | x | | x | | x | | |
| Multiple executables | | | | x | | | | x |
| C / Fortran participants | | | | x | | | | x |
| MPI / rank placement | | | | x | | | x | x |
| Mesh migration | | | | | | | x | |
| LowFive transport | | | | x | | | | x |
| Restart to disk | | x | | x | | | | |
| Checked against an analytic / reference answer | x | x | x | x | x | x | x | x |

## Running the portfolio

```sh
cmake --preset tier0-release && cmake --build --preset tier0-release
ctest --test-dir build-tier0-release -L example
```

The eigen-backend examples (`gray_scott`, `brusselator`, `fsi_channel`) build under the default
presets; the MPI and LowFive rows need the matching tiers. [Worked examples](Examples#ctest-rows) lists exactly
which row is registered under which build option.

## See also

- [What FUSE can do](Capabilities) -- each capability area with a measured result, and the figure gallery.
- [Worked examples](Examples) -- the reference table, command-line flags and `ctest` rows.
- [Cookbook](Cookbook) -- the same ground organised by task.
- [Getting started](Getting-started) and [Quickstart](Quickstart) -- a first coupling from scratch.


---
*Generated from [`docs/user/portfolio.md`](https://github.com/vijaysm/fuse/blob/main/docs/user/portfolio.md). Edit the repository, not the wiki.*
