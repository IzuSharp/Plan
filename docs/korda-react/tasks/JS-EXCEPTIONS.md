# JS-EXCEPTIONS — preserve handler search before finally unwind

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C03 0.3.0 and JS-C05 0.2.0 from Design `becba34ecf8c7d369d65f2c0dcfabca9a819fc22`,
`runtime-semantics.md` exception protocol and `compiler-ir.md` region/pass rules.
The selected architecture has first-pass handler/filter search, second-pass
cleanup, dynamic activation identities and FilterBarrier. It is not ordinary
outer JS catch filters after inner finally has already executed.

Start after JS-FOUNDATION with frozen RegionTree/Leave/handler fixtures.
Acceptance dependencies: JS-IR, JS-JS-AST and JS-VALIDATION. JS-ASYNC/JS-ITERATORS consume the
activation detach/restore contract and provide suspension integration later.
Do not require the complete frontend/emitter to begin this runtime/pass work.

Consume the frozen `PlanControlFlow` analysis contract owned by JS-JS-AST's
Backend/Structuring component. It runs before P04 and identifies Structured versus
LocalDispatcher regions plus Leave exit paths. This task chooses native finally
or explicit cleanup continuations from that plan and discharges cleanup semantics.
P09 emission cannot invent a new cross-EH dispatcher or accept unlowered Leave.
The contract fixture permits parallel work without an acceptance dependency cycle.

## Ownership and sources

| Owned path | Implementation |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.Lowering/Exceptions/` | Search/unwind preparation, protected-body wrappers, leave paths and current-exception state |
| `packages/javascript/runtime/exceptions/` | Managed exceptions, EHActivation, dispatch tokens, filter barriers and logical dispatch history |
| `tests/JavaScript/Exceptions/`, `tests/JavaScript/Conformance/Fixtures/exceptions/` | Trace oracles, negative region cases and runtime stress fixtures |

Use DN-S `standard/exceptions.md` and exception-filter specification; Roslyn
`1324e1d34a0490454837a22370e75bbaeecffb87`, LocalRewriter_UsingStatement.cs,
AsyncExceptionHandlerRewriter, CodeGenAsyncEHTests and filter tests; Runtime
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce` exception/ExceptionDispatchInfo
contracts. Port only semantic rules/tests, retaining notices. SV-04 demonstrates
the simple filter-before-finally counterexample, not full protocol acceptance.

## Ordered algorithm and interface

Implement JS-C05 operations `ActivateRegion`, `SearchExceptionHandler`,
`EnterFilterBarrier`, `BeginFinally`, `EnterHandler`, `Rethrow`,
`EnterForeignCallBarrier`, `EnterForeignEntry`, `DetachActivations`,
`RestoreActivations` and `NormalizeForeignException` using
the shared descriptors, not task-local duplicate contracts.

1. Register dynamic EH activations with unique invocation ID, lexical region,
   parent, phase and ordered typed handlers/filter callbacks. Recursion cannot
   identify a handler solely by its lexical region number.
   Definition.Owner and PendingTransfer.Owner are exact PlanOwner values;
   resolve local regions/handlers/types/blocks and closed method arguments there.
   Qualified diagnostic origins remain separate, including after inlining.
   Reject stale body/schema owners on restore; runtime activation IDs identify
   instances independently of the shared plan and source location.
2. Before **every generated C# finally** unwinds, an inner catch normalizes a raw
   exception and searches the currently active managed handlers. This includes a
   finally in a callee whose matching filter is in a caller. Existing dispatch
   tokens propagate without running filters again.
3. First-pass search tests managed exception types and runs eligible filters
   without executing pending finally blocks. It returns selected activation and
   handler IDs, original exception and dispatch origin, or an unhandled marker.
4. Run each filter under a search barrier. Exceptions thrown by functions called
   inside the filter may use handlers created within that filter; otherwise
   search stops at the barrier. Inner finally blocks still execute, then the
   barrier converts failure to false and resumes searching the original exception.
   Outer handlers must never observe that temporary filter exception.
5. Propagate the selected token through native JS unwind/explicit Leave cleanup.
   A catch handles only its selected dynamic ID. Change/remove the exiting
   activation before a handler/finally body runs; a new exception from finally
   starts a new search and replaces the old transfer.
