# JS-LOCATIONS — implement value copies, typed locations and aliases

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C03 0.3.0 and JS-C05 0.2.0 from Design `becba34ecf8c7d369d65f2c0dcfabca9a819fc22`,
`runtime-semantics.md`, `compiler-ir.md`, `csharp-target-profile.md` and
`language-coverage.md` F03/F06/F20. Preserve C# copies, boxing, ref lifetimes and
single evaluation; stable unsafe code has an arena-backed implementation track.

Start after JS-FOUNDATION using frozen type-descriptor/IR fixtures. Acceptance
requires JS-FRONTEND, JS-DECLARATIONS, JS-IR and JS-VALIDATION. JS-ASYNC consumes
the lifetime/copy contract without taking ownership of it. Integration tests must
later verify refs and copies across actual generated calls/suspensions.

## Ownership and source basis

| Owned path | Work |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.Lowering/Values/` | Copy, nullable, boxing/unboxing and defensive receiver copies |
| `src/JavaScript/Korda.JavaScript.Lowering/Locations/` | Location capture, ref/out/in, alias and evaluation-order lowering |
| `packages/javascript/runtime/values/`, `packages/javascript/runtime/locations/` | Typed boxes/cells and managed-reference lifetime checks |
| `tests/JavaScript/Locations/`, `tests/JavaScript/Conformance/Fixtures/locations/` | Generated value/ref/layout fixtures and negative lifetime cases |

Use Roslyn source `1324e1d34a0490454837a22370e75bbaeecffb87`, DS-06
TransformCompoundAssignmentLHS/instance compound operator, DS-07 object/with
creation, DS-09 foreach; Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`,
Nullable.cs and EqualityComparer source. Normative pointer/layout/ref rules are
DN-S unsafe-code/conversions/variables and the accepted ref-safety specs. Public
Operation.None recovery is owned by JS-FRONTEND, not duplicated here.

## Ordered algorithms

1. Make each assignable storage explicit: local/capture cell, field, constructed
   static field, array/span element, ref dereference or arena slot. Capture
   receiver/index expressions once in source order before load/store/ref passing.
2. Insert CopyValue at by-value boundaries and defensive readonly receivers.
   Recursively copy value fields, retain reference fields, and resolve generic
   copy behavior through descriptors. Escape/alias analysis may later remove a
   copy; default object reuse or recursive deep clone is invalid.
3. Box a copied value into a distinct typed object; exact unbox/type checks follow
   the requested operation. Nullable absent boxes to null and present boxes T.
   Use an explicit presence representation when a nullable sentinel can collide.
4. Preserve ref aliases across arguments/returns/reassignment, readonly rights,
   out initialization, scoped lifetime and ref fields. Property access is a call
   unless the bound accessor returns a reference. Lower compound assignments with
   the selected getter/operator/conversion/setter sequence.
5. Consume JS-MEMORY-SPANS typed span/array/arena locations through the same
   owner/path/type/ref-rights contract. The memory owner implements contiguous
   layout, inline-array slots, bounds and pointer offsets; this packet must not
   introduce a second span descriptor or reinterpret arbitrary JS fields as bytes.
6. TypedReference combines a managed location with its exact descriptor. Native
   pointer/function-table operations use the memory owner's typed representation.
   Preserve readonly/lifetime information through calls, stores and canonical IR.
7. Implement single-agent object lock ownership/reentrancy through explicit
   location/synchronization helpers, consumed by exception-safe lock lowering.
   Shared-buffer numeric atomics remain JS-MEMORY-SPANS algorithms under a declared
   host profile. Neither proves that worker agents share arbitrary JS identities.

## Acceptance and cost limits

| Fixture | Required outcome |
| --- | --- |
| `struct S{public int X; public List<int> L;}`; copy, change X, append L | Original X unchanged; both observe the append |
| `object a=42,b=42;` | ReferenceEquals false; Equals true; wrong-type unbox throws |
| `int? n=null,z=0; object? a=n,b=z;` | a null, b an Int32 box |
| `Alias(ref x,ref x)` sets first to 2 then adds 3 via second | x = 5 |
| `a[Next()] += F()` with trace | Next executes once; receiver/index/getter/operator/setter order matches .NET |
| `in S` calls a mutating instance member | Defensive copy prevents mutation of readonly original |
| Span slice writes and `ref foreach` | Original backing storage changes; out-of-range access throws |
| `int* p=stackalloc int[2]; p[0]=7; return *(p+0);` | Arena-backed result 7, no native process address assumption |
| Ref escapes local or survives a forbidden await | Original Roslyn lifetime diagnostic; transformation cannot weaken it |
| Native calling convention/address without adapter | Source diagnostic names exact ABI/capability; no generic ban on unsafe syntax |

