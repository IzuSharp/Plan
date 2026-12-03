# JS-LINQ — Lazy specialized LINQ operators and reduction policy

Status: `planned_candidate`; `implementation_authorized: false`.

## Frozen outcome, source pin and dependency boundary

Implement Design **0.4.0 candidate contracts**, publication pin `becba34ecf8c7d369d65f2c0dcfabca9a819fc22`,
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

BCL-R3-E16 adds the exact two-parameter
`Enumerable.Contains<T>(IEnumerable<T>, T)` as a dependency of original Dictionary
tests. Original Contains/ContainsIterate and Iterator.Contains bodies execute under
the declared IsSizeOptimized=false profile. Twenty-four added requests distinguish
typed arrays, yield sources, custom ICollection implementations and null sources;
they observe null/default equality, callback short-circuiting and disposal. The
array ICollection.Contains fallback compiles the original scalar
EqualityComparer.IndexOf loop with a documented static-receiver adaptation; a
custom collection still receives its actual virtual implementation.

These requests are part of the independently reviewed private 434-request E16
publication, not a shared-provider rerun. The comparer overload and unexecuted
original ContainsValue_Present test remain open; implementing this dependency does
not execute an omitted test or accept every specialized Contains route. Design's
E16 ledger and signature/body table preserve that boundary and the initial six
unsupported Contains dependencies.

## Round-three E17 terminal and enumeration dependency continuation

E17 extends the historical E14 List/null-only ToList dependency to the admitted
Array/List/Queue/Stack carrier profile, retaining the source null check and original
List(IEnumerable<T>) body. The two rejected E14 controls remain historical evidence;
E17's new publication exercises each of the four carriers at lengths 0, 1 and 5.
This does not admit the omitted internal optimized Iterator<T>.ToList path.

