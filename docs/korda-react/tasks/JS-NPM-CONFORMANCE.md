# JS-NPM-CONFORMANCE — Real generic npm and module-resolution conformance

Status: `planned_candidate`; implementation authorization: `not_authorized`.
Design revision: `962282510ecb0123532a889b9d3d37c0a5b993a8`; JS-C07 wire 0.3 and C06/C09/C13/C15 0.2 in the
complete Design public contracts and `interop-implementation.md`.

## Dependencies and exclusive scope

Start dependency: JS-FOUNDATION. Acceptance dependencies: JS-BINDING-GENERATOR,
JS-INTEROP, JS-DOM, JS-NODE and JS-MODULE-LINK. Frozen real-package graphs and
native oracles allow early development. Final acceptance must regenerate bindings
with the actual generator and execute consumer C# through the real compiler,
interop, module linker and host packages. Do not accept a model or native-only
control as that chain.

Own `tests/JavaScript/Npm/`,
`tests/JavaScript/Conformance/Fixtures/npm-conformance/`, and the private test
workspace `packages/javascript/npm-conformance/`. It contains package locks,
fixture modules and version/hash-scoped correction tests, not a parallel binding
compiler. JS-REACT-ECOSYSTEM owns rendered component-library tests. JS-INTEGRATION
owns shared product lockfiles/registration; this task owns only its private test
workspace lock. JS-PACKAGES owns local packing/provenance, and public publication
requires separate authorization. JS-VALIDATION owns the runner and evidence schema.
Do not change any runtime/library implementation to special-case fixture names.

## Inputs and provenance

The initial verified package set is TypeScript 6.0.3/7.0.2, Node 24.22.3,
Zustand 5.1.0, Redux Toolkit 2.15.0, Zod 4.6.7, TanStack React Table 9.3.1,
TanStack React Router 1.170.46, React Router 8.5.3, React Hook Form 7.92.0,
MUI 9.6.0, AntD 6.7.2 and Recharts 3.11.2. Resolve exact registry integrities
from the maintained lock; runtime and declaration versions are separate identities.
An npm gitHead is not asserted to prove the published tarball's exact source build.

Inspect and cite the actual package declaration/runtime symbols used, including
Zustand `createStore`/StoreApi/StateCreator, Redux Toolkit `createAction` and thunk
configuration, Zod schema input/output and parse results, Table `constructTable`
and row/column generics, route path-parameter inference, form value/path/error
types and chart callback/Props intersections. The current Table package uses
`constructTable`; old-version examples cannot define the fixture's contract.

Upstream declaration checking uses TypeScript's pinned official public Checker
and strict settings with `skipLibCheck:false`. The initial broad corpus exposed
nineteen real declaration diagnostics. Record them individually. Corrections must
match package version, input content hash, exact declaration symbol and expected
shape, preserve changed-source provenance and fail closed after an upstream
change. Uncorrected roots remain quarantined; they do not become a clean graph by
filtering diagnostics or substituting any/object.

## Algorithms and fixture organization

1. For each package, record a source root, chosen export/closed type arguments,
   all resolver conditions and inputs, expected projected relationships and the
   native control. Run extraction, normalization, projection and C# emission as
   separate artifacts with linked hashes. A declaration-only result is a named
   evidence lane, not generated runtime success.
2. Compile actual consumer code using typed initializers, generic callbacks,
   readonly/optional fields and key witnesses. Run positive and individually
   failing negative sources through actual C#; compare TS assignability where
   applicable. The generated native adapter is selected from metadata, not the
   consumer or package name.
3. Execute the compiled consumer against the installed original library. Preserve
   receiver, overload/arity, arrays/views, callback identity, exception boundaries,
   Task/Promise and lifetimes. Compare results, trace and identity against a
   separately labelled native consumer of the same API and inputs.
4. A configured application TS module may close a library's generics or select a
   schema/route. Its implementation must actually call the upstream library and
   its declarations must be extracted by Checker. Record that adapter boundary;
   it does not prove the complete open library API and cannot conceal a
   library-specific compiler lowering.
5. Test conditional exports with independent import/require/browser/Node roots,
   NodeNext versus supported Bundler configuration, package subpaths, declaration
   augmentation/merging and paths mappings. Persist selected declaration and
   runtime entry identities. A resolution-config change invalidates extraction
   and dependent bindings even if source text is unchanged.
