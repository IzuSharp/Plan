# JS-TYPE-DISPATCH — intern constructed types and resolve exact semantic slots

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
Acceptance dependencies: **JS-DECLARATIONS, JS-LOCATIONS, JS-NUMERICS, JS-IR, JS-VALIDATION**. Acceptance consumes their actual
modules. A mock run cannot establish generated C# language coverage.

JS-DECLARATIONS supplies exact definitions and metadata; JS-LOCATIONS supplies
copy/boxing/location semantics. JS-CLOSURES-DELEGATES consumes resolved handles;
this packet does not allocate closure cells or own delegate invocation lists.

## Exclusive files

- `src/JavaScript/Korda.JavaScript.Lowering/Generics/**`
- `packages/javascript/runtime/types/**`
- `tests/JavaScript/TypeDispatch/**`
- `tests/JavaScript/Conformance/Fixtures/type-dispatch/**`

The shared contract declaration files retain their separately named original
owners. This packet does not edit project/solution registration, another domain's
algorithms, graph, conformance runner or registry. JS-INTEGRATION owns final joins.

## Mature source and adaptation

Runtime deae2e32 TypeDesc/InstantiatedType, CastingHelper and TypeEquivalence
algorithms govern descriptor identity/assignability. Roslyn 1324e1d3 emitted
MethodImpl rows, GetBaseDefinition and exact interface maps are observable input,
not a same-named-method heuristic. Round-two constructed-interface/generic-override
failures provide initial adversarial cases; metadata equivalence follows DS-34,
not JS structural object equality.

## Concrete algorithm and handoff

1. Intern closed type descriptors by logical definition, ordered type arguments
   and load scope; keep content/body revisions outside managed identity. Resolve
   base/interface types under the declaring generic environment, not the caller's.
2. Maintain each MethodImplementation Declaration -> Body pair with both closed
   declaring contexts. Prefer an exact constructed interface before applicable
   variance conversions. I<int>.M and I<string>.M are different instantiated slots
   even when their open definition key matches.
3. Virtual dispatch starts from the actual receiver/constrained type. On selecting
   an override, replace the type context with that declaring type's arguments;
   retain separately instantiated method arguments. NewSlot/Final/covariant return,
   explicit/default interface implementations and static abstract slots use exact
   metadata rules. A boxed value receiver remains a location into its payload.
4. Implement assignability independently from canonical identity and NoPIA type
   equivalence. Variance applies only at eligible interface/delegate positions and
   reference argument conversions. Array covariance requires reference elements;
   writable element refs and Span creation retain the exact actual element type.
5. Create generic dictionaries with only used default/copy/new/equality/slot/static
   requirements. Closed generic statics/cctor state are per constructed type.
   cctor states cache failure and preserve recursion; beforefieldinit/module-init
   triggers remain distinct and explicit in IR.
6. Decode external type header inheritance and variance from actual metadata.
   ArgumentOutOfRangeException must be assignable to ArgumentException; do not
   approximate managed exception hierarchy by Error.name or a suffix test.
7. Export stable resolved method handles to delegate/reflection/BCL consumers.
   External value-policy DispatchImplementations joins use the same exact slot
   model. Add linker open-dispatch roots when runtime load scopes can extend types.

## Required positive, negative and combination fixtures

| Input / operation | Required result / observation |
| --- | --- |
| One class implements I<int> and I<string> explicitly | Separate calls return 11 and 22 |
| Derived<T> : Base<T[]> overrides generic Tag<U> | Derived<string>.Tag<int/string> observes string plus int/string, giving 11/12 |
| Variant IOut<string> used as IOut<object> | Assignability and interface dispatch succeed; IOut<int> does not gain reference variance |
| Generic cctor with two type arguments and repeat access | Separate storage/one initialization per closed descriptor |
| Boxed mutable struct through interface | Mutation updates box; separate unboxed copy remains independent |
| Value array requested as Object[] | InvalidCast; String[] covariance and invalid store checks remain correct |
| Equal TypeIdentifier metadata with incompatible field layout | Equivalence fails while canonical identities remain distinct |

Each generated case records original source, .NET control, compiler/profile/body
hashes, canonical IR verification, emitted output and actual runtime/provider
closure. Preserve failure observations before repair. Record method/member IDs
and scenario IDs separately from input permutations, variants and assertion count.
The component lane may validate an owned artifact; only the generated lane may
claim C# -> IR -> JS behavior. Negative input must produce a structured diagnostic
at the responsible boundary, not an unexpected host exception.

