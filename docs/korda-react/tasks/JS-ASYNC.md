# JS-ASYNC — preserve actual synthesized async bodies and suspension state

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement proposed declaration contracts 0.4.0 from Design `d48d1b88375e2018b77c16e8fd896f5fe0670c5a`.
The authoritative declarations are `public-contracts-core.md`,
`public-contracts-backend.md` and `public-contracts-ecosystem.md`; selected language
architecture is `compiler-frontend.md` and `language-implementation.md`.
Product implementation remains unauthorized. Linux is the build-host scope.

Start after **JS-FOUNDATION**, which seeds real contract types and project/fixture
registration without domain algorithms. Acceptance requires **JS-STATIC-IL-IMPORT, JS-TASKS-CANCELLATION, JS-CLOSURES-DELEGATES, JS-LOCATIONS, JS-EXCEPTIONS, JS-VALIDATION**.
Use frozen real interface fixtures to begin in parallel; substitute components
cannot establish emitted C# language coverage. This packet owns no graph, registry,
solution-wide edits or another module's source.

## Exclusive paths

- `src/JavaScript/Korda.JavaScript.Lowering/Async/**`
- `tests/JavaScript/Async/**`
- `tests/JavaScript/Conformance/Fixtures/async/**`

## Sources and division of work

Roslyn1324e1d3 AsyncRewriter, AsyncMethodToStateMachineRewriter,
AsyncExceptionHandlerRewriter and actual Emit output supply C# state-machine
synthesis. Runtime deae2e32 builders/awaiters supply protocol semantics.
JS-TASKS-CANCELLATION owns their library implementation and contexts; this packet
owns import recognition, verification, representation and legal optimization.
There is no requirement to implement a second complete source async synthesizer.

## Algorithm

1. Import the actual state-machine type, MoveNext/SetStateMachine, state/spill/
   awaiter/builder fields and selected MethodReferences. Join source provenance
   from AsyncStateMachineAttribute and PDB state-machine information by exact
   symbol identity, not generated-name patterns.
2. Verify the builder Create/Start/GetTask/Await(On|UnsafeOn)Completed/SetResult/
   SetException calls and all return/resume states. Custom builders/awaiters use
   their actual selected methods and protocols, not a Task-specific name rewrite.
3. Preserve value copying around first suspension. A value state machine moves to
   stable boxed storage once; a class state machine retains its instance. Future
   callbacks reuse that stable cell, not a transient local Roslyn may overwrite.
4. Completed awaits execute GetResult synchronously. Incomplete registration
   detaches only the current MoveNext activation segment on return. Preserve
   logical activation IDs, phase, pending transfer and cleanup; resume reconnects
   to the current caller chain without reviving former callers.
5. Actual generated synthetic catch-all selects AsyncCompletion before caller
   filters can see a pre-await failure. Unwind inner cleanup, revoke completion
   activation, then invoke builder SetException. A builder failure is a new throw.
6. Preserve actual Roslyn exception transformation for awaited catch/finally:
   captured exception/EDI, pending return/goto, cleanup await and replacement
   exceptions have their emitted staging. Canonical RegionBody/FilterPlan and
   effect validation must survive freeze and an independent backend consumer.
7. Optimize only after proving live fields, state transitions and continuation
   ownership. Synchronous fast paths may avoid allocation only under semantic
   identity/context/fault constraints. Ordinary output never blindly replaces
   Task/ValueTask/custom await with JS Promise/async semantics.

## Acceptance

