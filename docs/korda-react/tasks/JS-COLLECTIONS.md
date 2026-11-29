# JS-COLLECTIONS — implement comparer-aware collections and lazy LINQ

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C03/05 version 0.1.0 from Design `35a2f96fd5d0f567671989b9daf4d0eb426846ad`,
`runtime-semantics.md`, B07–B12 in `csharp-target-profile.md` and
`language-coverage.md` F15. Preserve element copy semantics, comparer/hash behavior,
enumerator invalidation, deferred execution and exception timing.

Start after JS-FOUNDATION with actual frozen type/copy/numeric/enumerator
interfaces and test doubles. Acceptance dependencies: JS-DECLARATIONS,
JS-LOCATIONS, JS-NUMERICS, JS-DECIMAL, JS-ITERATORS and JS-VALIDATION. Do not wait
for those implementations to design collection storage or write the oracle
fixtures. Full emitted integration is also gated by JS-LANGUAGE-COVERAGE.

## Owned files and source basis

| Owned path | Responsibility |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.Lowering/Collections/` | Bound collection builders/arguments/spreads and query-to-member lowering |
| `packages/javascript/runtime/collections/` | Arrays/adapters, List, hash/sorted/immutable/frozen and specialized collection families |
| `packages/javascript/runtime/linq/` | Enumerable operators, ordered/grouped/lazy pipelines and numeric aggregates |
| `tests/JavaScript/Collections/`, `tests/JavaScript/Conformance/Fixtures/collections/` | API manifest, comparer, mutation, lazy/disposal and aggregate fixtures |

Use Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, CoreLib
System/Collections/Generic List/Dictionary/HashSet/EqualityComparer and
`src/libraries/System.Linq/src/System/Linq`/tests, plus the immutable/frozen
library projects for their declared members. Roslyn DS-02/07/09 supplies bound
construction/enumeration order. Kotlin KS-17/18 is source-confirmed comparison:
it uses wrappers/copies and hash implementations, not blanket JS Map identity.
Preserve MIT and any inherited notices on selected ports.

## Ordered implementation

1. Register exact managed member signatures in this family's manifest, including
   constructors, interfaces, overloads and exceptions. A type name without its
   implemented members cannot be advertised as compatible.
2. Implement array rank/bounds/type-store checks through JS-LOCATIONS, then List
   capacity/count/version/element-copy semantics. Native typed arrays are an
   internal representation only when element layout and API behavior match.
3. Port Dictionary/HashSet bucket/hash/equality rules using selected comparer
   dictionaries. Null checks, duplicate-key behavior and mutation/enumerator rules
   are explicit. JS Map/Set specializes only a proven compatible concrete case.
4. Implement Queue/Stack/sorted and immutable/frozen families using their portable
   algorithms and per-member tests. Thread-safe collections separately declare
   single-agent versus shared-buffer guarantees; don't invent worker-shared
   object semantics.
5. Lower collection expressions with selected constructor/builder arguments,
   spread protocol, target type and exact source evaluation order. Include C#15
   `[with(comparer), ...]`, params collections and span targets.
6. Implement LINQ as deferred operators with correct validation timing and
   disposal, not unconditional JS Array methods. Preserve ordering/ThenBy
   stability, comparer selection, grouping/lookups, multiple enumeration and
   overflow behavior of aggregates.
7. Implement native collection import/export adapters as explicit copy/live-view
   operations with ownership and alias policy from JS-C06. IQueryable and
   expression-tree execution remain JS-DYNAMIC/provider work.

## Acceptance

| Fixture | Required observation |
| --- | --- |
| HashSet<string> with OrdinalIgnoreCase, elements "A" and "a" | Count 1; collection constructor argument evaluated before elements |
| Dictionary key equality with NaN, custom comparer and struct key | Comparer/hash agree; JS ===/SameValueZero is not substituted generically |
| List enumerator then mutation | Correct .NET invalidation behavior for the implemented member/version |
| `Select` over a traced source, create then take one item/dispose | No element evaluation at query creation; exact first item/disposal effects |
| `OrderBy` equal keys followed by ThenBy | Stable ordering and comparer calls match .NET |
| Int32 Sum overflow; Decimal average/sum; empty/single/null cases | Correct numeric results or exception types and timing |
| Collection expression spreads with traced enumeration and constructor args | Each expression/enumerator evaluated once, in bound order, disposed correctly |
| Native copy versus live view of a managed collection | Mutation/identity behavior exactly matches the declared adapter |
| Missing reachable collection overload | Build diagnostic names that signature, not a default runtime stub |

Future commands: `dotnet test tests/JavaScript/Collections/Collections.Tests.csproj
-c Release --disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs
--suite collections --configuration Release --require-generated`. Name the exact
upstream List/Dictionary/HashSet/LINQ tests adapted and retain expected exception
timing; ignored tests need a profile-specific reason.

Resource gates: streaming operators use O(pipeline depth) state, with no input
materialization except operators whose contract requires buffering. Dictionary
expected constant-time access is checked on uniform and collision fixtures;
adversarial comparer behavior is reported honestly. List growth amortizes rather
than copying every append. Count allocations and upstream enumerator disposal on
early exit. A simple scalar program retains no collection/LINQ module. Proposed
same-semantics benchmark regression gate is 15% per family after baseline review.

## Result and review

Record symbol coverage, algorithm/test ports, lazy/identity observations and
generated-code provenance. Foundation/coordinator owns shared registries,
project files and graph; this task owns only its manifest entries and modules.
