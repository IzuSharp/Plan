# JS-HASH-COLLECTIONS — Hash collections and exact comparer dispatch

Status: `planned_candidate`; `implementation_authorized: false`.

## Frozen outcome, source pin and dependency boundary

Implement Design **0.4.0 candidate contracts**, publication pin `b181ecd9e2dcfd0d079ce8fd0b411577b4f7e465`,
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

## Round-three original Dictionary research

BCL-R3-E16 executes original Runtime Dictionary, HashHelpers, comparer, pair/view
and enumerator bodies through exact public facades. The independently reviewed
private composition passes 434 original .NET/ordinary/optimized requests with full
fixture-record equality and zero residual frames per invocation. Its selected
Int32/String and custom-callback paths retain free-list reuse, ordinary resize,
capacity/trim version behavior, array/List/enumerable copy specialization, live
views and generic/nongeneric dispatch. No native JS Map supplies the algorithm.

The corpus contains 52 original authored controls, 194 invocations of 57 original
Runtime test methods, one false-assertion canary and 187 dependency controls.
Original tests execute 4,648 assertion calls; source review checks 32 pinned files,
322 UTF-16 spans and exact reconstruction of the prior algorithm/test inputs.
Sixty directly referenced and observed exact keys join 59 selected declaration
rows, with 26 concrete virtual-slot-only targets recorded separately. Design
`bcl-implementation-round3.md` maps all 60 signatures to bodies/dependencies and
`bcl-validation-round3.md` E16 preserves failures, publication hashes and independent
review. Neither 206 extracted algorithm records nor the input count is member
coverage.

This private composition combines the separately reviewed typed-memory and primitive
hash v1 deltas; it does not change or freshly rerun the shared provider. The primitive
lane remains 191 positive requests out of 192, with default ValueType hash unresolved.
The separate NaN comparer repair is not included. Preserve the original failures:
the source Cyrillic test exposed Char.ToString, and boxed/generic calls required its
real concrete Object slot in addition to a direct leaf.

The original 434-request publication did not force randomized Dictionary rehash;
separate fixed-seed Marvin tests did not close that branch. The natural-threshold
continuation below records its independently accepted actual transition/lookup
observations. Alternate lookup, serialization/ref-return APIs,
remaining generic hash strategies, default ValueType and Char/Half comparer/key-hash
integration, other collection families and complete callback contracts remain
required. This bounded research leaves status and product authorization unchanged.

### E16 natural-threshold rehash continuation

The independently accepted publication executes 24 authored Dictionary<String,Int32> controls
against native .NET and both generated variants, with complete 32-field equality
and zero per-call EH frames. It preserves thirteen E16 algorithm/dependency source
files and all frozen core/provider bytes. Its independent review is recorded
in Design `bcl-validation-round3.md` section
"E16 continuation: natural collision-threshold randomized rehash". The existing
publication pin above remains authoritative; this research continuation does not
change that pin or implementation authority.

The reviewer repeats the 24 native/two-JS records and 216 native/two-source hash
checks, independently derives all 32 observations, and audits thirteen source
identities, 151 unshadowed private algorithm keys, 36 module dependencies and 38
unchanged core/host/provider files. This review does not freshly compile source or
rerun the prior 434 requests; no core/provider/original-algorithm change occurred.

Use the additional fixed Runtime source anchors RandomizedStringEqualityComparer.cs,
String.Comparison.cs, Marvin.cs and Marvin.OrdinalIgnoreCase.cs, alongside the
Dictionary/HashHelpers/NonRandomizedStringEqualityComparer sources above. Retain the
original TryInsert/Resize/GetRandomizedEqualityComparer/Create chain:

1. Count actual traversed bucket-chain entries. After the ordinary insertion and
   version update, test the source reference-key/nonrandomized-comparer guard and
   strict collisionCount > 100 condition. Same-bucket collisions are sufficient;
   do not force the branch by mutating internal arrays, comparer or counters.
