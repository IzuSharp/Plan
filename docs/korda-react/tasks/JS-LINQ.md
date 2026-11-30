# JS-LINQ — Lazy specialized LINQ operators and reduction policy

Status: `planned_candidate`; `implementation_authorized: false`.

## Frozen outcome, source pin and dependency boundary

Implement Design round-two **0.2.0 candidate**, publication pin `8a7754388976442d3530a4d7825ed927d332a089`,
`docs/korda-react/public-contracts.md`, `public-contracts-core.md`,
`bcl-members.md`, `bcl-implementation.md` and `bcl-validation.md`, for **B11**.
Historical 0.1.0 remains at `35a2f96fd5d0f567671989b9daf4d0eb426846ad`; it is not a
license to duplicate superseded contract declarations. Linux is the host baseline.

Start dependency: **JS-FOUNDATION**. Final acceptance dependencies:
**JS-DECLARATIONS, JS-LOCATIONS, JS-NUMERICS, JS-EXCEPTIONS, JS-JS-AST, JS-VALIDATION, JS-ITERATORS, JS-HASH-COLLECTIONS, JS-SEQUENCE-COLLECTIONS, JS-DECIMAL**.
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
| `packages/javascript/runtime/linq/` | Algorithm, owned typed state and data assets |
| `src/JavaScript/Korda.JavaScript.Library/Linq/` | Exact member contribution and helper registration |
| `tests/JavaScript/Linq/` | Generated C# oracle/negative/cost fixtures |
| `tests/JavaScript/Conformance/Fixtures/linq/` | Generated C# oracle/negative/cost fixtures |

No wildcard parent runtime directory is owned. Parent facade tasks consume this
module's contribution without duplicating its algorithms or exact-member registry.
Shared IDs/records come only from `Korda.JavaScript.Contracts`; provider objects,
reflection handles and prototype case names never become public protocol fields.

## Mature-source and present research evidence

Source pin: **dotnet/runtime v11.0.0**,
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT, preserving upstream notices and any
separate data license. Paths: **System.Linq/src/System/Linq/{Iterator,Where,Where.SpeedOpt,Select,Select.SpeedOpt,AnyAll,Count,First,Skip,Take,Range,Aggregate,Sum,OrderBy,Grouping,Lookup}.cs**.
Source functions: **Iterator.Clone/GetEnumerator/MoveNext; Where/Select combined iterators; TryGetSpan; GetCount/TryGetFirst/ToArray; SumSignedIntegersVectorized; EnumerableSorter.ComputeKeys/QuickSort/CompareAnyKeys**.

Research status: BCL-R2-E06: 91 generated requests plus 84 Sum comparisons across three real .NET intrinsic configurations. Current specialized operator coverage is bounded; ordering/grouping and many overloads remain unverified.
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

Owned internal state: **Typed lazy iterator with source, predicate/selector, input/output type copy traits, current/state and source enumerator; optional cheap-count/partition operations; ordered sorter key buffers with stable original indices; lookup groups with comparer/hash. Reduction profile identifies scalar/vector logical lane order and width separately from host acceleration.**

Type-policy copy/default operations are semantic, not JSON cloning. Ref/out accesses
use managed locations. Runtime results include exact values, managed exceptions and
observable post-failure state. Helper registration cannot rewrite a signature's meaning
based on the requested fixture. Generic dictionaries and runtime descriptors remain
available even if a specialization erases some proven unnecessary work.

## Ordered algorithm implementation

1. Build the exact overload registry and argument-validation order. Separate indexed callbacks, selector/predicate signatures, nullable/nonnullable numeric types and sequence/collection/span source paths.
2. Port iterator clone/deferred execution and dispose behavior. Callback failure from MoveNext may leave the iterator resumable; do not replace all iterators with JS generators that permanently close after an exception.
3. Port source specialization/fusion without losing value-copy traits or callback order. Any over array Select may use a cheap count; Count still executes selectors. Where list span terminals capture size; generic enumeration has different version/disposal behavior.
4. Implement Skip/Take/Select partitions, concat/zip/distinct/set operations and materialization with exact source paths. Dispose every acquired enumerator on early completion/failure according to the selected operator.
5. Port stable ordering/key computation, ThenBy comparer chains, grouping/lookup/join and their lazy/eager boundaries. Do not use a native sort whose callback/order/exception contract differs without proof.
6. Port numeric aggregates per overload. Preserve checked integral lane overflow, nullable empty rules, Decimal coefficients, floating accumulator widths, NaN and signed-zero behavior. Record reduction policy in profile/cache; compare default and changed .NET intrinsic configurations.
7. Keep IQueryable/provider translation in JS-DYNAMIC. A provider failure cannot silently switch to client-side Enumerable. Export collection/native adapters remain C06 responsibilities.

