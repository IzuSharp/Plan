# JS-SEQUENCE-COLLECTIONS — Sequential collections, typed storage and enumerator state

Status: `planned_candidate`; `implementation_authorized: false`.

## Frozen outcome, source pin and dependency boundary

Implement Design round-three **0.4.0 candidate**, publication pin `86b14ffba01ac969bbe0b71c34c3ff2916b516c4`,
`docs/korda-react/public-contracts.md`, `public-contracts-core.md`,
`bcl-members.md`, `bcl-implementation.md` and `bcl-validation.md`, for **B07/B09**.
Historical 0.1.0 remains at `35a2f96fd5d0f567671989b9daf4d0eb426846ad`; it is not a
license to duplicate superseded contract declarations. Linux is the host baseline.

Start dependency: **JS-FOUNDATION**. Final acceptance dependencies:
**JS-DECLARATIONS, JS-LOCATIONS, JS-NUMERICS, JS-EXCEPTIONS, JS-JS-AST, JS-VALIDATION, JS-HASH-COLLECTIONS, JS-CLOSURES-DELEGATES**.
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
| `packages/javascript/runtime/collections/sequence/` | Algorithm, owned typed state and data assets |
| `src/JavaScript/Korda.JavaScript.Library/Collections/Sequence/` | Exact member contribution and helper registration |
| `tests/JavaScript/SequenceCollections/` | Generated C# oracle/negative/cost fixtures |
| `tests/JavaScript/Conformance/Fixtures/sequence-collections/` | Generated C# oracle/negative/cost fixtures |

No wildcard parent runtime directory is owned. Parent facade tasks consume this
module's contribution without duplicating its algorithms or exact-member registry.
Shared IDs/records come only from `Korda.JavaScript.Contracts`; provider objects,
reflection handles and prototype case names never become public protocol fields.

## Mature-source and present research evidence

Source pin: **dotnet/runtime v11.0.0**,
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT, preserving upstream notices and any
separate data license. Paths: **CoreLib System/Collections/Generic/List.cs, Queue.cs; System.Collections/src/System/Collections/Generic/Stack.cs, LinkedList.cs; CoreLib Array.cs and ArraySortHelper.cs**.
Source functions: **List.AddWithResize, InsertRange, RemoveAll, RemoveRange, Enumerator.MoveNext; Queue.SetCapacity/Grow; Stack.Grow/TrimExcess; ArraySortHelper.BinarySearch/IntrospectiveSort/IntroSort/PickPivotAndPartition/InsertionSort/HeapSort/DownHeap**.

Research status: BCL-R2-E01/E02/E03/E07 cover isolated List algorithms plus generated List/Queue/Stack value-copy, mutation, capacity and enumerator tests. E12 adds 112 generated requests for source comparison callbacks, full comparison traces, sorting failure state/version, wrapped exception/filter/finally timing and supporting text operations; both variants agree with .NET. The selected default Array.Sort<T> research binding admits Int32 only. This is not acceptance of every comparer, type, sort fallback or Array.Copy covariance/rectangular branch.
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

Owned internal state: **List: element descriptor, storage, size, version. Queue: storage, head, tail, size, version. Stack: storage, size, version. LinkedList nodes retain list ownership and circular next/previous references. Enumerator: shared owner, copied version/cursor/current, element copy trait. Array operations consume rank, lower bounds and contiguous element layout from JS-MEMORY-SPANS, and location identity/alias/copy semantics from JS-LOCATIONS. The final memory provider is reached through JS-HASH-COLLECTIONS → JS-TEXT → JS-MEMORY-SPANS.**

Type-policy copy/default operations are semantic, not JSON cloning. Ref/out accesses
use managed locations. Runtime results include exact values, managed exceptions and
observable post-failure state. Helper registration cannot rewrite a signature's meaning
based on the requested fixture. Generic dictionaries and runtime descriptors remain
available even if a specialization erases some proven unnecessary work.

## Ordered algorithm implementation

