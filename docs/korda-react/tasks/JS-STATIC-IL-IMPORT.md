# JS-STATIC-IL-IMPORT — decode, verify and freeze official emitted bodies

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Implement the proposed 0.4.0 declaration contracts from Design `becba34ecf8c7d369d65f2c0dcfabca9a819fc22`.
`public-contracts-core.md`, `public-contracts-backend.md`,
`compiler-frontend.md`, `language-implementation.md`, `runtime-semantics.md`
and `language-validation-round2.md` define the shared data and experimental limits.
Contracts: JS-C01, JS-C02, JS-C03, JS-C05, JS-C13. Linux is the only build-host scope.

Start dependency: **JS-FOUNDATION**. Foundation seeds the actual declaration
assembly, project registrations and fixture protocols; it implements no domain
algorithm. Work may begin using those real interfaces and independently verified
frozen inputs. No duplicate BoundModule/TypeId/runtime ABI is permitted.
Acceptance dependencies: **JS-DECLARATIONS, JS-IR, JS-VALIDATION**. Acceptance consumes their actual
modules. A mock run cannot establish generated C# language coverage.

JS-FRONTEND owns source binding, pre-Emit plans and Emit invocation.
JS-DECLARATIONS owns declaration/metadata normalization; this packet owns binary
body decoding, verification and canonical region import. JS-PORTABLE-IL owns the
optional dynamic loader/executor and consumes this verified-body contract.

## Exclusive files

- `src/JavaScript/Korda.JavaScript.Frontend.IL/**`
- `tests/JavaScript/StaticIlImport/**`
- `tests/JavaScript/Conformance/Fixtures/static-il-import/**`

The shared contract declaration files retain their separately named original
owners. This packet does not edit project/solution registration, another domain's
algorithms, graph, conformance runner or registry. JS-INTEGRATION owns final joins.

## Mature source and adaptation

Roslyn 1324e1d34a0490454837a22370e75bbaeecffb87 MethodCompiler and Emit
supply synthesis through the public package; do not fork them merely to print JS.
Runtime deae2e32bf0e018e09d64597b7c59b62b73bb3ce
`src/coreclr/tools/Common/TypeSystem/IL/ILImporter.cs` FindBasicBlocks,
FindJumpTargets, FindEHTargets and ImportBasicBlock supply block/region worklist
principles. `ILReader.cs`, EcmaMethodIL, SignatureDecoder, ILVerify and
UnsafeAccessors.TryGetIL are MIT sources. Preserve source/test provenance and
separate reference-only metadata from executable implementation bodies.

## Concrete algorithm and handoff

1. Decode untrusted PE with checked section/RVA/heap/token ranges. Parse MethodDef,
   MemberRef, MethodSpec, TypeSpec, standalone signatures, ordered custom modifiers,
   vararg sentinel, local signatures, method implementation flags and immutable RVA
   bytes. Normalize identities by module/load scope, not file hash.
2. Implement IStaticIlVerifier.Verify(DecodedIlMethod, ISymbolResolver, cancellation).
   Construct boundaries including every EH start/end/filter/handler. Verify operand
   widths, target alignment, prefix consumers, maxstack and compatible typed stack
   merges. No branch may jump into a protected region/filter or into a prefix tail.
3. Preserve value/ref/native-pointer/function-pointer categories, exact element
   type, readonly and lifetime. Use canonical merge locals for stack values at CFG
   joins; put edge assignments on the corresponding edge, preserving evaluation
   order and struct copy semantics. Never infer a managed type from JS values.
4. Build a properly nested region interval tree, preserving source clause order.
   A filter produces FilterPlan(Body, BooleanResult); normalize its CLI Int32
   truth to Boolean, and do not turn endfilter into method Return. Attach
   finally/fault separately and compute GotoStatement.ExitRegions. Verify the
   protected/filter/each-catch/finally/fault arm path as well as EH IDs; a branch
   into another arm of the same exception region is also illegal.
   Structuring may keep labels/gotos or recognized loops, but CFG and region tree
   cannot both be independently mutable authorities.
5. Import every accepted opcode into concrete canonical expressions/statements.
   Calls retain MethodReference generic arguments, dispatch and constrained type.
   Box/unbox, checked arithmetic, stores/copies and side effects remain explicit.
   Preserve true UTF-16 ldstr units, float bit patterns and source/binary origins.
6. Consume source semantic plans only through validated exact marker identities.
   Match payload/source hash and each carrier use, then emit the owning native IR
   node. Reject missing, duplicated, stale or unconsumed plans. PDB spans supply
   debug origins; they do not correlate erased native argument presence.
7. Freeze canonical BoundModule, validate type/node/region references and capability
   set, and feed an independent canonical consumer. Bind its proof to canonical
   bytes, the full exact-member resolver/reference closure and contract binary;
   reject post-verification catalog changes. Compare full ModuleIdentity, SymbolKey
   and closed arguments, never only canonical display text. Retain real emitted synthesized
   closures/records/async/iterator bodies. Runtime methods/externs need a registered
   exact implementation; they never become fabricated empty bodies.
8. Share this static importer with binary admission and portable dynamic loading
   through the canonical service boundary. Normal source output stays static JS;
   a runtime IL executor is not this packet's output.

## Required positive, negative and combination fixtures