6. Keep the original exception separate from internal tokens. `throw;`, `throw e;`
   and ExceptionDispatchInfo have distinct dispatch-history handling. At native
   export boundaries unwrap the facade according to JS-C06; never leak tokens.
7. Provide detach/restore for suspension. Activations exist only during a
   synchronous MoveNext/continuation turn. A suspended task cannot leave its
   filters on an ambient process-global stack.
   Detach only that turn's owned segment. Its logical IDs, phase, selected token
   and pending Leave survive in the state machine; restore reconnects them under
   the current entry context without reviving expired caller handlers. This lets
   await-in-finally finish an already selected transfer without a second search.
8. Native JS libraries' own finally blocks are outside Korda control; normalize
   their errors when they cross the declared interop boundary. Do not claim
   to reorder a foreign stack frame.
9. Native-call barriers prevent a synchronous callback from searching a caller
   beyond a foreign frame. Callback failure is unwrapped to a native value/Error
   with C06's identity mapping. If the native library catches it, the outer managed
   filter never runs; if it propagates back, remove the foreign barrier and start
   an outer managed search after native finally. Do not leak internal tokens.
10. Support handler kind AsyncCompletion as an ordinary synthetic catch-all
    activation selected before caller handlers. JS-ASYNC installs it for each
    MoveNext turn and removes it before builder SetException/SetResult calls.
    It is neither a terminating filter barrier nor a new token category.

## Acceptance

| Scenario / minimal input | Required trace or diagnostic |
| --- | --- |
| Inner try throws; inner finally logs; outer filter logs then accepts | `body, filter, finally, catch` |
| Move that inner try/finally into a called method | Same order; caller filter still precedes callee finally |
| Filter calls method that throws and has finally, with an outer catch-all filter | Temporary filter exception runs its inner cleanup, becomes false, and never invokes the outer catch-all filter |
| First filter throws, later typed catch accepts original exception | Filter failure ignored; original exception and identity reach the later catch |
| Original exception selects outer filter, inner finally throws replacement | Original filter first, finally next, replacement search/filter next, replacement catch; original selected token is abandoned |
| Recursive invocation of the same protected method | Only the selected activation handles; no lexical-ID collision |
| Return/break/goto across using/finally | Result/target evaluated once; each cleanup exactly once in reverse nesting |
| Two component activation segments, one explicitly detached under the suspension contract | A throw cannot trigger the detached segment's filter; reattachment retains its logical ID/phase and uses the current parent chain |
| Managed caller filter -> native catch/finally -> generated callback throw | Native swallow runs no caller filter; native rethrow runs caller filter only after native finally; original exception mapping preserved |
| Component AsyncCompletion activation encloses a throwing body and cleanup, with a real completion callback boundary | First pass selects completion before caller filter, cleanup runs, then completion callback receives the original exception; callback failure searches only after that activation is removed |
| Invalid Leave enters a protected region or skips required cleanup | KJSIR0004 with source/target/exit path; no emitted program |

Future commands: `dotnet test tests/JavaScript/Exceptions/Exceptions.Tests.csproj
-c Release --disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs
--suite exceptions --configuration Release --require-generated`. Helper/model
fixtures have separate evidence lanes; generated cases must trace to real output.
The two suspension/completion rows execute this task's actual EH implementation
using shared contract fixtures and declared callback boundaries. They do not mock
the EH algorithm and do not claim Task/MoveNext implementation. JS-ASYNC consumes
the accepted component and must pass real generated fault-before-await, overlapping
Task, detach/resume and GetResult traces; JS-LANGUAGE-COVERAGE owns the full source
compiler matrix. No upstream dependency on JS-ASYNC is introduced here.

Resource gates: O(active protected regions) live activation state; search is
linear in examined handlers plus user filter work. Counters prove one filter
evaluation per first-pass search and no rescan while a token unwinds. Completed
activations/barriers are released on normal and exceptional exits. Methods with
no participating protection can omit activation allocation after proof. Measure
nonthrowing and throwing overhead separately against the same correct protocol;
record a baseline and fail >15% regressions without review. A faster incorrect
native catch/finally nesting is not a valid semantic control.

## Result and review

Record generated counterexamples, activation/search/cleanup counters and actual
source-port methods. SV-08 supplies five model traces and NPM-E18 eight foreign
boundary cases; reproduce the relevant component/generated lanes rather than
counting those research models as production acceptance.
Graph, shared contracts and project registration remain coordinator-owned.


