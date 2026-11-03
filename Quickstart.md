# Quickstart

A complete coupling of two components that run at different time steps and exchange one field,
walked through stage by stage. The code on this page is pulled from `examples/mms_pair/`, which
`ctest` runs on every build, so it compiles and runs as shown. Run it first
([Getting started](Getting-started)) and then read this page with the source open.

Every FUSE program goes through the same five stages:

1. **Describe** the coupling as a `fuse::CouplingGraph`.
2. **Load** the meshes the graph names into a backend.
3. **Compile**: check the graph, then lower it to a dataflow graph.
4. **Schedule**: turn the dataflow graph into a fixed instruction order.
5. **Run**: register each component's storage, initialise, advance.

## Includes, linking and Kokkos

```cpp
#include <Kokkos_Core.hpp>
#include <fuse/base/error.hpp>
#include <fuse/ir/dump.hpp>
#include <fuse/ir/lowering.hpp>
#include <fuse/backend/serial_backend.hpp>
#include <fuse/runtime/runner.hpp>
```

```cmake
find_package(fuse-coupler CONFIG REQUIRED)
target_link_libraries(my_coupling PRIVATE fuse::runtime fuse::backend)
```

The coupling hot loop runs on Kokkos, so initialise it before touching a `Runner` and keep the guard
alive for the whole program:

```cpp
int main(int argc, char** argv) {
  fuse::initialize();                              // first: reads FUSE_ON_ERROR and friends
  Kokkos::ScopeGuard kokkos_guard(argc, argv);
  // ...
}
```

