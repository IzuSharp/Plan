# JS-MODULE-LINK — semantic module resolution, ABI and format planning

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Canonical declarations are Design `public-contracts-core.md` and
`public-contracts-backend.md`, compiled in the single provider-free
`Korda.JavaScript.Contracts` assembly. The algorithm documents explain invariants;
the canonical units supply the complete signatures. Foundation seeds each complete
file once and transfers it to the one declared owner; consumers never duplicate
or edit another owner's shared records.

Implement JS-C04 v0.2.0 candidate section 5 from Korda-Design `e548e95104b33f670cf9cb7242e44a47b1fc0c0f`,
`docs/korda-react/compiler-backend.md`; consume JS-C01/03/05/06/12/14/15.
The canonical internal output is ESM with separate semantic artifacts and
declarations. Optional CommonJS/AMD/UMD adapters are already selected mature
transforms, not a new compiler architecture decision.

Start dependency: **JS-FOUNDATION** using seeded records and exact frozen module,
descriptor and external-binding fixtures. Acceptance dependencies: **JS-IR,
JS-DECLARATIONS, JS-INTEROP**. Foundation transfers owner files after its seed
gate. No dependency on full frontend, optimizer, build host or Babel is needed
to implement graph resolution; integration closes their combined path.

## Exclusive files and source anchors

Own `src/JavaScript/Korda.JavaScript.Linker/`:
`Artifacts/ManifestReader.cs`, `ManifestWriter.cs`, `SymbolIndex.cs`,
`Resolution/ModuleResolver.cs`, `ReferenceBinder.cs`, `AbiCompatibility.cs`,
`Graph/ModuleGraph.cs`, `StrongComponents.cs`, `InitializationPlanner.cs`,
`Dispatch/DispatchRequirements.cs`, `Runtime/HelperImportPlanner.cs`,
`Output/ModulePartitioner.cs`, `ExportNamePlanner.cs`, `FormatPlan.cs`,
`Linker.cs`, `LinkDiagnostics.cs`; plus `tests/JavaScript/Linker/` and
`tests/JavaScript/Conformance/Fixtures/module-link/`.

Kotlin 2.4.21 / `9180ce6a7a7d3627f88b424717583f28ddca052d`, Apache-2.0:

- `compiler/cli/cli-js/src/org/jetbrains/kotlin/cli/pipeline/web/js/JsIrLoweringPipelinePhase.kt`:
  JsIrLinker symbol binding, unbound-symbol check and module ordering.
