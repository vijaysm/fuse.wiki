# Layering

Dependencies point down only. A layer may use the layers below it and must not name anything above.

```text
abi         provider ABI · participant ABI · registry/adapter host · Fortran · Python · YAML · dynamic loading
runtime     Runner · field binding · transactions · checkpoint sets · Kokkos kernels
transport   rank matching · MPI router · crystal router · external processes
partition (*) RCB partitioner (Kokkos-view core + MeshView adapter) -- ported from rcb_moab
backend     mesh access · spatial and space-time transfer · solvers · persisted maps
search  (*) ArborX-backed spatial index (box/point queries); structurally below `backend` so backend can call it
field   (*) the lazy field pipeline: FieldRef/FieldSpan, subview staging over Kokkos views
num         waveforms · temporal bases · space-time projection · accelerators · convergence metric
schedule    clocks · slabs · expansion · acyclicity proof · epochs · ExecutionPlan
ir          operator DAG (SSA) · lowering registry · transform chain · golden IR
model       semantic model · coupling graph · canonical descriptor · compatibility · inference
linalg  (*) distributed containers (DistVector/DistSparseMatrix), PCG/GMRES(m), SchurSlabSolver,
            and the dense least-squares facade (`builtin` or `eigen` behind it) -- see docs/user/build.md
base        Rational · units · TimeLevel · SemanticVersion · ids · Result/Diagnostics · byte writer
```

`(*) linalg`, `field`, `search` and `partition` are real, separately-ranked layers in
`tools/check-layering.py`'s `LAYERS` list, easy to omit from a hand-drawn version of
this diagram (REVIEW.md R-39 / BT-F13 caught `linalg`/`field` missing once already).
None of the four sits strictly "under" its neighbour the way the rest of the column
does: `linalg` is a peer utility `num` depends on (nothing depends on `num` from
here); `field` is included only by `backend` and `runtime`, not by anything below
them; `search` sits directly below `backend` *by task requirement* (`backend`'s own
nodal-remap code calls into it), which puts its own `mesh_adapter.hpp` (the one
building element bounding boxes from a `fuse::MeshView`) in tension with that
position, since `fuse::MeshView` is defined one layer ABOVE `search` — an
`#include "fuse/backend/mesh_view.hpp"` there would be exactly the upward
dependency the gate exists to catch. Resolved by making THAT adapter
(`search`'s, not `partition`'s) a structural (duck-typed) template over
`MeshView`'s shape rather than an `#include` of it — [Spatial search](Dev-Search)'s own
"Layering" section has the full resolution. `fuse::partition`'s OWN
`mesh_adapter.hpp` has no such tension: it sits ABOVE `backend` and freely
`#include`s `fuse/backend/mesh_view.hpp`, an ordinary downward dependency;
`partition` is placed there because its core
(`rcb.hpp`/`median.hpp`/`coord_transform.hpp`) depends only on `base`, but its
mesh adapter needs `backend`, and nothing above `backend` needed `partition` at
the time it was placed. The gate script's own comment
(`tools/check-layering.py:16-29`, reproduced below) is the exact-rank source of
truth; this diagram is the reader-facing summary of it, not a replacement for it.
Renamed the former `interface` row to `abi` to match the gate's actual layer name —
no directory ever matched `interface`.

`physics-kit/` is a separate optional component. It **depends on FUSE and never the reverse** — that
direction is what keeps FUSE adoptable by a code that already has its own discretisation.

## Why the bottom half is dependency-light

`base` through `num` need only a C++20 compiler, Kokkos and a linear-algebra backend. That is not
minimalism for its own sake: it is what makes the fast CI leg fast, and what lets a code with neither
MOAB nor PETSc use the coupler. MPI enters at `transport`; everything heavier enters at `backend`,
behind one directory and one build option each.

## Enforcement

