# JS-BCL — resolve and verify the complete managed library surface

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Canonical declaration source: Design `public-contracts.md` and its core/backend/ecosystem units.
Use the single `Korda.JavaScript.Contracts` assembly; do not duplicate earlier draft records.
Foundation seeds the specified interfaces in final owner files and hands them off before
parallel domain edits; JS-INTEGRATION owns shared registration and workspace lockfiles.

Implement JS-C01/04/05/13 round-three declaration candidate version 0.4.0 from Design `becba34ecf8c7d369d65f2c0dcfabca9a819fc22`,
`csharp-target-profile.md` B01–B34, `runtime-semantics.md` and the symbol/member
provenance in `dotnet-sources.md`. This task owns reference inventory, canonical
member manifests, resolution and the library coverage aggregate. Algorithms are
implemented by their explicit semantic/shard owners; this is not a serial task
to implement every BCL family in one directory.

The controlling `platform-bcl-feasibility-round4.md` decision selects official
shared-source components plus JS platform implementations and compatible IL.
Generate ordinary member routes from component/type-family provider artifacts;
retain separate logical managed identities and physical body provenance. Exact
intrinsic/host contracts remain explicit. The original framework-only C13 batch
profile is not the target library architecture, and per-member manifests do not
require handwritten per-member implementation or compiler admission rules.

Start after JS-FOUNDATION with actual frozen symbol/manifest/fixture contracts.
Acceptance dependencies: JS-FRONTEND, JS-DECLARATIONS, JS-LOCATIONS, JS-NUMERICS,
JS-MEMORY-SPANS, JS-DECIMAL, JS-ASYNC, JS-ITERATORS, JS-COLLECTIONS, JS-TEXT, JS-MATH, JS-REGEX,
JS-TIME-GLOBALIZATION, JS-ENCODING, JS-IO-HOST, JS-DYNAMIC, JS-PORTABLE-IL, JS-MODULE-LINK and
JS-VALIDATION. All algorithm shards begin independently from Foundation with the actual frozen interfaces.
No dependency on JS-BUILD, JS-SHARED, Code First or final integration is introduced.
B23/B29 public Code First/shared-validation adapters remain named external
integration obligations; their actual joint acceptance belongs to JS-INTEGRATION,
and must not be promoted to implemented by this component's manifest fixtures.

## Ownership and domain map

| Owned path | Responsibility |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.Contracts/Runtime/RuntimeContracts.cs` | Sole post-Foundation owner of the entire canonical runtime boundary declaration file; algorithm owners consume/review it |
| `src/JavaScript/Korda.JavaScript.Library/Inventory/` | Reference metadata reader, public-member inventory and family classification |
| `src/JavaScript/Korda.JavaScript.Library/Manifests/` | Canonical per-member manifest and domain contributions |
| `src/JavaScript/Korda.JavaScript.Library/Resolution/` | Exact implementation/capability resolver and dependency explanations |
| `src/JavaScript/Korda.JavaScript.Library/Compatibility/` | Coverage joining, mismatch diagnostics and portable source/binary policy |
| `tests/JavaScript/Bcl/`, `tests/JavaScript/Conformance/Fixtures/bcl/` | Inventory/closure/source-package/gap/host-negative fixtures |

| Algorithm domain | Implementation owner |
| --- | --- |
| Type/declaration synthesis, Nullable/tuple semantics | JS-DECLARATIONS with JS-LOCATIONS for value-copy/location semantics |
| Generic descriptors, interface/virtual dispatch | JS-TYPE-DISPATCH |
| Closure frames, delegate construction/invocation/equality | JS-CLOSURES-DELEGATES |
| Numeric widths/IEEE/BigInteger/Int128/Half, Decimal | JS-NUMERICS and JS-DECIMAL |
| Managed refs, aliases, copy and address semantics | JS-LOCATIONS |
| Contiguous storage, arrays/slices/Span/Memory, arena and endian access | JS-MEMORY-SPANS, with collection APIs in JS-COLLECTIONS |
| Task/ValueTask/completion/cancellation runtime | JS-TASKS-CANCELLATION |
| Async state-machine integration; enumeration and disposal/EH | JS-ASYNC; JS-ITERATORS and JS-EXCEPTIONS |
| Collections public facade/closure | JS-COLLECTIONS |
| List/Queue/Stack/linked, hash/comparers, sorted trees | JS-SEQUENCE-COLLECTIONS, JS-HASH-COLLECTIONS, JS-ORDERED-COLLECTIONS |
| Persistent/frozen, concurrent, LINQ algorithms | JS-PERSISTENT-COLLECTIONS, JS-CONCURRENT-COLLECTIONS, JS-LINQ |
| Strings/identity/intern, StringBuilder, parsing/formatting | JS-TEXT |
| Char/Rune/Unicode/normalization; stateful encoding/fallback; BinaryPrimitives facade/endian layout | JS-UNICODE; JS-ENCODING; JS-MEMORY-SPANS |
| Math/MathF, Complex, vector/matrix/quaternion algorithms | JS-MATH |
| Regex public facade; parser/program; execution/symbolic kernels | JS-REGEX; JS-REGEX-PARSER; JS-REGEX-ENGINE |
| Exact Gregorian/tick arithmetic; timezone/culture/data/facade; collation kernels | JS-CALENDAR; JS-TIME-GLOBALIZATION; JS-COLLATION |
| Streams, HTTP, Guid/random/crypto, resources and host services | JS-IO-HOST |
| Reflection, dynamic binding, expressions/query-provider protocol | JS-DYNAMIC |
| Emitted/loaded portable assemblies and runtime-created code | JS-PORTABLE-IL |
| Serializer metadata/wire adapters and shared validation | C10/C11 owners; actual generated integration at JS-INTEGRATION |

The inventory must identify additional members within each family rather than
assuming the table is an overload list. An unclassified member is a coverage
failure with an owner assignment; it is never hidden by namespace/type stubs.

## Mature sources and ordered algorithm

Reference assemblies are the pinned .NET 11 profile inputs. Runtime
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce` supplies corresponding implementations
and tests. DS-19 DependencyAnalyzer.AddRoot/static/conditional/dynamic edges and
DS-20 ILLink HandleCallAction/FlowAnnotations/RequireDynamicallyAccessedMembersAction
supply closure and retention patterns. Roslyn
`1324e1d34a0490454837a22370e75bbaeecffb87` public symbols and
System.Reflection.Metadata supply exact type/member/signature data. Consume
packages directly and retain MIT notices for adapted algorithms; never redistribute
specification text under an assumed blanket MIT grant.

1. Read all admitted reference assemblies and enumerate public/protected and
   compiler-required internal members with exact signatures, generic arity,
   ref/custom-modifier/calling-convention shape, accessors, constants and attributes.
   Assign canonical keys through the frozen identity contract. Track type forwards
   and facade/implementation identity; don't match by simple names.
2. Generate deterministic inventory entries with family/owner and four distinct
   axes: C# binding/internal semantics, BCL implementation, JS import and JS/TS
   export. Roslyn binding success only populates its own axis. A .d.ts or a native
   implementation cannot mark managed BCL compatibility by implication.
3. Merge domain contributions into one exact per-member manifest: profile and ABI
   version, implementation route/module/helper, source SHA/file/symbol/license,
   dependencies, effect/init/metadata requirements, semantic policy, host adapter,
   positive/negative fixture IDs and evidence lane. Detect duplicate competing
   implementations, stale signatures, unknown helper IDs and missing test joins.
4. Resolve reachable members to one of: compiled portable C# source, verified
   portable IL, selected runtime helper, generated synthesis/intrinsic, or declared
   host adapter. Source algorithms use the real frontend and retain dependency
   closure; a reference-only NuGet asset is not an executable implementation.
   Every admitted route declares its concrete dependencies and tested behavior.
5. Traverse the linker's existing symbol/context graph, including generic slots,
   static initialization, callbacks, serializers, reflection and dynamic-load
   roots. Attach member/host/retention requirements without inventing a second
   guessed call graph. Memoize by canonical member/context and policy revision;
   emit a shortest useful reason chain for an unavailable dependency.
6. Diagnose implementation gaps separately from real host restrictions. A missing
   portable overload names its implementation owner and coverage row; no runtime
   stub returning default is emitted. A browser Process/native-DLL operation
   identifies the absent host capability and available Node/native/server adapter.
   Dynamic unbounded lookup must declare a retention/load scope, not erase errors.
7. Join actual accepted shard records for B01–B34 and exact member obligations.
   External C10/C11 entries retain their explicit pending-integration state until
   their owner supplies real acceptance. A product-level complete claim requires
   that integration gate, not a fake accepted manifest fixture. Every target
   member is implemented, has a specified host adapter, or has an evidenced
   platform limitation; development gaps remain failures and visible tasks.
8. Publish the machine-readable compatibility index and reason API for build,
   package tooling and diagnostics. Keep SDK/API changes detectable: a reference
   update adds/removes members in a reviewed delta with a concrete owner and test
   decision. Do not silently inherit a newer SDK surface at compile time.

## Acceptance