- `compiler/ir/backend.js/src/org/jetbrains/kotlin/ir/backend/js/transformers/irToJs/IrModuleToJsTransformer.kt`:
  export collection, fragments and whole/module/file granularity.
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/ir/KotlinJsIrLink.kt`:
  separate KLIB inputs/linking from source compilation.

Reuse the graph/link-stage techniques. Korda's artifact/symbol/runtime ABI and
CLR initialization semantics are independent implementation, defined by C03/05.
The direct-dependency Babel format source pins are in JS-EMITTER, not copied here.

## Inputs, outputs and algorithm

Implement the canonical `IModuleLinker.Link(LinkRequest, CancellationToken)`.
`LinkRequest` supplies VerifiedModules, qualified roots, profile, runtime ABI,
native capabilities and optimization policy. `LinkResult` returns verified
modules, qualified reachability reasons, diagnostics and the link hash.
SymbolBindings, SCCs, dispatch/initialization and partition plans are internal
algorithm structures, not competing public LinkResult declarations. JS-EMITTER
owns the complete shared BackendContracts.cs file; this worker reviews it.

1. Validate manifest content hashes and schema/compiler/runtime ABI/profile
   compatibility. Assembly identity, public ABI and actual implementation
   availability are distinct. A reference-only assembly cannot claim a runtime
   implementation merely because Roslyn bound against it. Exact BCL source-port
   and generated-codec substitutions resolve after binding and before closure;
   keep original managed symbol plus selected managed body identity/hash.
   These mappings are not native-call adapters.
2. Index canonical keys before resolving references. Match definition + type/
   method arguments + ref/calling-convention/slot shape. Never match by simple
   name. Collect all unresolved/incompatible references with source and provider
   identities; do not let DCE hide an invalid symbol binding.
3. Build module SCCs with Tarjan. Freeze identities for all declarations in each
   component before materializing references. Topologically order SCCs and
   acyclic class base relationships; descriptors can hold deferred references
   for metadata cycles. Check that a retained initializer cannot read an eager
   ESM binding through its temporal dead zone.
4. Import actual JS-DECLARATIONS descriptor/dispatch requirements and preserve
   constructed generic static-state identities. Represent EnsureTypeInitialized
   separately from module import order. Retain initialization effects/failure
   paths as explicit DCE dependencies.
5. Freeze PublicAbiModel and JS/TS export names from actual JS-INTEROP output.
   Public methods/callbacks/returned native-visible objects create root policies.
   Diagnose duplicate exported names/default exports according to granularity.
6. Collect symbolic runtime helper requirements; map them through the versioned
   helper manifest and deduplicate imports per file. No unconditional BCL import.
   A missing helper implementation is KJSBE0005 with the requesting operation.
7. Plan native imports from resolved package descriptors: named/default/namespace/
   side-effect, condition set, version and global mapping. The compiler does not
   resolve npm by text guessing. Produce explicit per-specifier importInterop
   data for optional module transforms.
8. Partition retained-ready declaration groups using stable module/file IDs.
   Development stability is preferred; production bundler chunking is downstream.
   Dynamic-import entrypoints stay separate lazy roots. Do not merge them into
   an eager application initializer just to simplify linking.
9. Plan ESM or requested format outputs. UMD/plain require explicit globals;
   dynamic imports require a declared compatible loader/bundler strategy.
   Dual ESM/CJS packages select a canonical implementation instance or diagnose
   identity duplication; mutable managed state is never copied into a facade
   snapshot while claiming live semantics.
10. Emit deterministic resolved summaries/manifest data. Actual file publication
    occurs atomically with emitter/build results; linker failure publishes none.

## Acceptance fixtures

| Module graph | Exact expected behavior |
|---|---|
| Two assemblies both define `Example.Counter` | Distinct types/static state and exact referring symbol bindings |
| Generic interface + explicit implementation + static-abstract requirement | Correct constructed slot/dictionary requirement; no overload-name collapse |
| A→B→A metadata cycle with acyclic class inheritance | Finite SCC, deferred metadata references and no eager TDZ dependency |
| Cctor recursion/failure descriptor | Initialization state machine retained as C05 operation, not replaced by import order |
| Missing method, changed ref kind, wrong generic arity, incompatible runtime ABI | KJSBE0004/0005 with both identities and origin, no successful plan |
| Library exports a callback-bearing object with no internal caller | Public reachable-member policy retained for DCE |
| Arithmetic-only module | Only required numeric helpers/imports; no Decimal/Task/reflect dependency |
| Side-effect-only npm import | Preserved explicit import even if no value is bound |
| File-level named API versus default import metadata | Different output plans; mismatch not silently coerced |
| Two independent default exports in whole-program mode | Deterministic collision diagnostic or explicit caller-selected granularity, never runtime surprise |
| Missing UMD global, CJS loader-incompatible lazy entry | KJSBE0006 with exact missing metadata/capability |
| Dual entry with two independently instantiated runtimes | KJSBE0007 until canonical-instance facade is supplied |

Use actual descriptor and PublicAbi producers for this task's acceptance, as
listed in dependencies. Frontend/printed runtime execution belongs to combined
integration; graph fixtures must preserve their provenance labels.

## Future commands and costs

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Linker/Korda.JavaScript.Linker.Tests.csproj -c Release
node tests/JavaScript/Conformance/run.mjs --suite module-link --configuration Release --require-generated
```