Future commands: `dotnet test tests/JavaScript/Locations/Locations.Tests.csproj -c
Release --disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs
--suite locations --configuration Release --require-generated`; the suite
on Node and browser, plus worker atomic cases where enabled. Adapt relevant
CodeGenStructsAndEnum, compound-assignment, ref-safety and span tests by exact test
method/source pin with IL-only assertions replaced by behavior oracles.

No allocation for an ordinary nonescaping scalar location. At most one shared cell
per escaping storage activation, not per ref argument. Copy cost is proportional
to the value layout and never to referenced graph size. Slice indexing/alias
loads are O(1); debug lifetime checks can be removed only after proof. Arena
allocation/release counters must balance on normal, return and exception exits.
Helper reachability tests ensure an Int32-only program does not retain memory,
boxing or span modules.

## Result and review

Record actual generated fixtures, lifetime/alias counterexamples, source ports and
host-specific boundaries. SV-04 currently proves only manually lowered minimal
cases. The coordinator owns Plan registration/graph and shared project files.

## Round-two algorithm ownership split

JS-MEMORY-SPANS uniquely owns `Lowering/Memory/` and runtime memory arenas,
Span/InlineArray/rectangular-array/layout primitives. The detailed memory acceptance
obligations above remain required at JS-LANGUAGE-COVERAGE; they are delegated to
that algorithm owner, not dropped. This packet owns typed value copying, boxes,
reference cells/location capture and defensive-copy lowering. Its component tests
consume frozen contiguous-storage fixtures without an acceptance cycle.


## R3-L13 reviewed TypedReference research subset

Actual emitted mkrefany/refanyval/refanytype now use an exact descriptor plus
managed location in the shared research compiler. Carrier copies alias storage;
ToObject boxes a snapshot. Actual byref-like metadata rejects prohibited boxes and
array elements. Refanyval has Read and Throw effects, including the independently
found wrong-type case. Preserve that effect and location/type identity through
all later transformations; a passing runtime case does not supply a complete
lifetime proof.

The ten groups contain 116 actual .NET/generated inputs per output, including
five unchanged Roslyn source programs, seven unchanged Runtime methods (24 source
assertion sites, 26 executed adapter assertions), six original PE-source inputs
and one executable nested-reference PE. Eight PE and nine source negatives retain
exact diagnostics. Independent review rebuilt the mutant bytes and checked the
implementation and effect delta. ILVerify's four Code=None capability diagnostics
are not verification success. Design language-validation-round3 §§21–23 records
the shared hashes and 3,079-input combination.

CB-23 acquires this bounded association only. Managed/native varargs, public C03
TypedReference, general lifetime analysis and physical-address interop remain
required work. This result does not change planned-candidate product status.


### Round-three reviewed isolated pinned clearing

R3-L15 records an independently reviewed four-file candidate for the actual
Roslyn pinned-local zero-clear pattern. Fifty-seven source/PE inputs pass both
static outputs with full raw .NET equality, including both rounds of retained
independent null-comparison failures. Seven unchanged PE variants are rejected
by the narrower proof profile although CLR executes them; three signed-address
controls reach an explicit capability diagnostic. Zero-value facts do not relax
general byref assignment. The subsequent shared composition with R3-L16 passes
5,679 requests per variant across 44 positive publications, including these same
57 inputs and the original source/PE refusal controls. Full lifetime proof,
native address ordering and public C03 admission remain separate gates. See
Design language-validation-round3 §§24–25; this evidence does not change task
state or the 193/24 row classifications.

### R3-L18 byte-view integration

The memory owner now has independently reviewed live primitive byte-view
evidence. Preserve the original owner/path when handing an array element, scalar
or Span base to that owner. Indirect access supplies its requested type and width;
the location's original element type must not override a wider load. Partial byte
writes and subsequent ordinary writes share the same storage. Unsafe.As forms a
reference without reading its value, including null and one-past locations.

