# MyeLiN Runtime

The MyeLiN runtime is the host API for loading and executing a finished `.mln`
artifact.

The Runtime executes the artifact contract independently of whether the
application is a machine-learning model, a data pipeline, or another
heterogeneous workload.

## Create a session and load

```cpp
#include <mln/runtime/runtime.hpp>

Mln::Runtime runtime;
auto session = runtime.session();
session.load("build/app.mln");
```

A `Session` is move-only. Loading validates package metadata, parameters, and
artifact ABI/platform requirements, then initializes graph packages and
registers embedded modules according to `module_loading`. In eager mode the
Native and Wasm modules are registered during load; lazy mode defers their
registration until an invocation or hook needs them.

## Invoke from a host application

The callback interface is the public host-facing path:

```cpp
Mln::Buffer input(/* bytes */);

session.invoke(
    "application.generate",
    input,
    [](std::span<const std::uint8_t> bytes) {
        // Consume one emitted value.
    });
```

`session.invoke(input, callback)` selects the default public entrypoint. Use the
named overload when an artifact exposes more than one.

The callback is synchronous and the span is borrowed only for the duration of
the call. Copy it if the bytes must outlive the callback.

Typed invocation is also available for values supported by the Runtime and Native
serialization traits:

```cpp
session.invoke("application.classify", request, [](Result result) {
    // typed result
});
```

## Graph-facing invocation

orchestration and native integration can use the synchronous buffer forms:

```cpp
auto output = session.invoke("model.forward", std::move(input));
```

There are also vector forms for entrypoints with multiple buffers. These are
part of the orchestration-facing runtime contract, not a second deployment
mechanism.

!!! note "Two different name spaces"
    The two invocation forms above do not take the same string.

    | Caller | Name | Built from |
    |---|---|---|
    | Host application, `Session::invoke` | public entrypoint | `[entrypoint].package`, after dependency alias resolution |
    | orchestration, native provider | graph logical path | the module path, such as `model.forward` |

    A graph namespace qualifies physical compiler symbols. It does not become
    part of the logical path passed to `Session::invoke`.

## Session state

```cpp
auto state = session.state("cache", bytes);
state.write(source);
state.read(destination);
```

`Session::State` exposes a named buffer whose lifetime is tied to the loaded
session. A state can also be initialized from an existing `Buffer`.

```cpp
session.save_state("conversation.mlnstate");
session.restore_state("conversation.mlnstate");
```

Snapshots contain every named state, a format version, an artifact identity,
and a checksum covering the header and payload. Restore validates the complete
file and all loaded artifact identities before replacing live state. The
mechanism is algorithm-neutral; packages decide whether a state represents a
recurrence, cache, simulation field, filter history, or another value.

## Assets and emitted output

```cpp
auto tokenizer = session.asset("tokenizer.json");
session.emit(output);
```

`asset(name)` returns bytes packaged into the artifact. `emit(value, offset)`
publishes an output value to the current invocation's host callback.

## Ownership model

- Each `Runtime` owns its own physical execution infrastructure; separate
  Runtime instances do not share mutable execution state implicitly.
- A `Session` refers to one Runtime and owns its isolated set of loads,
  entrypoints, states, assets, and execution state.
- `Buffer` owns its bytes independently of both.
- `Session::State` is session-scoped persistent storage.

## Profiling

HAL-native profiling is configured in `myelin.toml`. `{capture}` is replaced
with a unique capture id, preventing concurrent sessions from sharing a file:

```toml
[runtime.profile]
output = "captures/run-{capture}.ireeprof"
device_timing = true
```

The legacy environment variables remain available for transition:

```bash
MLN_PROFILE_OUTPUT=run.ireeprof ./application
iree-profile summary run.ireeprof
```

The default capture requests portable queue, executable metadata, and memory
events. Vulkan and other drivers with device timestamp support can additionally
capture dispatch timing:

```bash
MLN_PROFILE_OUTPUT=run.ireeprof \
MLN_PROFILE_DEVICE_TIMING=1 \
./application
```

Runtime selection is also configured here. `variants` bounds the candidate
device combinations considered from the alternatives embedded in the artifact.
`variant_loading` controls whether those combinations are initialized on load
or as the scheduler first tries them:

