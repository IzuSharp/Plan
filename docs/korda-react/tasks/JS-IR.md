# JS-IR — typed semantic model, verification and artifacts

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed contract and dependency boundary

Canonical declarations are Design `public-contracts-core.md` and
`public-contracts-backend.md`, compiled in the single provider-free
`Korda.JavaScript.Contracts` assembly. The algorithm documents explain invariants;
the canonical units supply the complete signatures. Foundation seeds each complete
file once and transfers it to the one declared owner; consumers never duplicate
or edit another owner's shared records.

Implement JS-C03 v0.3.0 candidate from Korda-Design `becba34ecf8c7d369d65f2c0dcfabca9a819fc22`,
`docs/korda-react/compiler-ir.md`; consume JS-C01/02/04/05/06/13. The source map
and actual research are `kotlin-sources.md`, `dotnet-sources.md` and
`kotlin-validation.md`. The target is an independent C# semantic IR, not Roslyn
BoundTree, Kotlin IR or Babel AST serialization.

Start dependency: **JS-FOUNDATION**. Acceptance dependency: **JS-FOUNDATION**.
Foundation seeds the frozen records/interfaces/project registration in their
final owner directories, then transfers ownership. This task implements them;
Foundation must not edit those files concurrently afterward. Use frozen IR
fixtures to accept this module without waiting for the frontend or declarations
implementation. JS-STATIC-IL-IMPORT consumes this same region model, verifies
   stack/metadata/exception structure and creates no second public CFG IR.
   Its real source/binary integration is closed by JS-INTEGRATION. The fixture gate
   here must not depend back on the importer, which consumes JS-IR.

## Exclusive product ownership

| Path | Required implementation |
|---|---|
| `src/JavaScript/Korda.JavaScript.Contracts/IR/Identity.cs`, `IR/IrModel.cs` | Sole post-Foundation owner of canonical IDs/signatures/regions/metadata/pass declarations |
| `src/JavaScript/Korda.JavaScript.IR/Visitors/` | Exhaustive immutable walker/rewriter with generated-node classification |
| `src/JavaScript/Korda.JavaScript.IR/Verification/` | Typed, scope, region, lifetime and stage-capability verification |
| `src/JavaScript/Korda.JavaScript.IR/Serialization/` | Canonical JSON sections, manifest, tagged literals and round-trip reader |
| `src/JavaScript/Korda.JavaScript.IR/Identity/` | Intern tables, canonical key freeze/remap and deterministic hashes |
| `src/JavaScript/Korda.JavaScript.IR/Analysis/` | Derived CFG, region paths, basic dominance/SCC support and invalidation handles |
| `tests/JavaScript/IR/`, `tests/JavaScript/Conformance/Fixtures/ir/` | Structural fixtures, malformed artifacts, round-trip and deterministic graph tests |

Do not create a second assembly with a private copy of `BoundModule`. Shared solution/project
registration remains with Foundation/integration. Other tasks own semantic
lowering, symbol extraction, runtime helpers and JS printing.

## Exact mature-source anchors

Kotlin `v2.4.21`, `9180ce6a7a7d3627f88b424717583f28ddca052d`, Apache-2.0:

- `compiler/ir/ir.tree/gen/org/jetbrains/kotlin/ir/declarations/IrModuleFragment.kt`,
  `IrModuleFragment`: module ownership and visitor traversal.
- `compiler/ir/ir.tree/gen/org/jetbrains/kotlin/ir/expressions/IrExpression.kt`,
  `IrExpression.type`: semantic typing remains attached to expressions.
- `compiler/ir/ir.tree/src/org/jetbrains/kotlin/ir/declarations/IrFunction.kt`,
  `IrFunction.parameters/body`: symbol-owned functions and explicit parameters.
- `compiler/ir/backend.js/src/org/jetbrains/kotlin/ir/backend/js/JsLoweringPhases.kt`:
  verifier boundaries and stage ordering.

Adapt architecture and tests, not Kotlin semantic types. C# categories follow
Roslyn public semantic facts and .NET rules recorded in Design. Any selected
utility/fixture port retains its exact source/license and modification record.

## Data model and algorithms

1. Maintain the exact canonical JS-C03 `BoundModule`, canonical `SymbolKey`, module-local
   uint IDs, `MethodReference`, `ArgumentBinding`, `ExpressionInfo` and
   `SourceOrigin` shapes. No property may have a Roslyn/Babel/TS provider type.
   Cross-module references contain module identity + canonical symbol + explicit
   generic arguments. Content/profile/ABI revisions are separate from managed
   identity; a private-body edit cannot create a new type. Runtime helper IDs
   and external descriptors are data. Preserve MetadataModel, ManagedAccessibility,
   MethodExecutionInfo (including unknown metadata bits), FieldRvaData and custom
   modifiers. Cross-module diagnostics/root origins use QualifiedOrigin; local IDs
   alone cannot select another module's source table.
2. Add semantic type forms for primitives, constructed managed/external types,
   parameters, arrays/ranks, Nullable, tuples, managed references, pointers and
   function pointers. Preserve TypedReference(location,type) and typed managed
   vararg packs from the public-projection adapter. Ref/lifetime/checked/effects
   cannot be encoded as optional comments that a visitor can lose. Retain
   string-literal interning and distinct managed string construction operations.
3. Add locations and explicit Copy/Box/Unbox/EnsureTypeInitialized operations;
   arena/layout operations use typed payloads. `Location` is evaluated storage,
   not a getter name. Compound operations can retain receiver/index temporaries.
4. Store executable bodies as authoritative RegionTrees. Derive CFG blocks and
   normal/exception/leave edges by traversing the tree. Record lexical EH and
   lifetime path per block. Compute SCCs with Tarjan and dominators with an
   iterative predecessor intersection algorithm; keep those analyses outside
   the serialized semantic truth. An edited body invalidates the affected view.
   FilterPlan explicitly names its BooleanResult; every normal filter exit defines
   it, imported endfilter truth is normalized, and FaultBody remains distinct from
   finally. Preserve typed ForeignCallBarrier/ForeignEntry payloads in the generic
   interop seam so exception search cannot cross a native reentrancy segment.