Future commands:

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/TypeDispatch/TypeDispatch.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite type-dispatch --configuration Release --require-generated
```

These are implementation acceptance commands, not a claim the product projects
already exist. Use the named pinned upstream tests and add the adversarial
combinations below; do not substitute only the research happy-path examples.

## Costs and completion gate

One interned descriptor/static context per closed type; no duplicate instantiation
per call. Cache resolved slots with definition/load-scope revision guards. Fieldwise
value operations remain proportional to value fields and do not deep-copy reference
objects. Measure generic/virtual/cache misses separately; no blanket zero-cost
claim. All changes require the independently generated interface/delegate/BCL joins.

Completion requires source/license mapping, exact implemented symbols/shapes,
actual command results, unresolved branch/member inventory and independent peer
review. Research experiments do not authorize product implementation. Any real
platform constraint requires a precise failing operation plus tested alternate
routes; difficulty is not evidence of impossibility.


## R3-L12 array assignment evidence

The research runtime now shares one array relation across isinst/cast and
Type.IsAssignableFrom. Port Runtime ArraySupportsBizarreInterface/CanCastParam:
exact vector-only generic interface identities, Array's nongeneric interfaces,
reference covariance, and integral/enum element normalization with Boolean/Char
exclusions. Do not replace this with a BCL List branch special case.
The preserved nine List controls plus 28×46 shape/target pairs pass actual .NET
and both generated variants (1,297 inputs each); the independent source/diff/replay
review and 61 existing span inputs also pass. Design language-validation-round3
§20 records the exact publications. Interface method implementations and
one-dimensional non-SZ metadata require separate gates; this evidence does not
change this task's planned-candidate status or authorize production implementation.


## R3-L14 constrained equality and receiver evidence

Preserve the constrained descriptor into the selected fallback. Primitive
Equals(Object) requires the exact boxed type; the value receiver's fallback uses
ordinary boxing, including Nullable behavior. Struct field equality boxes copies
and invokes virtual field Equals, preserving custom overrides, mutation isolation,
field order, short-circuiting and exceptions. Existing selected generated overrides
remain prior to the fallback. This is a source-backed reflective equality path,
not a memcmp/GetHashCode or complete external virtual-slot implementation.

Independent null controls exposed that a nonnull reference cell may contain null.
The common constrained instance-call boundary now checks its dereferenced reference
receiver, while excluding static calls and keeping Nullable value semantics.
All 1,537 main inputs, twelve original review null inputs and twelve common-call
controls match .NET in both shared outputs. Independent review added sixteen more
controls; the original four Runtime List failures and final 1,275-input List
integration recover. Design language-validation-round3 §22 owns the exact scope
and failures. R3-H01's runtime-type/public-field observer repair is measurement
parity and does not count as a dispatch feature.

## R3-L19 primitive and default-value hash dispatch

Design `language-validation-round3.md` §28, `language-implementation.md` §19 and
`runtime-semantics.md` define the independently reviewed private hash algorithm
and separately exercised scoped producer. This packet owns exact descriptor/slot
selection and the per-type comparison cache. Consume the metadata owner's closed
layout rows and the location owner's read/copy/box operations; do not duplicate
those systems inside a Dictionary or HashSet implementation.

1. Resolve source virtual implementations before builtin hashing. Identify the
   Object.GetHashCode and Object.Equals base slots with exact signatures.
   Same-named new methods, generic methods and overloads do not become overrides.
   The builtin branch admits only the exact Object/ValueType/Enum fallback or
   named primitive/Nullable member. An unrelated GetHashCode-looking method must
   continue through its own implementation or explicit missing-member handling.
2. Primitive hashing follows the exact width rules: Boolean 0/1; Char repeats
   its UInt16 word; small integers preserve signedness; 32-bit values preserve
   Int32 bits; Linux x64 64-bit/native integers XOR their two words. Floating
   zero/NaN normalization is local to hash calculation and must not mutate raw
   storage. Enum delegates to its actual underlying integral type.
3. Nullable absence returns zero. A present constrained/direct Nullable call
   retains the location of the underlying mutable value. Nested default-value
   hash strategy instead boxes a value copy before invoking its true override.
   Reference fields preserve identity and callback effects. Assert both mutation
   paths explicitly rather than checking only returned hash relationships.
4. Use the closed layout's pinned fast-path predicate: no references, no
   hash-profile packing/overlap rejection, no actual InlineArray, no true
   Equals/GetHashCode override and recursively admissible fields; Single/Double
   fields disqualify fast bytes. The hash-profile declared sum is not the physical
   storage sum: nested values contribute one under the pinned runtime rule.
5. For the slow path, inspect instance fields in metadata order. Skip null
   references. Select the first nonnull reference, floating hash, scalar bytes,
   nested fast bytes or nested boxed override. Otherwise recurse into that nested
   field and commit to its result; a nested None does not resume outer iteration.
   Use actual offsets/widths and the pinned little-endian profile for bytes.
6. Preserve the public/internal cache distinction. Public comparison/hash first
   returns a checked result; a cold actual InlineArray throws before filling the
   cache. An internal recursive probe can cache false without throwing. Equals
   and GetHashCode share the cache. A failed cold public check must not manufacture
   a checked entry. Static Object.Equals may short-circuit identical references;
   instance ValueType.Equals must enter its body even for the same boxed object.
7. Feed the nominal type token first to the pinned HashCode accumulator, then the
   selected data. Use the exact four-lane/queue/word/byte algorithm and UInt32
   wraps from Runtime HashCode.cs. Entropy and canonical runtime type tokens are
   explicit leaves. Neither a source name nor a fabricated native address is the
   nominal type identity. Preserve distinct same-named values from two scopes.

Reproduce the original 129 primitive, 63 guard, 49 value-layout/copy, eight hiding
and four overload requests. Preserve the eighteen original layout/cache requests
as **twelve returned-result records plus six expected NotSupportedException
records**; do not label them eighteen successful returns. Add the further
39 controls over nested widths 1/2/4/8, generics, references and cold/warm
Equals/hash ordering. Their old v2b producer/runtime differs on 34; the repaired
ordinary and optimized outputs agree on all complete records.

Port the pinned nine HashCode bodies and test 1,080 explicit-seed inputs through
both real source-body compilation and a separately identified helper test seam.
The helper seam replaces only the test entry and does not count as execution of
the original source body. Compare exact mixer outputs; compare default hashes by
relationships and observable effects because independent process entropy/type
identity differs. All generated requests must finish with zero EH frames.

Consume the metadata task's actual multi-PE Envelope<T> test after layout union,
including boxed/unboxed relations, reference callback counts and same-name scope
separation. If neither valid exact facts nor an admitted template supplies a
required layout, fail explicitly. Broader generic layout dictionaries, arbitrary
framework hash providers, opaque physical-address hashes
and public C03 layout admission remain separately tracked work; the bounded
research result does not grant those capabilities or authorize implementation.

## Closed generic layout demand and cache separation

Implement the continuation in Design `language-implementation.md` §20 and
`language-validation-round3.md` §30 together with JS-METADATA-REFLECTION and
JS-MEMORY-SPANS. Metadata discovery supplies facts and deferred requirements;
this task preserves the canonical closed descriptor, exact substitution context
and hash/Equals slot decisions when an operation demands a layout. The private
physical-size correction has independent review
`64ea6eb26af4303e156a0288fe341c909396bce488bcfde0791c628f9fcbddab`.
That review does not accept the later runtime template factory or the complete
generic dictionary implementation. Admit factory execution only through its
separate source, native/generated controls and independent review in Design §30.

1. Keep declaring-type parameters followed by method parameters as distinct
   ordered positions, including their owners. Consume the discovery pass's
   position-aware substitution graph; equal closed argument values do not merge
   formal variables. Direct flow, flow beneath a type constructor and constants
   remain distinct. A deferred expanding path must not poison the completed set
   for a later finite path to the same context. No global generic depth cutoff or
   all-argument containment test becomes a language restriction.
2. Resolve layout by full scoped closed identity. An exact native row wins before
   any derived row or template. A damaged exact row must produce the responsible
   integrity/physical-size error; do not silently repair it with a template. If
   no exact row exists, use only a compatible owned open value TypeDef template
   with the exact generic arity and parameter ownership. Unknown definitions,
   unresolved type parameters and missing required facts remain explicit gaps.
3. Share one layout resolver between physical sizeof consumers and default-value
   hash/Equals. Its result contains physical size/alignment, ordered field
   offsets/extents and separate hash strategy facts. The factory's initial
   profile is reference-free Sequential generic values under Linux x64; consume
   exact closed native child facts and their separately measured alignment.
   Byref-like fields, managed byrefs, reference-containing unknown layouts and
   open Auto/Explicit derivation need their own implementation and tests.
4. Validate each substituted field against the owned TypeDef: exact key/name/type,
   instance-only membership, original order, null Sequential offset and valid
   strictly increasing FieldDef tokens in `0x04000001..0x04ffffff`. Validate arity,
   Pack/Size, InlineArray metadata and actual Object Equals/GetHashCode virtual
   slots. Hidden new-slot methods and overloads never become overrides because
   their names match. A template is a metadata description, not a trust bypass.
5. Keep physical layout caching separate from the existing fast hash/Equals
   eligibility cache. Mark a closed key active during construction; reject a
   recursive value-field layout and clear that marker in finally. Publish a
   derived row only after every field and final extent validates. A failed key
   must leave no partial row or checked hash entry; independently completed child
   rows may remain valid. Return copies from diagnostic snapshots so a caller
   cannot mutate the cache.
6. Layout construction may inspect descriptors and supplied native facts, but
   must not invoke user constructors, field initializers, Equals, GetHashCode or
   reflection callbacks. Type interning and layout demand do not trigger cctor
   execution merely to discover a size. Retain the original closed-type static
   initialization and public/internal InlineArray hash-cache rules independently.
7. Use Map or an equally explicit own-key store for all size/classifier/descriptor
   lookup tables. Legal global C# names `toString`, `constructor` and `__proto__`
   must select their actual type or missing-layout path, never an inherited
   JavaScript property. Keep same-named types from different assemblies distinct.

| Required control | Observation to retain |
|---|---|
| Swap/rotation/permutation and constant-reset recursion | Formal-position flow admits finite reachable contexts; a closed depth-six value is not rejected by a guessed recursion limit |
| Mixed composed cycle and alternate independent path | Compose every matching ancestor path; defer a wrapping cycle without marking it successfully scanned, then admit the same context reached through a finite path |
| Grow/GrowMutual/Mixed/Anchored/ARecursive demand versus NoLayout | A legal expanding method family is not a CLR-invalid declaration; only an actual unresolved layout demand needs the factory/profile boundary |
| Exact row plus conflicting or invalid template | Exact row remains authoritative; damaged exact facts are not silently replaced by a new derived answer |
| New closed wrappers, Pack=1, Size=5/7 and generic InlineArray | Physical extent uses actual child size/alignment; ordinary nested value contribution one remains local to hash packing |
| Hash-before-size, size-before-hash and repeated failing InlineArray operations | Physical layout demand does not warm a successful hash cache or convert repeated source-defined failures into success |
| Constructor/hash callbacks with counters and same-name scoped values | Discovery/layout construction adds no user calls and preserves type/scope/cache separation |
| Bad FieldDef token/order, arity, open field type or recursive field graph | Deterministic integrity/profile refusal with no partial derived cache row and no leaked active marker |

Reproduce single-PE and three-PE forms with the original C# bodies and unchanged
expected records. Keep finite discovery, template/alignment production, physical
helper correction and factory composition as distinct evidence stages. The
metadata-only producer's missing-layout failures are retained discriminators;
they must not be relabeled passing because the later factory exists. No status,
public declaration version, dependency edge or product authorization changes.

## Round-four managed-reference layout component

Design `runtime-layout-round4.md` adds real PE-metadata/native evidence for the
GC-containing, Auto and bounded Explicit value categories excluded by the
reference-free factory above. It transports actual public TypeLayout records to
a separate component; its authored JS clients are not translated C# method
bodies or acceptance of those operations by the new static-IL compiler.

Resolve closed field types before selecting managed placement. Sequential
metadata containing a managed reference, including through a nested value,
selects the pinned CoreCLR Auto algorithm and does not use the Sequential
Pack/Size formula. The same PackedGeneric<T> metadata yields size 77 for Int32
and size 16 for Object on the executed Linux x64 profile. Keep the original
public TypeLayout declaration unchanged and cache derived physical placement/GC
slots separately under exact scoped closed type identity.

Auto placement partitions direct references, primitive size groups and nested
values, preserving metadata order within each category. The bounded value-type
algorithm does not prove class inheritance or parent-hole handling. Explicit
layout validates aligned OREF regions recursively, permits OREF/OREF overlap,
rejects OREF/non-OREF overlap and rounds GC-containing final storage to pointer
size. Equal geometry must not merge Pair<Object> with Pair<String> or make the
wrong closed unbox succeed.

The component compares 22 closed value instances, 74 field geometries and eight
native behavior methods; 33 offsets also have separately compiled typed-byref
measurements. Four actual PE declarations fail CLR loading and the component's
corresponding rules. Five initially accepted malformed identity/profile inputs
remain recorded failures; the repaired candidate rejects all fifteen transport
controls. Independent review repeats those checks, adds seven refused structural
mutations and compiles six new shapes with 22 additional fields. Its resulting
29-row/96-field/55-compiled-offset totals include the baseline 23/74/33; do not
add them. A new Boolean behavior exposes a real 1/0-versus-true/false failure,
then passes independent replay after typed Boolean load/store normalization.
Noncanonical Boolean bytes remain outside the profile. The component trusts the
PE extractor's declaration facts and does not reopen the PE to verify its
supplied hash/MVID/Contracts identity; these 15+7 controls are not complete
untrusted-metadata verification.

Product acceptance must use the single existing type/GC/layout registry and
full public C03 verifier. Complete native and generated operations must retain
the same original PE, declared metadata, derived context and copy/boxing state.
The older 242/484 executions are not rerun by this component; task status,
declaration schema and implementation authorization remain unchanged.

## Round-four layout registration in actual generated code

Consume Design `runtime-generated-values-round4.md` at the pinned revision. The
previous layout/storage component now has a bounded public-C03 integration:
Holder, nested Pair, a legal Explicit reference alias and closed
GenericHolder<Object> execute through actual imported IL and the shared Runtime.
Six source roots and 120 inputs pass native/ordinary/compact comparison; the
separate five-input default/live-location probe also passes independent execution.
Do not relabel the preceding component clients or older 242/484 requests.

Keep raw TypeLayout declarations unchanged. Derive managed Auto placement and GC
slots for the selected target inside the existing exact type registration entry,
with its closed argument identity, field ownership and initializer identity. The
closed-layout cache must not become another permanent type registry. Explicit
reference/reference aliasing shares a slot within one value; a value copy owns
independent storage and retains the same referent objects. Boolean loads/stores
keep their declared value type and canonical storage form.

A foreign struct referenced through a field or method type needs its actual
definition/layout and a public TypeShape dependency. Preserve the initial
Middle-to-Leaf omission and the repaired commit-time refusal/rollback. The
verifier independently checks the public graph and closed geometry, including the
retained unaligned-GC and GC/non-GC-overlap false acceptances. Its declared facts
still come from the trusted PE extractor; hash claims do not independently
authenticate every metadata fact.

The frozen recipe is `r4-c03-emitter/3-values`, with all layout/runtime source in
the fingerprinted closure and unchanged 807-type Contracts. The current 64-member
BCL replay adds no member credit. General class dispatch, constructors, open
generic value operations, ref-like values and other target ABIs remain separate
acceptance gates; planned-candidate status is unchanged.


## Round-four array and String reference identity

Consume Design `runtime-arrays-round4.md` at the pinned revision. Keep array
vector/rank/element identity, closed generic static fields and initializer states
inside the same Runtime type registry. Original Array.Empty/EmptyArray bodies
now exercise this mechanism through public C03. Equal element contexts reached
from independent Left/Right modules share the same CoreLib cache; different
closed elements remain distinct. Check both directions of initializer ownership.

The actual reference assignment subset includes exact types, Object, SZ reference
covariance and the exact CoreLib IEnumerable<T> array case. It does not implement
interface method dispatch or arbitrary managed inheritance. Array stores check
against the actual runtime element type, with bounds failure preceding an
incompatible-reference failure. Value elements preserve their existing copy and
layout identities, including reference-containing values and Boolean fields.

Retain the real equal-text String identity failure. The bounded JSON bridge uses
explicit hostString/stringText operations and privately branded managed carriers;
nonempty imports are separate references, the empty carrier is canonical within
one Runtime, null stays null, and array/argument reloads retain identity. Only a
declared String result boundary unwraps text. Require generated method parameter
metadata and validate host argument type/arity before initialization or body
execution; old records must not bypass String validation. Raw/forged/foreign
carriers are explicit host-boundary refusals, not new String BCL implementations.

Preserve closed entry type/method arguments in the emitted manifest. The same-PE
Int32/String counter entry now yields [1,1,2,2]; dropping those arguments caused
four real execution failures. The new emitter recipe binds these changes and
uses unchanged Contracts. General class allocation/constructors, virtual slots,
String literal/intern semantics and broader generic constraints remain separate
acceptance gates. Product authorization and task dependencies remain unchanged.

## Round-four generated reference classes and constructor identity

Consume Design `runtime-managed-objects-round4.md` and
`bcl-managed-reference-round4.md` at the pinned revision. Actual original Tuple
and Object constructor/getter bodies now compose public C03 with ordinary
managed class allocation. The independently executed 179-record corpus observes
object identity, generic field copies, inherited fields, defaults, ordered
nonnull checks and partial objects after constructor failure. The original
Tuple two-root/eight-record join separately establishes four previously uncovered
public member keys; repeated contexts and traces are not extra members.

Keep closed class/base/field plans in the existing type registry. Every inherited
slot includes its exact field symbol and closed declaring owner; use verified
base assignment rather than requiring all receivers to equal the owner's nominal
definition. A single privately branded allocation defaults base and derived
slots once. Base/delegating constructor calls retain that allocation, and real
Object constructor execution must not disappear behind a name-based shortcut.
Logical class field storage does not claim physical CLR class offsets.

Ordinary class instance calls do not themselves trigger strict initialization.
Allocation/constructor entry uses the existing static-initialization state after
argument evaluation; constructor failure preserves published partial state and
does not become a cached cctor failure. Explicit instance function/receiver
metadata validates invocation and keeps readonly writes in the exact constructor
context. Forged and foreign-runtime class carriers are refused at typed receiver
boundaries.

Preserve the nongeneric call/callvirt opcode distinction and its null/argument
timing observations. Generic null-this has no completed conclusion; a static
literal-null refusal is not general dynamic-domain verification. Exact interface
slots, alternate implementations and null interface invocation remain the next
separate gate, as do full constraints, virtual/value dispatch and arbitrary
constructor CFG. Contracts, task status and product authorization are unchanged.

## Round-four generated interface dispatch and exact closed slots

Consume Design `runtime-managed-interfaces-round4.md` at the pinned revision.
Keep declared interface views, substituted base closure and demanded effective
implementation maps in the existing type registry. Interface slots contain the
exact declaration SymbolReference and constructed interface arguments. Resolve
each invocation against the actual branded receiver and substitute the target
body's declaring-owner context; do not cache the first receiver or dispatch by
a textual method name.

The fixed corpus distinguishes same-named slots in one or two modules, closed
Int32/Boolean views, alternating receivers, interface-array replacement, hidden
methods, reimplementation and virtual override selection behind an interface.
Two different provider modules may have zero executable bodies and still require
installation. One ordinary implementation body may legitimately serve two slots.
Interface arguments and reference views preserve the original allocation identity.

Keep abstract descriptors nonexecutable and validate effective mappings against
the provisional registration group before committing. Missing bindings, wrong
body arity and absent declared interface membership must fail at registration,
not become late lookup/raw JavaScript failures. Existing rollback/invalidation
and no-execution-during-staging invariants continue to apply.

Retain both actual failures: producer body identity collision, and the later
public-C03 swap of two constructed explicit slots sharing one declaration Symbol.
The latter requires comparing the complete F6 constructed-interface signature
after body-owner substitution, including inherited parameter permutations and
nested arguments. Candidate 2 changes only the verifier source/executable; its
recipe fingerprints change because they bind that verifier. Independent
244-record execution, one exact malformed-map refusal and owner shared-body
three-record replay are finite evidence, not complete CLI dispatch acceptance.
Generic null-this, general virtual/value dispatch, default interface bodies,
variance and full constraints remain open. Product status is unchanged.

## Round-four declaring owners survive inherited reflection views

Consume Design `runtime-generic-owners-round4.md` at the pinned revision.
An inherited member can be reflected through a derived constructed type while
its actual declaration remains in a base type and another module. Preserve that
declaring owner and its closed arguments when resolving the original definition.
Equal numeric MethodDef or FieldDef tokens across modules do not identify one
member. Use `DeclaredOnly`, exact declaration type and declaration module/token
for the physical lookup; retain existing semantic identity for public references.

The fixed three-assembly corpus distinguishes inherited and own methods and
separate own/base fields under closed Int32 owners. Its nine records passed
actual CLR and both static JS formats after the Producer-only repair. Independent
structural review confirms the method Origins and closed field owners; physical
FieldDef tokens came from separate metadata, not null public field binary origins.
The registry, dispatch algorithm, static state and storage were unchanged.

Existing interface/class/value/generic-cache/Tuple obligations account for the
611-record independent affected replay; they do not create new input or member
credit. The nine input records contain no method-generic method, and generic
null-this has no new conclusion here. The interrupted 21 independent object
controls remain unexecuted. Task identity, dependencies and status are unchanged.

## Round-four rebuilt closed owners and bounded generic null observations

Consume Design `runtime-rebuild-generic-null-round4.md`. The rebuilt 807-type
Contracts DLL and finite `rebuild-01-managed-i32` compiler have new identities,
while public C03 wire 0.2 remains unchanged. Earlier 611-record results and the
old interface/value/array profiles are not acceptance of this rebuilt registry.

Resolve open parameters by exact declaration owner and ordinal. Preserve closed
nominal allocation types, substituted base views, instance field slots and
closed-owner static storage in one registry. Original constructor bodies execute;
Object construction is not replaced by a name shortcut. The same-number members
in the three owner assemblies retain their distinct modules and declarations.

Independent native, ordinary JavaScript and compact JavaScript execution passes
33 records, with 202 generated body calls per format. The generic null-receiver
PE pair differs only at six callvirt-to-call opcode bytes. Captured receiver and
argument effects precede the explicit callvirt check. Direct calls reach the
actual body, which returns 61 without reading this or its generic context.
Source-local spelling lowers to dup/branch in this fixture; it does not establish
a new managed-local lifetime or a general generic-null-this rule.

The adjacent typeof(T) body has 24 native observations, including closed Int32
and Object results for null direct calls. Both actual importer requests refuse
ldtoken before publishing C03. That native evidence does not establish generated
type-handle operations, reflection, arbitrary generic constraints or broader
runtime dispatch. Recipe 2 replays the same 33 generated inputs after a printer
content-fingerprint correction, with no runtime semantic change or new distinct
inputs. Product status, authorization and graph stay intact.

## Fourth-round typed original-package subscription evidence

Design `runtime-native-subscription-round4.md` records the current finite research route.
Keep StateView a nominal DefinedShape Class with NativeBoundaryValue policy and
explicit structural conversion. Listener/release remain nominal Delegate shapes.
CoreLib Delegate/MulticastDelegate are exact runtime-owned partial declarations,
not general reconstructed layout/interface definitions. Associate bodyless headers
with their true physical declaring type as well as exact symbol/signature/flags;
an existing wrong static facade owner must not pass. No general virtual/interface,
Clone, serialization, base construction or state-property execution is accepted.

This adds bounded research evidence and required implementation behavior; task
status and product implementation authorization remain unchanged.

## Fourth-round generated managed-EH mechanism

Design `runtime-managed-eh-round4.md` records the current finite generated mechanism.
Admit only exact pinned CoreLib Exception, SystemException, ArithmeticException,
DivideByZeroException, OverflowException, NullReferenceException and
TypeInitializationException identities when actually required. Validate their
original base/flags and explicit partial-declaration boundary. ManagedObject,
Identity copy and IdentityObservable policy do not imply exception constructor,
property, layout, interface or serialization completeness.

Use the existing scoped nominal registry and substituted base relation for typed
catches/isinst, preserving original object references. Keep owner-scoped static
initialization and cached failure behavior separate from ordinary constructor
failure. The cctor first-pass boundary must produce TypeInitializationException
before caller filters run; a partial exception catalog cannot replace that
execution mechanism or become a second permanent type registry.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round managed/native exception composition

Design `runtime-managed-native-eh-round4.md` records the current finite research route.
Attach the explicit wrap/restore helper dependency pair only to the exact admitted CoreLib System.Exception policy when native headers are active. Keep the other partial exception policies distinct. Native diagnostic names, prototype resemblance or a retained TypeId do not grant managed nominal identity. The state-view policy separately names its exact unwrap dependency.

Managed error transport uses the registered descriptor and original object. Native Error/TypeError transport uses the finite pinned Node brand/prototype policy and private raw-cause association; it adds no constructor, property, reflection, serialization, broad subclass, realm or browser acceptance. Associated-wrapper reuse must retain a live wrapper for identity observations and cannot promise weak-reference collection timing.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round generic lifetime import boundary

Design `runtime-generic-lifetime-round4.md` records this staged input and Producer evidence.
Validate every constructed type and MethodSpec argument, including an unused formal argument, against its exact owner and ordinal. Forwarding must entail declared class/new() requirements. Independent validation must reopen the pinned physical PE for public instance parameterless constructor and abstract/interface facts; omission from demanded Methods is not evidence of constructor absence. Keep closed Alpha/Beta descriptor and static-owner identity separate. A positive demanded runtime constructor witness is a narrower guard, not complete static metadata proof or new T() execution.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round saved-field and value-receiver evidence

Design `switch-state-flow-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.
Integrate the finite nongeneric Struct through the existing exact closed-type registry and CopiedStruct representation. A value plan checks registered ValueType/Object ancestry, Sequential/Pack 0/no declared size, ordered mutable Int32 instance fields and exact owner/field/type identity. Private carrier storage is not another type registry. The actual two-field value occupies eight bytes; these tested offsets do not define all CLR layouts or let a Struct carrier pass as an ordinary Object reference.