```toml
[runtime]
scheduler = "throughput" # static, latency, throughput, or adaptive
variant_loading = "lazy" # lazy or eager
module_loading = "lazy" # lazy or eager for embedded Native/Wasm modules
max_concurrency = 2 # optional limit across top-level calls on this Runtime
memory = "8GiB"
parameter_cache = "2GiB"
parameter_trace = "parameters.jsonl"
parameter_prefetch = 2
parameter_mode = "resident"
variants = 8

[[runtime.parameter_policies]]
path = "model.layers.*.experts.*"
mode = "cached"

[backend.local]
device = "local"
ordinal = 0
threads = 8 # alternatively, choose logical CPU IDs explicitly
# cpu_ids = [4, 5, 6, 7]
```

External drivers declare and validate their own keys under `[backend.<name>]`.
For `backend.local`, `threads` sets the executor group count. `cpu_ids` instead
builds the task topology from the listed logical CPU IDs using the pinned IREE
task-topology API; it must be nonempty, contain unique nonnegative IDs, and
cannot be combined with `threads`. The operating system and task driver still
determine whether the requested affinity can be honored.
`variant_loading = "lazy"` initializes the first usable device combination at
load and materializes later combinations when the scheduler needs to measure
them. `"eager"` initializes all candidates during load. `variants` caps the
candidate product in either mode. Lazy initialization moves device creation and
the first allocation probe into the first calls that sample each candidate.
`Session.devices()` and `Session.routes()` report initialized candidates; a lazy
candidate appears there after its first materialization.
`memory` is a per-variant admission threshold derived from IREE HAL allocator
statistics, not a reservation or a total-process/system/GPU memory cap. It does
not account for memory that IREE's allocator statistics do not report. A
positive `runtime.memory` value is rejected when MyeLiN was built without IREE
statistics. Linux cgroup availability is used separately when admitting
resident mapped parameter pages during artifact load.
`module_loading = "lazy"` defers registration of embedded Native libraries and
Wasm module instantiation until a Native/Wasm entrypoint or Wasm hook needs
them. The `.mln` mapping stays alive for those modules. `"eager"` preserves
load-time registration and validation. Lazy mode reduces startup work but can
move module initialization errors and latency to the first call using a module.
`max_concurrency`, when set, bounds top-level invocations across sessions owned
by this Runtime. Calls beyond the limit wait for an active invocation to finish.
The default is unlimited; a Session still serializes its own invocations.
`parameter_mode` selects the default parameter residency at runtime:
`resident`, `streamed`, or `cached`. `parameter_policies` overrides that mode
for matching parameter paths and their descendants. `*` matches one
dot-separated path component; the most specific matching path wins, and the
last equally specific rule wins.
These controls override residency hints in older artifacts, so the same `.mln`
can use different memory strategies without recompilation.
`parameter_cache` is required when the effective mode is `cached`; it bounds
host ranges and MyeLiN discards least-recently-used clean ranges from the mapped
`.mln` at graph-scope boundaries. `streamed` ranges are discarded after use.
When `parameter_mode` is omitted, an artifact's encoded loading default is
used; artifacts without that metadata default to resident parameters.
Artifact admission accounts for the effective runtime mode and respects Linux
cgroup v2 memory limits.
When all loaded variants exceed `runtime.memory`, the runtime asks idle IREE VM
contexts to release cached device and parameter-provider resources, then checks
the budget again. This is a recovery attempt, not a hard memory reservation.
`parameter_trace` records graph-scope parameter accesses and cache evictions as
JSON Lines. It is opt-in and intended for Reflex replay and policy tuning; no
unbounded trace is collected when the option is absent.
`parameter_prefetch` bounds the number of upcoming nonresident ranges hinted to
the OS for paging, independent of whether they are streamed or cached. When
omitted, the runtime follows the artifact's per-parameter `prefetch` hints and
anticipates one marked range. An explicit zero disables read-ahead; a positive
value overrides the artifact hints.

Replay a trace against candidate LRU budgets with:

```bash
python -m myelin.trace parameters.jsonl --budgets 256 512 1024 2048
```

Support is a property of the selected IREE HAL driver. The Runtime reports an
error if a requested data family is unavailable instead of creating an empty
or misleading profile. In the pinned IREE revision, HAL-native CUDA profiling
is not implemented.

## See also

- [Artifacts](../guide/artifacts.md)