2. Resize at the current capacity with forceNewHashCodes=true. Copy `_count` slots,
   then hash only live entries with next>=-1 using the new original randomized
   comparer. Preserve free-list state and public comparer identity. Install/rebuild
   bucket state in source allocation/order semantics, including the OOM boundary.
3. Retain byte/char Marvin, Unicode ignore-case slow path, exact ReadUnaligned<UInt32>
   location semantics and the versioned ordinal casing dependency. Do not replace
   these source algorithms with a native Map or host hash shortcut.
4. Resolve the declared entropy host capability. The research Node boundary uses
   crypto.randomBytes(8) and UInt64 little-endian; original source splits p0/p1.
   It is not a fixed test seed, a browser entropy implementation or a measurement
   of entropy security. Keep fixed-seed arithmetic tests separately identified.
5. Treat any diagnostic state reader as private test instrumentation. It may read
   exact owned comparer/used/free state and allocate a result record; it must not
   supply operation answers, write dictionary internals or become public reflection
   admission. Audit all original algorithm keys against the replacement registry.

| Required reconstruction / acceptance check | Exact requirement |
|---|---|
| Ordered collision inputs | First 108 strings `collision-` + invariant i with unsigned original ordinal hash %197=0; first 108 `ёж-` + i with original ignore-case hash %197=0. Native Runtime and both generated source hash bodies verify all 216 values. Each dataset has 108 distinct full hashes and shared bucket zero |
| 24-control matrix | Default / Ordinal / OrdinalIgnoreCase × n=100,101,102,108 × holes=false,true; initial capacity 197; ignore-case lookups use uppercase `ЁЖ-` |
| Free-list setup | Public Add of seed-0..seed-149 then public Remove in the same order; no direct state writes; distinguish `_count`=150 from smaller live Count |
| Threshold evidence | 100/101 controls do not switch; 102/108 controls switch exactly at insertion 102; original RandomizedStringEqualityComparer.Create is actually invoked |
| Complete behavior | Compare all 32 fields specified in Design: capacity/transition/used/free/count, weighted lookups, enumeration order, public comparer identity, EnsureCapacity(500), TrimExcess, Remove(out), TryAdd(999), indexer and missing out value |
| Source/closure audit | Thirteen original files unchanged, 151 private algorithm-family keys unshadowed; actual generated Create/Marvin and exact primitive calls are distinguished from registrations |
| Review and regression | Design records the accepted independent 24-control/216-hash replay and complete source/closure audit. The unchanged 434-request composed E16 run remains prior regression evidence; the new exact private observer is reachable only from this fixture |

The observed trace has 12 generated randomized-comparer creations, 4,232 Ordinal
hashes, 2,116 ignore-case hashes, 2,112 Unicode slow-path calls and 45,512 existing
ReadUnaligned<UInt32> calls per variant. Thirteen seed calls include one static
HashStorage seed and twelve new comparer seeds. Definition count, dynamic calls,
216 hash inputs and 24 Dictionary scenarios remain separate quantities. No new
public member-row credit is granted.

The pinned official anchor is
System.Collections/tests/Generic/Dictionary/HashCollisionScenarios/OutOfBoundsRegression.cs.
ComparerImplementations_Dictionary_WithWellKnownStringComparers, its alternate-lookup /
serialization branches and the large InputData OutOfBoundsRegression suite were
inspected but are not executed by the authored matrix. Those tests, ref-return APIs,
other comparer/types/hosts and the full packet acceptance remain obligations.
Status, ownership, dependencies, publication pin and authorization are unchanged.

## E18 original HashSet source and exact facade continuation

Design `bcl-implementation-round3.md` §18 and `bcl-validation-round3.md` E18 record
an independently accepted authored-input closure of the original pinned Runtime
HashSet<T> bodies. Review SHA-256 is
`fdfb775c29a53362c429ad01d2e43833581a4a882f9580f1815778fed794cf9e`.
The reviewer executes all 158 requests against the same C# PE in native .NET and
both generated outputs, with complete equality for 131 returned records and 27
managed exception records, and zero residual frames. A separate isolated replay
of 38 overlapping requests checks process-order behavior; it is not 38 additional
inputs or an official-test suite.

