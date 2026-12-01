# JS-ITERATORS — preserve synthesized enumeration and disposal protocols

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement proposed declaration contracts 0.4.0 from Design `675415cefa3caf56329db7e64d209f29f6853815`.
The authoritative declarations are `public-contracts-core.md`,
`public-contracts-backend.md` and `public-contracts-ecosystem.md`; selected language
architecture is `compiler-frontend.md` and `language-implementation.md`.
Product implementation remains unauthorized. Linux is the build-host scope.

Start after **JS-FOUNDATION**, which seeds real contract types and project/fixture
registration without domain algorithms. Acceptance requires **JS-STATIC-IL-IMPORT, JS-TYPE-DISPATCH, JS-ASYNC, JS-TASKS-CANCELLATION, JS-EXCEPTIONS, JS-LOCATIONS, JS-VALIDATION**.
Use frozen real interface fixtures to begin in parallel; substitute components
cannot establish emitted C# language coverage. This packet owns no graph, registry,
solution-wide edits or another module's source.

## Exclusive paths

- `src/JavaScript/Korda.JavaScript.Lowering/Iterators/**`
- `packages/javascript/runtime/iterators/**`
- `tests/JavaScript/Iterators/**`
- `tests/JavaScript/Conformance/Fixtures/iterators/**`

## Selected algorithm

Roslyn1324e1d3 IteratorRewriter/IteratorMethodToStateMachineRewriter and async
iterator emission provide actual state/MoveNext/Current/Dispose bodies. Runtime
deae2e32 AsyncIteratorMethodBuilder and ManualResetValueTaskSourceCore support
async iterators through JS-TASKS-CANCELLATION. Preserve their MIT sources/tests.

1. Import actual iterator classes/interfaces, fields and MethodImplementation
   identities. Creation must remain lazy. GetEnumerator may reuse only the
   source-permitted initial state/thread identity; repeated enumeration is tested.
2. Keep Current and MoveNext/Dispose state validity and exceptions. Foreach uses
   actual bound/IL GetEnumerator/MoveNext/Current/Dispose calls, including pattern
   enumerators and ref/readonly iteration. Copy struct enumerators by value.
3. Early break, exception and explicit Dispose execute the actual generated finally
   paths exactly once. Disposing an unstarted or completed enumerator follows the
   specific state machine; host iterator helpers cannot bypass managed cleanup.
4. Async iterator MoveNextAsync/DisposeAsync retain IValueTaskSource version and
   completion state. Await each pending cleanup. EnumeratorCancellation and linked
   token handling follow actual synthesized fields/calls and release registrations.
5. Preserve nested foreach/goto/EH exits, captured local semantics and source origins.
   A JS generator specialization is allowed only with a proof for Current/errors/
   Dispose/reentrancy/copying; syntactic yield resemblance is insufficient.

## Acceptance and costs

| Input | Observation |
| --- | --- |
| Create then enumerate until second yield | Initial trace0, sum3, dispose trace12 |
| Async iterator yields2/await/yields4/finally | Sum6, trace1356 |
| Break after first async value | Awaited cleanup trace1256 |
| Cancel after first value | Original token and finally trace156 |
| Copy a mutable struct enumerator then advance both | Independent positions, shared collection and version guards |
| Two enumerations, invalid Current, Dispose before/after completion | Exact .NET protocol outcomes |
| Consumer and cleanup both throw | Shared EH replacement semantics, no double cleanup |

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Iterators/Iterators.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite iterators --configuration Release --require-generated
```

Keep per-enumerator state proportional to emitted fields; stream without eager
materialization. Release source/capture/token roots when the selected protocol
completes. Count lazy allocations and cleanup calls, and compare actual source
consumers with .NET. LINQ algorithms are separately owned; these iteration rules
are their shared primitive contract.

## Fourth-round retained-reader native C10 and HTTP evidence

Design `full-stack-retained-http-read-round4.md` records this native input and its concrete generated obligations.
The new native C10 reference uses one real IAsyncEnumerator<ReadOnlyMemory<byte>> per response, one active MoveNext at the pending gate and one ordered disposal. The bridge retains the current window and requests another move only after consuming it. Cancellation completes the active move before cursor disposal; response disposal follows. These are ordinary native enumerator/interface calls, not proof that a generated async-iterator state machine or IValueTaskSource protocol has been implemented. Preserve exact Current/window/MoveNext/Dispose identity and pending-cleanup obligations in future generated integration. The present adapters return completed ValueTasks from cleanup, and the separate pending-cleanup definitions remain outside this publication's completed evidence.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round pending-cleanup and finite source-control evidence

Design `full-stack-pending-cleanup-round4.md` and `runtime-returned-native-failures-round4.md` §12
record separate native and frozen-core admission evidence.

The native pending-cleanup study retains actual async-enumerator disposal beneath the fixed byte bridge, followed by outer C10 response cleanup. An inner gate suspends through the bridge while the root remains incomplete. Replacement exceptions must not skip the outer owner or duplicate inner disposal. The three same-scope retries retain correct disposal order. These native ownership observations are new reference obligations, not generated iterator execution or a new iterator algorithm.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.
