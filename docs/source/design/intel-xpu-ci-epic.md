---
orphan: true
---

# Intel XPU CI integration plan

## Status and scope

This is a proposed CI design, not an implemented workflow. The repository
assessment is based on `main@e648c15f` on October 28, 2026.

The platform, TENT transport, Store staging, same-node IPC/P2P, direct RDMA,
file I/O, and native EP implementations already exist. The early dependencies
in [the XPU roadmap](https://github.com/kvcache-ai/Mooncake/issues/4031) are
therefore not prerequisites for starting CI.

Initial hardware is Intel Arc Pro B50 with 16 GB of memory per GPU. This plan covers
single-node operation, TCP host staging, local device copies, IPC/P2P, Store,
and native EP. No RDMA hardware is available: direct RDMA and cross-node
coverage are explicitly out of scope. XPU GDS also remains outside the default
suite until its compatible library and file system are provisioned.

## Guiding principle

Maximize focused C++ and Python unit tests, add lightweight component integration
tests at real subsystem boundaries, and keep application E2E tests minimal.

**When an application E2E test exposes a defect, add a focused C++ or Python
regression test at the lowest practical layer. Do not rely only on another
expensive application scenario to prevent recurrence.**

C++ versus Python describes the implementation language, not the test level.
Store round trips and multi-process EP correctness checks are component
integration tests even when they do not load a model.

## Lessons from existing accelerator CI

| Platform | Existing approach | What XPU should reuse |
|---|---|---|
| ROCm | Hosted wheel builds; a dedicated hardware job consumes artifacts and runs an application suite on a fixed allocation | Build/hardware separation, pinned images, host-owned device profiles, resource locks, cleanup checks |
| Ascend | Build and hardware tests share a self-hosted job | Explicit runtime setup, but not hardware occupancy during compilation |
| Hygon | Separate build, TE, and Store jobs with sequential dependencies and a strict gate | Artifact handoff, stage-specific results, failure on unexpectedly skipped required jobs |

ROCm has its own C++ tests and a Python HIP transfer test, but its current
dedicated CI does not execute those tests. Its hardware CI primarily runs
SGLang/vLLM application tests. XPU should not copy this coverage gap.

ROCm does distinguish device requirements: its profile selects a fixed
`core-4gpu` allocation, while application scripts specify tensor parallelism and
device indices. The suite reserves that allocation and runs cases sequentially;
it does not dynamically return unused GPUs to other jobs. XPU can start with
the same coarse allocation model; separate pools are a later throughput option,
not an initial requirement.

## Test inventory and planned placement

Existing TENT tests are registered in
[the test CMake configuration](../../../mooncake-transfer-engine/tent/tests/CMakeLists.txt).
They are not yet wired to an XPU Actions workflow.

In the table, GPU count describes the case's device requirement, not scheduler
allocation. Under Proposal 1, every hardware job reserves one full two-GPU runner,
including phases that use only one GPU. Core rows run on every authorized
`run-xpu-ci` or manual core request and once per enabled nightly hardware run.
Application rows run once per enabled nightly hardware run, with manual reruns
available; they are not part of PR core.

| Test or existing entry point | Coverage | GPUs used/required | Placement and expected trigger frequency |
|---|---|---|---|
| Host-side C++/Python unit checks, reused or added during implementation | Configuration, routing policy, parameter validation where no device is needed | 0 | Hosted CI: every relevant PR update/main push; nightly |
| Wheel build/install checks, to be wired | Packaging, native imports, runtime dependency layout, packaged master | 0 | Hosted CI: every relevant PR update/main push; nightly |
| [XPU platform tests](../../../mooncake-transfer-engine/tent/tests/xpu/xpu_platform_test.cpp) | Discovery, USM allocation/classification, foreign and interior pointers, copies, dma-buf export, IPC import | 1 for basic cases; 2 for cross-device copy and peer IPC | Unified core: every core request; nightly |
| [XPU transport tests](../../../mooncake-transfer-engine/tent/tests/xpu/xpu_transport_test.cpp) | Host staging, offsets, registration, invalid requests | 1 | Unified core: every core request; nightly |
| [XPU engine tests](../../../mooncake-transfer-engine/tent/tests/xpu/xpu_engine_test.cpp) | Registration, routing, execution, staging/fallback, IPC, io_uring; exclude direct RDMA cases | 1 for basic cases; 2 for cross-device cases | Unified core: every core request; nightly |
| [Cross-process IPC tests](../../../mooncake-transfer-engine/tent/tests/xpu/xpu_ipc_process_test.cpp) | Real process boundary, IPC success and permission-denied fallback | 1; appropriate permission profile required | Unified core: every core request; nightly |
| [Store C++ test](../../../mooncake-store/tests/pybind_client_test.cpp) | `RealClientTest.XpuDeviceBufferPutGetRoundTrips` | 1 | Unified core: every core request; nightly |
| [Store Python test](../../../mooncake-wheel/tests/test_put_get_tensor.py) | `TestDistributedObjectStore.test_xpu_local_copy_paths` | 1 | Unified core: every core request; nightly |
| [Native EP Python test](../../../python/tests/ep/test_mooncake_ep_xpu.py) | Dispatch/combine, BF16/FP8, empty tokens, overlap, streams, native-path selection | 2, using two same-node ranks | Unified core: every core request; expanded nightly |
| [Single-instance vLLM smoke](../../../scripts/xpu/vllm_store_smoke.py) | Save KV to Store, load it back, verify metrics and tokens | 1 | Application E2E: nightly; optional manual rerun |
| [Disaggregated vLLM PD smoke](../../../scripts/xpu/vllm_store_pd_smoke.py) | Separate prefill/producer and decode/consumer processes over TCP | 2, one per role on the same node | Application E2E: nightly; optional manual rerun |

Cross-process IPC does not inherently require two GPUs: the existing process
test uses `xpu:0` in each process. Dedicated cross-device cases require two
GPUs. Likewise, dma-buf export alone does not require an RDMA NIC and remains
eligible for local testing.

Direct RDMA, XPU GDS, cross-node tests, and EP checks requiring more than two
ranks are not scheduled by this initial plan. Report these coverage boundaries
explicitly rather than treating skipped cases as successful coverage.

### Host-side and device-side unit tests

Run configuration, routing-policy, parameter-validation, and packaging checks
without a GPU where existing helpers or appropriate injected interfaces allow
it. Do not introduce a mock SYCL backend merely to move device tests to CPU CI.

Use the GPU suites for allocation, classification, copies, registration,
resource lifetime, and device-dependent error paths. Extend focused tests for
boundary sizes, offset ranges, repeated registration, and cleanup where coverage
is missing; do not assume these additions already exist.

### Python and component integration

Use Python tests primarily for binding-specific behavior: argument conversion,
exceptions and return values, PyTorch foreign USM, buffer ownership, explicit
close, and Store APIs. Avoid duplicating the full C++ size/error matrix.

Store integration uses small payloads and a lightweight local master, not a
model server. Native EP uses synthetic tensors and reference calculations,
not a real MoE model. Require native-path selection rather than accepting a
Python fallback. Use fixed seeds and bounded rounds for core; expand rounds
and dimensions in nightly.

Current test executables mix single- and dual-GPU cases. Preserve that
organization and run them together in one two-GPU core job; do not split
executables or maintain single/dual-GPU filters solely for resource scheduling.
Keep an explicit non-RDMA case selection and the device requirements of each
case. Cross-device cases must execute, not skip because a second GPU is missing.

### Minimal application E2E

Keep exactly two default application scenarios, both in nightly:

1. Single-GPU vLLM Store save/load smoke.
2. Same-node dual-GPU vLLM prefill/decode smoke over TCP.

Pin one small model revision and the application image digest. Use short
contexts, bounded output, and no model, protocol, or tensor-parallel matrix.
Disable local prefix caching and require successful Store KV save/load plus
the expected token comparison; generated tokens alone are insufficient.

The existing scripts contain vLLM compatibility shims. Pin and record the
tested version and report that qualification rather than presenting the result
as unmodified connector compatibility.

Both scenarios may also be run manually, but neither belongs in the default
PR core suite. The dual-GPU PD scenario is a required part of an enabled
nightly hardware run, not a manual-only extension.

## Workflow and trigger design

```text
Relevant PR / main push
  -> hosted XPU build, host-side tests, wheel checks
  -> CI Gate

Maintainer run-xpu-ci / manual core dispatch
  -> build the exact selected source SHA
  -> one two-GPU core job, sequential phases:
       C++ platform / transport / engine / process IPC
       Store C++ / Python
       Python EP, two ranks
  -> XPU Core Gate

Nightly
  -> reuse XPU builder for the selected main SHA
  -> expanded core job on the two-GPU runner
  -> separate application E2E job on the same runner:
       single-GPU vLLM Store smoke
       dual-GPU vLLM PD smoke
  -> nightly gate
```

Add reusable `ci_xpu.yml` for hosted builds and
`integration-test-xpu.yml` for hardware suites. A suite input selects `core`
or `application`; application runs both smoke scenarios sequentially with
separate results and logs. Keep core and application jobs separate so model
loading does not extend every core run.

Start with maintainer-authorized hardware runs; enable automatic core runs
for relevant PRs only after runner isolation and capacity are established.
A single `run-xpu-ci` PR label selects the unified core job. It does not
select application E2E. Nightly runs expanded core followed by both application
scenarios once per day when hardware coverage is enabled.

The hosted builder uses pinned oneAPI tooling, `icx`/`icpx`, `USE_XPU=ON`,
`USE_TENT=ON`, `USE_CUDA=OFF`, and `WITH_STORE_RUST=OFF`. Include native EP
build coverage with an explicit B50-compatible AOT target, and cover the
EP-only configuration separately. Match the SYCL runtime ABI to the selected
PyTorch XPU runtime. Start the PR wheel matrix with Python 3.10 and 3.12.

Build the required C++ test executables on hosted infrastructure and pass them
as matching test artifacts to the runtime image. The hardware job must execute
tests from the same SHA/build configuration, with their runtime dependencies,
rather than assume the wheel contains GTest binaries or rebuild while holding
GPUs. Validate test-artifact compatibility with the pinned runtime image.

Wheel checks install outside the source tree in a fresh environment, import
the native engine/Store/EP bindings as applicable, and execute the packaged
master. Do not let builder-only library paths hide missing dependencies.
Keep the separately managed SYCL/Level Zero runtime out of the wheel.

Wire relevant paths, including `python/**` and packaging metadata, into
`ci.yml` selectors. Extend the existing gates without allowing XPU labels to
cancel or select unrelated accelerator suites.

## Hardware allocation and scheduling

### Proposal 1: fixed runners with demand-driven expansion (recommended initially)

Start with two two-GPU runners: four B50 GPUs in total, each with 16 GB.
Use either one four-GPU host with two isolated, non-overlapping device sets,
or two two-GPU hosts. Each pair must be on the same host. Core and application
jobs share the pool; each job reserves a full pair and runs its phases
sequentially. Up to two hardware jobs can run concurrently. No separate
single-GPU pool is required initially.

Runner labels can include `self-hosted`, `Linux`, `X64`, `intel`, `xpu`,
`b50`, and `xpu-2gpu`. The last label is an explicit capability contract, not
automatic device detection or reservation; preflight must verify both GPUs.
Do not register overlapping runners on the same devices.

Single-GPU phases intentionally leave the second GPU unused. This coarse
allocation avoids duplicated setup, case-filter maintenance, and overlapping
device ownership. It does not claim optimal GPU utilization.

Run related cases sequentially to reuse setup. Nightly releases the core job's
allocation before the separate application job acquires it; there is no
guarantee that another PR cannot run between those jobs. Keep individual stage
reports for failure diagnosis and job-level reruns.

Use low-traffic nightly scheduling, bounded timeouts, and an allocation
lock per runner/device set across PR, nightly, and manual entry points.
Do not serialize both runners with one global lock. On shared hosts, isolate
processes, ports, and temporary files as well as device access.
GitHub concurrency alone is
not a priority scheduler or a guaranteed FIFO queue. Device visibility settings
do not replace runner isolation.

Add single-GPU, two-GPU, or larger runners with matching capability labels
as measured queue times, execution times, and new suites justify them.
Both runners being busy still causes queueing. Define exhaustive,
non-overlapping case groups before introducing a separate fast single-GPU
suite. There is no measured B50 runtime baseline yet.

### Proposal 2: dynamic allocation through Kubernetes

GitHub Actions submits Kubernetes Jobs through `kubectl`; the Kubernetes
scheduler and Intel GPU device plugin allocate the requested devices.
`kubectl` is a submission client, not the scheduler. The same four B50 GPUs
can be an initial capacity baseline for comparison with Proposal 1.

An independent single-GPU job can request one GPU. The mixed core suite still
requests two GPUs as a whole; PD also requires two GPUs on the same node.
Validate the plugin's resource-counting model and B50 isolation before treating
a resource unit as one physical GPU. Tests must access only their allocated
devices, and fixed runners must not concurrently use the same device sets.

This can reduce idle capacity and prevent overlapping device ownership, but
does not eliminate queueing: a job remains Pending if capacity is exhausted
or no node has a free pair. Protecting pair capacity from single-GPU demand
still requires capacity reservation or queue/priority planning. Disable
preemption if running jobs must not lose their resources.

Compared with Mooncake's current fixed runner/profile approach, this requires
cluster and plugin operations, CI submission permissions, pinned images,
artifact/result handoff, cancellation propagation, and cleanup. Validate
IPC/P2P permissions, io_uring, and model storage in the pod environment.
Test coverage and trigger frequencies remain unchanged.

Start with Proposal 1 and collect utilization and queue data before deciding
whether the operational cost of Proposal 2 is justified.

## Result, artifact, and isolation requirements

- Force a Level Zero GPU backend and verify the actual device model/count;
  SYCL CPU fallback is not hardware coverage.
- Set `MC_USE_TENT=1` for TE/Store XPU integration. EP-only builds do not
  require TENT.
- Explicitly exclude direct RDMA tests and report their absent coverage.
  Force TCP and disable IPC when asserting the network staging path.
- Define required test identities/counts and a narrow, justified skip policy.
  Fail on missing selected cases, zero discovered tests, or unexpected skips.
  Do not simply forbid every skip: some permission and selector combinations
  are intentionally inapplicable.
- Validate P2P/IPC capabilities and permission requirements before selecting
  those suites. Missing promised capabilities fail the corresponding tier.
- Record source SHA, run/attempt, artifact identity, wheel/test hashes,
  compiler/runtime versions, and image digest. Never substitute the latest
  artifact, another SHA, or an indexed wheel when the expected artifact is absent.
- Bind PR core results to the tested head SHA. A successful old head or base
  revision must not satisfy a newer PR head.
- Required selected jobs must succeed; failure, cancellation, and unexpected
  skipping fail the gate. If nightly hardware is administratively disabled
  before provisioning, report absent coverage explicitly. Once enabled,
  both application E2E scenarios are required.
- Execute PR code on dedicated isolated non-root runners without publishing
  credentials. Containers and GPU-selection environment variables alone are
  not sufficient isolation from the host.
- Clean up only the current run's processes, containers, and files. Verify
  resource release before reusing a slot. Upload test XML, logs, device/runtime
  inventory, and provenance even when tests fail.

## Implementation sequence

1. **Hosted build and packaging:** reusable builder, XPU wheel identity
   (`mooncake-transfer-engine-xpu`), native test artifacts, install checks,
   path selectors, and `CI Gate` wiring. This does not depend on runner delivery.
2. **Hardware core:** provision two isolated two-GPU runners and their profiles
   under Proposal 1;
   run the existing non-RDMA C++ cases together with Store and EP Python tests;
   add the maintainer trigger, strict core gate, cleanup checks, and diagnostics.
3. **Nightly:** expanded core plus the two minimal application scenarios,
   including mandatory dual-GPU PD when hardware coverage is enabled.
   Record actual execution and queue times before splitting or expanding the pool.
4. **Later release integration:** reuse the builder, verify the exact release
   artifacts, and publish those same files only from the official repository.
   RDMA availability is not a dependency for this non-RDMA CI plan.

Acceptance is not merely a green application smoke: selected low-level and
component cases must actually execute, failures must reach the gate, and
application-discovered defects must gain focused lower-layer regression
coverage wherever practical.
