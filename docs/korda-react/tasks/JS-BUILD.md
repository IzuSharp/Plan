# JS-BUILD — Integrate reproducible MSBuild and local compiler service stages

Design baseline: [3f0dc7048a7f199bc9390a085dc48f9875674994](https://github.com/IzuSharp/Korda-Design/tree/3f0dc7048a7f199bc9390a085dc48f9875674994/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.

Design revision: 0.4 candidate; use the final immutable `design.commit` in the implementation graph and the complete public-contracts declaration units.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Make normal local dotnet/npm builds reproducible, incremental and cancellable with explicit binding/contract pre-generation. The CLI and watch service share the same semantic implementation.

Toolchain.md is authoritative. Kotlin `9180ce6a7a7d3627f88b424717583f28ddca052d`: KotlinJsIrLink and KotlinNpmResolutionManager (KS-21/22) demonstrate separate compile/link/dependency stages. Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`: JsonSourceGenerator incremental model/diagnostic separation. FS-E07 verifies why generated contexts must become initial inputs to the final consumer compilation.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-FRONTEND, JS-LOWERING, JS-INCREMENTAL, JS-JS-AST, JS-NUMERICS, JS-SHARED, JS-BINDING-GENERATOR, JS-WIRE-MODEL, JS-DCE, JS-STATIC-IL-IMPORT, JS-SOURCE-MAPS.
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
3. Run consumer source generators and public Roslyn binding on that final snapshot; capture exact source plans, use official Emit synthesis and verified static IL import, then canonical IR/link/optimize/emit according to the recorded build mode. Use the real DCE implementation for optimized acceptance; reject generation cycles, same-driver sibling-output assumptions and hidden network installation inside semantic passes.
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

## Round-two hybrid pipeline and atomic manifests

Own `Korda.JavaScript.Contracts/Build/BuildContracts.cs` after Foundation. Bind and
analyze final C# source with public Roslyn APIs, capture exact native/React source
plans before Emit, reuse official Roslyn synthesis, import verified static IL and
produce canonical owned IR. Direct IOperation analysis remains a targeted adapter;
it is not a second mandatory implementation of every closure/async/iterator feature.
Consume C02's exact source-plan marker/consumption protocol, not PDB span guessing.

Include resolved profile content, complete effective TypeScript resolution/strict
configuration, provider versions, generated source, bindings, roots, origins and
observed dependencies in the appropriate immutable cache keys. A partially staged
or failed generation never replaces the latest complete manifest. Test complete
run lineage plus modified runtime/provider/binding content as independent stale
artifact failures, including an old success file left beside a failed compile.

## Delivery and coordination

Round-three research adds TG-R3-01/02 in Design
`toolchain-validation-round3.md`: run a real classic and incremental generator,
mutate AdditionalText/configuration and retain qualified tracked-step reasons;
compare original driver Emit, reconstructed source compilation and both JS modes.
The same-driver DTO consumer returns 23 while the explicitly staged driver
returns 123. Preserve that phase-order negative control. Four adapted Roslyn
driver assertions and the actual STJ incremental generator add separate
compile-time evidence; they are not evidence for the complete SDK/cache.

Deliver SDK targets, CLI/service, worker lifecycle and real local-build fixtures. JS-INCREMENTAL owns cache semantics; this task owns snapshots/events. JS-INTEGRATION registers final optional generators and tests the complete public project workflow.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.

## Round-three evaluated inputs and publication algorithm

TG-R3-06/08 now execute a real two-project MSBuild graph and thirteen successful
PE generations plus one true KJSG001 failure. Capture evaluated Compile,
ReferencePath, ReferencePathWithRefAssemblies, Analyzer, AdditionalFiles and
EditorConfigFiles after explicit targets. Do not treat a -getItem query as a
build, or query the Csc AnalyzerConfigFiles parameter as an evaluated item.
Preserve the distinction between reference and implementation assemblies: the
measured private-body edit rebuilt Shared only but changed linked JS behavior.

Implement Design toolchain section 9.4 as the coordinator algorithm. Generation
tokens bind frozen snapshots. Under a project lock, reject stale/cancelled work,
validate the full artifact manifest, install an immutable directory and atomically
commit the current pointer. Actual separate-process controls cover newer-first
completion, cancellation, true upstream failure, missing/changed maps, two writers
of one generation and exit after directory rename but before pointer commit.
Recovery revalidates the still-desired token before publishing. Readers verify
the committed manifest and load its modules; old bin files or the largest
directory name do not establish current success.

These are temporary research implementations and bounded evidence, not existing
SDK product files. Keep the task planned_candidate and implementation_authorized
false until separately authorized production implementation.

## Round-three real restored package inputs

TG-R3-09 replaces project-reference shortcuts with two actual local NuGet archives:
Shared implementation and generator/buildTransitive assets. A normal consumer
restores a lock and imports actual package paths; each Browser/Node snapshot has
371 entries, six Compile items and one package generator among nine analyzers.
Collect those resolved bytes and imported props/targets after MSBuild evaluation.
Pass the installed PE and matching PDB to the importer. Do not regenerate a source
stand-in or infer analyzer execution from a successful restore.

The twelve-request fixture per profile observes checked generated code, the linked
shared source, host condition, negative exception, async continuation, iterator
and captured delegate. Both generated variants match official .NET. Retain the
locked NU1004/NU1403 controls and successful restoration of original archives.
Restore remains a distinct dependency phase; semantic compilation cannot perform
an implicit network install. JS-PACKAGES owns archive identity and clean consumer
construction; this task owns actual evaluated inputs and successful generation
lineage. These results do not establish a complete released SDK or watch loop.

## Clean-environment generation delivery seam

Consume Design `toolchain-validation-round4.md`. The build's successful manifest
must be derived from independently verified canonical input and the actual
emitter/output receipt, with complete dependency identity and resolved profile.
The research C# writer independently checks both formatted outputs, exact PE and
per-module semantic revisions, current proof/verifier identity and printer recipe.
Publication under an existing immutable module URL is forbidden even when the new
file's hash is correct; host module caches may still return the previous namespace.

The loader imports the full needed group before a synchronous registration
transaction. A failed installation permanently invalidates that generation,
including previously exposed runtime handles. A prior complete generation remains
independent. Explicitly preserve the browser environment boundary: a launcher
without a browser binary and a pinned download rejected with HTTP 403 are no new
browser result. Do not relabel historical Vite/debug/package acceptance as a
replay through the rebuilt public-C03 compiler.

## Resolved references and artifact exclusion

Design `toolchain-validation-round4.md` section 13 records an actual SDK 11.0.100
reference-selection failure in a research fixture. Custom output directories
inside the project became default `None` items. `ResolveAssemblyReference` selected
their old same-name DLL through `{CandidateAssemblyFiles}` before the requested
current `HintPath`; even Rebuild with an absolute hint retained that resolution.
Actual loaded-content checks caught the old provider. The fixed single-source
fixture uses explicit items and verifies the resolved and loaded repaired bytes.
This corrects the fixture, not the SDK's documented search semantics.

Extend `Build/InputCollector.cs` and the SDK item boundaries accordingly. Capture
`ReferencePath`/`ReferencePathWithRefAssemblies`, actual compiler reference paths,
selected content, `ResolvedFrom` and the effective resolution inputs after the
real targets execute. Requested hints and matching assembly identities are not
proof of which revision was compiled or loaded. Exclude generated/history/cache
trees from source and candidate-item discovery unless deliberately declared as
inputs. Preserve legitimate user items and normal resolution order; do not turn
the review project's `EnableDefaultItems=false` into a universal application rule.

Add a same-identity/different-content provider fixture with an old DLL in a custom
output subtree and a new hinted DLL. Observe the original selected old path, then
verify exclusion and actual selected new bytes; retaining the old hint text or
running Rebuild alone must not falsely satisfy the check. A candidate-item add,
remove or resolution-setting change must invalidate the relevant evaluated input
snapshot. Keep the stale-reference execution outside repaired-provider evidence.
This is a concrete build-input acceptance requirement, not a claim that the
research has executed the complete watch/upgrade product workflow.

## Managed-object recipe and current generation integration

Design `runtime-managed-objects-round4.md` and
`toolchain-validation-round4.md` section 15 bind the current instance-method and
class-storage integration to `r4-c03-emitter/5-managed-objects`. Preserve the
distinction between a new code-generation recipe and unchanged public wire
schemas. The researched manifest writer updates its two expected recipe literals
and keeps the loader byte-identical; actual current verifier, canonical content,
emitted module, Runtime and recipe receipts remain required at publication.

The coordinator freshly executes the established g1/g2/g3/cycle and Node worker
campaign on this core: four ordinary/compact native comparisons, four generation
controls, 22 existing authored refusals, four reciprocal-cycle routes and eight
actual workers. The unchanged independently authored program is also executed
by the coordinator, with eight matching baseline routes and seventeen passing
admission/rollback assertions. Keep these affected replays separate from new
scenario counts, historical native host controls and unexecuted browser gates.

For production implementation, carry precise instance signatures and closed
owner descriptors through the same independently admitted generation boundary.
A new managed feature must not bypass manifest identity, dependency completeness,
immutable URL rules or invalidation of a failed registration transaction. A
previous complete generation remains usable under its original identity. This
task still requires its full build/watch/package acceptance; the bounded research
replay does not authorize product implementation or close interface/lifetime
acceptance owned by other tasks.