1. Resolve each constructor/accessor/overload to its exact source body. Implement generic and nongeneric interfaces with distinct boxing/Current behavior; do not dispatch by short method name.
2. Port List growth, source collection versus enumerator InsertRange, self-insertion, and partial-compaction RemoveAll. Preserve version commit order, copied struct elements and reference aliasing. Return List.s_emptyArray separately from Array.Empty<T>.
3. Port Queue ring wrap/copy and Stack top-index operations. Queue actual capacity changes increment version; Stack growth/trim do not. Copying enumerator structs copies cursor/current but shares the owner. Keep default-enumerator null failures and disposal Current behavior.
4. Port linked-node attach/detach, ownership checks and versioning. Never allow a node in two lists; empty/singleton ring transitions preserve each reciprocal link.
5. Implement Array search/copy/clear/rank operations through typed storage. Array.Sort/BinarySearch invoke the exact comparer. Install the BCL-owned managed catch before calling a generated comparer so outer filters see the wrapped InvalidOperationException after the comparer finally.
6. Port the selected scalar introsort exactly: median-of-three partitioning, insertion threshold 16, depth budget `2 * (log2(length) + 1)` and heap fallback. Use typed copies for pivot/temporary/current elements and exact managed comparison dispatch. Preserve partial array/list mutation on comparer failure; List.Sort increments its version only on successful completion. Source catch rules distinguish invalid comparer indexing from wrapped comparison exceptions. Do not substitute JavaScript sort, whose callback schedule differs.
7. Register all transitive helpers/type policies and callback dispatch roots. Iterate every selected overload from B07/B09; a missing span/collection/nongeneric branch stays a diagnostic, not a guessed array method.

## Per-overload admission and diagnostics

Join the exact BCL member ledger by full assembly/load scope/canonical signature,
including accessors and explicit interface implementations. For each admitted overload
record input layout, source function, selected branch, validation order, helper/body
closure, copy/identity requirements, data/host policy and actual conformance IDs.
A registered but uncalled helper is not observed invocation; an observed call is not
complete branch/assertion coverage. Source-derived generic bodies can implement many
overloads, but every public mapping remains exact and auditable.

Malformed module-local type/member references or incompatible runtime ABI are rejected
before execution (`KJSB2101`). A missing exact overload or dependency reports the member
and dependency path (`KJSB2102`); no `any`, stub result, native coercion or broad catch
is inserted. An unprovided required data/host policy reports its explicit requirement
(`KJSB2103`). Ordinary invalid managed API arguments raise the source-defined managed
exception; they are not compiler diagnostics and must retain timing/ParamName/identity.

## Positive, negative and integration fixtures

| Input/operation | Required observation |
|---|---|
| Lengths 0/1/2/3/15/16/17/31/64, duplicates and comparator failure on calls 1/3/15 | Source comparison order, exact sorted or partially mutated state, inner exception and original enumerator version behavior. |
| List RemoveAll predicate throws after earlier compaction | State reflects the writes performed before the throw; count/version commit follows the source; subsequent enumeration agrees. |
| List<T>.Enumerator copied, then one copy advances | Independent cursor/current with shared list; struct elements copied, referenced fields aliased. |
| Queue.EnsureCapacity versus Stack.EnsureCapacity/TrimExcess | Queue enumerator throws InvalidOperationException; Stack enumerator continues and Stack.Dispose retains Current. |
| BinarySearch comparer try/finally throws | Trace compare;finally;filter:InvalidOperationException;catch; no leaked activation. |
| LinkedList insert node already owned / array wrong rank or destination type | Exact managed validation exception before mutation; no silent JS array coercion. |

