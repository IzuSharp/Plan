# JS-COLLECTIONS — implement comparer-aware collections and lazy LINQ

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Canonical declaration source: Design `public-contracts.md` and its core/backend/ecosystem units.
Use the single `Korda.JavaScript.Contracts` assembly; do not duplicate earlier draft records.
Foundation seeds the specified interfaces in final owner files and hands them off before
parallel domain edits; JS-INTEGRATION owns shared registration and workspace lockfiles.

Implement JS-C03/05 round-two candidate version 0.2.0 from Design `533308dc8b654465bfef2ef54d1d7b6932fb44ce`,
`runtime-semantics.md`, B07–B12 in `csharp-target-profile.md` and
`language-coverage.md` F15. Preserve element copy semantics, comparer/hash behavior,
enumerator invalidation, deferred execution and exception timing.

Start after **JS-FOUNDATION** with the frozen exact member, generic, copy and
collection-lowering interfaces. Final acceptance dependencies: **JS-FRONTEND,
JS-DECLARATIONS, JS-LOCATIONS, JS-ITERATORS, JS-SEQUENCE-COLLECTIONS,
JS-HASH-COLLECTIONS, JS-ORDERED-COLLECTIONS, JS-PERSISTENT-COLLECTIONS,
JS-CONCURRENT-COLLECTIONS, JS-LINQ, JS-JS-AST, JS-VALIDATION**.
The algorithm children start independently with contract fixtures. This task
assembles their actual contributions and accepts the joint public facade.

## Exclusive ownership and delegated algorithms

| Owned path | Responsibility |
|---|---|
| `src/JavaScript/Korda.JavaScript.Lowering/Collections/` | Bound collection builders/constructor arguments/spreads and evaluation order |
| `src/JavaScript/Korda.JavaScript.Library/Collections/Facade/` | Public facade mappings and exact API contribution aggregation |
| `packages/javascript/runtime/collections/facade/` | Interface/view adaptation and domain registration only |
| `packages/javascript/runtime/collections/manifests/` | Aggregate collection manifest, algorithm/data policy versions and closure |
| `tests/JavaScript/Collections/`, `tests/JavaScript/Conformance/Fixtures/collections/` | Combined public API, source lowering and closure tests |

| Algorithm implementation | Exclusive owner |
|---|---|
| Array APIs, List, Queue, Stack, LinkedList | JS-SEQUENCE-COLLECTIONS |
| Dictionary, HashSet, default comparer dispatch, KeyValuePair | JS-HASH-COLLECTIONS |
| SortedSet, SortedDictionary, SortedList | JS-ORDERED-COLLECTIONS |
| Immutable builders/collections and Frozen layouts | JS-PERSISTENT-COLLECTIONS |
| Concurrent collection algorithms and storage policy | JS-CONCURRENT-COLLECTIONS |
| Enumerable operators, specialization/fusion and reductions | JS-LINQ |

There is no ownership of `runtime/collections/` or `runtime/linq/` as a broad
parent directory. Parent edits never reach into child algorithm directories.
Use Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce` (MIT), the child packets'
exact source/test anchors, and Roslyn's already-bound construction/enumeration
facts. Kotlin KS-17/18 remains a comparison baseline, not a replacement C# contract.

## Ordered facade and lowering implementation

1. Join every algorithm contribution by full assembly/load scope/canonical member,
   exact helper ABI and closed generic requirement. A missing overload is a named
   dependency error, never a type-wide native array/Map fallback.
2. Lower collection expressions using the bound target constructor/builder,
   C#15 constructor arguments, spread/enumerator protocol, source order and
   ref/copy constraints. Consume official Roslyn synthesis under the selected
   hybrid route, retaining source-specific construction facts when required.
3. Preserve generic/nongeneric interfaces and views, default/empty identity,
   covariance/boxing and copied enumerators. Obtain implementations from child
   registries rather than reimplementing them in this facade.
4. Resolve source callback/comparer/default-value/type-initializer dependencies
   into the same managed closure. A parent's BinarySearch test must exercise the
   child managed catch and real generated comparer, not an aggregate test double.
5. Keep IQueryable/provider translation separate from Enumerable. Publish the
   explicit numeric reduction and shared-storage profiles selected by children.
6. Integrate native copy/live-view adapters only through C06 contracts; actual
   interop acceptance occurs in INTEROP/INTEGRATION and does not become a reverse
   dependency of the collection algorithm kernels.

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