The current profile excludes Struct generic arguments at both descriptor/context entrances and has no boxing/interface/virtual-dispatch coverage. Those source guards were reviewed before execution but not established by malformed controls. Keep broader constructed-type/boxing/dispatch requirements intact; the paused generic constructor/constraint work is not repaired by this finite value descriptor.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round original C10 disposal component

Design `c10-dispose-component-round4.md` records the exact original-PE
component, completed independent evidence and remaining acceptance boundaries.

Keep original nested state-machine owner identity and all open/closed generic contexts exact across metadata, admitted keys and generated descriptors. Start and AwaitUnsafe use the physical generic constraints to supply the exact IAsyncStateMachine owner; the two MethodImpl pairs determine MoveNext/SetStateMachine dispatch. A diagnostic type or method name cannot substitute for that authority. Runtime calls must match the admitted closed member context, not only the open MethodDef.

The same controlled host carrier implements the explicitly branded source enumerable/enumerator identities; its readonly source reference is checked throughout the five modes. Runtime-owned Task and exception references retain exact private identities. Partial opaque exception headers remain their existing verified scope, separate from complete physical interface declarations. F08 repairs that precise interface-validation route without admitting arbitrary interface/delegate/native targets. Seven value and twenty reference policies, fifteen mappings and fourteen exercised roles remain separate static/dynamic counts; general variance, interface implementations and closed-generic dispatch acceptance are still open.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round explicit identity-tree representation

