# JS-MEMORY-SPANS — implement spans, inline storage and typed memory arenas

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Implement the proposed 0.4.0 declaration contracts from Design `becba34ecf8c7d369d65f2c0dcfabca9a819fc22`.
`public-contracts-core.md`, `public-contracts-backend.md`,
`compiler-frontend.md`, `language-implementation.md`, `runtime-semantics.md`
and `language-validation-round2.md` define the shared data and experimental limits.
Contracts: JS-C01, JS-C03, JS-C05, JS-C13. Linux is the only build-host scope.

Start dependency: **JS-FOUNDATION**. Foundation seeds the actual declaration
assembly, project registrations and fixture protocols; it implements no domain
algorithm. Work may begin using those real interfaces and independently verified
frozen inputs. No duplicate BoundModule/TypeId/runtime ABI is permitted.
Acceptance dependencies: **JS-LOCATIONS, JS-TYPE-DISPATCH, JS-NUMERICS, JS-VALIDATION**. Acceptance consumes their actual
modules. A mock run cannot establish generated C# language coverage.

JS-LOCATIONS owns generic value copying/boxing/location capture. This packet owns
contiguous storage/layout/slices and consumes those location identities. BCL
encoding/regex/collections consume this one memory contract, with no private Span
reimplementation.

## Exclusive files

- `src/JavaScript/Korda.JavaScript.Lowering/Memory/**`
- `packages/javascript/runtime/memory/**`
- `tests/JavaScript/MemorySpans/**`
- `tests/JavaScript/Conformance/Fixtures/memory-spans/**`

The shared contract declaration files retain their separately named original
owners. This packet does not edit project/solution registration, another domain's
algorithms, graph, conformance runner or registry. JS-INTEGRATION owns final joins.

## Mature source and adaptation

Runtime deae2e32 Span.cs, ReadOnlySpan.cs, MemoryMarshal.cs, Unsafe.cs and
Array.CoreCLR.cs supply constructor/bounds/copy/array rules; Roslyn1324e1d3
InlineArray and CollectionBuilder emitted helpers are real import inputs. DS-31
covers portable unsafe execution alternatives. Preserve exact UTF-16 and primitive
layout rather than using JS Number as all memory representations.

## Concrete algorithm and handoff

1. Represent span as copied value descriptor (typed base location,length), not a
   copied array. Array, inline-array and arena bases retain owner/path identity.
   Default/empty spans have null pinnable refs; a single-byref constructor length
   is one. Slice validates range and then offsets the same base.
2. InlineArray uses metadata element count and actual element type. Copy its value
   slots recursively while retaining reference fields. Unsafe.As from inline
   storage yields the first typed location; offset only contiguous storage.
3. Implement primitive byte arenas with target byte order and exact widths from
   TargetProfileDefinition. Reinterpret through typed bits, not numeric casts.
   Validate alignment/lifetime/layout or emit explicit diagnosed unsupported shape
   while the remaining implementation stays in scope. Pointers never pretend to
   be a host process address; native function pointers use a declared function table.
4. Preserve readonly/volatile/unaligned prefixes and ref escape lifetime metadata.
   A writable vector location requires the actual element type. Managed internal
   inline slots may have a separate known type from a host array property; do not
   discard that type when using the shared array store helper.
5. Rectangular arrays retain rank,lengths,lower bounds and row-major strides. Get,
   Set,Address,Length and dimension errors are separate from vector operations.
   FieldRvaData uses immutable bytes/hash and decodes char/numeric widths exactly.
6. Integrate managed memory/ReadOnlyMemory/MemoryManager leases with explicit owner
   retention and release. Stack arena storage cannot survive a prohibited escape;
   pooled memory cannot be reused while a retained view is live. SharedArrayBuffer
   and Atomics are a separately enabled host profile with explicit memory-order
   and alignment tests, not an inference from single-agent success.

## Required positive, negative and combination fixtures

| Input / operation | Required result / observation |
| --- | --- |
| Copy InlineArray[3] then mutate copy | Original3, copy9, final original4 |
| Span slice/ref writes over array and single byref | Shared storage mutation, exact length/bounds |
| Unsafe.AreSame on same/different locals/fields/elements | true,false for each independent location pair |
| Unsafe.As<int,float> then write2f | Original integer bits1073741824, no numeric conversion |
| String[] exposed as writable Object Span/ref | ArrayTypeMismatchException |
| int[2,3] ref traversal, Char RVA lone surrogate | Correct row-major addresses; char units65,233,55296 |
| Escape stack ref across forbidden await or use released owner | Roslyn/verifier diagnostic or declared lifetime guard, never silently dangling |