Graph indexing/SCC work is O(nodes+edges), excluding canonical sorting and
explicit dispatch-set work. Test 10/100/1000-module graphs with shared dependencies,
cycles and missing references. Instrument each manifest read once per content
hash and each edge once per graph pass. Unchanged public ABI produces unchanged
declaration hashes/names. Record baseline timing/memory and reject unexplained
>15% same-fixture regressions; avoid per-reference complete assembly scans.

Return resolved-graph/hash vectors, semantic initialization/import policies and
actual validation results. JS-DCE consumes this graph; JS-PACKAGES/JS-BUILD own
distribution/orchestration without changing its meaning.

## Round-three independently compiled assembly evidence

Design toolchain-validation-round3 TG-R3-05 runs ten actual separately compiled
DLLs through per-PE import, scoped linking, generated JS and the original .NET
assemblies. Its 45 inputs pass ordinary/optimized Node and Linux Chromium paths.
Reconstruct its generic codec/interface, shared closed-generic statics, same-name
twin types, boxed struct/ref alias, cross-module exception/async, module initializer
and reciprocal metadata-reference cases. The three negative controls remove
Contracts, remove Codecs and supply a real alternative implementation under the
same assembly identity; all fail before emission. Identical repeated input can
deduplicate without adding methods.

The experiment caught display-name/identity mixing, missing Type.Equals, derived
exception initialization, missing async implicit DCE roots and hardcoded module
initializer identity. Preserve their exact fixes as shared mechanisms. Product
identity uses full ModuleIdentity and load scope; the temporary one-scope hash
prefix is not its schema. This lane emits one linked JS module, so independent
ESM partitioning/lazy chunks and multiple load scopes still require this packet's
own acceptance. Neither the 45 cases nor provenance hash admission is an
incremental-cache implementation.

FS-R3-E03 adds four real serializer assemblies and repeats 152 stateful inputs
through independent STJ/generated-.NET/ordinary/optimized/browser lanes. The
first link incorrectly followed a managed fallback body after an exact native
provider had been selected. Implement selection after verified import but before
body reachability. Preserve method identity/signature and traverse the selected
implementation's declared dependencies; do not erase active user dependencies or
add open-world reflection roots to hide the failure. Its ten admitted Bridge
methods, 69 unchanged managed records and injective three-type private ABI
relocation are reconstructible in Design `full-stack-validation-round3.md`
section 7. Missing/duplicate provider and attempted user-factory replacement
controls all reject. A provider's managed callback/allocation/initializer roots
must remain explicit; this finite relocation is not general type unification.

### E06 owning-module initializer repair

Every owned type record must identify its actual defining module's initializer
when that module has one. Resolve that association using the same scoped method
identity as the imported `<Module>::.cctor`; name-based source substitutions are
not an identity source. In a producer adapter, require each expected syntax edit
to match exactly once. The preserved old adapter silently matched its initializer
anchor zero times after new type facts were inserted, while still emitting
otherwise plausible metadata.

Retain the initializer dependency edge from each reachable owning type before
optimized reachability is computed. Runtime initialization continues through the
existing per-module/type state machine, including recursion and cached failure;
do not add a second startup cache in the linker or JS wrapper. Validate a genuine
cross-module call whose result depends on the initializer running, alongside
same-named external types and generic Type.Name observations.

Design full-stack-validation-round3 §10.4 independently repeats the original
three PEs and both private metadata producers. The old ordinary/optimized JS
outputs return zero for both initialization-dependent calls; corrected outputs
match native 17 and 29 and the three name results, with zero residual frames.
The linked graph has zero old versus six corrected initializer edges for those
two actual initializers. This private producer/linker repair keeps its own
publication identity. The separate fresh composed E04–E07 publications now pass
actual native/Node/Chromium execution and independent review in §12, including
required E06/E07 layout unions. Future core changes and product integration
retain their affected publication-freshness gates.

