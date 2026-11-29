# JS-BUILD — Integrate reproducible MSBuild and local compiler service stages

Status: `planned_candidate`; product implementation is **not authorized**.

Design: [IzuSharp/Korda-Design at 35a2f96fd5d0f567671989b9daf4d0eb426846ad](https://github.com/IzuSharp/Korda-Design/tree/35a2f96fd5d0f567671989b9daf4d0eb426846ad/docs/korda-react), contracts JS-C02, JS-C04, JS-C10, JS-C11, JS-C12, JS-C14 version 0.1.0.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Make normal local dotnet/npm builds reproducible, incremental and cancellable with explicit binding/contract pre-generation. The CLI and watch service share the same semantic implementation.

Toolchain.md is authoritative. Kotlin `9180ce6a7a7d3627f88b424717583f28ddca052d`: KotlinJsIrLink and KotlinNpmResolutionManager (KS-21/22) demonstrate separate compile/link/dependency stages. Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`: JsonSourceGenerator incremental model/diagnostic separation. FS-E07 verifies why generated contexts must become initial inputs to the final consumer compilation.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-FRONTEND, JS-LOWERING, JS-INCREMENTAL, JS-JS-AST, JS-DCE, JS-NUMERICS, JS-SHARED, JS-BINDING-GENERATOR, JS-WIRE-MODEL.
Begin with the seeded build service and fake component adapters. Final ordinary compilation/cache/binding/capability cases use the real accepted modules listed above. Generic pre-generation orchestration may use an explicit fixture generator to test phase order; actual Code First client/server plugin integration is separately required by JS-INTEGRATION.

| Files | Responsibility |
| --- | --- |
| `Build/{ProjectSnapshot,InputCollector,TargetCoordinator}.cs` | Evaluated MSBuild inputs, staged snapshots and named target ordering |
| `Build/{BuildService,WatchCoordinator,GenerationPublisher}.cs` | Build/watch API, stale generation handling and atomic publication |
| `Build/Workers/{Protocol,WorkerPool,ProcessLifecycle}.cs` | Versioned framing, isolation, cancellation and stderr diagnostics |
| `Cli/{Program,Options}.cs` | Reproducible public command and exit policy |
| `Sdk/buildTransitive/*.props`, `*.targets`, task assembly | Normal Build/Clean integration without an invented TFM |
| `Fixtures/build/` | Real multi-project/shared/generated/incremental fixtures |

## Concrete implementation

1. Read evaluated Compile/ReferencePath/Analyzer/AdditionalFiles/editorconfig items and semantic options; canonicalize paths and hash all declared inputs. Do not parse csproj XML independently.
2. Resolve pinned NuGet/npm metadata, run KordaGenerateBindings, build the Contracts unit, run KordaGenerateContracts, then re-freeze the final consumer input snapshot.
3. Run consumer source generators and binding once on that final snapshot, then semantic compile/link/optimize/emit according to the recorded build mode. Use the real DCE implementation for optimized acceptance; reject generation cycles, same-driver sibling-output assumptions and hidden network installation inside semantic passes.
4. Implement IJavaScriptBuildService and a length-framed UTF-8 worker protocol. Validate protocol/package/AST versions before work; use stdout for protocol only.
5. Batch modules through reusable workers, not one process per AST node/method. Cancellation owns staging directories and cannot publish partial JS/declarations/maps.
6. Assign monotonic generation IDs; older completion may fill immutable caches but cannot overwrite newer output. Publish manifest last with atomic rename.
7. Hook normal dotnet build and explicit KordaBuildJavaScript targets. Clean only project-owned output; keep source/package caches intact.

## Diagnostics and negative behavior

Implement KJSBUILD0001–0004. Missing toolchain, unresolved package, changed lockfile, stale worker response, invalid output ownership, interrupted publish and generation cycle produce structured failures. Retain the previous complete generation on an invalid edit without labeling it a new successful build.

## Validation and expected results

Unit: snapshot hashing, framing with embedded newlines/large payload, cancellation and publication. Real projects: no-op build, private/API/inline/generator/editorconfig/reference/npm/codec edits, clean equivalence, concurrent builds finishing out of order and corrupted cache. Generator-stage test must show same-driver false and explicit pre-generation true with real Roslyn. Test a source-generated Contracts DTO consumed by generated context/client inputs. Offline-restored build performs no compiler-time network request; missing dependencies fail clearly.

Future product acceptance command (not a command executed by this document PR):

```bash
node tests/JavaScript/Conformance/run.mjs --suite build --configuration Release --require-generated
```

C13's no-op zero-recompile/zero-write and dependency-slice gates apply. Record clean/no-op/edit timings and peak memory for 16/128/1024-file corpora, preserving all phase counters. Worker reuse must be bounded and release completed project snapshots. Absolute product speed is measured, not inferred from research timings.

## Delivery and coordination

Deliver SDK targets, CLI/service, worker lifecycle and real local-build fixtures. JS-INCREMENTAL owns cache semantics; this task owns snapshots/events. JS-INTEGRATION registers final optional generators and tests the complete public project workflow.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.