`fuse::initialize()` makes the error-policy environment variables take effect
(`FUSE_ON_ERROR=debugger` stops in a debugger at the first thrown error, for example). Every
shipped example calls it first; do the same in your own `main()`
([Environment variables and runtime configuration](Environment#error-policy-variables)).

## 1. Describe the coupling

```cpp
fuse::CouplingGraph build_graph(std::size_t cells) {
  fuse::CouplingGraph g;
  const auto m_left = g.add_mesh(fuse::MeshDecl{
      .name = "left_mesh",
      .source = "generated:line:" + std::to_string(cells)});
  const auto m_right = g.add_mesh(fuse::MeshDecl{
      .name = "right_mesh",
      .source = "generated:line:" + std::to_string(cells)});
  const auto r_left = g.add_region(fuse::Region{
      .name = "left", .mesh = m_left, .dimension = 1});
  const auto r_right = g.add_region(fuse::Region{
      .name = "right", .mesh = m_right, .dimension = 1});

  const auto left = g.add_component(fuse::ComponentDecl{
      .name = "left", .ranks = {0, 1},
      .interval = fuse::Rational{1, kPeriodDen * kSubsteps}});
  const auto right = g.add_component(fuse::ComponentDecl{
      .name = "right", .ranks = {1, 1},
      .interval = fuse::Rational{1, kPeriodDen}});

  // Conservation::Extensive is what makes compilation into the dataflow graph emit the Constrain
  // operator; without it the printed check count is zero and says nothing.
  const auto t_out = g.add_field(left, fuse::FieldSpec{
      .name = "T", .region = r_left, .units = fuse::units::kKelvin,
      .conservation = fuse::Conservation::Extensive,
      .intent = fuse::Intent::Provides});
  const auto t_in = g.add_field(right, fuse::FieldSpec{
      .name = "T_bc", .region = r_right, .units = fuse::units::kKelvin,
      .conservation = fuse::Conservation::Extensive,
      .intent = fuse::Intent::Requires});

  const auto ch = g.add_channel("T_link", t_out, t_in);
  // validate() requires a channel into an Extensive field to declare that
  // its transfer conserves the field (E-CONN-CONSERVATION); between these
  // two coincident meshes the remap is the identity, which does.
  g.channel(ch).accumulate(fuse::AccumOp::Mean).conservative();
  return g;
```

What this declares:

- Two meshes, each a generated 64-cell line, and a region on each (`.dimension = 1` means cells of a
  line).
- Two components. `left` takes steps of 1/4000 and runs on rank 0 (`.ranks = {0, 1}` is
  *first rank, count*). `right` takes steps of 1/1000 and runs on rank 1. Steps are
  `fuse::Rational`, an exact fraction.
- One field on each side: `left` *provides* `T`, `right` *requires* `T_bc`. Both are in kelvin, so no
  unit conversion is inserted.
- One channel linking them, with `Mean` as its time treatment: `right` receives the mean of `left`'s
  four sub-steps. `.conservative()` declares that the transfer conserves the field, which
  `validate()` requires of a channel into an `Extensive` field.
- `Conservation::Extensive` on both fields. That is what makes FUSE add a conservation check to the
  transfer. Without it the check would not exist and the example's "conservation checks" line would
  read zero.

Every `add_*` call takes a designated-initialiser struct and returns an id. `g.channel(ch)` returns a
builder you chain; none of those calls can fail. To catch defects early, check the whole graph before
compiling. `lower()` does not call `validate()` for you, so call it yourself:

```cpp
#include <fuse/model/validate.hpp>

if (fuse::Diagnostics d = fuse::validate(graph); d.has_errors()) {
  std::cerr << d.to_string();      // every defect, in a deterministic order
  return 1;
}
```

> **Note**
>
> `mms_pair` calls it before `lower()`, and its graph passes cleanly. Yours should too: a channel
> into an `Extensive` field must declare `.conservative()` (otherwise `E-CONN-CONSERVATION`), or the
> fields should be `Intensive` if the transfer need not conserve. [Building a coupling graph in code](Graph-programming) lists every
> validation code and its fix.

## 2. Write the components

A component implements `fuse::Component`. This is `left`'s heat solver, `HeatComponent`, from
`examples/mms_pair/heat_component.hpp`:

```cpp
  fuse::Result<void> register_fields(fuse::FieldRegistry& reg,
                                     const fuse::CouplingGraph& g) override {
    const auto cid = g.find_component(name_);
    if (!cid.has_value()) {
      return fuse::Failure{"E-EX-COMP", "component '" + name_ + "' not in graph"};
    }
    for (const fuse::FieldId f : g.component(*cid).fields) {
      double* base = g.field(f).intent == fuse::Intent::Requires
                         ? incoming_.data()
                         : t_.data();
      const std::size_t count = g.field(f).intent == fuse::Intent::Requires
                                    ? incoming_.size()
                                    : t_.size();
      auto r = reg.bind(f, fuse::FieldRef{base,
                                          fuse::Layout{.stride = 1,
                                                       .count = count},
                                          fuse::MemorySpace::Host});
      if (!r.ok()) return r;
    }
    return fuse::Result<void>::success();
  }

  fuse::Result<void> advance(const fuse::StepContext& ctx) override {
    const double dt = ctx.dt().to_double();
    const double r = alpha_ * dt / (dx_ * dx_);
    // Checked with a Result, not an assert: -DNDEBUG deletes an assert and an
    // unstable explicit Euler does not crash, it produces growing garbage.
    if (r > 0.5) {
      return fuse::Failure{"E-EX-CFL",
                         "explicit Euler needs alpha*dt/dx^2 <= 1/2, got " +
                             std::to_string(r)};
    }
    const std::size_t n = t_.size();
    for (std::size_t i = 0; i < n; ++i) {
      const double left  = (i == 0) ? -t_[0] : t_[i - 1];          // T(0) = 0
      const double right = (i + 1 == n) ? -t_[n - 1] : t_[i + 1];  // T(1) = 0
      scratch_[i] = t_[i] + r * (left - 2.0 * t_[i] + right);
    }
    std::copy(scratch_.begin(), scratch_.end(), t_.begin());  // never swap()
    time_ = ctx.t_end.to_double();
    return fuse::Result<void>::success();
  }

```

Three rules matter, and the interface comments in `fuse/runtime/component.hpp` spell them out:

- **Register storage once and write in place.** FUSE keeps the address `register_fields()` resolved.
  This component therefore writes the new level into a scratch buffer and copies it back
  element by element. Swapping two vectors would leave FUSE reading the old buffer with no error.
- **Bind only the right arrays.** A `Provides` field points at the state array. A `Requires` field
  points at a separate buffer, because FUSE overwrites it at every exchange.
- **Return a `Result`, do not `assert`.** The solver above refuses a time step that would be
  unstable. In a Release build an `assert` would vanish and an unstable scheme would produce growing
  numbers without complaint.

Components inside an iteration region must also implement `save_state()` and `restore_state()` so a
rejected iteration can be re-run. `save_state()` and `capabilities()` are shown in the same file.

## 3. Load, compile and schedule

```cpp
  fuse::SerialMeshBackend backend;
  for (std::uint32_t i = 0; i < graph.mesh_count(); ++i) {
    const auto r = backend.load(graph.mesh(fuse::MeshId{i}));
    if (!r.ok()) {
      std::cerr << "mesh load failed: " << r.error().message << "\n";
      return 1;
    }
  }

  // Validate before lowering (docs/user/quickstart.md): every defect at
  // once, in the terms of the rule that was broken.
  if (const auto d = fuse::validate(graph); d.has_errors()) {
    std::cerr << d.to_string();
    return 1;
  }
  const auto lowered = lower(graph);
  if (!lowered.ok()) {
    std::cerr << lowered.diags.to_string();
    return 1;
  }

  const fuse::ClockSet clocks{graph};
  auto sched = schedule(graph, lowered.dag, clocks,
                        fuse::make_region_sizes(graph, lowered.dag, backend));
  if (!sched.ok()) {
    std::cerr << sched.diags.to_string();
    return 1;
  }

```

The block validates the graph first, then `lower()` returns a `LoweringResult`: `.dag` is the dataflow graph and `.diags` carries any errors.
`schedule()` returns the instruction stream in `.plan`, or errors in `.diags`. It refuses a coupling
it cannot prove free of deadlock, naming the cycle.

### Seeing what the compiler did

`fuse::dump_text(lowered.dag)` prints the dataflow graph and `sched.plan.to_string()` prints the
compiled schedule, with every operator FUSE inserted that you did not write: unit conversions, time
interpolation, remap, transport, rank agreement and conservation checks. This is the first thing to
read when a coupling behaves unexpectedly, because it is what actually runs. In `mms_pair` it is the
`--dump` flag ([Getting started](Getting-started#3-look-at-what-fuse-built)).

## 4. Run

```cpp
  fuse::ComponentSet components;
  auto left = std::make_unique<mms::HeatComponent>("left", kCells, kAlpha);
  auto right = std::make_unique<mms::RelaxComponent>(
      "right", kCells, kKappa, mms::kPi * mms::kPi * kAlpha);
  mms::HeatComponent*  left_ptr = left.get();
  mms::RelaxComponent* right_ptr = right.get();
  components.add(std::move(left));
  components.add(std::move(right));

  fuse::FieldRegistry registry;
  for (auto& c : components) {
    const auto r = c.register_fields(registry, graph);
    if (!r.ok()) {
      std::cerr << "register_fields failed: " << r.error().message << "\n";
      return 1;
    }
  }

  fuse::Runner runner{graph, lowered.dag, sched.plan, backend};
  if (const auto r = runner.initialize(components, registry); !r.ok()) {
    std::cerr << "initialize failed: " << r.error().message << "\n";
    return 1;
  }
  if (const auto r = runner.run(components, kPeriods); !r.ok()) {
    std::cerr << "run failed: " << r.error().message << "\n";
    return 1;
  }

```

`ComponentSet` owns the component objects. Each one binds its arrays into the `FieldRegistry`.
`Runner::initialize()` resolves everything it needs once (remap weights, transport plans, buffers),
so `run()` allocates nothing in its step loop. `runner.stats()` then reports the number of periods,
instructions executed, and the conservation checks and violations.

## Four things the example does not say aloud

**Time is exact.** `fuse::Rational{1, 4000}` is a fraction. Intervals, windows and every instruction
in the plan use exact arithmetic, so the schedule is still in step after ten million steps and the
deadlock proof runs on exact values ([Concepts](Concepts#time)).

**Rank sets are explicit and may be disjoint.** `left` runs on rank 0 and `right` on rank 1, so under
two MPI ranks they execute concurrently instead of taking turns. In a single process the same graph
runs unchanged ([Where a component runs](Placement)).

**`validate()` reports everything.** A graph with several unrelated defects yields several
diagnostics in one call ([The fluent API and its rules](Fluent-api#diagnostics-accumulate)).

**Compiling is a pipeline with an inspectable middle.** The dataflow graph and the plan are plain
data you can print, diff and keep as a golden file.

## Where next

- [mms_pair: explicit coupling, verified against a manufactured solution](Mms-pair): this example in full, with its problem statement, expected output and checks.
- [Building a coupling graph in code](Graph-programming): every declaration and treatment; [Writing a component](Component-interface): the full
  component contract; [Writing a driver: command line, YAML and configuration](Drivers): turning this into an executable you control.
- [Cookbook](Cookbook): recipes for iteration, remapping, windows, restart and more.
- [dn_heat: implicit coupling, Dirichlet-Neumann, iterated to a fixed point](Dn-heat): the same pipeline with an iteration region and an accelerator.
- [Concepts](Concepts): the model behind the five stages.


---
*Generated from [`docs/user/quickstart.md`](https://github.com/vijaysm/fuse/blob/main/docs/user/quickstart.md). Edit the repository, not the wiki.*