| Case | Expected result |
| --- | --- |
| Await already completed Task | No unconditional microtask; source trace1234 and result7 |
| Fault before first incomplete await | Caller filter0 until observation; Task faulted and body finally done |
| Await in finally while a prior exception is pending | Roslyn staging trace12345 and correct replacement behavior |
| Reused local around first suspension | Stable state instance resumes with preserved fields |
| Async iterator awaiting cleanup through this protocol | Shared state/cancellation join; iterator owner controls iteration contract |
| Custom awaiter/custom builder, AsyncLocal/context suppression | Exact selected methods and independent context behavior tests |
| Two interleaved async methods | No leaked ambient EH activations or revived caller handlers |

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Async/Async.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite async --configuration Release --require-generated
```

Count actual allocations/suspensions and retained roots. Completed-await paths
must not gain forced scheduler turns. State-machine locals are bounded by actual
liveness; verify suspend/resume region identity and finally completion directly.
Full custom-builder/context/async-void coverage remains a gate, not an inference
from the bounded round-two completed/pending probes.

## Round-three implementation evidence

R3-L04 now executes a source-defined generic custom builder selected by a
method-level attribute. Its emitted Create/Start/get_Task/await/SetResult and
SetException bodies produced historical traces 1342, 13724 and 13725 for completed,
pending and faulted paths. A caller filter and awaited finally extend the fault trace
to 1372589. This is source execution, not a manually invoked builder model.

Builder.Start must restore the caller's logical context after initial MoveNext.
Continuation registration captures an immutable AsyncLocal map; updates use
copy-on-write and resume reinstates/restores context around MoveNext. Safe token
registration captures the map; UnsafeRegister does not. R3-L04's ten cases pass
both JS variants with independent .NET observations and zero remaining EH frames,
including ConfigureAwait(false) retaining ExecutionContext, Capture/Run,
flow suppression disposal and synchronous Delay(0). R3-L05 executes ref-like
values in separate segments on opposite sides of an await. Full scheduler,
notification/failure and async-void coverage remains required. The precise source
and algorithm map is Design's language-validation-round3.md.


R3-L10 retains a later scheduling counterexample instead of treating the old
Task.Yield trace as a fixed total order. The unchanged .NET source/PE produced
13724 in 27 of fifty BuilderPending invocations and 13742 in the other 23, with
result 9 throughout. A separate TaskCompletionSource-gated fixture completes only
after obtaining the custom task. Its ten requests execute the real generic
builder, pending success/failure, filter/awaited cleanup and context operations;
all pass both JS variants against .NET, with zero frames (53 methods/1,414 nodes).
The original race source, requests and differential failure remain unchanged.
Design language-validation-round3.md §18 distinguishes the historical observation
from this actively synchronized regression and retains wider scheduler gaps.

## Fourth-round retained-reader native C10 and HTTP evidence

Design `full-stack-retained-http-read-round4.md` records this native input and its concrete generated obligations.
The retained-reader native input provides actual fixed-PE AsyncStateMachineAttribute, IAsyncStateMachine edges, builder/awaiter fields, MethodSpecs, IL and EH for C10ClientInput.ReadAsync and its byte bridge. C10 MoveNext has 855 IL bytes, three catch regions and four AwaitUnsafeOnCompleted sites; the stream methods use actual generic and nongeneric value-task builders. Preserve exact symbols, by-reference state updates, retained receivers and all completed/pending await paths when implementing the generated lane. Whole common/HTTP PE inventories include native instrumentation and are not demanded generated-body counts. No Producer, Verifier or generated target runs here. Physical cleanup await sites whose adapters complete synchronously do not establish suspended cleanup.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round pending-cleanup and finite source-control evidence

Design `full-stack-pending-cleanup-round4.md` and `runtime-returned-native-failures-round4.md` §12
record separate native and frozen-core admission evidence.

PC01–03 add a real native reference for suspension in two cleanup layers after a canceled read. The actual IValueTaskSource status/registration witnesses leave the C10 root incomplete at each gate. Future generated lowering must retain the exact pending exception and ownership state across both await continuations, including inner and outer replacement. The fixed bridge and C10 state machines are real PE inputs; physical catch/ExceptionDispatchInfo lowering and native completion do not establish generated async acceptance.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round shared static switch and EH recovery evidence

Design `switch-eh-recovery-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.

The motivating unchanged C10 MoveNext has an actual state-field load at IL 1, store to local 0 at IL 6, protected entry at IL 7 and a local-fed switch at IL 8. Current profile 7 establishes selector locals only within their block and does not admit field-derived selector operands. This is a passive physical/source gap, not an observed current Verifier refusal or async execution. The next legal input must distinguish the captured pre-try value from a changed-field reread and same-type alternatives, with independent receiver/field/local/reaching-value and EH-entry proof. The actual C10 owner is a value type; current shared code separately lacks ldloca/initobj, exact value-receiver Location and CopyRequired value-copy integration. The already reviewed runtime-generated-values-round4 section 3 supplies Local/Parameter/FieldExpression Location, exact referent TypeId, CopyRequired loads/stores, CopyExpression and Default-plus-Store initialization. Reuse that established route; selector relaxation alone cannot import or execute C10. The source-bounds-02 report is passive, with zero admission/target calls. Async state machines, builders, awaiters, ValueTask and C10 remain separate future closure; this appendix changes no task state or acceptance claim.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round saved-field and value-receiver evidence