6. Validate peer ranges with their native ecosystem semantics, including disjoint
   OR ranges and prereleases. Changed package/hash/correction or unsupported host
   requirements produce actionable failures before successful publication.
7. Run both generated variants and required Linux hosts. Clean listeners, stores,
   streams, temporary files, servers and promises. Host/lifecycle instrumentation
   and zero EH activation checks are part of the comparator, not optional logs.

## Required real-package results

| Family | Required typed and runtime obligations |
| --- | --- |
| Zustand store | StateCreator generic preserved; get/set/subscribe, previous state, unsubscribe and callback identity; wrong state/callback type rejected |
| Redux Toolkit action/reducer/thunk | Payload inference, literal action type, reducer/state result, async success/error/cancel; invalid payload/constraint rejected |
| Zod/form validation | Distinct schema input/output, valid parse, structured failure and optional/null differences; invalid consumer type rejected |
| TanStack Table | Row/column/value generic relations, actual constructTable row access and computed cell values; wrong accessor key/value callback rejected |
| TanStack/React Router | Typed route params/search, actual matching/navigation and lifecycle; missing/wrong parameter/search type rejected |
| Generic mapped/conditional npm surface | Real closed extraction and key witnesses with runtime callback/result; no Any fallback after resource/constraint failure |
| Browser-native capability | Actual DOM event identity/removal and abortable fetch through generated native imports |
| Node-native capability | fs async content/abort, EventEmitter identity/removal and Buffer view-versus-copy through generated imports |
| Conditional exports and augmentation | Actual import/require entries match their declaration branches; augmented member is typed and present at runtime |
| Versioned upstream correction | Exact input accepted and tested; modified hash/out-of-range version rejected; original diagnostics retained in evidence |
| Peer range gap/prerelease and host mismatch | Exact compatibility diagnostic; no permissive interval flattening or browser Node-polyfill injection |

MUI, AntD, form and chart declaration constructs can be shared fixtures here;
their real React mounting, events, focus/layout, SSR and hydration are accepted by
JS-REACT-ECOSYSTEM. Do not count the same scenario twice merely because it appears
in both reports. Every report supplies DistinctScenarioId, lane and lineage.

## Final connected research inputs

Reconstruct R2-N11's six runtime scenarios and R2-N14's five separate callable/
index/server-condition scenarios in both variants. R2-N15 adds four Node cases,
eighteen resolver/config compile executions and three native condition controls.
The expanded npm C# compile corpus is thirty-three units (eight positive,
twenty-five negative); the original twenty are a subset. Keep the structural
thirty-case corpus and React rendering lanes separate. Hash compiler publication,
IR/binding/helper inputs and browser bundles before any runtime claim. The actual
router-core 1.171.39 conditional package is a separately pinned transitive input;
its server and client guards are intentional host semantics.

Include wrong index-read/write domains, same-prototype/different-receiver methods,
distinct-but-equivalent on/off callback declarations, and unrelated export
insertion as regressions. Only source-compiled consumers count in that lane.
The current scratch graph normalization/projection/runtime adapter is finite
research evidence; the canonical C07 protocol, incremental watchers and all
remaining open library APIs must pass their separate real implementation gates.

## Commands, acceptance and costs

```bash
npm --workspace @korda/npm-conformance ci --ignore-scripts
node tests/JavaScript/Npm/verify-declarations.mjs
python3 tests/JavaScript/Npm/compile-consumers.py
node tests/JavaScript/Npm/compare-runtime.mjs
node tests/JavaScript/Conformance/run.mjs --suite npm-conformance --configuration Release --require-generated
```

The private workspace must use the repository's actual lock/install protocol;
the command above is the intended scoped script interface, not permission to
install arbitrary latest versions. Source-generated JS provenance includes source,
compiler/runtime, binding input and helper closure hashes, semantic/lowered IR
and final artifacts. Failed compilation leaves no successful publication marker.

Report extraction/projection counts separately from compiled/runtime scenario
counts, and optimization/engine reruns separately from distinct capabilities.
Measure helper bytes, adapter allocation and callback/subscription retention
against direct native controls. Compatible calls add no per-call dictionary or
reflection lookup; explicit copy/validation/nominal/identity adapters have stated
costs. No-op regeneration changes zero files. A single passing library or store
does not accept the whole npm matrix; unresolved roots remain visible work.

## Third-round corpus and counting rules

