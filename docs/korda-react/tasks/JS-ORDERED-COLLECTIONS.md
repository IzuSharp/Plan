# JS-ORDERED-COLLECTIONS — Ordered trees and sorted collection invariants

Status: `planned_candidate`; `implementation_authorized: false`.

## Frozen outcome, source pin and dependency boundary

Implement Design round-three **0.4.0 candidate**, publication pin `a92daf473d79ccd084dbc4f40aa86bbc4ba2d671`,
`docs/korda-react/public-contracts.md`, `public-contracts-core.md`,
`bcl-members.md`, `bcl-implementation.md` and `bcl-validation.md`, for **B09**.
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
| `packages/javascript/runtime/collections/ordered/` | Algorithm, owned typed state and data assets |
| `src/JavaScript/Korda.JavaScript.Library/Collections/Ordered/` | Exact member contribution and helper registration |
| `tests/JavaScript/OrderedCollections/` | Generated C# oracle/negative/cost fixtures |
| `tests/JavaScript/Conformance/Fixtures/ordered-collections/` | Generated C# oracle/negative/cost fixtures |

No wildcard parent runtime directory is owned. Parent facade tasks consume this
module's contribution without duplicating its algorithms or exact-member registry.
Shared IDs/records come only from `Korda.JavaScript.Contracts`; provider objects,
reflection handles and prototype case names never become public protocol fields.

## Mature-source and present research evidence

Source pin: **dotnet/runtime v11.0.0**,
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT, preserving upstream notices and any
separate data license. Paths: **System.Collections/src/System/Collections/Generic/SortedSet.cs, SortedSet.TreeSubSet.cs, SortedDictionary.cs, SortedList.cs**.
Source functions: **SortedSet.AddIfNotPresent/DoRemove/InsertionBalance/VersionCheck; Node.RotateLeft/RotateRight/RotateLeftRight/RotateRightLeft; TreeSubSet.IsWithinRange; SortedList.Add/RemoveAt/Capacity**.

Research status: Source inspection of SortedSet.AddIfNotPresent and balancing/version rules; exact selected members are inventoried. No local ordered-collection generated differential batch is yet credited.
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

Owned internal state: **Red-black node item/color/left/right, root/count/version and exact comparer. Subset keeps owner/range bounds/version/count validity. SortedList has parallel sorted key/value arrays and count/capacity/version. Enumerator keeps traversal stack and observed version; copy policy must preserve correct owned traversal state.**

Type-policy copy/default operations are semantic, not JSON cloning. Ref/out accesses
use managed locations. Runtime results include exact values, managed exceptions and
observable post-failure state. Helper registration cannot rewrite a signature's meaning
based on the requested fixture. Generic dictionaries and runtime descriptors remain
available even if a specialization erases some proven unnecessary work.

## Ordered algorithm implementation

1. Port top-down red-black insertion/deletion from the pinned source, including four-node split, sibling rotations and root blackening. Verify red/black height and sorted-order invariants after every mutation.
2. Preserve version increment even on duplicate SortedSet Add when the source may restructure the tree. A false return does not mean existing enumerators remain valid.
3. Implement range/subset views against the owner tree, dynamic count refresh and bounds validation. Mutations through either view update the same data; do not materialize a detached array.
4. Implement SortedDictionary's key-only comparison and dictionary validation, and SortedList's binary-search/parallel-array growth/shifts. Equal ordering keys and duplicate handling follow the exact selected overload.
5. Call user comparers through managed dispatch and preserve failure state after a comparison throws during restructuring. Deletion, union/intersection optimizations and serialization callbacks keep their independent source branches.
6. Map generic/nongeneric collection views, CopyTo and enumeration with type checking/value copy. Register exact member contributions to the parent facade without writing its aggregate manifest.

## Per-overload admission and diagnostics

Join the exact BCL member ledger by full assembly/load scope/canonical signature,
including accessors and explicit interface implementations. For each admitted overload
record input layout, source function, selected branch, validation order, helper/body
closure, copy/identity requirements, data/host policy and actual conformance IDs.
A registered but uncalled helper is not observed invocation; an observed call is not
complete branch/assertion coverage. Source-derived generic bodies can implement many
overloads, but every public mapping remains exact and auditable.

Malformed module-local type/member references or incompatible runtime ABI are rejected
before execution (`KJSB2301`). A missing exact overload or dependency reports the member
and dependency path (`KJSB2302`); no `any`, stub result, native coercion or broad catch
is inserted. An unprovided required data/host policy reports its explicit requirement
(`KJSB2303`). Ordinary invalid managed API arguments raise the source-defined managed
exception; they are not compiler diagnostics and must retain timing/ParamName/identity.

## Positive, negative and integration fixtures

| Input/operation | Required observation |
|---|---|
| Ascending, descending and alternating insert/remove sequences | Sorted traversal and red-black invariants after each operation. |
| Duplicate Add during active SortedSet enumeration | Return false yet source-defined version invalidation is preserved. |
| GetViewBetween bounds then parent/view mutation | Live view, exact bounds/count/ordering and invalid input exceptions. |
| Comparer throws on selected kth call | Exact trace, exception identity and resulting tree state match .NET. |
| SortedList capacity changes and duplicate key | Parallel arrays remain aligned; duplicate error and parameter order agree. |

Official test adaptation anchors: **System.Collections/tests/Generic/SortedSet/SortedSet.Generic.Tests.cs (constructor comparer, RemoveWhere, GetViewBetween); SortedDictionary/SortedDictionary.Generic.Tests.cs; SortedList/SortedList.Generic.Tests.cs**. Preserve test method and data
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
dotnet test tests/JavaScript/OrderedCollections/OrderedCollections.Tests.csproj --configuration Release
node tests/JavaScript/Conformance/run.mjs --suite ordered-collections --configuration Release --require-generated
```

Cost contract: Tree lookup/mutation O(log n) under balanced invariants; traversal O(n); SortedList lookup O(log n), insertion/removal O(n). Verify no full sort per insertion and no stale copied subset.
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
