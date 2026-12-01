# JS-INCREMENTAL — content-addressed caches and semantic invalidation

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Canonical declarations are Design `public-contracts-core.md` and
`public-contracts-backend.md`, compiled in the single provider-free
`Korda.JavaScript.Contracts` assembly. The algorithm documents explain invariants;
the canonical units supply the complete signatures. Foundation seeds each complete
file once and transfers it to the one declared owner; consumers never duplicate
or edit another owner's shared records.

Implement JS-C04 v0.2.0 candidate section 7 and the JS-C12 build seam from Korda-Design
`962282510ecb0123532a889b9d3d37c0a5b993a8`, `docs/korda-react/compiler-backend.md` and
`compiler-ir.md`. Consume JS-C02/03/05/06/12/13/14. Frontend, lowered fragment,
print and downstream bundler cache inputs remain distinct; a timestamp-only
cache is not the selected design.

Start dependency: **JS-FOUNDATION** using seeded contracts and content fixtures.
Acceptance dependencies: **JS-MODULE-LINK, JS-LOWERING, JS-JS-AST, JS-EMITTER**.
Foundation transfers final-owner files after seeding. Do not depend on JS-BUILD:
the build host consumes this service, and making a reverse dependency would
create a cycle. Frontend/build integration acceptance is owned downstream.

## Exclusive files and exact upstream sources

Own `src/JavaScript/Korda.JavaScript.Incremental/`:
`Keys/FingerprintBuilder.cs`, `DependencyFingerprintBuilder.cs`, `ConfigurationFingerprintBuilder.cs`,
`Graph/DependencyIndex.cs`, `DirtyPropagation.cs`,
`Storage/ContentStore.cs`, `EntryManifest.cs`, `AtomicPublisher.cs`,
`Pipeline/IncrementalPlanner.cs`, `FragmentReuse.cs`, `GenerationLease.cs`,
`CacheDiagnostics.cs`, `IncrementalCompiler.cs`; plus
`tests/JavaScript/Incremental/` and
`tests/JavaScript/Conformance/Fixtures/incremental/`.

Kotlin v2.4.21, full SHA `9180ce6a7a7d3627f88b424717583f28ddca052d`,
Apache-2.0, source root
`compiler/ir/backend.js/src/org/jetbrains/kotlin/ir/backend/js/`:

- `ic/README.md`, separate frontend/backend work and cache organization.
- `ic/CacheUpdater.kt`, dirty files, import/export changes and repeated dependency
  propagation, including deleted files.
- `ic/HashCalculatorForIC.kt`, compiler/language/module/granularity/config keys.
- `compilerWithIC.kt`, tag-preserving lowerings and cached JS fragments.

Adapt the dependency/fixed-point algorithms, not KLIB encoding or Kotlin symbol
semantics. KV-03 actually changed an inline library body while leaving the app
KLIB unchanged and observed the new result. That failure mode is a mandatory
acceptance case here, not an optional performance scenario.

## Types and ordered implementation

Implement canonical `ISemanticArtifactCache` and `IInvalidationPlanner` using
`SemanticCacheKey`, typed `CacheFingerprint`, `CacheEntry`, `DependencyChange`
and `InvalidationResult`. Their declaration unit is wholly owned by JS-EMITTER;
this task implements the services. JS-BUILD owns the outer BuildRequest/BuildPlan
orchestration and consumes these services. Internal work/reuse plans may not
become a second public build contract.

1. Hash source/generated-source, relevant options, reference shapes and target
   profile, official emitter/importer implementation, PE/RVA/PDB inputs and exact
   source-plan correlation data for frontend keys. A source-presence/Props intent
   edit cannot reuse an old IL-equivalent native plan. Hash semantic body + pass versions/config + runtime
   ABI + external binding descriptors + observed dependencies for fragment keys.
   Hash retained/root set + names + format + emitter versions/options + origins
   for print keys. Runtime implementation/npm/assets/config feed downstream bundle
   keys, even if unchanged import text reuses compiler output.
2. Record typed dependency edges: Signature, Constant, Body, TypeShape, Metadata,
   ExternalBinding and Origin. Store the observed target hash on each edge.
   Canonical IDs and content hashes are different: a symbol can keep its identity
   while its body or ABI changes.
3. Maintain direct and inverse indices. On a changed input, compare categories,
   enqueue owners whose observed hashes changed, recompute summaries and continue
   until no new changes propagate. Remove stale edges when a file/definition is
   deleted. The fixed point cannot depend on visitation order.