| Input / operation | This packet's actual producer gate | Downstream execution gate |
| --- | --- | --- |
| Real checked add plus ref mutation | BinaryExpression CheckedMode and managed-location store survive actual Emit/import and independent canonical verification | JS-LANGUAGE-COVERAGE compares real JS with .NET through accepted numeric/location/backend modules |
| Same source call with omitted / explicit default native arguments | Different durable source-presence plans, equal pre/post-rewrite .NET behavior and exact canonical marker consumption | JS-INTEROP proves native arity with the real boundary/backend |
| Loop with nested try/finally and outward goto | Canonical Loop/RegionBody/Leave arm/exit paths are independently verified | JS-LANGUAGE-COVERAGE proves cleanup exactly once with actual EH/lowering |
| Filter invoking a throwing callee | Boolean filter result and FilterBarrier remain explicit with valid region references | JS-LANGUAGE-COVERAGE proves exception search and filter effects |
| Actual Roslyn MoveNext with await in finally | State fields/calls/EH imported; synthetic completion catch and pending transfer remain explicit | JS-LANGUAGE-COVERAGE joins real async/task/runtime execution |
| Branch into operand, conflicting stack types, malformed EH ranges or orphan prefix | Deterministic IL verification diagnostic and no accepted canonical output | No runtime execution is required for this refusal |
| Lone-surrogate string and Char RVA data | Exact units survive actual decode and canonical transport without replacement | JS-LANGUAGE-COVERAGE validates actual emitted JS strings/storage |

Each generated case records original source, .NET control, compiler/profile/body
hashes, canonical IR verification, emitted output and actual runtime/provider
closure. Preserve failure observations before repair. Record method/member IDs
and scenario IDs separately from input permutations, variants and assertion count.
The component lane may validate an owned artifact; only the generated lane may
claim C# -> IR -> JS behavior. Negative input must produce a structured diagnostic
at the responsible boundary, not an unexpected host exception.

This packet accepts the real source/Emit-to-canonical producer and independent
verifier, not a complete JS execution stack. The downstream gates in the table
consume these same fixtures and exact artifacts. They are not additional acceptance
dependencies here: adding frontend-dependent runtime/interop edges would create
a cycle. Do not create a second emitter/runtime to satisfy a producer fixture or
label a substituted module consumer as generated-JS coverage. The runner records
the module lane and source/Emit/canonical provenance explicitly.

