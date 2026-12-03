# JS-EMITTER — isolated mature JS/declaration printer and maps

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Canonical declarations are Design `public-contracts-core.md` and
`public-contracts-backend.md`, compiled in the single provider-free
`Korda.JavaScript.Contracts` assembly. The algorithm documents explain invariants;
the canonical units supply the complete signatures. Foundation seeds each complete
file once and transfers it to the one declared owner; consumers never duplicate
or edit another owner's shared records.

Implement JS-C04 v0.2.0 candidate's `korda.emit/1` adapter from Korda-Design
`d48d1b88375e2018b77c16e8fd896f5fe0670c5a`, `docs/korda-react/compiler-backend.md` sections 3–4/8.
Consume JS-C03/06/12/13/15. Direct JS plus declarations is fixed; the printer
does not bind C#, infer managed runtime behavior or become a TS semantic frontend.

Start and acceptance dependency: **JS-FOUNDATION**. Foundation seeds the wire
records/interfaces/project files in final-owner directories and transfers them.
Accept this task with frozen, provenance-labeled wire AST fixtures and the real
provider. It does not depend on JS-JS-AST; that task later consumes the real
emitter, avoiding a circular acceptance dependency.

## Exclusive files and versions

| Owned path | Implementation |
|---|---|
| `src/JavaScript/Korda.JavaScript.Contracts/Backend/BackendContracts.cs` | Sole post-Foundation owner of emitter/linker/cache declaration unit; linker/incremental workers are consumers/reviewers |
| `packages/javascript/emitter/package.json` and package-local lock | Exact dependency versions and scripts; shared workspace lock remains with JS-INTEGRATION |
| `packages/javascript/emitter/src/index.mjs`, `protocol.mjs` | Framed worker, handshake, batch dispatch and diagnostics |
| `src/hydrate.mjs`, `validate-ast.mjs` | Wire nodes/literals/locations → validated Babel nodes |
| `src/print.mjs`, `module-formats.mjs`, `maps.mjs` | JS/declaration generation, optional transforms and source maps |
| `src/JavaScript/Korda.JavaScript.Emitter/EmitterClient.cs`, `FramedTransport.cs`, `WorkerPool.cs`, `EmitterDiagnostics.cs` | C# transport, worker lifetime, cancellation and result validation |
| `tests/JavaScript/Emitter/`, `packages/javascript/emitter/test/`, `tests/JavaScript/Conformance/Fixtures/emitter/` | Wire, syntax, execution, declaration and mapping fixtures |

Use Babel source release `v8.1.4`,
`fea299601299eac3eb60ec645617ce040b7ad3a7`, MIT. Actual npm pins are generator
8.1.4, types/parser 8.1.3; optional core/CommonJS/AMD 8.1.4 and UMD 8.1.2.
Do not assume all packages share the release number. Exact source symbols:

- `packages/babel-generator/src/index.ts`, `generate`.
- `packages/babel-generator/src/source-map.ts`, `SourceMap`, `mark`.
- `packages/babel-generator/src/node/parentheses.ts`, `BinaryLike` and precedence.
- `packages/babel-types/src/definitions/core.ts`, literal/operator validators.
- `packages/babel-plugin-transform-modules-{commonjs,amd,umd}/src/index.ts` and
  `packages/babel-helper-module-transforms/src/get-module-name.ts`.

Directly use these MIT packages; preserve notices in distribution. KV-07/09/10
are actual initial evidence: expression/map checks, six upstream exact-output
fixtures, strict TS6/TS7 consumers and twelve module-format assertions.

## Ordered implementation

1. Parse 4-byte little-endian length + UTF-8 JSON frames. Enforce declared 64 MiB
   default bound, exact request IDs and protocol/schema version. Stdout contains
   only framed responses; stderr is diagnostic. Reject malformed/truncated frames
   and reset the worker without publishing results.
2. Use canonical WorkerHello, EmissionRequest/EmissionResult, EmissionUnit and
   ArtifactContent. RequestId is a string; unit identity scopes local origins;
   artifact bytes are immutable. Handshake exposes roots/formats and exact installed
   versions. C# client validates them against the tool manifest before reuse.
   Spawn one persistent worker for a batch/project context, not per method.
