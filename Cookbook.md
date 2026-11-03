# Cookbook

Short recipes for common tasks. Each one shows the smallest piece of code that does the job and
points to the page or example that covers it in full. Examples named here live under `examples/` and
run in `ctest`.

## Describe a coupling

**Two components exchanging one field.** [Quickstart](Quickstart) and `examples/mms_pair/main.cpp`.
Every declaration and treatment, with its validation codes: [Building a coupling graph in code](Graph-programming). The same graph
as a file: [YAML reference](Yaml).

**Convert units on the way.** Declare each field's unit. If the two are compatible (for example `K`
and `degC`, or `W` and `kW`) FUSE inserts the scale conversion; if they are not, `validate()` refuses
the channel.

**Make one transfer conserve its integral.**

```cpp
const auto ch = g.add_channel("heat_flux", q_out, q_in);
g.channel(ch).conservative();
```

Declare `Conservation::Extensive` on both fields. FUSE adds a check to the transfer and counts it in
`runner.stats()`.

**Couple components with different time steps.** Give each its own `fuse::Rational` step. Choose how
the fast side is reduced with `.accumulate(...)`: `Mean` for a state, `Integral` for a flux
([Concepts](Concepts#time)). `Integral` multiplies the sum of the samples by the fast side's step, so the
target field's units must be the source's times time (watts in, joules out); `Sum` adds the samples
without scaling.

**Break a cycle.** Mark one channel of the loop `.lag(1)`, or put the loop in an iteration region.
`schedule()` names the cycle if you do neither.

**Merge several sources into one field.** [Several sources writing one field](Combining-writers).

**Keep the description in a file.**

```cpp
const fuse::Result<std::string> text = fuse::to_yaml(g);
if (!text.ok()) { std::cerr << text.error().message << "\n"; return 1; }
auto loaded = fuse::from_yaml(text.value());      // or fuse::load_yaml_file(path)
```

Both return a `fuse::Result`; `loaded.value()` is the graph once `loaded.ok()`. Building and
editing graphs in code is covered in [Building a coupling graph in code](Graph-programming).

## See what FUSE built

```cpp
std::cout << fuse::dump_text(lowered.dag);        // the dataflow graph
std::cout << sched.plan.to_string();              // the instructions that run
```

Or run an example with `--dump`. Diff the output across a change to see exactly what the change did
to the coupling ([Getting started](Getting-started#3-look-at-what-fuse-built)). [The operator IR and the execution plan](Ir) explains every line of
both dumps and how to walk the compiled structures from code.

## Iterate to convergence

```cpp
g.iterate({flux, temp})
    .name("interface")
    .until(std::move(crit))
    .max_iterations(200)
    .accelerate(accel);
```

Measure every exchanged field, and implement `save_state()` / `restore_state()` in each member. Start
with Aitken; move to IQN-ILS for harder problems and to Newton when you need a Jacobian-free Newton
solve. [dn_heat: implicit coupling, Dirichlet-Neumann, iterated to a fixed point](Dn-heat) compares them on one problem and [Deciding when a coupled iteration has converged](Convergence) explains the measures.
Strongly coupled fluid-structure: `examples/fsi_channel` ([FSI channel: an unsteady-Stokes channel with an Euler-Bernoulli wall beam](Fsi-channel)). Reacting flow with
PETSc: [petsc_reaction_diffusion: a PETSc-object LinearizationToken](Petsc-reaction-diffusion).

## Couple incommensurate clocks

Components whose steps share no useful period are advanced over a window, iterated as a group
([Coupling two clocks over a window, not a tick](Coupling-windows)).

## Move data between different meshes

| You need | Read |
|---|---|
| A conserved flux between non-matching meshes | [Geometry and the remap ladder](Geometry) |
| Values one way and loads back across an interface | [Consistent interpolation and conservative load transfer on 1D interfaces](Interface-transfer) |
| Scattered points with no mesh | [MOAB-free remap for point clouds](Point-cloud-remap) |
| Reuse expensive weights | [Persisting a transfer map](Transfer-maps) |
| Field operations on a mesh (merge, derive) | [Working with field data](Field-pipeline) |

## Run on several ranks

Give each component a rank set in its declaration. Overlapping, identical and disjoint sets all work,
and a separate coupler can do the remapping ([Where a component runs](Placement)). Launch with `mpiexec -n N` on an MPI
build. A coupling in separately built executables: [Coupling across separately built executables](Multiple-executables).

## Stop and resume

Write state to disk and resume, even on a different number of ranks: [Restart-to-disk](Restart).

## Write your own executable

A driver that loads a YAML file, takes command-line options, installs the environment error policy
and runs: [Writing a driver: command line, YAML and configuration](Drivers). Every environment variable and `RunnerConfig` field: [Environment variables and runtime configuration](Environment).
The full component contract: [Writing a component](Component-interface); the Runner API: [Running a coupling: Runner, components and statistics](Runtime).

## Choose a precision, or take derivatives

| You need | Read |
|---|---|
| One component in float, bfloat16, binary16 or a posit while its partner stays binary64 | [Number types and mixed precision](Number-types) |
| More than 15 digits in a coupled field and its conservation check (double-double, quad-double) | [Working with field data](Field-pipeline#double-double-and-quad-double) |
| The sensitivity of a coupled run to a parameter, forward mode (dual numbers) | [Working with field data](Field-pipeline#forward-mode-gradients) |
| The sensitivity of one output to every input, reverse mode (adjoints) | [Working with field data](Field-pipeline#reverse-mode-adjoints) |
| The derivative of point-cloud remap weights with respect to the point positions | [MOAB-free remap for point clouds](Point-cloud-remap#gradients-with-respect-to-the-point-positions) |
| Typed state in a restart file | [Restart-to-disk](Restart#fields-of-double-double-quad-double-and-dual-values) |

## Step a component in time, or discretise it with finite elements

Pick a Runge-Kutta or Rosenbrock method by name for the ODE system inside a component:
[Time integrators](Integrators). Reference cells, quadrature, meshes, degree-of-freedom numbering and assembly
for a finite-element component: [physics-kit: finite-element building blocks](Physics-kit).

## Couple scales, or a learned model

Macro-micro coupling with the features that exist today: [Multiscale coupling](Multiscale). A PyTorch,
scikit-learn or any callable model as a component: [Learned models and surrogate components](Surrogates).

## Bring your own code

| Your code is | Use |
|---|---|
| A C++ solver you can edit | Implement `fuse::Component` ([Quickstart](Quickstart)) |
| C, with its own time loop | [Coupling an existing C or C++ code](C-abi) |
| Fortran | [Coupling an existing Fortran code](Fortran) |
| A plugin FUSE should drive | [Writing a provider plugin (C and Fortran)](Providers) |
| Python | [Coupling from Python (`pfuse`)](Python) |
| Unmodified HDF5 codes | [LowFive: coupling through intercepted HDF5](Lowfive) |
| Several of the above together | [Coupling codes written in different languages](Mixing-languages) |

## Study a full application

Each example is a complete program with its problem statement, expected output and pass criteria.

| Example | Shows |
|---|---|
| [mms_pair: explicit coupling, verified against a manufactured solution](Mms-pair) | Multirate coupling checked against an exact solution |
| [dn_heat: implicit coupling, Dirichlet-Neumann, iterated to a fixed point](Dn-heat) | Dirichlet-Neumann iteration and accelerators |
| [Gray-Scott: two species, one grid, two clocks](Gray-scott) | Reaction-diffusion coupled across components |
| [Brusselator: multirate implicit coupling and separately built executables](Brusselator) | Oscillating chemistry with a stiff partner |
| [FSI channel: an unsteady-Stokes channel with an Euler-Bernoulli wall beam](Fsi-channel) | Fluid-structure interaction |
| [petsc_reaction_diffusion: a PETSc-object LinearizationToken](Petsc-reaction-diffusion) | Newton with PETSc |
| [Demo B: two unmodified HDF5 programs coupled by interception](Demo-b), [layout_driver: try processor-set layouts from the command line](Layout-driver) | Placement and layout |

[Worked examples](Examples) lists them with their ctest names, and [Example portfolio](Portfolio) tours them in a reading
order with a capability matrix.


---
*Generated from [`docs/user/cookbook.md`](https://github.com/vijaysm/fuse/blob/main/docs/user/cookbook.md). Edit the repository, not the wiki.*
