# JS-PERSISTENT-COLLECTIONS — Persistent builders and frozen collection layouts

Status: `planned_candidate`; `implementation_authorized: false`.

## Frozen outcome, source pin and dependency boundary

Implement Design round-three **0.4.0 candidate**, publication pin `e8066fdef6ea45dd97120e30919a085c62b76771`,
`docs/korda-react/public-contracts.md`, `public-contracts-core.md`,
`bcl-members.md`, `bcl-implementation.md` and `bcl-validation.md`, for **B10**.
Historical 0.1.0 remains at `35a2f96fd5d0f567671989b9daf4d0eb426846ad`; it is not a
license to duplicate superseded contract declarations. Linux is the host baseline.

Start dependency: **JS-FOUNDATION**. Final acceptance dependencies:
**JS-DECLARATIONS, JS-LOCATIONS, JS-NUMERICS, JS-EXCEPTIONS, JS-JS-AST, JS-VALIDATION, JS-HASH-COLLECTIONS, JS-SEQUENCE-COLLECTIONS, JS-CLOSURES-DELEGATES**.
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
| `packages/javascript/runtime/collections/persistent/` | Algorithm, owned typed state and data assets |
| `packages/javascript/runtime/collections/frozen/` | Algorithm, owned typed state and data assets |
| `src/JavaScript/Korda.JavaScript.Library/Collections/Persistent/` | Exact member contribution and helper registration |
| `tests/JavaScript/PersistentCollections/` | Generated C# oracle/negative/cost fixtures |
| `tests/JavaScript/Conformance/Fixtures/persistent-collections/` | Generated C# oracle/negative/cost fixtures |

No wildcard parent runtime directory is owned. Parent facade tasks consume this
module's contribution without duplicating its algorithms or exact-member registry.
Shared IDs/records come only from `Korda.JavaScript.Contracts`; provider objects,
reflection handles and prototype case names never become public protocol fields.

## Mature-source and present research evidence

Source pin: **dotnet/runtime v11.0.0**,
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT, preserving upstream notices and any
separate data license. Paths: **System.Collections.Immutable/src/System/Collections/Immutable/ImmutableList_1.Node.cs, ImmutableList_1.Builder.cs, ImmutableDictionary_2.cs, ImmutableArray_1.cs; System/Collections/Frozen/FrozenDictionary.cs, FrozenSet.cs and specialized lookup classes**.
Source functions: **ImmutableList.Node.Add/Insert/RemoveAt/Freeze/MutateLeft/MutateRight/Balance; Builder.ToImmutable; FrozenDictionary.Create/GetExistingFrozenOrNewDictionary/CreateFromDictionary**.

Research status: BCL-R2-E13 compiles selected actual Runtime ImmutableList Node/facade/Builder bodies (75 methods, 1,525 typed nodes), 68 inputs × two variants, independently equal to unmodified .NET. BCL-R2-E14 compiles full scalar FrozenHashTable/HashHelpers and default storage/lookup bodies (31 methods, 1,218 nodes), 60 inputs × two variants, also equal to the actual .NET internal default strategy. These source-body experiments close the AVL ownership and hash-layout mechanisms; original public member substitution, unselected overloads and specialized frozen factory branches remain product gates.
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

Owned internal state: **Persistent AVL node value/left/right/count/height/frozen; shared immutable root; mutable builder version/root/cache; immutable-array default versus empty storage. Frozen structures carry exact comparer, immutable key/value layout and selected lookup strategy/hash metadata.**

Type-policy copy/default operations are semantic, not JSON cloning. Ref/out accesses
use managed locations. Runtime results include exact values, managed exceptions and
observable post-failure state. Helper registration cannot rewrite a signature's meaning
based on the requested fixture. Generic dictionaries and runtime descriptors remain
available even if a specialization erases some proven unnecessary work.

## Ordered algorithm implementation