| Fixture | Required outcome |
| --- | --- |
| Reference metadata contains a new overload in an existing supported type | Inventory delta and unimplemented-member failure until its real contribution/test exists |
| Program binds to a facade but only a reference assembly is available | Missing implementation diagnostic with exact signature and dependency chain |
| Small portable source package and equivalent portable IL package | Same reachable symbols resolve to real implementations and execute the selected managed behavior |
| Int32-only program | No Decimal, culture data, Regex, reflection, Task or portable-IL executor dependency |
| Text + Decimal + DateTime + Regex + stream package closure | Actual shard mappings resolve together; identity, precision and error policies remain distinct |
| Unused host-only member versus reachable host-only helper/static initializer | Unused body may be omitted; reachable capability fails with original root/reason chain |
| Generic comparer, cctor, callback and reflection dependency | Each necessary implementation/metadata/helper is retained |
| Conflicting member entries, stale ABI/profile, duplicate canonical identity | Deterministic manifest/compatibility failure before publication |
| B23/B29 external contract fixture exists without actual owner acceptance | Remains pending-integration, never reports completed BCL runtime compatibility |
| Missing native adapter versus unimplemented pure managed overload | Different diagnostic classifications and actionable alternatives/owners |

Future commands: `dotnet test tests/JavaScript/Bcl/Bcl.Tests.csproj -c Release
--disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs --suite bcl
--configuration Release --require-generated`. Run real module contributions and
the linker for closure cases. Inventory-only cases are explicitly structural;
source/IL execution claims carry actual compiler/component provenance. Each
algorithm shard's full upstream-derived fixtures remain mandatory, not replaced
by one cross-family smoke test.

Resource gates: inventory generation and manifest serialization are deterministic;
closure traversal is bounded by reachable symbol/context/edge count and uses
shared reason nodes instead of copying every path. No runtime compatibility
registry retains all BCL algorithms solely because the build-time index contains
them. Report member counts, dependency slices, cache invalidation and retained
bytes per family. Proposed reviewed regression budget is 15% for fixed inventory
and closure corpora after correctness; no artificial runtime microbenchmark is
required for a build-only resolver.

## Result and review

Deliver the exact public-member inventory, domain contribution manifests,
implementation/host diagnostics and generated compatibility report. Show all
remaining gaps honestly, including external integration, and do not replace
missing algorithms with research labels or success-shaped stubs. Shared registry
schema/project/graph changes remain Foundation/coordinator-owned.

## Round-two exact evidence admission

Use Design `bcl-members.md` and its B01–B34 curated type/member packets. The complete
reference census, normative selected target surface, registered implementations,
static call references, observed exact invocations and asserted semantic branches
are six separate quantities. No family/type green status is inferred from a few
passing consumers. Keep unknown/unclassified surface visible with owners. Raw
reference metadata dumps and temporary prototype files are not product manifests.

A source-port route may compile selected upstream C# bodies through the official
Roslyn Emit/verified static importer, mapping original BCL members to generated
managed bodies after binding and before closure. It must preserve original public
type identity, exact generic/field/virtual semantics, source/license provenance and
helper dependencies. It is not a runtime IL interpreter or an automatic claim that
all binary NuGet/Runtime assemblies are compatible. Leaf native/intrinsic adapters
are explicit exact members; missing closure is a diagnostic.


## Round-three research continuation

The round-three audit retains all 206 selected types, 11,076 declarations and
1,544 accessors. The prior 179/362/336 registration/static/attempted-invocation row
counts belong to their recorded round-two publication. Provider/compiler changes
require reruns before a current join. New portable collation and Decimal experiments
supply algorithm evidence and exact private contributions; renamed algorithms do
not automatically admit original public facade rows. Design
`bcl-implementation-round3.md` states concrete remaining numeric, collection/LINQ,
text/encoding, Regex and time/globalization closure. Keep these failures visible;
adding plan tasks or counting successful requests cannot close untested members.

The checkpoint-seven E01–E15 exact join covers 345 declarations from 349 keys across
B01/B02/B03/B04/B05/B06/B07/B09/B11/B17/B18/B20/B21. E01/E03b/E06/E07 supply the original
92 rows. E08 adds 32 public CompareInfo rows; E09 adds 20 keys joining 19
Encoding/Decoder and dependency rows, because the Fallback accessors share one
property. E10 adds 51 Regex/capture/collection rows and one List.Reverse dependency
row; its two observed ToString virtual-slot entries remain outside the direct
method-reference row count. E11 adds seven instance replacement/Result and five
scoped String rows. E02b adds two exact Double infinity predicates; E12 adds 22
rows after prior-record overlap: fifteen B21 Encoder/fallback and seven B06
Char/Rune/String rows. E13 adds 15 B21 rows: six public Encoder/Decoder Span
entries, two ASCII factory entries and seven positively invoked UTF-8 one-shot
dependencies. Its 83 registered private-manifest keys yield 58 directly referenced
and invoked keys; the 25 uninvoked registrations receive no E13 credit.
E14 adds 31 rows after the earlier AddRange overlap: 28 further List rows, two
Array dependencies and a List/null-only ToList row. Its 45 exact private-manifest
keys all have static references and positive calls; 34 selected keys join 32
rows. E15 adds 68 rows after its existing exception-row overlap: 64 TimeSpan,
two Int64 and two Math dependencies. All 71 private-manifest keys have positive
calls; 69 direct keys join 69 rows, and two TimeSpan Object virtual slots retain
separate evidence. Three exact static-field reads are not MethodRef row credits.
Decoder/Encoder Fallback and List Capacity/Item each share their accessor row.
Thirty distinct public dependency keys remain outside the selected types,
plus fourteen private decode/representation/throw/weak-storage/list-storage dependencies.
Every joined key is registered,
statically referenced and observed in both passing variants of its named publication.
This is not an arithmetic increase over the older 336-row total: overlap and
provider revisions require a separately reconstructed aggregate. Most selected
declarations still need implementation and branch assertions. CompareInfo's
finite culture/option profiles, UTF-8/ASCII Decoder/Encoder's tested array/span/state/fallback routes
and invariant Regex match/capture/collection/split/replacement routes do not close
their complete families. E11's casing uses an invariant culture profile and its
Format(String,Object) binding admits String/null arguments, not general formatters.
E13's seven explicit ASCII one-shot rejection controls remain separate from its
1,122 positive semantic requests and do not admit those one-shot methods.
E14's 1,275 semantic requests preserve source callbacks, live storage, physical
array bounds, tail clearing and original assertions; twelve uncaught localized
message differences are explicitly excluded. Its two non-List ToList rejection
controls stay separate. General ToList and complete collection families remain open.

E15 executes 1,729 requests in both generated variants on the independently
reviewed comparison/field/constant compiler candidate. Complete fixture records
match the real .NET oracle and each invocation leaves zero frames. Its 374
official requests execute 665 original assertions and 698 instrumented checks;
original captured-field expression construction remains in the source. The
fixtures observe exact ticks/Double bits and exception category/selected ParamName,
not localized Exception.Message. Preserve the initial arithmetic/field failures,
the later nine expression-construction failures and the distinct two-request
runner binding-omission failure. A separate shared-composition publication
`c43441bebdbcfc3375a5b47aa8bc95b7bb0b67903d2cd129f27a840d56c35bd0`
freshly compiles the same nine source files with the same two bindings and passes
the same 1,729 .NET/ordinary/optimized fixture records with zero frames. Its
71 binding counts and three field counts match the private run. Preserve both
publications; this replay adds no distinct inputs, assertions or selected rows.
TimeSpan parsing/formatting/provider/span
routes, remaining interfaces and other time/calendar types stay required.

## Original collection bodies and the current exact join

BCL-R3-E16 adds 53 exact keys / 52 rows after overlap, reaching 402 / 397.
Its original Dictionary bodies and concrete dependencies execute 434 complete
records per output, including 194 invocations of 57 original Runtime tests and
4,648 original assertion calls. BCL-R3-E17 then joins 79 direct keys / 78 rows;
58 keys / 58 rows are new. The cumulative named-publication inventory is now
**460 exact called keys / 455 declaration rows**. Target scope remains all 206
selected types, 11,076 declarations and 1,544 associated accessors.

E17's direct contribution spans B01/B06/B07/B09/B11/B22, including original
Queue/Stack bodies, source-backed List/enumeration dependencies and explicit
scalar Array/Span/LINQ adaptations. Its 412 inputs contain 256 invocations of
sixty original test methods, a separate assertion canary and retained/authored
controls. The tests execute 3,118 assertion calls / 3,134 checks. Follow the exact
test arguments, expected state and source transformations in Design E17 and the
JS-SEQUENCE-COLLECTIONS / JS-COLLECTIONS / JS-LINQ packets; do not infer whole-type
acceptance from those counts.

Manifest joining must keep a key's own static MethodRef separate from a concrete
implementation reached only through a virtual slot. E17's eleven selected
slot-only keys, seventeen outside-inventory public dependencies and seven
private dependencies do not become direct row credit. Property accessors retain
one declaration row. The cumulative outside-inventory and private dependency
unions are 49 and nineteen respectively, separate from the 460 selected keys.

Both E16 and E17 also have fresh exact-PE publications on the resumed combined
core. Relocate the complete provider-import closure, not just top-level manifests,
and audit intentional exact-key overrides. A successful combined Queue/Dictionary
replay does not relabel every earlier BCL publication as current under that core.
Dictionary's new authored 24-control natural-threshold rehash continuation has
independent acceptance. Its full official collision/alternate/serialization tests
and excluded test dependencies, E17's inherited constructor/large-allocation profiles
and other selected members remain visible implementation and research obligations.