Each generated case records original source, .NET control, compiler/profile/body
hashes, canonical IR verification, emitted output and actual runtime/provider
closure. Preserve failure observations before repair. Record method/member IDs
and scenario IDs separately from input permutations, variants and assertion count.
The component lane may validate an owned artifact; only the generated lane may
claim C# -> IR -> JS behavior. Negative input must produce a structured diagnostic
at the responsible boundary, not an unexpected host exception.

Future commands:

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/MemorySpans/MemorySpans.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite memory-spans --configuration Release --require-generated
```

These are implementation acceptance commands, not a claim the product projects
already exist. Use the named pinned upstream tests and add the adversarial
combinations below; do not substitute only the research happy-path examples.

## Costs and completion gate

Span copies are fixed-size descriptors; inline-array copy cost is element-count
linear. Allocations and retained owners are measured. Arena limits are explicit
profile/host constraints. Test primitive aliasing and lifetime independently from
pointer arithmetic; do not count unsafe parse success as executed memory support.

Completion requires source/license mapping, exact implemented symbols/shapes,
actual command results, unresolved branch/member inventory and independent peer
review. Research experiments do not authorize product implementation. Any real
platform constraint requires a precise failing operation plus tested alternate
routes; difficulty is not evidence of impossibility.


## Round-three exact Empty accessor evidence

Design R3-L11 records the real Encoder dependency failure at
ReadOnlySpan<T>.Empty and the shared repair for both Span<T> and ReadOnlySpan<T>.
The exact accessor returns the default descriptor of its declared closed type.
Six separate source inputs (Int32, String and a source struct for both families)
exercise length, emptiness, null reference, zero slice, ToArray and invalid index
through two methods/130 imported nodes. Both generated variants match .NET with
zero EH frames. The BCL lane retains its original 48 accessor failures and its
separate 1,124-input rerun; its other binding repairs are not attributed here.
This does not discharge the packet's general memory/lifetime requirements.

## R3-L18 live byte-view algorithm and acceptance

Use one storage identity with byte offset and access type for primitive managed
arrays, scalar locations and raw arenas. Array element width describes physical
storage; the current indirect operation describes read/write width. Preserve live
aliases when a Char array is read as UInt32 or an Int32/Double slot is viewed as
bytes. Partial writes update the affected original cells. Ordinary writes made
after view creation must remain visible. No persistent snapshot buffer or numeric
cast may replace reinterpretation.

Reference formation must not read storage. Preserve null and one-past references
through Unsafe.As/AsRef and compare their storage identities without loading.
Handle both `p + n` and `n + p`; same-storage subtraction yields a byte difference
before element-size division. Keep same-storage order separate from opaque
physical-address ordering. The exact byref ReadUnaligned<T>(Byte&) intrinsic
uses this same typed load; its void-pointer overload requires its own admission.

| Required control | Observation |
| --- | --- |
| Original String/Marvin hash bodies over UTF-16/byte inputs | All 124 original inputs, including 102 retained initial differences, equal actual .NET results |
| Mixed-width Char/Byte/Int32/Double views and unaligned writes | Original storage and all existing aliases reflect the exact bytes |
| Scalar/array/Span views followed by ordinary writes | Read current values; retain signed-zero and signaling-NaN bits where no arithmetic consumes them |
| Null and one-past Unsafe.As, same-storage pointers and reversed addition | Form aliases without reading; original sixteen independent failures match .NET after repair |
| Original memory, span bounds and pinning/zero-clear corpus | Preserve all 131 inputs and exact original PE bytes |

The reviewed private candidate has 359 input executions per output and nineteen
fresh same-PE publications. Its checkpoint SHA-256 is
0b43aef84f1eb66bfc926dadc7cf09e96df90116589f178a89e6bc6023c037b2;
independent review is
68618496f9576ba72c79bfcf3a64d44a4c7a864c95ff8d91cd5abc645f1b2918.
The reviewer executed the first 212 inputs and both versions of the sixteen
extra controls, then checked every final observation, frame record and gate.
General aggregate layout, noncanonical managed Boolean bytes, physical-address
interop and allocation budgets remain in scope. This private evidence requires
controlled shared composition; it does not change task status or authorization.

The separate research composition is now complete for the affected corpus:
Design language-validation-round3 §29 records fresh import/emission and actual
native/dual-JS execution of 63 publications / 8,547 executions per output on the
reviewed combined core. Its source/record/replay review scopes are explicit;
original private publications retain their identities. Future product integration
and any subsequent changed core still require their affected acceptance gates.

## Physical size and demand-driven generic placement

Implement Design `language-implementation.md` §20 and
`language-validation-round3.md` §30 together with the metadata and type-dispatch
owners. Physical storage size, native alignment and hash-packing contribution
are separate facts. The independently reviewed physical-size v2 repair is
`64ea6eb26af4303e156a0288fe341c909396bce488bcfde0791c628f9fcbddab`.
Its two corrected lookups and the later open-template factory are distinct
changes; factory execution requires its own native/generated and independent
acceptance evidence. Neither result changes the task's implementation authority.

### Size and storage classification

Use explicit primitive widths and the declared Linux x64 reference/pointer slot
width of eight. A reference slot's width is not the referenced allocation size.
For an admitted value type, use the complete positive physical size supplied by
the shared layout resolver. Do not substitute declaredFieldSize,
declaredStorageSize, a sum of visible fields or the nested-value hash contribution
one. Reject an unknown or invalid required size with its exact type identity;
byref-like values remain a separately admitted profile.

Use Map or an equivalent explicit own-key store in both the physical primitive
size table and the memory primitive-specification table. Correcting only sizeof
leaves a second error if memory classification treats an inherited property as a
primitive DataView specification. The v2 correction preserves all fifteen scalar
size entries and fourteen memory-specification entries; it changes no entry's
width or existing storage algorithm. Legal global types named toString,
constructor and __proto__ must follow their actual structured-value path.

Structured array byte offsets use the existing element-index route, dividing by
the actual element sizeof and checking alignment. Preserve typed field access and
array-store checks after selecting the element. This rule does not admit arbitrary
byte reads/writes over structured values or invent a DataView layout for them.
Keep the prior live primitive-byte-view contract and typed location identity.

### Placement from owned open metadata

An exact closed native row has priority. If present but invalid, it must fail at
the responsible integrity/physical-size boundary; do not silently replace it with
a template. For an otherwise unknown closed reference-free Sequential generic
value, consume the owned TypeDef template and separately measured native child
alignment from JS-METADATA-REFLECTION. The initial factory profile does not derive
Auto, open Explicit, reference-containing or byref-like layouts.

1. Validate scoped definition/arity, complete substitution, instance field
   key/name/type and original ordering. Require strictly increasing FieldDef
   tokens in `0x04000001..0x04ffffff`, with no zero RID or other metadata table.
   Sequential template offsets must be null. Validate true Object virtual slots
   and InlineArray metadata without invoking those methods.
2. Resolve every child's actual physical size and alignment. Primitive/enum
   widths use their real representation; exact closed value children require
   their independent native alignment row. A parent's Pack limits field
   alignment, not the child's size. Preserve raw Pack=0 in metadata and apply
   pinned DEFAULT_PACKING_SIZE=64 during placement; other admitted Pack values
   are powers of two through 128.
3. In metadata order, align the running offset to min(child alignment, effective
   Pack), place the full child extent, and retain the maximum admitted field
   alignment. Check every aligned offset, extent and sum against UInt32 layout
   arithmetic and the pinned CLR FieldDesc offset limit where applicable. Do not
   reorder fields or derive alignment from the child's total size.
4. With nonzero metadata Size, use max(Size, field end) without an additional
   tail-alignment round. With zero Size, align the final field end to the aggregate
   alignment. Floor the completed extent at one; preserve a larger nonzero
   metadata Size even for an empty value. An admitted InlineArray has one real
   field and its declared positive length multiplies the completed base extent,
   with overflow and field-descriptor-limit checks.
5. Record physical size, alignment, field offsets and full field extents. Keep the
   storage sum and hash-packing sum separate: an ordinary nested value contributes
   one to the pinned hash-packing test while occupying its full physical extent.
   InlineArray's source-defined hash/Equals refusal remains independent of a
   successfully computed physical size.
6. Use the shared scoped resolver/cache, not a memory-specific duplicate layout
   algorithm. Invoke no user constructor, initializer, Equals or hash callback to
   measure storage. Publish a derived row only after complete validation, clear
   its active marker on failure, and expose copied diagnostic snapshots. A failed
   parent has no partial row; already completed child rows may remain valid.

| Required control | Exact discriminator |
|---|---|
| Original sixteen physical requests | Primitive widths, nested/packed/explicit/empty/InlineArray/nullable/enum/reference storage, pointer strides and initialization counters retain all original results |
| Three prototype-like global names × four operations | Actual C# direct sizeof, Pack=1 envelope, managed-array second-element field access and stackalloc pointer stride; all twelve native/generated records agree |
| Same PE under old, runtime-only and two-lookup corrections | Preserve nine, three and zero differences per output respectively; the three intermediate array failures are real System.IndexOutOfRangeException observations |
| Six transport negatives through real callers | Exact KJS.PhysicalLayout refusal with target type key and zero frames; these mutated metadata controls are not six new native C# semantics |
| Nonaligned metadata Size and independent alignment | Size=5/7 children and a closed Explicit Size=13, alignment8 child retain native placement; field-sum or sizeof-as-alignment guesses fail these controls |
| New closed Sequential, Pack=1 and generic InlineArray values | Compare actual native size/alignment/field extents with derived rows, including nested owner parameters and checked extent arithmetic |
| Malformed FieldDef RID/table/order, valid token + 2^32, Pack/Size or missing child alignment | Deterministic integrity/profile refusal without a partial parent cache row; valid token endpoints remain admitted only with matching metadata |
| Size-before-hash, hash-before-size and repeated failing InlineArray calls | Physical cache use does not create a successful hash/Equals cache entry or suppress subsequent source-defined failures |
| Unknown, byref-like, reference-containing and open Auto/Explicit demand | Use an already admitted exact route or reject the unsupported derivation profile; do not claim universal layout or host coverage |

The physical-v2 reviewer actually repeated the 28 positive requests, both historical
failure stages and six negatives in both outputs, and freshly imported/re-emitted
the two small PE inputs. Its 359-request memory regression was an identity/source/
record audit: the owner freshly executed native .NET and rebound each original
static JS output's single runtime import in memory. No new import/emission of those
nineteen publications or full compiler/source-map publication gate is credited to
that regression. Retain the earlier R3-L18 and shared-composition gates separately.
Future changed storage/layout composition must run its affected controls with the
same PE and complete observations before product acceptance.

## Round-four GC slots, explicit aliases and value copies

Consume the metadata-derived closed geometry in Design
`runtime-layout-round4.md` together with JS-TYPE-DISPATCH. The new evidence is a
layout/storage component checked against actual compiled .NET methods; it is not
generated execution of those C# bodies through the frozen scalar IL compiler.

1. Keep non-reference storage bytes separate from typed strong-reference slots.
   A reference field occupies the profile's pointer-sized slot, not the referent's
   allocation size. Nested values translate their complete size and GC-slot map.
2. Copy value storage and slot containers while preserving the reference objects
   held by those slots. Nested value reads and stores honor CopyRequired;
   locations and unboxed payload refs remain aliases into their actual owner.
   Distinct boxing operations produce distinct identities.
3. Explicit aliases share derived physical slots: assigning Second at the same
   offset as First must update First. A nested reference overlay uses the same
   rule. Independent named-property storage does not implement these aliases.
   Non-reference unions retain actual shared bytes and exact integer bits.
4. Refuse unsupported raw byte views over GC-containing storage. The actual
   MemoryMarshal.AsBytes reference-containing-type refusal is a separate behavior
   from legal typed field access. Do not turn JS references into numeric pointers
   or silently expose zero-filled placeholder bytes as managed reference data.
5. Validate all scoped identities and type/field IDs before publishing a layout.
   Preserve the five observed initial admission failures, fifteen repaired
   refusals and independent review scope. A failed derivation publishes no parent
   row; copied snapshots do not mutate a completed cache entry.

Native direct/nested copies, array load versus element location, independent
boxes, explicit reference/numeric overlays, raw-byte refusal and equal-layout
generic identity supply eight complete component comparisons. Independent review
adds six native shapes and one Boolean-copy behavior. Its Boolean field load
actually returned numeric 1/0 before repair; the final typed load returns
true/false, its typed store admits Boolean values and writes zero/one, and
noncanonical raw Boolean bytes remain explicitly outside the profile. The same
independent PE/native records pass after repair. The component's 15 original and
seven reviewer-added structural refusals depend on trusted PE extraction and do
not authenticate the supplied PE/MVID/Contracts identities themselves.
Integration still
requires real imported IL, canonical Copy/Load/Store/Box operations and the shared
Runtime on the same PE. General raw aggregate memory, byref-like fields, broader
GC layout categories, source maps and other hosts remain separate gates. This
increment does not change planned-candidate status or product authorization.

## Round-four generated typed storage and live locations

Consume Design `runtime-generated-values-round4.md` at the pinned revision. This
increment goes beyond the preceding authored component clients: actual initobj,
field operations, local/argument/return copies and short-lived locations now
materialize public C03 and execute through static JavaScript. The primary six
roots have 120 same-PE comparisons. Two additional source roots and five inputs
observe unread default fields and a previously obtained field location after
whole-local reinitialization; native and both generated variants agree.

Use byte storage and explicit managed-reference slots under the existing type
registry. A copied value duplicates bytes and slot storage while preserving its
referents. A location retains the actual containing local or by-value parameter;
replacing that value must not leave an old field location bound to stale storage.
Nested fields and legal Explicit reference aliases follow the same mechanism.
Canonical Boolean stores write 0/1 and typed loads return Boolean; raw
noncanonical Boolean bytes remain outside this profile.

CopyRequired and CopyExpression must participate in the generated operations,
and the verifier must distinguish values from locations at every consumption
boundary. Retain the independent return/condition/conversion-location failures,
readonly/lifetime failures and the repaired C03 geometry controls. Unsupported
byref signatures or a managed-reference CFG merge are profile gaps, not malformed
CLI. The new reference slots do not expose numeric pointers or raw byte views
over references.

This result does not admit Span/MemoryMarshal, boxing/unboxing, arrays, pointers,
byref-like/inline-array values, EH or async. Their earlier component observations
remain separately scoped. The actual shared Runtime and the current BCL/source/
registration/toolchain affected replays use one frozen recipe; no historical
corpus or BCL row is counted again. Product authorization remains unchanged.


## Round-four generated SZ array storage and element locations

Consume Design `runtime-arrays-round4.md` at the pinned revision. The array route
now composes original managed IL, public C03 and static JavaScript with the
existing typed value storage. Allocate zeroed element bytes and explicit null GC
slots under the exact closed element layout; preserve value copies and referent
identity. Array reference loads retain the same managed array, while value element
loads/stores use CopyRequired and explicit copies. A retained element-field
location follows a whole-element reset instead of holding stale copied storage.

Keep the independently measured instruction timing: stelem null/bounds failures
retain Index and RHS effects (trace 12); value-element ldelema failures occur after
Index but before RHS (trace 1). Negative allocation fails before either (trace 0),
and successful access gives trace 12. Capture IL stack operands before generating
checks and represent address formation explicitly. Rechecking a location later
uses the same captured array/index, not newly evaluated source expressions.

Reference-array stores enforce actual element compatibility after null/bounds
checks. Canonical Boolean field storage remains zero/one with Boolean loads.
NativeUInt length and explicit CLI integer conversions stay typed. Record the
bounded allocation extent as a target-profile limit; these finite observations
do not prove general host allocation or out-of-memory parity.

The twenty-root original array preparation and additional array/address/String
fixtures use unchanged public contracts and the single Runtime registry. Their
current affected value, numeric, BCL, source and toolchain replays do not rerun
historical collections or layout counts. Reference-element ldelema/readonly.,
Span/MemoryMarshal, raw reference byte views, multidimensional arrays, pointers,
byref-like values and managed-reference CFG/call/return ABI still need separate
actual generated acceptance. Product authorization remains unchanged.

## Round-four class fields composed with existing value storage

Consume Design `runtime-managed-objects-round4.md` at the pinned revision. Managed
reference classes now store admitted scalar, reference, array and nested value
fields through actual imported constructors/getters/setters. A class allocation
has one reference identity; a by-value field read, argument, assignment or return
uses the existing typed copy mechanism. Generic T is not erased to Object:
closed scalar/reference instantiations preserve identity while nonprimitive
values copy bytes and reference-slot storage, retaining their referents.

Default every base/derived field once, and keep a field's exact closed declaring
owner in its logical slot identity. Reuse the current type/layout registry and
value storage; do not create a second permanent object-layout registry. This
logical class mechanism does not establish physical CLR object sizes, parent
holes, raw reference-byte views or other target ABIs.

The actual generic Cell cases mutate source and returned copies independently,
retain contained Object references and preserve Boolean field semantics. The
observed 15-versus-9 mask failure was an inference/CFG-spill promotion defect;
repairing it must not change declared Boolean fields to Int32. The constructor
failure sequence also proves that publishing this before a later division error
leaves the earlier readonly field visible and the unwritten field defaulted;
instance failure does not roll back memory or cache a cctor failure.

The independent 179-record legal-PE corpus and original Tuple eight-record
publication are separate from the owner nine-record mechanism and its author
controls. General managed-reference CFG merges, byref parameter/return ABI,
Span/MemoryMarshal, arbitrary constructor control flow, unsafe memory and
interface/virtual dispatch still need their own actual generated acceptance.
No product authorization, status or dependency changes follow from this research.

## Round-four interface views preserve existing managed storage

Consume Design `runtime-managed-interfaces-round4.md` at the pinned revision.
Interface assignment and argument passing retain the original managed object
carrier. Effective dispatch uses the same closed class/base/field registry and
static state as ordinary calls; it does not create interface-specific object
copies or another storage implementation. The two-slot SharedBody positive
actually updates one field through two interface views of one allocation.
The mutable interface-array fixture reloads the current receiver after an
element replacement and selects its different implementation.

Generic interface identity retains complete arguments without erasing them to
Object. A body inherited from `Base<TActual>` receives its own owner context, even
when the actual receiver has a different parameter order. Nested `IApply<Box<T>>`
identity remains structural. This closes a specific dispatch/admission rule;
it does not establish generic value receiver boxing, byref ABI or physical CLR
interface/object layout. Existing CopyRequired and location semantics continue
to govern admitted value fields and arrays.

Argument effects precede an interface null check; a selected body's own error
occurs after its observable body effect. The fixed independent records preserve
these distinctions and exact managed exceptions. Current interface evidence
does not close Span/MemoryMarshal, constrained value calls, managed-reference
CFG merges, byref parameter/return lifetimes, unsafe reference-byte views, EH
or async. Keep those actual generated acceptance gates separate; task identity,
dependencies and product authorization remain unchanged.

## Fourth-round retained-reader native C10 and HTTP evidence

Design `full-stack-retained-http-read-round4.md` records this native input and its concrete generated obligations.
The actual C10 bridge retains Memory<byte> destinations and a ReadOnlyMemory<byte> current window across awaits. Its source performs bounded Slice/CopyTo operations and keeps the unconsumed tail in that same window; each transport-published chunk uses a fresh owned array. This native reference constrains owner identity, offsets, lengths, copying and lifetimes for the shared memory implementation. It does not authorize a private byte/span representation in the client or reader, and it proves no generated span/MemoryManager implementation or GC behavior. The native trace's read capacities and socket fragmentation are observed facts rather than prescribed cross-host block sizes. Supply/lease lifetime remains owned by the actual reader and memory contracts.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Preserve complete physical Memory/ReadOnlyMemory Object/index/length headers.
Copied values share the same exact Byte backing, while default null/zero/zero
and nondefault empty windows remain distinct. Slice validates bounds before
creating a new header over that backing. CopyTo reads the selected source bytes
before writing, so forward and backward overlap, untouched bytes and later
reads of retained slices agree with the original reference.

The original managed body selects count/prefix/remainder and performs the
field assignment. The host storage adapter must not choose the Read result or
update stream state. The finite branded backing is not general array IR,
covariance, Span lifetime, Unsafe, MemoryManager, pooled retention, native or
pinned storage. Preserve exact ArgumentException/ArgumentOutOfRangeException
contracts, but positive component rows do not supply new invalid-range coverage.
Use complete backing/window snapshots rather than only returned counts.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

The original Read body still derives the prefix length from actual Int32 Min
arguments and result, then slices/copies and retains its actual remainder. The
necessary affected matrix must preserve both overlap directions, exact shared
backing, unchanged and changed byte windows, partial reads and repeated EOF using
the existing fourteen definitions. No host read-length calculation or prefilled
expected bytes may replace the actual body. Memory helper and backing code is
unchanged; this step adds no general Span/array/MemoryManager capability or
independent invalid-range coverage.

Mandatory next batch obligation:

Group memory/array/span/backing/overlap failures as shared typed-storage
mechanisms. Reuse applicable official/differential cases at batch scale and extend
every eligible member after a general fix. Preserve exact windows and aliases;
inventory rows or helpers are not compiled-body credit.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Treat managed addresses, byref-like values, pointer operations, volatile prefixes, memory ordering and lifetime requirements as separate shared mechanisms with explicit target assumptions. In particular, original barrier self-calls and GC.KeepAlive's apparent empty IL do not supply their CLR contracts by themselves. They remain behavior-blocked until the required runtime/host semantics and independent tests exist. Do not open these families by removing an unsupported-operation guard. The two logical default-value observations introduce no general Span, native-memory, concurrent ordering or GC-liveness acceptance.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Profile27 next shared sizeof boundary

The current unified-source retry stops at SIZEOF_SCALAR_PROFILE in original
Vector<T>.get_Count0600abc9 IL5, reached from source ToArray/FillIncrementing.
The existing typed scalar this and scalar/native sizeof contracts do not define
arbitrary vector storage or physical struct hashing. Recover the exact original
sizeof operand and select an explicit target vector representation/size contract,
including supported element types, initialization and scalar-fallback behavior.
Coordinate that contract with the importer, independent Verifier, numerics and
Runtime owners; a private copy of vector layout rules is not another authority.

Require an ordinary positive corpus and a few decisive metadata/representation
negative controls before retrying the unchanged 1,084 roots. Keep full source
branches and dependency candidates; do not prune a path because its hardware
acceleration condition is expected to be false. Existing Span, InlineArray,
scalar receiver, raw-field and ref-like boundaries retain their exact evidence;
this new first refusal establishes no hardware SIMD execution or general layout
acceptance.

## Profile28 retained vector boundary

The latest unchanged-root attempt still refuses original Vector<T>.get_Count
sizeof at MethodDef0600abc9 IL5 after the bounded initialization integration.
Keep the physical operand and full original source closure as the authority for
the next vector-size/representation decision. Owned scalar static fields and
original cctors do not grant instance storage layout, arbitrary sizeof, SIMD
hardware capability or default-value physical hashing.

Coordinate the ordinary vector/scalar positive gate and independent metadata/
representation controls with the importer, Verifier, numerics and Runtime.
Static-field address formation must also preserve the now-proven initialization
timing before exposing a managed location. Existing Span/InlineArray proofs retain
their original scope; no source root is removed and no new combined-publication
or execution result is claimed.

## Profile29 size without implicit storage admission

The admitted Count leaf supplies the explicit 16-byte software-vector policy and
exact twelve-element domain. It does not grant raw vector/struct layout,
unrestricted reinterpretation, hardware SIMD or a new Span representation.
The complete unchanged-root closure now reaches Unsafe.SkipInit from original
Vector<T>.get_Indices and stops at BORROW_INTRINSIC_BOUNDARY, with no later stage
or target execution.

Continue an exact intrinsic no-write/out contract that preserves an existing
location's contents, followed by owned vector storage and bounded typed views
needed by the original software loop. SkipInit's physical newobj/throw body is
an intrinsic placeholder, not an executable no-op implementation. A false
hardware flag cannot justify pruning source branches. Keep read/write effects,
borrow provenance, copy isolation and supported element/width checks explicit;
existing Span and InlineArray evidence retains its original bounded scope.

## Profile30 no-write state and writable permissions

Exact SkipInit preserves initialized scalar/reference/struct cells and embedded
Span borrows through ordinary generic wrappers. It does not read, zero, copy,
write, escape or retain the referent. Valid typed-null and existing one-past
locations pass without dereference; existing origin, type, lifetime and writable
Out checks remain mandatory. Main observations preserve caller-owned returned
references and array-backed Span aliases after the callee frame has ended.

RequiredWrites/RequiresWritable is a permission precondition, while Writes is a
state delta. Two readonly-Out inputs and a third readonly AsRef-to-Ref wrapper
input refuse at Producer; the latter specifically observes summary propagation
without any actual store. This accepts no privilege increase, unspecified
uninitialized contents, arbitrary pointer arithmetic or physical vector layout.
The next WriteUnaligned<Vector<T>> storage/view contract remains unimplemented.

## Profile31 owned scalar and Vector byte storage

The shared live-byte mechanism supports the 12 Vector scalar codec domains plus
Char for scalar storage, with exact software Vector16 value storage. Preserve
current cell contents under ordinary writes, parent replacement and partial
unaligned transfers; copied values and boxes retain their independent storage.
Raw Single/Double carriers preserve known bits while ordinary finite numeric
writes remain visible to prior views. Boolean and GC-reference byte codecs,
arbitrary struct layout and pointer overloads remain excluded.

The numeric-NaN boundary separately proves refusal before partial cross-cell
commit and successful complete-cell replacement without reading an unknown old
payload. It has zero CLR NaN-payload oracle credit. Original Span/Vector loops
remain imported, including unexecuted branches. The unchanged whole-root retry
reaches SpanHelpers.Fill<T>'s generic sizeof; extend the shared generic size and
storage contract as the next research item, without treating bounded Vector
storage as general sizeof(T) or full Vector arithmetic acceptance.

## Profile32 physical size versus storage-codec authority

Use the common finite size policy for fourteen scalars, actual enum underlying
widths, eight-byte reference/native-integer slots and exact sixteen-byte software
Vector<T> across all twelve supported scalar T domains. Derive enum width from
its original value__ Signature and retain Vector's original two-field metadata.
A size query does not inspect storage or sum arbitrary fields. Boolean size one,
enum size and reference-slot size grant no new byte codec or address rights.

Ordinary sequential struct, InlineArray, Nullable<int>, ref struct, Vector<bool>
and Vector<char> remain legal generic inputs with explicit Runtime size-domain
refusals. No unknown aggregate layout is silently approximated. The original
managed SizeOf body remains generated and invoked, and affected owned-view,
Vector-query and Vector-storage gates pass 74 cases per output. The unchanged
whole closure reaches original BitCast in SpanHelpers.Fill at IL83. Continue
shared storage/type mechanisms from its real managed body, preserving all source
branches and the current raw floating-bit and readonly/lifetime contracts.

## Profile33 original BitCast over common storage primitives

Retain BitCast's original managed composition of sizeof, value-type guards,
private source address, As and ReadUnaligned. Both generic formals preserve
flags32; supported physical size and a legal generic argument still do not imply
a byte codec. Existing thirteen-scalar and bounded software Vector storage,
readonly origins, active-frame checks, extents and value-copy rules remain the
shared authority. No new Runtime BitCast leaf or pointer domain is added.

The 91-case gate invokes the original body 357 times across 84 pairs per output.
Its real VectorCopy IL101 consumer retains original TypeShape and field
Signature site edges. Whole33 advances to Vector128's physical declared-size
boundary; continue an exact recursive fixed-vector payload/layout family,
separating reference-free storage from lane support and retaining all original
source branches. The new family remains unimplemented. Eleven additional
legal-input scenarios now retain exact Boolean/enum, arithmetic-NaN and
ordinary-size refusals, with original BitCast and storage-leaf invocation order
independently observable. Product task state and authorization remain unchanged.

## Profile34 recursive vector storage through live views

One certified recursive codec covers fixed Vector64/128/256/512 and software
Numerics Vector. Retain the actual UInt64 leaf/half fields, full owner extents,
array offsets computed from the original element width, ordinary writes visible
through existing views and complete-store preparation before mutation. Value
copies, boxing and arrays retain their original storage and identity rules.

Thirty-five storage cases exercise Byte/Double and five legal phantom domains
per family, including local/array/field replacement and cross-DLL copy
independence. A vector's UInt64 payload does not authorize raw scalar Boolean,
enum or arbitrary aggregate codecs. Original managed vector algorithms and
hardware-disabled branches remain present. Four affected positives and five
ordinary readonly permission refusals pass; both Runtime boundaries also execute with explicit versioned outcomes.
The complete root set now stops at original AddByteOffset<Byte>(Byte&,UIntPtr).
Accepted34 freezes the audited deployed revision, and independent primary and
boundary audits pass. Continue common byte-address offsets from the existing
live-location model without weakening the recorded storage limits.

## Profile36 readonly module data and finite typed views

Cache original RVA storage by exact scoped module/field identity, with nominal
closed element descriptors for typed views. Preserve every original byte, including
trailing bytes and a zero-count view's non-null data origin. Derive Length by
floor(byteCount/elementWidth), retain natural alignment and full formation/access
bounds, and invoke the original managed ReadOnlySpan(ref T,int) constructor.
Do not merge regions by content hash or construct an ordinary blob runtime value.

Use a distinct readonly RVA codec for admitted scalar/native64/RawFloat and
nominal integral-enum data. Enforce canonical Boolean and existing NaN/representation
limits; this grants no ordinary Boolean/enum raw codec, mutable data, arbitrary
aggregate/reference layout or cross-field movement. Ref ABI bindability does not
grant writes. Original getter evidence retains two separate 288-byte regions with
complete Length/Item observations. Seven separate Runtime probes establish exact
formation/access/layout refusals and complete following state, without CLR execution.
Preserve existing owned byte-offset and certified-vector storage behavior,
including live replacement, complete-width checks and all-cell write preflight
before any permitted mutation of ordinary writable storage.

## Profile40 finite scalar frame storage and original Span construction

Prove the closed scalar width and exact positive byte-size/count product against
original physical IL. Consume the existing frame-storage-reference intrinsic and
invoke original Span(ref T,int) or ReadOnlySpan(ref T,int); preserve original count,
extent, slice behavior, readonly permissions and actual allocating-frame lifetime.
The original pointer constructors have no imported/generated body or call credit.
This does not admit dynamic allocation size, arbitrary pointer storage or an
aggregate codec beyond the already admitted scalar/storage domains.

Fourteen positive cases / 64 values per output retain 22 physical sites and 23
dynamic allocations / 146 bytes. Original ref constructors execute 25 and three
times, including ordinary slicing; these are not allocation counts. Separate
unknown and partial-byte guards preserve initialization masks and reject before
observation. Limits are 16 MiB per region, 64 MiB shared live bytes and 65,536 active
regions, stated as profile budgets rather than CLR exception equivalence.