## Per-overload admission and diagnostics

Join the exact BCL member ledger by full assembly/load scope/canonical signature,
including accessors and explicit interface implementations. For each admitted overload
record input layout, source function, selected branch, validation order, helper/body
closure, copy/identity requirements, data/host policy and actual conformance IDs.
A registered but uncalled helper is not observed invocation; an observed call is not
complete branch/assertion coverage. Source-derived generic bodies can implement many
overloads, but every public mapping remains exact and auditable.

Malformed module-local type/member references or incompatible runtime ABI are rejected
before execution (`KJSB2601`). A missing exact overload or dependency reports the member
and dependency path (`KJSB2602`); no `any`, stub result, native coercion or broad catch
is inserted. An unprovided required data/host policy reports its explicit requirement
(`KJSB2603`). Ordinary invalid managed API arguments raise the source-defined managed
exception; they are not compiler diagnostics and must retain timing/ParamName/identity.

## Positive, negative and integration fixtures

| Input/operation | Required observation |
|---|---|
| Create Where/Select then take one and dispose | No early callbacks; exact first value, source finally and disposal order. |
| Selector throws on 2 then MoveNext again | Current selected Runtime iterator resumes with 3; no premature source disposal. |
| Array Select Any versus Count | Any may omit selector; Count runs it and observes its throw. |
| List predicate appends while span terminal scans | Original length only, matching source specialization; no invented enumerator invalidation. |
| Int32 Sum cancellation/overflow patterns at 31/32/33/64/127/128/129 | Declared lane profile matches its .NET configuration; enumerable order remains separate. |
| OrderBy equal keys + ThenBy; null selector/source; failed join comparer | Stable order, exact callback/validation timing and managed exceptions. |

Official test adaptation anchors: **System.Linq/tests/{WhereTests,SelectTests,AnyTests,CountTests,SumTests,OrderByTests,GroupByTests,JoinTests}.cs; BCL-R2-E06 exact inputs and host configurations**. Preserve test method and data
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
dotnet test tests/JavaScript/Linq/Linq.Tests.csproj --configuration Release
node tests/JavaScript/Conformance/run.mjs --suite linq --configuration Release --require-generated
```

Cost contract: Streaming operators O(n) time and O(1) state where applicable; materialization/grouping O(n) storage; ordering O(n log n). Prohibit accidental O(n²) list building and extra selector passes. Count per distinct overload/branch, not input permutations.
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

## Round-three public-facade research continuation

BCL-R3-E07 maps 18 exact public Enumerable signatures to actual compiled Runtime
Lookup/Grouping/Join/GroupJoin/Iterator/Count bodies. Both variants pass 994 inputs:
544 value scenarios, 22 original Runtime methods with 105 positive assertions,
300 callback/enumeration/disposal traces and 128 simultaneous-null validation masks.
All 24 private exact bindings are observed; 22 join selected member rows and two
argument-exception constructors remain explicit outside-inventory dependencies.

Retain the failed controls. Same-type integer inputs missed a caller/callee generic
signature-context defect found by official bool-key/int-element tests. Generic
Throws assertions required the closed EH frame context. Enumerating GroupBy result
iterators to count them incorrectly called or threw from the result selector;
actual source Count and GroupBy GetCount bodies now preserve that optimization's
observable behavior. Exact public mapping and official assertions supplement the
renamed algorithm bodies; no whole Enumerable/collection acceptance is inferred.

Design `bcl-validation-round3.md` E07 and `bcl-implementation-round3.md` record the
source files, original test groups, dependencies and publication. Ordering, sets,
remaining reductions/terminal combinations and complete bulk-collection branches
remain open. Status and product implementation authorization are unchanged.

BCL-R3-E14 additionally executes the exact Enumerable.ToList signature as a
List/null-only dependency of original List tests. Its source null check and
List(IEnumerable<T>) body are retained; a private guard makes the omitted
specialized Iterator branch unreachable. Two actual array/noncollection
requests succeed on .NET and are explicitly rejected on both generated variants.
This scoped row is not general ToList or optimized-iterator acceptance. E14's
original assertions and callback/storage evidence belong to
JS-SEQUENCE-COLLECTIONS; the broader LINQ obligations above remain open.