## Clean-environment public-C03 ESM continuation

Consume Design `toolchain-validation-round4.md` sections 3–8. The new evidence
uses real BoundModule/RegionBody transport and separate static ESM modules, not
the earlier broad typed-CFG transport. Reconstruct g1/g2 private-body and g3
signature changes plus the actual reciprocal metadata/cctor fixture. Keep managed
cctor state independent of ESM evaluation and preserve the complete cached
TypeInitializationException/inner-exception record.

Manifest production must derive provider dependencies from actual verified C03,
join actual PE hash/MVID and per-module semantic hash, and bind output bytes to
the exact emitter receipt. A truthful assembly identity and recomputed output
hash alone are insufficient. Loader admission compares resolved host policy and
namespace registration/recipe after import as well as output bytes before it.
Each physical URL belongs to one immutable content revision. Parent query strings
do not version sibling imports.

Register each complete imported dependency group synchronously and atomically.
Staged bodies cannot execute. Validate exact owner/dependency closure at commit;
an installation failure discards staging and permanently invalidates the complete
runtime generation, including previously exposed callable handles. The recorded
five independent counterexamples must fail at their intended boundaries. Preserve
private-body byte stability for unrelated modules and new-runtime isolation for
pending old-generation requests. These fixtures do not accept arbitrary ABI,
state-preserving hot replacement or Browser/Worker memory semantics.

### Shared values-core affected replay

Design `toolchain-validation-round4.md` section 12 reruns these actual C03/module
fixtures on the frozen values/numeric recipe `r4-c03-emitter/3-values`. The
manifest writer now requires that exact version in validation and recomputation;
its remaining source rules and the loader bytes are unchanged. New public-C03,
PE, verifier, output and runtime hashes are joined afresh rather than copying the
first scalar publication's receipts.

Four native/generated g1/g2 routes, four generation/upgrade controls, all 22
authored refusals, four real cycle routes and eight real workers/four scenarios
pass. The coordinator also executes the unchanged seventeen independently
authored assertions and eight baseline routes under new output paths; this is
not another author's new review. The complete review is
`a6071371a7783ec2295f6088b427583e93038ee625639c69c1065220852a189b`.
All eleven frozen core assets remain unchanged. These are affected integration
regressions, with no additional scenario credit, new Browser success or complete
ABI/state-preserving replacement claim.

The generated-values increment further proves why layout providers belong in
the public semantic dependency closure: an intermediate module containing a
foreign nested struct must require that defining module even when no method call
crosses that edge. Missing/stale public TypeShape dependencies are independently
rejected, and omitting the actual provider at runtime prevents transaction commit.
After rollback, staged modules are absent and the failed generation is invalid.
Keep this dependency in ordinary and compact artifact manifests, using the same
registration transaction and runtime type/layout caches.

## Fourth-round returned-native-callable source and lifetime evidence

Design `runtime-returned-native-failures-round4.md` records this finite source/admission/execution result.
The returned-callable publication adds explicit source-kind provenance to the native recipe domain. Join selected module and exact dependency roles to a real compiler/source/output/import receipt. Recursively pin the actual compiler entry, both sources and both outputs, together with the receipt/header; rehash before and after emission and preserve declared/real path association. The resulting seven native provenance files are separate from the nine actual ESM sources returned per RF target. Verify the generated-binding to selected-module edge, the selected-to-authored edge and returned byte hashes. Basenames, suffix removal, matching export names or arbitrary receipt hashes cannot substitute for module and physical-content identity.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round retained-reader native C10 and HTTP evidence