### Conditional Dictionary rehash closure and evidence admission

The E16 natural-threshold continuation supplies an independently accepted result of 24
native/ordinary/optimized controls with complete 32-field equality and zero per-call
EH frames. Its independent review is recorded in Design
`bcl-validation-round3.md`, section "E16 continuation: natural collision-threshold
randomized rehash". The reviewer executes all 24 native/two-JS controls and all
216 native/two-source hash inputs, independently derives all 32 result fields and
audits thirteen source identities, 151 unshadowed algorithm keys, 36 module
dependencies and 38 unchanged core/host/provider files. It does not freshly compile
source or rerun the prior 434 requests. This adds no
public-member credit: the named-publication aggregate stays 460 keys / 455 rows.
The original 434-request evidence and historical failures retain their identities.

The resolver must retain the conditional original Dictionary.TryInsert →
Resize(forceNewHashCodes=true) → NonRandomizedStringEqualityComparer's virtual
GetRandomizedEqualityComparer → RandomizedStringEqualityComparer.Create path.
Include the selected Ordinal/OrdinalIgnoreCase implementation, original byte/char
Marvin and Unicode slow paths, exact byref ReadUnaligned<UInt32>, casing and declared
entropy capability. A short ordinary string collection may never invoke these
conditional dependencies. Registration or a seed initialization is insufficient
proof of their execution; missing reachable source/helper/host requirements must
retain their ordinary exact dependency diagnostics.

| Evidence to join | Required distinction |
|---|---|
| 3 × 4 × 2 public-call matrix | Three comparers, 100/101/102/108 inserts and optional public Add/Remove of 150 seed keys; initial capacity 197; inspect all 32 Design-specified observations |
| 216 exact nonrandomized hashes | Two ordered 108-string datasets with unsigned hash %197=0, verified by actual native Runtime and generated original bodies; each dataset has 108 distinct full hashes and shared bucket zero. Input construction is separate from Dictionary case/member counts |
| Original-body mapping | Thirteen original source files unchanged; 151 exact private algorithm-family keys are unshadowed, not 151 new/executed public members |
| Actual branch | Twelve controls switch on insertion 102 and twelve do not switch; 12 real generated randomized-comparer creations plus Marvin/Unicode/read dependencies appear in both traces |
| Private ReadState observer | Exact fixture-only key reads actual comparer/count/freeCount and writes only its new result array; do not admit general reflection or substitute generated algorithm results |
| Node entropy | Existing crypto.randomBytes(8) / UInt64 little-endian boundary; keep host capability and source constructor/Marvin separately attributed. No fixed-seed, security-quality or browser-port inference |
| Regression scope | Frozen core/providers and existing algorithms unchanged; the private observer is reachable only in the new fixture. Reuse the just-completed original 434-request regression identity without claiming another run |

Reject any contribution that shadows an original Dictionary/comparer/hash algorithm
with the observer, writes internal entries/comparer/count to manufacture the
transition, or credits this fixture's private reflection as a public BCL route.
The source/primitive call trace now includes the previously uncalled E16 ReadUnaligned
dependency; keep the original zero-call report and the new positive record separate.
No declaration/accessor/type strategy, member denominator or task status changes.

The full official collision tests in HashCollisionScenarios/OutOfBoundsRegression.cs,
including alternate lookup, serialization and the large InputData sequence, remain
unexecuted. Other generic types/comparers, ref-return and host profiles retain their
owners and explicit remaining tests. This aggregate consumes the hash shard's
reviewed evidence; it does not implement or duplicate its algorithms.

### Original HashSet source closure without new member credit

BCL-R3-E18 supplies independently reviewed execution of 158 authored public-C#
requests: the unchanged original 112, an additional 38 enumeration/Array.Clone/
message observations and eight raw Single/comparer controls. All 131 result records
and 27 complete top-level exception records match native and both JS outputs,
with zero per-request frames. The reviewer also reruns the overlapping 38 in fresh
runtimes to preserve the specified singleton-order difference. It re-extracts the
fixed source and audits dependencies; it does not perform another full source
compile/source-map publication. The initial same-PE v1 failures remain historical
record evidence, not a passing gate.

Consume Design `bcl-validation-round3.md`, section "BCL-R3-E18: Original HashSet
bodies and typed dependency closure", and the corresponding implementation section.
The independent review SHA-256 is
`fdfb775c29a53362c429ad01d2e43833581a4a882f9580f1815778fed794cf9e`;
final source/publication provenance is
`0c59e056f383cdedf8438b59ce8983276fdff11839b586bbbaa50caec7e52767`.
This aggregate consumes JS-HASH-COLLECTIONS' source algorithms and the existing
collection/type/location/memory owners' exact contributions. It neither duplicates
those algorithms nor changes task dependencies, pins or planned-candidate status.

1. Resolve the six exact HashSet<T> constructors and the Design-listed content,
   capacity, CopyTo, RemoveWhere and enumeration signatures to original generated
   HashSet bodies. Preserve public carrier identity, closed generic arguments,
   typed Enumerator copying/boxing, out locations and exact interface slots.
   Remove competing old linear-set bindings from the composed input manifests;
   reject a contribution that shadows a private HashSet algorithm with a helper.
2. Retain the original constructor's comparer-selection and ConstructFrom branches,
   original AddIfNotPresent/FindItemIndex/Remove chains, stored hashes, free-list
   encoding, TryGetValue stored-element identity and source version policy.
   Exact public-carrier unwrapping is the admitted constructor boundary; a derived
   HashSet or a wider variance profile needs separate source/slot evidence.
3. Carry the E16 original hash/comparer/Marvin/UTF-16/empty-enumerator dependencies,
   E17 original Int32 guards/leaves and List constructor/storage dependencies, and
   their declared exact host/storage boundaries through the ordinary resolver.
   Missing ThrowIfLessThan<Int32>, ThrowIfNegative<Int32>, List(IEnumerable<Int32>)
   or Array.Clone must identify that exact dependency and owner, not become a
   default return or a general HashSet capability label.
4. Admit Array.Clone only with the typed SZ-array shallow-copy primitive and the
   five native/generated storage controls. A new array retains runtime element
   type and length; values copy with managed semantics and reference aliases stay
   shared. Keep multidimensional and nonzero-lower-bound arrays outside that
   adapter's demonstrated scope. Array.Clone is a storage dependency, not a set
   implementation or inferred admission of every Array member.
5. Retain the four pinned neutral-English enumeration resources and their original
   throw sites. Join full type/Message records for the unchanged original inputs.
   Do not erase the original 21 empty-Message differences by weakening the fixture,
   changing expected text or comparing only exception category. Other localization
   and formatting requirements remain separate contributions.
6. Preserve shared SZGenericArrayEnumerator<T>.Empty state per closed T and runtime.
   The fresh isolated 38-request batch reports NotStarted for two empty Current
   calls; after the original 112, the ordered 158 stream reports Ended for those
   same two calls because earlier MoveNext changed the singleton index. Both orders
   require their actual native/dual-JS equality. Do not reset shared state between
   requests, count the overlap as additional coverage, or treat different process
   orders as one comparison lane.
7. Keep raw Single/Double NaN payloads and signed-zero observations intact through
   custom/default comparers, TryGetValue, enumeration, typed copies and removal/
   reinsertion. Custom comparer counters, argument logs, throwing callbacks and
   RemoveWhere's reentrant/partial-mutation behavior are semantic observations.
   Preserve the original 103 first-observed v1 failures and the actual dependency
   repairs as separate evidence, even when the final 158 pass.

| Evidence quantity | Admission rule |
|---|---|
| 49 extracted / 47 retained source records | Selection includes fields, properties and nested declarations; it is not a public-method or official-test count |
| 42 compiled HashSet definitions / 166 audited source-family definitions | Verify no algorithm shadowing; declaration counts do not prove every method or branch executed |
| 32 registered / 30 positively observed public facade keys | Explicit ICollection<T>.Add and HashSet's nongeneric IEnumerable.GetEnumerator remain unobserved; exact row admission still needs its own direct/slot/overlap join |
| 40 module dependencies / 38 unchanged frozen files | Check the complete provider-import closure and concrete revisions, not just the root manifest |
| 158 authored requests and an overlapping isolated 38 replay | Zero original official HashSet test methods and zero new public-member-row credits |
| One seed initialization / zero randomized-comparer creations | Retain conditional dependencies, but do not infer the HashSet collision-threshold path from startup or from E16's separate Dictionary controls |

No new direct member join was prepared. The cumulative named-publication inventory
stays **460 exact called keys / 455 declaration rows**, with target scope unchanged.
Required remaining work includes the original official HashSet suite, set algebra
beyond UnionWith, CreateSetComparer, alternate lookup, serialization, large
allocation/concurrent-mutation profiles, the HashSet randomized threshold and
unadmitted derived/variance cases. This finite source result does not satisfy the
whole HashSet contract or the aggregate's product acceptance gates.

## Round-four automatic body resolution and new public C03 execution

Consume Design `bcl-closure-round4.md` as the implementation procedure and exact
member ledger. The research still preserves 206 selected types, 11,076 declarations
and 1,544 associated accessors. It resolves all **12,620 target entries** against
the actual SDK 11.0.100 / Runtime 11.0.0 reference and implementation files, with
zero missing selected joins. Twenty-seven reference assemblies and forty actual
runtime modules participate. Reference facade identity and implementation
ModuleIdentity remain distinct; MVID and SHA-256 are revisions, not type identity.