Future commands:

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/StaticIlImport/StaticIlImport.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite static-il-import --configuration Release --require-generated
```

These are implementation acceptance commands, not a claim the product projects
already exist. Use the named pinned upstream tests and add the adversarial
combinations below; do not substitute only the research happy-path examples.

## Costs and completion gate

Decoder/import work is O(bytes + nodes + edges) apart from bounded fixed-point
joins; report peak per-method stack/region storage. Acyclic small methods do not
need per-instruction dispatch in final output. Canonical freeze must be tested on
real generated methods containing loops, locations, filters/finally and async
state, not only hand-created records or serializer roundtrips. Fail a >15% same
fixture CPU/allocation regression unless reviewed with measured evidence.

Completion requires source/license mapping, exact implemented symbols/shapes,
actual command results, unresolved branch/member inventory and independent peer
review. Research experiments do not authorize product implementation. Any real
platform constraint requires a precise failing operation plus tested alternate
routes; difficulty is not evidence of impossibility.

## Research evidence now available

R2-L16 actually converts nine emitted source methods to the compiled public C03
records and executes an independent C03-only consumer: 337 expressions, 40 region
bodies, loop/ref/filter/finally and two scheduling effects. Eighteen inputs and
three controlled async snapshots match .NET; fifteen boundary mutants are refused.
This is module-plus-resolver closure evidence, not all-opcode completion. Ordinary
loads/stores conservatively retain Throw until a proof narrows their effect;
unrepresented unsigned/unordered operations fail rather than becoming signed.
The detailed source/negative cases and hash obligations are in the Design ledger.

R3-L02/L03 add actual managed calli paths using the framework's
StandaloneSignature decoder, with exact parameter/return/modifier/convention
facts and no runtime IL interpretation. R3-L05 exposes covariant return
MethodImpl rows that GetBaseDefinition alone misses; retain and resolve those
explicit mappings. Module initializers come from the actual PE module cctor.
Conversion operator identities include return type, and same-width integer stack
categories must normalize to declared signedness at typed call/store boundaries.
These are bounded CFG execution results; they do not extend C03 coverage until
the canonical producer, compiled verifier and independent consumer execute the
same shapes. Invalid stack merges, prefix consumers and all-opcode canonical
admission remain required gates.

## Round-three admission and canonical increments

Design R3-IL01 patches 19 actual PE bodies/headers/EH tables and sends them through
the shared binary importer: all are rejected before publication, 17 at typed
admission and two at checked decode. The unchanged control succeeds. The pinned
Runtime ILVerify independently reports 16 negative diagnostics, two tool
exceptions and one missed growing-stack backedge; these outcomes remain
distinct from the shared gate. Its 31 positive-PE observations include explicit
unsafe/calli verifier limitations and do not claim universal verification.

R3-C01 then extends the real public canonical path from 18 to 65 source inputs,
adds 13 boundary negatives to the original 15 and 26 type/receiver/ref consistency
controls after three real review false acceptances, and integrates C03 artifact/proof
publishing with the shared compiler. Its 29 methods contain vector locations,
exact literal bits, conversion/copy and switch/cctor behavior in addition to the
original EH/async corpus. Nine separate ref-return/reassignment inputs also pass.
An explicit producer Boolean-to-Int32 conditional replaces a wrongly typed store;
source/DLL build manifests prevent a failed rebuild from silently running an old
verifier. A second independent review's wrong constant payload and omitted Load
are rejected by explicit admitted payload/operator/category rules. Fifty-eight
new controls bring the canonical boundary corpus to 112; 224 new actual operator
inputs pass both typed variants and both C03 formatting variants. Actual generic
ownership remains rejected; the broader
typed importer is still not an all-opcode canonical implementation. The evidence
ledger separates the two C03 formatting variants from typed optimization.

## Round-four original-IL and cross-module canonical increment

Consume Design `il-closure-validation-round4.md` and
`bcl-closure-round4.md` at this packet's pinned Design revision. The new Linux
research compiler is rebuilt from the formal algorithms, directly emits public
C03, and has a separately compiled verifier and a C03-only static JS consumer.
The two-/three-assembly generic-field and same-name FieldDef cases are actual
source executions; twelve BitOperations and fifty-two additional scalar methods
use original implementation IL. Wider scanned dependency counts are not executable
coverage. Ordinary and compact Babel output are printing variants, not optimizer
proofs. Preserve each publication's exact contract/provider identities.

Implementation must retain these concrete repairs and acceptance inputs:

- Resolve roots by complete parameter **and return** signature. For an explicit
  path already loaded by the host, require exact assembly identity and PE-content
  agreement before reuse; reject conflicting revisions.
- Resolve actual declaring-module ownership for methods, fields and cctors.
  Primitive CoreLib types can own static definitions despite PrimitiveShape;
  do not invent a DefinedShape merely to satisfy the implementation.
- Keep CLI stack-category joins in the IL verifier. The public C03 boundary uses
  exact semantic types and explicit width/signedness/Boolean conversions on
  arguments, fields, locals, merge stores and returns. Preserve the real
  Int32-return-to-Boolean-signature false acceptance as a required negative.
- Import required cctors for static calls as well as field accesses. Share open
  generic bodies while retaining closed MethodSpec and FieldRef arguments.
- Retain the six actual malformed-PE controls and distinguish the valid
  try/catch method's new-compiler profile refusal from CLR invalidity. Normalize
  resolver exceptions into product diagnostics; the bounded experiment's host
  exception text is not the final public diagnostic API.

These additions change no start/acceptance dependency, product authorization or
ownership. The remaining full opcode, EH, lifetime, custom-modifier, dynamic
reachability and broad canonical integration obligations above still apply.

## Round-four real value and location import

Consume Design `runtime-generated-values-round4.md` at the pinned revision. Its
new optional `r4-static-values-c03` profile imports actual static managed method
bodies; an omitted profile keeps the scalar route. The six-entry fixture has
eight actual method bodies, eleven fields and 1,355 public expressions. All 120
inputs match the exact emitted PE in both JavaScript printing variants. Separate
new fixtures add five default/live-location observations and five three-module
layout-closure observations; none is a new BCL member.

Lower ldloca/ldarga/ldflda into exact public Locations, initobj into Default plus
Store, instance fields into FieldExpression and typed Load/Store, and admitted
Int32 indirect operations into the same location chain. Preserve copies at local,
nested-field, by-value argument and return boundaries. The public representation
and generator must carry CopyRequired/CopyExpression semantics; authored JS value
clients do not satisfy this import gate. The initial ldloca, ldarga and stind.i4
refusals remain separate evidence from their later implemented paths.

Read raw layout kind/pack/size/offset declarations from the actual PE. Add value
TypeShape dependencies from fields, signatures and body type uses, including
closed type arguments. The real App/Middle/Leaf failure showed why a field's
nested value-layout provider belongs in the executable module closure even when
App never directly reads that nested field. Missing providers must fail admission
or registration before managed execution, with no partially installed generation.

Keep legitimate unsupported CLI separate from malformed IL: managed references
across CFG merges and byref call/return signatures execute in the native controls
but remain explicit profile refusals. Constructors, virtual/class operations,
arrays, EH and async are not admitted by this result. Only the current session's
source, C03, malformed-IL and transaction gates are replayed; historical language
counts and product authorization remain unchanged.


## Round-four original arrays and closed cache import

Consume Design `runtime-arrays-round4.md` and `bcl-array-cache-round4.md` at the
pinned revision. Optional `r4-static-arrays-c03` imports the original Array.Empty,
EmptyArray<T> initializer and Enumerable.Empty bodies through the common public
RegionBody route. The original twenty roots/fifty observations, additional
95 array/address/String observations and four closed-entry observations execute
against their exact stage PEs in both static JavaScript formats. Existing B07/B11
member evidence is not counted again as new historical-union coverage.

Keep the actual first ldlen refusal: the first thirteen-root request stopped at
its first method and produced no canonical artifact. Lower admitted array
operations using existing array/location nodes and versioned intrinsics. Length
has NativeUInt type. Capture real IL evaluation order, with the ldelema address
check emitted at address formation and stelem checks after the RHS stack value
has been evaluated. C# source expectations do not replace actual operand tokens,
MethodSpec/TypeSpec/FieldDef resolution or original managed method bodies.

Static-field access retains its closed initializer. Ordinary static method entry
forces initialization for a type without BeforeFieldInit; the selected target
policy does not force a BeforeFieldInit initializer from the method alone. The
initial overconservative closure's Enumerable-cctor ldstr refusal is retained
without labeling that permitted eager policy CLR-invalid. No BCL name shortcut
replaces the admitted original initializer body.

Preload explicitly named fixed provider PEs with full-identity/content checks;
do not rebuild old preparation PEs merely to resolve a cross-module call.
Assemble exact public dependency edges for calls, fields and recursive type uses,
then bind their documented content domains. Keep the physical raw-IL ledger
separate from public semantic-body hashes. Refuse unsupported multidimensional
arrays, broader byref/lifetime operations, class allocation, virtual dispatch,
EH and async until their own real import paths pass. Task status is unchanged.

## Round-four original constructors and direct instance bodies

Consume Design `runtime-managed-objects-round4.md` and
`bcl-managed-reference-round4.md` at the pinned revision. Optional
`r4-managed-objects-c03` now imports the original Tuple constructor/getters and
Object constructor through public RegionBody, with no authored replacement
body. The original two roots/eight records and independently authored 179
class/call/constructor-failure records match their actual fixed PEs in both
static JavaScript formats. Nine separate owner development records include the
retained Boolean-origin arithmetic/CFG failure and its same-PE repair. Appendix A
preserves complete operations, ordered inputs and expected outcomes.

Preserve instance HasThis in canonical signatures, map IL argument zero to exact
ThisExpression, and keep declared parameter ordinals separate. NewObject uses
the real nonstatic constructor, exact closed result owner and ordered arguments.
DirectInstance carries a separately typed receiver. For nonvirtual callvirt,
capture all operands and emit the explicit receiver check after argument effects;
plain call must not acquire that check by accident. The independent five-opcode
PE pair establishes the observed nongeneric distinction. There is no generic
null-this conclusion; the narrow literal-null check does not cover that dynamic
domain.

Retain exact declared field owners and substituted bases, original InitOnly bits,
all real constructor-body dependencies and generic CopyRequired/CopyExpression
boundaries. Inference and emission must use the same CLI arithmetic promotion and
merge fixed point; Boolean field storage itself remains Boolean. Separate strict
type initialization from ordinary reference-class instance calls and preserve
constructor side effects when a later operation throws.

The initial constructor proof handles a bounded straight-line pattern with
tracked this and a terminating base/delegating chain. Broader constructor CFG,
interface/virtual dispatch, value-type instance calls, byref ABI, EH and async
remain separate gates. Author 29 C03 controls and 52 Runtime observations were
executed; prepared independent new admission materials were not. The independent
positive BCL join adds four keys/four rows to the historical union, without
claiming that the whole union ran on this current core. Product authorization,
task status and dependencies remain unchanged.

## Round-four original interface metadata and executable body closure

Consume Design `runtime-managed-interfaces-round4.md` and the phase-two section
of `bcl-managed-reference-round4.md` at the pinned revision. Optional
r4-managed-interfaces-c03 imports actual ITuple/alternate/null paths and lawful
polymorphic C# PEs through public C03 and static JavaScript. Abstract declaration
RVA 0 is not an executable body; the original Tuple private Length body and
constructor dependencies remain real imported IL.

Read declared InterfaceImpl rows from PE metadata with exact TypeDef/TypeRef/
TypeSpec resolution. Compute demanded effective bindings on the pinned runtime,
including implicit implementations, inherited mappings and overrides behind an
interface; label those bindings as effective, not invented raw MethodImpl rows.
Drain new body requirements and receiver bindings to a stable finite closure.
Pin the actual reflection/runtime dependencies used for this extraction.

Derive each explicit body discriminator from every raw MethodImpl declaration
resolved in that body's owner context. Preserve complete module-qualified
constructed interface signatures, stable sorted framing and HasThis. Detect
one semantic key reaching distinct physical MethodDefs rather than silently
dropping a body. Tokens identify revision-local physical rows; PE body edits
must not become new logical identities. The retained cross-v1 execution failure
and fixed cross-module providers establish this requirement.

Capture receiver and argument effects before the interface invocation and its
null check. Select a real body using the actual receiver; no BCL name/constant
shortcut or universal IL interpreter is accepted. Final independent execution
covers 244 records, with three separately authored shared-body inputs also
independently replayed. The DefinedShape visibility correction is limited to
the new profile and retains nonpublic ITupleInternal as Assembly. Default/static
abstract interface methods, generic interface methods, variance, constrained or
boxed receivers, general class-virtual calls and generic-owner token-collision
research remain separate gates. Authorization and recorded status are unchanged.

## Round-four exact generic declaring-owner lookup

Consume Design `runtime-generic-owners-round4.md` at the pinned revision.
The actual fixed-PE `OwnMember` and `OwnField` imports failed because inherited
members from distinct modules shared one numeric metadata token. `BaseMember`
already passed. Treat the two failures as legal-input producer defects; neither
published C03 or reached the verifier/JavaScript. The common correction in
`FieldKey` is not a third independently observed failure.

Normalize constructed members through their actual `DeclaringType` definition.
Search only its declared members, with exact declaration type, module and token.
Do not select the definition from `ReflectedType` or the runtime receiver.
Keep method-generic-definition normalization before owner normalization and retain
constructors through `MethodBase`. Preserve the raw field owner's closed arguments
when constructing a public field reference. Tokens remain physical selectors;
the module-qualified public semantic key does not acquire tokens or PE hashes.

Only Producer source and executable changed. Contracts, public wire, verifier,
consumer, runtime and recipe remain unchanged. Owner and independent same-PE
nine-record executions passed; the owner ten-source affected replay used freshly
emitted PEs and retains that different identity boundary. Independent existing
611-record fixed-PE replay passed, and 152 files across eighteen publications
matched the preceding interface candidate byte for byte. These are finite
research results, with no new BCL-member credit or product authorization.

## Round-four rebuilt finite importer and generic null-receiver evidence

Consume Design `runtime-rebuild-generic-null-round4.md`. The rebuilt single
Contracts assembly contains the unchanged 807 public types with a new
DLL identity; C03 remains wire 0.2. The new `rebuild-01-managed-i32` implementation
is independently evidenced and does not inherit the preceding compiler's
611-record results or its broader supported profiles.

The current route resolves original PE members and imports actual RegionBody
records. Exact declared-owner lookup uses the declaring generic definition,
DeclaredOnly, module and token; tokens remain physical selectors. Compile-time
stack propagation, captured operands and typed CFG spills feed the common public
IR. The original Object constructor is an imported body. Independent same-PE
execution passes 33 records in native .NET and each static JavaScript format,
with 202 actual body calls per JavaScript format. The author separately executes
the same nine owner inputs through real Roslyn Emit; this adds no input definitions.

For nonvirtual callvirt, capture the receiver and every argument before the
explicit nonnull operation. Direct call must not gain that check. The observed
generic null receivers reach a body that reads neither this nor its type context;
retain that exact body/runtime scope instead of inferring general CLI validity.
A separate typeof(T) derivative has 24 actual native observations. Both derivative
PE imports actually stop at ldtoken with a profile refusal, without C03, proof or
JavaScript. Native success does not close that import boundary.

Preserve the initial missing child-effects defect and the final Verifier's
CHILD_EFFECTS rejection of its old canonical. Distinguish that Producer defect
from overstrict Verifier development rules, environment approval rejection and
compiler warnings. Recipe 2 repeats the same 33 fixed-PE inputs after binding
actual emitter package contents; it adds no distinct coverage. Product task
status, authorization and dependencies remain unchanged.

## Fourth-round typed original-package subscription evidence

Design `runtime-native-subscription-round4.md` records the current finite research route.
Consume the actual ldftn plus exact runtime delegate constructor into the public
DelegateExpression and import the original callback IL body. Resolve only the
exact generated facade/InternalCall and runtime Invoke declarations. Produce a
public NativeCallPlan with caller-owned evaluation nodes and semantically joined
ABI-owner conversions, with explicit body/signature/native-binding/PublicAbi/
RuntimeAbi/type-shape dependencies. The former profile's actual ldftn refusal is
retained; no arbitrary function pointer or NativeInt execution is admitted.

This adds bounded research evidence and required implementation behavior; task
status and product implementation authorization remain unchanged.

## Fourth-round generated callback-fault evidence

Design `runtime-native-callback-faults-round4.md` records the new finite execution evidence.
A new fixture is compiled once; both the CLR reference and the fresh generated
route consume the same fixed PE. Preserve the actual mutable-field loads, signed
div at IL offset 37, and pre-/post-fault stores. The accepted C03 origin joins that
PE, MethodDef and IL offset; seven roots reach nine real bodies. No explicit throw
or EH region is imported by this fixture, so it does not close EH import gates.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round generated managed-EH mechanism

Design `runtime-managed-eh-round4.md` records the current finite generated mechanism.
Import actual MethodBody.ExceptionHandlingClauses and original IL through the
existing public C03 nodes. Group only equal protected intervals; preserve ordered
clauses, nearest enclosing arm, original branch targets and exact MethodDef/IL
origins. Filter/catch entry stack values originate from their declared exception
local. endfilter/endfinally use arm-local synthetic completion labels; leave
clears the stack and records the exact inner-to-outer exit path. Preserve the
actual InitLocals initialization before executable statements.

Retain the repaired .cctor import defect: reflection's IsConstructor predicate
does not identify the static constructor, so ConstructorInfo and staticness must
produce the exact StaticConstructor marker. Require the actual initializer and
exception policy dependencies. CoreLib method bodies, including Object..ctor,
remain real imported bodies with exact pinned PE/MVID/token checks. Fault and
async EH are explicit profile exclusions, not silently dropped clauses.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round managed/native exception composition

Design `runtime-managed-native-eh-round4.md` records the current finite research route.
Resolve actual native call operands from the frozen fixture PE to the supplied binding dependency's real member definition. The independent verifier reopens the IL call token and requires the same full managed symbol as the selected binding. Include state and exact Exception TypeShape/RuntimeAbi dependencies and real helper Signature/RuntimeAbi dependencies even when the caller happens not to catch Exception. Returned native callables require the same explicit wrapper closure.

Preserve unchanged fixture bytes, complete managed symbols and original body instructions when substituting the explicitly compatible binding dependency. Physical header parameter origins and MethodDef rows belong to the new publication and must be recorded rather than copied from the old PE. Authored direct calls to boundary helpers remain refused.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round generic lifetime import boundary

Design `runtime-generic-lifetime-round4.md` records this staged input and Producer evidence.
Preserve actual declared InterfaceImpl rows in PE order and recursively close inherited interface declarations with the real owner context. Do not replace those rows with a transitive reflection list or erase them to pass the finite profile. The same-PE study retains the predecessor interface refusal and the successor ceq refusal before producing nineteen real bodies. General reference equality must handle erased object upcasts with existing typed reference conversions, without recognizing fixture names or replacing original provider IL. Producer output still requires independent admission.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round shared static switch and EH recovery evidence

Design `switch-eh-recovery-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.