5. Freeze canonical identities: sort symbol/type keys, assign local IDs, remap all
   references and validate uniqueness. Preserve parameter/overload/source-write/
   initializer orders. Parallel traversal order must not alter output.
6. Encode literals exactly. Int64/BigInteger/Decimal never use JSON Number;
   floats use bit patterns, strings use explicit UTF-16 units, enum values retain
   underlying type. Source paths are project-relative with separate source hashes.
7. Serialize a versioned manifest and content-addressed sections using generated
   System.Text.Json metadata. Reader validates schema/profile/runtime ABI and
   all references before exposing a module. No unrestricted runtime polymorphic
   deserialization or provider-object dump.
8. Compute separate semantic, public-ABI, metadata and origin hashes. A line-only
   edit changes origin hash; a ref-kind change changes ABI; reordered semantic
   initializer writes change body hash. Hashes exclude absolute workspace paths.
9. Implement exhaustive visitors. A new node kind must fail the inventory test
   until walker, rewriter, verifier and serializer classify it. A rewriter
   reconstructs immutable parents and preserves origins/effects unless it records
   a deliberate replacement proof.

The verifier implements `Verify(Module, CapabilitySet) -> ImmutableArray<Diagnostic>`.
It detects dangling IDs, wrong arity/type/category, invalid writable locations,
ref lifetime escapes, malformed region edges, and nodes forbidden after a stage.
Use KJSIR0001–0008 and source/related origins from JS-C03. Diagnostics must be
deterministically ordered and must not require executing user code.

## Fixed positive and negative fixtures

| Fixture | Expected result |
|---|---|
| Same 200 methods, 1,000 symbols, 10,000 nodes supplied in ten worker completion orders | Byte-identical canonical sections and identical IDs/hashes |
| Named arguments b then a, with formal order a then b | Both source and parameter orders survive serialization |
| Mutable struct copy with reference-valued field; ref aliases and readonly receiver | Distinct value/location/ref nodes; CopyValue and mutability retained |
| Recursive generic type and two assemblies with the same simple name | Finite graph references, distinct canonical identities |
| Same full assembly identity with a private-body revision | Stable symbol/type IDs; distinct revision hash; conflicting simultaneous artifacts diagnosed |
| Two modules reuse OriginId(1) with distinct source files | Qualified diagnostic/root paths resolve the correct module; serializer does not merge origin tables |
| Filter with missing/non-Boolean designated result, IL fault body, nonpublic field/RVA bytes | Invalid filter rejected; valid fault/access/RVA metadata round-trips exactly |
| TypedReference and managed vararg fixture | Exact location/type sequence retained; no conversion into untyped dynamic values |
| Try/filter/finally with legal Leave | CFG records filter region and required exit path; no ordinary edge bypasses cleanup |
| Native call barrier with reentrant export entry | Distinct nested barrier/activation scopes survive visitor and serialization; no provider-specific callback object |
| Goto into a protected region constructed directly in IR | KJSIR0004 with both labels/regions, no successful artifact |
| Dangling symbol, wrong generic arity, type/category mismatch | Corresponding KJSIR diagnostics; reader/verifier does not silently repair |
| NaN, negative zero, Int64 max, decimal scaled zero, unpaired surrogate | Exact round-trip payload bits/units |
| Origin-only edit and body-only edit | Only the appropriate independent hashes change |
| Truncated section, wrong content hash, incompatible schema | Rejected artifact, normal structured diagnostic and no partially exposed module |

## Commands and cost gates

