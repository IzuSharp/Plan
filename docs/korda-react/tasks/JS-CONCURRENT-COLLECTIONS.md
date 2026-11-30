# JS-CONCURRENT-COLLECTIONS — Concurrent collection algorithms and storage policies

Status: `planned_candidate`; `implementation_authorized: false`.

## Frozen outcome, source pin and dependency boundary

Implement Design round-three **0.4.0 candidate**, publication pin `c2ac675137d7fbb6fbcad6c4c932a5313627d0ff`,
`docs/korda-react/public-contracts.md`, `public-contracts-core.md`,
`bcl-members.md`, `bcl-implementation.md` and `bcl-validation.md`, for **B10/B16**.
Historical 0.1.0 remains at `35a2f96fd5d0f567671989b9daf4d0eb426846ad`; it is not a
license to duplicate superseded contract declarations. Linux is the host baseline.

Start dependency: **JS-FOUNDATION**. Final acceptance dependencies:
**JS-DECLARATIONS, JS-LOCATIONS, JS-NUMERICS, JS-EXCEPTIONS, JS-JS-AST, JS-VALIDATION, JS-HASH-COLLECTIONS, JS-SEQUENCE-COLLECTIONS, JS-ASYNC**.
Use the actual frozen interfaces and contract fixtures immediately after Foundation;
full dependency implementations are acceptance gates, not reasons to serialize all work.
The generated-C# caller gate consumes JS-LOCATIONS → JS-FRONTEND →
JS-STATIC-IL-IMPORT transitively. Frozen source-free IR fixtures can establish
local protocol invariants, but cannot substitute for that real compiler chain.
Foundation seeds specified declarations in their final owner files, then transfers them.
It never edits those domain files concurrently afterward. JS-INTEGRATION owns shared
solution/workspace registration and lockfiles; this packet changes none of them.

## Exclusive product ownership

| Path | Responsibility |
|---|---|
| `packages/javascript/runtime/collections/concurrent/` | Algorithm, owned typed state and data assets |
| `src/JavaScript/Korda.JavaScript.Library/Collections/Concurrent/` | Exact member contribution and helper registration |
| `tests/JavaScript/ConcurrentCollections/` | Generated C# oracle/negative/cost fixtures |
| `tests/JavaScript/Conformance/Fixtures/concurrent-collections/` | Generated C# oracle/negative/cost fixtures |

No wildcard parent runtime directory is owned. Parent facade tasks consume this
module's contribution without duplicating its algorithms or exact-member registry.
Shared IDs/records come only from `Korda.JavaScript.Contracts`; provider objects,
reflection handles and prototype case names never become public protocol fields.

## Mature-source and present research evidence

Source pin: **dotnet/runtime v11.0.0**,
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT, preserving upstream notices and any
separate data license. Paths: **CoreLib System/Collections/Concurrent/ConcurrentDictionary.cs, ConcurrentQueue.cs, ConcurrentQueueSegment.cs; System.Collections.Concurrent/src/System/Collections/Concurrent/ConcurrentStack.cs and BlockingCollection.cs**.
Source functions: **ConcurrentDictionary.TryGetValueInternal/TryAddInternal/TryUpdateInternal/GrowTable/AcquireAllLocks; ConcurrentQueueSegment.TryEnqueue/TryDequeue/EnsureFrozenForEnqueues; ConcurrentStack.TryPopRangeCore**.

Research status: BCL-R2-E15 compiles selected actual Runtime ConcurrentQueue plus full segment bodies (42 methods, 1,890 typed nodes), 78 inputs × two variants, independently equal to the original .NET queue/internal segment. Six actual Node-worker runs execute those generated segment functions with SharedArrayBuffer/Atomics-backed Int32 fields (two producers/two consumers; capacities 2/8/32; 600 items per run), passing exactly-once and per-producer FIFO checks with zero EH frames. This closes a concrete shared bounded-segment route, not arbitrary T sharing or the unbounded Monitor/allocator. ConcurrentDictionary/Stack still require their own source closure and experiments.
That status is distinct from this future product task's acceptance. A fixed source
file or a passing fixture does not certify every overload/branch on its containing type.

## Input, representation and result contract

Input is an already-bound `SymbolReference` with its owning module, exact canonical
signature, explicit closed type/method arguments, checked/ref semantics and ordered
evaluated arguments. Use `IRuntimeHelperCatalog.Find(SymbolReference,
ImmutableArray<TypeId>, ImmutableArray<TypeId>)`; its resolver has an explicit owning
module for local IDs. Return `RuntimeMemberImplementation` and `RuntimeTypePolicy`
from the complete C05 declarations. Each implementation records source authority/path/
symbol, content hash, exact helper signature, effects, ABI version and dependencies.
The call boundary is **Managed**. Source callbacks run through exact managed slots;
BCL-private catches are real EH activations before callback invocation.

Owned internal state: **Explicit storage mode: agent-local managed heap, shared typed arena with atomic access, or supplied worker ownership adapter. Dictionary immutable table revision/buckets/locks/counts/comparer; queue segment power-of-two slots with sequence tickets/head/tail/frozen/preserved flags; stack head/node ownership and retry state. Callback and snapshot semantics are independent from physical parallelism.**

Type-policy copy/default operations are semantic, not JSON cloning. Ref/out accesses
use managed locations. Runtime results include exact values, managed exceptions and
observable post-failure state. Helper registration cannot rewrite a signature's meaning
based on the requested fixture. Generic dictionaries and runtime descriptors remain
available even if a specialization erases some proven unnecessary work.

## Ordered algorithm implementation

