# JS-TS-EXTRACT — Actual TypeScript Checker extraction service

Status: `planned_candidate`; implementation authorization: `not_authorized`.
Boundary ownership: JS-FOUNDATION seeds the frozen records/interfaces once in
their final directories, without behavioral implementations, then transfers those
files to this module owner. Consume those real shared types; do not create a
second private BindingGraph/NativeCallPlan/protocol copy. Later shared changes
require coordinated contract review, not concurrent edits by multiple owners.
Design revision: `d48d1b88375e2018b77c16e8fd896f5fe0670c5a`; JS-C07 v0.3.0,
`docs/korda-react/interop-bindings.md` and `typescript-sources.md`.


The complete 0.4.0 declaration candidate units in Design `public-contracts.md` and
`public-contracts-ecosystem.md` supersede abbreviated first-round records. Shared
immutable models live in `Korda.JavaScript.Contracts`; provider algorithms and
React authoring facades remain separate. All execution/host acceptance is Linux.

## Dependencies and ownership

Start/acceptance dependency: JS-FOUNDATION. Use the frozen CheckerGraph protocol
and independent schema fixtures; do not wait for JS-BINDING-IR or a compiler.
JS-BINDING-GENERATOR and JS-INTEGRATION later require the actual service output.
Own `packages/javascript/typescript-extractor/{src,test,package.json}` and
`tests/JavaScript/Bindings/Extraction/` and
`tests/JavaScript/Conformance/Fixtures/ts-extract/`. Source files include `protocol.ts`,
`project-host.ts`, `module-resolution.ts`, `symbols.ts`, `types.ts`,
`specialization.ts`, `diagnostics.ts` and `server.ts`. Coordinate workspace lock
changes with JS-INTEGRATION; do not mutate other package versions incidentally.

## Mature sources and reuse

TypeScript 6.0.3, Apache-2.0, source
`050880ce59e30b356b686bd3144efe24f875ebc8`: `src/compiler/{program,checker,types}.ts`,
`createProgram`, `getExportsOfModule`, `getAliasedSymbol`,
`getTypeOfSymbolAtLocation`, `getPropertiesOfType`, signatures and type arguments.
Consume the actual public package API, not a port or private object layout.

Native TypeScript 7.0.2 source `1e4744d68260a7cb91b62b12edc3f6a2187faaf1`:
`tsc/internal/compiler/program.go`, `NewProgram`; `tsc/internal/checker/exports.go`;
`tsc/_packages/native-preview/test/{sync,async}/` snapshot/checker tests. The CLI is
stable; embedding APIs under `unstable` remain unstable. Its npm gitHead provenance
discrepancy is recorded in Design: identify the executed package by integrity or
build the pinned source, not by claiming an unverified exact source build.

Karakum alpha.133, Apache-2.0,
`64c35307615e4a8b45af736cbb1a2c6afbf8861c`:
`karakum/src/jsMain/kotlin/io/github/sgrishchenko/karakum/generate.kt` and
`extension/plugins/TypeScriptPlugin.kt`; use actual Program/service separation.
Do not copy the broad Any fallback in its union/conditional converters.

## Protocol and implementation

`IBindingExtractor.ExtractAsync(BindingExtractionRequest, CancellationToken)` consumes exact
package/lock identity, roots, the complete BindingResolutionConfig, libs,
condition set and projection requests. Bind configuration/extends input hashes
and all semantic option defaults to the pinned provider. Reject unsupported
projection-relevant options instead of silently using the local tsconfig. Results contain original declaration spans, exported/merged symbols,
typed nodes and source diagnostics. Source printing is explanatory text only.

1. Build a deterministic project host over explicit inputs. Resolve using the
   actual TS resolver, retain import/require/package conditions and transitive
   declaration files. Reject diagnostics before marking extraction successful.
   Preserve original upstream diagnostics. Version/hash/symbol-scoped corrections
   are explicit inputs with shape assertions; neither skipLibCheck nor filtered
   dependency errors may mark an invalid package root successful.
2. Walk exported symbols and aliases. Intern before recursion; retain merged
   declarations, call/construct overload order, optional/rest/this parameters,
   indexers, symbol keys and original property origins.
3. Query property write types at original declaration locations. Preserve CanOmit,
   ReadType and WriteType separately. Getter/setter signatures must remain distinct.
   Never strip the text `undefined` from a printed string.