Design `full-stack-retained-http-read-round4.md` records this native input and its concrete generated obligations.
Preserve exact assembly/module identity when joining the retained-reader input to future compiler artifacts. The common native PE is compiled once, copied byte-for-byte to the HTTP runner's dependency directory and physically referenced by two caller sites; the HTTP runner is a separate new PE. Original STJ, HttpClient, Contracts, generator and compiler identities have distinct physical pins. Direct metadata inventories of both PEs include native harness/server and source-generated context code; they are neither a transitive generated closure nor an accepted manifest/proof. The current work emits no JS module or native-binding publication. Future linkage must resolve actual async/C10/body/converter dependencies without treating matching names, source comments or the native oracle as implementation artifacts.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round pending-cleanup and finite source-control evidence

Design `full-stack-pending-cleanup-round4.md` and `runtime-returned-native-failures-round4.md` §12
record separate native and frozen-core admission evidence.

P00 genuinely accepts and emits seven recursively pinned native provenance files after moving only a byte-identical compiler entry into an explicitly joined receipt. N05 then changes that isolated leaf without refreshing its accepted hash. The same actual proof, all 20 proof artifacts and six top-level native/header pins still pass, but consumer recursive freshness rejects the exact leaf before output creation. The drift remains retained; P00 is historical, not currently replayable against that leaf. This differs from semantic hash refresh and from returned runtime-module loads.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round explicit identity-tree representation

Design `identity-tree-round4.md` records exact structural identities,
completed codec and affected-component evidence, and remaining acceptance gates.

Module identity remains the six ordered text components of scope, assembly identity and module name; a symbol reference contains explicit module and symbol child frames. Preserve exact physical PE/MVID and semantic-hash joins when building the new module descriptor, dependency set and registration transaction. Do not let a shorter canonical spelling collapse nested owners, same-named modules, closed generic arguments or private member identity.

The new key representation changes sort order, filename recipe inputs and dependent hashes. Compare old/new modules by full physical identity and independently reconstructed keys, never by retained numeric IDs or renamed hash prefixes. Both target formats must install their complete exact descriptor/key sets under the new recipe. This migration does not alter module topology or establish incremental caching, hot replacement, multiple load scopes or new native provider acceptance.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Install the original module and exact CoreLib module with full physical PE/MVID,
semantic hashes and complete typed structural keys. Each module descriptor's
required modules, type/field/method keys and entry aliases must match the
independently admitted C03. Preserve the four explicit roots, eight bodies,
38 helper contexts and copied/identity type policies without relying on display
names or hash-only identities.

The new Consumer must select the actual corrected Verifier proof root across
all 27 artifact roles. Keep new immutable source/binary paths alongside the
original failed attempt; bind all publication formats to the same accepted
canonical, proof, recipe and module identities. Shared state-machine/interface
slots and nested generic ownership remain full identity contracts. Installing
a header or importing SetStateMachine does not establish runtime entry, a new
public API, an additional task or broad framework body availability.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

Unify the original System.Runtime MemberRef/facade route and the new direct Math
root on the same fixed physical CoreLib module. Verify complete requested and
loaded assembly identity, PE hashes and MVID before sharing that authority;
diagnostic names do not choose a provider. Keep the full explicit nested/closed
identity model and ordinary MethodBody dependency while retaining the separate
Math type-policy RuntimeAbi edge. Do not clone the CoreLib module or add a
duplicate Assembly-list requirement merely because Roots names its path.

Mandatory next batch obligation:

Restore all selected reference-to-runtime dependencies including exact forwarding,
nested owners and closed generic contexts. Distinguish type policy, helper
RuntimeAbi and managed MethodBody edges. Record unresolved physical dependencies
at their real stage; do not reconstruct a missing raw graph from aggregate counts.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Use the complete physical assembly/module/PE/MVID/MethodDef/signature/context tuple throughout roots, membership, scopes, admission and publication. Globally unique scope names include the discovery plan and batch identity; local ordinal names cannot collide across plans. Exclude previously frozen membership by exact whole-row and physical-context equality, and reject silent duplicate or new contexts. Share immutable provider authority without cloning a module merely because many roots name it. Actual module load/resolve evidence remains separate from static publication and native managed-assembly snapshots.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.