Round-three R3-L10 repaired a real legal-IL false rejection and the resulting
nested cleanup pending-transfer failure. The source/target arm rule permits leave
that stays inside an outer finally; parent pending state is restored after nested
cleanup and abandoned when a replacement exception escapes. Active catch scopes
also restore the correct enclosing rethrow value. Twelve generated inputs,
the unchanged 65-input typed EH/async regression and the BCL owner's original
63 replacement controls pass both variants with zero frames. Three decoded-arm
negative mutations remain rejected; they are not extra malformed PE files.
See Design language-validation-round3.md §18 for the exact bodies, failures and
remaining arbitrary-EH/filter boundaries. This is bounded research evidence,
not task acceptance.

## Fourth-round generated callback-fault evidence

Design `runtime-native-callback-faults-round4.md` records the new finite execution evidence.
The current frozen profile transports actual finite ManagedError arithmetic
faults out of generated callbacks. Five full descriptors match same-PE CLR in
this environment. Two host catches and F04's successful generated release inside
host finally preserve actual object references; F01's separate faults are distinct.
There is no observer at internal creation, no cross-runtime identity or stack
equality claim, and no imported managed EH clause. Do not accept managed
catch/filter/finally or arbitrary native thrown values from this host-only relay.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round native-input failure evidence

Design `runtime-native-input-failures-round4.md` records the new finite execution evidence.
C01 plain adapter Errors and P01's host-origin TypeError are distinct from actual
ManagedError arithmetic faults. Four C01 boundary-throw events represent two error
objects, not four faults. The frozen internal event recorder stores classification,
not an error reference; only retained host catches establish observed identity.
P01 has no boundary event. Neither case accepts managed EH or arbitrary transport.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round generated managed-EH mechanism

Design `runtime-managed-eh-round4.md` records the current finite generated mechanism.
Use dynamic invocation/activation identity rather than only lexical region IDs.
Search active protected regions before unwinding; run filters in their owning
frame and apply a barrier so an exception inside a filter cannot restart search
through the original pending stack. A managed filter failure rejects that filter
while preserving the original exception. Restore nested active catch scopes so
rethrow retains the correct original reference.

Maintain stacked pending normal/return/leave/exception transfers through finally.
A replacement exception abandons the pending transfer; nested successful cleanup
restores its parent. Permit leave within an enclosing finally when only an inner
region is exited, but do not allow escaping the active cleanup/filter arm.
Preserve cctor wrapping before caller first-pass search can observe the inner
arithmetic exception.
The executed initializer input has one failing access and no initializer cleanup.
Add cleanup/replacement and cached-failure re-entry inputs before extending that
acceptance claim.

The original eight and independently authored eighteen inputs execute both static
formats. F-type-miss still enters the compiler-generated filter arm and fails its
isinst guard; user FilterCalls is zero. Empty frame/activation/barrier/handler/
pending arrays and local reference comparisons do not establish arbitrary EH,
async/fault semantics, forced collection or leak freedom.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round managed/native exception composition

Design `runtime-managed-native-eh-round4.md` records the current finite research route.
Retain the original two-phase managed search/unwind mechanism while composing foreign boundaries. A callback completes its managed cleanup before ForeignEntry exports the error. Pop the actual ForeignCall barrier before importing that failure and starting outer managed search. Registered managed exceptions preserve their exact object and descriptor. Supported native errors use the explicitly selected opaque CoreLib System.Exception policy and a private raw-cause association, never a name-based nominal mapping or fabricated InnerException.

The two new initializer inputs separately exercise cleanup, replacement and cached failed access. Four native inputs exercise normal merge, same-managed-error round trip and two actual package errors. Their evidence does not cover wrapper reuse after export, host raw-cause restoration, native replacement/finally, arbitrary Error subclasses or realms, primitive thrown values, async EH or concurrent/cyclic/generic initializers. Those remain explicit current-core gates.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round associated native error composition

