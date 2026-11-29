# JS-DEBUG — Preserve C# source origins through maps and real debugger sessions

Design baseline: [f07f2d4ab766ac3847fb14a873d9392e5ea2e2a4](https://github.com/IzuSharp/Korda-Design/tree/f07f2d4ab766ac3847fb14a873d9392e5ea2e2a4/docs/korda-react), candidate contracts 0.3.0.

Status: `planned_candidate`; product implementation is **not authorized**.
Platform: Linux only. Design revision: 0.3 candidate; the final immutable Design
pin is `design.commit` in the implementation graph. Read
[execution-protocol.md](../execution-protocol.md) before work.

## Goal and frozen inputs

Use accepted original-source maps and typed debug storage records to inspect real
C# execution in Linux Node/Chromium debugger protocols. Distinguish unavailable
optimized variables from fabricated values and native JS frames from managed
logical async frames. This task does not implement a new C# IDE or CLR debugger.

Consume JS-C03 origins, JS-C04 maps/DebugVariable storage and JS-C11 source-exposure
policy. JS-SOURCE-MAPS owns projection/composition algorithms. The round-two
experiment sets a real Beta.cs breakpoint, reads actual parameter storage and
maps an Alpha.cs exception in both output variants; the earlier generated-JS-only
breakpoint is historical evidence, not the current limit for that narrow case.

## Dependencies and exclusive files

Start: JS-FOUNDATION. Acceptance: JS-BUILD, JS-VITE, JS-ASYNC,
JS-SOURCE-MAPS, JS-TASKS-CANCELLATION. Develop protocol/scope adapters from the frozen
records. Final acceptance requires actual generated code, async state, source maps
and real inspector/CDP sessions.

| Files | Responsibility |
| --- | --- |
| `Korda.JavaScript.Debugging/Scopes/{ScopeIndex,StorageResolver,ValueView}.cs` | Typed locals/parameters/this/captured/hoisted storage and liveness |
| `Debugging/Adapters/{DebugSidecar,DebuggerSession,ProtocolDiagnostics}.cs` | Artifact/ABI identity, session lifecycle and unavailable reasons |
| `packages/javascript/debug/{breakpoints,scopes,adapter}/` | Actual inspector/CDP integration and source/range selection |
| `Fixtures/debug/` | Real source breakpoints, values, async and optimized negatives |

No ownership of Maps/ or BackendContracts is implied. Changes to those records go
to JS-SOURCE-MAPS/JS-EMITTER as appropriate; no duplicate debug schema is created.

## Concrete implementation

1. Validate map, debug-sidecar, module/body/profile and runtime ABI hashes before
   attaching a logical view. Resolve original requests through accepted map queries
   and the engine's possible executable locations. Report verified/unbound state;
   a relocated generated-control pause is not an original C# hit.
2. Resolve DebugVariable kind, logical local/parameter ordinal, declared type,
   source scope and emitted live ranges. Evaluate only the explicit closed storage
   variants: generated identifier, field, index, constant or unavailable reason.
   Account for value copies and object identity through the managed representation.
3. Handle captured and hoisted locals with their real closure/state-machine
   storage and current validity. Distinguish not-yet-initialized, out-of-scope,
   disposed and optimized-away values. Do not expose a stale activation after await.
4. Display the actual exception source and, where sidecar metadata proves it,
   logical async continuation frames. Preserve generated control frames truthfully
   and avoid applying an already-composed map twice.
5. Integrate with normal C# editor language services and existing JS debugger
   adapters through documented configuration. Ordinary inspection follows typed
   storage; arbitrary C# expression evaluation is a separately scoped capability.
6. Observe JS-SHARED's source exposure policy and allow attach/detach/cancel without
   keeping paused child processes, body resources or stale build generations.

## Diagnostics and validation

Use KJSDEBUG0001/0002 for missing/invalid information and ABI mismatch, with explicit
unavailable states. Protected source exposure fails publication. A debugger failure
is not converted into a compiler language failure or silent success.

Reproduce the actual two-file breakpoint/exception/parameter case. Extend to
branch, nested lambda, event callback, generic method and async continuation in
Node and Chromium. Verify captured identity, local mutation, parameter/this views,
value-copy behavior and optimized-away status. Test minified bundles/dynamic chunks,
same-basename documents, source edits, stale sidecars and source-content sentinels.
All cases use normal compiler-generated files and both output variants.

```bash
node tests/JavaScript/Conformance/run.mjs --suite debug --configuration Release --require-generated
```

Maps/sidecars are optional production artifacts. Measure attach/index/query costs
and avoid rescanning every bundle for each breakpoint or retaining whole provider
compilations. Do not claim a complete CLR debugger from a successful parameter view.

## Delivery

Deliver session/scope adapters, ordinary IDE configuration and actual debugger
fixtures. Source maps, source exposure and semantic lowering remain with their
owners. JS-INTEGRATION verifies the public local development workflow.

## Round-three actual debugger storage checks

TG-R3-07 executes six configurations per host (three real MSBuild generations,
ordinary and optimized), each in Node Inspector and Linux Chromium. Each host
passes 30 source-breakpoint checks and 60 pauses: cross-module private and
generated methods, async hoisted seed 17, captured cell 2 then 3, and iterator
local 0 through 4. Exception and resume positions move by exactly two source
lines after the origin edit, while unchanged modules retain their positions.

Reverse-map line and column to narrow generated ranges, query actual possible
breakpoints there and confirm their reverse origins. A whole-module query can
truncate engine results; line-only matching is ambiguous for lambda/yield sites.
Read the actual typed argument/state-machine/closure storage, not an assumed JS
local that the engine may have removed. Reject mismatched stage/runtime/debug
identity before starting a fresh session. This validates those storage mappings;
the full expression evaluator and all optimized-local policies remain distinct
implementation and acceptance work.

## Round-three installed package and late-attach session policy

TG-R3-09 verifies two source methods by two installed output variants in Chromium:
four cold checks, 77 mapped pauses and actual argument 4. Keep these source-level
checks separate from twelve ordinary and twelve optimized runtime comparisons.
The package API does not expose runtime EH frames, so do not infer a browser
frame-count assertion from unbundled checks.

Retain the original warm late-attach negative: execute both twelve-input variants,
enable the debugger, bind verified original positions, then call Run(4). The
correct value 57 with zero location pauses is still a failure to observe a hit.
Independently verified recovery keeps 26 BreakpointByUrl registrations and reloads
under ordinary browser flags; the unchanged bundle receives a new script identity
and produces thirteen mapped Core-line pauses. Implement debugger-before-navigation
and an explicit reload/rebind action, preserving source/URL breakpoints while
invalidating script-ID-specific ranges. Reload visibly resets application state.

Diagnostic tier flags narrow the observation but do not prove an engine defect:
warm jitless/no-sparkplug controls pause, while no-lazy/no-opt/no-maglev do not.
Disabling JIT is not the product fix. An accepted/bound breakpoint remains distinct
from a confirmed mapped pause. Keep late attach without reload open until a
separate normal-flags repair and regression demonstrate the required behavior.
