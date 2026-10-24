# Developer guide

FUSE unifies two verified code bases: a coupling compiler and runtime, and a coupling spine
contributing the semantic model, compatibility inference, collective reconciliation and provider ABI.
The import baselines are pinned in `UPSTREAMS.lock` at the repository root. [Roadmap](Dev-Roadmap) is the
staged build order and where the tree currently stands against it — read it second if you want the
state of the project before the design pages below; everything else here is organized to be read in
order, foundations first.

## Foundations — read these first

[Design invariants](Dev-Invariants) is short, and every page after it assumes those rules. Then [Layering](Dev-Layering) for
where code goes (the thirteen layers `tools/check-layering.py` enforces, bottom to top: `base`,
`linalg`, `model`, `ir`, `schedule`, `num`, `field`, `search`, `backend`, `partition`, `transport`,
`runtime`, `abi`), [Conventions](Dev-Conventions) for how code is written (naming, formatting, commit messages,
the project's own vocabulary), and [Testing](Dev-Testing) for what "done" means here — the five states
every capability is in, the test harness, and the host-verified parallel results, since this
sandbox cannot start MPI at all and every multi-rank result is a host run.

## Correctness mechanisms

[Rank agreement, and why it is an operator](Dev-Rank-agreement) is how the compiler keeps a failure on one rank from becoming a hang on
every other — the `Epoch` operator, what a failed rank still executes, and the lessons three
separate host runs have added to it since (a refusal decided from local data alone can still
strand a peer in a later collective; a window block's ownership is the consumer's, not the
exporter's). [Errors, invariants and debugging](Dev-Debugging) covers how FUSE fails and how you find out why: the error mechanism,
the on-error hook (attach a debugger to one rank under MPI), and the opt-in tracing environment
variables (`FUSE_SCHEDULE_DEBUG`, `FUSE_TRANSPORT_DEBUG`, `FUSE_CONSERVATION_DEBUG`,
`FUSE_BRUSS_DEBUG`) that have each closed a real defect.

## Porting and the C ABI

[Porting an area from `upstream/`](Dev-Porting) is the procedure for moving code out of `upstream/` and into `fuse::` — the naming
map and the retirement schedule. [Why the C ABI is one symbol](Dev-Abi-design) is why the C ABI exports one symbol per
direction rather than a prefixed family, and the rules for growing an argument struct without
breaking a caller built against an older one.

## Backends and numerics

[One interface for linear operations](Dev-Operators) is the one interface (`LinearOperator`) every spatial transfer and solver
implements. [Partitioning](Dev-Partitioning) is the Kokkos-view RCB partitioner. [The native distributed mesh](Dev-Native-mesh) is the
native, MOAB-free distributed mesh; [The native mesh backend's remap halo](Dev-Native-halo) is its remap halo (the off-rank source
cells a partitioned read needs adopted locally before a conservative remap can run).
[The MOAB backend's covering-set intersection](Dev-Moab-intersection) is the MOAB-backed counterpart: the two cell-pair intersection
drivers MOAB itself offers (an advancing front, and a KD-tree search), why the front alone
drops cells on a genuinely partitioned sphere pair, and the coverage diagnostics behind
`FUSE_REMAP_HALO_TRACE`.
[Spatial search](Dev-Search) is the ArborX-backed spatial index backends query, and why it sits below `backend`
in the layering rather than above it. [Distributed linear algebra containers](Dev-Linalg-distributed) is the row-distributed dense
vector and sparse matrix (`DistVector`/`DistSparseMatrix`) every native parallel solver is built
on; [Native Krylov solvers: PCG and GMRES(m)](Dev-Linalg-krylov) is the native PCG and right-preconditioned GMRES(m) built on those;
[The exact Schur-complement row-band solver](Dev-Schur-slab-solver) is the exact distributed direct solver for a row-band-decomposed periodic
Laplacian, and the one-row-band refusal that taught the rank-agreement lesson above.
[The derivative gate (S7.3)](Dev-Derivative-gate) is the adjoint-identity, Taylor-remainder and assembled-vs-matrix-free
checks every derivative-bearing operator passes before a Newton claim may cite it; and
[The Newton-Krylov seam (S7.1)](Dev-Newton-krylov) is the residual/linearisation seam, the native Jacobian-free Newton-Krylov
solver with its SNES counterparts tabulated, and the measured convergence on dn_heat and the
Brusselator's coupling window.

## Runtime features

[Coupling windows: internals](Dev-Coupling-windows) covers the multi-clock iteration-window mechanism (schedule-time opt-in
plus runtime driver). [Nodal fields: sizing, and parallel vertex ownership](Dev-Nodal-fields) covers how a field's discretization decides its buffer
extent (`ContinuousGLL` order 1 is sized by vertex count, not cell count) and what lowest-rank
vertex ownership means for a nodal field in parallel. [The coupler-placement track](Dev-Coupler-placement) covers the
separately-placed coupler: the `ComponentKind` representation decision, the rule that lowers
`source -> C -> target`, and every `component_count()` call site checked against it.
[Runner device dispatch: status and handoff](Dev-Runner-device-dispatch) covers the in-progress effort to give `Runner::Impl::execute()` a
real Kokkos device (Cuda) path and a cuSPARSE/cuSOLVER sparse-solve backend, including why the
device-dispatch scope narrowed twice before settling on templating just `execute()`'s elementwise
`OpKind` cases. [Device-resident execution: arcs, mesh, topology and transport](Dev-Device-resident-arcs) is the approved follow-on design: arcs, `previous[]`,
history and the reduction scratch resident in the execution space's memory, host memory touched only
at named boundaries, the mesh/topology builders made Space-generic, and the GPU-aware transport path
for multi-rank device runs.

## Holding an external path to the bar

[The Conformance track](Dev-Conformance) defines what "conformance" means for an external code coupling through the
participant ABI, and is the record of every Runner and window-path defect the Conformance track
found holding an external path to that bar — the Brusselator, as a separately-launched,
multi-executable participant, is the external code that track and every one since has measured
against.


---
*Generated from [`docs/dev/index.md`](https://github.com/vijaysm/fuse/blob/main/docs/dev/index.md). Edit the repository, not the wiki.*
