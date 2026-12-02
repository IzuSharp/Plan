# JS-TASKS-CANCELLATION — implement Task, value-task sources and cancellation

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Implement the proposed 0.4.0 declaration contracts from Design `b4bd59c639f7db5ac36876c1c642ca3b407e263b`.
`public-contracts-core.md`, `public-contracts-backend.md`,
`compiler-frontend.md`, `language-implementation.md`, `runtime-semantics.md`
and `language-validation-round2.md` define the shared data and experimental limits.
Contracts: JS-C01, JS-C03, JS-C05, JS-C06, JS-C13. Linux is the only build-host scope.

Start dependency: **JS-FOUNDATION**. Foundation seeds the actual declaration
assembly, project registrations and fixture protocols; it implements no domain
algorithm. Work may begin using those real interfaces and independently verified
frozen inputs. No duplicate BoundModule/TypeId/runtime ABI is permitted.
Acceptance dependencies: **JS-TYPE-DISPATCH, JS-LOCATIONS, JS-EXCEPTIONS, JS-VALIDATION**. Acceptance consumes their actual
modules. A mock run cannot establish generated C# language coverage.

JS-ASYNC owns import/lowering of actual Roslyn synthesized state machines and
suspension semantics. This packet owns Task/value-task/cancellation/context library
algorithms and exact member adapters. No task/async acceptance dependency cycle is
permitted; low-level tests use the frozen canonical state-machine fixtures.

## Exclusive files

- `packages/javascript/runtime/tasks/**`
- `packages/javascript/runtime/cancellation/**`
- `packages/javascript/runtime/execution-context/**`
- `src/JavaScript/Korda.JavaScript.Library/Tasks/**`
- `tests/JavaScript/TasksCancellation/**`
- `tests/JavaScript/Conformance/Fixtures/tasks-cancellation/**`

The shared contract declaration files retain their separately named original
owners. This packet does not edit project/solution registration, another domain's
algorithms, graph, conformance runner or registry. JS-INTEGRATION owns final joins.

## Mature source and adaptation

Runtime deae2e32 Task/TaskOfT, AsyncTaskMethodBuilderT.SetException,
ManualResetValueTaskSourceCore.GetStatus/GetResult/OnCompleted,
CancellationToken.Register and CancellationTokenSource.Register/
ExecuteCallbackHandlers are algorithm authorities. Use the actual version/late
registration/LIFO/copy behavior, not a Promise-only approximation. AsyncLocal,
ExecutionContext and SynchronizationContext are separate pinned source obligations.

## Concrete algorithm and handoff

1. Implement typed pending/succeeded/faulted/canceled state and exactly-once
   completion. GetAwaiter.IsCompleted is synchronous state inspection; completed
   GetResult returns/throws without an unconditional microtask. TaskCompletionSource
   TrySet returns false after completion while Set variants throw.
2. Builders use the exact generated protocol. SetException recognizes the managed
   OperationCanceledException hierarchy and preserves original token/exception.
   Before-first-await faults are caught by the generated completion activation;
   no caller filter runs until the fault is observed.
3. ValueTask distinguishes direct result, Task, and IValueTaskSource plus Int16
   version token. ManualReset sources validate token, reject a second pending
   continuation, preserve captured error ordering, and schedule late registration
   asynchronously where the pinned source requires it. Source interface calls
   use actual constructed interface slots.
4. CancellationToken copies preserve source identity. Register after cancellation
   executes immediately; Cancel marks state first and invokes live registrations
   in LIFO order. Disposal removes roots. Linked sources release child registrations.
   Callback failures run through an owned managed catch, aggregate or propagate
   according to Cancel's selected overload, and cannot run outer filters early.
5. Model logical ExecutionContext/AsyncLocal flow, suppression and continuation
   capture explicitly. SynchronizationContext/TaskScheduler select documented host
   queues. Browser/Node use no synchronous blocking wait that freezes the host;
   blocking APIs require an explicitly capable host path and exact diagnostic.
6. The native pending adapter returns Task identity and completes through ForeignEntry.
   Register token -> AbortController before I/O, preserve original token on OCE,
   and unregister in every completion/cleanup branch. AbortError text alone is
   insufficient. Async-void routes failures to its explicit context/host contract.
7. Expose cancellation registration/requested/operation-canceled helpers to clients
   through the runtime helper catalog; clients must not inspect private token fields.

## Required positive, negative and combination fixtures

| Input / operation | Required result / observation |
| --- | --- |
| Completed await versus pending Yield | No extra turn for completed result; pending continuation runs after caller progress |
| Set/TrySet after completion | Set throws, TrySet false; original completion stays unchanged |
| Reset/version wrap and stale IValueTaskSource token | Correct version wrapping and InvalidOperationException for stale operation |
| Register1,2,9; dispose9; cancel; late register3 | Trace213, no retained registrations |
| Async canceled body | Original token; IsCanceled=true and IsFaulted=false |
| Callback throws while caller has filter | Owned cancellation handler/aggregation runs before caller search |
| Actual pending fetch cancellation | Abort read, release lock/registration, preserve managed token; generated finally runs |

Each generated case records original source, .NET control, compiler/profile/body
hashes, canonical IR verification, emitted output and actual runtime/provider
closure. Preserve failure observations before repair. Record method/member IDs
and scenario IDs separately from input permutations, variants and assertion count.
The component lane may validate an owned artifact; only the generated lane may
claim C# -> IR -> JS behavior. Negative input must produce a structured diagnostic
at the responsible boundary, not an unexpected host exception.