Design `runtime-associated-native-errors-round4.md` records this finite connected evidence.
Implement the recorded associated-error route without collapsing raw native identity, managed wrapper identity and replacement identity. A live strongly retained wrapper must survive callback export and later import as the same object; a root rethrow restores its raw cause after managed cleanup. A newly created managed arithmetic replacement remains distinct from the retained wrapper and has no manufactured native association. Preserve exact barrier exits before outer search and keep source code location, event-prefix evidence and final drained snapshots explicit.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round generic lifetime import boundary

Design `runtime-generic-lifetime-round4.md` records this staged input and Producer evidence.
Compose exact constructor initialization and readonly dataflow with real EH arms. Caller filter search must precede callee finally cleanup; catch observes the completed cleanup and the same non-null error. Track the same this allocation only through executed aliases, accept base/delegating initialization only after its successful edge, and require initialization before each reachable normal return. Failed constructors may preserve their explicit published object. Existing EH structure and runtime self-receiver guards do not replace the still-unimplemented static constructor CFG admission.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round returned-native-callable source and lifetime evidence

Design `runtime-returned-native-failures-round4.md` records this finite source/admission/execution result.
Use the actual returned-native-function failure as a finite integration of the existing two-pass EH algorithm. Only failure of the real native Reflect.apply is imported after the ForeignCall segment/barrier exits; result conversion and release bookkeeping cannot borrow this attribution. RF01 creates the registered opaque System.Exception with the original private raw cause. The caller filter sees InnerFinally zero, precedes inner unwind, and stores the same non-null error as catch; retry preserves those error references. Full physical C03/PE region and event order is retained. The handled roots exercise no restore/export and do not establish async, arbitrary throw values, cross-realm or browser behavior.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round retained-reader native C10 and HTTP evidence

Design `full-stack-retained-http-read-round4.md` records this native input and its concrete generated obligations.
The native C10 method supplies actual asynchronous cleanup lowering: two catch-object regions preserve pending result/error and the outer catch-Exception completes the builder fault; two ExceptionDispatchInfo Capture/Throw pairs are present. Do not relabel these as physical finally clauses or infer async acceptance from the existing synchronous two-pass EH runtime. A successful retry root returns its DTO only after enumerator and response cleanup. The canceled root preserves the original token and observed read-exception identity within that native process. Future generated work must retain error/result state across actual suspension, resumed dispatch and replacement cleanup failure. Current cleanup is synchronous; pending/faulting cleanup inputs are separate and not credited yet.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round pending-cleanup and finite source-control evidence

Design `full-stack-pending-cleanup-round4.md` and `runtime-returned-native-failures-round4.md` §12
record separate native and frozen-core admission evidence.

PC01 preserves the same underlying TaskCanceledException and caller token after two successful pending cleanups; PC02 selects the exact inner IOException; PC03 replaces it with a distinct exact outer IOException. Partial DTO/converter effects remain visible. Carry the pending outcome across actual async cleanup boundaries and rethrow identities through the fixed physical catch/ExceptionDispatchInfo lowering. This is native evidence; no additional generated EH result or changes to existing public exception contracts are claimed.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round shared static switch and EH recovery evidence

Design `switch-eh-recovery-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.

The recovered switch path composes the existing unchanged runtime's nested finally/filter/finally behavior. Two divide-fault rows observe the same non-null DivideByZeroException in filter and catch, both finally counters still zero during filter search, then inner finally, catch and outer finally in order. Four route leaves and the caught leave retain their physical target381. Synchronous generated switch/EH composition is current evidence, not new runtime logic, general async cleanup, generated C10 completion or cross-runtime reference identity.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round saved-field and value-receiver evidence

Design `switch-state-flow-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.
Preserve the saved scalar and writable value receiver across the actual normal try entry and two real finally executions. The new physical value-flow proof covers this finite normal-entry path; it does not grant handler-entry values, arbitrary EH joins or general managed-reference lifetimes. New-six targets each have 48 EH events and retain the old field value for the first switch before routing from replacement state on the second call.

The legal old-eight compatibility replay separately retains typed filter/catch/finally ordering, duplicate switch targets and native-observation agreement, with 98 EH events per format. It adds no exception definitions or new two-pass runtime algorithm. Native/generated async cleanup, awaiting handlers and the stopped malformed-control evidence remain outside this result.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round original C10 disposal component

Design `c10-dispose-component-round4.md` records the exact original-PE
component, completed independent evidence and remaining acceptance boundaries.

