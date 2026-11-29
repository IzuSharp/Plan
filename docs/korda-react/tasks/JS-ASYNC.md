# JS-ASYNC — lower C# awaiters and compatible task state

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C03/05 version 0.1.0 from Design `35a2f96fd5d0f567671989b9daf4d0eb426846ad`,
`runtime-semantics.md` async/cancellation sections, `compiler-ir.md` P04/P05 and
`language-coverage.md` F13. Task/ValueTask are managed facades with explicit Promise
interop; completed C# awaits must not gain an unconditional microtask suspension.

Start after JS-FOUNDATION using frozen awaiter/IR/EH contracts. Acceptance requires
JS-EXCEPTIONS, JS-IR and JS-VALIDATION. Location/generic interfaces can use frozen
fixtures for isolated acceptance; actual generated struct/ref/custom-builder
integration is a JS-LANGUAGE-COVERAGE requirement.

## Owned files and source basis

| Owned path | Work |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.Lowering/Async/` | Awaiter protocol, liveness/spill plan, state machine and builder calls |
| `packages/javascript/runtime/tasks/`, `packages/javascript/runtime/cancellation/` | Task/ValueTask/source tokens, continuations, cancellation and linked registrations |
| `packages/javascript/runtime/execution-context/` | Logical ExecutionContext/AsyncLocal/SynchronizationContext and scheduler integration |
| `tests/JavaScript/Async/`, `tests/JavaScript/Conformance/Fixtures/async/` | Async/custom-await/cancel/context/differential fixtures |

Roslyn `1324e1d34a0490454837a22370e75bbaeecffb87`: AsyncRewriter,
VerifyPresenceOfRequiredAPIs, async spill/EH/builder tests. Runtime
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`: Task.cs, ValueTask.cs,
IValueTaskSource interfaces, CancellationTokenSource.Register/
NotifyCancellation/ExecuteCallbackHandlers (DS-10/17/18). Port semantics and
selected tests with notices; CLR runtime-async machinery is not a JS dependency.

## Ordered implementation

1. Consume bound GetAwaiter/IsCompleted/OnCompleted or UnsafeOnCompleted/GetResult
   and selected builder members as exact method references. Custom awaitables and
   method-level builders remain ordinary supported protocols.
2. Run the method immediately. At each await, evaluate the awaitable once, obtain
   awaiter, and if completed call GetResult and continue synchronously. Otherwise
   spill only live state, detach EH activations, register one continuation and
   return the builder's result.
   Each initial/resumed MoveNext turn installs an ordinary synthetic
   AsyncCompletion catch-all EH activation outside the body regions and inside
   the caller context. A body failure selects it, runs inner cleanup, then faults
   the builder without invoking the caller's filter. Remove this activation
   before invoking completion callbacks; a builder failure starts a new search.
   Suspension detaches only this MoveNext's owned EH segment, leaving a still
   running synchronous caller's activations intact. A resumed turn restores its
   own logical regions under its current entry context, not obsolete caller
   handlers saved from the initial invocation.
   Preserve logical activation IDs/phases and selected exception/Leave state
   across suspension, including AsyncCompletion. Reattach parent links without
   rerunning a selected filter; allocate fresh IDs only for new region invocations.
3. Resume with captured logical context and EH path, restore locals, call
   GetResult and continue. Catch body failures into the selected builder; don't
   synchronously throw from an ordinary async Task method invocation.
4. Implement Task state/result/fault/cancellation, continuation registration and
   await exception unwrapping separately from Wait/Result aggregation. Host
   blocking availability is an explicit capability; async behavior is not removed.
5. Implement ValueTask inline/task/source variants and source version tokens.
   Respect single-consumption source contracts and ConfigureAwait behavior; don't
   make arbitrary ValueTask reuse valid by wrapping every instance in Promise.
6. Carry ExecutionContext/AsyncLocal across continuations. SynchronizationContext
   and scheduler choose dispatch; async-void failure uses the configured context
   or host unhandled-error path. Never leave a global EH stack active while pending.
7. Implement cancellation source/token identity, LIFO current-runtime callbacks,
   late registration, unregister/dispose, linked sources and callback exception
   policy. AbortSignal bridging remains a declared JS-C06 boundary adapter.
8. Add Task combinators, delays, continuation options and cancellation operations
   through the per-member library manifest. Missing methods fail at build time.

## Acceptance

| Input/scenario | Expected observation |
| --- | --- |
| Async method awaits Task.FromResult(1) between enter/after traces | `before, enter, after, caller:true`; result available synchronously |
| Same shape awaits an incomplete TaskCompletionSource | Caller returns before after; after runs once when completed |
| Throw after an already completed await | Invocation returns faulted Task; await observes original typed exception |
| Caller has filter; async body throws before first incomplete await | `async-body, async-finally, caller-returned, faulted:true, await-filter, await-catch`; no premature caller filter |
| Custom awaiter with traced IsCompleted/registration/GetResult | Each required member called once in protocol order; no registration on completed path |
| Custom builder and async void | Selected builder callbacks/result/error path, distinct from fixed Task assumptions |
| ValueTask backed by versioned IValueTaskSource | Correct token, completion/error; invalid reuse/version rejected according to its contract |
| Register a,b; cancel; register late; throw-if-canceled | `b,a,late,after-register`; OperationCanceledException carries original token |
| Linked cancellation, registration disposal and throwing callbacks | Correct lifetime, aggregation and no callback after successful removal |
| AsyncLocal values across two overlapping operations and ConfigureAwait | Logical values do not bleed across unrelated operations; documented scheduler behavior |
| Await in catch/finally with a pending exception | Cleanup ordering/replacement and restored EH path match .NET |
| Ref lifetime crosses an illegal suspension | Roslyn/ref verifier diagnostic, no escaping stack location |

Future commands: `dotnet test tests/JavaScript/Async/Async.Tests.csproj -c Release
--disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs --suite
async --configuration Release --require-generated` on Node/browser. Include
upstream CodeGenAsyncTests, CodeGenAsyncSpillTests, CodeGenAsyncEHTests and
CodeGenAsyncMethodBuilderOverrideTests by selected methods.

Resource gates: completed-await fast path creates no Promise or queued microtask;
incomplete await registers one continuation per suspension. Live frame size is
derived from liveness, not all method locals. Completion releases callbacks and
captured state unless user-visible references retain them. Cancellation
registration growth is proportional to live registrations; disposed linked
sources detach upstream subscriptions. Benchmark synchronous completion and true
suspension separately, with >15% regression review against their correct baseline.

## Result and review

Report task/member coverage, actual generated traces and remaining host limits.
SV-04's completed/faulted model is insufficient for this task. Shared contracts,
manifest schema and project/graph registration are foundation/coordinator-owned.