Future implementation commands:

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/IR/Korda.JavaScript.IR.Tests.csproj -c Release
node tests/JavaScript/Conformance/run.mjs --suite ir --configuration Release --require-generated
```

The conformance suite is a structural-IR lane until real frontend integration;
its fixture provenance must never label handwritten IR as source compilation.
The task's independent acceptance uses its real serializer/verifier/analysis
implementation. The common runner can be added once JS-VALIDATION is available.

On fixed 10k/100k/1m-node graphs, report visit count, canonicalization comparisons,
serialized bytes, wall time and peak memory. Walker/verifier must visit each node
and reference a bounded number of times; no per-node complete-module scan.
Canonical sorting may be O(N log N); recursive types must terminate by visited-ID
tracking. Keep one source copy and one canonical module, not a whole clone per
visitor. Establish a reviewed baseline, then fail unexplained >15% time or
allocation regressions on the same fixture/runtime. Cancellation must not publish
an incomplete manifest.

## Acceptance result

Return the schema/hash test vectors, classified node inventory, exact product
commit and actual commands. Freeze the schema at 0.2.0 only when every consumer
has the same contract. Contract changes require owner review and versioning;
downstream tasks cannot privately add unversioned node variants. This packet is
covered by Plan's registered React task-packet rule; the coordinator owns graph,
CI and final Design pin.

## Round-three bounded research result

Design R3-C01 now integrates actual source -> Emit -> public C03 materialization
-> independent compiled verifier -> C03-only static JS in one research publication.
Its main 29 methods/44 types/593 expressions/76 regions execute 65 inputs and
three controlled async snapshots; a separate five-method ref supplement executes
nine inputs. Independent review's original three wrong-type samples now reject
after declaration/receiver/ref-return/type-category checks were repaired. The
stricter store check also required an explicit Boolean-to-Int32 conditional in
the producer. A second review's constant-payload/missing-Load failures require
explicit admitted payload/operator/category matrices and Boolean/Char operand
normalization. Another eight source methods execute 224 operator inputs against
.NET in all four variants. 112 boundary negatives, three integrated admission/hash
controls and six separate successful-build lineage controls are rejected. The
current declaration assembly is used
without changing C03 schema 0.2. Printed/compact outputs are formatting variants,
not optimizer acceptance. The generic-source rejection remains historical.
R3-C02 adds 36 actual source-generic inputs, thirteen constraint inputs and five
independent probe inputs through public C03. It retains actual parameter owners,
ordered context descriptors, exact MethodImpl joins and open/closed signature
substitution. Independent unused-argument controls exposed five false acceptances:
argument-kind gates, nonnullable struct constraints and authoritative PE type/
constructor facts now reject those original bytes. Thirty-seven generic and 22
constraint/type-metadata negatives, plus separate frozen review/profile replays,
reject under the final verifier. All 352 new/regression inputs pass four outputs
with the documented exception-message exclusion and no residual EH frames.
All generic combinations, lifetime proofs, other node families, optimizer legality
and cross-module canonical consumption remain required by this packet.


## R3-L13 private effect correction remains separate from C03

Independent review found a throwing refanyval represented as Read-only in the
ordinary typed-CFG prototype. The repaired TypedReferenceLocation declares Read
and Throw; 51 actual nodes across ten groups satisfy the projection check and the
original wrong-type runtime input still takes its InvalidCastException path.
An effect-removal mutation fails the check. This precise invariant is not a full
effect/lifetime verifier. Public C03 still explicitly rejects unimplemented
TypedReference/ManagedVarArgPack families; the ordinary 116-input success cannot
silently widen canonical admission. Design language-validation-round3 §21 records
the reviewed delta and the combined shared regression.

## Round-four exact identities and semantic-boundary controls

Consume Design `il-closure-validation-round4.md` at the pinned Design revision.
Its new source/IL producer materializes the existing public records; the separate
consumer reads only those records and their exact resolver closure. Do not credit
the larger historical typed-CFG corpus as this new canonical implementation.

Use unambiguous structured keys for internal interning and lookup. The researched
length-framed tuple measures invariant lengths in UTF-16 code units and preserves
item count. Frame all six module components, canonical symbol key, generic
arguments, parameter signatures and return type independently. Required controls
include scope `a`/assembly `b|c` versus scope `a|b`/assembly `c`, commas in assembly
components and generic argument strings, zero arguments versus one empty argument,
and astral Unicode. The public ModuleIdentity/MethodReference records remain
structured; this repair requires no C03 schema change.

At canonical admission, validate exact declared local/argument/field/return types,
not merely the CLI I4/I8 compatibility class. Producers must explicitly bridge
stack representation, signedness, width and Boolean truth. Require the retained
wrong-return false acceptance to fail, alongside the recorded scope, arity,
effect, key-hash, literal, category and dangling-reference mutants. A proof binds
actual canonical and resolver bytes, contract and verifier identities; content
hashes do not replace semantic checks.

The new two-/three-module executions establish the named MethodSpec/TypeSpec,
FieldDef, cctor and static-storage subset. They do not accept every type/node,
malformed metadata form, lifetime/alias proof, generic constraint or optimizer.
All product state, dependencies and exclusive file ownership remain unchanged.

## Round-four generated values and admission repair

Consume Design `runtime-generated-values-round4.md` at the pinned revision. The
new 120-input publication uses actual emitted IL, full public RegionBody records,
a separate verifier and static ordinary/compact JavaScript. The earlier layout
component is retained as component evidence. Contracts remain the 807-type 0.4.0
candidate and C03 wire 0.2; this increment adds no public record.

Enforce Value category at every admitted value consumer, including Convert,
Call, Copy, Store value, Declare, Return, If, Switch and Evaluate. Same TypeId
alone does not permit a Location where a value is required. Preserve the actual
return-location false acceptance and its generated zero results, alongside the
readonly, lifetime, condition-location and conversion-location failures. The
independent 22-control set passes against both first-stage and final canonical
inputs; this is one set replayed twice, not 44 distinct controls.

Check exact instance-field receiver owner and substituted type, recursive
writeability, body/local lifetime agreement, and value CopyRequired flags and
explicit argument/return copy boundaries. Instance readonly writes remain
refused because this profile has no instance constructors. Static readonly writes
require the exact owning static constructor. Reconstruct closed value geometry
from C03 and reject unaligned GC slots or GC/non-GC overlap before publication.
The two initially accepted geometry mutants are retained.

For each foreign value type in the public declaration/body graph, require its
exact definition/layout and TypeShape dependency. The researched dependency
content conservatively binds the provider PE revision; it is not a minimal
layout-only invalidation key. Actual wire reserialization must recompute semantic
hashes for mutants, including generic names with nontrivial JSON escaping. A
stale hash cannot stand in for semantic verification. Division/remainder nodes
require Throw as documented by Design `numeric-validation-round4.md`.

The single-lifetime, short-lived location profile does not establish general
managed-reference escape/ABI checks, constructors, arrays, boxing, EH or async.
Retain those precise refusals and the planned-candidate authorization boundary.


## Round-four array and dependency admission

Consume Design `runtime-arrays-round4.md` and `bcl-array-cache-round4.md` at the
pinned revision. The real array route uses the unchanged 807-type Contracts and
C03 wire 0.2. Retain ArrayShape, NewArrayExpression, ArrayElementExpression and
versioned IntrinsicExpression operands rather than adding parallel records.
Validate vector/rank/element identity, Value versus Location at every operand,
NativeUInt length, CopyRequired and Allocate/Read/Throw effects. The length and
address-check intrinsics require exact authority/name/version and inner/outer
ExpressionInfo agreement.

Check every actual call and field access against its exact dependency consumer,
provider, kind and origin. Include recursive array element and closed argument
type uses in TypeShape closure. Check reverse cctor ownership as well as the
initializer method's own declaring type. Module revisions must be unique and
complete. The first array candidate's eleven false admissions remain required
controls; full-bundle execution did not establish partial-load correctness.

The researched private dependency policy `r4-c03-dependencies/2` distinguishes
canonical public RegionBody and FieldDefinition hashes with explicit domains
from raw IL hashes and conservative nominal-type PE revision pins. Build all
bodies, fill dependency contents, then hash modules. The separate verifier
recomputes public contents without reading PE files. Retain the original
23-control repair set and independently checked body/field-content and closed
entry controls; correct hashes must not hide wrong providers or missing edges.
Mutation reserialization changes body pins only by an explicit operation; an
intentionally wrong-content control must retain its bad pin.

Private entry envelopes require exact identity, supported dispatch, unique names
and correct closed arguments. Preserve legal export names such as `__proto__`
and transmit valid type/method arguments instead of dropping them. This does not
claim complete generic-constraint verification or arbitrary-PE authentication.
All product state, dependencies and ownership remain unchanged.

## Round-four exact instance and constructor representation

Consume Design `runtime-managed-objects-round4.md` at the pinned revision. The
unchanged 807-type Contracts/C03 wire 0.2 now carry actual managed-class bodies
through ThisExpression, NewObjectExpression, DirectInstance and ordinary public
field/copy operations. Instance canonical signatures explicitly retain HasThis;
declared argument ordinals do not count the receiver. No parallel public object
or constructor IR is introduced.

Validate exact constructor attributes/name/signature, Void constructor result,
closed allocation owner, parameter/order bindings and Allocate/Throw effects.
Class field and instance-call receivers require exact substituted declaring
owners or a proven base view; identical getter results do not justify merging
different Tuple instantiations. Check raw base/layout metadata, sealed-base and
cycle rules, generic copy policy, Value/Location categories and the field's
potential null-dereference effect. Existing public body/field content domains
remain distinct from physical IL hashes.

The researched straight-line constructor proof follows executed immutable-this
provenance, requires initialization before normal return and rejects delegation
cycles. An InitOnly instance write requires the exact declaring constructor and
tracked receiver. Own field initialization before the base call is retained;
other valid CLI constructor flows remain profile gaps. Missing body edges and
incorrect HasThis identity cannot be masked by valid content hashes.

Keep C03 semantic validity separate from IL correspondence: removing a complete
nonnull operation can describe a different legal direct-call program. The
fixed-PE call/callvirt pair and ordered execution establish translation fidelity;
the C03 verifier checks the remaining graph. The author executed 29 semantic
control definitions, including one byte-identical positive roundtrip, while the
prepared independent new mutation set was not executed. Independent legal-PE
execution and existing affected semantic regressions retain their own scope.
No general generic-null-this, constraint, interface-dispatch or constructor-CFG
completion is claimed; task state and product authorization remain unchanged.

## Round-four exact interface declarations and closed implementation bindings

Consume Design `runtime-managed-interfaces-round4.md` at the pinned revision.
The unchanged 807-type Contracts and C03 wire 0.2 carry real bodyless interface
declarations, exact DispatchSlot records, effective MethodImplementations and
Interface CallExpressions. A declaration has no generated executable function;
its provider module still participates in registration and dependency closure.
Keep declared InterfaceImpl views distinct from the transitive interface/base
closure and from effective inherited/implicit/override mappings.

Retain module-qualified declaration identity and complete constructed interface
arguments. Explicit implementation F6 keys add the complete sorted raw MethodImpl
declaration set; ordinary F5 and static F4 forms stay unchanged. The actual
cross-module collision lost two physical bodies before this discriminator was
added. Do not fix it by inserting PE hashes/tokens into semantic identity or by
forbidding one legitimate body from implementing several declarations.

The independent closed-slot swap exposed a second, separate C03 admission defect:
matching only the F6 declaration Symbol was insufficient for `IKind<Int32>` and
`IKind<Boolean>` with equal method signatures. Verify the full I-pair interface
signature after substituting the selected body's declaring-owner arguments.
Receiver ordinals and interface argument counts are not substitutes. Preserve
the actual rejected mutant and the legal `Direct<T>`, inherited permutation and
nested-interface positive paths.

The private content profile is r4-c03-dependencies/3-interfaces. Recompute
Signature and DispatchSlot contents in their explicit method-declaration and
interface-bindings domains, alongside existing RegionBody/FieldDefinition
domains and conservative nominal PE pins. Check exact public consumers, providers,
origins and required edges without reading PE files in the verifier. Explicit
mutation pin refresh must not invent a missing dependency. Final candidate 2
has independent 244-record positive execution plus the same-mutant semantic
rejection; the owner shared-body three records and author 26-control set retain
their separate attribution. Product state and task dependencies are unchanged.

## Round-four physical member lookup preserves public identity

Consume Design `runtime-generic-owners-round4.md` at the pinned revision.
Keep declaration lookup separate from the public symbol contract. The actual
generic-owner failures arose before canonical C03: an inherited-member search
combined declarations from two modules and compared only their numeric tokens.
The shared Producer helper now selects the actual generic declaring definition's
declared member by exact type, module and token. Closed field arguments remain
attached to the public reference, and the existing key/signature format is intact.

No Contracts, C03 wire, verifier, consumer, runtime or content-domain change is
required by this repair. The fixed nine-input corpus passed owner and independent
execution, with canonical/proof/manifest equality for the previously passing
base-member root. The independent 611-record affected replay preserves 152 output
files across eighteen existing fixed-PE publications byte for byte. Keep those
observations separate from the ten-source owner replay that produced new PE
revisions and from the two original producer import exceptions.

Public method Origins support the recorded method-row joins. The public field
Origins have no binary payload in this corpus; the separate reflection inventory
supplies their physical tokens. Do not strengthen that evidence by inventing
token-bearing field origins. No new admission controls, generic-null conclusion,
method-generic coverage or BCL-member credit follow from these class-owner inputs.
Task state and product authorization remain unchanged.

## Round-four rebuilt public transport and independently checked effects

Consume Design `runtime-rebuild-generic-null-round4.md`. The unchanged declarations
for 807 public contract types were rebuilt into a new DLL, with C03 wire 0.2 intact.
The private `korda.research.c03-bundle/1` envelope carries real BoundModule and
RegionBody records for the finite `rebuild-01-managed-i32` profile. Its new
implementation identity does not inherit the previous compiler's 611-record
results or broader admission boundaries.

Use one strict Wire reader and canonical serializer. Module-qualified symbol
framing retains exact UTF-16 fields; local IDs resolve only in their owning
module. MethodBody, field Signature and TypeShape dependencies use separately
domain-tagged hashes of the corresponding public records. Schema validity and
matching hashes do not substitute for semantic checks or prove IL correspondence.

Union each expression's own effects with all evaluated operands, including the
outer and inner intrinsic metadata. The initial Producer omitted child effects
from some Store parents. Its preserved old output is actually rejected by the
final independent Verifier as CHILD_EFFECTS, with no canonical or proof. Keep the
separate corrected Verifier restrictions on calling convention, dependency
consumers, Default and nested spill stores classified as development false refusals.

Eight newly authored independent controls actually reject three schema defects
and five entry/closed-owner/allocation/dependency/branch defects under their
intended rules. Semantic controls use refreshed valid content pins. They execute
no target and do not replace the twenty-one older independent managed-object
controls, which remain unexecuted. The positive 33-record three-lane result and
consumer-only recipe-2 affected repeat retain their separate execution identities;
the latter requires no duplicate Verifier-control credit. All recorded task state,
product authorization and graph dependencies remain unchanged.

## Fourth-round typed original-package subscription evidence

Design `runtime-native-subscription-round4.md` records the current finite research route.
Validate the exact foreignInvoke intrinsic, its owned evaluation nodes, argument
positions, source order, caller type, ABI-owner conversion, result, effects,
subscription lifetime and dependencies. Twelve new controls independently refresh
content hashes. A real bodyless-method owner reassignment was initially accepted;
compare public MethodOwners with the exact PE DeclaringType semantically before
issuing proof. Final bytes reject all twelve; malformed targets are not emitted
or executed, and the old twenty-one object controls remain unexecuted.

This adds bounded research evidence and required implementation behavior; task
status and product implementation authorization remain unchanged.

## Fourth-round generated callback-fault evidence

Design `runtime-native-callback-faults-round4.md` records the new finite execution evidence.
The actual signed Int32 Divide carries Read/Throw effects even under Unchecked
arithmetic. Preserve expression/statement order so writes before the fault remain
and later stores do not execute. IDs stay body/module local; the exact binary
origin joins the actual fixed PE. Existing public native plans and helper boundary
policies remain unchanged. General EH/control-flow effects need their own gates.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round generated managed-EH mechanism

Design `runtime-managed-eh-round4.md` records the current finite generated mechanism.
Keep the existing public RegionBody, ExceptionRegion, CatchClause, FilterPlan,
ThrowStatement and GotoStatement contracts unchanged. Independently verify actual
PE interval ownership, parent/handler identity, typed exception locals, scoped
expression uses, Boolean filter results, effects, physical branch successors and
precise leave exits. Root-stored method expressions do not permit cross-arm use.

Preserve three actual malformed-C03 false admissions and their same-byte repairs:
a clause pointed at a fresh exception local while entry code read the old one;
InitLocals ran after Try; an entire physical If was removed. Admission must check
entry-value lineage, initialization placement/completeness and reverse physical
branch coverage. All 27 final hash-refreshed definitions are semantic refusals
without canonical/proof or target execution. This finite verifier is not a proof
of every arbitrary CLR-to-JavaScript expression translation.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round generic lifetime import boundary

Design `runtime-generic-lifetime-round4.md` records this staged input and Producer evidence.
Use existing DefinedShape Interface and TypeDefinition.Interfaces for metadata-only declarations, keeping owned definitions distinct from NotApplicable references. Preserve exact formal owner/ordinal/constraint flags and type-shape dependencies. No interface fields, layout or executable methods are manufactured. Two different admitted reference operands may project to Object through explicit Reference ConvertExpression nodes while retaining source and effect information. The unchanged public schema does not imply implemented interface values, casts, dispatch or successor proof.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round shared static switch and EH recovery evidence

Design `switch-eh-recovery-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.

