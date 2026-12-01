# JS-DCE — semantic reachability and proof-based local optimization

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Canonical declarations are Design `public-contracts-core.md` and
`public-contracts-backend.md`, compiled in the single provider-free
`Korda.JavaScript.Contracts` assembly. The algorithm documents explain invariants;
the canonical units supply the complete signatures. Foundation seeds each complete
file once and transfers it to the one declared owner; consumers never duplicate
or edit another owner's shared records.

Implement JS-C04 v0.2.0 candidate section 6 from Korda-Design `f10b12afe0a182a6996b892bf0b8686486a999d8`,
`docs/korda-react/compiler-backend.md`; consume JS-C03/05/06/13. This is C#-aware
reachability before JS bundler tree shaking, not a replacement npm bundler.

Start after **JS-FOUNDATION**, using seeded interfaces and frozen resolved graphs.
Acceptance depends on **JS-MODULE-LINK**. Foundation transfers seeded owner files;
this task does not edit linker, runtime or interop implementations. Real source
execution after optimization is additionally required by integration/coverage.

## Exclusive files and source reuse

Own `src/JavaScript/Korda.JavaScript.Optimizer/Reachability/`:
`DependencyNode.cs`, `DependencyEdge.cs`, `RootCollector.cs`,
`ReachabilityAnalyzer.cs`, `DispatchExpansion.cs`, `MetadataRetention.cs`,
`RetentionReasons.cs`, `DeclarationPruner.cs`;
`src/JavaScript/Korda.JavaScript.Optimizer/Local/`:
`TypedConstantFolder.cs`, `DeadResultEliminator.cs`, `BranchSimplifier.cs`,
`RedundantConversionEliminator.cs`, `OptimizationProof.cs`; plus
`tests/JavaScript/Optimizer/` and
`tests/JavaScript/Conformance/Fixtures/optimizer/`.

Kotlin 2.4.21 / `9180ce6a7a7d3627f88b424717583f28ddca052d`, Apache-2.0:
`compiler/ir/backend.js/src/org/jetbrains/kotlin/ir/backend/js/dce/Dce.kt`,
`UsefulDeclarationProcessor.kt`, `JsUsefulDeclarationProcessor.kt` and sibling
`optimizations.kt`. Key patterns: roots, useful-declaration queue, constructed
classes/virtual overrides fixed point, declaration removal and post-DCE passes.
Upstream fixture family includes
`js/js.translator/testData/box/dce/removeUnusedOverride.kt`.

Native AOT/ILLink sources DS-19/20 in Design supply dependency-reason and metadata
retention patterns; exact pins/paths there are mandatory for any selected port.
C# roots and semantic constant helpers are independently owned. Preserve source
notices and test lineage; do not copy Kotlin's source-language assumptions.

## Data structures and fixed-point algorithm

`Analyze(ResolvedModuleGraph, RootPolicy) -> ReachabilityResult` contains retained
nodes, reason edges, live constructed types/slots and runtime requirements.
`Optimize(VerifiedModule, ReachabilityResult) -> VerifiedModule` returns typed
proof/dependency updates. Root and optimization policies are versioned cache inputs.

1. Assign dense local graph IDs to methods/fields/types/dictionaries/metadata/
   initializers/helpers/module effects/lazy entries. Edges carry kind and source
   reason. Index direct outgoing edges and reverse class/interface slot relations.
2. Seed entry/export/module-initializer roots, public boundary bridges, native
   callbacks, escaped objects' callable members, retained reflection/serializer
   metadata, side-effect imports and required lazy entrypoints. Effects that may
   throw remain observable even if their result is unused.
3. Drain a work queue, processing a newly reachable declaration once. Add direct
   dependencies, constructed/external-instantiable types and requested slots.
   For each newly relevant (constructed type, slot) pair, enqueue its selected
   implementation/bridge/dictionary. Memoize processed pairs; continue until
   both declaration queue and type/slot sets stop growing.
4. An object escaping to host code can make methods callable without an internal
   call edge. Open/exported classes and interfaces use conservative external
   instantiation/override policies. Devirtualization cannot assume a closed world
   solely from C# constructor syntax.
5. Resolve static/analyzable metadata uses precisely. An unknown-name request
   applies its declared retention scope or produces an explicit diagnostic from
   JS-C05; never silently trim a member and claim the reflection call is supported.
   Consume JS-PORTABLE-IL's dynamic-code/load-scope policy: runtime-created types
   keep their declared base/slot scope open, and loaded modules must supply a
   compatible dependency closure. Dynamic token resolution cannot resurrect an
   already removed implementation by silently inventing a stub.