Design `identity-tree-round4.md` records exact structural identities,
completed codec and affected-component evidence, and remaining acceptance gates.

Construct closed runtime type keys and member-context keys from explicit child frames. Preserve lowercase runtime primitive and uppercase physical Primitive as different domains. Actual defining module, nominal key, ordered type arguments, ordered method arguments and exact slot/MethodImpl identities remain distinct; metadata display names do not authorize binding. A text delimiter inside a context key cannot be confused with a structural argument.

Known canonical positions must pass the full bounded decoder and exact spelling checks before interning. Preserve the full scalar alongside its hash. Join the new physical header identities, Consumer descriptors, Runtime registration and admitted helper contexts under the same private version. Identity migration alone adds no generic dictionary, interface dispatch or runtime substitution coverage; the existing component needs its separate new admission and affected execution gates.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Retain exact closed Memory/ReadOnlyMemory Byte, source ValueTask Boolean,
builder Int32, state-machine and interface identities. Full structural identity,
physical provider and actual generic arguments select helpers and MethodImpl
targets; role strings and diagnostic names never grant a new closed context.
Use the actual IAsyncStateMachine and ICriticalNotifyCompletion constraints.

Preserve nested owner identity and type policy for the twelve value families,
including Task-valued fields and reference identity inside recursively copied
values. Runtime-owned source tasks retain exact nominal `Task<bool>` descriptors;
creating such a host-controlled task does not admit a managed Boolean-builder
call. Match the same source carrier to both actual enumerable and enumerator
interfaces, and retain exception assignability through the exact physical base
chain. All present headers remain distinct from actual method entry credit.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