Two actual malformed false admissions exposed that physical branch topology alone did not establish selector provenance or arm purity. The repaired independent Verifier rejects the same exact substituted-selector and extra-arm-call bytes while accepting the unchanged legal canonical. Its whole-method worklist establishes physical stack heights; exact Int32 capture/call/local matching applies only to the selector block with empty incoming and residual stacks. Local slot n→LocalId n+1 and executable occurrence ownership are finite enforced rules, not arbitrary alpha-renaming or a complete typed IL interpreter. Additional finite controls and their actual outcomes remain independently gated rather than overwriting the original recovery receipts.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round saved-field and value-receiver evidence

Design `switch-state-flow-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.
Independently read the pinned PE for finite Struct layout/access, owner/field/signature identity, Value versus Location operands, copy bits and direct layout dependencies. The whole-method ordered physical projection must connect the field load/local store before normal try entry to the later saved-local switch despite an intervening field write. Exact physical slots, captures, receiver evaluation and ordinary EH boundaries matter; stack height alone is insufficient, and the finite forward projection is not arbitrary loop/join/handler-entry support.

One legal canonical with four copy-required Loads, four Stores and zero CopyExpressions is accepted unchanged. Four malformed-control ideas were stopped during preparation, with zero candidate files and zero control Verifier calls. Do not infer negative-admission success from legal acceptance, source inspection or target agreement. Keep that evidence gap explicit without reviving the stopped operation.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round ordinary argument and return value copies

Design `value-copy-boundaries-round4.md` records finite current-core execution
and its remaining source/metadata obligations.

Join the exact physical value path to every public statement, expression and local. The accepted two-method publication has 381 expressions/92 statements: Run 292/70 with 45 canonical locals, Pass 89/22 with 15. Capture locals have one writer and remain distinct from physical local storage. Verify ordinary Value versus writable Location, exact Pair type, full framed field/method keys, origins, copy flags and argument evaluation order.

The argument CopyExpression is Run node 92 from node 84 at call IL 80; the return CopyExpression is Pass node 110 from node 108 at ret IL 52. Both are Value/Read with Pair TypeId 4. Their independent actual-admission join is finite legal-input evidence, not unexecuted malformed-input credit. The driver source gate must bind current canonical/proof/Verifier membership and rehash the actual admission review assets before consumption. Public Contracts/C03 and broader type/lifetime obligations remain unchanged.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original C10 disposal component

Design `c10-dispose-component-round4.md` records the exact original-PE
component, completed independent evidence and remaining acceptance boundaries.

Preserve the existing public C03 model for the original five-body component: two modules, 73 type records, eighteen fields, 22 method headers, 351 expressions, 115 recursive statements and 619 recomputed dependency contents. CoreLib contributes seventeen headers with no imported bodies. Physical actual IL provenance and bodyless MetadataImport provenance have different truthful representations; neither is fabricated to satisfy the other. The original catch, ref arguments, copies, captures, MethodImpls and helper closed contexts must remain independently reconstructible.

One Producer output is reused across all three normal Verifier attempts and is byte-identical to the accepted 48,302,603-byte canonical. Preserve F01–F08 and distinguish capability declarations from merely retained older source. Canonical identity tokens account for 98.245668% of this file, with 95.016149% attributable to repeated occurrences beyond the first. This is a measured private-encoding problem, not authorization to alter public records or equate hashes with exact keys. Future codec work must preserve ordinal UTF-16 identity, nested owners, closed arguments, deterministic serialization and physical PE joins in every layer.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round explicit identity-tree representation

Design `identity-tree-round4.md` records exact structural identities,
completed codec and affected-component evidence, and remaining acceptance gates.

Keep the existing public C03 and Canonical/Sha256 record shapes. Version private canonical content, bundle/proof identifiers, dependent semantic hashes and source provenance explicitly. The chosen tree scalar is compact ASCII JSON with a version/encoding envelope, frame nodes and exact UTF-16 hex atoms. Text and child APIs are distinct; only declared child positions may decode an existing scalar.

Require complete deterministic serialization and full equality, rather than using a hash or text prefix as identity. Recompute dependent semantic/catalog hashes from the new accepted data. Preserve the physical PE/MVID/token/signature authority and explain any legitimate numeric-ID reordering. The source proof must list all actual Protocol sources, including the codec file; Consumer role/path/hash/count checks must agree. Public schema checks, source gates, independent actual admission and affected execution remain separate evidence layers.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Keep public C03 0.2 unchanged while representing the original cyclic CFG,
typed receiver captures, live class-field Locations, values and generic calls.
The independent verifier must establish instruction ownership, coverage,
reachability, terminator placement, successor boundaries, ordinary stack
emptiness and physical exceptional-entry shapes. Same-region branches retain
equal EH paths; protected entry/leave uses its separate checked rule.

Preserve copy semantics in the actual typed nodes. The accepted static inventory
has 28 LoadExpression.CopyRequired sites, 53 StoreExpression.CopyRequired sites
and four CopyExpressions; these are static requirements, not measured runtime
copies. A receiver-reference capture is not a struct-value copy. Retain physical
Origin links and the exact Runtime catalog dependencies through verification and
emission; no alternative private CFG becomes the public IR contract.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

Keep public C03 0.2 and Contracts 0.4.0 unchanged. Represent the original Min
parameters, typed Boolean LessOrEqual, exact conditional transfer arms and two
returns with physical origins and complete ownership. Its caller uses an ordinary
MethodBody dependency and conservative Read, Write, Throw and TypeInitialization
effects. The removed helper's own None differs from the old whole call's Read,
which includes argument evaluation. Actual call 413 and store 414 gain the
conservative call effects; other retained-body effects stay unchanged. Retain the
distinct RuntimeAbi type-policy dependency on the Math Type symbol; remove only
the Min method mapping/dependency authority.

Mandatory next batch obligation:

Group public-IR/effect/CFG gaps by shared mechanism with exact physical origins
and complete ownership. Calculate call effects from callee and operand evaluation.
Fix a mechanism for all eligible methods and independently review the batch
projection/dependency closure, not one hand-picked leaf at a time.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Preserve public C03 0.2 and Contracts 0.4.0. Batch admission must independently reconstruct the complete physical-to-canonical projection, exact roots, ownership, types, control flow, effects and dependency relations for every accepted scope. Producer body import, Verifier admission and emitted-module publication remain distinct outcomes. An admitted empty body or self-call is insufficient when CLR execution supplies lifetime, memory-ordering or intrinsic semantics. Route such unresolved contracts to their shared mechanism owner and retain their blocked behavior status. Keep private compiler mechanism revision distinct from a new orchestration revision that reuses the same compiled P/V binaries.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Profile27 independent scalar receiver proof

Keep public C03 0.2 and Contracts 0.4.0. A scalar's unique PrimitiveShape can own
exact physical member metadata; its instance this is a ManagedRef of that same
shape. Reconstruct the complete original PE/IL owner, receiver category/type,
actual generic arguments, box/constrained operands, original defensive copies
and initialization obligations independently. Do not introduce a second scalar
DefinedShape or reinterpret scalar receiver support as physical field layout.

Independently reconstruct every demanded physical slot row and its owner to
Signature/MethodBody dependencies. Keep original Object.GetHashCode managed IL
and verify the exact RuntimeHelpers identity-hash RuntimeAbi/catalog binding.
The five rehashed controls fail at THIS_TYPE, STATIC_DISPATCH_MISSING_DEPENDENCY,
DISPATCH_EXACT_PHYSICAL_SLOT_ROW, MISSING_DEPENDENCY and LOAD_TYPE, respectively.
No invalid target is emitted or executed, and no stale-hash/profile failure is
credited. The accepted 45-case/two-case gates and source snapshot are pinned in
the handoff; new transport/tool revisions require their own admission proofs.

## Profile28 independent initialization evidence

Keep public C03 0.2 and the existing effect/dependency vocabulary. Reconstruct
the original owner's BFI flag, static FieldDef identity, actual `.cctor`, strict
call trigger and per-IL-site origin from physical inputs. Inspect actual viable
value dispatch targets independently of transported rows or traces. A header
edge cannot replace the original consumer-site initializer dependency. Ordinary
callvirt effects conservatively include TypeInitialization; ordinary static
fields retain Throw and TypeInitialization, including address formation.

Seven distinct rehashed controls reject across eight Verifier attempts: missing
BFI-field closure, substituted dispatch origin, removed direct-call effects,
removed static-address effects, forged BFI metadata, wrong initializer link and
missing ordinal-leaf RuntimeAbi. The first driver run is incomplete because its
sixth expected guard was wrong; the next runs only that control and the seventh.
Keep their original mutations, rules, canonical hashes and scripts. Neither
invalid targets nor stale-hash/profile failures earn acceptance credit.

## Profile29 independent platform and resource evidence

Keep Count/HW platform declarations bodyless and independently reconstruct their
physical signatures, unconstrained owner binder, target software policy and
original call-site type/exception/RuntimeAbi dependencies. Original support
getters remain managed bodies. Four rehashed mutations reject at
PLATFORM_OPEN_TYPE_BINDER, MISSING_DEPENDENCY,
PLATFORM_VECTOR_EXCEPTION_SITE_DEPENDENCY and PLATFORM_MEMBER_PHYSICAL_DEFINITION.
They comprise four distinct controls and five attempts: the fourth first hit a
valid earlier guard than the driver expected, and only that identical canonical
input was repeated after correcting the expectation. Preserve both rounds.

The exact Count role now activates original resource-table verification even
without an SR lookup member; the incomplete first candidate remains preserved.
A separate copied-Runtime resource mutation was statically blocked by the fixed
trust path. No canonicalizer or Verifier ran and no rejection was observed; it
is an unexecuted resource-control gap, not semantic credit. Public C03 and this
task's authorization remain unchanged.

## Profile30 independent no-write intrinsic contract

Independently recover the physical SkipInit Out signature, exact method generic
formal and AllowByRefLike flag, caller-site identity and RuntimeAbi dependency.
Require a bodyless platform declaration. Four canonical mutations reject in four
attempts at PHYSICAL_PARAMETER_SIGNATURE, PHYSICAL_GENERIC_PARAMETER,
MISSING_DEPENDENCY and PLATFORM_MEMBER_PHYSICAL_DEFINITION, with no invalid
publication or target execution.

Retain the existing conservative Read/Write/Allocate/Throw/TypeInitialization
platform effect envelope as an upper bound. The exact borrow summary still has
no referent read/write/retention; it records only required writable permission.
Producer and Verifier reconstruct that permission independently from original
IL. The third readonly Ref-wrapper refusal observes propagation of the inner
Out requirement, not a memory write. Public C03 0.2 and the original task state,
authority and dependency edges remain unchanged.

## Profile31 exact byte-view and Vector-layout obligations

Independently retain the original byref signatures and method-owned generic
formals: ReadUnaligned is scoped ref-readonly Byte and WriteUnaligned is Ref Byte
plus Value T. Exact platform leaves have no managed body; physical CodeKind
ManagedIl describes provenance and does not choose emitted execution identity.
Vector's sequential two-field metadata keeps absent physical offsets absent.
The 16-byte and 0/8 positions belong to the target codec contract.

Every original Vector storage site requires its TypeShape and both physical-field
Signature dependencies at that IL origin. Four actual rehashed controls reject
changed Read modifiers, a substituted Runtime role, forged physical offsets and
a header-origin layout edge. The earlier selector-driver failure is separate
and ran no canonicalizer or Verifier. Preserve exact owner/staticness for readonly
constructor authority and actual RequiredWrites through Ref summaries. The
accepted31 checkpoint changes no public C03 0.2 or platform ABI 0.3 declaration.

## Profile32 pure size expressions and physical layout dependencies

Represent sizeof as the common TypeOperationExpression with its exact original
type operand, no value input, Int32 Value result, Unchecked mode and EffectsNone.
Preserve the difference between type-owned VAR0 and method-owned MVAR0, including
physical owner identity, flags32 and actual closed substitutions. Generic-call
layout dependencies belong to the original consuming IL site; a matching
method-header edge does not satisfy that obligation.

Independently reconstruct an enum's actual value__ Signature and the exact
Vector TypeShape plus both physical-field Signatures. The four actual rehashed
controls reject another owner's sizeof formal, deleted flags32, removed enum
storage Signature and a header-origin Vector field edge. Original SizeOf remains
a generated managed body, and runtime finite-domain failure does not change
its execution identity into a platform leaf. No public C03 0.2 schema, task
state, product authorization or existing dependency edge changes.

## Profile33 portable bodies retain original operations and origins

No public C03 schema extension represents BitCast. Its original body retains
both sizeof operands with different MVAR ordinals, the existing TypeOf
projections, ordinary calls/branches/EH, private value-copy cell and copied
return. Exact generic-formal flags and layout dependencies derive independently
from physical metadata and original consuming IL. The true VectorCopy site is
IL101 with Vector<!!0>,Vector<Byte>, not a fabricated closed call.

Four actual semantic controls reject swapped sizeof operands, deleted flags32, a
field Signature relocated to a header and bodyless Runtime reclassification.
Their earliest rules are VALUE_SIZEOF_PHYSICAL_OPERAND,
PHYSICAL_GENERIC_PARAMETER, GENERIC_ARGUMENT_LAYOUT_SITE_DEPENDENCY and
DISPATCH_REQUIRED_ORIGINAL_BODY. All four are rehashed semantic refusals with
zero invalid-target execution. Original body identity also survives the separate
eleven-pair Runtime boundary; its exact refusals do not reclassify BitCast as a
platform leaf. The first host failure and full-file authority repair are
separate driver evidence. Accepted33 now freezes the exact deployed files; the
graph and packets bind the published Design revision in the handoff.

## Profile34 existing layout records and exact-site proof

Keep public C03 0.2 unchanged. Original fixed-vector DeclaredSize, readonly
fields, generic owners and null ByteOffset records describe physical metadata;
derived storage coordinates remain target policy. Recursive original-site
TypeShape and field Signature edges cover every child payload, including the
Vector64 UInt64 leaf. General dependency membership has no authority to replace
those site origins.

The final Verifier indexes only the existing full-framed consumer/provider/kind
membership predicate. All original dependency rows, content hashes and exact-site
checks still run. Four rehashed controls reject forged size, relocated deepest
field origin, altered physical In signature and wrong Avx role. Product task
state, dependencies and implementation authorization are unchanged. Accepted34
freezes the exact deployed revision. Its Design binding completed; the current
leading binding identifies the maintained contract.

## Profile36 public C03 0.3 and independent readonly-data proof

Adopt the explicit public `FieldOperand(FieldReference)` operand and update the
schema/contract identity consistently. It names metadata without field value or
location evaluation. The exact `korda.il/rva-data-reference/1` expression carries
FieldOperand plus TypeOperand, a ManagedRef result, Unchecked mode and no element
read/write/initialization effect. Preserve original ldtoken origin separately
from the original CreateSpan call origin of the derived count and constructor.

Independent verification must reconstruct complete PE bytes, provider interval
ownership, field/scope and nominal element identity, count, constructor binding,
source/evaluation order, real metadata and consuming-site dependencies. Rehashing
changed canonical data must not bypass those semantic checks. Keep InitialData
bytes and hash exact, including trailing bytes. A blob is metadata only and
cannot enter ordinary locals, parameters, returns or the executable type universe.
The module-static readonly Ref ABI witness does not weaken RequiredWrites,
borrow lifetimes or ordinary readonly-call rules. Preserve all previous byte-offset
and recursive layout obligations under the new schema. No projected helper body
or whole-source execution credit follows from admission.

## Profile37 existing C03 schema and exact scalar-role proof

Keep public C03 at 0.3 and all 16 declaration source files unchanged. Represent the
exact physical Sqrt declaration with ManagedIl code kind, the separate InternalCall
flag, managed execution mode and null Body. Bind only scalar.sqrt-f64/version 1/ABI 0.3
through existing runtime catalogs, preserving exact original signatures, dependency
origins, source/evaluation order and conservative common platform effects.

The independent Verifier reconstructs original physical owner/method/parameter and
attribute rows without calling Producer's matcher. Erasing InternalCall after
rehashing must reject at PHYSICAL_METHOD_EXECUTION_HEADER; substituting the exact
role must reject at PLATFORM_MEMBER_SOURCE. These two actual semantic controls
produce no Consumer publication or target execution. Keep ordinary lookalikes and
MathF outside the exact role. Do not synthesize a managed Sqrt body or erase its
InternalCall flag to import original prime algorithms. No public schema extension,
receiver policy widening or product authorization follows from this bounded role.

## Profile38 unchanged C03 and independent clone call proof

Keep C03 0.3 and all 16 declaration sources unchanged. Original MemberwiseClone
06000633 retains FamilyOrAssembly, ManagedIl and FlagsNone metadata with null C03
Body; independently prove the raw signature, 68-byte body/locals and both real
attributes. Do not invent InternalCall metadata to represent the platform service.
The exact role is object.memberwise-clone/version 1/ABI 0.3 under korda.platform.bcl.

Verify DirectInstance receiver-only evaluation exactly once, zero explicit/type
arguments, Object result, conservative platform effects and both caller NRE
TypeShape/RuntimeAbi edges. Reuse independent complete physical class-field checks;
Producer allowlists are not proof. Rehashed mutations must reach exact header,
role, effects, evaluation-order or dependency semantic refusals. The ordinary
Array upcast repair proves only three exact nominal relations; unchanged no-Throw
Conversion checks must reject an unrelated Node target. No negative control may
reach Consumer or target execution.

## Profile39 physical own-slot proof and monotone executable-body demand

Keep public C03 0.3 and all sixteen declarations unchanged. Independently prove
exact CoreLib Object.ToString identity, original prefix/type/member operands and
unique physical own override through class ancestry/MethodImpl. Retain the exact
DispatchKind.Constrained ManagedRef receiver and original evaluation/origin.
The Object declaration needs Signature at the own call, even when another use
requires its original body. The selected override needs a real MethodBody, dispatch
row, layout and full borrow summary. Reconstruct the complete demand/body set from
physical PEs and roots; metadata-only requirements must never downgrade executable
root/direct/reference demands. Body null is not an invented platform mapping.

Preserve conservative global physical closure and selected-target readonly/borrow
checks. Six canonical controls reach exact receiver, row, body, physical-header,
evaluation-order and cctor-dependency refusals. An omitted body's old MethodBody
edge digest is retained because no replacement body exists; reject its missing
physical body before digest admission. Equivalent enum spelling must not be
mistaken for an extra semantic mutation. Mixed slot/executable-base upgrades are
source-reviewed; the finite 9/65 gate is not a complete new base-body execution suite.

## Profile40 independent physical storage and SSA proof

Keep public C03 0.3 and all sixteen declarations unchanged. Independently reconstruct
the original five-instruction allocation/constructor pattern, execution header,
InitLocals, element layout, exact product, actual SSA capture and original count.
The existing frame-storage-reference intrinsic retains Value/Type/Boolean operands;
own allocation effects are Allocate | Throw, and the captured-size read contributes
Read. Require exact transitive Read | Allocate | Throw and the original managed
ref-constructor MethodBody/dependency. No slot, physical-body-present or pointer
constructor flag grants executable-body credit.

Preserve the six single-cause rules for InitLocals, wrong same-native-type capture,
same-width element substitution, changed count, duplicated allocating store and
omitted ref-constructor dependency. Reconstruct complete canonical transport and
applicable body digests without disguising invalid C03 as a target test. The six
actual controls stop at Verifier, with zero Consumer or target execution.