The actual-IL/metadata graph contains **30,762 MethodDefs**, one synthesized array
constructor, **4,332 type definitions** and **380,720 reason edges**, with zero
decode/token failures. It is a definition-level graph, not an admission result
for those methods or forty full assemblies. An independent agent reparses every
formal inventory row and reruns the final scanner and fourteen boundary controls;
the final graph, join and summary are byte-identical in that separate run.

Implement the following obligations in the owned inventory/resolution paths:

1. Join documentation IDs to full recursive reference signatures, then resolve
   the true implementation declaration. Include return type, generic binder and
   arity, custom modifiers, ref/pointer/array shape and calling convention; keep
   in/out and other declaration metadata. Retain original tokens/signature blobs
   and the reference and implementation revisions. Do not use a display name or
   a concatenated delimiter string as a canonical key.
2. Follow actual forwards and nearest declared-only inheritance. The current
   join has 152 forwarded types and 120 inherited entries. Preserve the nearer
   abstract `System.Type.get_Module` slot for TypeBuilder instead of matching the
   older concrete MemberInfo accessor. Classify 61 implicit value defaults as
   synthesis; an explicit parameterless struct constructor remains a real body.
3. Share the current UTF-16 length-framed identity protocol with JS-C03. Keep
   closed type/method arguments on references, separate from the open MethodDef.
   Pass both generic contexts to MethodSpec/TypeSpec resolution. Check actual
   assembly identity after binding: this runtime can return loaded CoreLib 11
   for a CoreLib 99 request, so a successful load is insufficient validation.
4. Traverse real IL call/field/type/function-address tokens, locals, EH types,
   custom-modifier and generic-constraint dependencies, type/base/interface/field
   metadata, cctors and decoded StandAloneSig operands. Each edge retains its
   reason and original IL token/offset. The method/context fixed point, concrete
   dispatch, callbacks, dynamic retention and host capabilities belong in the
   existing linker; do not promote the scanner's definition quotient into a
   complete executable closure.
5. Classify managed body, managed-with-intrinsic-marker, abstract slot,
   InternalCall, P/Invoke, runtime-supplied method and synthesis separately.
   Five discovered UnsafeAccessors resolve to four actual native targets plus
   one missing runtime-profile type. Keep their requested-versus-actual assembly
   bindings and target-runtime/host obligations. Resolving a target does not
   implement runtime-generated accessor behavior in JavaScript.
6. Feed admissible original IL into the shared public C03 producer/verifier and
   consumer. Primitive operations are shared width/representation mechanisms;
   do not implement selected BCL APIs by JavaScript-name substitutions. Unsupported
   EH/ref/instance/float/custom-modifier or other shapes fail explicitly until
   their owning compiler/runtime mechanism and relevant tests are available.
7. Join positive actual call keys to full C03 identity, original MethodDef, PE
   revision and IL-body hash, then to the precise facade/declaration row. Keep
   imported bodies, static references, registrations, actual calls, branch
   outcomes and whole-family acceptance as different quantities.

The final shared 807-declaration C03/registration-recipe publication executes
**64 original CoreLib members / 64 exact selected rows**: 37 B02, fifteen B03
and twelve B34. Twelve BitOperations roots yield 426 public C03 expressions and
702 authored requests. Fifty-two scalar roots yield 880 expressions and 2,508
requests. The reviewer freshly imports the unchanged requests, independently
verifies/emits them and compares native .NET plus ordinary and compact JavaScript
against independent mathematical expectations. All **3,210 records** match in
all three lanes. Sixteen real conditional sites take both outcomes in both output
formats, joined to C03 and original IL offsets. This does not claim C# source
binding for every root, optimizer validation, original official-test execution
or full numeric-family coverage.

Preserve the discovered same-width branch-zero rejection, primitive-owner
rejection and accepted-then-repaired Int32/Boolean return mutation as shared
mechanism failures. The final actual canonical publications are E01
`a5e47b64ffaa287fa8c293f84efb2d011253b760174a3ce41f03f780d216f5df`
and E02 `31b28c9e958cef06786d051e25230a9b1233dabad635520b41b084ec880e7d62`.
The shared runtime's later registration/recipe changes received a fresh affected
replay of these same 64 members. Earlier 806, framed-807 and pre-recipe runs are
separately sealed; none is silently relabeled as the final run.

The exact historical `R3(...)` markers independently reconstruct 460 method/accessor
keys and 455 rows. The new 64 keys/rows have no overlap with that set, so the
**cross-publication ledger union is 524 keys / 519 rows**. That is a union of
separately identified evidence, not a claim that all 524 ran on this new core.
Do not rerun or republish the old Dictionary/Queue/HashSet campaigns to inflate
this continuation. Preserve the full upstream-suite and unexecuted-member gates
already listed above. Product task status, dependencies and implementation
authorization remain unchanged.

## Round-four closed generic dependency propagation

Consume Design `bcl-generic-closure-round4.md` after the definition-level inventory
above. R4-B03 reads actual generic method/type contexts from fixed implementation
PEs. It reuses the finite permutation/reset and expanding-position-cycle rules
already established by language implementation §20 and validation §30; the old
59/20/42 layout campaigns are not repeated or credited again.

The new fifteen entry roots and two explicit demand queries discover 60 distinct
method contexts over thirty-nine MethodDefs, with seventy-nine root-specific body reads and
380 reason edges. All 219 System.Reflection.Metadata/PEReader versus native
reflection comparisons pass: seventy-nine body-byte observations and 140 call/field/
type token observations. Eleven queries have a finite graph in the selected static
profile. Six retain an expanding-context frontier. Eight deferral events include
two contexts later read through independent finite paths. Nine boundary controls
pass. These quantities describe metadata and seventeen finite native executions;
they do not increase JavaScript called-key or declaration-row coverage.

An independent reviewer reruns the final fixed scanner/PE with all five result
files byte-identical. Separate three-position drop/rotation and native 7-versus-70
overload fixtures independently confirm finite completion, expansion deferral
and the repaired open-definition join. Their changed-fixture counts remain
separate from the base publication.

Implement the following increments inside the existing linker/resolution path:

1. Retain both ordered declaring-type and method argument vectors on every
   reference. Decode TypeSpec/MethodSpec under the source context, then join the
   target's complete signature under its own open owner and method formals before
   applying the actual argument vector. A real new failure shows why: Pick(T)
   and Pick(Int32) are distinct MethodDefs even when T=Int32 makes their substituted
   signatures identical. The repaired nongeneric/generic overload pairs resolve
   independently and return 1+2+11+22=36 natively. Resolve
   real assembly scopes and forwarders; reject ambiguous or unavailable bindings.
   Bind physical MethodDef/FieldDef tokens to their exact PE revision instead of
   treating them as stable public symbols across recompilation.
2. Key generic static fields and type-initialization state by the closed declaring
   type. The actual Enumerable.Empty<T> → Array.Empty<T> → EmptyArray<T>.Value →
   .cctor chain differs for Int32 and String even though the open body is shared.
   Preserve original IL offset, opcode, token/table and closed owner on each edge.
3. Include required initialization at entry to ordinary static methods on types
   without BeforeFieldInit, even if their method bodies read no own static field.
   Preserve static-field-triggered initialization separately. BeforeFieldInit
   permits a different schedule; do not convert a retention candidate into a
   claim that a specific initializer ran at a call site.
4. Compose direct/constructor formal-position dependencies over the whole path
   to matching ancestor definitions. Permutations, constant resets and transient
   constructor substitutions can terminate. Constructor-bearing position cycles
   retain a precise expansion obligation, not a CLR-invalidity diagnosis. Apply
   the same analysis to field → cctor paths as to call instructions.
5. Maintain successful decoding, active traversal and deferred context sets
   separately. A later finite path can satisfy a previously deferred exact
   context. Do not use a depth or context-count budget as proof of completion.
   Preserve the originating root-to-obligation edge chain and composed witness.
6. Keep one open body/template and serve separately requested exact contexts
   through a revision/policy-bound cache. Reading the demanded context does not
   erase its next expanding frontier. Preserve closed-array allocation and other
   runtime requirements separately from metadata completion and execution
   admission; the new run records 27 array-allocation requirement occurrences.

The reviewed procedure specifies the new fixture transformations, entry depths,
native results, cctor policy controls and actual PE/body hashes. The new scanner
does not modify shared C03 code and does not implement product virtual dispatch,
EH, arbitrary inherited-member binding, dynamic retention, layout construction
or runtime allocation. Keep those owners and gates intact. The first round-four
publication's 524-key / 519-row cross-publication ledger remains unchanged, as do
this task's status, dependencies and implementation authorization.

## Affected replay after the shared value/location extension

The frozen `candidate3` shared core received a new independent replay of the
existing 64 original BCL bodies and unchanged 3,210 input/expected records.
Twelve BitOperations methods still produce 426 public C03 expressions and 702
requests; fifty-two scalar methods produce 880 expressions and 2,508 requests.
Fresh import → independent verifier → ordinary/compact emission → actual native
and JavaScript execution agrees in every record, including the separate
mathematical expectations. All 64 exact called keys, call counts, physical
MethodDefs and facade/declaration joins remain consistent with the first
publication. New member credit is zero; the union stays 524 keys / 519 rows.