Add Design `npm-round3-validation.md` R3-N01–N04 to the reconstructible research
baseline. Keep separate: 60 adapted upstream TS aliases and five targeted inputs;
25 C# surface checks; 21 tuple scenarios per output variant; three eligible React
regions and seven CFG negatives; eight Compiler browser configurations with 96
DOM pairs; four current-React configurations with 196 DOM pairs; and 29 native
boundary checks per variant, of which 22 execute source scenarios and seven are
explicit adapter/identity/scheduling controls. Node repetition is not another
feature, and a facade compile is not native execution.

Retain the forced opaque memo stale-state negative, original upstream declaration
failures and all remaining npm/package/host obligations. Admit current source,
provider, binding and bundle hashes before execution; a shared-provider change
invalidates earlier admission. The earlier compact-graph and runtime cases do not accept canonical C07
serialization by association; R3-N09 below tests its separate closed wire route.
Independent package distribution and full npm parity remain separate gates.

R3-N05 adds actual BrowserMain/DedicatedWorker and NodeMain/NodeWorker execution,
explicit DTO copy/buffer transfer/Int32 shared storage, a concrete managed Task
envelope clone rejection and 24 bounded root/profile decisions. It does not
establish arbitrary managed heap sharing or ServiceWorker support. R3-N06 adds
24 Checker roots, 94 nodes, eleven declarations and fifteen C# surface checks;
three real state/form/router lifecycle scenarios per Node variant and per browser
configuration; and six paired Dialog checkpoints in each of four configurations.
Retain the typed application adapters and independent direct-package controls as
separate inputs. A selected adapted entry is not a complete native-package facade.

R3-N07 adds the false-any type-re-export negative and direct bare-package route
imports. Count four extracted roots, 28 nodes, two declarations, ten C# consumers
and eighteen runtime inputs separately. Include the actual import-versus-require
package-condition counterexample in publication regression tests; a successful
run does not prove that a CommonJS-only hash closure admitted its ESM provider.

R3-N08 adds source-executed imperative/optimistic Hooks and native React server
streams, followed by hydration of the actual server HTML. Record stream API,
success/failure/abort branch, host, React environment and emitted variant. Compare
native controls independently, preserve stream/task ownership and validate zero
recoverable hydration errors, ref/subscription cleanup and managed frame cleanup.
These observations supplement the framework lane without increasing the count of
automatically generated npm declarations or claiming the remaining stable APIs.


R3-N09 separates actual canonical transport from the earlier compact-graph lane:
sixteen roots, thirty canonical types, two signatures, nineteen symbols and 245
inputs; eighteen generated declarations; thirty C# checks; 36 damaged-wire
rejections; two actual Checker source perturbations and a local relocation. One
actual TS2304 dependency diagnostic independently blocks canonical publication.
The executed 44 scenarios per Node variant/per browser configuration comprise
eighteen direct package inputs and twenty-six targeted native type scenarios.
The four old union false positives are contained within two runtime scenarios,
not added to that total. Verify the canonical/consumer/facade/compiler/bundle hash
chain before accepting the result. Full C07 variants, library coverage and
independent package distribution remain separately planned.

Retain N09's six independent review inputs byte-for-byte. The four malformed
record forms receive their structural diagnostics, while predicate retention and
cross-module export identity remain positive wire behavior. Eleven additional
identity controls test independent graph digest verification. A separate actual
Checker program supplies twelve exports/two modules, five predicates and seven
successful ordinary projections; explicit narrowing/ambiguous-export diagnostics
and C# wrong-field negatives bound that result. None of these controls is counted
as another npm library or added to the baseline 44 runtime scenarios. The reviewed
baseline was rebuilt and repeated in both Node variants and all four Chromium
configurations after the repairs.

R3-N10 adds original Zustand 5.1.0 createStore through actual closed import
instantiation expressions, rather than the N06 application entry. Eleven roots,
41 C07 types, eighteen signatures and 194 inputs produce fifteen declarations
and thirty C# surface checks. Each Node variant and each of two Chromium variants
executes thirty normal observations plus two explicit native declaration-violation
rejections, with zero retained frames/page errors. Keep reentrant Set iteration,
duplicate subscriptions, unsubscribe, updater/listener exceptions, initialization,
initial-state identity, callable metadata, NaN and signed zero in the corpus.
Five original upstream test call bodies execute five assertions in a separate
bounded native harness; do not add them to the generated count or claim the full
Vitest suite. Retain all three before/after boundary counterexamples. Independent
binding NuGet packaging and a new PackageReference consumer must be validated
separately from this source consumer and from general library package publication.