3. Validate every wire node kind/operator/binding/location. Map to public Babel
   builders; there is no eval of input source strings and no provider AST object
   accepted as the wire contract. Reject TS-only nodes in JavaScript roots.
4. Hydrate BigInt from canonical decimal text. Preserve Float32/64 representation
   decisions made by JS-C05, including -0/NaN/infinity. An explicit raw-bit
   carrier/helper for a bit-observable NaN remains a call; the adapter cannot
   replace it with plain `NaN`. Use typed buffers only for the native-number
   literal representations already proven appropriate by lowering.
   Reconstruct exact UTF-16 units using the versioned canonical wire mapping,
   retaining unpaired surrogates for values/property keys. Validate identifier or
   module-name grammar separately; JSON UTF-8 encoding cannot replace code units.
   A Babel 8 BigInt node receives native bigint, not a Babel 7-style string.
5. Apply source origin file/line/column/name to nodes; embed only supplied original
   sources. Map synthesized nodes according to parent/unmapped policy. Generate
   v3 maps, range extensions disabled. No absolute worktree path leaks.
6. Generate ESM directly. For requested CommonJS/AMD/UMD, invoke the pinned module
   transform with `configFile:false`, `babelrc:false`, explicit importInterop and
   globals. `moduleId` is a plugin option in Babel 8. Do not enable loose or
   constant-reexport assumptions without an ABI proof.
7. Generate declaration roots using the same printer with JS-C06's explicit
   syntax model. Emit `.d.mts` for ESM and `.d.cts` for CommonJS as appropriate.
   Never derive public types from minified implementation text.
8. Return code/map/hash/diagnostics as a complete batch result. The C# publisher
   stages and atomically commits only successful batches. On timeout/cancel
   during a synchronous provider call, terminate worker, discard batch and start
   a fresh worker for later requests. A stale generation ID cannot publish.
9. Preserve input map composition for optional module transforms; a downstream
   bundler receives the original C# map. Test the worker under paths containing
   spaces and non-ASCII characters, and under arbitrary chunking of framed bytes.

## Acceptance fixture table

| Input | Expected result |
|---|---|
| `(2+3)*4`, `10-(7-2)`, `(-2)**2`, mixed nullish/logical syntax | Correct parentheses, reparses, expected execution; no accidental precedence rewrite |
| Int64 max BigInt, -0, NaN, infinity, quote/newline/astral/unpaired-surrogate strings | Exact values/code units after execution; no JSON precision loss |
| JS-C05 raw-bit NaN carrier/helper AST, including SV-09 negative NaN sign | Helper/bit payload preserved; no substitution with the host's default plain NaN |
| Invalid operator, unknown node, TS node in JS program | KJSBE0002 at node path; no emitted module |
| Generic identity, Promise, BigInt, required/readonly/optional/callback declarations | TS6 and TS7 strict/exact-optional positives pass; five KV-09 negative cases must be rejected |
| Named import + mutable count + named/default function identity | ESM/CJS/AMD/UMD each preserve count update and identity; missing global mapping diagnosed |
| `Model.cs` throw source fixture through ESM and CJS transform | Node mapped stack at the frozen original line/column; decoded mappings match exact source |
| Two EmissionUnits with equal local origin IDs, immutable returned artifact bytes | Each map uses its own module's sources; client mutation cannot alter a completed result |
| Six untouched upstream generator fixtures listed in KV-07 | Exact expected output and reparse; retain provenance/license |
| Interleaved partial frames, truncated length, wrong version, worker crash/cancel | Deterministic protocol error, discarded partial output, successful fresh-worker retry |
| Ambient `.babelrc` requesting unrelated transforms | No change, because ambient config is disabled |
| Ten repeated print requests under different absolute checkout roots | Byte-identical code and normalized maps; names/path policy stable |

Use an actual TS consumer with `@ts-expect-error`, not a textual declaration
snapshot as the only oracle. Use parser + execution for expressions, not a
printer reparse alone. Node stack checks and decoded mapping positions both run.

