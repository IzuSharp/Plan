# JS-EXCEPTIONS — preserve handler search before finally unwind

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C03/05 version 0.1.0 from Design `35a2f96fd5d0f567671989b9daf4d0eb426846ad`,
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
| Two overlapping async tasks, one suspended | One task's throw cannot trigger the other's inactive filter; restored task sees its own handler state |
| Managed caller filter -> native catch/finally -> generated callback throw | Native swallow runs no caller filter; native rethrow runs caller filter only after native finally; original exception mapping preserved |
| Async body throws synchronously before an incomplete await | Body cleanup then faulted Task; caller filter waits until caller actually awaits/GetResult throws |
| Invalid Leave enters a protected region or skips required cleanup | KJSIR0004 with source/target/exit path; no emitted program |

Future commands: `dotnet test tests/JavaScript/Exceptions/Exceptions.Tests.csproj
-c Release --disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs
--suite exceptions --configuration Release --require-generated`. Helper/model
fixtures have separate evidence lanes; generated cases must trace to real output.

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