Bind this affected replay to producer
`f0e5c486547b7d34b75a55b977406829e82e0cdf6e768a4f35a3da16b1077f99`,
verifier `7609aaf721dccad29600bdd24da2a68ec45155e368a119d840bb6af37ee3253e`,
the unchanged Contracts hash above and the `r4-c03-emitter/3-values` recipe.
The emitted runtime hash is
`89bed3ace4471c21892169f022201dcf33d09c486ea63d71af730d78c0441da2`.
The independent execution report is
`f4bc9eeec79dd52330290c5a42335de21e9a8c07a38e1ff1adfd0741c19d09a8`;
the independent join to the owner's freeze is
`69d97bb42abdde0af21c9245eda1e6de506a25498a98498daa581424aee3d5b6`.
The reviewer checks 229 asset identities before/after, actual copied Contracts,
verifier proofs, emitted-file hashes and each recipe fingerprint. New E01
canonical is `ec16a835e6329c5be31339512e11e49d384e5d095adcca88bf5a36676e9a1f5d`;
E02 canonical remains `31b28c9e958cef06786d051e25230a9b1233dabad635520b41b084ec880e7d62`
but receives a new proof and emission recipe. Equal IR bytes do not authorize
reuse of an old verifier proof or old installed module.

Keep the first publication and its 16-site / 32-outcome instrumentation separate:
this affected replay executes the fixed input set but does not rerun that
instrumenter or any historical collection campaign. Design
`bcl-closure-round4.md` records the full new identities and reproduction procedure.
Whole-BCL, official-suite and unsupported-mechanism gates, product task status,
dependencies and implementation authorization remain unchanged.

## Round-four original array-cache bodies and dependency admission

Consume Design `bcl-array-cache-round4.md` (R4-B04) together with
`runtime-arrays-round4.md`. The actual chain is Enumerable.Empty<T> →
Array.Empty<T> → closed EmptyArray<T>.Value → its original cctor → newarr T.
The new route imports the real managed IL through the common public C03
producer/verifier/consumer/runtime. It does not select hand-authored JavaScript
algorithms by BCL API name. Array allocation/storage belongs to JS-MEMORY-SPANS;
closed owners and dispatch remain with JS-TYPE-DISPATCH. This task retains exact
resolution, dependency explanations and member accounting.

The original twenty roots and fifty fixed records are independently reimported
and executed after the array candidate-2 freeze. All 42 values and eight exception
records agree between a separate native audit, the shared native harness and
ordinary/compact JavaScript. The three publications contain 16, 7 and 8 methods,
199, 115 and 44 expressions; their physical union is 27 MethodDefs. All 27 are
actually called: twenty-four authored entry/helper methods, two public BCL methods
and the private BCL cctor. The prior static preparation's 34 contexts, 230 reason
edges and 150 metadata comparisons stay distinct from these executions.

Retain the exact B07 Array.Empty and B11 Enumerable.Empty facade/implementation
joins, original PE/MethodDef/raw IL identities and actual called-key traces. Both
public rows already have R3(E17)/R3(E07) credit in the historical 460-key set.
They add **zero** keys/rows to the maintained **524-key / 519-row** cross-publication
union. The cctor and fixtures add no public BCL credit. ReferenceEquals lowers to
ceq and Length to ldlen, so neither implies another imported BCL method.

The implementation sequence is now concrete:

1. Preserve the distinction between the original unsupported ldlen request and
   the later executing array profile. Admit NativeUInt length plus its explicit
   conversion and existing public array/location/load/store/copy records. Keep
   SZ-vector/rank/recursive-element identity exact; the bounded profile still
   refuses multidimensional shapes.
2. Import each open body once and preserve both closed argument vectors on
   references. Key static fields and initialization by the exact closed declaring
   type. Int32/String/Object/Atom cache owners stay distinct; the fixed Left/Right
   modules converge on the same CoreLib cache for one element type. Actual traces
   show 57/3/8 Array.Empty calls and 4/1/2 cctor calls in the three separately
   installed publications. Do not claim one cache across separate runtimes.
3. Preserve field-triggered initialization and the existing BeforeFieldInit
   policy. The first attempted closure conservatively required Enumerable's
   unrelated cctor and reached ldstr. The selected policy removes that unrelated
   method-entry trigger while retaining the actual EmptyArray field/cctor
   dependency; permitted eager BeforeFieldInit timing is not CLR-invalid.
4. Derive exact dependencies from actual public calls, field uses, signatures,
   locals, expression types and closed arguments. Validate consumer/provider
   identity, origin, content and reverse cctor ownership. Under private policy
   r4-c03-dependencies/2, MethodBody content is SHA-256 of UTF-8
   `c03-region-body/0.2` + LF + exact Wire RegionBody bytes; field content similarly
   uses `c03-field-definition/0.2` and FieldDefinition. Nominal TypeShape keeps an
   exact provider PE pin. Fill requirements after all bodies, then hash modules.
   Keep raw IL hashes as physical evidence; they cannot substitute for public
   body content. Ordinary-call body requirements remain conservative; minimal
   signature/slot invalidation is a separate optimization.
5. Admit complete private entry MethodReferences and preserve their closed
   arguments in emission. Correct arity, closed non-Void arguments, exact owner,
   static unconstrained dispatch and unique aliases are necessary. A real legal
   closed Int32/String counter entry now executes [1,1,2,2]; the legal `__proto__`
   alias remains present and callable. Do not fix either by forbidding valid input.

Candidate 1's successful fifty behavior records did not prove admission:
independent review found eleven false admissions among 23 controls and separately
executed the legal-alias failure. Those originals remain preserved. Candidate 2
passes both original positives and all 21 negatives. Eight body-changing controls
explicitly refresh their incoming body pins so the intended semantic rejection
is not masked by a stale hash. An additional independent public-byte/domain review
passes three positives and eleven negatives, including provider-body drift,
wrong-content/raw-IL substitutions, a correctly hashed wrong-provider edge,
field-definition drift, a missing field edge and malformed closed entry arguments.
The control sets overlap; their totals are not a count of distinct mechanisms.

The same frozen candidate receives the affected replay of all existing 64 BCL
bodies and unchanged 3,210 input/expected records. Twelve leaves retain 426
expressions/702 records; fifty-two scalar bodies retain 880/2,508. Fresh import,
proof, both emitted formats, native execution and independent mathematical
expectations agree throughout. Exact called keys, call counts and physical joins
remain unchanged. The driver checks 229 assets; the explicit freeze join checks
all seventeen shared/auxiliary identities. First-807 and value-candidate3 outputs
remain separate. No historical collection campaign or 16-site/32-outcome
instrumenter is rerun, and this affected replay adds no member credit.

Use candidate-2 seal
`ac6f0b2adbc370bc17855fb9936a12840d05fe8be466be12df5f203cb28c5022`,
the unchanged 807 Contracts binary above and recipe `r4-c03-emitter/4-arrays`.
The independent evidence index is
`c15bbe6f868dd76ee442ca3a754e898024d0aac50445377b2eb4eee91f73ea9d`.
Original-array execution is
`fae425850bcf34658a64a1da9d77dbff2582c58e1b0481a0a79889f632d6e26c`;
original admission repair is
`eadbaaab41dfee13a142f198ff4f77cb23920f21e8e234e3cfe069cdd966cbeb`;
the public-content/closed-entry review is
`c15db66d3d97561ba10da14f9c871267668331c5225ced15902c3ef4f2eb367d`.
The affected report is
`37c907cf83c05e995d94ba35f4b953d20f45871323b3390d4272365b1eb46a92`,
joined to the freeze by
`d331a0fdbff995770d430a62365a1316aff408b3ff3441672940598a19b072eb`.
Design records complete physical, semantic and emission identities and the
reproduction procedure. Whole-BCL execution, official suites, general object/
interface dispatch, EH/async and browser routes remain separate gates. This
research does not change the task state, dependencies or implementation authority.

## Round-four original reference construction and exact four-member join

Consume Design `bcl-managed-reference-round4.md` (R4-B05) with
`runtime-managed-objects-round4.md`. The new shared profile imports the original
CoreLib Tuple constructor, Item1 and Item2 getters and their real Object
constructor dependency. Two fixed fixture roots use `Tuple<Int32,Int32>` and
`Tuple<Int32[],Int32>`. There is no authored JavaScript replacement selected by
the Tuple API name, and the original PE is not rebuilt during the replay.

The independent positive run freshly executes eight records in native .NET and
ordinary/compact JavaScript. All results equal separate unchecked-Int32
expectations. Fresh public C03 has two modules, six physical MethodDefs, two
fields and 135 expressions. Each generated format calls PairSum five times,
PairArrayAlias three, Tuple's constructor eight, Item1 eleven, Item2 eight and
Object's constructor eight. These actual calls are distinct from the static
slice's nine closed contexts, eighteen token edges and twenty-seven body/token
comparisons. The native auditor's broader five-root metadata inventory does not
add interface-root JavaScript execution.

Carry the following resolution requirements into this task's existing paths:

