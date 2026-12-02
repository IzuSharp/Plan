# JS-INTEGRATION — Join real compiler, runtime, bindings and Full Stack workflows

Design baseline: [b4bd59c639f7db5ac36876c1c642ca3b407e263b](https://github.com/IzuSharp/Korda-Design/tree/b4bd59c639f7db5ac36876c1c642ca3b407e263b/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.

Design revision: 0.4 candidate; use the final immutable `design.commit` in the implementation graph and the complete public-contracts declaration units.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Integrate the actual public source-to-application paths and own shared project/dependency/test registrations after Foundation. A mock-based module pass cannot accept the combined product.

Use every graph-pinned contract and source inventory, not a fresh architecture choice. Primary controls are actual .NET SDK/runtime 11.0.100/11.0.0, Roslyn source `1324e1d34a0490454837a22370e75bbaeecffb87`, React `61aa00df822d0eb76d0362eb8b6fdd3527693efe`, TS6 `050880ce59e30b356b686bd3144efe24f875ebc8` plus actual TS7 package, and ASP.NET `1def4cdc07dc10fc267136060e3ef5c1a96d4a99`. Keep source and package provenance separate where research found a gap.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-LANGUAGE-COVERAGE, JS-REACT-ECOSYSTEM, JS-SHARED, JS-CLIENT, JS-SERVER, JS-DEBUG, JS-VITE, JS-PACKAGES.
Integration fixtures and registration can start from frozen contracts while module workers proceed. Final acceptance waits for every listed real module and the language inventory gate. The task must not become a dependency of its upstream modules; route fixes back to their owner and update contracts jointly.

| Files | Responsibility |
| --- | --- |
| `Fixtures/integration/` | Versioned scenario inputs/oracles and public compiler lineage |
| `Integration/{Library,SharedInvoice,ReactForm,NodeTool,Ssr}/` | Full normal projects and direct JS/.NET controls |
| Shared solution, package pins and suite registry listed in scope | Single-writer final composition; domain workers submit registration requests |
| `Integration/Failures/` | Cross-boundary negative paths and clean/incremental/package cases |

## Concrete implementation

1. Freeze exact accepted module revisions, contract/ABI hashes and package lockfiles. Reject a test double where a scenario requires an actual module.
2. Build a React-free generic/numeric library, export it to JS/TS and consume it from a second independently compiled C# module.
3. Build shared invoice rules/contracts and generated clients using the explicit Contracts -> pre-generation -> final consumer/STJ stages. Execute managed and Native AOT servers.
4. Build a typed React form/list with generic Props, state/context/memo/lazy/ref/portal, real Radix Dialog and TanStack Query. Compare with a semantically equivalent direct React application.
5. Build Node filesystem/events/streams and SSR/hydration profiles; validate ambient separation, cancellation and resource cleanup.
6. Exercise local build/dev/refresh/original-source debugging/production bundling/fresh package consumers and output exposure policy.
7. Run cross-boundary exceptions, including native host catch/finally around a reentrant C# callback, and Task/Promise transitions. Do not accept a local EH model as this integration result.
8. Record attributable diagnostics and regressions; repair in owned modules, then rerun only affected suites plus the final integration matrix.

## Diagnostics and negative behavior

Missing component, stale ABI, wrong host/type environment, direct component invocation, silent optional/union fallback, generator phase cycle, leaked internal exception carrier, precision loss or protected output fails integration. A dependency marked unresolved cannot be treated as ready because a small sample happens not to touch it.

## Validation and expected results

Execute every C13 integration scenario with both normal and optimized builds. Confirm same-source arithmetic/shared logic, real generated Props, strict positive/negative TS consumers, transitive server-only rejection, native server cancellation/streaming and real browser interactions. Include mixed C#/JS try/catch/finally/callback trace and string identity cases. Clean/incremental/package builds must produce equivalent observations.

Future product acceptance command (not a command executed by this document PR):

```bash
node tests/JavaScript/Conformance/run.mjs --suite integration --configuration Release --require-generated
```

Run correctness/resource and attribution smoke only; JS-PERFORMANCE owns finite timing campaigns. Inspect generated import/helper/object structure so no mandatory CLR, Wasm runtime, compiler/checker or alternate React renderer is silently introduced. An explicitly rooted dynamic-code interpreter is separately attributed; ordinary compiled methods must not route through it. Required semantic wrappers are reported, not erased to fake a zero-cost result.

## Round-two composition gates

Use focused cross-boundary fixtures to join the actual components. This research
round does not introduce a new medium-sized React application as a completion
condition. Existing small normal-project scenarios remain useful public workflow
checks; their visual success is never overall compiler acceptance.

The complete canonical region IR, pre-Emit source-plan consumption, exact member
algorithms, real npm consumers, public ABI declarations, source maps and actual
managed read/write/async codec bodies must join at the same accepted hashes.
A hand-authored IR fixture and an actual compiler-produced module are separately
labeled. Structural optimized JS and fallback control flow are inspected alongside
semantic observations; output size and scenario counts cannot establish parity.

Reconcile all domain registration requests here under one writer. A domain task
may run from declared doubles after Foundation, but final integration accepts
actual providers and their complete contracts. No separate domain-owned solution,
lockfile or parallel shared declaration registry is created.

## Delivery and coordination

Deliver the combined fixtures, shared registrations and concise real-module integration report in the future product workflow. This does not merge, publish or deploy the product. Performance and final coverage/release acceptance remain separate gates.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.

## Fourth-round native-input failure evidence

Design `runtime-native-input-failures-round4.md` records the new finite execution evidence.
Reuse a matching accepted fixture/C03/proof/publication for new input-only cases
without claiming another compiler run. C01/P01 add two definitions, not a replay
of earlier suites or BCL-member credit. A subsequent EH core changes identities
and must independently import, verify, emit and execute affected gates before any
cross-component claim; the frozen publication's receipts do not transfer.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round generated managed-EH mechanism

Design `runtime-managed-eh-round4.md` records the current finite generated mechanism.
Connect the actual Producer, independent public-C03 Verifier, Babel emitter and
shared Runtime under one final identified core. No stage may merely remove the
old EH profile prohibition or replace original C# bodies with expected answers.
Require both final legal EH canonical artifacts, final malformed-input refusals
and affected prior publications to use the same final Verifier source/binary.
Preserve the native-content-dependent recipe distinction when comparing outputs.

The original managed-only EH inputs and affected native subscription/callback
replays remain separate domains. Their success does not establish managed-origin
native error round trips, general exception transport or generated Full Stack
serialization. Continue those connected routes through existing contracts and
the complete language/BCL/npm/host register, keeping frozen earlier cores and
all historical failure identities intact. This remains bounded research with
all 75 implementation tasks planned and unauthorized.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round managed/native exception composition

Design `runtime-managed-native-eh-round4.md` records the current finite research route.
Join actual C07 admission, real C# projection/header PE, original IL import, independent C03 verification, Babel emission and the shared runtime. The current four native definitions exercise a generated managed protected region through original Zustand merge and generated callback cleanup, followed by correct outer search and exact error identity. Keep the original package functions and host store unchanged; separately identify the generated alias module.

The affected route uses nine fresh admitted publications: eight pure-managed fixed inputs and one explicitly compatible native dependency for the old fixture. Full metadata/API joins and two complete callback-key pairs preserve comparison meaning while the new closure changes. Keep all 75 tasks planned and implementation unauthorized. Continue associated-wrapper export/reimport/host-export, separately defined failing release, generic/reference behavior and generated Full Stack transport before extending acceptance claims.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round associated native error composition

Design `runtime-associated-native-errors-round4.md` records this finite connected evidence.
Integrate the associated-wrapper schedules under the unchanged final managed/native core, public contracts and native recipe, with exact original provider/function identity. Preserve the preceding 118-record publications under their existing receipts without relabeling them as a new execution or adding BCL credit. Continue the independently gated generic constructor/original-body composition, returned-native-callable failure and generated Full Stack transport before final acceptance. A successful finite composition or document CI does not close the full research register.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round generic lifetime import boundary

Design `runtime-generic-lifetime-round4.md` records this staged input and Producer evidence.
Require a genuine independently accepted successor publication before ordinary and compact formats each execute all five roots in order with retained static state. Compare complete scalars, non-null identity witnesses, error identities, closed owners, partial publication and cleanup, plus actual method/context counts. The generic lane is paused without a proof; nineteen produced bodies are not accepted generated records. Keep the ongoing returned-native-callable source/lifetime study and the unexecuted retained HTTP-reader cancellation/retry proposal as separate work, while preserving earlier publications and all product-authorization boundaries.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round returned-native-callable source and lifetime evidence

Design `runtime-returned-native-failures-round4.md` records this finite source/admission/execution result.
Record the complete authored-source path from actual checked TypeScript and independent C07 through a real bodyless binding PE/header, fixed C# fixture PE, one Producer, independent proof, static consumer and four RF targets. Two new definitions yield separate native reference and generated observation projections; no full CLR mirror is invented. Source-kind admission fixes only a necessary finite provenance/helper closure and preserves prior runtime bytes. Keep the four old associated A01-A04 definitions and their separately evidenced current-core compatibility targets distinct from RF new-definition credit. The paused generic Verifier and ongoing retained Full Stack async-reader work remain open; this finite synchronous result changes no task state, graph edge or product authorization.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round retained-reader native C10 and HTTP evidence

Design `full-stack-retained-http-read-round4.md` records this native input and its concrete generated obligations.
The new result closes one native C10/HttpClient reference composition while retaining the old E01 reconstruction as inherited behavior. Full compiled C# sources, two actual PEs, original providers, actual pending read/move/root gate, retained converter/options scope and enumerator-before-response cleanup are available for future generated comparison. This does not accept a generated async/client/codec/reader/Fetch chain. Continue actual Task/ValueTask state, pending cleanup result/error, Memory ownership, incremental JSON state, typed dispatch and admitted C10 host integration using those boundaries; the three pending-cleanup definitions are not completed evidence here. The separately paused generic Verifier lane remains untouched. Scoped deletion of 64 old duplicate JSON files preserves 64 witnesses and current assets but adds no technical coverage or product authorization.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round pending-cleanup and finite source-control evidence

Design `full-stack-pending-cleanup-round4.md` and `runtime-returned-native-failures-round4.md` §12
record separate native and frozen-core admission evidence.

The nineteenth publication joins two separately attributed research domains: PC01–03 native pending cleanup over the unchanged fixed C10/provider closure, and seven finite authored-source controls over frozen core 6. They add no generated Full Stack or switch acceptance, no BCL keys/rows and no public-contract change. Keep the pending async/interface/reader/codec/transport integration obligations with their existing owners and the bounded-buffer ordinary-client default. The separately paused generic Verifier lane is not resumed or bypassed. Product tasks, authorization and graph remain unchanged.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round shared static switch and EH recovery evidence

Design `switch-eh-recovery-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.

The shared profile7 path now reaches actual static ordinary/compact execution for eight finite switch/EH research inputs while keeping runtime and public Contracts unchanged. This restores a concrete current compiler path but adds no historical language matrix or BCL rows. The C10 MoveNext switch motivates the prerequisite; async bodies, awaiters/builders, ValueTask, reader/codec and transport remain separate unimplemented generated work. Preserve the ordinary client's bounded-buffer default and all existing task/graph/product gates. Do not reuse this recovery to resume the separately paused generic Verifier lane or claim an old193-row replay.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round saved-field and value-receiver evidence

Design `switch-state-flow-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.
Join finite Struct metadata, direct layout dependencies, public Locations/copy requirements, independent physical projection and concrete static JS using the actual frozen profile 8 publication. New-six generated work contributes one Producer/one legal Verifier/one consumer/two fresh Node processes. The old-eight affected batch contributes another normal Producer/Verifier/consumer and two targets, retaining original PE/cases/CLR bytes with a new scope and newly accepted public identities.

The combined per-format counts are fourteen records, forty-one bodies, 152 typed reads and 146 EH events, but only six definitions are new. Keep the two canonical/proof/manifest identities, distinct seals and actual retained-reference policy. No language/BCL union expansion, product authorization, general value/reference lifetime, full async C10 completion or resumption of paused generic/control activity follows. The follow-on by-value input remains outside this publication's completed evidence.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round ordinary argument and return value copies

Design `value-copy-boundaries-round4.md` records finite current-core execution
and its remaining source/metadata obligations.

Carry the same unchanged value-copy PE through ordinary CLR reference, current Producer/Verifier, accepted public C03, static consumer and two fresh targets. This increment adds six definitions and nine actual stage commands: fixture and harness compilation once each, metadata reader once, CLR once, Producer/Verifier/consumer once each, and two generated processes. Core builds, old-suite reruns, fixture recompilations and native-reference replays are zero.

Across both generated formats the finite result is twelve roots, 24 bodies, 96 typed reads and 204 comparisons. Keep native 6/48/60, static 14/14/2 copy nodes, generated counters and independent passive review checks in their own domains. Retain exact canonical/proof/manifest, all 869 generated pins and seven publication files, and avoid adding prior field/switch/value rows again. Full async/C10 and broad language/product acceptance remain separate integration gates.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original C10 disposal component

Design `c10-dispose-component-round4.md` records the exact original-PE
component, completed independent evidence and remaining acceptance boundaries.

The same retained original PE now reaches one new CLR reference, one Producer, three separately retained Verifier attempts, one consumer and first ordinary/compact target processes for the five Dispose definitions. The accepted canonical is unchanged from the first Producer. Exact constructor/instance/getter roots and original synthesized bodies replace no business code. Core nine is isolated; old core eight and earlier acceptance remain frozen. No original ReadAsync, HTTP, serializer, React or whole-BCL path is executed by this component.

Each generated process uses one Runtime across all five cases and records 55 external calls, 72 original body entries and 95 helper entries. The complete field/state/exception observations and the 39 async / 51 EH event chains connect original metadata, typed runtime substitutions and static emitted bodies. Fifteen mapped members include an unentered SetStateMachine role; five emitted bodies include its unentered body. Keep this finite component result separate from later full-stack composition and the unchanged 529-key / 524-row member ledger. No paused generic route or product task is resumed.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round explicit identity-tree representation

Design `identity-tree-round4.md` records exact structural identities,
completed codec and affected-component evidence, and remaining acceptance gates.

Treat this as an affected identity/publication validation of the same original C10 component. Preserve original PE/MVID, constructor/Dispose/CanRead selectors, five original bodies / 310 IL bytes, exact BCL member contexts, copied values, MethodImpl dispatch and retained five-mode definition/reference pair. Compile the new isolated components from reviewed sources, import the original PE afresh, verify independently, then publish and execute both formats only after their actual gates.

There are zero new business definitions and zero new CLR reference executions. The existing core9 result remains immutable, and the new result must not inherit its execution label merely because the input is unchanged. Match exact proof, package/Runtime/identity sources, actual loader bytes and observations under the new private version. This adds no HTTP, React, serializer, ReadAsync, general BCL or source-backed-task acceptance, and awards no additional historical member-union credit.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Join the same original four-root/eight-body component through independently
reviewed source/build, Producer, Verifier, Consumer and both Read formats.
Preserve the exact original method's guard/loop/copy/completion decisions and
all physical fields, generic contexts, Task results and shared backing. The
host source supplies controlled chunks, tasks and tokens plus typed observations;
it cannot consume expected rows or supply a replacement Read implementation.

Because shared Task machinery changed, run only the necessary five old Dispose
definitions once on the current ordinary publication, inheriting their exact
old CLR evidence. Its three new Read bodies and 23 new helper roles must stay
unentered. Do not automatically replay old compact, unrelated suites or CLR.
Separate full behavior, publication/loader and final joined reviews, with
complete row evidence and author boundaries. General arrays/Span, source-backed
ValueTask, external HTTP, serializer, context/cancellation algorithms and actual
product implementation retain their existing independent gates.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

Join the independently admitted five roots/nine bodies/754 IL bytes/274
instructions. Nine new leaf definitions and fourteen unchanged affected Read
definitions pass both formats under the same actual publication. Preserve all
current role-specific gates, input seals, per-stage immutable attempts, actual
argv and declared/loaded-byte closure. Reuse the fixed original Read CLR; do not
replay old Dispose-only, provider, other-overload or unrelated suites. No task
status, dependency edge or product authority changes with this research.

Mandatory next batch obligation:

Next execute full automatic BCL batches, first local target 2,048 distinct
MethodDefs with at least 1,000 IL bodies and each batch of at least 1,000 distinct
physical attempts. Share
compilation/admission/generation/official/differential/independent evidence while
keeping per-method selector/input/stage records. Count
attempts/imports/admissions/generated/executed/compared separately. Fix mechanisms
once for the full eligible set and deduplicate identity/version/stage. Prohibit
simple-method whitelists and repeated full per-method workflows. No
task/graph/BCL-union/product-authority changes.

The first manifest is prepared, not executed: 2,048 distinct MethodDefs, including
1,895 managed IL bodies. Preserve the 196 unknown joins and full
physical-identity/context obligations; no author-only index check supplies
admission or execution credit.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Make the default research unit a mechanism plus an automatic batch of at least 1,000 eligible unattempted roots when available, ordinarily 2,048. A genuine smaller remainder is reported as such; never repeat roots or invent contexts to fill a batch. The complete existing inventory supplies disjoint work, including roots predicted to fail. After a common mechanism passes source/build/independent gates, expand to every applicable root and reuse unaffected evidence under exact authority. Only a genuinely new underlying problem warrants a minimal separate experiment; return to bulk validation immediately afterward. Maintain full failure-frontier and independent acceptance requirements throughout.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.