Additional exact entries are both IEnumerable<T>-based SequenceEqual overloads,
ElementAt<T>(IEnumerable<T>, Int32), and the ReadOnlySpan comparer SequenceEqual
dependency. Source authority remains Runtime
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce` (MIT), at
`System.Linq/src/System/Linq/{SequenceEqual,ElementAt,ToCollection}.cs` and
`System.Private.CoreLib/src/System/MemoryExtensions.cs`. Array search and List
constructor/Remove/IndexOf source closure belongs to JS-SEQUENCE-COLLECTIONS;
JS-COLLECTIONS owns the combined facade seam. No dependency or ownership changes.

1. Implement source null-validation order and exact public overload mapping before
   specialization. For SequenceEqual, first precedes second; ToList/ElementAt retain
   source. Ordinary managed errors preserve exception type, ParamName and timing.
2. For two collections, retain SequenceEqual's exact-array/exact-List span check,
   remaining count mismatch and IList path, then ordinary enumeration. Exact type
   equality is required for span extraction; subclass/interface similarity alone
   cannot select it. Capture backing storage plus length once, and compare through
   the selected comparer without rereading a mutated owner's new array.
3. Implement the scalar span comparison with length check, default comparer selection,
   in-order callback invocation and early false. Preserve managed copies and real
   callbacks. Record scalar versus accelerated branch policy; passing scalar tests
   does not certify the unported SIMD/bitwise specialization.
4. For ordinary SequenceEqual, acquire left then right, advance left before right,
   access Currents only after both moves and perform the final right MoveNext after
   left exhaustion. Generated nested using/finally disposes right then left. Right
   acquisition failure still disposes left; left acquisition failure does not acquire
   right. Do not replace this with a native iterator protocol of different lifetime.
5. ElementAt<Int32 index> first uses an actual IList slot if applicable. Otherwise
   reject negative index without enumerator acquisition, enumerate to selection or
   exhaustion, and dispose once. Implement optimized Iterator subclasses and the
   Index-based overload separately with their own exact source/test admission.
6. Make all helper-originated enumeration calls with full closed interface descriptors
   through the existing virtual resolver. Consume the sequence child's array/List
   representation and SZGenericArrayEnumerator<T>.Empty; do not call a generic
   carrier leaf in a way that bypasses source/type-policy slots. Preserve typed
   Current, nongeneric boxing, Reset and IDisposable behavior.
7. Integrate the List/Array dependencies using full helper/source closure. Forward
   IndexOf validates null, startIndex and count; reverse search preserves its distinct
   empty-array -1/0 start and zero-count policy. ToList's List constructor must observe
   actual ICollection Count/CopyTo or exact enumeration, including Queue/Stack slots.

| E17 regression definition | Required observation |
|---|---|
| ToList of Array/List/Queue/Stack containing 1..n, n=0,1,5 | Complete Count/Capacity/sum records, correct source order and real child constructor path |
| SequenceEqual first `[1,2,3]` List with capacity 3 or 4; comparer appends 4 and sets index 1=90 on first call | Capacity 3: true with three comparisons over detached old storage. Capacity 4: false with two comparisons over shared storage. Both leave Count 4/index 1=90 |
| Traced sources of lengths (2,2), (1,2), (2,1), throwing left GetEnumerator or throwing right GetEnumerator | Full event log matches acquisition/MoveNext/Current/disposal timing and right-before-left cleanup |
| ElementAt of custom source yielding 0,1 at indices -1,0,1,2 | Correct selected value/index exception; -1 acquires nothing; acquired enumerators dispose exactly once |
| Empty generic-interface List enumeration and Array.Empty<Int32> | Original shared per-T singleton, invalid Current and no attachment to subsequent List mutation |
| Four-carrier generic/nongeneric Current/Reset/Dispose controls and later List/Queue/Stack mutation | Exact type-policy/interface dispatch, boxing/copy/version semantics |

Use the complete event encoding and 78-control matrix in Design E17; retain the
256 original Queue/Stack test requests and their 3,118 calls/3,134 checks. The
independent review rebuilds the 412-request private publication and observes zero
full-record differences/zero per-call frame leaks on both generated variants.
Future product validation still requires a fresh combined-provider publication,
selected closed-type/overload evidence and the existing task's complete acceptance
suite. Remaining optimized Iterator, comparer and terminal overloads stay open;
this continuation changes neither status nor implementation authorization.

A later separately sealed research composition fresh-imports the original E17 and
E16 PEs under one frozen core and composed primitive providers: Queue/Stack 412,
Dictionary 434 and the separate NaN groups 128/152/16 all match native in both JS
variants with zero per-call EH leaks. Thirteen source-facade helpers receive only
import-path relocation and all frozen core/provider files remain unchanged. Design's
composed-core follow-up records the exact hashes and overlap boundaries. This
research integration preserves the future product acceptance gates above.

## Profile27 unchanged-source closure continuation

The common scalar-this/Object-hash receiver gate passes through the retained
compiler; its ordinary cases do not create extra LINQ source coverage. The last
complete independently audited batch remains campaign014/profile23: 1,078
eligible source MethodDefs generated, excluding six adapters, with zero batch
target executions. Preserve the separate exact prior LINQ composition and
source-component execution evidence.

The profile27 single-publication attempt retains all 1,084 source roots, 184
physical inputs and five families. Its first refusal is SIZEOF_SCALAR_PROFILE:
ToArray0600012a -> ToArray060002c1 -> FillIncrementing060000e0 -> original
Vector<T>.get_Count0600abc9 IL5. No independent admission/publication/JS follows.
Keep original source algorithms, candidate dependency closure and all earlier
failure records. Integrate the shared target vector-size/representation contract,
validate ordinary vector/scalar behavior and semantic controls, then retry the
identical roots. Do not replace original vector count with an unexplained
constant or claim all HashSet/default-value/comparer paths passed because a new
first blocker was reached.

## Profile28 unchanged-root retry

After the shared initialization and exact exception/string observation mechanisms
were integrated, a fresh profile28 attempt retained all 1,084 roots, 184 physical
inputs, five families and 558 frozen pin records. Producer stops after 28.666 seconds at
the same original ToArray/FillIncrementing/Vector<T>.get_Count0600abc9 IL5
SIZEOF_SCALAR_PROFILE boundary. Verifier, Consumer, combined publication and
target execution do not follow. The exact result and original failure are pinned
in the maintained handoff; preserve the earlier profile27 failure too.

The new ordinary mechanism gates are separate publications. They add nothing to
campaign014's 1,078 eligible original source MethodDefs and do not accept whole
LINQ, HashSet or IntersectBy behavior. Continue the shared vector representation
gate with exact original operands, ordinary positive cases and semantic controls,
then retry the unchanged root set. Default hash, comparer, checked conversion and
RVA obligations remain independent.

## Profile29 unchanged-root continuation

The explicit software-vector Count/capability contract passes its bounded
22-case gate. The subsequent single-publication retry retains all 1,084 original
roots, 184 PEs, five families and 560 frozen pin records. Producer stops after
30.603 seconds at MANAGED_MEMORY / BORROW_INTRINSIC_BOUNDARY: original
ToArray0600012a IL18 -> ToArray060002c1 IL25 -> FillIncrementing060000e0 IL34 ->
Vector<T>.get_Indices0600abca IL7 -> Unsafe.SkipInit06008289. No later compiler
stage, combined publication or target execution follows.

Preserve the earlier Count refusals and this new failure. Continue the common
exact intrinsic and owned vector-storage/view contract while retaining original
software loops, all roots and all dependency branches. Platform Count/HW leaves
are not original managed-body generation. Campaign014 remains at 1,078 eligible
source MethodDefs; this advance does not accept complete LINQ, HashSet or
IntersectBy and changes no task state or implementation authority.

## Profile30 unchanged-root WriteUnaligned frontier

The exact no-write SkipInit intrinsic closes the previous first refusal. A fresh
single-publication retry retains all 1,084 roots, 184 physical inputs, five
families and 560 frozen pins. Producer exits 2 after 34.957 seconds at
BORROW_INTRINSIC_BOUNDARY: ToArray0600012a IL18 -> ToArray060002c1 IL25 ->
FillIncrementing060000e0 IL73 -> Vector<T>.CopyTo0600abf1 IL36 ->
Unsafe.WriteUnaligned06008280 with Vector<T>. No Verifier, Consumer, publication
or target execution follows.

Keep this real failure and all prior frontiers. The next live byte-view and
owned-storage proposal is unimplemented; preserve original vector/scalar loops
and every dependency branch even with hardware-false. Neither the bounded
SkipInit gate nor a new frontier accepts complete LINQ or adds MethodDefs to
campaign014's existing 1,078 eligible source bodies.

## Profile31 unchanged-root generic-size frontier

Live owned byte views and software Vector16 storage now pass bounded ordinary
execution with original constructor/index/CopyTo/Create/WithElement bodies.
This closes the prior exact WriteUnaligned<Vector<T>> mechanism gap without
rewriting source algorithms or pruning hardware-disabled branches. The two
primary gates are not a complete LINQ publication and add no eligible source
MethodDefs to campaign014's last accepted count of 1,078.

The unchanged 1,084-root, 184-PE, five-family retry retains 564 pins and stops
Producer after 30.642 seconds at IR_TYPE_VALUE / SIZEOF_SCALAR_PROFILE:
ICollectionToArray0600012b IL20 -> RepeatIterator<T>.CopyTo060002e4 IL22 ->
Span<T>.Fill06001f67 IL14 -> SpanHelpers.Fill<T>06001fa2 IL20. No Verifier,
Consumer, combined publication or target follows. Generic size/storage is the
next shared research contract; preserve this actual failure and all prior ones.
No full Vector arithmetic, complete LINQ or product implementation authority follows.

## Profile32 unchanged-root BitCast frontier

The finite shared size operation imports original Unsafe.SizeOf<T> as a managed
body and advances the prior generic-size frontier. Its 41-case ordinary gate
and six separate Runtime-domain boundaries do not establish a complete LINQ
publication. Keep the full original request, dependency closure and all
hardware-disabled branches; campaign014/profile23 remains at 1,078 eligible
original source MethodDefs.

The final whole32 attempt retains the same request bytes and path, 1,084 roots,
184 PEs, five families and 834 distinct frozen pins. Producer exits 2 after
30.741 seconds at MANAGED_MEMORY / BORROW_INTRINSIC_BOUNDARY:
ICollectionToArray0600012b IL20 -> RepeatIterator<T>.CopyTo060002e4 IL22 ->
Span<T>.Fill06001f67 IL14 -> SpanHelpers.Fill<T>06001fa2 IL83 ->
Unsafe.BitCast0600826e. Category, code and full physical chain match the first
Profile32 whole attempt. No Verifier, Consumer, combined publication or target
follows. BitCast has a real 66-byte managed fallback, not the placeholder implied
by the inherited guard text. Its common type/layout dependencies are the next
research item; no BitCast or complete-source success is forecast.

## Profile33 unchanged-root fixed-vector frontier

The shared portable-body classifier imports the exact original SizeOf and
BitCast definitions without replacing their algorithms. Its bounded ordinary
91-case BitCast gate and affected 41-case SizeOf regression do not establish
whole LINQ acceptance. Keep every original root, dependency and
hardware-disabled branch; campaign014/profile23 remains the complete partitioned
checkpoint with 1,078 eligible original MethodDefs.

Whole33 performs one wrapped Producer execution on 1,084 body roots, 184 PEs,
five families and 835 pins. It exits 2 after 30.058 seconds at UNKNOWN /
PROFILE_REFUSED: ICollectionToArray0600012b IL20 ->
RepeatIterator<T>.CopyTo060002e4 IL22 -> Span<T>.Fill06001f67 IL14 ->
SpanHelpers.Fill<T>06001fa2 IL323 -> BitCast<T,Vector128<Byte>>0600826e. The
signature's actual Vector128 declared size is sixteen; Size 1 in the guard's
diagnostic names an old policy allowance. No Verifier, Consumer, publication or
target follows, and earlier method checks are not body-generation credit.
Continue one exact fixed-vector layout family with recursive payload/site
proofs, not individual helper replacements. The same unchanged final001 core
needs no repeated whole-root run. The separate bounded Runtime-domain gate
passes its expected refusals and state observations without granting any
whole-source publication credit. The handoff records the accepted33 snapshot and
its published Design binding.

## Profile34 bounded family gate before unchanged-root continuation

The actual Vector128 signature frontier from whole33 motivates one shared
five-family layout, storage and original-site dependency mechanism. Its bounded
137-case ordinary gate passes and preserves complete original callers, including
hardware-disabled branches. The four affected positives remain separate
publications, not a combined LINQ gate or increase in eligible source methods.

Whole34 executes Producer once with all 1,084 body roots, 184 original PEs,
five families and 838 unchanged pins. It stops after 28.601 seconds at
MANAGED_MEMORY / BORROW_INTRINSIC_BOUNDARY: ICollectionToArray0600012b IL20 ->
CopyTo060002e4 IL22 -> Span.Fill06001f67 IL14 -> SpanHelpers.Fill06001fa2 IL469
-> Unsafe.AddByteOffset<Byte>(Byte&,UIntPtr)0600826c. No later stage or target
executes. Continue one common owned byte-address-offset family using retained
Unsafe research and live locations, without per-BCL replacement algorithms.
Campaign014/profile23 retains 1,078 eligible MethodDefs; all task state,
dependencies, old failures and product authority remain unchanged.

## Profile36 original getters and the complete-root Sqrt boundary

Retain the exact CoreLib and source HashHelpers getters and their original table
fields. The finite getter gate executes both originals, reads Length and all 72
values through original managed Span methods, and adds one source MethodDef
invoked. It does not exercise GetPrime/IsPrime, HashSet or the complete LINQ
component. Keep all collection/HashHelpers algorithms and branches; no copied
prime table algorithm, target reflection leaf or name/token-specific answer is
an acceptable substitute.

The unchanged complete request retains 1,084 roots, 184 PEs, five provider
families and 879 pins. Its Profile36 RVA Producer run stops after 28.767 seconds
at HOST_CAPABILITY/INTERNAL_CALL_BODY_BOUNDARY, original Math.Sqrt 06000596,
through GetPrime 0600a05b and IsPrime 0600a05a IL 7. Verifier, Consumer, CLR and
target executions for that request remain zero. The partitioned baseline remains
1,078 eligible source methods plus six resource adapters; the getter evidence
does not turn it into a combined publication. At the Profile36 checkpoint,
Sqrt contract research remained pending. The Profile37 continuation below adds
its exact scalar boundary without a high-level algorithm replacement. Retained
Fill hardware branches and their zero dynamic byte-offset calls keep their separate evidence.

## Profile37 complete original prime algorithms and cloning frontier

The current six-root gate executes both original getter/GetPrime/IsPrime triples
and original managed Span observers: 58 cases, 342 Int32 values and four original
ArgumentExceptions per output. It generates 16 and invokes 15 managed definitions
in 15 contexts, including four generated/invoked source definitions. Per-provider
getter/GetPrime/IsPrime totals 14/14/25 and 44 shared Runtime Sqrt calls are checked
case by case. Sqrt has zero managed-body credit; the original two 288-byte table
regions remain distinct. Preserve the original IsPrime(1) result and every branch.
Selected path witnesses do not establish a numeric branch-coverage percentage.

The unchanged complete request keeps 1,084 roots, 184 PEs, five families and 885 pins.
Its 31.218-second Producer run stops at UNKNOWN/PROFILE_REFUSED, through
Any 0600000a → GetCount 06000229 → HashSet .ctor 0600a3c4 →
ConstructFrom 0600a3c7 → Array.Clone 060001f6 → Object.MemberwiseClone 06000633 →
ObjectHandleOnStack.Create 060082da,
whose System.Object* _ptr field is outside ordinary typed storage. Verifier,
Consumer, CLR and target counts for that request remain zero. The partitioned
1,078-method plus six-adapter baseline is not a combined publication.

Investigate a general object-cloning/platform-storage contract before choosing
how to handle CoreCLR-specific internals. The established JS-platform split does
not require native pointer/MethodTable/GC ports. Preserve shared collection/LINQ
algorithms, original dependencies and every root; no HashSet-specific clone leaf,
branch pruning or source-count inflation is accepted.

## Profile38 original clone callers and the constrained Object-slot frontier

Keep complete shared collection/LINQ algorithms when original Array.Clone reaches
the exact MemberwiseClone platform boundary. The platform service handles admitted
storage; no HashSet-specific clone implementation, copied collection algorithm or
pruned error path is authorized. The finite clone, interface and target-boundary
gates do not add new LINQ source unions or accept a complete combined publication.

The initial Profile38 whole-root diagnostic keeps 1,084 roots, 184 PEs, five provider
families and 891 pins, then stops after 28.115 seconds at
DISPATCH/CONSTRAINED_INSTANCE_PROFILE. The original chain is ICollectionToArray →
ICollection<IGrouping>.CopyTo → ThrowIfNegative → ThrowNegative → SR.Format →
String.Format → String.FormatHelper 0600094d. The actual diagnostic names
Object/ValueType/Enum constrained boxing fallback, but original PE shows a
ValueStringBuilder receiver with its own Object.ToString reuse-slot override
060047ba. The diagnostic does not prove this call requires boxing. This attempt has zero Verifier,
Consumer, CLR and target runs and uses the initial Profile38 deployment. Preserve
all original roots/providers and the 1,078 eligible-method plus six-adapter baseline.
Investigate common constrained Object-slot dispatch, original override selection
and separately bounded boxing cases before another complete retry; the later corrected Runtime positive is a separate gate.

## Profile39 unchanged full request and actual localloc frontier

Preserve all shared LINQ and collection bodies, original error paths and complete
physical providers when using the common concrete own Object.ToString rule.
The finite ordinary/ref-struct 9/65 fixture adds no official LINQ source-body count.
Its 37 generated/invoked managed definitions and 37 contexts per output are a
separate finite corpus, with no generated base Object.ToString body or call.

One unchanged 1,084-root/184-PE/five-family Producer attempt verifies 903 pins and
stops after 29.334 seconds at UNKNOWN/PROFILE_REFUSED, String.FormatHelper 0600094d
IL17 localloc. The same physical chain remains ICollectionToArray → grouping
ICollection.CopyTo → ThrowIfNegative → ThrowNegative → SR.Format → String.Format
→ FormatHelper. The prefix precheck passes before instruction inference rejects;
this is not execution through later IL73/79. No Verifier, Consumer, CLR or target
runs follow and no combined publication is accepted. The historical partitioned
baseline remains 1,078 eligible source/generated MethodDefs plus six adapters.
Research common frame storage and original Span construction/formatting callbacks
without changing roots, replacing high-level algorithms or pruning exceptional paths.

## Profile40 unchanged full request and original comparer frontier

Retain the same ordered 1,084 BodyRoots, 184 PEs and five provider families. Only
Scope, MechanismRevision and RuntimeSource change against original authority and
the prior Profile39 request. All 1,283 frozen pins remain unchanged. One Producer
attempt exits 2 after 27.603 seconds with UNKNOWN / PROFILE_REFUSED: struct fields
require ordinary typed value/reference storage Void* _ptr.

The physical chain is TryGetLast 0600026c → GetComparer 06000287 → Comparer<T>
get_Default 0600a2b5 → .cctor 0600a2ba → Create 0600a2b4 → ComparerHelpers
CreateDefaultComparer 0600a2c1 IL58 → System.RuntimeTypeHandle
CreateInstanceForAnotherGenericParameter 06000658 IL19 → System.Runtime.CompilerServices
QCallTypeHandle..ctor(ref RuntimeType) 060082e2. Preserve exact owners and original
ref-like _ptr void* / _handle native-int fields; arbitrary pointer storage remains
refused. No final constructor instruction offset is asserted.

The old FormatHelper localloc boundary is no longer first, but this grants no
complete formatter import/execution, failed-body credit or accepted combined
publication. Verifier/Consumer/CLR/target counts are zero. Historical partitioned
1,078 eligible original/source-generated methods plus six adapters remain separate;
there is no new whole-source generated count. Another full attempt requires a
material common mechanism change and its finite gate with all roots/providers fixed.