Design `switch-state-flow-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.
The new finite FieldState result closes a concrete prerequisite: actual Struct State/Shadow fields, writable value receiver, TypeOperationExpression with TypeOperationKind.Default plus Store, copy-required ordinary reads, and a scalar saved before normal try entry that still controls a later switch after the field is overwritten. This is a synchronous two-method fixture with Int32 parameters/results and zero explicit CopyExpressions, not the actual C10 state machine.

Retain the remaining actual C10 obligations: broader state-machine field shapes and locations, builder/awaiter interfaces, Task and suspension/resumption, saved contexts/lifetimes and generated transport/read-cancellation/pending cleanup. Existing public Location/CopyRequired/CopyExpression mechanisms should be reused when those inputs are admitted. The ordinary value-copy follow-on is separately attributed, and the ordinary client bounded-buffer default is unchanged. No async execution or Full Stack completion is credited here.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round ordinary argument and return value copies

Design `value-copy-boundaries-round4.md` records finite current-core execution
and its remaining source/metadata obligations.

Ordinary by-value Struct argument/return and detached-local separation now have actual six-row execution on unchanged core eight. This closes that finite prerequisite beyond the preceding saved-field fixture's four Load/four Store copy flags and zero CopyExpressions. It remains a synchronous two-method nongeneric input with no EH or await; no async state-machine body is executed by these rows.

Continue to preserve exact value snapshots versus writable locations when admitting real state-machine fields, builder/awaiter interfaces, suspension/resumption and pending cleanup. Original C10 generated transport/read/cleanup, context and lifetime transfer, fault identity and repeated disposal require their own exact source/PE/native/generated evidence. Later component reference or successor-core work is not included in this value-copy publication. No client default, task state or full-stack completion changes here.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original C10 disposal component

Design `c10-dispose-component-round4.md` records the exact original-PE
component, completed independent evidence and remaining acceptance boundaries.

The original C10 DisposeAsync kickoff, MoveNext and SetStateMachine are now imported with their actual metadata. Kickoff and MoveNext are actually entered through the normal generated route; SetStateMachine is imported and emitted with zero dynamic entries. The five modes exercise synchronous completion, two pending continuations and three fault outcomes; original state fields, branch decisions, await and catch logic remain in the imported IL. The seven runtime value families and exact physical builder/awaiter/member contexts are prerequisites, not a rewritten business state machine.

Store the builder Task before copying the state into its retained box; resume the exact typed state location through its actual IAsyncStateMachine MethodImpl and release the retained state after completion. Each generated format records two captures, two resumptions, two releases, seventeen MoveNext entries and 39 async events. SetStateMachine remains statically present with zero entries. Only inline success and Task-backed ValueTask/token-zero ConfigureAwait(false) behavior is covered. The context flag is preserved data; generic scheduler/ExecutionContext, source-backed tokens, cancellation distinctions, ReadAsync and unrestricted async acceptance remain open.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round explicit identity-tree representation

Design `identity-tree-round4.md` records exact structural identities,
completed codec and affected-component evidence, and remaining acceptance gates.

Preserve actual state-machine, builder and awaiter identities across the explicit tree migration. Open physical member symbols, admitted closed type/method contexts, actual generic IAsyncStateMachine constraint and MethodImpl body selection must still agree. Store Task identity before copying suspended state, resume the retained typed location and release it according to the original control flow; changing canonical keys supplies no alternate async implementation.

The original five imported bodies still include unentered SetStateMachine in the retained cases. Fresh affected execution must independently check actual kickoff/MoveNext entries, captures/resumes/releases and final snapshots. Keep original Task-backed/token-zero ConfigureAwait(false) scope; source-backed tasks, scheduler/context equivalence, cancellation distinctions, result-bearing ReadAsync and the paused generic lane remain open. This identity increment adds no async definition or BCL role credit.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Preserve both original kickoff/MoveNext/SetStateMachine closures and actual
MethodImpl rows. The eight imported bodies do not imply eight entered bodies;
SetStateMachine requires separate observed entry credit. The Read body owns its
guard order, real empty-chunk loop, retained current window and completion.

Before suspension, publish the task into the typed builder before copying the
state machine, then retain the real state and Boolean configured awaiter. Resume
enters the exact original MoveNext in a fresh checked frame, restores/clears its
saved awaiter and observes its outcome without re-running the caller guard.
The original catch performs SetException and the original success path performs
SetResult. No host state-machine rewrite or extra completion catch may replace
them. Validate shared machinery with the one explicitly justified old Dispose
ordinary run, while retaining separate Read ordinary/compact result gates.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

The original Read state machine owns its actual Math call at IL 250 and every
subsequent Slice/CopyTo/remainder update. Replacing that one mapped member with
its selected managed body must not substitute or re-schedule the business state
machine. Preserve existing task-before-state-copy, original guard/resume order,
catch/completion and exact MethodImpl behavior. Imported state-machine bodies and
their actual entry counts remain separate. Both affected formats now pass fourteen
complete rows and independent async/EH review. Keep 1,072 body/helper entries
separate from 49 actual EH activation frame IDs; no full raw per-call trace is
captured.

Mandatory next batch obligation:

Batch builder/awaiter/state-copy/dispatch failures by shared async mechanism and
automatically propagate fixes through eligible closures. Keep imported state
machines, entered bodies and compared outcomes as distinct stages. Reuse completed
unchanged stages and preserve true new differential obligations.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.