R3-N11 supplies that separate finite distribution route: actual local binding
NuGet pack/fresh restore, an installed buildTransitive manifest, new
PackageReference consumer and static import of the two real PEs. An independent
offline npm ci installs the original Zustand 5.1.0 tarball, whose actual integrity
matches both original/new lock entries and whose 52 files match the installation.
The generated consumer passes the same thirty normal observations and two domain
rejections in both Node and Chromium variants, with zero frames/page errors.
Do not count these repeated scenarios as new library semantics or a new Checker
inference. Retain exact assembly-qualified helper registrations, the real NU1004
locked-restore negative, 22 parsed-manifest/item controls and the publication's
359 distinct input hashes. General schema/multi-package/generic distribution
remains a separate acceptance gate.

## Fourth-round public open/closed binding boundary

Design `npm-round4-validation.md` R4-N01–N04 runs the real TS6 Checker and a
separate .NET C07 consumer against the shared 807-type aggregate 0.4.0, C07 wire
0.3. The new GenericAliasType preserves unused parameters/defaults independently
of the checked target. Retain 31 expected invalid-record/hash/legacy rejections,
ten real source variants and the independent review's six rejected records/two
legal sources. Do not count repeated validation or schema metadata as npm runtime
coverage. Unknown enums, orphan references, explicit this and repeated callback
binder traversal are mandatory regression cases; use binding KJSB1160–1184 rather
than the preliminary persistent-collections-range labels.

Eighteen actual AST specialization requests produce a 50-type public closed graph,
independently admitted before C# generation. Two packages, Core and Extra 0.0.4,
are packed locally; Extra consumes installed Core, and a new PackageReference
consumer compiles from their installed DLLs. Preserve eight byte-checked package
payload entries, both buildTransitive manifest items, lock integrities and actual
NU1605 version-conflict rejection. Retain 15 positive/13 negative C# consumers,
14 TS6/TS7 consumers and 16 native .NET observations with exact diagnostic codes.

These are authored type-only fixtures and managed facade probes. They add no
original npm invocation or generated-JS scenario to R3-N10/N11 and do not prove
general generic package distribution. The next lane must use a pinned mature
library's actual declaration roots and runtime, such as Zod 4.6.7 input/output,
transform, default/optional and mapped-shape relationships. Keep that library's
entry identity and integrity; recheck declarations without skipLibCheck, admit a
fresh public graph, compile real positive/negative consumers under TS6/TS7 and C#,
and compare actual native behavior independently. A configured application schema
is an explicit adapter boundary, never evidence for the whole open library API.

## Real Zod fourth-round increment

Design R4-N05 now supplies the next original Zod 4.6.7 batch. Fourteen configured
schema input/output roots use the actual public Checker with 171 inputs, including
95 Zod declarations, and no filtered diagnostics. The independent public C07
consumer admits 40 types before a fixed, reexecuted projection bridge generates
nine shape classes and five literal carriers. Keep 24 TS6/TS7 consumers, 28 C#
consumers, fourteen managed data observations and 22 original-Zod Node scenarios
in distinct lanes. The native loader records the actual bytes of 95 Zod ESM files;
a package name or unchanged public type shape cannot replace provider identity.

Retain default-versus-prefault callback traces, transformed input/output types,
ordinary optional present undefined, nullable required fields, partial/required
mapping, exhaustive enum-record keys, readonly mutation failures and discriminated
branches. A separate exactOptional source has CanOmit=true but a string write
domain: native explicit undefined is rejected, TS6/TS7 report TS2375 and C# reports
CS0029. Its two TS and two C# checks are separate from the 24/28 totals.

The real default99→100 source control has equal public shape but changed full
content and native behavior. An invalid configured-schema call yields TS2769 and
no graph; do not label this an original package declaration defect. Keep the four
independent review failures and fixes: case-distinct member collision, keyword
parameter, missing mutable-array carrier, and forged private projection facts.
Retain the subsequent three legal root-name failures and repairs as well: a C#
keyword, runtime carrier name and facade container name. Allocate over whole
scopes, keep ordinary unique names stable and preserve external-name mappings.
Seven actual member-value observations and three native source variants supplement
the compile controls; same-graph independent root re-admission/builds also pass.
Legal source changes must survive actual generation/build, while altered admitted
facts must fail before publication. Previous R4-N04 packages stay at their original
bytes; its bridge hardening does not authorize repacking a published local version.

