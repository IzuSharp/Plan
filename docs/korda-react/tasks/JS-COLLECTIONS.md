# JS-COLLECTIONS — implement comparer-aware collections and lazy LINQ

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Canonical declaration source: Design `public-contracts.md` and its core/backend/ecosystem units.
Use the single `Korda.JavaScript.Contracts` assembly; do not duplicate earlier draft records.
Foundation seeds the specified interfaces in final owner files and hands them off before
parallel domain edits; JS-INTEGRATION owns shared registration and workspace lockfiles.

Implement JS-C03/05 round-three declaration candidate version 0.4.0 from Design `a92daf473d79ccd084dbc4f40aa86bbc4ba2d671`,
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

## Round-three E17 facade and interface integration

Design `bcl-implementation-round3.md` section 17 and `bcl-validation-round3.md`
BCL-R3-E17 specify the independently rebuilt private Queue/Stack dependency profile:
412 same-PE native/ordinary/optimized records, zero full-record differences and
zero per-call EH-frame leaks. The 256 selected original requests execute 60 Runtime
methods and 3,118 assertion calls/3,134 checks. This evidence does not change this
packet's planned status, implementation authorization, ownership or publication pin.

Implement the parent facade seam in the following order, consuming the sequence
and LINQ children's exact contributions:

1. Register Queue/Stack constructors, content/capacity methods, nested enumerators
   and explicit interfaces by full member identity and closed generic context.
   Source bodies retain ring/stack state and version rules. Preserve one wrapper
   identity for reference instances and typed default/copy for value enumerators;
   interface boxing copies once and subsequent calls mutate the box.
2. Route helper-originated calls through the same virtual resolver used by compiled
   callers. Construct exact IEnumerable<T>.GetEnumerator, IEnumerable.GetEnumerator,
   IEnumerator.MoveNext/Current/Reset, IEnumerator<T>.Current and IDisposable.Dispose
   descriptors, including closed T and declared return type. A direct carrier helper
   call must not bypass source interface maps or child type-policy slots.
3. Resolve generated source and exact type-policy implementations before any admitted
   array/List carrier fallback. Keep generic Current copies, nongeneric boxing,
   before/after-state exceptions, Reset and actual IDisposable assignability. Reject
   absent element descriptors/unknown receivers as explicit closure failures.
4. Consume the sequence child's original SZGenericArrayEnumerator<T>.Empty per-T
   singleton for empty List generic-interface enumeration and empty typed arrays.
   Repeated calls share identity; later List mutation does not affect the acquired
   empty enumerator. Direct List.GetEnumerator retains its distinct value result.
5. Compose List(IEnumerable), Remove/IndexOf, Array IndexOf/LastIndexOf and Resize
   dependencies from JS-SEQUENCE-COLLECTIONS with the exact ToList/SequenceEqual/
   ElementAt contributions from JS-LINQ. Preserve actual storage/access/destination
   types for covariant Resize and captured array identity for List spans. This parent
   registers/joins those contributions; it does not duplicate child algorithms.
6. Freeze one combined source/helper/ABI publication, rebuild native and both JS
   outputs, and execute all E17 requests with per-call EH checks. The private E17
   checkpoint alone cannot serve as that future combined-provider freshness gate.

| Required E17 integration fixture | Acceptance observation |
|---|---|
| Array/List/Queue/Stack × n=0,1,5; generic and nongeneric enumeration plus ToList | All 36 complete value/state/Reset/IDisposable/count/capacity records match native |
| Empty List interface enumerators, another empty List and Array.Empty<Int32>; mutate original List | Shared empty singleton; old enumerator remains empty; Current throws; direct List value enumerator remains distinct |
| Queue EnsureCapacity versus Stack EnsureCapacity/TrimExcess with existing/copied enumerators | Source-specific version behavior and independent value-copy cursor state |
| Covariant String[] accessed as Object[] with same versus changed resize length | Same-size identity/store restriction; changed-size Object[] allocation with legal Object stores; embedded struct references keep identity |
| Exact forward/reverse search validation matrix in E17 | Null/startIndex/count precedence including empty reverse-search cases |
| SequenceEqual comparer mutates List with initial capacity 3 versus 4 | Captured old storage yields true/three calls versus shared storage false/two calls |
| Two traced SequenceEqual sources, acquisition failures and ElementAt -1/0/1/2 | Exact acquisition/current/MoveNext/disposal order; no leaked EH activation |

Retain original test-body and data provenance, authored assertion canaries and the
five explicitly excluded original methods. Direct-row evidence requires both the
exact IL MethodRef and positive invocation; the 107 public binding keys include
slot-only and outside-inventory dependencies and do not represent 107 new members.
Primitive storage reinterpretation, optimized internal LINQ iterators and remaining
closed types are separate child obligations. No broad collection fallback, ownership
expansion or status promotion follows from the private experiment.

A later separately sealed research composition fresh-imports the original E17 and
E16 PEs under one frozen core and composed primitive providers: Queue/Stack 412,
Dictionary 434 and the separate NaN groups 128/152/16 all match native in both JS
variants with zero per-call EH leaks. Thirteen source-facade helpers receive only
import-path relocation and all frozen core/provider files remain unchanged. Design's
composed-core follow-up records the exact hashes and overlap boundaries. This
research integration preserves the future product acceptance gates above.