```python
# Layers, lowest first. A layer may include from its own layer and any layer
# BELOW it, never above.
# Bottom to top. `backend` and `transport` sit BELOW `runtime`: the runtime
# drives mesh access, spatial transfer and data movement through their
# interfaces, so it depends on them and not the reverse. (They were the other
# way round until the runtime port, where the order said the Runner's use of
# MeshBackend -- which is how it resolves a remap at all -- was an inversion.
# `transport` was missing from this list entirely, which meant its headers were
# not checked at all.) `transport` is above `backend` because matching ranks
# across two rank sets needs the global cell ids, which come from the mesh
# interface.
# Every directory under include/fuse MUST appear here. Three did not until
# 2026-09-17 -- `field`, `linalg` and `abi` -- while this list named an
# `interface` layer that no directory matched. A path that maps to no layer is
# assigned no rank and no third-party allowance, so the checks below simply
# never ran on those three: an entire directory could have included <mpi.h> in
# a public header and this gate would have reported clean. The positions below
# are the ones the actual include directions already impose (verified, not
# assumed): `field` includes only `base` and is included by `backend` and
# `runtime`; `linalg` includes only `base` and is included by `num`.
LAYERS = [
    "base",
    "linalg",
    "model",
    "ir",
    "schedule",
    "num",
    "field",
    # `search` (fuse::search, the ArborX-backed spatial index) sits directly
    # below `backend`, on purpose: the ArborX track's task explicitly places
    # it there so that `backend` CAN depend on it (the reverse of
    # `partition`'s own mesh_adapter.hpp, which reaches UP into `backend`
    # instead). `box_index.hpp` is still pimpl'd against ArborX itself (no
    # `#include <ArborX.hpp>` anywhere under include/) and `distributed.hpp`
    # never names mpi.h, but `box_index.hpp` DOES now name `Kokkos_Core.hpp`
    # (docs/dev/search.md's "Execution space" section, mesh-search track):
    # `BoxIndex::build`/`query_points`/`query_nearest` gained
    # `Kokkos::View<..., Kokkos::DefaultExecutionSpace::memory_space>`
    # overloads so a device-resident caller never round-trips through the
    # host, the same reason `field`/`num`/`runtime`/`partition` below allow
    # it -- a Kokkos-templated public API, not an implementation detail.
    # `mesh_adapter.hpp`'s adapter stays a template constrained by a
    # structural (duck-typed) concept over `fuse::MeshView`'s shape rather
    # than an `#include "fuse/backend/...")` of the real type -- the only way
    # to consume that shape from BELOW `backend` at all.
    "search",
    "backend",
    # `partition` (fuse::partition, the Kokkos-view RCB port) sits directly
    # above `backend`: its core (rcb.hpp/median.hpp/coord_transform.hpp)
    # depends only on `base`, and its MeshView adapter (mesh_adapter.hpp)
    # depends on `backend` for the mesh interface -- nothing above `backend`
    # needs it yet, so this is the lowest position that satisfies both.
    "partition",
    "transport",
    "runtime",
    "abi",
    # `petsc` (fuse::petsc, the S7 Newton seam's second substrate,
    # PetscToken track, 2026-10-11) sits at the TOP: it depends on
    # `runtime` (fuse::LinearizationToken, fuse/runtime/component.hpp) and
    # `num` (fuse::num::PreconditionerBlock/BlockJacobiPreconditioner,
    # reused rather than reimplemented for the block-Jacobi PCSHELL
    # composition) -- both already well below `abi` -- and nothing in the
    # library depends on it (no existing layer, including `abi`, names
    # `fuse/petsc/...`). Placing it after every existing layer, rather
    # than splicing it in just above `runtime`, needs no argument about
    # exactly where between `runtime` and `abi` it belongs (it depends on
    # layers well below either), and guarantees by construction that nothing
    # already-ranked could be made to depend on it by a future layer
    # insertion between `petsc` and whatever used to be the topmost entry.
    "petsc",
    # `restart_io` (fuse::restart_io, Restart track, docs/dev/restart.md,
    # Stage B Slice 1) sits at the TOP for the SAME reason `petsc` does,
    # immediately above: its own library links PUBLIC `fuse::model` only
    # (the abstract fuse::RestartWriter/RestartReader interfaces,
    # fuse/model/restart.hpp) and PRIVATE the HDF5 target -- well below
    # `abi` -- and nothing in the library depends on it in return (the
    # Runner-facing orchestration, fuse::write_restart_point()/
    # restore_restart_point(), lives in `runtime` itself, taking the
    # abstract interface as a parameter; it never names this layer).
    # Placing it after every existing layer needs no argument about
    # exactly where between `model` and `abi` it belongs, and guarantees
    # by construction that nothing already-ranked could be made to
    # depend on it by a future layer insertion.
    "restart_io",
]

