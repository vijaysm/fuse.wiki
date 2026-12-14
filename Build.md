# Building FUSE

This page covers everything about getting FUSE built: the short path, the optional features, every
configure option, and what to do when a dependency is not where CMake expects it. If you only want a
working build, read [Quick build](#quick-build) and stop.

## Requirements

- CMake 3.24 or newer and a C++20 compiler. GCC and Clang (including Apple Clang) are used for
  development.
- A build tool (Ninja or Make) and Git.
- Python 3, for the repository's static checks and for building this documentation.

Everything else is either installed on your machine or built from a pinned version when you ask for
that ([below](#how-dependencies-are-resolved)).

## Quick build

```bash
git clone https://github.com/vijaysm/fuse.git
cd fuse

cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DFUSE_ALLOW_FETCH=ON
cmake --build build -j
ctest --test-dir build --output-on-failure -LE bench
```

`-DFUSE_ALLOW_FETCH=ON` builds a pinned copy of Kokkos, fmt, GoogleTest, ArborX and Eigen when they
are not installed, so a clean machine needs nothing else. The first configure downloads them from
GitHub and GitLab. Then run the smallest complete coupling:

```bash
./build/examples/fuse_example_mms_pair
./build/examples/fuse_example_mms_pair --dump
```

[Getting started](Getting-started) continues from here.

## Build configurations

FUSE builds as a ladder of configurations. Each rung adds one dependency family and unlocks one set
of capabilities, so you pay only for what you use and the smallest build compiles quickly.

| Configuration | Add | What it unlocks |
|---|---|---|
| **Base** (default) | C++20 compiler, Kokkos, and a linear-algebra backend (`builtin` or Eigen) | The whole compiler and scheduler, a complete single-process coupled run, copy transport, serial and native meshes, YAML input |
| **+ MPI** | `-DFUSE_ENABLE_MPI=ON` | Distributed transport, multi-rank runs, rank agreement, multi-executable coupling |
| **+ MOAB** | `-DFUSE_ENABLE_MOAB=ON` (requires MPI) | The MOAB mesh backend and conservative remap with TempestRemap |
| **+ PETSc** | `-DFUSE_ENABLE_PETSC=ON` | PETSc as a Newton solver substrate; PETSc is found through `pkg-config` |

MOAB needs MPI, and asking for MOAB without it is a configure error rather than a silent downgrade.
PETSc can be added to any build.

```bash
cmake -B build -DFUSE_ALLOW_FETCH=ON                                   # base
cmake -B build -DFUSE_ENABLE_MPI=ON                                    # + MPI
cmake -B build -DFUSE_ENABLE_MPI=ON -DFUSE_ENABLE_MOAB=ON              # + MOAB
```

The options below are independent of the ladder:

| Option | Default | Effect |
|---|---|---|
| `FUSE_ENABLE_LOWFIVE` | OFF | Transport by intercepted HDF5 calls ([LowFive: coupling through intercepted HDF5](Lowfive)) |
| `FUSE_ENABLE_HDF5` | OFF | Restart to disk ([Restart-to-disk](Restart)) |
| `FUSE_ENABLE_PYTHON` | OFF | The `pfuse` Python module, needs pybind11 ([Coupling from Python (`pfuse`)](Python)) |
| `FUSE_ENABLE_FORTRAN` | ON | The Fortran binding `ffuse` ([Coupling an existing Fortran code](Fortran)); turned off with a message when no Fortran compiler is found |
| `FUSE_ENABLE_TESTS` | ON | Build the test suite |
| `FUSE_ENABLE_PHYSICS_KIT` | ON | The optional finite-element component `fuse::physics_kit` ([physics-kit: finite-element building blocks](Physics-kit)); needs nothing beyond the base build |
| `FUSE_ENABLE_UNIVERSAL` | OFF | The tests that compare `dd`, `qd` and the posit types bit for bit with a stillwater-sc/universal checkout, named by `FUSE_UNIVERSAL_INCLUDE_DIR` (the `include/sw` directory) and compiled with `FUSE_UNIVERSAL_CXX` ([Working with field data](Field-pipeline#double-double-and-quad-double)) |
| `FUSE_ENABLE_EXCEPTIONS` | ON | OFF makes every refusal report and abort instead of throwing |
| `FUSE_ENABLE_CUSPARSE` | OFF | cuSOLVER/cuSPARSE sparse LU for the FSI and Gray-Scott examples; needs the Kokkos CUDA backend |
| `FUSE_LINALG_BACKEND` | `eigen` | `eigen` or `builtin` ([below](#choosing-the-linear-algebra-backend)) |
| `FUSE_FP_REPRODUCIBLE` | ON | `-ffp-contract=off` on every target ([below](#floating-point-reproducibility-vs-speed)) |
| `FUSE_ALLOW_FETCH` | OFF | Build a pinned copy of any base dependency that is not installed |
| `FUSE_FETCHED_KOKKOS_SHARED` | ON | Build a fetched Kokkos as shared libraries |
| `FUSE_FETCH_BUNDLED` | ON | Build a pinned copy of r3d, yaml-cpp or ArborX when one is not installed; OFF makes a missing one a configure error ([below](#how-dependencies-are-resolved)) |
| `FUSE_ENABLE_CONNECT_ACCEPT` | probed | Independently launched multi-executable mode ([below](#the-acceptconnect-launch-mode-is-probed)) |
| `FUSE_MPI_DYNAMIC_PROBE_RUNS`, `FUSE_MPI_DYNAMIC_PROBE_TIMEOUT` | 6, 20 | How hard that probe tries |
| `Kokkos_ENABLE_OPENMP`, `Kokkos_ENABLE_SERIAL`, ... | Kokkos' own | Execution spaces, when Kokkos is fetched; an installed Kokkos has already decided |

### Presets

`CMakePresets.json` expresses the ladder as presets: `tier0` (base), `tier0-release`,
`tier0-no-exceptions`, `tier0-release-fast`, `tier1` (+ MPI), `tier2` (+ MOAB), `tier3` (+ PETSc) and
`all`. Each of `tier1` to `tier3` includes the ones before it.

```bash
cmake --list-presets
cmake --preset tier0-release && cmake --build --preset tier0-release && ctest --preset tier0-release
cmake --preset tier1         && cmake --build --preset tier1         && ctest --preset tier1
```

The tracked presets hold no machine paths. Presets that need an installed Kokkos expect it under
`CMAKE_PREFIX_PATH`; they do not fetch. Either export `CMAKE_PREFIX_PATH` before running
`cmake --preset`, or keep your prefixes in a `CMakeUserPresets.json` next to `CMakePresets.json`.
Git ignores that file, and CMake reads it alongside the tracked one:

```json
{
  "version": 6,
  "configurePresets": [
    {
      "name": "my-tier2",
      "inherits": "tier2",
      "binaryDir": "${sourceDir}/build-my-tier2",
      "cacheVariables": {
        "CMAKE_PREFIX_PATH": "/opt/kokkos;/opt/mpich;/opt/moab",
        "MOAB_DIR": "/opt/moab/lib/cmake/MOAB",
        "FUSE_MOAB_MESHFILES": "/path/to/moab/MeshFiles/unittest"
      }
    }
  ],
  "buildPresets": [ { "name": "my-tier2", "configurePreset": "my-tier2" } ],
  "testPresets": [
    { "name": "my-tier2", "configurePreset": "my-tier2", "output": { "outputOnFailure": true } }
  ]
}
```

A Kokkos built with CUDA also needs `"environment": { "OMPI_CXX": "/opt/kokkos/bin/nvcc_wrapper" }`
(or `MPICH_CXX` for MPICH) in that preset, so that `mpicxx` compiles through `nvcc_wrapper`.

Two test presets, `tier0-quick` and `all-quick`, skip the slowest tests (see
[Running the tests](#running-the-tests)).

## Choosing the linear-algebra backend

FUSE needs a small, fixed set of dense and sparse operations: QR with column filtering (for
quasi-Newton acceleration), small least-squares solves, sparse matrix-vector products and batched
small solves. They sit behind one facade with two interchangeable backends.

`builtin`
: The library's own column-pivoted Householder QR with rank truncation. No dependency. It is also the
  reference the other backend is checked against, because the recorded iteration counts were produced
  with it.

`eigen`
: Eigen 3 as a second implementation. Host execution only. This is the default.

Neither backend's types appear in any FUSE public header, so your code never inherits the choice.

`-DFUSE_LINALG_BACKEND=builtin` configures and builds the whole library. Examples and tests that use
Eigen's sparse and dense direct factorisations directly (the Schur-complement solver, and the
Gray-Scott, Brusselator and FSI examples) need `eigen` and are left out of a `builtin` build; the
configure step prints which ones it skipped. `SchurSlabSolver::factor()` refuses with
`E-LINALG-SCHUR-BACKEND` under `builtin`, because there is no built-in direct factorisation.

## Floating-point reproducibility vs. speed

`a*b + c` can be rounded once, as one fused multiply-add instruction, or twice. Compilers choose the
once-rounded form by default at every optimisation level, and an optimising build's vectoriser then
mixes fused and unfused rounding inside one loop. The same source can therefore give slightly
different bits in Debug and Release. `FUSE_FP_REPRODUCIBLE` replaces that accident with a build-wide
choice:

`ON` (default)
: `-ffp-contract=off` for every C, C++ and Fortran target in every build type. Release reproduces
  Debug's bits. The cost is slower per-operation arithmetic and, for an ill-conditioned iterative
  method, occasionally one more iteration or a convergence check that lands on the other side of its
  tolerance.

`OFF`
: The compiler's own contraction policy, normally faster. The few tests that compare bits exactly
  then check a derived forward-error bound instead.

Neither is right for every use. Choose `ON` when you must reproduce a reference result bit for bit
and `OFF` when throughput matters more.

```bash
cmake --preset tier0-release        # FUSE_FP_REPRODUCIBLE=ON
cmake --preset tier0-release-fast   # FUSE_FP_REPRODUCIBLE=OFF
```

A CUDA device build has the equivalent choice in `nvcc`'s `-fmad=false`, which this option does not
set. It governs the host compilers only.

## How dependencies are resolved

**What is installed is what is used.** Every dependency is looked up with `find_package` against
`CMAKE_PREFIX_PATH`. A missing one is a configure error that names what to install, unless you pass
`-DFUSE_ALLOW_FETCH=ON`. Nothing is downloaded silently, because the libraries on an HPC machine are
built for that machine and a generic fetched copy would quietly replace them, so any timing taken
afterwards would measure the wrong library.

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH="/opt/kokkos;/opt/hdf5"     # installed prefixes
cmake -S . -B build -DFUSE_ALLOW_FETCH=ON                           # fetch what is missing
```

Dependency pins, used when something is fetched:

```cmake
set(FUSE_FMT_TAG        "11.0.2")
# r3d: exact clipping of simplices and analytic moments (Powell & Abel 2015,
# LA-UR-15-26964). It is the supermesh kernel for the ALWAYS-AVAILABLE
# conservative path, so like yaml-cpp it is fetched by default rather than
# required from a prefix: it carries no MPI, no index-size choice and no tuned
# kernels, so a pinned build replaces nothing machine-specific. An installed
# copy is still found first. Its licence is a LANL public notice that must be
# reproduced -- see THIRD-PARTY-NOTICES.md.
set(FUSE_R3D_TAG "58dfbfb2fd2a89e36e3c7ceb5ca6aef3f9c4c4e6" CACHE STRING "r3d commit")
set(FUSE_YAMLCPP_TAG     "0.8.0")
set(FUSE_GTEST_TAG       "v1.15.2")   # git tag; the find_package version below is the same number without the v
set(FUSE_GTEST_VERSION   "1.15.2")
set(FUSE_KOKKOS_TAG     "5.1.0")
set(FUSE_EIGEN_TAG      "3.4.0")
# ArborX: the scalable BVH tree and point-cloud interpolants fuse::search
# wraps (docs/dev/search.md) -- required at every tier, like Kokkos and fmt,
# once Kokkos is (Kokkos is required unconditionally, so ArborX riding on it
# costs nothing new). Unlike yaml-cpp/r3d just above, ArborX is NOT one of the
# two always-fetched exceptions: it follows the ordinary "found first, ON
# ALLOW_FETCH build the pinned copy, OFF with none installed is a configure
# error" policy every other required Tier 0 dependency does, via its own
# fuse_resolve_arborx() below rather than the generic fuse_require() (it needs
# CACHE variables set BEFORE the fetch, the same reason r3d/yaml-cpp have
# their own macros instead of using fuse_require()).
set(FUSE_ARBORX_VERSION "2.1")
# Pinned by COMMIT, not just the tag, so a tag that moves upstream cannot
# silently change what a fetch build compiles. This is the exact commit v2.1
# resolves to, and is proven here against Kokkos 5.1.0
# (UPSTREAMS.lock's [arborx] entry, docs/dev/search.md).
set(FUSE_ARBORX_COMMIT  "8f89be60bc3797670b9be8843da7dcdbc5f2333f")

# ------------------------------------------------- options
# Declared BEFORE any FetchContent_Declare that consults them: on a fresh cache
# an option read ahead of its declaration is empty, so a declaration guarded by
# it is silently skipped and resolution later fails with 'no content details'.
option(FUSE_ENABLE_MPI     "Tier 1: MPI transport, CommGraph, epochs across ranks" OFF)
option(FUSE_ENABLE_MOAB    "Tier 2: MOAB mesh backend, Intx2Mesh, TempestRemap"    OFF)
option(FUSE_ENABLE_PETSC   "Tier 3: PETSc solver plugin (optional for physics-kit)"   OFF)
option(FUSE_ENABLE_LOWFIVE "HDF5-VOL interception transport"                        OFF)
# Restart (docs/dev/restart.md). Plain HDF5 I/O for restart-to-
# disk and the XDMF sidecar -- never LowFive's VOL property list, so a restart
# file genuinely reaches disk (docs/user/lowfive.md: LowFive's own interception
# is in-memory only). Shares find_package(HDF5) and its resolved target with
# FUSE_ENABLE_LOWFIVE below (one call, hoisted to run for EITHER option) so
# the two can never resolve to two different HDF5 images when both are ON --
# the two-HDF5-image hazard the probe below guards against therefore does not
# gain a new case from this option: restart's own
# HDF5 usage IS LowFive's own HDF5 target by construction, not a second one.
option(FUSE_ENABLE_HDF5    "Restart-to-disk writer/reader (plain HDF5, never LowFive's VOL)" OFF)
# Not a tier: touches only the two examples' sparse direct solves
# (examples/common/sparse_solve_backend.hpp), never the library. Needs the
# Kokkos CUDA backend (checked where Kokkos is resolved, below).
option(FUSE_ENABLE_CUSPARSE "cuSOLVER/cuSPARSE device sparse LU for the FSI and Gray-Scott examples" OFF)
option(FUSE_ENABLE_PYTHON  "pybind11 module"                                        OFF)
option(FUSE_ENABLE_FORTRAN "Build the Fortran participant binding ffuse (needs a Fortran compiler)" ON)
option(FUSE_ENABLE_TESTS   "Build the test suite"                                   ON)
# physics-kit (docs/dev/physics-kit.md), the optional finite-element
# component. Default ON, unlike FUSE_ENABLE_PYTHON/FORTRAN just above:
# those add a real third-party dependency (pybind11, a Fortran compiler)
# this option does not -- physics-kit links only fuse::runtime,
# fuse::backend, fuse::num and fuse::linalg (physics-kit/CMakeLists.txt),
# every one of them already required at tier 0, so there is nothing tier-0
# would lose by building it by default. FUSE_ENABLE_PETSC, several lines
# above, is unaffected either way: physics-kit reads the resulting
# FUSE_HAVE_PETSC define (fuse/base/config.hpp) but adds no PETSc
# find_package of its own and needs no option to gate that reading.
option(FUSE_ENABLE_PHYSICS_KIT "physics-kit: the optional finite-element component (tier 0; PETSc optional)" ON)
# OFF turns every FUSE_THROW/ASSERT/REFUSE into report-then-abort after the same
# on-error policy has run; the types and call sites are unconditional either way.
option(FUSE_ENABLE_EXCEPTIONS "Throw C++ exceptions on errors (OFF = report and abort)" ON)

# FUSE_FP_REPRODUCIBLE (default ON) lives NEXT TO this
# block in spirit but is declared in cmake/FuseFpPolicy.cmake and
# include()'d from CMakeLists.txt BEFORE this file, for the same ordering
# reason FUSE_ENABLE_FORTRAN is declared early there: FuseFpPolicy.cmake's
# Fortran half must run before FuseFortran.cmake's add_subdirectory(fortran),
# which itself runs before this file is included. Not redeclared here --
# see cmake/FuseFpPolicy.cmake for the option, its two apply functions, and
# the full rationale.

# The linalg facade's dense least-squares backend. `builtin` is the coupler's own
# column-pivoted Householder QR with rank truncation and needs nothing; `eigen`
# is a second opinion from a widely used implementation. `builtin` is also the
# oracle the other is checked against, because the recorded iteration counts
# were produced with it.
set(FUSE_LINALG_BACKEND "eigen" CACHE STRING "builtin | eigen")
set_property(CACHE FUSE_LINALG_BACKEND PROPERTY STRINGS builtin eigen)
# A value with no implementation is a configuration error, not a silent
# downgrade: the backends differ in the last bits, an accelerated iteration's
# path depends on those bits, and a run whose reported backend is not the one
# that ran cannot be reproduced from its report.
if(NOT FUSE_LINALG_BACKEND MATCHES "^(builtin|eigen)$")
  message(FATAL_ERROR
    "FUSE_LINALG_BACKEND='${FUSE_LINALG_BACKEND}' has no implementation. "
    "Valid values: builtin (the coupler's own column-pivoted Householder QR, "
    "no dependency) or eigen. A KokkosKernels backend is not available: it has "
    "no column-pivoted QR with rank truncation in the form the quasi-Newton "
    "solve needs.")
endif()

# A tier is a prefix: enabling a higher one without its predecessors is a
# configuration error, never a silent downgrade (docs/user/build.md).
if(FUSE_ENABLE_MOAB AND NOT FUSE_ENABLE_MPI)
  message(FATAL_ERROR "FUSE_ENABLE_MOAB (tier 2) requires FUSE_ENABLE_MPI (tier 1)")
endif()
# FUSE_ENABLE_PETSC does not require FUSE_ENABLE_MOAB. The tier-3 "PETSc AND
# MOAB" bundle this gate used to
# enforce was built for a PETSc+MOAB PHYSICS KIT (a mesh-aware solver
# integration) -- the PETSc SOLVER PLUGIN behind the Newton seam
# (fuse-coupler-petsc,
# src/petsc/) needs neither MOAB nor a mesh at all: it is a
# fuse::LinearizationToken (MATMFFD) and a SNES driver over
# Runner::region_fixed_point_residual()'s plain double arrays, found via
# pkg-config alone (the `if(FUSE_ENABLE_PETSC)` block below, pkg_check_
# modules(PETSc)). A tier-0 build (FUSE_ENABLE_MPI=OFF, hence FUSE_ENABLE_
# MOAB=OFF too, since MOAB itself requires MPI two lines above) can
# therefore carry PETSc alone. OBSERVED from /opt/petsc/download-moab's
# own PETSc.pc: its Libs.private names -lmpi from /opt/mpich (PETSc
# itself was configured with MPI), so a tier-0 fuse-coupler-petsc target
# still links libmpi transitively through PkgConfig::PETSc even with
# FUSE_HAVE_MPI=0. Whether PetscInitialize() then calls MPI_Init() itself
# in that case is TO BE MEASURED by test/petsc/init_test.cpp -- see that
# file for the transition actually observed.
# A future MOAB-aware PETSc integration, if one is built, re-adds its OWN
# FUSE_ENABLE_MOAB requirement at that point rather than this
# unconditional one.

```

Every configure writes `fuse-resolved-dependencies.txt` into the build directory, recording for each
dependency whether it was found (with version and location) or fetched. Keep it with any result you
publish: a build that cannot say which versions it used cannot reproduce its own output.

r3d, yaml-cpp and ArborX are fetched at pinned versions when they are not installed, whatever
`FUSE_ALLOW_FETCH` says (an installed copy is still found first). None of them carries
machine-specific tuning, and yaml-cpp is linked privately, so it never reaches your include path. A
distribution or offline build that must not reach the network passes `-DFUSE_FETCH_BUNDLED=OFF`;
then a missing one is a configure error that names it. MOAB and PETSc are found only, never fetched:
they are large builds whose index size, debug or optimised mode and MPI must match the rest of your
stack.

### Two Kokkos installs on one machine

If a second Kokkos lives elsewhere on the search path, its headers can shadow the one FUSE chose, and
a header set that declares a backend the linked library lacks fails to compile or, worse, compiles
against the wrong configuration. FUSE puts the chosen Kokkos include directory first, and a test
(`Config.KokkosHeadersMatchTheResolvedLibrary`) compares the header version with the one CMake
resolved, so a mix-up fails a test instead of producing a mystery.

### When a dependency's own configuration is stale

A library installed from source records the link line of the toolchain that built it. MOAB's
`MOABConfig.cmake` carries the gfortran runtime directory of *its* gcc; upgrade gcc and that
directory is gone, and the failure would otherwise appear as `ld: library 'emutls_w' not found` after
a full build. FUSE checks every `-L` and `-rpath` directory in that configuration at configure time
and rejects it, naming the missing directories. The fix is to rebuild MOAB (and PETSc, whose `.pc`
file carries the same link line) with the current compiler.

### The accept/connect launch mode is probed

A coupling split across separately started programs ([Coupling across separately built executables](Multiple-executables)) can join them with
MPI's `MPI_Open_port` / `MPI_Comm_accept` / `MPI_Comm_connect`. Some MPI builds cannot do that
reliably, so with `FUSE_ENABLE_MPI=ON` the configure step runs `tools/probe-mpi-dynamic.sh`: it
compiles a small program and launches it as two separate jobs, one accepting and one connecting, for
every rank layout the accept-mode tests use, several times each. The result sets
`FUSE_ENABLE_CONNECT_ACCEPT`, which you can override:

```bash
cmake -S . -B build -DFUSE_ENABLE_MPI=ON -DFUSE_ENABLE_CONNECT_ACCEPT=OFF
cmake -S . -B build -DFUSE_ENABLE_MPI=ON -DFUSE_MPI_DYNAMIC_PROBE_RUNS=3 -DFUSE_MPI_DYNAMIC_PROBE_TIMEOUT=30
```

- A layout that did not pass every run still registers its accept-mode tests, but disabled and
  labelled `accept-unreliable-on-this-mpi`. Run them anyway with
  `ctest --test-dir build -L accept-unreliable-on-this-mpi`.
- If the probe fails even at one rank per side, no accept-mode test is registered, and a component
  launched in `Connect` mode is refused with `E-CONNECT-ACCEPT-UNAVAILABLE` rather than aborting
  inside MPI. Use the MPMD launch mode, or an MPI that supports it.
- If the probe cannot run at all (typically a login node where `mpiexec` needs an allocation), the
  mode stays enabled and every test reports for itself.

See [Coupling across separately built executables](Multiple-executables#which-mpi-this-depends-on) for the specific MPI builds measured so
far, including one (Cray MPICH on a Slingshot interconnect) where `MPI_Comm_accept` segfaults
outright rather than merely hanging -- the probe above catches that too, the same way.

The launcher-style MPMD mode needs only `MPI_APPNUM`, which every MPI provides, and is never gated by
this probe.

## Running the tests

```bash
ctest --test-dir build --output-on-failure            # everything registered
ctest --test-dir build -LE "slow|bench"               # skip the slowest tests and the benchmarks
ctest --test-dir build -L example                     # the example programs
ctest --test-dir build -R mms_pair                    # by name
```

Tests carry labels, so you can select a group:

| Label | Selects |
|---|---|
| `example` | The example programs and their `--dump` and thread-count legs |
| `omp` | Each test at one OpenMP thread and at every core, compared for identical results |
| `slow` | Tests that take more than about ten seconds; a full run still includes them |
| `mpi`, `parallel` | Multi-rank tests, run under `mpiexec` at several rank counts |
| `moab`, `lowfive` | Tests that need that dependency |
| `throws` | Tests that assert an exception is raised; excluded when `FUSE_ENABLE_EXCEPTIONS=OFF` |
| `install` | `install.consumer_find_package`, below |
| `bench` | Benchmarks |
| `device` | The device-space twin of each runner test, present only with a device Kokkos backend |
| `<layer>` | One layer's tests, for example `schedule` or `backend` |

Without exceptions, run `ctest -LE "throws|bench"`.

## Using FUSE from your own project

Install it and find the package. Every layer is an imported target under `fuse::`.

```bash
cmake --install build --prefix /path/to/prefix
```

```cmake
find_package(fuse-coupler CONFIG REQUIRED)
add_executable(my_coupling main.cpp)
target_link_libraries(my_coupling PRIVATE fuse::runtime fuse::backend)
```

Link only the layers you use: `fuse::model` to describe a coupling, `fuse::runtime` to run one,
`fuse::backend` for meshes and remap, `fuse::abi` for the C interface.

> **Note**
>
> `fuse::restart_io` ([Restart-to-disk](Restart)) is not currently among the targets `install(EXPORT)`s
> (`src/CMakeLists.txt`'s `FUSE_INSTALL_TARGETS` list): restart-to-disk is reachable from the build
> tree, but `find_package(fuse-coupler CONFIG REQUIRED)` against an installed prefix does not expose
> it. A consumer that needs restart-to-disk currently has to build against FUSE's own build tree
> rather than an install.

The optional physics-kit
component ([physics-kit: finite-element building blocks](Physics-kit)) is requested by name, `find_package(fuse-coupler CONFIG REQUIRED COMPONENTS physics_kit)`,
and linked as `fuse::physics_kit`; the request fails at configure time against an install built with
`FUSE_ENABLE_PHYSICS_KIT=OFF`. Your project must find the same
Kokkos and fmt that FUSE was built against; the package configuration does this for you when both
ship a CMake config. MPI and MOAB are required by a consumer only when FUSE was built with them, and a
consumer of a MOAB build needs MOAB at the same path.

### The install smoke test forwards this build's own compilers

`ctest --test-dir build -L install` (one row, `install.consumer_find_package`,
`test/install_consumer/run-smoke-test.cmake`) installs the build into a scratch prefix, then
configures and builds a second, independent CMake project against it with `find_package(fuse-coupler
CONFIG REQUIRED)`, the same way your own project would. This is the check that the installed package
is actually consumable, not just that the library itself compiled.

That nested configure must use the identical C, C++ and (when enabled) Fortran compiler this build
used, not whatever `cmake` would pick by default for the invoking shell: on a machine where the
default `c++` predates C++20 (for example a Cray system's `/usr/bin/c++`, GCC 7.5, when the real
build used the vendor `CC` wrapper), an unforwarded nested configure fails the consumer's
`cxx_std_20` requirement even though the installed package it is linking against is fine. The test
forwards `CMAKE_C_COMPILER`/`CMAKE_CXX_COMPILER` (and `CMAKE_Fortran_COMPILER`, only when this
configure actually enabled Fortran) to the nested configure the same way it already forwards
`CMAKE_PREFIX_PATH`, so the smoke test always exercises this build's own toolchain.

## See also

- [Getting started](Getting-started): from clone to a running coupling.
- [Power-user guide](Power-users): choosing build options for performance and scale.
- [Troubleshooting](Troubleshooting): configure and run-time problems.


---
*Generated from [`docs/user/build.md`](https://github.com/vijaysm/fuse/blob/main/docs/user/build.md). Edit the repository, not the wiki.*