## Future commands and cost gates

```bash
npm --prefix packages/javascript/emitter ci
npm --prefix packages/javascript/emitter test
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Emitter/Korda.JavaScript.Emitter.Tests.csproj -c Release
node tests/JavaScript/Conformance/run.mjs --suite emitter --configuration Release --require-generated
```

The emitter suite's generated lane means produced by the real wire adapter;
it must not claim Roslyn compiled the hand-built AST. Full source-origin
compilation is accepted by integration/tooling.

Measure cold process start, warm batch hydration/printing/map generation and wire
bytes separately on 1/20/200-module fixtures. Exactly one worker startup occurs
for an unchanged warm session. Cap in-flight batches and release prior AST/output
buffers; memory must scale with bounded active batches rather than cumulative
watch-build count. Check 100 rebuilds for unbounded retained AST growth. Establish
same-runtime baselines and fail unexplained >15% warm-time/peak-memory regressions.
No Babel/TypeScript/compiler package is reachable in the emitted application
bundle. Printing does not add any application runtime helper by itself.

Return package pins/license notices, fixture provenance, exact commands and
provider-upgrade compatibility findings. Do not broaden a provider upgrade into
an unreviewed semantic IR schema change.

## Round-four static output and actual printer-content identity

Consume Design `runtime-rebuild-generic-null-round4.md`. The new finite compiler
uses a newly built 807-type Contracts DLL and real verified C03 wire 0.2 records.
It does not inherit the preceding compiler's 611-record results. The independent
consumer emits JavaScript functions and fixed control-flow blocks from public
RegionBody operations; its generated block switch is not a runtime IL or C03
expression interpreter. Babel prints ordinary and compact output, and both are
parsed again before publication.

Independent same-PE native and both generated formats pass 33 input records,
with 202 actual body calls in each JavaScript format. Preserve captured operand
order and explicit nonnull operations; the printer must not invent a nonnull
check for direct calls. Unsupported typeof(T)/ldtoken imports publish no C03,
so their 24 native observations supply no emitter execution credit.

The initial recipe bound package versions and the lockfile but omitted installed
package bytes. Recipe `core-rebuild-01/static-js/2-package-content` corrects that
by recording real paths, sizes and SHA-256 hashes for 165 resolved files and
fingerprinting their ordered path/hash pairs across eleven actual Babel packages,
alongside consumer, runtime template,
identity, Contracts, Protocol and Verifier identities. Preserve returned-source
load observations separately from CommonJS disk-only checks; the aggregate does
not claim to cover the entire host operating system.

Only consumer source changes in this correction. The same 33 input records are
actually replayed; all five canonical and five proof artifacts remain byte-identical,
while manifests and generated outputs carry the new recipe. The author also
re-emits the existing source-route publication and runs its same nine inputs in
both formats against preserved same-PE native output, with no new Roslyn or native
execution. These affected repeats add no distinct input or BCL-member credit.
They do not restore the historical framed-worker, maps, module-transform or
browser suites. Task status, authorization and dependencies are unchanged.

## Fourth-round typed original-package subscription evidence

Design `runtime-native-subscription-round4.md` records the current finite research route.
Compile actual public DelegateExpression and NativeCallPlan records into static
JavaScript functions and original ESM imports; runtime does not receive an IR
interpreter or fixture-answer table. Bind fifteen exact independent proof roles,
all selected provider/header files and the resolved eleven-package/165-file Babel
inventory into recipe identity. A Verifier change invalidates proof/recipe even
when C03 bytes are equal. Final independent five-schedule outputs and the older
33 fixed-PE records pass both formats, with source-load bytes and method/context
counts checked separately from host static-field observations.

This adds bounded research evidence and required implementation behavior; task
status and product implementation authorization remain unchanged.

## Fourth-round generated callback-fault evidence

Design `runtime-native-callback-faults-round4.md` records the new finite execution evidence.
Ordinary and compact static output each passes the four new schedules with 34
actual managed-body calls. The compiler/provider bytes and three recipe
fingerprints are unchanged, while the new canonical/proof, revision descriptors
and module source hashes identify the new fixture. Bind the exact actual artifact
and complete registration set even when recipe identity is reused. All 72 target
returned-source observations match disk; one emitter CJS disk-only observation
remains separately classified.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round generated managed-EH mechanism