1. Implement ordinary synchronous behavior on one JavaScript agent, preserving comparer/factory/reentrant callback order and source-defined snapshot/enumeration behavior. The class name does not justify replacing operations with asynchronous Promises.
2. Port dictionary optimistic read, locked update, table revision retry and non-atomic value node replacement. Resize outside held bucket locks and revalidate the current table. GetOrAdd/AddOrUpdate factories may run before an insertion wins; do not promise once-only invocation.
3. Compile the pinned queue sequence-number reservation/publish/recycle bodies; preserve Int32 ticket wrapping, add the freeze offset before setting the flag, and retain segment snapshot preservation. A reservation is not a published item; preserve gaps and observation rules. Port stack batch push/pop and snapshot order.
4. Map shared storage through JS-MEMORY-SPANS contiguous/arena storage and the declared atomic adapter, retaining location identity/alias semantics from JS-LOCATIONS. The actual memory provider is an acceptance dependency through the hash/text chain. E15 resolves actual managed-location owner/path into a shared Int32 cell and maps both direct scalar field access and Volatile/Interlocked access to that same storage; no stale ordinary-object mirror is permitted. Test actual Linux Node workers/SharedArrayBuffer for supported layouts. Cross-agent managed reference identity requires an explicit ownership/handle protocol, not JSON copying or assumed shared JS objects.
5. Implement cancellation/blocking collection policies through actual Task/cancellation services. A host lacking a synchronous blocking primitive receives the selected adapter/diagnostic for that operation; it is not a declaration that all concurrent collection APIs are impossible.
6. Stress linearizability of supported operations against a history checker, plus deterministic reentrant single-agent oracle cases. Keep host availability/configuration in result metadata and cache/profile keys.

## Per-overload admission and diagnostics

Join the exact BCL member ledger by full assembly/load scope/canonical signature,
including accessors and explicit interface implementations. For each admitted overload
record input layout, source function, selected branch, validation order, helper/body
closure, copy/identity requirements, data/host policy and actual conformance IDs.
A registered but uncalled helper is not observed invocation; an observed call is not
complete branch/assertion coverage. Source-derived generic bodies can implement many
overloads, but every public mapping remains exact and auditable.

Malformed module-local type/member references or incompatible runtime ABI are rejected
before execution (`KJSB2501`). A missing exact overload or dependency reports the member
and dependency path (`KJSB2502`); no `any`, stub result, native coercion or broad catch
is inserted. An unprovided required data/host policy reports its explicit requirement
(`KJSB2503`). Ordinary invalid managed API arguments raise the source-defined managed
exception; they are not compiler diagnostics and must retain timing/ParamName/identity.

## Positive, negative and integration fixtures

| Input/operation | Required observation |
|---|---|
| GetOrAdd factory recursively inserts same key | Return winning value and exact observable callback count/state as .NET. |
| ConcurrentDictionary value type larger than atomic storage width | Readers see complete published values; source node replacement preserved. |
| Queue snapshot while enqueues/dequeues advance segments | Snapshot order/content stable under the selected observation contract. |
| Shared typed queue with several Node workers | Reproduce E15 exactly-once and per-producer FIFO checks, then add a complete operation-history linearizability checker; finite stress alone is not that proof. |
| E15 ticket wrap at 0, Int32.MaxValue-3, Int32.MinValue and -4 | Full/empty and item order match actual .NET internal segment across capacities 2/4/8/32. |
| Unsupported shared reference layout / forbidden host block | Exact operation capability diagnostic with an alternative adapter; agent-local operations still compile/run. |

Official test adaptation anchors: **System.Collections.Concurrent/tests/ConcurrentDictionary/ConcurrentDictionaryTests.cs; ConcurrentQueueTests.cs; ConcurrentStackTests.cs; BlockingCollection tests, plus generated reentrant and actual worker-history fixtures**. Preserve test method and data
provenance. Generate .NET oracle and ordinary/optimized JS from the same real C#
source. Assert return values, mutation/copy/identity, callback order, exception phase
and cleanup. Handwritten IR fixtures are allowed for malformed protocol verification,
with an explicit structural-fixture label; they do not satisfy source-to-JS acceptance.
The generated lane must have actual compiler/helper provenance and complete publication,
not stale files left by a failed previous compilation.

Expected IR has bound exact calls and typed locations/copies; after representation
lowering it has declared helper requirements and no unrecognized fallback. Expected JS
contains ordinary generated functions calling the managed helper/descriptor ABI, with
source maps and stable module identities. No browser CLR/Wasm or ordinary-code interpreter
is introduced. Domain interpreters such as Regex execution have their separately specified
purpose and are not a substitute for compiling ordinary C#.

## Validation commands and cost gates

```sh
dotnet test tests/JavaScript/ConcurrentCollections/ConcurrentCollections.Tests.csproj --configuration Release
node tests/JavaScript/Conformance/run.mjs --suite concurrent-collections --configuration Release --require-generated
```

Cost contract: Expected O(1) dictionary/queue/stack operations with retry/resize cost recorded; snapshots O(n). Bound memory retained by preserved segments. Report contention/throughput by host storage policy, never compare fabricated thread counts.
Measure cold/warm construction, steady operations and failure paths on declared Linux
Node/browser versions. Publish operation counts, allocated bytes and data/module bytes;
avoid arbitrary millisecond thresholds without a recorded hardware baseline. Regression
gates compare the chosen algorithm's growth/complexity and the accepted measured baseline.

## Completion evidence and handoff

Deliver the exact implementation contribution, canonical protocol/asset hashes, upstream
port/license map, generated positive/negative reports, observed invocation records and
unresolved member list. Domain acceptance requires all its declared fixtures and zero
unexpected EH/suspension leaks; JS-BCL/parent facade/JS-INTEGRATION later verify combined
closure. Any remaining algorithm or host/data difference stays named with its alternative
route and next concrete experiment; implementation difficulty is not impossibility.