1. Port path-copying AVL operations. A frozen node and all descendants never mutate; an unfrozen builder-owned node may mutate. Freeze recursively establishes the invariant. Keep cached immutable snapshots stable after later builder edits.
2. Port builder ownership/version, ToImmutable identity/cache and enumerator invalidation. Structural sharing does not allow sharing a mutable struct element by identity; element values are copied according to their descriptor.
3. Implement ImmutableArray default versus empty semantics and overload-specific errors. Immutable dictionary/set equality/comparer changes rebuild only the required paths while preserving public duplicate/removal behavior.
4. Port frozen construction strategy selection. Pair-input FrozenDictionary accepts repeated keys with the last value, while the selector overload's intermediate ToDictionary can reject duplicates. Preserve the exact path and callback/error timing rather than unify them.
5. Preserve FrozenHashTable deduplication, prime candidate collision thresholds (5%, multiplier 16 below 1,000 unique hashes and 3 thereafter), signed-hash to UInt32 conversion, actual UInt64 FastMod and inclusive bucket end. Consume the hash-buffer destination permutation before discarding it. Implement empty/default-comparer singleton identity, ordinal/ignore-case and generic hash layouts, AlternateLookup compatibility and selected fast paths. A fallback generic frozen strategy may be slower but must not change semantics; it is recorded in the cost profile.
6. Emit asset/layout/version contributions and read-only views; all builder or comparer callbacks remain managed. Parent JS-COLLECTIONS owns family registration/closure only.

## Per-overload admission and diagnostics

Join the exact BCL member ledger by full assembly/load scope/canonical signature,
including accessors and explicit interface implementations. For each admitted overload
record input layout, source function, selected branch, validation order, helper/body
closure, copy/identity requirements, data/host policy and actual conformance IDs.
A registered but uncalled helper is not observed invocation; an observed call is not
complete branch/assertion coverage. Source-derived generic bodies can implement many
overloads, but every public mapping remains exact and auditable.

Malformed module-local type/member references or incompatible runtime ABI are rejected
before execution (`KJSB2401`). A missing exact overload or dependency reports the member
and dependency path (`KJSB2402`); no `any`, stub result, native coercion or broad catch
is inserted. An unprovided required data/host policy reports its explicit requirement
(`KJSB2403`). Ordinary invalid managed API arguments raise the source-defined managed
exception; they are not compiler diagnostics and must retain timing/ParamName/identity.

## Positive, negative and integration fixtures

| Input/operation | Required observation |
|---|---|
| ImmutableList snapshot then builder mutation | Previous snapshot unchanged; unchanged branches shared; mutable element copies still correct. |
| Builder ToImmutable repeated without mutation | Source-defined cached identity and version behavior. |
| E13 60 histories: ten fixed seeds, six sizes, 40 updates each | Every retained snapshot unchanged; count/height/balance/frozen audit; 2,400 operation steps are not member coverage. |
| E14 sizes 1…1001 with six hash distributions | Exact reordered layout and comparer trace, null-before-hash rejection, copied struct value/ref alias, fixed DefaultFrozenDictionary strategy oracle. |
| default(ImmutableArray<T>) versus Empty | Exact Count/enumeration/index behavior and exceptions. |
| FrozenDictionary pair duplicates versus selector duplicates | Pair route last wins; selector route throws where upstream ToDictionary throws. |
| Comparer change / custom equals / alternate lookup mismatch | Exact rebuild/identity policy or documented managed rejection; no hidden JS Map. |

Official test adaptation anchors: **System.Collections.Immutable/tests/ImmutableListTest.cs; ImmutableListBuilderTest.cs; ImmutableDictionaryTest.cs; ImmutableArrayTest.cs; Frozen/FrozenDictionaryTests.cs; Frozen/FrozenSetTests.cs; AlternateLookup tests**. Preserve test method and data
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
dotnet test tests/JavaScript/PersistentCollections/PersistentCollections.Tests.csproj --configuration Release
node tests/JavaScript/Conformance/run.mjs --suite persistent-collections --configuration Release --require-generated
```

Cost contract: Persistent point edits O(log n) new nodes; reads O(log n), array indexing O(1); freeze O(changed reachable nodes); frozen build O(n) or strategy-defined preprocessing, expected O(1) reads. Retained snapshots must not trigger full collection cloning per edit.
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