Design `runtime-managed-eh-round4.md` records the current finite generated mechanism.
The new managed-eh-01-sync-i32 profile and bundle/proof version identify a separate
current core. Fingerprint actual protocol/verifier sources and binaries, both
project and build scripts, consumer/runtime sources, installed Babel content and
native provider/header content. Include every actual production verifier source;
a stale explicit source list must not hide a new semantic gate.

Final re-admission and emission consume the final Verifier identity even when
legal canonical bytes do not change. The two EH fixtures and five non-native
affected publications have one final recipe; foreign-shared has another because
its provider/header content differs. Preserve both actual identities and verify
the complete installed module descriptors and returned source bytes. Registration
and output fingerprints are not inherited from an earlier compiler or proof.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round managed/native exception composition

Design `runtime-managed-native-eh-round4.md` records the current finite research route.
The new research envelope/profile records the native exception host policy, including Linux Node, node:util/types.isNativeError and the pinned actual executable. Preserve builtin resolution/load evidence separately from returned file-source bytes; builtins do not have a fabricated standalone source-file witness. Fingerprint the real provider alias, original-provider dependency, package files, C06 header, C07 facts and final verifier artifacts.

New native, pure-managed affected and compatible native publications can have different real recipes under the same frozen core. Preserve those identities. For compatible old observations seal the two complete old/new callback-key pairs from actual ABIs and real metadata; do not truncate an ABI hash or normalize arbitrary keys. Old conversion/subscribe keys and managed identities remain exact.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round shared static switch and EH recovery evidence

Design `switch-eh-recovery-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.

One accepted publication is emitted once into ordinary and compact static modules using the actual pinned Babel files. Two fresh Node processes execute all eight rows per format with 23 managed bodies, 104 typed own-field reads and 98 EH events each. Keep recipe fingerprints, seven publication assets, actual returned-source loader observations and core/profile identities separate from runtime-call counts. The candidate's missing package manifests were found passively and restored from exact predecessor bytes before consumer execution; no consumer failure or new printer algorithm is credited for that preparation fix.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round saved-field and value-receiver evidence

Design `switch-state-flow-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.
Fingerprint the actual private profile 8 sources, proof and changed runtime while keeping public C03/Contracts stable. One consumer per legal publication emits ordinary and compact static modules with the pinned Babel 165-file/11-package closure. The new-six and retained-eight publications share derived recipe d269287b7f34e6d8a09565ba1afd268de6011211378fe7ef7c74596922b45a8b but have different canonical/proof/manifest identities; a recipe fingerprint is not a physical file hash.

Each target loads exactly five required ESM files with returned-source SHA equal to disk SHA; each consumer has thirteen file loads. Keep builtin and nonrequired CommonJS evidence distinct. The affected replay uses new full scope identities derived from its accepted publication, not edited old C03 or suffix normalization. No new Babel printer algorithm or broad emitter-format acceptance is claimed.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round ordinary argument and return value copies

Design `value-copy-boundaries-round4.md` records finite current-core execution
and its remaining source/metadata obligations.

Consume only the exact accepted canonical and its current Verifier proof, then seal the seven actual publication files before either target. The unchanged core's ordinary and compact outputs share the retained recipe identity while preserving their separate module bytes. Each target loads five returned ESM sources, six builtins and twelve resolve edges, including Runtime node:util/types; the consumer domain is 13/5/24 and the Babel closure is eleven packages/165 files. Keep CommonJS null-source observations distinct from returned ESM bytes.

This new input needs no core rebuild, recipe change or prior-suite replay. Preserve full framed identities and complete publication/toolchain joins when future serialization changes are considered. The 4,351,299-byte C03 and 1,183,988-byte ordinary fixture module are file sizes, not latency or allocation results. No abbreviated identity or weakened proof association is justified by those sizes.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original C10 disposal component

Design `c10-dispose-component-round4.md` records the exact original-PE
component, completed independent evidence and remaining acceptance boundaries.