4. A private non-inlined body change regenerates its own fragment and dependent
   chunks but does not rebind all callers. An inline/specialization dependency
   propagates Body changes. A new overload/constraint/closed case can invalidate
   binding even if an existing method's body is unchanged. A constant/default/
   attribute value can invalidate a caller without a signature spelling change.
5. Origin-only edits reuse semantic work and regenerate maps. Metadata/root-policy
   changes rerun relevant retention/link work. Virtual type-set changes invalidate
   closed-set/devirtualization proofs. Package/binding optionality or module-kind
   changes cannot reuse an incompatible ABI descriptor.
6. Read/write immutable content-addressed blobs with manifest checksums. Write a
   temporary file, flush/close, verify and atomically rename. Cache publication and
   output publication are separate transactions. Corruption/version mismatch is
   a miss; the tool never executes or publishes a partially valid record.
7. Assign a build-generation lease. Only the newest active lease may publish its
   output manifest. A canceled older watch build can finish a reusable immutable
   blob but cannot replace newer visible output. Concurrent processes can share
   completed blobs with atomic create/rename, not shared mutable IR objects.
8. Execute actual lowering, AST and emitter services for dirty units; reuse exact
   compatible fragments otherwise. Merge diagnostics and manifests in stable
   order. Record why every unit was rebuilt/reused without putting timings into
   hashes. Cache cleanup excludes blobs under active publication leases.
9. Provide deterministic clean-build mode that bypasses reuse. The acceptance
   harness compares clean and incremental behavior/declarations/diagnostics/maps;
   cache speed is never the correctness oracle.

## Required change-sequence fixtures

| Edit sequence | Required work and result |
|---|---|
| Initial build then no changes | Identical outputs; zero semantic lowerings, AST translations and print requests in the warm no-op plan |
| Private non-inlined callee body changes 41→42 | Changed callee result visible; unchanged callers not needlessly rebound; final output equals clean build |
| Inline library `x+1`→`x+2`, consumer source unchanged | Body dependency invalidates consumer fragment; result 42→43; no stale inline body |
| Add overload/change constraint/ref kind | Affected callsites rebind or diagnose; unrelated modules reuse |
| Native source-presence or UTF-16 attribute carrier changes with equivalent ordinary IL | Source-plan and binding fingerprint invalidates the affected seam; PDB position alone is not a semantic identity |
| Compile-time constant/default/attribute changes | Consumers observing that category invalidate despite stable source text |
| Struct field layout / generic interface / closed union case changes | Copy/dictionary/dispatch/exhaustiveness dependencies invalidate |
| Comment or line insertion only | Semantic hash/work reused, C# map locations updated |
| New public export/reflection root | Reachability/public declaration outputs update even if bodies unchanged |
| Remove a referenced file then restore it | Correct missing-symbol diagnostic, stale inverse edges removed, restored build matches clean |
| Change npm binding optionality/importKind or emitter/module target | Correct layer invalidation; no stale declarations/import syntax |
| Corrupt/truncate cache record or change schema/runtime ABI | Safe miss/rebuild; no successful partial record |
| Cancel build A, start newer B, allow A to finish later | Only B publishes; no stale manifest/code/map mix |
| Two independent processes publish the same hash | One equivalent completed blob; no corruption or lock leak |

The real source-generated integrated lane additionally changes source-generator
inputs, NuGet reference versions and MSBuild defines. It belongs to JS-BUILD/
JS-INTEGRATION, which consume this accepted service. Handcrafted dependency graphs
are labeled graph fixtures and do not claim frontend dependency extraction.

TG-R3-01/04 in Design `toolchain-validation-round3.md` now execute actual generator
input transitions: no change, semantically irrelevant AdditionalText edit,
semantic AdditionalText edit, AnalyzerConfig change and equivalent DTO whitespace
versus a changed property type. Generator identity qualifies every tracked step;
the classic and incremental SourceOutput reasons may legitimately differ.
Do not infer downstream semantic-cache reuse or regenerated source maps merely
from an unchanged generated-source hash. Preserve clean-build equivalence as the
oracle for those separate product layers.