4. Expand closed mapped/conditional/indexed/template relations through Checker.
   Keep open operands and parameter scopes symbolic. Generate synthetic closed
   aliases with AST factories, not unescaped source concatenation, for projection
   requests. Return the instantiated graph and a dependency explanation.
5. Apply cancellation, node/depth/time budgets and deterministic diagnostics.
   Dispose Programs/project snapshots and child processes at request/session end.
   A budget failure returns no partial success or automatic any-type fallback.
6. Cache by all input/declaration/lock/option/lib/adapter hashes. TS7 can be a private
   separately pinned adapter; require protocol equivalence before selecting it.
   A future native API change must not alter the public graph protocol accidentally.

## Acceptance corpus

| Input | Expected output |
| --- | --- |
| Pinned Radix 1.3.1 Dialog/Trigger Props | Actual optional booleans, typed callback, button literal union and ref target; original declaration paths |
| TanStack Query core 5.108.4 closed QueryObserverOptions/result | Required readonly key tuple; query function/selector types and six result alternatives retained |
| Mapped `on${Capitalize<K>}`, conditional infer, intersection and overloaded function | Correct closed fields, closed scalar number, preserved open conditional, merged properties and two ordered signatures |
| Optional string vs explicit-undefined vs nullable | Distinct read/write/presence triples; no string normalization shortcut |
| The five existing invalid TS fixtures | Four TS2322 plus TS2375 in both TS6/TS7; don't require identical process exit codes |
| Browser profile `types: []` importing Node fs | TS2591 plus host resolution context |
| Actual Radix import versus require | Different `.d.mts` and `.d.ts` resolved inputs and cache keys |
| Recursive alias, declaration merge, accessor pair, variadic tuple, `this`, unique symbol | Complete owned references/positions/identities or precise input diagnostic; never stack overflow or object fallback |
| Cancel during expansion / exceed configured budget | Bounded termination, diagnostic with expansion path, no published partial graph, no surviving service process |
| TS7 private adapter on shared fixture corpus | Equivalent semantic graph; any instability/provenance gap remains explicit |

## Round-two resolver closure

Reconstruct R2-N15's eighteen actual TS compilation/config executions and three
native condition controls. Record NodeNext import/require, Bundler/browser,
paths with ESM extension rules, blocked package subpaths, augmentation, DOM versus
Node lib inputs, exact optional/indexed flags and unknown-option TS5023. Use the
owning Program's public getModeForUsageLocation and resolved symbol input; preserve
conditional-export object order independently of condition membership. Hash all
root/extended config, effective options/provider defaults, source/lib/package
inputs and correction output. Production additionally implements project-reference
and failed-lookup/directory invalidation, which the scratch snapshot does not prove.

## Commands and gates

Implement these package scripts and corpus runner:

```bash
npm --workspace @korda/typescript-extractor run test
node tests/JavaScript/Bindings/Extraction/verify-real-packages.mjs
node tests/JavaScript/Bindings/Extraction/verify-native-adapter.mjs
node tests/JavaScript/Conformance/run.mjs --suite ts-extract --configuration Release --require-generated
```

The shared runner belongs to JS-VALIDATION; fixtures label this module's native
Checker/declaration lane explicitly and do not claim a C# compiler result. Any
additional compiler-generated lane must include real compiler provenance.
The corpus installs exact versions/integrities from a maintained test lockfile.
Do not run third-party npm application code to infer declarations. After a warmed,
unchanged request there must be zero rewritten graph outputs and zero repeated
declaration traversal beyond hash checks; a one-file declaration change invalidates
only its recorded dependents. Track cold/warm time, memory, graph nodes and bytes.
Cancel returns within the documented service budget; repeated sessions must leave
zero owned child processes. Establish performance baselines before accepting a
native-adapter replacement, rather than assume Go is always faster.

Record package integrity/source provenance, actual corpus outcomes and resource
results in the product task review. Raw logs/caches stay outside document repos.

## Third-round original type-declaration corpus

Reconstruct Design R3-N03's 60 concrete aliases from the pinned conditional,
mapped, variadic-tuple and template-literal conformance files, retaining exact
AST type/interface dependency closures, original spans and file hashes. Exported
aliases are an adaptation; excluded executable bodies and intentional assignment
errors mean this is not the complete TypeScript upstream harness. Five additional
exact-optional/readonly/null inputs remain separately counted.