Preserve the original typed catch at try [14,167), handler [167,192), all leave paths and actual frame/region identity. Three failing first disposals keep one exact InvalidOperationException from source through the original catch and faulted returned task, with no synchronous escape. Per generated format all 51 EH events and seventeen original catch activations are connected to the exact 167 body/helper frame positions; the three fault dispatches select the real region and handler. Pending resume begins with no managed/EH stack retained from suspension.

Maintain exact opaque exception policy separately from complete runtime interface declarations; F05 does not implement the exception's omitted interfaces. Logical clean snapshots cover this component's managed/EH activation state only. Its current complete-projection profile does not inherit all filters, throw/rethrow, native callbacks or older interop paths merely because their source remains in core nine. Those historical results retain their own cores and scopes. General cancellation, cross-runtime exception behavior and ReadAsync cleanup still need separate evidence.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Keep original closed-state, caller-cancellation and empty-destination order.
Pre-await failures belong to the original MoveNext catch and fault/cancel its
returned value; a host guard or outer completion catch must not change where
they are observed. Preserve exact nominal ObjectDisposedException,
OperationCanceledException and TaskCanceledException identities, physical base
chains, ObjectName, sentinel relationships and retained token source.

The otherwise opaque ObjectDisposedException declaration permits only its exact
mapped static ThrowIf header; do not invent constructors or executable exception
bodies. Original try/catch offsets, state -2 stores and SetException/SetResult
calls retain their physical origins. Preserve Canceled separately from Faulted
and caller cancellation separately from source cancellation. These rows do not
expand filter/finally, arbitrary native error or general EH support beyond their
separately admitted public IR and existing owner gates.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

No exception is expected for the nine selected Int32 Min pairs, but that finite
result does not justify changing ordinary conservative Throw effects. Keep the
original Read closed/caller-cancellation/empty-destination order, typed catch,
sentinel identity, cancellation categories and exact token relationships in all
affected rows. Native ExceptionType and generated common ExceptionType remain
separate actual observations. Do not manufacture native boxing/delegate metadata
or infer an exception trace from aggregate call counts.

Mandatory next batch obligation:

Preserve each method actual exception/guard/EH outcome and failure stage. Apply
verified general exception/initialization fixes across eligible methods. Keep
reviewer failures, unsupported imports, admission rejection and target mismatch
distinct in the batch ledger.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Keep each actual stage failure, diagnostic, first failed dependency and available closure evidence before any repair. An import exception is an observed compiler frontier, not a successful negative language-behavior test. Group initializer execution, handler/filter/finally and cross-boundary exception requirements as shared mechanisms and automatically reschedule their affected roots. Do not convert absent expected exceptions, an unexecuted owner initializer or a truncated closure into a pass. Passive reader corrections retain their own failure history and do not authorize replaying the original target workload.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Profile28 initializer failure and exact exception projection

Preserve cleanup before initializer failure wrapping, cached TypeInitializationException
and inner identity, reentrancy and distinct closed generic owner state. The final
22-case initialization gate and four-case observation gate execute through the
same compiler and shared Runtime. Strict initialization belongs to the actual
target owner; ordinary instance dispatch cannot bypass its failure state.

Map only the independently matched original base Exception.get_InnerException
and get_Message signatures. Derived overrides remain ordinary dispatch rows.
Message preserves the original explicit nonnull managed-string carrier or known
runtime-generated message. Default and explicitly null-message legal inputs each
execute once per output and fail EXCEPTION_MESSAGE_DEFAULT_PROFILE; their admitted
publication is not supported behavior. Keep those two Runtime failures separate
from malformed-canonical semantic controls and from the initial Producer refusal
on opaque inner-field access. Broader default messages, derived-message behavior
and stack traces retain their own implementation/acceptance obligations.

## Profile29 unsupported vector elements and resources

Unsupported legal Vector<T> arguments remain valid instantiations. The retained
managed IsSupported algorithm returns false and the exact Count platform leaf
throws the modeled NotSupportedException. The ordinary gate checks repeated
cross-DLL/direct throws and finally traces, but does not compare exception
message text. Original caller-site exception/type dependencies are independently
required; a rehashed header-origin substitution rejects semantically.