The first consumer emits two ordinary modules, two compact modules, runtime, identity and manifest from the independently accepted canonical/proof, without opening a target PE or executing a managed input. Complete ordinary/compact token streams agree under bounded lexical normalization; runtime fidelity is checked after exact recipe substitutions and six individually justified redundant grouping removals. Required grouping remains, and identity.mjs is byte-for-byte the sealed source. Preserve these checks without treating arbitrary token omission as equivalence.

The declared Babel closure is eleven packages / 165 content files. Each target actually loads five ESM files, with both disk and loader-returned source hashes. Consumer loads twelve such ESM files and one CommonJS jsesc file whose loader returns source=null; that file has disk identity only. Keep complete resolve edges, declared dependency inventory and actual loaded bytes distinct. The actual module/runtime/manifest sizes are serialization facts, not execution-speed or memory measurements. No public emitter contract or new code-obfuscation/optimization result is introduced.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round explicit identity-tree representation

Design `identity-tree-round4.md` records exact structural identities,
completed codec and affected-component evidence, and remaining acceptance gates.

Bind the new private recipe to exact current Consumer, Runtime template, pure identity source, compiler/proof sources, package lock and executable. The pre-execution F01 finding demonstrates the cross-layer obligation: a new codec source present in Verifier proof must also appear in Consumer's exact trusted source-role list. Add the actual file without weakening role/path/hash/uniqueness/count checks; preserve the earlier source and finding.

Publish the identity module byte-for-byte from its reviewed source and join all module descriptors to the accepted C03/proof. Validate both complete ordinary/compact lexical streams, exact runtime recipe substitutions and narrowly explained formatting differences. Keep declared installed package closure separate from actually loaded ESM/CJS bytes, and retain source=null limits for CommonJS. New publication and loader results need their own actual receipts; preceding output hashes or source-only gates cannot fill that obligation.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Require the actual accepted canonical/proof and exact selected compiler source
closure: six Protocol sources, thirteen selected Verifier sources and eight
fixed roles, totaling 27 proof artifacts. An immutable corrected Verifier needs
matching Consumer whitelist paths, binary/source hashes and a new recipe input;
an old accepted path cannot stand in for it. Preserve original candidate/source
and failed admission history.

Join all seven publication files and three recipes to current Consumer, Runtime,
identity codec, package lock, toolchain and Node pins. Verify complete ordinary/
compact tokens and actual descriptor inventories. Compare Runtime with its whole
template after the two exact substitutions; inspect every formatting reduction
individually instead of assuming the old six pairs or ignoring parentheses.
Retain all declared package files and actual four-process load/resolve evidence.
CJS disk-only records, ESM returned-source bytes and new AST parsing are separate
claims. Larger-scope artifact sizes are not performance or codec improvements.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

Require the actual accepted canonical/proof pair, current Protocol/Verifier
binaries and complete dynamically selected Verifier source artifacts under the new
private 12-math-min-managed profile. Real bodies select ManagedIl before helper
routing, while helper headers remain bodyless. Keep all recipe, Runtime, identity
and declared package/loader bindings exact. No fixed old proof-artifact count may
omit a source. The actual proof has 27 complete artifacts. Actual
sizes/tokens/loader closure pass independent review; source-null CJS is disk-only.
These checks are distinct from behavior and do not measure memory/performance.

Mandatory next batch obligation:

Share source/build/proof/publication/package/loader review across each batch,
retaining per-method physical authority and stage results. Enumerate complete
source closure. Reuse unchanged successful stages by physical identity + mechanism
version + stage; keep real failures and changed source versions without replaying
unrelated completed experiments.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Publish only independently admitted canonical/proof pairs with exact source, binary, runtime, identity and loader bindings. The general coordinator may reuse unchanged C13 P/V binaries and the existing Consumer under explicit inherited authorities; it must not relabel them as a freshly built compiler. Preserve complete dynamic artifact joins and both format/token proofs for each new accepted scope. Static publication counts and bytes are separate from behavior method/case counts and product performance. Output manifests must remain immutable and attributable to their exact physical root and global scope.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.