The source extractor selects 49 normalized member records and retains 47 after
excluding the serialization constructor and AlternateLookup declaration. Nested
Entry/Enumerator declarations are included in that count. All 42 private HashSet
method definitions and 166 source-family definitions remain unshadowed; the public
facade cannot supply collection answers. Thirty of 32 registered exact facade keys
are observed. Explicit ICollection<T>.Add and HashSet's nongeneric
IEnumerable.GetEnumerator are registered but unobserved and require separate
acceptance controls. Neither these counts nor 158 inputs grant member-row credit.
The current direct member join remains 460 keys to 455 rows.

### Original algorithm and dependency implementation requirements

1. Keep the original capacity/empty/comparer/enumerable constructor chain,
   Initialize, ConstructFrom, AddIfNotPresent, FindItemIndex, GetBucketRef, Remove,
   EnsureCapacity, Resize and TrimExcess bodies. Use source one-based buckets,
   stored hashes and removed-next encoding -3-oldFreeHead. Preserve free-slot
   reuse, live-entry enumeration order and TryGetValue's original stored value.
   Ordinary growth uses stored hashes without invented comparer callbacks.
2. Preserve source mutation/version differences. Successful new insertion updates
   the version; duplicate insertion preserves the stored value. Remove, Clear and
   capacity growth do not acquire an added enumeration invalidation. Actual
   trimming retains the source version change. RemoveWhere calls the predicate
   through its exact managed slot and counts only removals that still succeed
   after the callback. Retain callback throws and reentrant mutation observations.
3. ConstructFrom must distinguish dense source-array cloning from sparse
   reconstruction and retain effective comparer checks. Six public constructor
   signatures route to the original generated constructor bodies. The research
   facade unwraps exact public HashSet carriers only; a derived HashSet's
   ConstructFrom shortcut and other variance/derived carrier shapes remain
   unadmitted. Product support requires their exact dispatch and fresh controls.
4. Bind full public signatures to the concrete generated source methods and carry
   closed T through value copies and enumerator adapters. Typed Enumerator copies
   must have independent value state; the set/storage identity remains shared.
   A native JS Set/Map cannot implement the collection algorithm. Private wrapper
   identity maps are adapters, not replacements for source lookup or iteration.
5. Reuse the actual E16 hashing/casing/storage dependencies and the E17 Int32 guard,
   ThrowHelper and List construction dependencies with explicit source/closure
   joins. The accepted packet verifies 40 dependencies and 38 unchanged frozen
   files. Int32 guard use does not establish every numeric static-interface type.
   Preserve managed callback counts, raw NaN payloads and signed-zero fields.
6. Implement Array.Clone as an exact typed SZ-array storage primitive: allocate
   the same element type and length and shallow-copy each element through the
   shared value-copy/store policy. Primitive/value cells copy independently;
   reference fields and nested array references retain their original aliases.
   Multidimensional and nonzero-lower-bound arrays need their own adapter contract.
7. Resolve the four reached enumeration resources from the fixed neutral-English
   CoreLib source resource file. Preserve exact source throw timing and messages
   for failed version, not started, ended and invalid enumeration state. This
   bounded resource closure does not implement general localization/formatting.
   Compare the complete original exception records; do not erase Message or
   replace the original caller with an observer that hides its differences.
8. Retain the per-T empty enumerator singleton and original MoveNext/Current/
   Dispose state transitions. In the isolated 38-request process, the two empty
   message controls observe 'Enumeration has not started. Call MoveNext.' In the
   ordered 158-request process they observe 'Enumeration already finished.'
   Earlier constructors enumerate the singleton; Dispose does not reset it.
   Recreate both process orders and compare their separate native oracle records.

### Required reconstruction and remaining branch gates

Rebuild the authored request matrix from the C# fixture and ordered generator in
Design E18. Keep the original 112 requests and their complete observation domain;
append 38 enumeration/clone/message controls and eight Single controls. The first
112 caller bytes and native results are unchanged across the three publications.