The schema adapter is explicit. These new generated C# data shapes have not called
Zod through C06/C03 or executed as generated JavaScript. Complete native conversion,
array ownership/indexed presence, open library APIs and lifecycle integration
remain separate acceptance obligations; earlier generated Zustand results retain
their own original scope.


## Resumable React provider and transport increment

Design R4-N06 adds 28 native lifecycle instances across development/production and
Node/Web APIs inside Node, with 44 successful render API calls including four
complete-render comparison baselines. It retains four repeated-static-abort
failures on the original React/React DOM 19.3.1 package. Keep native execution
separate from R3-N08's compiled C# and browser counts. The Web API here resolves
to the same Node renderer, not an independently executed browser/edge provider.

Retain exact opaque checkpoint/source/provider identity through a new-process
resume, original boundary/useId identity and nonduplicated shell, resource hints
and bootstrap publication. Pre-shell abort can resolve an empty prelude with a
checkpoint; it is not equivalent to root render-error rejection. allReady is not
transport completion. The observed highWaterMark 64 destination buffers 263,299
bytes while a callback is held, so it is not a memory-budget proof. Web renderer
signal cleanup occurs after consumption in the exercised completion route.
Transport cancellation leaves application-owned work pending until explicit cleanup.

The independent single-boundary reduction has twelve second-abort Promise
rejections across original/JSON/new-process checkpoints, with zero uncaught or
unhandled process events and four ready-data completion controls. Do not erase
these failures because direct server resume succeeds. Upstream PR 37876 fixes
tracking and boundary identity, but merged source alone cannot admit a provider.
The actual isolated react/react-dom 19.3.0-canary-edae846a-20261125 pair contains
that fix and independently passes all four selected three-stage runs with the
same unchanged input. Preserve its experimental/nonbaseline status, full npm
integrities and the original 19.3.1 failure. No shared baseline pin is upgraded.

The further replay-above-slot branch in open PR 37974 remains unaccepted. Generated
C# static-result/postponed bindings, exact provider capability/version policy,
application/renderer/transport cancellation, resource limits and browser hydration
must establish their own implementation evidence. Product task status stays planned.


R4-N07 narrows the remaining canary boundary. Sixteen native processes exercise
synchronous/asynchronous interruption before a pending replay slot and two
positive controls in each configuration. Eight above-slot cases resolve with
null postponed state and client-recovery instructions; eight ready/inner-slot
controls complete or retain a further checkpoint. Preserve that actual original
provider failure and the open/unmerged status of PR 37974. A successful Promise is not
proof of successful server continuation. Gate that requested capability separately
from permission to fall back to the client, and do not add these native controls
to generated-C#/browser acceptance totals.

A separately labelled local adaptation applies three mapped algorithm hunks to
one copied development renderer file. In the same-input paired matrix, all four
development above-slot cases retain a checkpoint and complete; all four untouched
production cases keep failing. The original canary keeps all eight failures, and
both providers pass their eight positive controls. Keep the 32-process/76-call
comparison separate from the original sixteen-process failure record. Affected
N06 regression covers 28 previous instances/44 API calls per provider, 56 worker
processes overall, with equal lifecycle observations. Neither the local repair nor
these repeated checks admit a production or official npm provider. Retain exact
adapter/renderer/manifest identities and the original package integrities under
their distinct provenance; the copied npm lock does not authenticate patched bytes.
Independent review reconstructs the same candidate, compares all 85 package files,
checks the three mappings against the fixed upstream source and runs its own four
development abort/wake processes through ten API calls. Both abort continuations
and both direct wake controls complete. Keep the observed static-Promise versus
prelude-consumption listener cleanup boundary; this review adds no production or
browser acceptance.


## Nonempty Zustand selector endpoint: additional implementation prerequisites

Design `npm-round4-validation.md` R4-N08 uses the original isolated Zustand 5.1.0
package. Its 52 installed files match the official tarball, and Node records the
actual vanilla and middleware bundle bytes at load time. Keep the exact package
integrity, declaration chain and runtime entry identities; a child declaration
re-export does not create a same-named runtime module. Shared TS/Babel/React/Zod
pins remain unchanged. This new increment does not supersede R3's separately
executed closed factory and installed-package acceptance.