1. Resolve the reference `System.Runtime` declarations to actual
   `System.Private.CoreLib` definitions with full assembly identity, open
   signature, return type, calling convention and original revision. For this
   fixed PE, Object's constructor is `06000634`, and Tuple's constructor/Item1/
   Item2 are `060027ac` / `060027aa` / `060027ab`. These physical selectors do not
   replace public symbols. Preserve original raw IL hashes separately from the
   public RegionBody content requirements.
2. Import one open method body and retain complete ordered closed declaring-type
   and method arguments on every reference. Instance canonical keys now retain
   explicit HasThis; preceding static key spelling is unchanged. Join current
   symbols through the exact physical origin and structured signature, not an
   earlier development key or a display name.
3. Retain constructor → base-constructor and getter/store → exact field edges,
   including substituted owner, field type and readonly metadata. Tuple's two
   Item2 instantiations return Int32 but still have different receiver owners.
   Preserve the valid Object-base receiver and the array reference returned by
   Item1. Allocation, receiver checking, constructor provenance and generic
   copy remain shared compiler/runtime mechanisms owned by their existing tasks.
4. Join positive actual call keys to the precise selected declaration and check
   historical overlap before assigning credit. The new independent join rereads
   all 11,076 formal rows and rechecks forty earlier accounting pins. B01 Object
   construction and B08 Tuple construction/Item1/Item2 are four selected rows,
   all absent from both the historical 460-key set and the preceding new64 set.
   Property/getter aliases, closed instances, private fields and the two fixture
   roots add no further member credit.

This publication adds **four exact original BCL keys / four declaration rows**.
The maintained cross-publication union is consequently **528 keys / 523 rows**.
It does not establish one current-core execution of all 528. Preserve the older
524/519 sections and the 34 member packets' historical R3 markers as their own
publication evidence. The existing source-candidate links do not establish a
new downloaded-source byte join or a rebuilt-official-source provenance claim.

The independent malformed-input preparation and its helper remain unexecuted.
No prepared case or successful positive verifier proof supplies independent
rejection coverage for wrong closed owners, readonly stores, receivers or
constructor dependencies. That review remains open. Deleting an entire
callvirt check can form a different valid direct-call C03 program; proving
original-IL translation fidelity requires the separate fixed-PE/order evidence,
not a claim that every such C03 edit must be structurally refused.

The same frozen candidate independently replays the unchanged sixty-four
original BCL methods and all 3,210 records: twelve BitOperations leaves retain
426 expressions / 702 inputs, and fifty-two scalar methods retain 880 / 2,508.
Native, both JavaScript formats and independent mathematical expectations all
agree. All sixty-four exact keys, call counts and physical joins match the prior
ledger. This affected replay adds zero new credit, preserves earlier outputs
and does not repeat historical collection campaigns or branch instrumentation.

Use candidate-1 seal
`38a5cafb0d416bcd3ed649bbed878b8bcca1a87ea73f3726e18c6bbce03f905b`,
the unchanged 807 public contract types and recipe `r4-c03-emitter/5-managed-objects`.
All seventeen sealed assets are unchanged before/after both independent runs;
the positive Tuple driver checks 212 used assets and the BCL replay checks 229.
The Tuple canonical is
`2140005346f2d4e688a3f5e1f7aee198465529d4b0b0e9dc1acf77f21df7fd10`.
Its positive review is
`c2d8e717f2b3008cce5359be5a61eb8dcb920cbf5b410a8653779a1589f0ed12`,
and the actual-call/member join is
`b9b406d935058e6f91e9371e7581d20d5294011a450e0f4c87688876c925b1f8`.
The affected64 report is
`047c9a751208a86311b669bcb25d7c5b14ddd429ee3a531be392454ad7a00dc8`,
with freeze join
`2e06581ca94036ba21113d43bbff008f1e420fef2a05393a402bedf4f0723617`.
Design contains the complete two-root operations, all eight input values/order,
expected results and trace-count derivation for reproduction after removing
temporary assets. Whole-family suites, interface/virtual dispatch and the
unexecuted admission gate remain separate obligations. Task status, dependencies
and implementation authorization remain unchanged.

## Round-four original ITuple body and exact private-row join

Consume the phase-two §8 of Design `bcl-managed-reference-round4.md` with
`runtime-managed-interfaces-round4.md`. The fixed original NativeProbe PE now has
an independent four-record positive execution on interface candidate 1: two
Tuple interface-Length calls return 2, the same declaration on authored
AlternateTuple returns 31, and the null receiver produces the complete native
NullReferenceException before any target body call. Native, ordinary and compact
records all agree. The canonical contains two modules, nine definitions, eight
executable bodies and seventy expressions; the ninth definition is abstract.

Carry these additional implementation premises into the existing task paths:

1. Resolve the selected private explicit Tuple accessor from reference
   System.Runtime `060012f0` to original CoreLib body `060027ba`, retaining the
   exact instance signature `200008`, complete assembly identities, PE revision
   and raw IL `182a`. MethodImpl `190007a9` binds public abstract declaration
   `060081d0` to that concrete body. An abstract slot with absent IL is not an
   executed implementation.
2. Preserve complete module-qualified explicit-interface associations and their
   constructed interface arguments in identity and dispatch. Bind an open
   declaring owner's parameters by exact owner plus ordinal to the actual
   allocation; do not require closed Int32 arguments on an open Tuple
   MethodImplementation or substitute by display name. The candidate-1 reviewer
   corrected that reader assumption only after the original execution; the
   readonly finalizer ran no additional target.
3. Attribute actual generated calls per record. Each of the first two records
   calls TupleLength, original Tuple construction, original Object construction
   and private Tuple Length once. The third calls AlternateLength, its authored
   constructor and private Length once, plus original Object construction once.
   The null record calls only its root. Thus each format has eight distinct
   called bodies and thirteen calls, while the abstract declaration has none.
4. Count only the one newly called, precisely joined B08 line-66 private property
   row. Its property/accessor documentation aliases count once. Public ITuple
   is outside the selected 206 types / 11,076 declarations. Object and Tuple
   construction are already credited, and authored fixture methods contribute
   no BCL members. The actual join adds **one key / one row**, giving a
   **529-key / 524-row cross-publication union**; preserve the previous 528/523
   section as phase-one history and do not award credit again on a repaired
   candidate.

Candidate-1 seal is
`e346f94644c947486a9da652ba5cb9f8e5b685071ba09c6eecda346aa92a082c`;
the four-record canonical is
`124a4b3d6dee8c9f4be7da0ae635448406fb0f974bf8d85dcbac2c843ae4a400`.
The independent executed-result/read-only-finalization receipt is
`d7a97176973c63a6b3b2426c91c0a58fa497bc3680a1c16c3c119cfeb41d4a59`,
and its actual-body/member join is
`02f3cb94e54d0607321795fa0efc12226588e2aebdea18c015f2ebfeb51de51d`.
All seventeen sealed core/auxiliary assets, three readonly provider pins and
267 used asset identities remain unchanged across that execution. The source
candidate link still does not establish a new downloaded-source byte join.

The earlier twenty-one independent admission preparations remain unexecuted.
A separate root review subsequently observed a candidate-1 closed-interface
association admission defect. The verifier repair checks the full constructed
interface membership, not only the declaration symbol; its independent control
belongs to the runtime-interface record. The original nongeneric ITuple fixture
does not establish that separate negative guard.

After candidate 2 freezes, the reviewer freshly repeats these same four records
with the corrected owner/ordinal reader. All complete native/ordinary/compact
outputs, actual body paths and the unchanged canonical match candidate 1. The
seventeen core/auxiliary assets, three readonly provider pins and 272 used asset
identities match before/after. The new verifier changes proof and bound recipes;
unchanged runtime source still emits a new recipe-bearing runtime artifact.
This replay confirms the already-credited private body and adds zero new credit.

The same final candidate also independently replays all existing 64 bodies and
3,210 records: 12 leaves / 702 inputs / 426 expressions and 52 scalar bodies /
2,508 inputs / 880 expressions. Fresh native, both formats and independent
mathematical expectations all agree. The exact called keys/counts, original
physical joins, old input files and historical ledger remain unchanged. The
driver verifies 229 assets; its explicit freeze join checks seventeen core/auxiliary
and three readonly providers plus seven preserved input/driver/historical pins.
No new test input, branch instrumenter or historical collection campaign runs,
and this affected replay adds zero member credit.

Final candidate-2 seal is
`3dbdad52bec1c2dca25b20372ed49317328827ee63802216efd047edd662e417`.
The final four-record review is
`bbb826b35c993ac35d187b609c96c055f7a0a1e7423bcc96f8f7a09fbc3e5992`,
with member rejoin
`75471c02475161882efe9a227a7961a239d892f26ed8da6a203cfbadac370a6b`.
The 64-body affected review is
`9b4421ece25ca24491893dc5043f156e37febe6454ba4f710f080110c0c7417d`,
and its final freeze join is
`7871a7813730f795fff74f7f0e07086acd28fbd271283fbecb0f0b8b4c45e7b1`.
The compact final evidence index is
`6564fe03d387de1671f4c1f742fa81a52f4ca2121f8cf374e26db950bf05521a`.
Design §8 preserves the complete three-root/four-record reconstruction, all
expected values/errors, the first reader failure and both publication identities.
The maintained union remains 529 / 524; no whole-core or whole-family acceptance
is inferred. Task state, dependencies, the current Design pin and implementation
authorization remain unchanged.