| Group | Requests and required observations |
|---|---|
| Basic Int32 operations | 20: five counts × two seeds × holes on/off; free-list reuse, capacity/trim, enumeration and stored-value lookup |
| Constructors | 36: six constructor/source cases × counts 0/3/20 × sparse on/off; array/List/enumerable and dense/sparse HashSet paths |
| String and custom Int32 comparers | Six each; default/Ordinal/OrdinalIgnoreCase with null cases, and two equality moduli with constant hashes and normal/hash-throw/Equals-throw paths |
| Double and original enumeration | Four Double raw-bit/default-comparer controls and 27 count/mutation enumeration combinations |
| Predicates and guards | Three predicate/reentrancy cases and ten complete argument/guard observations |
| Supplement | 27 further enumeration observations, five shallow-clone controls and six exact-message controls |
| Single supplement | Eight: two raw-bit patterns × four comparer forms, including source-defined bit-sensitive callbacks |

Retain the initial 103 mismatches on the original 112 inputs, including 21 message
differences caused by empty resource substitutes. Their repeated original same-PE
failure records remain evidence; the additional observer does not turn them into
passes. The final comparison closes them through the actual dependencies/resources
and includes every original message. Preserve the clone fixtures for primitive
cells, a covariant String array, a struct holding a reference, nested arrays and
an empty array, plus default/custom floating comparer callback counts.

The trace reaches ordinary HashSet growth and trimming but zero
RandomizedStringEqualityComparer.Create calls; its one HashStorage seed call does
not prove a HashSet threshold transition. E16's accepted Dictionary rehash does
not close this HashSet branch. Require actual HashSet collision-threshold tests,
set algebra beyond UnionWith, CreateSetComparer, alternate lookup, serialization,
large allocation and concurrent mutation, plus original official HashSet tests.
Other derived/variance/host profiles and the two unobserved facade keys remain
explicit obligations. The review re-extracts the source and executes the bounded
matrix; it does not freshly run the full compiler/source-map publication gate.
No new public member join, product acceptance, dependency edge, publication pin or
task-status change follows from E18.

## Profile27 hash receiver gate and unresolved default hashing

Use the latest common dispatch/receiver evidence in
`platform-bcl-integration-round4.md`. Original Int32/Int64/Char hash algorithms,
actual mutable struct/class overrides and original Object.GetHashCode now run
through the same compiler. Only the exact RuntimeHelpers identity leaf is a
platform contract. Preserve loaded-reference null timing, true-override writes,
original in copies, existing-box payload isolation and exclusion of hidden
same-name methods. This gate does not establish full HashSet/IntersectBy or
comparer-factory execution.

The new ordinary nested-value fixture remains rejected at actual
ValueType.GetHashCode. Retain the older source/layout research as an implementation
basis, then integrate its exact physical field order, override/layout facts,
copy rules and platform leaf under the current verifier before accepting default
hashing. Current logical fieldwise storage alone is not a full physical hash
layout proof. String/Enum/Nullable/ref-like defaults and the known reference-field
Equals side-effect issue remain explicit domains. Do not use object identity as
a substitute for value equality/hash, alter HashSet's source algorithm or delete
its unexecuted branches. The next full-root failure at vector sizeof is separate
from those still-required behavior gates.

## Profile28 initializer obligations of hash targets

A true value hash override can require strict initialization even when its body
never reads an owner static field. Preserve that exact actual-owner obligation
for direct, constrained and boxed calls; do not attach it only to the declared
Object slot. Profile28 observes these routes and original Boolean hash-only BFI
behavior through the same compiler, with independent per-site dependency checks.

This advances the receiver/initialization mechanism without implementing default
ValueType/Enum/String/Nullable/ref-like hashing or comparer construction. Preserve
the real default-value refusal and physical-layout obligations. The same full-root
attempt remains stopped at vector sizeof and has no combined HashSet/IntersectBy
publication or execution. No new hash-family coverage count or product authority
follows from the bounded initialization cases.