# Third-party headers that may appear in a PUBLIC header, per layer. Anything
# not listed is a violation wherever it appears under include/.
# Kokkos is permitted from `runtime` up because kernels are templated on an
# execution space in the public interface; `linalg` backends never are.
ALLOWED_PUBLIC_THIRD_PARTY = {
    # error.hpp's device-callable FUSE_DEBUG_ASSERT needs only the two light
    # headers (Kokkos_Macros for KOKKOS_IF_ON_*, Kokkos_Abort for
    # Kokkos::abort), not Kokkos_Core; both are allowed so the base layer does
    # not pay the full core include for one macro (pass-3 review, N-base-model-3).
    "base": {"Kokkos_Core.hpp", "Kokkos_Macros.hpp", "Kokkos_Abort.hpp"},
    # The linalg facade exists so that a backend is swappable; naming one in
    # its public header would defeat that, so nothing third-party is allowed.
    "linalg": set(),
    "model": set(),
    "ir": set(),
    "schedule": set(),
    "num": {"Kokkos_Core.hpp"},
    # The lazy field pipeline's stages ARE Kokkos subviews -- that is the
    # substance of usability rule U3, not an implementation detail, so the view
    # type is in the public interface by design.
    "field": {"Kokkos_Core.hpp"},
    # box_index.hpp is pimpl'd against ArborX (no <ArborX.hpp> under
    # include/) and distributed.hpp is mpi.h-free by construction (both
    # header comments explain why), but box_index.hpp's device-resident
    # Kokkos::View overloads (docs/dev/search.md, "Execution space") put
    # Kokkos_Core.hpp in this layer's public surface by design, the same
    # justification `field`/`num`/`runtime`/`partition` already carry.
    "search": {"Kokkos_Core.hpp"},
    "runtime": {"Kokkos_Core.hpp"},
    # mesh_merge_device.hpp's dedup_by_gid<Space> (KNOWN_ISSUES D51) needs
    # Kokkos::Experimental::sort_by_key, declared in Kokkos_Sort.hpp rather
    # than Kokkos_Core.hpp -- the same "templated on an execution space in
    # the public interface" justification this dict's own header comment
    # gives for Kokkos_Core.hpp itself; Kokkos_Sort.hpp is pure Kokkos
    # public API, not a third dependency.
    "backend": {"Kokkos_Core.hpp", "Kokkos_Macros.hpp", "Kokkos_Sort.hpp"},   # per-backend headers live under backend/<name>/
    # rcb_partition/weighted_median/apply_coord_transform are all templated
    # on an execution space, in the public interface, the same reason `num`
    # and `field` need the core header.
    "partition": {"Kokkos_Core.hpp"},
    "transport": set(),
    # The C ABI is the one surface that must compile for a consumer with none
    # of our dependencies installed.
    "abi": set(),
    # fuse/petsc/*.hpp name no PETSc type at all (FORBIDDEN_PUBLIC's own
    # `petsc` pattern matches `#include <petsc...>`/`"petsc..."` at every
    # layer, no exception for this one) -- every PETSc call lives in
    # src/petsc/*.cpp, behind plain std::span/DistVector shapes. Nothing
    # third-party is named in this layer's public surface at all.
    "petsc": set(),
    # fuse/restart_io/*.hpp name no HDF5 type at all (hid_t never escapes
    # past src/restart_io/hdf5_restart_io.cpp, that header's own comment) --
    # the SAME posture `petsc` already takes for PETSc.
    "restart_io": set(),
}