Consume the memory owner's descriptor and equality/order/difference operations;
do not add a second byte-buffer snapshot in this packet. Retain copy, readonly and
lifetime rules when values cross actual managed calls. R3-L18's 359-input private
candidate includes 131 original memory/span/pinning regressions and sixteen
independent reference-formation/right-add controls. Shared composition and general
layout/lifetime obligations remain separate acceptance gates.

Typed field-location reads must consult the same selected field policy as direct
field loads. Preserve the actual TimeSpan static-field-address controls and the
resolved generic context of field ldtoken operands. A successful shared runtime
combination does not admit every external storage policy or opaque address cast.

The separate research composition is now complete for the affected corpus:
Design language-validation-round3 §29 records fresh import/emission and actual
native/dual-JS execution of 63 publications / 8,547 executions per output on the
reviewed combined core. Its source/record/replay review scopes are explicit;
original private publications retain their identities. Future product integration
and any subsequent changed core still require their affected acceptance gates.

## Fourth-round saved-field and value-receiver evidence

Design `switch-state-flow-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.
This packet owns runtime/values and runtime/locations. Reuse existing public Local/This/Field Locations, TypeOperationExpression with TypeOperationKind.Default, Load/Store CopyRequired and CopyExpression; preserve the exact writable caller cell across DirectInstance calls. A Struct Field on a Location resolves current parent storage on each access, while a field on a copied Value is readable only. The finite CopiedStruct carrier uses private ArrayBuffer/DataView bytes and the existing type registry; Store copies into the destination and returns a separate copied RValue. No parallel span/type representation or arbitrary managed-reference lifetime model is implied.

Actual FieldState C03 has four copy-required Loads, four copy-required Stores and zero explicit CopyExpressions. Six generated rows observe two calls through one writable receiver, replacement state and copied reads. Explicit by-value parameter/result support is source-implemented only in this publication: retain the separate generated copy-and-later-mutation obligation, alongside wider layouts, readonly/ref escapes, boxing and other existing fixtures. Zero registered Runtime-member entries is not zero private copies or allocations.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round ordinary argument and return value copies

Design `value-copy-boundaries-round4.md` records finite current-core execution
and its remaining source/metadata obligations.

The new six-row current-core result executes ordinary Struct argument and return copies plus later detached-local mutation. Preserve separate original, returned and detached storage through actual generated calls. All eight fields must agree with the frozen same-PE reference: the final XOR cancels original, so a matching return alone cannot establish separation.

Actual C03 has fourteen copy-required Loads, fourteen Stores and two explicit CopyExpressions at Run call IL 80 and Pass ret IL 52. Existing byte-backed value carriers copy the ArrayBuffer; typed field locations resolve current parent storage, and a Struct store returns an independent RValue. Generated l10/l2 identify the observed result/detached storage, not a required naming convention. These finite rows do not prove every redundant copy necessary. Keep the existing shallow reference-field, defensive-copy, ref/out/in, boxing and lifetime obligations; private-copy counts and optimization acceptance remain unmeasured.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original C10 disposal component

Design `c10-dispose-component-round4.md` records the exact original-PE
component, completed independent evidence and remaining acceptance boundaries.

The original component now joins nested mixed values, reference identity and typed ref locations through actual CLR and both generated formats. Runtime fieldwise slots recursively copy value fields while preserving reference fields. Preserve the existing all-Int32 buffer path as its own representation and keep physical layout metadata separate from host storage. Exact VoidTaskResult Size1 remains the narrowly checked empty logical value, without a general explicit-size or address promise.

The accepted C03 has twelve copy-required loads, 23 copy-required stores, two explicit copies and three ref arguments. Those are static requirements, not dynamic private-copy or allocation counts. Original constructor token copies, ValueTask return copies and builder/awaiter/state locations must retain single evaluation and actual ownership. The current reset uses local initobj plus class stfld; class-owned ldflda is not covered. On suspension the builder Task must exist before copying state, and completion releases the retained location. Five complete field/backing observations give finite separation evidence without accepting general Memory/Span, unsafe aliasing or layout semantics.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round explicit identity-tree representation

Design `identity-tree-round4.md` records exact structural identities,
completed codec and affected-component evidence, and remaining acceptance gates.

Preserve the actual field-symbol plus constructed-owner identity when deriving slot keys: both are explicit children, and the field-role tag remains text. Class-field plans and general field locations must produce the same complete slot identity. This representational change must leave typed location permissions, readonly writes, recursive mixed-value copies and reference identity unchanged.

The affected C10 test retains the original current-value reset, copied constructor token/ValueTasks, Struct-owned addresses and builder/state/awaiter ref locations. Identity size reductions are not evidence of fewer copies, allocations or retained objects. No class-owned ldflda, arbitrary byte layout, Unsafe alias, Memory/Span copy or new location lifetime is added. The same physical metadata exception for empty readonly VoidTaskResult remains exact and logical, not a host-size claim.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

At each original class-owned ldflda, evaluate and nonnull-check the owner at
that instruction, capture its reference exactly once, and keep subsequent field
loads/stores attached to the same live object storage. Capturing the current
field value would detach it and cannot implement this location. Preserve exact
field/constructed-owner identity, readonly checks and conservative effects.

The twelve physical value families use recursive fieldwise copies with shared
reference fields, including nested configured awaiters and typed builder results.
Default, argument, local, field, return and explicit-copy sites retain their
declared types. The exact empty VoidTaskResult Size 1 exception remains metadata
only. Empty ordinary CFG edges do not grant stack-carried references, alias
escape across suspension, raw offsets, unsafe addresses or general physical
layout support. Byte backing and overlap algorithms remain with JS-MEMORY-SPANS.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

The selected Math body accepts and returns Int32 values; it introduces no new
byref or Location permission. For the necessary affected Read execution, keep each
existing class-field ldflda receiver's immediate nonnull check, single reference
capture and live exact field storage. Complete inherited field/window observations
must remain intact after the byte-count call changes execution category. A copied
_current value still cannot stand in for its field address. No general array,
escaping-reference or layout support is added.

Mandatory next batch obligation:

Group field/array/byref/value-copy gaps by shared Location/lifetime mechanism.
Preserve null timing, exact storage, readonly and alias rules. Reuse completed
evidence by physical identity + mechanism version + stage. Only a new underlying
storage rule warrants a minimal focused experiment.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Generate complete logical value observations from the admitted field schema, including nested value fields and exact declared types. Preserve null references, Boolean false and numeric zero as different present values; never use truthiness to stand for absence. The batch default getters exercise full logical default fields and actual field reads, not raw CLR layout, address aliasing, escaping references or copy/write behavior. Group byref, address, boxing and storage-copy failures by shared Location mechanism, then automatically validate all applicable roots after that mechanism is repaired.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Profile27 scalar this, original copies and box isolation

The integrated receiver gate uses ManagedRef<T> for an ordinary scalar instance
this without changing scalar value copying or claiming a field layout. Preserve
exact referent type, location origin, lifetime, permissions and the physical
ldarg.0/ldind projection. The independent callee summary uses the original caller
cell only for a true value override; a loaded reference variable and an existing
box payload are different storage identities. Keep scalar/struct writes and
reference-bearing writebacks before exceptional exits in the summary.

Use original C# IL for in-T defensive copies. An existing box must isolate later
value-field mutation from the source value while retaining the identity of
reference-valued fields. The current 45-case gate observes those distinctions,
including mutation followed by failure. Fresh semantic negatives reject a
primitive this changed to Value and a removed original ldobj copy obligation.
These results do not accept implicit boxed base fallback, default-value physical
hash layouts, ref-like boxing or raw scalar backing-field access. Keep their
separate positive-input failures and implementation gates.

## Profile28 static-address initialization timing

Forming an ordinary static-field location must initialize its exact owner before
the location is passed onward. Preserve this for original ldsflda even when the
callee ignores the reference and performs no read or write. Carry both Throw
and TypeInitialization effects and the original IL-site initializer edge.
Platform-mapped fields retain their separate exact contract.

The accepted profile28 corpus observes normal and throwing initializers before
an unused-byref call; its semantic control removing both field effects rejects
at VALUE_STATIC_FIELD_INITIALIZATION_EFFECTS after rehashing. Owned scalar static
fields use the existing static-state mechanism and original readonly cctor store
rules. They do not change primitive instance layout, scalar copying, typed this,
box isolation, ref lifetime or the existing raw-field exclusions. Reuse the
final build002 artifacts identified in the handoff rather than older proofs.

## Profile30 writable address without a memory write

Treat SkipInit's original Out ABI as requiring an exact typed writable managed
location even though the operation does not access or modify the referent.
Preserve origin, lifetime and embedded aliases; distinguish RequiredWrites
permission from Writes state changes. Readonly AsRef can make a location
Ref-bindable without granting writable rights. The third ordinary permission
control carries that bridge through a Ref wrapper and fails when its inner
SkipInit requirement propagates through the borrow summary.

Evaluate address expressions once before the leaf. Existing typed-null and
one-past handles pass without dereference, while their formation retains current
bounds/provenance rules. Static-field address formation retains its initializer
and failure state. Positive cases use initialized cells and preserve caller-owned
returned references; they do not authorize observing unspecified CLR storage,
foreign locations or expired-frame references.

## Profile31 live owned byte locations

Retain a view's owner/path, source-cell width, byte offset, access width,
writability and active-frame provenance. Owned arrays supply their complete
extent; a local, argument, box payload or individual field supplies only that
cell. Ordinary writes and whole-parent replacement must be visible through an
existing view. Partial cross-cell stores preserve unaffected bytes and prepare
required old bytes before committing any modified cell.

Typed-null and already valid one-past formation does not read memory. Actual
loads/stores enforce extent and rights; no new dangling-frame or unknown-location
capability follows. Five actual ordinary Producer refusals cover readonly direct
and summary writes plus field/constructor owner-staticness mismatches. Correct
readonly field reads remain accepted. Array/value/box identities and complete
state records are independently checked in both outputs; no arbitrary object
field adjacency is admitted. See the maintained Profile31 handoff for evidence.

## Profile32 size queries do not create location capabilities

The common sizeof operation resolves an exact closed type descriptor without
forming, loading, storing or retaining a location. Eight-byte reference-slot
size does not inspect an object, initialize its owner or expose adjacent fields.
Boolean/enum size does not create byte-view permissions, and exact Vector16 size
does not broaden the existing owned extent or writable capability. Keep every
Profile31 alias, readonly-origin, active-frame and partial-write rule intact.

A strict class sentinel observes zero initializer calls before explicit Touch
and exactly one afterward. Six legal unsupported-layout calls fail in the
shared runtime after managed pre-call state changes, then generated Observe
confirms the complete state and clean frames. Their admitted generic formals
are not evidence of a usable address layout. Existing primitive/Vector storage
regressions pass without new CLR runs or replacement expectations. Preserve the
finite query contract separately from future BitCast storage research.

## Profile33 private by-value storage and readonly origins

The original BitCast source parameter is by value. Preserve its private argument
copy, typed ldarga0 cell, existing As/ReadUnaligned operations and copied
return. The ordinary FromReadonly wrapper performs ldobj before calling it; this
reads a value without upgrading the caller's readonly origin. Caller locations,
lifetimes and writable capabilities remain governed by the shared borrow model.
No BitCast Runtime algorithm or new aliasing privilege is introduced.

The independent audit joins those original instructions and the actual generic
Vector layout dependencies at IL101. Complete scalar/raw-float/Vector
observations retain source independence when a result is changed. Original
managed guards and argument evaluation preserve their own execution order and
cleanup. Do not infer live payload access for unadmitted aggregate layouts or
reference types. The separate boundary preserves pre-call stores through eleven
exact Runtime refusals and checks 66 state integers in 22 calls per output. Its
first host identity failure executes no target; JS-only recovery retains the
same admitted publication. The handoff records the accepted33 snapshot of 144
deployed files and 29 evidence pins; the graph and packets bind the published
Design revision in the handoff.

## Profile34 writable capability precedes readonly setter ABI

Exact element and lower/upper setters retain their original In receiver ABI,
while all three shared roles require actual caller writability before readonly
adaptation. RequiredWrites propagates through original generic callers; a
readonly Ref location, own/foreign field address or same-owner constructor
context is not automatically writable. Child-part assignment also requires
complete actual child descriptor identity.

Five unchanged ordinary controls reject Producer at BORROW_PROVENANCE before
Verifier/target: direct and cross-wrapper references plus three readonly-field
contexts. The canonical In-to-Ref mutation separately proves physical signature
validation and is not counted as permission propagation. Positive live-view,
value-copy and alias records match across both outputs without weakening
AsRef, initialization, lifetime or extent rules.

## Profile36 module-static readonly provenance and Ref ABI binding

A proven RVA reference has the original module/field owner, nominal referent,
module lifetime and readonly rights. Its explicit Ref ABI witness permits the
original ReadOnlySpan constructor to accept the reference; it does not confer
Writable capability or suppress ordinary RequiresWritable/RequiredWrites checks.
Propagate the same witness through original managed and cross-DLL summaries.
Reject both direct and cross-DLL stores before target execution. A module-lived
origin does not authorize escape of unrelated local or by-value argument storage.

Preserve existing native64 movement, frame validation, zero displacement,
one-past formation, complete-width access and field-boundary rules. Forming or
retreating a location cannot read or mutate bytes. Equal RVA contents from distinct
scoped fields remain different owners; no cross-field address identity or distance
is exposed. Original getter spans may survive their callee frames because their
actual backing is module-lived, while normal caller-owned borrows retain their
original lifetime restrictions. Zero native displacement still returns the same
typed handle, including typed null, without referent access, a new location or
permission escalation. Actual full-width access at one-past still refuses.

## Profile38 shallow references and complete typed value copies

Clone to fresh ordinary-object slots, array values or an ownerless typed box cell.
Recursively copy value fields/elements and retain reference identities. Private,
inherited and readonly instance fields participate through complete field plans;
readonly initialization inside this allocation does not grant later mutable access.
A self reference continues to reference the original object. Do not deep-copy
references, retarget aliases, invoke constructors/cctors/hooks or copy identity
hashes and storage-view caches.

Use the existing type-directed load-copy contract for boxed values; the retained
B0 LOAD_COPY_BOUNDARY failure was fixed at the clone call's copy flag, not by
weakening load validation. Optional existing box view caches are not cloned.
Refuse opaque receiver carriers before ordinary storage fallback, while retaining
ordinary references to opaque objects by identity. RawFloat copies preserve source
bits without a numeric NaN payload promise. The current box fixture observes the
ordinary temporary ldobj/box/call path; multidimensional observations use default
elements and do not establish arbitrary preexisting-box or nonzero multidimensional
mutation coverage.

## Profile39 selected-target readonly and borrowed receiver semantics

Bind the original constrained ManagedRef to the actual physically selected own
override, using that method and owner's real readonly metadata. Require its exact
borrow summary, initialized locations, writes, ref-field permissions and nonescape.
Do not substitute a declared base/reference target's borrow behavior or turn a
readonly receiver into permission to modify its ordinary fields.

Original IL supplies defensive copies: a copied ordinary field is isolated while
a copied writable ref field still names the same original referent. Readonly this
does not itself make that referent readonly. Runtime dispatch introduces no new
box, copy or frame authority. The accepted ordinary/ref-struct 9/65 corpus retains
two physical copy paths, mutable and readonly cases, and pre-throw visible writes.
Complete snapshots stay clean. Common localloc/Span storage remains next research,
with explicit size, initialization, typed access, lifetime, nonescape and unwind
obligations; existing borrow authority does not admit raw stack bytes by itself.

## Profile40 frame-owned unknown bytes and nonescape

Use private Byte-source storage and per-byte initialization masks for the actual
allocating frame. InitLocals false stays unknown despite zeroed host buffers;
complete byte writes initialize their own cells without reading unknown data.
Retain existing typed codecs, complete-width preflight, readonly aliases, bounds,
active lifetime and FrameStorage borrow origin. A view or ref-constructor projection
must not turn a frame reference into a heap or method-return escape.

Positive source supplies 22 sites / 23 dynamic allocations per output, with all
regions released. Four separate unknown-byte invocations stop before completed
observation and retain full frameStorage state plus pinned frame/EH predicates.
Those guards have no CLR result or successful-read credit. The additional invalid-
escape fixture proposal remains uncompiled/unexecuted at accepted40; source proof
and the actual four guards do not establish that proposed test's execution.