The requested initializer applies subscribeWithSelector<DemoState, [], []> to
{count:1,label:'one'}, and the actual Checker confirms the resulting one-entry
nonempty mutator tuple. Preserve the ordinary whole-state subscription and the
selector `<U>` subscription, including the same U in selector, listener and equality
positions. This endpoint becomes a public 25-type graph and a typed C# interface;
it does not establish arbitrary middleware-list algebra, persistence or React
integration. Generated C# invokes this new endpoint zero times through npm/C06/C03.
No newly generated JavaScript or browser execution is claimed.

Retain all twelve author scenario definitions in Design: independent number/string
selectors alongside the plain overload; the one-argument value-returning function
as a plain listener; immediate same-reference slice and idempotent off; immediate
setState before registration; immediate setState then exact-sentinel throw;
initial selector failure; Object.is NaN/signed-zero behavior; custom equality
retaining the last notified slice; and notification equality, listener and selector
failures with their different saved-slice transitions; nested registration inside
an immediate callback. Forty assertions include six loaded/provider identity
checks. State mutation already performed before a callback failure is retained.
The failed outer immediate subscription is not registered, but that fact does not
imply transaction rollback of separately completed effects.

The independently authored inner-after-throw control makes that distinction
concrete. An immediate outer callback installs an inner listener, sets 2/two and
throws. Existing/inner listeners continue through 3/three; inner off followed by
4/four leaves only the existing listener; existing off followed by 5/five leaves
none. Totals are outer/inner/existing 1/2/3 and event counts 3/5/6/6. A second group
subscribes one identical plain callback twice and observes cumulative 1/1/1 after
the update and successive offs. Repeating the same selector and selected callback
creates two wrappers instead: cumulative callbacks 2/3/3, selector evaluations
2/4/5/5. A foreign implementation must preserve registration and unsubscribe
identity, not deduplicate selector wrappers by the original delegate alone.
These two new review groups remain separate from the author count of twelve.

The author source matrices contain 25 TS definitions (15 positive, ten negative)
in both TS6 and TS7, and 27 C# definitions (13 positive, 14 negative). Preserve the
real callback-shape difference: TS permits fewer parameters and discarded value
returns for void listeners; the exercised C# forms are CS1593 and CS0201. Optional
argument undefined, optional property read and exact-optional property write are
three domains. The local C# carrier's absent/Some states do not prove actual JS
argument or property omission. The 24 managed observations exercise metadata and
local carriers/delegates, not foreign callbacks.

Keep the local extractor's omitted-undefined failure and corrected rejection of
the old graph, the old consumer's overload-scope refusal, and the authored overload
family whose old generated DLL built but whose caller failed CS0121. The fixed
projector refuses that valid C07 graph with KJSB1201 before output; it has not
implemented arbitrary overload resolution. A forged private snapshot is KJSB1183
only after binding it to independently recomputed typed facts. Do not substitute
hash-only rejection for semantic scope checks or count an expected refusal as a
successful original-library invocation.

The coordinator independently executes the complete frozen author driver in a
fresh output directory, compares the unchanged source/result identities and
checks each newly loaded DLL. Its rerun contributes no independently authored
case definitions. The separate legal-API reviewer compiles two TS6 sources with
five detached/plain/outer-U positive witnesses and the exact mutator tuple type;
that witness function is not executed. Its two native groups, original provider
and shared dependency checks pass without running the author's C07/C03/managed
suite. Preserve these review boundaries and their actual receipts. All product
task states remain planned; runtime conversion, callback ownership/error order,
new binding-package installation and generated-C# npm execution still need their
own implementation and independent gates.

## Fourth-round generated callback-fault evidence

Design `runtime-native-callback-faults-round4.md` records the new finite execution evidence.
Original Zustand dispatch is measured with its actual provider export and
separate reference callbacks/sentinels. In generated execution, A-first failure
stops B in that traversal; B-first side effects remain before A fails; releasing A
leaves B active. Runtime callback bodies come from C03, not the native reference.
Generated order evidence combines exact provider execution, deterministic body
effects and field/counter observations; there is no general instruction trace or
acceptance of selector/rest/optional/property-content/whole-package behavior.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round native-input failure evidence

Design `runtime-native-input-failures-round4.md` records the new finite execution evidence.
Use the unchanged original Zustand provider and retain the actual setState and
subscribe references. A raw nullable-carrier reference has no adapter guard and
must normally deliver C01 null pairs. Revoked-Proxy merge fails before delivery in
both reference and generated hosts. Recovery and post-off silence must use real
original calls; generated lanes must never load the raw reference listener.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.