Official test adaptation anchors: **System.Collections/tests/Generic/List/List.Generic.Tests.Remove.cs; Queue/Queue.Generic.Tests.cs::Queue_Generic_EnsureCapacity_RequestingLargerCapacity_DoesInvalidateEnumeration; Stack/Stack.Generic.Tests.cs::Stack_Generic_TrimExcess_DoesNotInvalidateEnumeration; System.Runtime/tests/System.Runtime.Tests/System/ArrayTests.cs**. Preserve test method and data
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
dotnet test tests/JavaScript/SequenceCollections/SequenceCollections.Tests.csproj --configuration Release
node tests/JavaScript/Conformance/run.mjs --suite sequence-collections --configuration Release --require-generated
```

Cost contract: Indexing O(1); append/enqueue/push amortized O(1); middle shifts/copy O(n); binary search O(log n) comparisons. Assert allocation counts proportional to growth/copies, not one full-array copy per append.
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

## Round-three public List continuation

BCL-R3-E14 compiles 35 original List members behind 31 exact public
constructor/mutation/predicate/copy/accessor keys. Six private typed primitives
keep the original backing array, size and version live during callbacks; self
insertion retains public owner identity. Both generated variants pass 1,275
requests for values, post-failure state, callback/disposal order, original
validation/ParamName and typed tail behavior. Twelve uncaught localized message
differences are excluded explicitly. Thirteen original Runtime test methods
execute 50 times with 164 original assertion calls; an independent audit checks
those counter returns and fourteen authored tail/dependency expectations.

Preserve the failed controls. The initial array relation defect required a
shared assignability correction; E14 separately supplies actual Count/CopyTo slot
execution. Thirteen subsequent List failures required the original physical
indexer boundary and reference-sensitive RemoveAt tail clearing. Four original
VerifyList assertions exposed constrained primitive Equals receiver boxing, fixed
in the shared call path without rewriting the test. The final batch preserves
all earlier semantic request objects.

All 45 private-manifest keys are referenced and called in both variants; 34
selected keys join 32 declaration rows, including two Array dependencies and a
List/null-only ToList dependency. Two generated non-List ToList controls remain
explicitly unsupported. Design `bcl-implementation-round3.md` and
`bcl-validation-round3.md` E14 retain the precise source, original tests, failure
history and publication. Remaining List/array interfaces and overloads,
Queue/Stack/linked operations, enormous allocations and native costs still need
their own closure. This research does not change product task status or authority.

## Round-three original Queue/Stack source closure

The newer BCL-R3-E17 result supersedes the earlier Queue/Stack dependency gap for
its exact tested profile. Design `bcl-implementation-round3.md` §17 and
`bcl-validation-round3.md` E17 provide the source-member map, sixty-method original
test table, exact data arguments and authored control definitions. Keep the
original Runtime Queue/Stack state machines and enumerator bodies from the pin
above. Namespace relocation in the experiment is a source-port device; product
facades keep the real public type/member identities and generated source bodies
must not be shadowed by helper registrations.

Implement the following connected obligations with the existing typed-storage
and managed-dispatch contracts:

1. Preserve Queue's occupied ring segments and head/tail/size/version transitions,
   including wrap, empty/full states, growth normalization, Count/Capacity and
   reference-containing tail clearing. Stack uses top-down copy/enumeration and
   its own capacity/version rules; do not share Queue's invalidation policy.
2. Copy original enumerator value fields while retaining the owner's reference.
   Interface boxing creates one mutable boxed enumerator state. Generic Current
   uses T's copy policy; nongeneric Current performs the original validation and
   boxing. BCL helpers invoke exact closed interface descriptors through virtual
   dispatch before carrier fallbacks, including Reset and conditional Dispose.
3. Array.Resize distinguishes actual source storage U[], the admitted T[] access
   view and the new T[] destination. Resizing String[] through Object[] produces
   Object[] on a size change and retains String[] identity/store checks on a
   no-op. Negative size rejects before assignment; null and zero-copy cases do
   not dereference nonexistent storage. Keep scalar comparer-based IndexOf and
   LastIndexOf validation order and element semantics.
4. Reuse E14's live List storage for source constructors, Remove/IndexOf and
   ICollection Count/CopyTo. The empty List IEnumerable<T> branch returns the
   original per-T SZGenericArrayEnumerator<T>.Empty singleton; it is shared with
   empty arrays and remains detached from later List mutation. Its Current throws,
   while direct List.Enumerator.Current retains the distinct original behavior.
5. Coordinate ToList, SequenceEqual and ElementAt with JS-LINQ. A List span captures
   the actual backing array and length once: same-array mutation is visible,
   later growth does not retarget the span, and callbacks/early-exit/throw paths
   preserve source disposal. Iterator-specific optimizations require their own
   closure rather than a guessed type-name shortcut.

Rebuild and execute the exact 412-request corpus in native .NET and both generated
variants: 25 original scenarios + 52 dependency controls + 256 invocations of
sixty official methods + one canary + 78 added controls. Preserve the original
334-request prefix and its 136 pre-repair failures; assert complete records and
zero frames per request. The native official-test expectations are 3,118 assertion
calls / 3,134 checks, with four separately caught deliberate canary failures.
The independent fresh rebuild and the later exact-PE combined-core replay both
pass this bounded profile. No duplicate shared algorithm implementation or product
authorization follows from that research result.

Retain the five excluded official profiles: two inherited EnumerableData
constructor cases and three large-allocation methods. Other generic types,
signed/unsigned/enum storage-equivalent moves, SIMD paths, LinkedList and uncalled
interfaces/members retain their existing scope and acceptance obligations.