The corrected exact Count trigger activates original-PE resource validation
without inventing an SR managed body or dropping existing initializer duties.
Preserve the first complete candidate and its review finding. The separate
resource-value mutation remains statically blocked at the trusted Runtime path:
no canonicalizer, Verifier, target or actual path rejection ran. This cannot be
credited as message coverage or a resource semantic refusal. Prior default/null
Message failures and broader exception obligations remain unresolved.

## Profile30 address effects before SkipInit

SkipInit itself has no referent dereference or placeholder managed failure, but
its original address expression still evaluates once and may mutate, throw or
initialize static state. Preserve original catch/finally order and cached owner
failure even when the addressed field is never read afterward. The main gate
records 66 EH events, seven complete finally traces, two caught exceptions from
argument evaluation and two caught TypeInitializationExceptions per output;
StrictStorage and FailedStorage initializers each run once, with no active frames
left at completion.

Do not import the physical PlatformNotSupportedException placeholder as the
intrinsic's Runtime behavior or drop address-site exception/initializer duties.
Readonly permission refusals occur in Producer before Verifier or target and are
not runtime exception positives. Three original Span throw helpers remain
uninvoked branches; these finite observations establish no general EH coverage.

## Profile31 access, initialization and support-domain failures

Preserve original address evaluation before a byte access, including throws and
strict static-field initialization. The primitive gate records 53 EH events and
one attempt each for the successful and failing initializers, with cached outer
exception identity. Vector's 12 managed boundary failures retain complete finally
traces and unchanged destinations; its gate records 163 EH events. Both output
formats close every frame and EH activation.

FLOAT_NUMERIC_NAN_BITS_PROFILE is a separate Runtime support-domain refusal,
not a managed CLR exception or a canonical semantic control. Seven calls per
output contain three exact refusals followed by managed state observations and
a successful complete-cell overwrite; no CLR payload oracle is used. A partial
cross-cell refusal commits neither cell. Keep these outcomes separate from the
five Producer readonly refusals and the generic-size whole-root Producer stop.
The maintained handoff preserves all actual attempts and their exact boundaries.

## Profile32 finite-size Runtime refusals and cleanup

A supported sizeof query has no managed throw or initialization effect. Original
Unsafe.SizeOf<T> remains a generated managed body. The separate unsupported-size
gate admits six legal ordinary inputs, then requires exact non-ManagedError
SIZEOF_CLOSED_LAYOUT_PROFILE refusals. These are target support-domain outcomes,
not CLR-invalid programs, modeled CLR exceptions, canonical semantic controls or
Producer permission refusals. No CLR size-oracle run belongs to this gate.

Each output uses one fresh Runtime for six Probe/Observe pairs. Attempts and
LastInput advance before the size call, Phase remains 10 + input, Completed
stays zero and the Phase99 continuation never runs. The six generated Observe
returns contain thirty complete integers. All four generated methods execute
in fourteen contexts, with original SizeOf invoked six times and no Runtime
leaf calls. Every refusal and subsequent observation leaves clean frame/EH
state. Keep these counts separate from the positive gate, four canonical
controls and the whole-root Producer stop at original BitCast.

## Profile33 original managed guard and EH evidence

Preserve BitCast's original unequal-size/value-type guard and its original
NotSupported throw helper. Fourteen ordinary managed-guard cases execute that
helper 28 times per output. The complete positive records contain 325 audited EH
events, with all frame/EH state clean. They include actual argument-evaluation
behavior; no replacement helper or default exception-message algorithm is added.

The 91 generated but uninvoked bodies comprise four ThrowHelpers, 83 SR getters
and four other SR bodies including initialization. Retaining them proves
closure, not execution of their errors, messages or resources. The separate
eleven-scenario Runtime boundary now executes exact non-managed codec/NaN/size
refusals with zero NotSupported-helper calls. Its 22 calls and 66 state integers
per output remain separate from the managed guards and four canonical controls;
the original throw body stays generated but uninvoked. Whole-root Vector128
failure remains Producer-only, with no managed target throw.

## Profile34 original unsupported lanes and element errors

Keep physical storage acceptance separate from original lane-error algorithms.
The primary query matrix observes 25 typed NotSupported cases across five
families while all 85 actual vector-size/reference-free-payload queries succeed.
Twenty fixed-family refusals run original managed guards, the original resource
switch/getter path and exact explicit-message constructor; Numerics Count keeps
its existing platform contract. Twenty element-boundary throws preserve the
original ArgumentOutOfRange path.