# Never in any public header, at any layer, outside its own backend directory.
FORBIDDEN_PUBLIC = re.compile(
    r"^\s*#\s*include\s*[<\"]("
    r"Eigen/|KokkosSparse|KokkosBatched|KokkosBlas"
    r"|mpi\.h|petsc|moab/|MBI|hdf5\.h|H5[A-Z]"
    r")"
)

# Invariant I11: fuse:: code never depends on upstream/ and never carries a
# parent's namespace, type prefix or file prefix. Applied to include/fuse/ AND
# src/ (not just public headers), because a legacy name in a .cpp is the same
# unfinished port. Once both parents are retired these rules cost nothing and
# stay as a guard against a stray copy-paste from the parents' repositories.
LEGACY_INCLUDE = re.compile(r'^\s*#\s*include\s*[<"](upstream/|soma/|coupling/karma_|karma_[a-z_]+\.h)')
LEGACY_NAMESPACE = re.compile(r'\bnamespace\s+(soma|KARMA)\b|\b(soma|KARMA)::')
LEGACY_TYPE_PREFIX = re.compile(r'\bKARMA[A-Z][A-Za-z0-9]*\b')
LEGACY_MACRO = re.compile(r'\b(KARMA|SOMA)_[A-Z_]+\b')
LEGACY_FILE_PREFIX = re.compile(r'^(karma_|soma_)')
LEGACY_EXTENSION = {".C"}
# `//` to end of line, capturing the prefix so it can be preserved -- the same
# blanking check-invariants.py's feature-macro check does, and for the same
# reason (REVIEW.md R-38 / BT-F12): a prose comment NAMING a legacy
# namespace/prefix/macro (e.g. a port's rename changelog, or porting.md's own
# examples) is not a USE of it, and a gate that fires on the name in prose
# pressures an author to reword the documentation rather than fix code. Block
# comments are deliberately not handled here either, for the same reason
# check-invariants.py gives: this project's prose is `///` lines, and a regex
# for `/* */` that got it wrong could blank real code.
COMMENT_LINE = re.compile(r"(^|[^:])(//[^\n]*)")
```

The script runs as a CI gate on every push. A new layer or a new permitted dependency is a one-line
change there, reviewed like any other.

## A boundary the gate moved

`model` declares WHAT was asked for; `num` computes it. The inherited graph put its iteration
region's convergence criterion and acceleration choice in the numerics layer and reached up for them,
which inverts the dependency — the layering gate rejected the port on the first run. The configuration
types (`ConvergenceMeasure`, `ConvergenceCriterion`, `AccelKind`, `AccelConfig`, and the
`fuse::Converged` named constructors) now live in `fuse/model/iteration.hpp`; the algorithms (the
`Accelerator` implementations) stay in `fuse/num`, depending on the model rather than the reverse.

## Two splits the merge forced

**`ir` may not ask the runtime what a component can do.** Upstream, the checkpoint rule both *derived*
which values an iteration region must carry and *verified* that the components present could carry
them — the second half including `runtime/component.hpp` from an `ir` source. Deriving the set is a
pure function of the coupling graph and is provable before anything runs; asking whether the
components can honour it is a property of the run. The derivation stays in `src/ir/checkpoint.cpp`;
`verify_rollback_support` and `verify_iteration_region` moved to `src/runtime/checkpoint_support.cpp`.
The layering gate is what caught it.

**Iteration configuration is model, its algorithms are `num`.** `ConvergenceCriterion` and the
accelerator settings are things a *graph* declares, so they live in `include/fuse/model/iteration.hpp`
and the compiler can read them without linking a solver. The algorithms that consume them stay above.


---
*Generated from [`docs/dev/layering.md`](https://github.com/vijaysm/fuse/blob/main/docs/dev/layering.md). Edit the repository, not the wiki.*