## Fourth-round generic lifetime import boundary

Design `runtime-generic-lifetime-round4.md` records this staged input and Producer evidence.
Keep exact original CoreLib MethodDefs and IL hashes for Object..ctor, Tuple.Create, Tuple<T1,T2>..ctor and its two getters. Actual metadata-only interfaces must not force undemanded interface bodies or substitute hand-written Tuple implementations. The nongeneric System.Tuple factory is distinct from selected generic Tuple member rows. Decoded closure and full CLR reference do not establish generated provider execution; forty proposed provider entries per format remain predictions. The historical 529-key/524-row union receives no additional credit.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round original C10 disposal component

Design `c10-dispose-component-round4.md` records the exact original-PE
component, completed independent evidence and remaining acceptance boundaries.

Fifteen exact CoreLib MethodDefs with physical signatures and actual closed contexts map to general managed runtime helpers; fourteen distinct roles are entered in the five generated modes. Seven full instance-field value policies and twenty partial reference-identity policies support that closure. Static mappings, header presence, per-call helper counters and semantic member acceptance remain distinct. In particular SetStateMachine is present but unentered, and GC.SuppressFinalize does not establish finalization semantics.

Official runtime source supplies builder/awaiter algorithm references, while the installed CoreLib retains its independent PE/MVID identity. No physical CoreLib bodies or complete transitive implementation closure are compiled to JavaScript. Bodyless interface slots and the exact VoidTaskResult Size1 declaration retain their real metadata semantics. The aggregate historical member ledger remains 529 keys / 524 rows with zero new credit from this component. Task-backed/token-zero disposal does not close IValueTaskSource, ReadAsync, Memory/Span, cancellation, full async/BCL or resumed generic-provider coverage.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Record the finite 38-member RuntimeImplementation catalog as exact physical
providers, retaining the previous fifteen and adding 23 generic task/awaiter,
enumeration, guard, Memory and Int32 Min mappings. For every mapping join the
actual owner/MethodDef/signature, closed type/method arguments, effects, ABI,
current Runtime source authority/path/symbol/hash and member-set dependency.
Bodyless header authority and a mapped original CoreLib body are distinct.

Preserve all twelve value-family layouts and the selected reference/exception
declarations. Retained dotnet/runtime source explains algorithms; it is not a
reproducible rebuild identity for the pinned CoreLib PE. No mapped helper counts
as a compiled official method body or broad BCL completion. Algorithm ownership
stays with the existing task/cancellation, memory, math, location and dispatch
packets. This increment adds no credit to the maintained 529-key / 524-row union.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

Record one selected original CoreLib managed body separately from the remaining 37
RuntimeImplementation member mappings. Retain each mapping's exact physical
provider, closed arguments, effects, ABI and current implementation authority.
Preserve Math's type policy while removing only its helper member. Bind the
official Math.cs commit/Git blob/content hash and the original installed PE
independently; the preserved one-newline transfer correction is not an upstream
source edit or proof of rebuild equivalence. BCL union 529 keys/524 rows and all
other member-coverage accounting remain unchanged.

Mandatory next batch obligation:

Use the full documented 12,620 declaration/accessor targets, 30,762 MethodDefs and
380,720 reason edges. Restore exact table/reference/runtime indexes without
fabricating the absent raw graph. Require batches of at least 1,000 distinct real
MethodDefs, first local target 2,048 with at least 1,000 IL bodies. Fix shared
IL/IR/Runtime/generic/dispatch/memory/host mechanisms once and automatically cover
the eligible set. Share official/differential/independent evidence; no repeated
full per-simple-method workflow or whitelist expansion. BCL 529/524 and product
authorization stay unchanged.

The new author-only index now recounts 12,620 targets, with 10,660 physical method
joins and 196 unknowns; 1,764 non-method declarations stay separate. The
unexecuted 2,048-method first manifest contains 1,895 IL, 111 abstract, 26
InternalCall and sixteen runtime-supplied entries across all 34 families. Its
author readback is not independent acceptance; all workload counts remain zero.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

The current 10,589-root discovery queue records 97 imported roots, 43 independently admitted and statically published roots, and two finite behavior methods. Keep those domains distinct. Uniform qualification of all 43 publications finds 29 instance / 14 static roots and the same two default-struct candidates; the new 31 add zero such candidates. Use the existing complete inventory to derive exact physical MethodDef roots and contexts, then import every eligible unattempted root through the same mechanism. Predicted failures organize reports; they never filter actual attempts. Preserve unresolved joins, known body deferrals, unknown generic contexts and actual failures. After a common mechanism is repaired, automatically select every affected member from the dependency frontier. Do not introduce method-name/token admission lists or count declarations and bodyless RuntimeImplementation helpers as compiled official bodies. The historical mixed union receives no inferred credit.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Profile27 integrated receiver evidence and remaining closure

The accepted platform-BCL architecture now reuses original scalar instance hash
bodies, original Object.GetHashCode and one exact identity-hash platform leaf
through the retained Producer/Verifier/Consumer/Runtime. The current main gate
passes 45/45 complete cases per JS format with 35 generated/invoked bodies; a
separate array gate passes 2/2 with three bodies. Five rehashed semantic controls
reject, and the unchanged constrained28/primitive-static221 observations pass
as affected regressions. Keep these method/case/context counts separate from
the frozen campaign014 union of 1,078 eligible official LINQ source bodies.

The single-publication retry preserves all 1,084 source roots, including six
resource adapters, all 184 PE inputs and five source families. It next refuses
SIZEOF_SCALAR_PROFILE in the original ToArray/FillIncrementing/Vector<T>.get_Count
chain. There is no combined admission, publication or target execution. Continue
the shared vector sizeof/representation contract and the retained default hash,
Boolean initialization, comparer factory, checked conversion and RVA boundaries;
never remove an original branch or root to obtain acceptance. Product task
states, graph edges and implementation authority remain unchanged.

## Profile28 shared initialization continuation

The retained compiler now integrates exact scalar static fields/original cctors,
strict actual value-target initialization and static-address timing. Final gates
pass main22, Boolean reverse2/hash2, exception observation4 and supplement12 in
each output. Seven distinct semantic controls reject across eight attempts; the
first driver's incorrect expected guard and incomplete result remain explicit.
The accepted source/tools and all independent audits are pinned in the handoff.

Only exact base Exception getter and static ordinal String.Equals leaves are
added; original managed callers remain imported. Two valid default/null-message
inputs reach Runtime and remain unsupported. This resolves the bounded Boolean
initializer gap without accepting arbitrary primitive layout or default value
hashing. The unchanged 1,084-root/184-PE/five-family retry still refuses vector
sizeof, with zero later-stage or target executions. Continue common vector,
default-hash, checked-conversion, comparer and RVA mechanisms while retaining the
original roots and campaign014's unchanged distinct-source count.

## Profile29 software Vector boundary

The retained compiler now binds exact original Vector Count and hardware
capability getters to the explicit 16-byte, hardware-false, native64 platform
contract. Original Vector<T>.IsSupported and Scalar<T>.IsSupported remain managed
bodies. The 22-case final gate covers twelve supported and ten legal unsupported
element types with complete observations in both outputs. The two platform
leaves do not earn managed-body generation credit. Preserve the initial
resource-trigger omission, its complete candidate checkpoint and final correction.

The unchanged 1,084-root retry passes Count and next refuses Unsafe.SkipInit in
original Vector<T>.get_Indices. Continue shared intrinsic, storage and view
mechanisms with original loops and full closure; a false hardware flag does not
permit branch deletion. No full Vector/LINQ acceptance or additional campaign014
source count follows. Exact evidence and negative-attempt boundaries are in the
maintained handoff; task state and product authority remain unchanged.

## Profile30 exact SkipInit continuation

The common platform boundary now supplies exact Unsafe.SkipInit<T>(out T),
including its physical AllowByRefLike formal. Original address evaluation and
writable-location requirements remain; the leaf preserves existing referent
contents and borrow identity without a read, write, default, copy or retention.
Its throwing intrinsic placeholder remains provenance, not a generated body.
The ordinary 13-case gate and unchanged affected array/null gate pass; four
canonical controls and three separate Producer permission refusals retain their
own evidence categories in the maintained handoff.

The unchanged 1,084-root retry advances to original Vector<T>.CopyTo calling
Unsafe.WriteUnaligned<Vector<T>>. No later stage or target follows. Continue
shared live byte views and owned storage with original algorithms and full
closure. General Unsafe/Vector behavior and the campaign014 source count remain
unchanged; this adds no product implementation authority.

## Profile31 shared byte codecs and original Vector algorithms

The common platform boundary now supplies exact byref As, ReadUnaligned and
WriteUnaligned over admitted owned storage, plus exact SetElementUnsafe with its
pre-ABI writable requirement. Original Vector constructors, indexing, CopyTo,
Create, WithElement and their full dependencies retain managed bodies. The
16-byte software codec is target policy over the two original UInt64 fields;
physical field offsets remain unspecified. Preserve all 12 supported T domains.

Two ordinary two-DLL gates pass 52 cases and 3389 integers per output; the
maintained handoff separates body generation/invocation, four canonical controls,
five Producer permission refusals, the numeric-NaN Runtime boundary and six
regressions. Final003 Producer results reuse unchanged downstream002 evidence
only after exact-byte comparison and complete pin checking. The whole-root
retry now stops at original generic sizeof in SpanHelpers.Fill<T>; complete
LINQ, general vector arithmetic and the campaign014 source count remain unchanged.