Keep selected managed-body permission separate from runtime-member mapping and
bodyless interface-slot authority. The exact partial Math reference type policy
remains valid while its selected static method becomes body-bearing. A
runtime-owned allocation restriction must not incorrectly prohibit that ordinary
static call, and an existing type policy must not authorize every method on the
type. Preserve the exact existing closed async/interface contexts of the other 37
mappings and the original state-machine MethodImpl targets.

Mandatory next batch obligation:

Group generic-owner/closed-context/virtual/interface/delegate/provider failures by
shared mechanism and automatically cover eligible methods after a verified fix.
Exact declarations do not grant execution permission; unsupported methods remain
recorded attempts rather than disappearing from the batch ledger.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Use complete physical owner/method identity plus exact declaring-type and method instantiations for selection, equality, caching and dispatch. Unknown instantiation remains unknown; neither an empty context nor a guessed representative type may fill it silently. Group generic constraints, abstract/interface slots, value/reference receiver rules and virtual dispatch as shared mechanisms. A supported mechanism must resolve every applicable member automatically under the same rules. Instance behavior remains blocked until a valid receiver construction and initialization recipe exists; a parameterless static default getter proves no receiver or virtual-dispatch behavior.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Profile27 integrated receiver selection

The latest `platform-bcl-integration-round4.md` gate now executes exact Object
GetHashCode dispatch through the retained compiler. Keep the physical slot,
GetBaseDefinition/MethodImpl identity and complete owner/method contexts through
selection. A class reference is loaded from its variable cell before the null
check; a real value override receives its original typed location; an existing
box preserves carrier identity and supplies its distinct payload location to a
value target. A reference/base target receives the carrier. Do not choose by a
method name, unbox the carrier before selecting its target owner, or manufacture
an unverified fallback box.

