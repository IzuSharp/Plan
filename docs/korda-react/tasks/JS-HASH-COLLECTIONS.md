# JS-HASH-COLLECTIONS — Hash collections and exact comparer dispatch

Status: `planned_candidate`; `implementation_authorized: false`.

## Frozen outcome, source pin and dependency boundary

Implement Design round-two **0.2.0 candidate**, publication pin `7b5dfab070687dbcfd1c09b0ca375a1b04a645aa`,
`docs/korda-react/public-contracts.md`, `public-contracts-core.md`,
`bcl-members.md`, `bcl-implementation.md` and `bcl-validation.md`, for **B08/B09**.
Historical 0.1.0 remains at `35a2f96fd5d0f567671989b9daf4d0eb426846ad`; it is not a
license to duplicate superseded contract declarations. Linux is the host baseline.

Start dependency: **JS-FOUNDATION**. Final acceptance dependencies:
**JS-DECLARATIONS, JS-LOCATIONS, JS-NUMERICS, JS-EXCEPTIONS, JS-JS-AST, JS-VALIDATION, JS-TEXT, JS-TYPE-DISPATCH, JS-CLOSURES-DELEGATES**.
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
| `packages/javascript/runtime/collections/hash/` | Algorithm, owned typed state and data assets |
| `src/JavaScript/Korda.JavaScript.Library/Collections/Hash/` | Exact member contribution and helper registration |
| `tests/JavaScript/HashCollections/` | Generated C# oracle/negative/cost fixtures |
| `tests/JavaScript/Conformance/Fixtures/hash-collections/` | Generated C# oracle/negative/cost fixtures |

No wildcard parent runtime directory is owned. Parent facade tasks consume this
module's contribution without duplicating its algorithms or exact-member registry.
Shared IDs/records come only from `Korda.JavaScript.Contracts`; provider objects,
reflection handles and prototype case names never become public protocol fields.

## Mature-source and present research evidence

Source pin: **dotnet/runtime v11.0.0**,
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT, preserving upstream notices and any
separate data license. Paths: **CoreLib System/Collections/Generic/Dictionary.cs, HashSet.cs, EqualityComparer.cs, Comparer.cs, KeyValuePair.cs; System/Collections/HashHelpers.cs; NonRandomizedStringEqualityComparer.cs**.
Source functions: **Dictionary.FindValue/TryInsert/Resize/CopyEntries/Remove; HashSet.AddIfNotPresent/IntersectWithEnumerable/SymmetricExceptWithEnumerable/CheckUniqueAndUnfoundElements; HashHelpers.GetPrime/ExpandPrime; generic/nullable/object comparer factories**.

Research status: BCL-R2-E01/E02/E03/E05/E07: actual source ports, generated comparer dispatch, struct copies, original-key identity and set-operation tests. Arbitrary effective comparer equality side effects remain unverified.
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

Owned internal state: **One-based bucket heads; entries with unsigned hash, next index, typed key/value; used count, free count, free head, version; removed next is -3 - oldFreeHead. Closed generic context carries type copy/default/equality/hash/compare and exact interface/virtual slots. HashSet carries effective comparer identity and AddIfNotPresent slot result.**

Type-policy copy/default operations are semantic, not JSON cloning. Ref/out accesses
use managed locations. Runtime results include exact values, managed exceptions and
observable post-failure state. Helper registration cannot rewrite a signature's meaning
based on the requested fixture. Generic dictionaries and runtime descriptors remain
available even if a specialization erases some proven unnecessary work.

## Ordered algorithm implementation

1. Select exact EqualityComparer/Comparer behavior from the closed type descriptor: primitive, nullable, string, enum, source IEquatable/IComparable, virtual Object methods and structural ValueType paths. Never substitute native identity for source records/structs. String hash randomization is a runtime policy; equal values must have compatible equality/hash in every container.
2. Port prime allocation, bucket reduction, collision chains, free-slot reuse and corruption guard. Evaluate validation/hash/equality in source order. Resize from stored hashes without extra user callbacks except explicit rehash policy.
3. Preserve Dictionary overwrite/add/remove/clear/ensure/trim version differences. A removed slot can be reused; enumeration scans live entry indices. Keys/Values views remain live, and their enumerator/CopyTo overloads retain exact behavior.
4. Port HashSet duplicate preservation and null values. Return original stored key from TryGetValue. Set-operation bitsets are indexed by original entry slots; SymmetricExcept duplicates must not toggle twice. RemoveWhere counts only successful post-callback removals.
5. Implement comparer equality/effective comparer distinction for ConstructFrom, frozen/adapted consumers, and optimized set paths. Custom comparer Equals is a managed call and can be observable. Add randomized string-comparer transition and alternate lookup with source-defined compatibility tests.
6. Register copied Enumerator/KeyValuePair policies and nongeneric boxing. Public raw hash outputs are not compared across independent randomized processes; compare deterministic mode where specified, hash/equality invariants and observable lookup behavior.

## Per-overload admission and diagnostics

Join the exact BCL member ledger by full assembly/load scope/canonical signature,
including accessors and explicit interface implementations. For each admitted overload
record input layout, source function, selected branch, validation order, helper/body
closure, copy/identity requirements, data/host policy and actual conformance IDs.
A registered but uncalled helper is not observed invocation; an observed call is not
complete branch/assertion coverage. Source-derived generic bodies can implement many
overloads, but every public mapping remains exact and auditable.

Malformed module-local type/member references or incompatible runtime ABI are rejected
before execution (`KJSB2201`). A missing exact overload or dependency reports the member
and dependency path (`KJSB2202`); no `any`, stub result, native coercion or broad catch
is inserted. An unprovided required data/host policy reports its explicit requirement
(`KJSB2203`). Ordinary invalid managed API arguments raise the source-defined managed
exception; they are not compiler diagnostics and must retain timing/ParamName/identity.

## Positive, negative and integration fixtures

| Input/operation | Required observation |
|---|---|
| Dictionary<int,struct> get, mutate retrieved field, inspect stored item | Value field independent; referenced Cell shared; exact TryGetValue out location. |
| HashSet<string> null plus equal separately constructed strings | One equal key; TryGetValue returns first string identity. |
| SymmetricExceptWith([4,4,6,6]) | Each equivalence class has set semantics; duplicates do not repeatedly toggle. |
| EnsureCapacity(13/15/17) on selected Runtime table | Capacity 17; negative argument rejected; no-op versus actual changes follow source. |
| Comparer throws / malicious collisions / unsupported alternate comparer | Managed exception timing and chain guard; no partial silent native Map fallback. |

Official test adaptation anchors: **System.Collections/tests/Generic/Dictionary/Dictionary.Generic.Tests.cs; HashSet/HashSet.Generic.Tests.cs::EnsureCapacity_Generic_RequestingLargerCapacity_DoesNotInvalidateEnumeration; comparer tests and generated BCL-R2-E03/E05 fixtures**. Preserve test method and data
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
dotnet test tests/JavaScript/HashCollections/HashCollections.Tests.csproj --configuration Release
node tests/JavaScript/Conformance/run.mjs --suite hash-collections --configuration Release --require-generated
```

Cost contract: Expected O(1) lookup/insert with O(n) collision worst case; O(n) resize/set operations and O(original slots) bitsets. Track exact comparer call counts and allocation/copy behavior on stress fixtures.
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