## Future commands and quantitative gates

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Incremental/Korda.JavaScript.Incremental.Tests.csproj -c Release
node tests/JavaScript/Conformance/run.mjs --suite incremental --configuration Release --require-generated
```

Measure cold/no-op/private-body/public-ABI/inline/origin-only cases separately on
10/100/1000-module fixtures. The no-op invocation count is an exact gate: zero
lower/AST/print executions. Sparse private-body edits visit only recorded affected
dependency closure plus necessary global graph/root bookkeeping; no per-edge
rescan of the entire project. Record dirty-set counts, cache bytes, time and peak
memory. After a reviewed baseline, fail unexplained >15% same-fixture time/memory
regressions. A large warm speedup does not excuse any clean-equivalence mismatch.

Return all change-sequence equivalence results, dependency-reason examples and
crash/concurrency outcomes. Preserve cache schema and provider-version rules in
the public build contract. Temporary timing logs remain local; maintained Plan
conclusions state exact tested scope.

## Round-three measured cache implementation

TG-R3-08 executes thirteen validated typed imports of actual independent PE pairs
and compares all ordinary/optimized JS and maps byte-for-byte with clean output.
The measured backend performs 14 emits, seven optimized links and 16 map
transformations, with 12 semantic hits and ten map hits. All cached artifacts
repeat 156 runtime requests per variant without differences. The origin-only edit
hits both semantic entries, performs no link/emit and regenerates two maps.

Use Design toolchain section 9.3: implementation keys include all semantic IR,
source-semantic plans, exact implementation dependencies, roots, profile and
compiler/runtime identity. Origin and printer keys are separate. The research
fixture explicitly has no source-semantic plans; its removal of origin/source
tables, binary-input bookkeeping and sequence points is a tested whitelist, not
a generic permission to remove future C03 fields. This experiment reimports
inputs and measures backend reuse; it does not claim a cached frontend or PE
decoder.

Validate key/schema/payload hash on every immutable entry lookup. Flush temporary
writes, install by atomic put-if-absent, validate concurrent winners and require
deterministic equality. Corrupted code and map payloads were separately detected
and recomputed to clean-equivalent results. Preserve the broader required
invalidation matrix above; a tested two-project sequence does not accept every
source-plan, generic, npm, codec or public-C03 cache category. Coordinate output
publication with JS-BUILD rather than introducing another current-pointer owner.

## Executable wire implementation closure

FS-R3-E05 preserves a concrete stale-fingerprint failure: change a reachable codec
Write helper while ReadValue/WriteValue entry IL remains identical, and actual
native output changes. The earlier entry-only hash misses the change. The repaired
research closure includes the entire defining PE and actual selected helper,
provider, compiler and configuration inputs; its declared membership is checked
against the compiler publication. Deleting a provider and recomputing every
declared hash still rejects. Multicast factory fingerprints include all calls in
order, including the second call.

This conservative closure intentionally invalidates on unrelated PE/build-identity
changes. It is correctness evidence, not minimal cache reuse or deterministic Emit
evidence. Preserve these changed-callee/provider/multicast controls when refining
the existing stable-symbol dependency categories. Keep diagnostic/source artifacts
separate under the established cache contract; do not weaken transitive invalidation
to obtain a better reuse count. Design full-stack-implementation §13.7 defines the
versioned hash representation and explicit output-cycle exclusions.

## Clean-environment immutable ESM generation evidence

Design `toolchain-validation-round4.md` specifies actual C03 g1/g2/g3 artifacts.
A private Lazy-body edit changes only Lazy's emitted module bytes; App/Core bytes
and public ABI remain unchanged. A real signature edit changes the bounded ABI
and rejects an old consumer before lazy import. A request suspended before g1
import retains g1's value/state while a separate g2 runtime serves new requests.
This is generation isolation, not live state migration.

The emitter recipe fingerprints exact consumer, runtime-template, Contracts,
verifier, Babel parser/generator and format identities. Namespace admission checks
that recipe because a byte check can observe a newly written file while Node
returns a stale cached module at its old URL. Bind the complete graph to immutable
URLs and compare namespace semantic/recipe receipts. Do not include a whole-bundle
hash in every module, which would invalidate unrelated outputs. These obligations
extend the recorded incremental keys without rerunning closed TG-R3 process and
package suites or claiming the entire cache implementation is now executed.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

The changed-stage cache/reuse adapter remains unimplemented and unused; this campaign reuses exact unchanged authorities only. The following are future implementation and acceptance obligations. Key reusable evidence by complete physical input and context, stage-specific source/binary/profile/runtime authorities, dependency observations and schema/algorithm revisions. Keep unchanged compiler semantics distinct from changed orchestration. An exact immutable prior gate may be inherited without replay; a changed mechanism requires recomputing all affected dependency slices and downstream evidence. Record affected, provably unaffected and unknown cases separately. Do not treat matching method names, IL-only hashes, an unchanged root row or an author-generated cache entry as an independent reuse certificate. Unknown invalidation cannot silently become an unaffected result.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.