Scalar owner metadata retains complete actual interfaces and independently
reconstructed instance/static rows, with exact Signature/MethodBody/RuntimeAbi
obligations. Metadata membership does not make a raw scalar assignable to an
interface. The main 45/45 cases per format distinguish mutable ref, in-copy,
existing-box isolation, inherited override versus hiding and exception/evaluation
order; all 35 generated bodies execute. Five rehashed controls reject. Earlier
constrained28 passes freshly with unchanged cases. Default ValueType hash and
unadmitted String/Enum/Nullable/ref-like hash domains remain separate shared
mechanisms; historical R3 fallback research is not current-core acceptance.

## Profile28 selected-target initialization

Carry initialization obligations from the actual physical target owner after
slot/receiver selection. A declared Object method does not discharge a strict
value override's initializer. Independently reconstruct viable physical rows
and original constrained receiver facts, and require each applicable initializer
at the original caller IL site. A nonvirtual callvirt still has its actual direct
target obligation. Existing admitted interface static methods follow their
precise owner; this adds no default-interface or inherited-static fallback.

The final 22-case initialization gate distinguishes direct, concrete/generic
constrained and existing-box strict value calls, with isolated closed generic
owner state. The existing 45-case receiver, 28-case constrained and 30-case static
interface gates also pass on the new profile. A rehashed control replacing a real
dispatch-site initializer origin with a header origin rejects independently.
These observations preserve all earlier receiver/copy/hash boundaries and grant
no new product authorization.