## Profile32 original SizeOf and the next original-body frontier

Retain original Unsafe.SizeOf<T>06008265 as managed sizeof !!0; ret over the
shared finite closed-layout policy. It is generated and invoked rather than
substituted by a Runtime leaf. Preserve exact physical provider, method generic
owner and flags32, original generic call sites, enum storage signatures and
Vector field dependencies. The forty-domain positive gate passes 41 cases and
630 integers per output with 571 original SizeOf invocations. Six further legal
domains remain explicit Runtime size-policy refusals, separately audited.

Accepted32 preserves 142 source/tool files identical to deployed002 and 21
explicit evidence pins. Four canonical controls and three affected regressions
retain their separate counts. The unchanged 1,084-root whole retry stops at
BitCast0600826e after reaching SpanHelpers.Fill IL83; its original body is a real
66-byte managed fallback, still unsupported. Continue shared type/layout
mechanisms without replacing its algorithm or pruning source branches. No
complete LINQ publication, campaign014 source-count increase or product task
authorization follows. The maintained handoff records recovery and exact pins.

## Profile33 portable original bodies through one classifier

SizeOf and BitCast use two exact physical entries in one shared managed-body
classification mechanism, independently rebuilt by Verifier. Preserve original
IL rather than implementing another BCL algorithm in Runtime or handwritten
lowering. Unsafe throwing/recursive placeholders and native-pointer operations
remain outside this admission. The original BitCast body actually runs 357 times
in 84 closed pairs per output; no Runtime BitCast leaf exists.

The ordinary two-DLL gate passes 91 cases / 6,516 integers, four rehashed
controls reject and the affected 41-case SizeOf gate passes on the same
Profile33 tools. Keep 116 generated / 25 invoked methods and 91 uninvoked
closure bodies distinct. The one full-root retry stops at actual Vector128
signature layout after 30.058 seconds, with no later stage, complete LINQ
publication or new eligible source count. Continue the common fixed-vector
family, not a per-helper campaign. A separate eleven-scenario Runtime boundary
retains exact codec/NaN/size refusals with complete state observations; the host
correction resumes only JS on the original admitted publication. Accepted33
freezes the same 144 deployed files and 29 evidence pins with those explicit
refusals. The saved 3.52 archive predates this implementation; the graph and
packets bind the published Design revision in the handoff.

## Profile34 common vector family integration

Handle four fixed-vector families and the existing Numerics family through one
physical-certificate/recursive-dependency mechanism. Preserve original Count,
IsSupported, Vec64 hardware false, Create, public element/part access and AsVector
algorithms. Exact storage/capability definitions use the shared low-level
platform roles with independently verified PE identity and metadata.

The five-root ordinary two-DLL gate passes 137 cases / 12,771 integers per
output, with 178 generated / 94 invoked methods in 706 contexts. The 72 selected
CoreLib definitions split into 55 original managed bodies and 17 platform
declarations. The whole publication keeps 35 leaves distinct from managed-body
credit, and 84 managed bodies remain uninvoked. Four canonical controls, five
ordinary permission refusals and 168 affected positive cases pass. Both Runtime boundaries pass, while whole34 preserves all original roots
and stops at Fill IL469 -> AddByteOffset<Byte>(Byte&,UIntPtr), with no later
stage. Independent boundary auditing passes; accepted34 freezes the same 145 deployed
files and 52 evidence pins. No new
source-count union or product authorization is recorded.

## Profile36 original readonly data and managed algorithms

Carry public C03 0.3 and the exact RVA data contract through the same retained
compiler and shared Runtime. Prove the original CreateSpan pattern and preserve
the original managed ReadOnlySpan constructor, getters and consuming algorithms.
The low-level projection supplies only a readonly module-lived typed reference
and independently derived count; it is not a HashHelpers/table/Int32-specific
registration. CreateSpan/GetSpanDataFrom projection receives no managed-body
execution credit. Keep existing AddByteOffset and original Fill obligations.

Preserve real field/blob metadata, complete readonly PE bytes and exact scoped
module/field identity. An explicit Ref ABI witness must not grant writes or an
ordinary blob value. Equal bytes from the CoreLib and source getters remain two
physical regions. The finite original getter gate adds one source MethodDef
invoked; it does not establish GetPrime, IsPrime, HashSet or complete LINQ behavior.
The Profile36 complete-root request stopped at original Math.Sqrt 06000596's
InternalCall boundary; the RVA gate alone did not accept its numerical/platform
contract. Profile37 below advances that boundary while retaining the algorithms.
Product authority and ownership are unchanged.

## Profile37 exact scalar routing and original prime execution

Route only the independently matched physical CoreLib Sqrt 06000596 through
scalar.sqrt-f64/version 1/ABI 0.3. Retain its original execution metadata and common
platform effects, and keep ordinary names or different-module methods on the
managed path. The two-case name-lookalike gate has two own managed Sqrt calls and
zero scalar-role calls; MathF.Sqrt remains a separate Producer refusal.

The six-root original prime gate has 182 providers and zero families, 58 cases,
342 Int32 observations and four ArgumentExceptions per output. It generates 16,
invokes 15 managed definitions in 15 contexts, and generates/invokes four original
source-component definitions. Per provider, getter/GetPrime/IsPrime counts are
14/14/25; the shared Sqrt has 44 Runtime calls and zero managed-body calls. Preserve
two distinct 288-byte RVA regions, all original branches and actual source/facade
resolution. These finite results add no whole-LINQ source-count union.

The unchanged 1,084-root/184-PE/five-family request now stops at the pointer field
reached by Array.Clone -> Object.MemberwiseClone -> ObjectHandleOnStack.Create.
Investigate general object cloning/platform storage using the established Design
shared-algorithm/JS-platform split. Exact JS implementations may replace
CoreCLR-specific internals; porting native pointer, MethodTable or GC machinery
is not required before choosing that boundary. Preserve shared collection/LINQ
algorithms and exact physical contracts; do not replace HashSet algorithms or
admit arbitrary pointer storage. The complete request has no downstream acceptance.

## Profile38 exact cloning boundary and complete closure accounting

Bind only original CoreLib Object.MemberwiseClone 06000633 to
object.memberwise-clone/version 1/ABI 0.3. Preserve its real ManagedIl/FlagsNone,
FamilyOrAssembly header and full physical proof, while its CoreCLR-specific body
receives no managed execution credit. Keep original Array.Clone/Delegate.Clone
and collection callers as ordinary managed bodies. A name match, copied algorithm
or high-level HashSet/LINQ clone route cannot substitute for exact identity.

Require complete object/base field plans, actual array descriptors and typed box
cells; reject opaque sidecars before ordinary object fallback. Keep both caller
NRE dependencies and conservative effects. The finite main gate is 20/244 per
output with 56/55/60 generated/invoked/contexts, 19 Runtime clone calls and 13
original Array.Clone calls. The separate three-interface supplement is 3/31.
The initial 1,084-root/184-PE/five-family diagnostic names constrained boxing
fallback in original String.FormatHelper; its actual ValueStringBuilder receiver
has an original Object.ToString override. Investigate common constrained Object-slot
dispatch without assuming that this call requires boxing. Preserve the complete
request; these finite results do not establish whole-LINQ acceptance.

## Profile39 concrete own Object-slot reuse and complete source accounting

Apply one common constrained dispatch rule to the exact original Object.ToString
slot, with separately proved concrete ordinary/ref-struct receiver representation
and its own original managed override. This adds no platform string service,
ValueStringBuilder-specific algorithm or high-level formatting replacement.
Keep original managed callers, conservative complete body closure and all physical
providers. A slot-only Object declaration has no generated or invoked body credit.

Accepted39's ordinary fixture passes 9 cases/65 Int32 observations per output,
37 generated/invoked managed definitions and 37 contexts, with zero base-slot calls.
The unchanged 1,084-root/184-PE/five-family request now stops in original
String.FormatHelper IL17 localloc after 29.334 seconds; its 903 pins are unchanged.
It has no accepted combined publication or downstream execution. Keep the prior
partitioned 1,078 eligible source/generated methods and six adapters separate.
Common stack storage, original Span construction and formatting callback closure
remain next research, preserving complete algorithms and error paths.

## Profile40 common frame storage with original algorithm closure

Keep the one shared Runtime, existing C03 0.3 intrinsic and original managed Span
ref constructors. Frame storage adds private byte masks, true-owner lifetime and
explicit budgets while preserving byte codecs, scalar limitations, readonly/borrow
permissions and original algorithm/exceptional branches. The finite rule replaces
only the proved pointer-construction projection; both original pointer constructor
bodies have zero generated/call credit. Original ref-constructor calls are observed
separately from the 23 dynamic allocations per output.

Accepted40 includes 157 implementation/tool files, sixteen unchanged declarations
and 41 evidence pins. Actual build001 is reused by runner-only source002/deployed002
with zero additional compiler executions. The full request now refuses the void*
_ptr field of ref-like QCallTypeHandle through the original RuntimeTypeHandle factory.
Study a shared exact closed-type mechanism without substituting the high-level
comparer, dropping providers or claiming complete formatting/combined BCL execution.