Future commands:

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/TasksCancellation/TasksCancellation.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite tasks-cancellation --configuration Release --require-generated
```

These are implementation acceptance commands, not a claim the product projects
already exist. Use the named pinned upstream tests and add the adversarial
combinations below; do not substitute only the research happy-path examples.

## Costs and completion gate

Completed Task/ValueTask fast paths avoid forced Promise scheduling; report actual
Task/source allocations and continuation registrations. Completion clears callback
roots. Context-flow and async-void tests are independent gates, not implied by a
Task.Yield example. Use bounded stack/reentrancy safeguards preserving the selected
scheduling contract and reviewed same-fixture regression budgets.

Completion requires source/license mapping, exact implemented symbols/shapes,
actual command results, unresolved branch/member inventory and independent peer
review. Research experiments do not authorize product implementation. Any real
platform constraint requires a precise failing operation plus tested alternate
routes; difficulty is not evidence of impossibility.

## Fourth-round retained-reader native C10 and HTTP evidence

Design `full-stack-retained-http-read-round4.md` records this native input and its concrete generated obligations.
Use the concrete native C10/HTTP reference to constrain future Task/ValueTask and cancellation integration. At cancellation, the actual underlying ReadAsync, MoveNextAsync and caller root are all pending after converter/setter effects. The original token survives send, body acquisition, enumeration and read; the root is canceled without a DTO. Within each native process the captured read exception and root exception are identical observations, while exact subtype/message/HResult are not imposed across implementations. Retain the actual builder/GetResult/completion protocol and avoid an unconditional Promise or microtask substitution. Only source-owned controlled-stream registrations are counted; no hidden HttpClient registration/pool cleanup is proved. The existing generated task runtime is not accepted by these native calls.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round pending-cleanup and finite source-control evidence

Design `full-stack-pending-cleanup-round4.md` and `runtime-returned-native-failures-round4.md` §12
record separate native and frozen-core admission evidence.

The three new native definitions observe six actual pending cleanup ValueTasks, one continuation registration and one GetResult per first-operation gate, and same-scope retry. Preserve the original read cancellation token/error in PC01, while PC02/PC03 fault with the exact selected cleanup exceptions. Original owner disposal succeeds and is consumed once before authored GetResult returns or throws. The observed one status query is finite evidence, not a universal await protocol restriction; unused retry gate objects add no suspension credit.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round original C10 disposal component

Design `c10-dispose-component-round4.md` records the exact original-PE
component, completed independent evidence and remaining acceptance boundaries.

The source-informed runtime substitutes exact physical Task/ValueTask builder and awaiter members through the shared typed asyncMember dispatcher. Their admitted closed contexts, effects, real value fields, task identity and exception identity remain explicit. The five actual modes observe inline success, an already-faulted Task, pending success, pending fault and direct source throw through the original component; each pending Task path has one continuation. Every faulting first call returns a faulted ValueTask with the source sentinel identity; second and third calls use the original closed-path success logic.

Task identity must be shared by the kickoff result and copied builder before suspension, completed once and released with the retained state. The current profile admits Task-backed carriers and token zero; source-backed IValueTaskSource and unimplemented token paths fail closed. A copied CancellationToken declaration and acquired source do not establish cancellation behavior, canceled-versus-faulted distinction, registrations, scheduler fairness or general context flow. Preserve those existing acceptance obligations without recording this finite five-mode component as their completion. GC.SuppressFinalize being called supplies no finalization measurement.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Represent nominal `Task<T>`, exact result type, Pending/Succeeded/Faulted/Canceled
state, result, original exception, cancellation token and continuation/box state
explicitly. A missing result must remain distinct from false and zero. Generic
success keeps the result separate from its closed-type success sentinel; pending
task publication precedes state copying. Complete results according to T.

Preserve caller OperationCanceledException versus source TaskCanceledException,
their original exception identities and distinct source token references. A
caller canceled during suspension does not add a resume-time poll; the next
original call still checks its token. Inline and Task-backed token-zero routes
have this finite gate. General IValueTaskSource versions, callback registration,
linked-source cleanup and context/scheduler behavior retain existing obligations.
AsTask-named host observations and task inventory reads do not grant compiled
AsTask, extra completion work, GC or allocation credit.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

Retain the existing typed Task/result/cancellation mechanism unchanged by this
Math-only runtime delta. False and Int32 zero remain valid present results,
including the inherited pending-false Read definition and the direct equal-zero
Math definition. Preserve actual nominal task/result types, sentinel identity,
source/caller cancellation categories and token relations in the affected complete
rows. This adds no source-backed ValueTask, scheduler/context or new
cancellation-family acceptance and does not authorize an old CLR replay.

Mandatory next batch obligation:

Share typed-result/task/token/host-continuation evidence across methods governed
by the same mechanism. Retain exact official/differential inputs and cancellation
categories. Record blocked stages accurately; do not infer execution credit or
replay unchanged CLR merely because another method is indexed.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Record CancellationToken.None and ValueTask.CompletedTask only in the exact finite default-return behavior domain established by independent native/generated evidence. Preserve their complete logical fields, physical return types and separate per-format body-entry/read counts. The ordinary-body selector remains generic; a special intrinsic fallback certificate records the applicable CLR/JIT authority without turning all ordinary members into a certificate whitelist. These observations prove no cancellation propagation, registration, scheduling, continuation, IValueTaskSource, equality, completion lifecycle or additional task member. Expand future support through the shared task/cancellation mechanisms and automatic batch validation.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.