## Profile29 physical generic owner and support domain

The exact physical Vector<T> binder has no struct constraint. Preserve its
identity and generic argument context at Count and original support-getter call
sites; String/Object are legal unsupported instantiations in the ordinary gate.
Do not replace an open owner binder with Int32, infer support from generic
legality or broaden the supported set because a scalar has a known size.
Independent canonical mutation of the Count owner binder rejects.

Count/HW bind to exact bodyless platform declarations. Original
Vector<T>.IsSupported and Scalar<T>.IsSupported remain managed MethodDefs;
replacing the platform declaration with a managed body rejects at the independent
physical-definition guard. This scope adds no instance-field layout, vector
receiver copying, default value hashing or dispatch fallback. Preserve existing
receiver/initialization contracts and all task states and dependencies.

## Profile30 exact method generic permission

Preserve SkipInit's original method-owned generic formal and physical
AllowByRefLike flag together with its exact Out referent. Ordinary `allows ref
struct` wrappers and Span arguments use the existing binder/summary machinery;
do not replace this permission with flags zero, a struct constraint or an
unmanaged restriction. The independent physical-generic mutation rejects.

The platform declaration stays bodyless; ordinary wrappers retain their managed
bodies, alias results and callable permission summaries. Required writable
permission propagates through a Ref wrapper even when SkipInit performs no
memory write. This adds no general receiver layout, implicit boxing or dispatch
fallback, and no new task state, authorization or dependency edge.

## Profile31 exact storage formals and actual writable origins

Preserve original method-owned AllowByRefLike formals for exact byref Unsafe
operations and the unconstrained type formal of Vector<T>. All 12 supported
scalar T contexts remain in the positive original managed callers. Runtime
leaf counters are MethodDef counters, so do not invent closed Runtime contexts
from the original managed caller counts. No arbitrary reference/aggregate byte
codec follows from a generic formal.

Original Ref ABI binding must carry precise origin rights into RequiredWrites.
The exact Vector setter validates the actual writable capability before its
original In adaptation; general AsRef remains readonly when its source is.
Readonly constructor permissions require exact owner and matching staticness.
The final003 owner-metadata correction and seven byte-identical Producer replays
are explicit in the handoff; unchanged002 downstream executions are reused,
not relabeled as new003 behavior. Task state and product authority do not change.

## Profile32 actual closed generic size descriptors

Resolve sizeof through the actual closed type descriptor while retaining the
original generic formal's owner and ordinal. Ordinary cross-DLL wrappers retain
allows-ref-struct; type VAR0 and method MVAR0 at different owners must not alias
merely because both use ordinal zero. The positive gate covers fourteen scalar,
eight enum, six reference-category and twelve supported Vector domains. Reference
size is the target slot width, independent of the referenced type's fields or
initializer. A strict class sentinel remains uninitialized until explicit Touch.

