# JS-PERFORMANCE — Measure attributable compiler, runtime, React and client costs

Design baseline: [675415cefa3caf56329db7e64d209f29f6853815](https://github.com/IzuSharp/Korda-Design/tree/675415cefa3caf56329db7e64d209f29f6853815/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.

Design revision: 0.4 candidate; use the final immutable `design.commit` in the implementation graph and the complete public-contracts declaration units.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Run finite, reproducible campaigns against equivalent direct JS/TS controls and freeze honest budgets/baselines. Eliminate unnecessary overhead without deleting C# semantics or hiding required copying, checks and lifecycle work.

C13 fixes workloads, two-process/nine-round protocol and candidate budgets. Reuse actual generated product paths accepted by JS-INTEGRATION. Research evidence includes semantic-validation's equally warmed arithmetic control and FS-E04's single-run bundle/build observations; neither is product performance acceptance. Kotlin DCE/cache figures at source `9180ce6a7a7d3627f88b424717583f28ddca052d` are a separately labeled product reference, not a numerically comparable C# runtime control.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-INTEGRATION, JS-VALIDATION.
Harness/fixtures can start early from immutable definitions. Timing acceptance requires the real integrated product and passed correctness on identical workload inputs. Do not change production source or its direct control inside this benchmark task to force a desired ratio.

| Files | Responsibility |
| --- | --- |
| `benchmarks/JavaScript/{run,manifest,validate-results,summary}.mjs` | Closed campaign CLI, frozen cases, sample validation and paired statistics |
| `Controls/`, `Generated/` descriptors | Direct semantically matched JS/TS sources and public C# compiler inputs; emitted binaries are outputs |
| `Compiler/`, `Runtime/`, `React/`, `FullStack/` | Distinct workload drivers and observable checksums |
| `Fixtures/performance/` | Protocol/measurement-failure and resource smoke cases |

## Concrete implementation

1. Freeze exact source/tool/package/engine/build identities, workload seeds, controls, measurement boundary and budgets before collecting results.
2. Verify result/exception/event/copy/zero-sign behavior against controls first. For checked numeric/decimal/ref semantics, the control performs equivalent checks and representations.
3. Measure 16/128/1024-file clean/no-op/private/API/inline/generator builds with phase and invalidation counters; memory must be attributable to retained snapshots/artifacts.
4. Measure numeric/decimal/struct/collection/async/import/callback paths, production React 100/1000/10000 nodes and 1%/10% updates, and exact-codec client payloads/streams. Report network time separately.
5. Warm both paths equivalently, rotate paired order, consume checksums, use two fresh processes and at least nine measured rounds each. Retain all valid samples, medians and intervals; mark unstable/invalid campaigns unresolved.
6. Measure payload/startup and structural allocations separately from heap/GC observations. Repeated disposal/mount/abort cycles must not retain per-operation resources.
7. Attribute misses to compiler, runtime, binding, React lowering or transport and return owner-specific fixes. Re-measure affected cases without changing the frozen comparator semantics.

## Diagnostics and negative behavior

Reject mismatched work, development React versus production control, one-sided warmup, dead-code-eliminated results, invalid timer resolution, stale generated output, unavailable required profiler and silently omitted failed cases. A confidence interval crossing a budget is unresolved, not selectively rounded to pass.

## Validation and expected results

Self-test summary math with deterministic synthetic samples, including a threshold crossing and outlier. Run real correctness before every campaign. Frozen gates: transparent losslessly erased paths zero avoidable wrappers and <=1.10 median latency in both valid campaigns; matched React/codec/client <=1.15; no-op zero semantic rebuild/write; no unexplained package growth >5% or same-corpus compiler regression >15%; no retained per-operation resources. Required identity/boxing wrappers use equally faithful controls rather than being deleted.

Future product acceptance command (not a command executed by this document PR):

```bash
node tests/JavaScript/Conformance/run.mjs --suite performance --configuration Release --require-generated
node benchmarks/JavaScript/run.mjs --campaign all --mode campaign --processes 2 --rounds 9
```

Report actual distributions, environment and limits; never claim no browser GC. Initial absolute compiler latency/size is measured and frozen, not fabricated from tiny research probes. Stop finite campaigns after valid evidence and attributable fixes; do not run indefinite profilers or repeat until a favorable ranking appears.

## Round-two measurement boundaries

Record generated versus direct control-flow structure, reachable helper/metadata
closure, exact immutable compiler/provider hashes and all required value/identity
work. Keep output-size improvements separate from runtime latency evidence. The
research's bounded structured-CFG and linking experiments do not satisfy the
product performance gates and must not change the frozen comparator afterward.

Real npm/React/codec scenarios consume their actual packages and generated bodies.
Repeated input values, chunk sizes and ordinary/optimized variants remain samples
of the same capability rather than extra coverage. Do not broaden a finite
campaign merely to search for a favorable result or build a new medium application
as a research acceptance proxy.

## Delivery and coordination

Deliver benchmark definitions/controls/harness and concise attributable conclusions. Raw samples/traces/binaries remain normal product test outputs and must not enter Design/Plan. A failed or measurement-unresolved budget stays open for JS-ACCEPTANCE.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.

## Fourth-round ordinary argument and return value copies

Design `value-copy-boundaries-round4.md` records finite current-core execution
and its remaining source/metadata obligations.

The value-copy result supplies a correctness prerequisite and measured artifact byte sizes, not a performance campaign. Accepted C03 is 4,351,299 bytes; the ordinary fixture module is 1,183,988 bytes; each raw observation is roughly 27.6 MB because complete framed identities and snapshots repeat. Keep serialized publication size and observation-file size separate from peak memory, startup, throughput, allocation or GC results.

Before attributing or removing copy overhead, preserve complete original/returned/detached-field separation and exact boundary/type/location behavior. Static fourteen Load/fourteen Store copy flags plus two CopyExpressions do not count dynamic copies; zero registered Runtime-member entries does not count private copy/location/storage work. Any future paired control must perform equivalent value and identity work and use the existing finite protocol. This document update runs no benchmark and grants no private-copy optimization or product performance acceptance.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.