6. Remove only declarations outside the fixed point. Recompute module/helper
   imports and validate no retained node references a removed definition.
   Keep a compact explanation path for every retained node and a removal count.
7. Run typed constant folding through the same semantic helper rules as runtime
   numeric operations; fold only when exception/effect behavior is preserved.
   Dead-result elimination requires no observable effects; branch simplification
   preserves the selected condition's effects. Redundant conversions require
   exact source/target/checked proof.
8. Copy/box elimination, devirtualization and bounded inlining are optional
   additions only with explicit alias/escape/closed-set/body dependencies. This
   packet provides proof plumbing; it does not authorize unchecked heuristics.
   Inlining records Body hash dependencies for JS-INCREMENTAL.
9. Treat await, filter/search/finally, type initialization and unknown host calls
   as motion barriers. Emit a PURE marker only from a trusted reviewed proof,
   never as an arbitrary bundle-size switch.

## Semantic acceptance matrix

| Case | Expected retained/removed behavior |
|---|---|
| Unexported uncalled pure function with sentinel string | Removed; JS/runtime requirements for its body disappear |
| Unused result from effectful constructor or throwing checked expression | Effect/throw remains; result alone may be removed |
| Virtual interface call reaches implementation with no direct call | Implementation/bridge/type context retained |
| New constructed type arrives after slot was already processed | Newly applicable override retained; worklist reaches a fixed point |
| External callback registered then invoked only by npm | Callback/delegate adapter retained |
| Export returns internal implementation through public interface | Its host-callable ABI members retained |
| Effectful or failed type initializer and generic static storage | Initialization/failure helpers remain; distinct constructed states preserved |
| Reflection name analyzable versus unknown retained scope | Exact member set versus declared broader set; no silent missing member |
| Runtime-generated derived type in an explicitly open load scope | No closed-world devirtualization against the current constructor set; declared slots/metadata retained |
| Side-effect module import with no value reference | Preserved |
| Decimal-only dead branch removed from otherwise Int32 program | Decimal helpers absent only when branch removal is semantically proven |
| NaN, -0, checked overflow, min/-1 constant cases | Same result/exception as C05 oracle; no JS-number folding substitution |
| Original/optimized graph with corrupted missing dependency | Verifier/diagnostic fails; no successful pruned artifact |

Graph tests use an independent expected reachability set, not the analyzer to
compute its own expected result. Run each graph with permuted node/edge ordering
and require the same retained set/reasons after normalization. Source-generated
before/after behavior is required by the integration suite, with the actual
runtime and emitter rather than a handwritten substitute.

## Future commands and performance gates

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Optimizer/Korda.JavaScript.Optimizer.Tests.csproj -c Release
node tests/JavaScript/Conformance/run.mjs --suite optimizer --configuration Release --require-generated
```

Measure nodes, edges, processed dispatch pairs, retained helpers and bytes. Each
node/direct edge is scanned a bounded number of times and each relevant dispatch
pair is expanded once. Avoid scanning all classes for every call by using slot
indices. Include 10k/100k-node sparse graphs and dense but finite dispatch graphs;
report their pair counts rather than falsely claiming linearity in nodes alone.
No optimizer-only helper may enter application output. Arithmetic fixtures cannot
pull in unused Decimal/Task/reflection families. Future regression gate is >15%
time/memory on the same graph after a reviewed initial baseline; a smaller bundle
with changed behavior always fails.

Return retention explanation examples, negative diagnostics and actual task
commit. KV-02's Kotlin sentinel result is starting evidence, not acceptance of
this C# graph algorithm.

## Round-four imported arithmetic effect counterexample

Design `numeric-validation-round4.md` records eight actual public-C03 integral
divide/remainder nodes that initially declared `Effects=None` despite reachable
managed exceptions. The shared importer now marks Throw and the independent
verifier rejects its removal after genuine public-wire rehashing. Treat this as
an explicit optimizer input invariant: discarding an unused result must preserve
both operand evaluations and the selected zero/overflow exceptions unless a
separately justified range proof removes that effect. Never infer purity from
unchecked context or from the JavaScript operator spelling.

The repaired same-PE 68 observations and an additional seventy native-width and
side-effect observations pass .NET and both Babel formats. The latter preserves
left-then-right trace 12 even on exception routes. Neither experiment executes a
semantic optimizer: compact Babel formatting supplies no DCE, motion or local
optimization acceptance. Carry these cases into the owned optimizer fixtures
when the actual pass exists, preserving the planned-candidate product boundary.