Original SizeOf has forty actual closed contexts and 571 calls per positive
output, with no Runtime-leaf identity. The six legal unsupported-domain calls
retain exact bindings through admission and fail at SIZEOF_CLOSED_LAYOUT_PROFILE
in the shared runtime. Flags32 permits those legal type arguments; it does not
provide arbitrary physical layout. Keep original value/reference distinctions,
finite-layout policy and byte-codec permission separate. The handoff retains
complete binder, source and execution audits without broadening task authority.

## Profile33 original generic pairs and value checks

Keep BitCast's two distinct method-owned flags32 formals and actual closed
source/destination arguments. Original sizeof and IsValueType checks decide the
managed guard path; AllowByRefLike is a legal-binder fact, not arbitrary size,
storage-codec or reference-reinterpretation permission. The positive publication
invokes original BitCast in 84 closed pairs, 357 times per output, with no
Runtime BitCast leaf. Ordinary readonly inputs reach a by-value private copy.

The real VectorCopy06000012 IL101 argument pair is Vector<!!0>,Vector<Byte>. Its
first element remains a formal; preserve complete physical generic and
layout-site identity. Do not replace it with an invented nongeneric call. The
next fixed-vector layout research must distinguish the generic type's physical
payload certificate from supported lane operations. No wider generic, Vector128
or product acceptance follows from this bounded positive result.

## Profile34 legal phantom arguments and distinct lane support

Each exact vector-family type formal has flags0 and no constraints. Preserve
ordinary generic legality independently of the recursive UInt64 payload
certificate and twelve-type lane-operation domain. Boolean, Char, enum, Object
and reference-containing struct arguments can be legal phantom arguments even
when original Count/IsSupported refuses their lanes. The vector payload stays
reference-free; its actual T need not be reference-free.

Part setters match the complete child descriptor, module identity and actual T,
not merely a width or name. The audit retains all five physical definitions and
actual closed contexts; 85 family/type queries and 35 value-storage cases pass.
This does not widen ordinary Boolean/enum codecs, ref-like generic permission
or unrelated aggregate type identity. Profile34 binding completed at the recorded Design commit; the maintained
handoff carries the current later revision.

## Profile36 metadata-only blobs and exact nominal identity

A proven RVA blob retains its actual public declaration/layout metadata while
remaining outside ordinary runtime values, locals, parameters, returns, generic
value arguments and executable receiver evidence. Verify its actual empty fields,
methods, MethodImpl rows and cctor independently; never erase executable metadata
to manufacture a data-only type. Do not register the blob in instance or static
dispatch. Provider ownership and actual type identity remain exact, including
layouts resolved from a different pinned provider.

FieldOperand is a non-evaluating metadata reference. Its scope, module, physical
field and nominal closed element type must survive every projection and cache.
Equal contents, equal widths, names or enum-underlying substitution do not replace
identity. Original CoreLib/source getter fields stay distinct. The readonly RVA
enum codec does not widen ordinary enum storage or casts. Keep zero byte-offset,
phantom vector arguments, lane support and certified storage as separate domains.

## Profile38 actual clone types and exact nominal Array relations

Preserve actual runtime type identity when cloning through Object or System.Array.
An array retains element type, vector/rank, lengths and lower bounds; a typed box
retains its closed value type. An ordinary object requires complete closed base and
instance-field plans. No runtime/host/native sidecar carrier may become an ordinary
object merely because an object-storage entry also exists.

Prove only the three original nominal System.Array relations to same-scope,
zero-argument nongeneric IEnumerable/ICollection/IList using complete TypeSymbol
identity and raw InterfaceImpl evidence. Keep opaque Array metadata and existing
ArrayRank/Vector/generic branches unchanged. The original assignments pass 3/31
per output; a rehashed unrelated Node target must reject at CONVERSION_TYPE.
Next investigate common constrained Object-slot dispatch in original
String.FormatHelper, whose ValueStringBuilder receiver has a real reuse-slot
Object.ToString override. The boxing-fallback diagnostic does not establish that
this concrete call needs a box. Preserve the original call path and separately
bounded boxing admission cases.

## Profile39 exact concrete own Object-slot dispatch

Resolve the fixed original CoreLib Object.ToString slot through physical ancestry
and actual class MethodImpl declarations. Deduplicate by module/MethodDef identity
and reject ambiguity. Select one unique own nonabstract instance virtual nongeneric
managed override returning String with no explicit arguments. A name/signature
match, unrelated new-slot shadow or inherited Object/ValueType fallback is not an
own override. Admit only concrete fully closed nonprimitive/nonenum/nonnullable
values with complete existing ordinary/ref-field representation.

Keep all globally demanded physical implementation rows and body closure, including
unrelated dependencies. Concrete borrow substitution selects precisely the proved
own target; observed allocations or traces must not prune the global closure.
The existing Runtime receives the original location with no box or extra copy.
The finite fixture is 9/65 and 37 generated/invoked/contexts per output; closed
generic owners are part of the admission predicate but no new generic execution
corpus is claimed. Inherited fallback and open allows-ref-struct remain separate.

## Profile40 closed identity and the original comparer-factory boundary

Frame-storage admission preserves the closed scalar identity and original
constructor MethodBody requirement; same-width type substitution is invalid.
Retain accepted39's exact own-slot resolution, monotone executable demand and
conservative physical closure. Profile40 changes no shared declarations and does
not replay the prior nine own-slot target cases.

The unchanged full request now reaches original Comparer<T> initialization and
ComparerHelpers.CreateDefaultComparer, then System.RuntimeTypeHandle and the
ref-like QCallTypeHandle constructor. Its void* _ptr field remains refused. Any
future closed-type factory or handle mechanism needs independently proved exact
physical identity and dependency/effect semantics; it cannot be inferred from
the 14/64 frame-storage fixture or used to erase an original exceptional branch.