For optional tuples query the actual property symbol's declared/write type and
retain the checked read view separately. Do not remove undefined by string
processing. The executed graph has 65 roots and 131 type nodes with no unresolved
replacement types. Product acceptance still requires canonical C07 identities,
protocol serialization, upgrade regressions and open variadic/type-scope coverage.

R3-N07 retains a concrete automatic-extraction regression: type-only re-exports of
React Router Path and Zustand StoreApi previously became false any without a
source diagnostic. Resolve the export Alias through the public Checker API
before choosing declaration type/value lookup, and preserve both identities.
The repaired four-root/28-node graph has no any or unresolved type. Its open
StoreApi remains extraction evidence; do not silently claim a general open-generic
facade. Ten C# checks and direct original-package execution validate the selected
route projection independently of the graph inspection.


R3-N09 additionally connects the real Checker to the existing C07 BindingGraph
records and an independent Contracts-only consumer. Record actual provider-file
hash, parsed effective/additional options and every source/config/library/package
input. The closed producer rejects actual upstream declaration diagnostics; the
TS2304 dependency fixture must not publish a canonical graph or become an
intentional-any success. Source-offset, unrelated-export and checkout-relocation
controls use fresh Checker processes and preserve the expected identity/content
distinctions. This is a closed producer profile, with full symbolic variants,
generic scopes, failed-lookup watchers and service cancellation still pending.

The N09 repair uses a separate actual Checker program for all four predicate
kinds (five signatures, including targetless assertion) and same-name exports
from two modules. Preserve module/export identity before any flattened research
root table, and retain exact predicate fields through canonical serialization.
The canonical producer now emits the documented closed content identity; its
independent .NET consumer recomputes every type/signature digest, including
recursive edges and exact literal payloads. Do not substitute a prefix/length
check for identity validation. Source perturbation and relocation controls were
rerun against this corrected profile.

R3-N10 uses real exported const instantiation expressions to close the original
Zustand createStore over an object state and number, with an empty mutator list.
Official TS emission and runtime reference comparison must show that the aliases
are the original import, not authored factory bodies. Preserve that narrow alias
admission and the actual Checker call signatures. Expand a non-root intersection
before serializing EffectiveShape; the initial empty-shape counterexample
accepted an invalid C# initializer while TS2345 and the actual library rejected
it. Retain the eleven-root/41-type graph and the 194 actual input hashes without
claiming arbitrary open generic or middleware coverage.

## Fourth-round managed/native exception composition

Design `runtime-managed-native-eh-round4.md` records the current finite research route.
Use the actual TypeScript Checker to validate the selected PlainSubscribe and narrow MergeState aliases against the original provider functions. Retain both the exact merge parameter BindingTypeId and its resolved closed state carrier; a matching display name or flattened root table is insufficient. The actual Program has 85 source files and 88 read inputs, producing eleven types and four signatures.

Actual TS emit and a separately generated runtime alias have different provenance. The executed alias imports the pinned original emitted provider and exposes the same function references; it is not relabeled as TS emitter output. Preserve exact source/config/package identities and the independent C07 consumer gate. Partial state, updater callbacks, selectors and open generic declarations remain outside this finite selection.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round returned-native-callable source and lifetime evidence

Design `runtime-returned-native-failures-round4.md` records this finite source/admission/execution result.
Retain the actual checked-project and emitted-source distinction in Design runtime-returned-native-failures-round4.md. One TypeScript 6.0.3 checked project reads 77 source files plus one resolution input and emits two real ESM files; the selected subscribe is the exact imported function alias. The independent audit's two isolated transpiles have two internal single-file Programs and emit checker/resolver work, despite no additional checked project. Join complete options, compiler entry bytes, actual input keys/integrities and emitted static import. Preserve the first reader's unread-package refusal and same-graph correction; never inject an unread package file or treat authored native failure as npm behavior.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round pending-cleanup and finite source-control evidence

Design `full-stack-pending-cleanup-round4.md` and `runtime-returned-native-failures-round4.md` §12
record separate native and frozen-core admission evidence.

The finite frozen-core source controls preserve actual Checker authority while testing downstream associations. N02 redirects the selected module/input content away from its selected-source pin; N03 adds a uniquely keyed second association with the same actual authored source. Both independently fail the intended source relationships after ordinary digest refresh. The negative C07 graphs are constructed controls, not new Checker extraction results. Compiler versions, arbitrary input equivalence and general import graphs remain outside this seven-definition study.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.
