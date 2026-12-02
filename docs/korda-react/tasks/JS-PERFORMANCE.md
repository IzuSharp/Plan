# JS-PERFORMANCE — Measure attributable compiler, runtime, React and client costs

Design baseline: [3340d73223d7f5fb84cf463fc0b0090be0bd8a59](https://github.com/IzuSharp/Korda-Design/tree/3340d73223d7f5fb84cf463fc0b0090be0bd8a59/docs/korda-react), candidate contracts 0.4.0.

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

## Fourth-round original C10 disposal component

Design `c10-dispose-component-round4.md` records the exact original-PE
component, completed independent evidence and remaining acceptance boundaries.

The accepted canonical is 48,302,603 bytes. Passive raw-byte analysis assigns 47,455,215 bytes (98.245668%) to complete Canonical identity string tokens: 1,747 occurrences and seventy unique exact values. Repeated occurrences beyond the first contribute 45,895,273 bytes (95.016149%). The largest constructor identity is 225,602 payload bytes, recoded through five UTF-16 hex-frame levels and repeated sixty times. Dependency/origin section totals overlap this classification; do not add them.

Actual ordinary/compact modules total 27,540,321 / 27,510,944 bytes; runtime, identity and manifest are 91,115 / 784 / 17,589,405. This is file-size attribution, with no benchmark, compression/re-encoding result, process memory or private-copy/allocation measurement. Future private identity representation work must preserve exact ordinal strings, nested owners, closed generic contexts, deterministic output and raw-PE authority across all layers. A digest-only equality shortcut is not equivalent. This evidence does not authorize a performance campaign, change frozen inputs or meet existing timing/GC budgets.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round explicit identity-tree representation

Design `identity-tree-round4.md` records exact structural identities,
completed codec and affected-component evidence, and remaining acceptance gates.

Record serialized file bytes separately from runtime performance. The actual accepted canonical changes from 48,302,603 to 2,338,627 bytes, a reduction of 45,963,976 bytes / 95.158383%, under an explicitly new private version and source/semantic hashes. All 1,747 canonical occurrences and seventy full identities preserve their exact old/new correspondence. Actual canonical quoted tokens occupy 1,491,200 bytes; 1,439,403 bytes are occurrences beyond the first. Those counts overlap and cannot be added.

The constructor scalar has 2,578 ASCII bytes and a 3,010-byte actual outer JSON token: two quotes plus 430 escape bytes; sixty occurrences total 180,600 bytes. Distinguish this actual escaping from heap size. Generated files and manifest/runtime/identity/package totals require separate exact file pins and measured byte tables. No time, memory, allocation, GC, throughput, latency or compression result follows from the scalar/transport reductions, and no product performance acceptance is implied.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Attribute queue preparation, shared input/metadata loading, per-root import, verification, publication, independent review and target execution separately. Batching and worker reuse should amortize common overhead without sharing mutable root state or weakening evidence checks. Retain configured limits, actual counts, failure rates and any measured time/memory domains; a faster passive collector or larger attempted batch is not evidence of generated runtime speed, product throughput or memory-layout quality. Do not repeat completed targets solely to manufacture timing or capacity numbers.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.
