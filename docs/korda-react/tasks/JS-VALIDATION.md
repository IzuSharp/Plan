# JS-VALIDATION — Implement attributable differential and module test harnesses

Design baseline: [becba34ecf8c7d369d65f2c0dcfabca9a819fc22](https://github.com/IzuSharp/Korda-Design/tree/becba34ecf8c7d369d65f2c0dcfabca9a819fc22/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.

Design revision: 0.4 candidate; use the final immutable `design.commit` in the implementation graph and the complete public-contracts declaration units.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Implement the C13 case/report protocol and one central runner for real .NET, Node, browser, compiler-component and TypeScript lanes. A handwritten fixture may validate a module, but cannot impersonate a source-compiled result.

Use C13's exact observation model. Roslyn oracle package/source is 5.12.0 / `1324e1d34a0490454837a22370e75bbaeecffb87`; Runtime oracle v11.0.0 / `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`. Adapt Roslyn CodeGenOperators/Async/EH and Runtime DecimalTests fixture methods identified in dotnet-sources.md's upstream-test inventory only when the domain owner supplies attribution. Kotlin compiler/TS consumer tests at `9180ce6a7a7d3627f88b424717583f28ddca052d` provide a separate language reference, not C# expected values.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-FOUNDATION.
The harness can be implemented against declared executable/component doubles. Acceptance proves that false output/provenance is rejected; it does not require every future compiler feature to exist. Domain fixture directories are not owned here. JS-INTEGRATION owns final central suite registration changes after initial setup.

| Files | Responsibility |
| --- | --- |
| `tests/JavaScript/Conformance/run.mjs` | Closed CLI, suite/profile selection, process lifecycle and final exit status |
| `Harness/{Manifest,Provenance,Observation,Compare,Processes}.mjs` | Input validation, artifact lineage, exact comparisons, timeouts and cleanup |
| `Harness/{DotNet,Node,Browser,TypeScript}.mjs` | Actual tool adapters with captured identities and deterministic environment |
| `Schemas/{case,report,suite-registry}.json` | Versioned protocol and suite-map schema; read the registry seeded by Foundation and owned by Integration |
| `tests/JavaScript/Oracle/` | Same-source .NET compilation/execution and tagged observations |
| `tests/JavaScript/ContractProtocols/` | Independent frozen-contract producer/consumer fixtures, transferred from Foundation after its direct build/run gate |

## Concrete implementation

1. Validate manifest/schema before starting processes. Resolve each named input/hash/tool identity and refuse empty/unknown suites.
2. Compile the same C# fixture for .NET and the requested JS path; retain input, compiler invocation and output manifest hashes. Component lanes record their earlier entry boundary.
3. Convert observations into exact tagged trees: integer strings, floating bits, decimal words, identity tokens, exception types and ordered event traces.
4. Run positive and negative TS consumers independently under TS6 and TS7 strict/exact-optional settings. Distinguish expected diagnostics from tool failure.
5. Launch HTTP/browser fixtures and clients within one orchestrated lifetime; readiness is an observable endpoint, never a fixed sleep. Always dispose roots, servers and child processes.
6. Implement pass/fail/skipped_with_reason/environment_blocked without coercing missing tools to pass. --require-generated enforces declared compiled-lane provenance.
7. Publish concise machine-readable results and human summaries to product test output, keeping generated/raw material out of Design/Plan.

## Diagnostics and negative behavior

A missing oracle, changed source hash, manually replaced generated body, unsupported schema, timeout, nonzero unexpected process, expected-error absence or mismatched trace must fail. A negative test passing requires its expected diagnostic category and source, not just any crash.

## Validation and expected results

Harness self-tests inject wrong float sign, Int64 precision loss, different object identity, changed filter/disposal order, stale generated artifact and unavailable browser. Each must fail with a distinct reason. Run a real C#/.NET oracle, a separately labeled native-JS control and a manually constructed IR module case to verify the adapters; none is recorded as a Korda source-compilation pass. The real source-compiled smoke belongs to JS-INTEGRATION once the compiler exists, avoiding a Validation/frontend acceptance cycle. Concurrent cancelled cases must leave no subprocesses.

Future product acceptance command (not a command executed by this document PR):

```bash
node tests/JavaScript/Conformance/run.mjs --suite harness --configuration Release --require-generated
```

Harness overhead is outside runtime timers. Bound case output and process time/memory; streaming reports cannot retain every raw trace in memory. A 1,000-case protocol campaign must have storage growth proportional to retained summaries. No benchmark acceptance is inferred from the harness's own speed.

## Round-two evidence and provenance protocol

Own the single `Korda.JavaScript.Contracts/Validation/ValidationContracts.cs`
declaration after Foundation. Compile every producer/consumer against that unit.
The maintained harness uses feature/case/input/variant/observation as separate
identities; a 65,536-code-unit campaign is one algorithm domain, not that many
language features. Compile-time binding/diagnostic cases, raw algorithm ports,
actual generated bodies, native imports, TS exports and real package consumers
remain independent lanes with explicit entry boundaries.

Before executing a generated module, require a complete publication marker with
matching run ID and manifest hash. Validate all artifact and transitive runtime,
provider, binding-configuration and source hashes. A failed rebuild cannot leave
old generated code eligible for a new pass. The isolated compiler's stale-output
checks are a concrete reconstruction control, not production harness acceptance.
Record actual attempted member invocations separately from declared replacement
registrations and static reference closure. An attempted call alone does not prove
all overload branches; each admitted member still needs positive/negative tests.

## Delivery and coordination

Deliver the runner/schema/oracle and adversarial harness tests. Publish a clear extension recipe for a domain fixture; do not duplicate per-domain runners. JS-PERFORMANCE uses the same correctness/provenance envelopes but owns its measurement campaign.

`Suites/registry.json` is a read-only input to this task. Foundation seeds it and
JS-INTEGRATION is its only subsequent writer; submit suite registration changes
to that owner. This task owns the registry's validation schema and loader, not
the shared registration data.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.

## Fourth-round generated callback-fault evidence

Design `runtime-native-callback-faults-round4.md` records the new finite execution evidence.
Keep original npm references, same-PE CLR callbacks and generated target runs
separate. Four definitions repeat in two static formats: 36 top-level records,
37 elementary actions, 25 roots plus nine callbacks, and five faults per format.
Only eight generated update-group endpoints compare with CLR fields because F04
does not observe between B and A. Count 245 typed host reads separately; use
initial/final totals to avoid double-counting F04's nested finally. Preserve
failure/unknown counts and source pins before independent result comparison.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round native-input failure evidence

Design `runtime-native-input-failures-round4.md` records the new finite execution evidence.
Compare the seventeen exact C01/P01 steps with target snapshots taken before
diagnostic field reads. Each format has ten roots plus two callback bodies and
115 separate field reads. A throwing native row's unassigned result slot cannot
prove a successful undefined return: interpret completion first. Keep the one
same-PE CLR body reference, original npm calls and generated targets separate.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round generated managed-EH mechanism

Design `runtime-managed-eh-round4.md` records the current finite generated mechanism.
Retain fixed PE/native references, prewritten expected inputs, generated output
and independent read-only review as separate evidence. The original eight inputs
per format have 59 managed-body entries, 72 host reads and 142 EH events; eighteen
independent inputs have 107 body entries and 144 host reads. Body entry counts
exclude host observation and bodyless runtime/native dispatch. Check exact rows,
filter-before-unwind order, replacement/rethrow identity and all five lifecycle
arrays before and after host reads.

Record the actual control history: two initial false admissions, their repair,
a complete 26-control matrix, then a new missing-If false admission, its repair
and the final 27-control matrix. Reuse identical malicious bytes after repair
and refresh all affected dependency/catalog hashes. Preserve the .cctor marker
refusal and five CoreLib-loading internal failures as distinct pretarget stages.
Only affected prior fixed-PE/publication gates are repeated under the final
proof/recipe; neither repeated cases nor read-only checks earn new input/BCL
credit, and the older twenty-one object controls remain unexecuted.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round managed/native exception composition

Design `runtime-managed-native-eh-round4.md` records the current finite research route.
Count six new definitions once: two initializer inputs on the frozen EH core and four managed/native inputs on the new core. CLR callback-only references, original npm references and generated whole-route targets have distinct authority and process counts. The new native targets pass eight processes with 42 managed bodies per format; they are not four whole-program CLR equivalences.

Retain the genuine native carrier false admission and prove repair on identical malicious bytes. Replay the older 27 EH controls only after an explicit envelope/profile/empty-ABI adaptation whose legal base matches fresh Producer bytes; unchanged old wire input checks only the protocol fence. Separate new control definitions, historical semantic payload and actual admission invocations.

Affected targets reuse 61 pure-managed and 53 native records per format with sealed comparisons and a new compatible dependency closure. Preserve every old runtime counter while explicitly checking the added five restore calls/export events at the original steps. No blanket event/counter omission, signature suffix stripping, fixture/reference rerun or new definition/BCL credit is permitted.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round associated native error composition

Design `runtime-associated-native-errors-round4.md` records this finite connected evidence.
Preserve four distinct source definitions, the exact new PE and one positive independent proof. Compare complete scalar fields, guarded strict-reference witnesses, nominal types, method/context/helper/native maps and predeclared full EH/interop/foreign arrays. Keep the narrow Divide CLR reference, original-native probes and generated targets as separate authorities. Distinguish the four pre-action field reads from the final 128 per format; verify all other snapshot data is unchanged by observation. Retain the real zero-target pin-reader failure and actual returned-source provenance.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round generic lifetime import boundary

Design `runtime-generic-lifetime-round4.md` records this staged input and Producer evidence.
Retain the exact five definitions, fixed PE and one full CLR process with 179 checks and 145 field reads. Distinguish the frozen interface refusal, two successor Producer imports, successful old-semantics Verifier baseline build and failed new draft build. There are zero generic admissions, no valid successor proof, zero consumer emissions and zero generated targets. Preserve both execution-service screening pauses without routing blocked work elsewhere or crediting them as semantic tests. Passive and formal review counts remain separate from execution; the auxiliary control PE/failed reader and historical prepared controls add no negative coverage.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round returned-native-callable source and lifetime evidence

Design `runtime-returned-native-failures-round4.md` records this finite source/admission/execution result.
Maintain separate actual units for checked TS project, isolated transpiles/internal Programs, two C07 admissions, input-tool/PE compilations, native-only references, Producer, independent Verifier, consumer and generated targets. RF adds two definitions and four fresh target processes, not a whole-root CLR oracle. Compare all twelve own fields, strict non-null wrapper/cause/handle/function identities, complete call maps and full EH/interop/foreign events. Typed first observation legitimately materializes eleven declared default slots without adding managed-body, helper, native or EH calls; preserve the parent reader's four false failures and exact correction. Keep authored behavior, real first C07 refusal, preparation errors and old-definition compatibility separate. No old result is credited as a newly executed target.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round retained-reader native C10 and HTTP evidence

Design `full-stack-retained-http-read-round4.md` records this native input and its concrete generated obligations.
Keep the recorded domains separate: two native-input compilations and two native processes; one old E01 cancel/retry pair reconstructed and one new native C10/two-request HTTP definition; separately two passive-reader builds and three reads with one preserved exit -6. The nil-handle correction changes only the reader guard order and reads the same PE. Korda Producer, Verifier, consumer and generated targets are zero. Compare source-derived pending task states, non-null DTO/receiver identity and original-token observations, full model/event sequences, EOF and layered cleanup. Exact exception text/within-native-process identity and read fragmentation remain observations, not cross-runtime requirements. Review assertions and overlapping 402/407/407/416/420 pin domains do not inflate execution coverage. The separate pending-cleanup definitions remain outside this eighteenth publication's completed evidence.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round pending-cleanup and finite source-control evidence

Design `full-stack-pending-cleanup-round4.md` and `runtime-returned-native-failures-round4.md` §12
record separate native and frozen-core admission evidence.

Keep the three new native cleanup definitions separate from seven frozen-core source-control definitions. The former use one harness compilation, three processes, six C10/HTTP calls, six actual pending ValueTasks and three retained-scope retries; the latter use six Producer, six independent Verifier and two consumer processes, with zero generated targets in either domain. Preserve the original preseal symlink failure, the independent reader's exact-path correction and source-review syntax correction without claiming workload reruns. Distinguish five semantic hash-refreshed refusals from one deliberately stale recursive physical leaf; verify complete raw checkpoints and exact exception/reference identity, not only success booleans.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round shared static switch and EH recovery evidence

Design `switch-eh-recovery-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.

Keep the original input stage, six-call Verifier recovery and later finite controls separately attributable. One fixture compile, one reference-harness compile, one existing metadata-reader execution and one CLR process supply the retained eight rows; none is rerun during the one-Producer/one-consumer/two-target generated stage. Preserve both real initial false proofs and final same-byte rejection receipts. Compare complete return/Fields/References, selector single evaluation, typed reads, execution contexts and actual source loads in both formats. Typed observation runs inside the target and adds no managed-body/helper/EH calls; it is not a zero-target claim. Additional control status and independent review must come from their own actual records.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round saved-field and value-receiver evidence

Design `switch-state-flow-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.
Keep actual fixed-PE native input, source review, builds, legal admission and fresh target observations separately attributable. New FieldState has six definitions, one fixture/harness compile each, one retained-reader invocation and one six-root CLR process. Its ordinary/compact targets each have 18 bodies, 48 typed reads, 48 EH events and 132 owner comparisons. The independent generated reader is not an independent source review of its own Producer/Protocol contribution.

The retained eight Switch definitions undergo a separate normal request/import/admission/emission and two fresh targets, each with 23 bodies, 104 reads, 98 EH events and 192 owner comparisons. Full CLR rows and actual within-target reference identity are compared; scope/full-key changes are explicit. Typed observations run inside targets without adding managed-body/registered-member/native/callback/EH calls. Preserve the owner after-read Boolean separately from recorded afterAction snapshots. Four screened control ideas have zero candidate files/Verifier calls and no negative result; source corrections and successful positives cannot substitute for that missing evidence.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round ordinary argument and return value copies

Design `value-copy-boundaries-round4.md` records finite current-core execution
and its remaining source/metadata obligations.

Retain all six frozen source cases and full same-PE observations. Native has six roots, 48 own-field reads and 60 checks; PassCalls is a fixture field. Each generated format has six roots, twelve managed bodies, 48 typed reads and 102 checks. Compare original/result/detached A/B, PassCalls, Trace, return, inputs, exception outcome and read count. Return-only XOR misses separation failures because original cancels algebraically.

Keep all twenty execution-projection snapshots per format, complete cross-row counter continuity, exact body/context identities and afterReads==afterAction. Snapshots exclude object graphs/storage/GC; zero registered Runtime-member entries excludes no private copy/storage cost. Preserve original physical qualification, version-two source binding repair, passive-reader corrections and the stale historical native-only RESULT as distinct records. Review authorship remains explicit, and positive rows do not become negative tests or additional feature definitions.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original C10 disposal component

Design `c10-dispose-component-round4.md` records the exact original-PE
component, completed independent evidence and remaining acceptance boundaries.

Keep the five mode definitions, three Dispose calls and seven snapshots per case fixed before execution. Same-PE CLR contributes 902 comparisons, 140 field reads and 35 actual original getter calls. Each generated format independently checks 902 definition comparisons, 902 CLR comparisons and sixty runtime invariants. Complete rows, recursive comparison records, backing contents, exception identity, ordered host operations, cumulative snapshots and the cross-row before/after chain are required; totals or return values alone are insufficient.

Separate actual admission failures from reader corrections and negative controls. F01–F06 are source findings; first Verifier INTERNAL_EXCEPTION and second PROFILE_UNSUPPORTED / UNDECLARED_NOMINAL_DELEGATE are normal-input failures, retained before third-attempt acceptance. Producer is not replayed. Keep the independent native/admission/generated reports and reviewer-author boundaries explicit: publication/loader review by the runner author does not independently approve runner semantics. Final generated review has 65,039 passive checks / 1,385 unique assets, which are review counts, not additional workload coverage. Preserve consumer CommonJS source=null and unmeasured allocation/context/cancellation boundaries.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round explicit identity-tree representation

Design `identity-tree-round4.md` records exact structural identities,
completed codec and affected-component evidence, and remaining acceptance gates.

Keep the actual prototype evidence separate from the integrated pipeline: first compile plus first CLR/JS codec processes, 505 unchanged input pins, 27 complete rows, nine metadata recipes, five real physical keys, six relations, 289 UTF-16 ordinal pairs and 784 assertions per implementation. Compare complete decoded trees, canonical bytes, public scalar records, shape counts and actual argv/source-to-binary/loader provenance. Do not turn finite source limits into unexecuted malformed-case coverage.

New admission and target results require separate independently reviewed receipts. Preserve the source-only whitelist finding and any real stage failure with their exact boundaries. Reuse the five existing C10 definitions and original CLR reference without adding definitions or replaying CLR. The reviewer who authored the old runner inherits another author's full-source authority and only independently reviews the separately authored new delta. Passive reader fixes do not count as product failures or negative controls.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Keep the complete fourteen Read definitions and one exact original-PE CLR
reference separate from the generated gates. Each Read format must compare all
14,494 definition labels and the full corresponding CLR rows, including 44
reads, all snapshots/windows/backing bytes, guard order, source events,
pending true/false, retry, cancellation category and token relationships. A
truthy result-only or final-byte-only comparison is insufficient.

Retain the real first Verifier PARAMETER_PROFILE rejection, immutable source/
binary correction, unchanged first canonical and actual V2 acceptance. Source
findings, passive-reader corrections and original-input refusals are not
executed negative-control cases. Every compiler/build/Runtime/runner report
must directly cover its current role files. Review full actual loader bytes,
canonical/proof, operation ledgers and owned state without rerunning inputs.
Assertion counts are separate from definitions and processes; authors do not
self-certify their compiler or original runner semantics.

Separate observed body/helper entry counts, complete actual async/EH event
arrays and task/context snapshots from an independently derived expected call
sequence. The Read gate records 300 + 772 = 1,072 entries and compares all
49 observed physical EH frame IDs with that model; the affected Dispose gate
records 72 + 95 = 167 entries and compares seventeen such IDs. Without a
separate raw enter/leave record for every call, do not label the full expected
sequence as an observed full call trace. Keep all actual event and Task fields
fully compared while stating this narrower frame-order evidence level.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

Preserve separate native, source/build, admission, publication and behavior
authorities. Native nine-row evidence has 171 comparisons; each actual leaf format
passes 63 definition +63 CLR comparisons,96 runtime invariants and 9 body/0 helper
entries. Each Read format passes fourteen rows totaling 14,494 comparisons against
each authority,274 invariants and complete observations. Actual 334 body/738
helper entries confirm the prior prediction; actual EH frame IDs are not a full
recorded per-call trace. Preserve admission-reader callee-vs-call, ownership and
nested-profile corrections and behavior-reader I/O-role correction. None is a
product failure, negative test or target rerun. The Producer author's preparation
cannot self-certify compiler or admission.

Mandatory next batch obligation:

Independently review batches of at least 1,000 distinct real MethodDefs, first
local target 2,048 including at least 1,000 IL bodies, with generic
official/differential/physical-projection pipelines. Retain per-method
inputs/results and share source/build/admission/format/loader work. Classify
actual failure stages and shared causes; verified mechanisms automatically extend
eligible methods. Deduplicate completed work by physical identity + mechanism
version + stage; reader fixes or inventory rows are not execution coverage.

The first manifest is prepared, not executed: 2,048 distinct MethodDefs, including
1,895 managed IL bodies. Preserve the 196 unknown joins and full
physical-identity/context obligations; no author-only index check supplies
admission or execution credit.

Preserve the compiler-source draft XML-property correction and the final join
reader exact peer-details-path correction as reviewer history. Neither changed
product artifacts or reran an experiment; final aggregate counts are assertions,
not additional methods or executions.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Generalize source/build gates, physical projection, raw receipts, complete typed observation, official-source fixture adaptation and differential comparison across selected members. Each authority retains a distinct author/reviewer role; coordinator author preparation cannot self-certify its source or raw results. Compare complete property sets and exact JSON kinds, including null, false and zero. Preserve actual rows before consulting Expected and retain the durable journal; source order is not an invented timestamp trace. The current two behavior methods have two calls/four fields per mode, with native 80 and generated 78 definition/78 CLR/26 runtime comparisons; native's two extra checks are delegate identity. Official and adapted-official executions are both zero. A cataloged upstream fixture supplies neither execution category.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Profile29 attributable software-vector evidence

Keep default-CLR calibration distinct from the matching software-target oracle.
Both use all 22 cases: the default host actually observes 32-byte/hardware-true,
while disabled hardware actually gives 16-byte/hardware-false. Final build002
passes all 462 Int32 observations per output, invokes all nine generated managed
MethodDefs in 135 closed contexts and retains twelve supported plus ten legal
unsupported type arguments. The two Count/HW platform leaves are excluded from
managed-body counts; original support getters remain included.

Four distinct semantic controls span five attempts, with the first driver's
wrong fourth expected guard and incomplete outcome retained. The corrected
attempt repeats only the same fourth canonical bytes. The separate resource
mutation is unexecuted static preparation and has zero semantic credit. Keep
initialization22's build001 evidence at that version; do not relabel it as a
final-build rerun. Preserve whole29's actual SkipInit failure and zero later-stage
or target execution, without adding any campaign014 source MethodDefs.

## Profile30 separate behavior, permission and semantic evidence

The ordinary two-DLL gate passes 13 cases and 147 Int32 observations per output:
21 managed MethodDefs generated, 18 invoked in 24 contexts and 44 SkipInit
Runtime invocations. Preserve the three generated but uninvoked original Span
throw helpers. The independent audit joins 15 fixture definitions and 16 original
call sites; neither Runtime calls nor closed contexts increase method counts.
The unchanged affected array/null gate passes 21/21 with all 12 bodies invoked.

Four rehashed canonical controls reject in four attempts without driver errors.
Three separate legal ordinary readonly inputs refuse at Producer, including the
Ref-wrapper writable-summary case; they have zero Verifier or target execution.
All use the same frozen source/tools. Keep the actual whole30 WriteUnaligned
failure, zero later stages and unchanged campaign014 count explicit. The saved
3.49 archive excludes these Profile30 results and cannot supply their recovery.

## Profile31 separate positive, refusal and replay accounting

Count the primary gates per output as primitive 38 cases / 1043 integers,
38 generated / 38 invoked / 88 contexts, and Vector 14 / 2346,
136 / 52 / 316. The 84 uninvoked Vector bodies comprise three ThrowHelpers and
81 SR getters and remain listed with their physical identities and original
incoming sites. Count exact Runtime leaves separately from original managed
bodies and preserve all 12 supported Vector T contexts.

Four canonical semantic rejections follow four actual rehash/Verifier runs;
one selector-driver failure ran neither. Five ordinary Producer permission
refusals run no Verifier or target. The separate numeric-NaN gate has four
scenarios, seven calls, three Runtime refusals, four returns and 18 integers per
output, with 12 generated/invoked bodies in 12 contexts and zero CLR execution.
Six affected regressions pass 446 cases per output. Seven final003 Producer
replays check byte-identical canonical inputs and 741 pins before reusing actual
002 downstream observations. No new execution credit follows from reuse.
Preserve the generic-size whole-root failure, pure reader/driver failures and
all source snapshots. No branch coverage, NaN arithmetic payload parity, full
Vector/LINQ acceptance or campaign014 source-count increase is established.

## Profile32 full records and distinct size-domain evidence

Count the positive gate as 41 cases / 630 complete integers, 10 generated and
invoked managed bodies / 321 contexts per output. Original SizeOf runs 571 times
in forty actual closed contexts and has zero Runtime-leaf calls. Audit all 72
original fixture call sites as 71 selected plus one unselected constructor site;
retain actual Vector sizeof IL13, folded concrete enum constants, exact generic
binders/storage dependencies and the strict class initializer's zero-to-one
sequence. Both generated outputs match prewritten expectations and frozen CLR.

Four actual rehashed controls reject in four Verifier attempts with no invalid
publication/target. Three affected gates pass 74 cases per output without new
CLR calibration. A separate unsupported-domain gate has six legal domains,
twelve Probe/Observe calls, six exact Runtime refusals, six managed returns and
thirty integers per output; four bodies execute in fourteen contexts, original
SizeOf runs six times and no Runtime leaf executes. It has no CLR size oracle,
semantic-control credit or Producer-permission credit.

Preserve the initial blanket Unsafe Producer refusal, exact original-entry
repair and two corrected pure-Python audit failures; none is a target rerun.
Accepted32 freezes 142 deployed002-identical files and 21 evidence pins. The
final whole-root002 retry preserves 834 pins and the same original request,
then stops at BitCast after 30.741 seconds with no later stage. The saved 3.51
archive restores all 156 accepted31/Contracts files and has separate successful
Design/Plan remote CI; it predates Profile32. Refer to the handoff for exact
hashes and preserve all task states, dependencies and product authority.

## Profile33 complete records, physical joins and explicit boundaries

Record 91 cases / 6,516 integers, 116 generated / 25 invoked MethodDefs and 409
contexts per output. Original BitCast contributes 357 calls / 84 closed pairs,
zero Runtime BitCast calls. Audit 245 ordinary sites as 244 selected plus one
unselected constructor site; seven original BitCast calls become five C03 Calls
and two TypeOf projections. Keep 91 uninvoked bodies explicit: four
ThrowHelpers, 83 SR getters and four other SR bodies. Fourteen guards, 28
original managed NotSupported throws and 325 EH events have complete
observations and clean state.

Four rehashed controls produce four exact semantic rejections with no driver
expectation mismatch, invalid publication or target. The affected 41-case SizeOf
gate passes freshly on Profile33 with zero CLR rerun. The single whole33 attempt
keeps 835 pins and all 1,084 roots / 184 PEs / five families, stopping after
30.058 seconds at actual Vector128 signature layout with no later stage.
Candidate source 109 / deployed 144 and proof bindings are checked. The separate
boundary makes 22 calls / 66 integers, with eleven exact non-managed refusals,
five generated/four invoked bodies and 24 contexts per output. Preserve the
first pre-import authority-driver failure with zero target and the JS-only
recovery; no P/V/C or CLR repeats. Its independent artifact audit passes; the
retained static-audit selector correction adds no target replay. Accepted33
preserves 144 exact deployed files and 29 evidence pins with explicit
byte-domain refusals. The saved 3.52 archive restores all 158
accepted32/Contracts files and has successful exact-head Design #105 / Plan #604
CI; neither supplies Profile33 acceptance. See the handoff for pins.

## Profile34 separate physical, semantic and execution accounts

Record the actual primary 137 cases / 12,771 integers, 178 generated / 94
invoked managed bodies and 706 contexts per output. Independently join five
physical layouts, 31 ordinary definitions, 478 ordinary calls, 72 selected
CoreLib definitions, 166 recursive layout-argument proofs at 131 distinct IL
sites and both generated registration tables. Keep 84 generated-uninvoked bodies and 35 platform
declarations separate from managed invocation and branch coverage.

Four rehashed canonical controls produce four exact semantic rejections;
five original readonly controls reject Producer separately. Four fresh affected
gates pass 168 cases / 9,954 integers using unchanged CLR oracles. Preserve the
initial build-name failure, first full-C03 Verifier budget refusal and the
read-only audit enum-selector correction. A minimal immutable identity index
admits the same full C03 within the unchanged budget; this is one observation,
not a general speedup claim. Both current-profile Runtime boundaries pass with unchanged original PEs and
explicit versioned policies; independent boundary auditing joins the current
proof/module authority and complete per-step records with zero new execution. The one
838-pin whole34 retry stops at original AddByteOffset<Byte>(Byte&,UIntPtr),
with no later stage or target. Accepted34 freezes 145 exact deployed files and
52 evidence pins, with no compiler or target replay. Its Design binding completed;
the current leading binding identifies the maintained contract.

## Profile36 complete RVA observations and separated refusal gates

Freeze original inputs and prewritten complete expectations before execution.
Join the ordinary 18-root/36-case/1,000-integer and authored-PE
11-root/22-case/378-integer publications to CLR, physical metadata, C03/proofs,
whole Runtime source and both outputs. Deduplicate the 74 generated / 71 invoked
physical MethodDef union; do not add contexts or executions as definitions.
The original getter gate has four cases/292 integers, six generated/five invoked
methods and one source definition invoked. It observes complete tables through
original managed Length/Item and proves two distinct original 288-byte regions,
without GetPrime/IsPrime or full-source execution credit.

Rehash six canonical mutations and require their exact independent admission
outcomes: five semantic refusals and one explicit data-only profile refusal.
Keep direct/cross-DLL readonly Producer refusals separate. No malformed canonical
input reaches Consumer or targets. Seven valid-source Runtime probes require
seven exact non-Managed refusals, seven Observe returns, 224 integers and clean
frames/EH per output; never use CLR as their unsafe/error oracle. The current
canonical/readonly, original-getter and Runtime-boundary independent reviews
all pass and are pinned in the accepted36 freeze; future revisions must retain
their own exact source/deployment/evidence correspondence.

The affected existing corpus remains 58 cases/3,945 integers with unchanged
148 generated, 30 invoked and 147 contexts. It is distinct from the new 58-case
RVA pair's 1,378 integers. A Producer-only whole-root stop has no downstream
acceptance. Package and document checks prove integrity, not behavior or authority.

## Profile37 scalar, original-prime and separated refusal evidence

Freeze unchanged literals and physical inputs before CLR/target execution. Keep
four independent per-output results distinct: scalar 20 cases/280 Int32 values;
original-prime 58 cases/342 values plus four ArgumentExceptions; lookalike 2 cases/2
values; and three numeric-NaN profile refusals followed by three Observe returns/15
values. The earlier owned-byte 58-case/3,945-value corpus is separate historical
evidence. Join generated/invoked/context counts respectively 8/7/8, 16/15/15, 2/2/2
and 10/9/10. Sqrt Runtime calls are 20, 44, 0 and 6; the exact platform Sqrt has zero managed-body credit.

For original primes, verify all six physical roots, complete original IL/C03
origin and branch correspondence, original Span reads, every case's getter/prime/
Sqrt deltas and two separate RVA fields. CLR typed delegates are host-only
observation glue. For scalar NaN, compare classification instead of invented
payload bits. Boundary probes never run on CLR: inspect all 12 saved steps across
outputs, exact non-Managed refusals, unchanged raw input, cumulative evaluation
counts 2/4/6, complete safe vectors and clean Runtime/EH state after each refusal.

Rehash the two canonical header/role controls and require their exact semantic
refusals. Keep the MathF Producer refusal separate from the positive ordinary
lookalike. Independently reconstruct the whole Runtime from proof-bound current
source/recipe/tool inputs and compare complete ordinary/compact module ASTs;
source-fragment presence alone is insufficient. Accepted37 pins 150 source/deployed
files, 16 unchanged contract sources and 37 evidence records with five independent
reviews. The 885-pin whole-root Producer failure supplies no downstream behavior
or product authority. Select further tests from actual shared-mechanism changes.

## Profile38 complete cloning observations and separated admission boundaries

Keep the original 20/244 cloning matrix byte-identical across its retained CLR
mismatch, fresh NoInlining input-construction fixture and final positive-003 chain.
Compare all observations per output, 56/55/60 generated/invoked/contexts, 19 Runtime
clone calls, 13 original Array.Clone calls and four ordinary SingleFromBits calls.
The separate Array interface gate is 3/31 with 3/3/3 and zero clone calls. Never
count the earlier Verifier or B0 failures as passed positives, and regenerate the
full chain when RuntimeSource changes.

Rehash all seven single-cause controls, compare full before/after semantic graphs
and catalog/dependency digests, retain exact rules/details and verify all 579 input
pins unchanged. Invalid C03 stops at Verifier with no Consumer/target execution.
Independently reconstruct the complete proof-bound Runtime and all three emitted
module pairs; source fragments alone are insufficient. Check all target-only D0/R0
steps, two safe Observe returns / ten Int32 values per output and clean recorded
final Runtime snapshots. Keep managed NRE, plain carrier refusal and admission rejection as
distinct domains, with zero CLR target executions for D0/R0. Multidimensional default
elements and temporary boxes do not imply broader mutation/box coverage. Accepted38 pins cover 152 source/deployed files, 16 unchanged
contracts and 58 evidence records. Plan 3.58 bound that published Profile38
Design with all other packets and the graph. Finite success and the whole-root Producer diagnostic
grant no product authority.

## Profile39 complete own-slot observations and separated refusal evidence

Retain the original CLR oracle and all nine cases/65 Int32 values per ordinary or
compact output. Require exact physical/C03/proof/publication/invocation joins,
37 generated and invoked MethodDefs, 37 contexts, eight original constrained sites,
zero box instructions, two original defensive-copy paths and zero base Object
ToString calls. Check concrete value/ref effects, string contents, cctor/catch/
finally counts and full recorded clean Runtime snapshots. The independent core/
positive review verifies 1,041 distinct pins without rerunning tools or targets.

Preserve all six canonical controls and exact rejection rules/details. The fourth's
coordinator enum-order stop precedes its Verifier; reuse its canonical bytes and
only finish unexecuted steps. Combined totals are six Canonicalize/six Verifier,
zero Consumer/targets. Reconstruct full transport and applicable hashes; an omitted
body retains its old edge digest and rejects at physical body closure. N0 has one
CSC/request/Producer and zero CLR/Verifier/Consumer/targets; its original stderr
summary mistake is resolved by structured-file review without a rerun.

Accepted39 freezes 155 implementation/tool files, sixteen unchanged declarations
and 26 evidence pins. Verify all 903 whole-request input pins and exact original
root/provider equality separately from the positive fixture. Its actual IL17
localloc failure has no imported-body or combined-publication credit. Keep mixed
slot/base-body and generic coverage limits explicit, and do not label an older
recovery package accepted39 solely from this published Design binding.

## Profile40 complete observations and separate frame-storage domains

Preserve the frozen 14-case / 64-value CLR oracle per ordinary/compact output and
all physical/C03/proof/publication/invocation joins. Check 33 generated definitions,
30 actual invoked definitions, 55 contexts, 22 physical sites, 23 allocations /
146 bytes and zero pointer-constructor generated/call credit. Keep the three
uninvoked ThrowHelper bodies explicit. The independently source-derived byteWrites
total is 173; the earlier textual 193 was a corrected arithmetic sum, not a changed
frozen matrix criterion. Full recorded positive snapshots and all region releases
must agree, without claiming unobserved branches.

Keep four separate fresh-Runtime unknown-byte guards with exact plain pre-observation
refusals, zero CLR/completed observations, complete frameStorage objects and exact
stored frame/EH predicates. Do not claim retained raw frame/EH arrays there. Keep
the six first-attempt canonical controls as independent Verifier rejections: six
Canon/six Verifier and zero Consumer/targets. Reconstruct complete single-mutation
canonical transport, five changed body digests and the sixth omitted dependency.

Verify source001 actual build001 and source002 runner-only lineage: deployed002
reuses all compiled pins with additionalCompiler 0. No build002 or Profile39 target
replay is claimed. Independent positive/unknown/control/whole audits check 1,210 /
760 / 772 / 1,289 pins respectively; those separate counts are not a unique union.
Accepted40 freezes 157 files, sixteen unchanged declarations and 41 evidence pins.
The whole-request 1,283 input pins and original root/provider equality are distinct
from fixture success; its QCallTypeHandle refusal has zero downstream/combined
acceptance credit. Unexecuted invalid-escape proposals remain unexecuted.