Both primary outputs match complete prewritten/CLR records and finish all
897 EH events with clean frame/EH state. Uninvoked SR getters and the separate
parameterless NotSupported helper receive no message/throw coverage credit.
Default/null exception-message support is not inferred. The eleven-scenario BitCast Runtime boundary retains all exact non-managed
refusals. The revised SizeOf gate retains four refusals and now returns sixteen
for certified Vector<Boolean>/Vector<Char>, including original post-call state
stores. Preserve the historical six-refusal result separately. The independent boundary
artifact audit passes without new compiler, CLR or target execution.

## Profile36 admission failures and Runtime-domain state

Keep original managed evaluation, initialization and exception behavior through
the exact readonly-data projection and original managed constructor/getter calls.
Do not invent managed exceptions for invalid physical storage or unsupported
profile domains. Five canonical semantic refusals, one data-only profile refusal,
and two readonly Producer refusals remain distinct admission evidence with no
negative Consumer publication or target execution.

Seven valid-source Runtime probes establish finite formation/access/layout
boundaries. Each exact non-Managed refusal is followed by an original generated
Observe call and complete state comparison; require clean managed/EH frames on
every step. Each format observes seven refusals, seven returns and 224 integers.
Do not execute those probes on CLR or claim a CLR error oracle. This does not
widen unsupported Boolean/NaN data, default exception messages or raw layouts.
The whole-root Sqrt InternalCall refusal is a compiler boundary, not an observed
managed exception or target test.

## Profile38 direct-helper null and opaque-carrier refusal domains

Require both exact NullReferenceException TypeShape and RuntimeAbi dependencies
on original callers of object.memberwise-clone. The helper itself checks null
before storage inspection. Ordinary callvirt Array.Clone null observations do not
replace the direct-call witness. Deleting either caller dependency in canonical
C03 must independently refuse at MISSING_DEPENDENCY before Consumer/targets.

The separate target-only boundary has four calls across three root definitions
per output: D0 reaches managed
NRE through original Array.Clone; R0 reaches plain OBJECT_CLONE_UNSUPPORTED_CARRIER
through original Delegate.Clone; two subsequent Observe returns yield all ten
Int32 values. Require clean frames/EH after every step and identical recorded final
Runtime snapshots. Both Runtime clone calls fail as expected, with zero successful
clone returns and zero managed-clone credit;
original Array/Delegate Clone each run once, Seven twice and the cctor once. Do not execute this
native-null probe on CLR or claim a differential refusal/null-safety oracle.

## Profile39 original override effects and exceptional continuation

Keep strict selected value-owner initialization attached to the original caller
and IL offset, with the original dependency and conservative effects. Removing
that cctor edge must independently refuse at MISSING_DEPENDENCY. Retain once-only
receiver evaluation and every mutation completed by the own override before a
throw. Original catch/finally behavior and the common frame/EH cleanup must allow
later roots to execute with clean state.

The 9/65 ordinary/ref-struct corpus records complete value/ref effects, catch and
finally counts and identical final ordinary/compact Runtime snapshots. It has no
per-event exception payload or full branch coverage claim. N0's no-own-override
failure is a bounded Producer admission refusal with zero Verifier/targets, not a
managed exception. Canonical controls stop at independent Verifier with zero
Consumer/targets. Preserve original formatting/error paths when the complete-root
request reaches localloc; stack-storage unwind is an unaccepted next obligation.

## Profile40 true-owner cleanup and guarded unknown reads

Attach frame storage to the actual allocating call frame. Release it through that
frame's finally after its own managed/EH cleanup on return or unwind; child exit
must not release parent regions. The null-tracker path leaves existing calls
unchanged. Retain original exceptional branches, strict initialization and original
Span constructor exceptions rather than replacing managed algorithms.

The positive fixture releases all 23 regions / 146 bytes per output. Four separate
fresh-Runtime unknown-byte calls reach plain FRAME_STORAGE_UNINITIALIZED_READ with
zero completed observations and no CLR or managed-exception equivalence claim.
Full frameStorage objects and exact cleanup predicates are retained; raw frame/EH
arrays are not stored by that boundary runner. Resource-budget refusals also remain
profile-domain errors and add no unexecuted CLR resource-exception evidence.