The current shared switch/EH recovery imports one real InlineSwitch table at IL86 with ordered targets109/139/139/175, including duplicate139, and true default Next107. Preserve the exact selector capture, ordinal/default edges and existing stack/EH joins in public C03; do not turn a table into synthetic If origins or shortcut default107 directly to its later route217. Eight sealed inputs now traverse this current Producer and accepted generated path, without new historical switch-language or BCL credit. Cross-block incoming selector values and residual stacks remain outside the admitted finite selector profile.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round saved-field and value-receiver evidence

Design `switch-state-flow-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.
Import real Struct ldarg.0/ldloca as referent Locations, initobj as TypeOperationExpression with TypeOperationKind.Default plus Store at the actual physical origin, ordinary Struct reads as copy-required captures, and DirectInstance calls with the writable receiver category. Exact TypeShape/all-FieldSignature closure applies to real and synthetic locals and explicit ByValue copies. Do not weaken existing class receivers or transfer Locations through unsupported block/EH entries. Preserve the full actual field inventory and precise binary origins.

FieldState saves State into Int32 local 0 before normal protected entry, overwrites State inside the try and switches on the saved scalar. Actual switch destinations are 55/81/81/110 and default 53, with public BreakTarget 54. The current C03 has four copy-required Loads/four Stores/zero CopyExpressions. General byref, wider value flows and generated by-value argument/result evidence remain separate obligations.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round ordinary argument and return value copies

Design `value-copy-boundaries-round4.md` records finite current-core execution
and its remaining source/metadata obligations.

Qualify the actual fixed PE before importing ordinary value boundaries. Run has two physical Pair locals, Pass has one, and the helper return stays on the evaluation stack across trace operations. Run dup/stloc.1 at IL 100/101 stores the detached copy; its writes at 107/116 target local 1 while ResultA/B reads at 159/169 use the retained helper result. Import the call once and preserve its evaluation order rather than reconstructing three source-named locals.

Match ordinary parameter/return signatures, initobj, local loads/stores, address/value receivers, exact FieldDef operands and CopyExpression call/ret origins. Keep InitLocals initialization separate from explicit initobj. Preserve the original over-specific three-local qualification stop and successful same-PE continuation; it was not an admission failure. Do not rewrite the PE or frozen expected rows to suit the importer's shape assumptions.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original C10 disposal component

Design `c10-dispose-component-round4.md` records the exact original-PE
component, completed independent evidence and remaining acceptance boundaries.

The exact original closure is c1/c3/c5/f8/f9: five bodies, 310 IL bytes and 115 physical instructions, from three constructor/instance/getter roots. Import the original MoveNext branches, actual await/resume and typed catch/leave structure rather than a hand-produced async body. Its sole try is [14,167), handler [167,192); this component has no switch or backward branch. The original MethodSpecs supply real closed builder/state/awaiter arguments, and MethodImpl rows select the actual state-machine bodies.

Independent admission projects every instruction into 351 reachable expressions and 115 recursive statements. Preserve stack captures, dup sharing, readonly constructor stores, struct-owned field addresses, receiver null checks and exact origin tokens/offsets. Five emitted bodies include SetStateMachine with zero actual entries in these cases. Broader old importer source is not inherited profile acceptance; ReadAsync, class-owned ldflda and loop projection require their own later work. F07/F08 are real normal-input Verifier failures, not negative-test coverage.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round explicit identity-tree representation

Design `identity-tree-round4.md` records exact structural identities,
completed codec and affected-component evidence, and remaining acceptance gates.

Derive the new identities during a fresh import of the same pinned PE and metadata universe. Explicitly classify owners, signatures, generic arguments and byref terms as structural children, and metadata names/arity/convention tags as text. Remove ambiguous all-string framing entry points so a missed callsite cannot silently wrap an already canonical child as text. The independent Verifier must reconstruct the same identities directly from physical metadata.

The retained C10 roots remain the original constructor, Dispose and CanRead; their closure remains five bodies / 310 IL bytes. Preserve actual MethodDef/raw signatures, bodyless MethodDef provenance, nested owners, real MethodSpecs, MethodImpl and IL projection. Old accepted C03 is a comparison source, not new compiler input. Any reordered public numeric IDs must be compared through full reconstructed identities. This adds no ReadAsync, backward-branch or malformed-input coverage.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Import the original four roots and complete eight-body closure directly from
the retained PE: 746 IL bytes and 267 physical instructions. Decode the real
Read MoveNext backedge and class-field address instructions, including their
original operands, exception regions and offsets. No method-name case, host
Read implementation, source reconstruction or old-C03 rewriting supplies this
body evidence. The byte-array overload remains outside the selected closure.

For class-owned ldflda, project an immediate typed receiver.nonnull capture of
the evaluated owner reference, followed by a live FieldExpression location.
Physical stack inference and public projection must agree at every instruction.
Every ordinary block edge is empty-stack in this finite profile; keep the real
cycle without unrolling or admitting general stack-carrying joins. Derive all
runtime member contexts and dependencies from the original calls.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

Import the selected original eight-byte, seven-instruction Math body through the
ordinary pending-method queue and BodyBuilder. Independently preserve signed ble.s
at offset 2, true target 6, false fallthrough 4, both parameter lineages and both
returns. Keep physical origins, stack/CFG coverage and no-locals/no-EH/
no-outgoing-call shape. The owner has no cctor. Unselected overloads and other
CoreLib bodies remain outside this permission. The original Read MoveNext call at
IL 250 resolves to that same method; no host Min or synthetic body supplies it.

Mandatory next batch obligation:

Execute automatic batches of at least 1,000 distinct real MethodDefs (first local
target 2,048 including at least 1,000 IL bodies). Drive ordinary import/projection
from the machine index; preserve each rejection at its actual stage. Fix shared
IL/CFG/initialization mechanisms and apply them to all eligible methods, without
simple-method/token whitelist expansion.

The first manifest is prepared, not executed: 2,048 distinct MethodDefs, including
1,895 managed IL bodies. Preserve the 196 unknown joins and full
physical-identity/context obligations; no author-only index check supplies
admission or execution credit.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Drive the fixed framework provider from data-defined physical roots through the ordinary pending-method queue and BodyBuilder. Share immutable PE/metadata inputs while keeping each root's mutable graph, limits, diagnostics and outcome isolated. Retain exact signatures, body headers, IL, locals, exception regions, physical origins and dependency chains. Classify actual failures by unsupported IL, numeric representation, generic context, dispatch, memory, initializer and host mechanisms. Preserve the raw first blocker and the limits of the observed closure; discovering one blocker does not prove the absence of later ones. A mechanism fix must expand automatically to all matching roots and their affected dependencies.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Profile27 integrated scalar receivers and Object hash

Consume the current `platform-bcl-integration-round4.md` and the maintained
handoff. Import ordinary scalar instance methods through the same pending-body
queue, preserving their exact CoreLib TypeDef/MethodDef, full original IL and
ManagedRef this. Keep PrimitiveShape as the sole scalar identity; receiver
storage does not grant raw backing-field or initializer permission. Recover
required scalar owner metadata from actual top-level generic type/method
arguments, concrete constrained operands and box tokens, not incidental return
or local scalar shapes. An existing platform member must still have its exact
physical signature and provider binding.

Retain original Object.GetHashCode IL and its actual call to the exact
RuntimeHelpers.GetHashCode(object) platform leaf. Resolve the original virtual
slot before classifying reference, true value override or existing-box payload.
Do not synthesize an Object header to omit the base algorithm, import a hidden
same-name method as an override, or convert a profile guard removal into fallback
support. Preserve whole-closure, initialization, source-origin and borrowed-this
projection checks. The 45-case gate and two-case array gate pass; Boolean's
original initializer and default ValueType hash remain actual Producer refusals.

The same 1,084 source-root retry next stops at original Vector<T>.get_Count
0600abc9 IL5 with SIZEOF_SCALAR_PROFILE. Investigate its real sizeof operand and
shared target representation contract without changing the roots or the original
LINQ algorithms. This research evidence does not change this task's authorization.

## Profile28 original scalar state and initialization closure

Import exact owned-scalar static FieldDefs and original managed `.cctor` bodies
through the existing physical metadata/body queue. PrimitiveShape remains unique;
this does not admit instance backing fields, RVA data or arbitrary scalar layout.
Preserve original field order, owner/type/modifiers and field-to-owner plus
consumer-to-owner TypeShape dependencies. A BFI method alone may omit an
untriggered initializer, while every actual static-field access retains it.

Reconstruct strict initialization for the actual static, constructor and
value-instance target at each original call site, including selected virtual or
constrained targets. Keep exact IL-offset origins and full original closure.
The final profile28 gate and evidence are in the maintained handoff; the earlier
Boolean refusal is historical. The whole 1,084-root retry still stops at original
Vector<T>.get_Count sizeof, with no later stage or root pruning. Product authority
and this task's original state/dependencies remain unchanged.

## Profile29 exact vector leaves and original closure

Recover the exact physical Count/HW MethodDefs, full signatures, owner binder
and original IL as platform provenance. The actual Vector<T> parameter has no
struct constraint. Keep original Vector<T>.IsSupported and Scalar<T>.IsSupported
managed bodies in the normal import queue; platform leaves receive no managed
source-body credit. Retain actual exception/type/RuntimeAbi dependencies at the
original caller IL site and activate original resource checks for exact Count.

The unchanged 1,084-root attempt passes the former Count sizeof boundary and
refuses original Vector<T>.get_Indices0600abca IL7 calling Unsafe.SkipInit06008289.
Preserve its newobj/throw intrinsic placeholder without treating it as portable
implementation or replacing the whole caller. The next common mechanism must
supply the precise no-write/out and storage/view contract. Keep every original
branch, including hardware-guarded paths; no root, source algorithm or task
state changes to obtain acceptance.

## Profile30 physical SkipInit and ordinary callers

Bind only original MethodDef06008289 with the exact static generic signature,
Out parameter and AllowByRefLike formal. Its physical newobj/throw placeholder
is provenance. Fixed official Unsafe/JIT source supplies the intrinsic semantics;
do not import the placeholder as useful behavior or manufacture a managed ret
body. Keep the platform declaration bodyless and the ordinary generic wrappers,
address expressions, initialization dependencies and EH regions unchanged.

Independent PE auditing joins 15 fixture definitions and 16 original SkipInit
call sites. The main gate generates 21 managed bodies and invokes 18; three
original Span throw helpers retain uninvoked branches. The unchanged full-root
retry next refuses WriteUnaligned<Vector<T>>. Preserve its original physical
callee and caller chain instead of replacing Vector.CopyTo or pruning guarded
source branches. No source-generation credit belongs to the SkipInit leaf.

## Profile31 physical byte intrinsics and retained Vector bodies

Bind original Unsafe.As06008267, ReadUnaligned0600827e and WriteUnaligned06008280
by exact PE/MVID/MethodDef, original byref signature and method generic formals.
Read's scoped ref-readonly attributes remain physical requirements. Exact
SetElementUnsafe0600ab54 is a Runtime leaf with no generated original body;
GetElementUnsafe0600ab53 and constructor/index/CopyTo/Create/WithElement bodies
remain original IL. Pointer overloads and unapproved raw layouts stay excluded.

The independent audit reconstructs 272 primitive and 391 Vector original call
sites, matches generic binders and original-site dependencies, and inventories
all 84 generated-but-uninvoked Vector-gate methods. It parses both output formats
without target execution. Do not prune source branches for software hardware
false or equate body generation with invocation. The new whole-source frontier
is the original generic sizeof at SpanHelpers.Fill<T>06001fa2 IL20; no later
stage or campaign014 count increase follows. Exact artifacts are in the handoff.

## Profile32 original SizeOf body and exact physical admission

Import original Unsafe.SizeOf<T>06008265 as managed IL, retaining raw signature
10010008, original sizeof MVAR0; ret, and its exact method-owned flags32 formal.
The initial blanket Unsafe guard refusal is preserved; its repair admits this
precise original body without relaxing unrelated Unsafe members. No platform
SizeOf leaf or fabricated managed substitute is introduced.

The independent audit retains all sixteen original SizeOf call sites and all
72 fixture call sites: 71 selected sites plus the unselected ordinary default
constructor's Object.ctor call. Concrete Vector sizeof IL13 is real; concrete
enum sizeof expressions fold to constants, while actual closed generic calls
retain their physical sites and storage dependencies. Original SizeOf runs 571
times across forty T domains per positive output. The next whole-root frontier
is BitCast0600826e, whose actual 66-byte managed fallback must be preserved in
future shared-mechanism research. The inherited placeholder diagnostic is not
its physical body. See the maintained handoff for artifacts and failure history.

## Profile33 shared portable-body classification

Use one physical matcher for the evidence-backed original SizeOf and BitCast
entries, with independent Verifier reconstruction. Exact owner, signature,
flags32 formals, parameter/return metadata, attributes, header and body checks
permit ordinary managed import; they do not supply per-method algorithms.
Unmodeled Unsafe placeholders, recursion and pointer boundaries remain intact.
Preserve BitCast0600826e's real 66-byte body, both sizeof operands, type checks,
throw branch and existing As/ReadUnaligned operations. Runtime BitCast is
absent.

The independent positive audit joins 245 ordinary call sites as 244 selected
plus one unselected constructor call. BitCast's seven physical calls project to
five C03 Calls and two existing TypeOf expressions. Its 357 invocations in 84
closed pairs remain original managed-body evidence. The complete root set now
stops at actual Vector128 signature layout, not a BitCast admission predicate.
The separate legal-input boundary executes original BitCast in eleven pairs
before exact storage/size refusals. The maintained handoff records the
accepted33 snapshot; the graph and packets bind the published Design revision in
the handoff.

## Profile34 recursive physical vector families

Import five certified original families through one mechanism, preserving actual
8/16/32/64 ClassLayout rows and the separate Numerics software16 policy. Match
original field order/tokens, readonly metadata and exact owner/formal binders;
retain null physical field offsets. Collect recursive TypeShape and field
Signature dependencies at each actual generic/layout-consuming IL site, down
to Vector64._00. No method-header dependency replaces a consuming site.

Original fixed Count, IsSupported, Vector64 hardware false, Create, AsVector and
public element/part algorithms remain managed IL. Exact capability/storage
leaves use shared roles with independently checked physical identities. The
positive audit retains all 31 ordinary definitions and 478 calls. The full-root retry reaches
original Fill IL469 calling AddByteOffset<Byte>(Byte&,UIntPtr), then stops
Producer with no later stage. Both bounded Runtime boundaries execute with their
versioned policies; independent auditing passes and accepted34 freezes 145 deployed files plus
52 evidence pins.
No product or complete-LINQ acceptance follows.

## Profile36 exact FieldRVA projection and physical admission

Recognize only independently proven original adjacent `ldtoken FieldDef` and
pinned `RuntimeHelpers.CreateSpan<T>` calls: no control-flow entry into the
removed call and no crossed EH region. Verify the exact helper and constructor
metadata/IL. Emit public C03 0.3 FieldOperand and TypeOperand, the derived
floor(byteCount/elementWidth), and the original ReadOnlySpan(ref T,int)
constructor with original binary origins, parameter order and dependencies.
Do not substitute a typeof token, ordinary field expression or invented constant.

Independently census every FieldRVA interval in each used provider; reject
unknown extents or overlap. Verify complete virtual-section, raw-section and
file bounds, readonly section permissions, natural alignment and legal packing.
Storage is a supported primitive or a proven empty sealed explicit blob bounded
to 1..16 MiB; enum element views do not make enum storage legal. Prove all actual
blob fields/methods/MethodImpl rows/cctor absent. Resolve a blob declared in a
different pinned provider without an invented same-module restriction. Preserve
all real declaration metadata; blob import grants no ordinary value or receiver
permission. Existing scalar enum opcode and original managed-call rules remain.
Retain exact AddByteOffset UIntPtr 0600826c / IntPtr 06008281 metadata, native
signatures and method-formal flags 32. The Tiny : Byte ldind.u1 observation at
IL 191 remains one actual nominal-enum case, not all-underlying-type execution
or an ordinary enum byte codec.

## Profile37 original scalar metadata and complete caller bodies

Classify exact original CoreLib Math.Sqrt 06000596 as the declared scalar.sqrt-f64
platform member only after independent physical owner, signature, parameter,
attribute and execution-header proof. Preserve MethodFlags 0096, ImplFlags 1000,
RVA 0, public ManagedIl/InternalCall and null Body. A platform mapping gives no
managed-body credit and does not admit MathF or a same-name ordinary definition.

Import complete original CoreLib/source getter/GetPrime/IsPrime bodies, including
negative exceptions, table/search loops, modulo 101 exclusion and strict Int32
termination. Preserve original Sqrt consuming origins, dependencies, argument
order and the original Span methods. The six-root, 58-case gate passes all 342
integer observations and four exceptions per output, with every original root
instruction represented in used C03 origins. No copied algorithm or branch pruning
is permitted. C03 stays 0.3 and its 16 declaration sources remain unchanged.

The next whole-request refusal is System.Object* _ptr in ObjectHandleOnStack.
Record its exact UNKNOWN/PROFILE_REFUSED classification. First decide the general
object-cloning/platform-storage contract: CoreCLR-specific internals may use exact
JS platform implementations, while shared collection/LINQ bodies stay original.
Do not equate advancing this frontier with arbitrary pointer-value admission.

## Profile38 original clone callers and exact platform metadata

Preserve original Array.Clone 060001f6 and Delegate.Clone 06000412 seven-byte bodies,
including their IL1 direct call to Object.MemberwiseClone. Independently match the
latter's real FamilyOrAssembly/ManagedIl/FlagsNone header, signature, attributes,
68-byte IL and locals before using its bodyless platform mapping. Do not synthesize
managed clone IL, mark it InternalCall or import CoreCLR pointer internals merely
to preserve a shared caller. Original managed callers keep their origins and credit;
Runtime service calls receive none.

The unchanged 20/244 oracle passes through ordinary compiled fixtures, including
the NoInlining SingleFromBits helper and natural ldobj/box/call temporary box path.
The exact Array→nongeneric-interface repair preserves original no-Throw conversions,
without new interface declarations or widened generic/Vector policy. Keep original
formatting/error paths when investigating the constrained Object-slot refusal at
String.FormatHelper 0600094d. Its diagnostic names boxing fallback, while raw PE
shows an original ValueStringBuilder.ToString override; keep that distinction in
call selection. No copied helper or branch pruning is allowed.

## Profile39 original constrained calls and stable slot-only dependencies

Decode the original adjacent constrained. T/callvirt Object.ToString with exact
physical operands, single-entry/EH boundaries and stack lineage. Require the
bounded concrete receiver and own original managed override; preserve original
ManagedRef evaluation, defensive-copy IL and strict target initialization origin.
Use Signature for the declaration at this own call and MethodBody for its selected
implementation. Upgrade prior slot-only declarations before recursive import;
later metadata requirements cannot erase executable roots/direct/reference bodies.

The accepted nongeneric fixture retains eight original constrained sites, zero
boxing instructions and two actual ldobj/stloc/ldloca copy paths. Original PE IL
presence and imported/published/invoked body counts remain different facts.
The complete original request passes the old prefix precheck, then inference
rejects FormatHelper IL17 localloc. IL17 precedes IL73/79 in bytecode; do not claim
target execution through the later call. Keep every original method/provider and
exceptional branch for the next common frame-storage study.

## Profile40 original allocation sequence and exact constructor projection

Prove the original consecutive literal byte size / conv.u / localloc / literal
count / pointer-constructor sequence from physical IL, method headers and actual
InitLocals. Retain closed scalar width, positive exact size/count product, original
evaluation and one-entry/EH boundaries. The existing frame-storage-reference
intrinsic consumes the actual nativeUInt SSA capture; original managed ref-T
constructor projection keeps the actual count and original MethodBody dependency.
No pointer-constructor body receives import/generation/call credit.

Do not infer dynamic sizes, pointer-field representation, arbitrary pointer access
or complete formatting support from the 14/64 finite fixture. Preserve all 1,084
roots and 184 PEs in the whole request. Its actual new failure reaches original
QCallTypeHandle..ctor(ref RuntimeType) through RuntimeTypeHandle IL19; the void* _ptr
field remains refused. New mechanisms retain original physical origin and complete
exceptional dependency closure before another material-change retry.
