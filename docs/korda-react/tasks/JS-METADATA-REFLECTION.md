# JS-METADATA-REFLECTION — retain metadata and invoke exact managed members

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Implement the proposed 0.4.0 declaration contracts from Design `7742a627efd00dcf9a0c88cd6d0a122100ab2e2c`.
`public-contracts-core.md`, `public-contracts-backend.md`,
`compiler-frontend.md`, `language-implementation.md`, `runtime-semantics.md`
and `language-validation-round2.md` define the shared data and experimental limits.
Contracts: JS-C01, JS-C03, JS-C04, JS-C05, JS-C13. Linux is the only build-host scope.

Start dependency: **JS-FOUNDATION**. Foundation seeds the actual declaration
assembly, project registrations and fixture protocols; it implements no domain
algorithm. Work may begin using those real interfaces and independently verified
frozen inputs. No duplicate BoundModule/TypeId/runtime ABI is permitted.
Acceptance dependencies: **JS-DECLARATIONS, JS-TYPE-DISPATCH, JS-LOCATIONS, JS-EXCEPTIONS, JS-VALIDATION**. Acceptance consumes their actual
modules. A mock run cannot establish generated C# language coverage.

JS-DYNAMIC is the integration/manifest gate. This packet owns metadata analysis
and public reflection runtime. JS-PORTABLE-IL owns new assemblies/builders/execution;
reflection consumes their registered descriptors without a reverse dependency.

## Exclusive files

- `src/JavaScript/Korda.JavaScript.Analysis/Metadata/**`
- `packages/javascript/runtime/reflection/**`
- `tests/JavaScript/MetadataReflection/**`
- `tests/JavaScript/Conformance/Fixtures/metadata-reflection/**`

The shared contract declaration files retain their separately named original
owners. This packet does not edit project/solution registration, another domain's
algorithms, graph, conformance runner or registry. JS-INTEGRATION owns final joins.

## Mature source and adaptation

Runtime deae2e32 RuntimeType/RuntimeMethodInfo and
System.Private.CoreLib/System/Reflection/MethodBaseInvoker.cs CheckArguments,
InvokeWithNoArgs/OneArg/FewArgs/ManyArgs and CopyBack define invocation staging.
ILLink TrimAnalysis FlowAnnotations, HandleCallAction and dynamically-accessed-member
requirements define retention propagation; metadata visibility comes from actual
ManagedAccessibility/MethodImpl/custom-modifier data, not export-name guesses.

## Concrete algorithm and handoff

1. Project retained type/member/parameter/attribute metadata using existing
   descriptor identities. Preserve binding flags, inheritance/hiding, exact
   accessibility, generic contexts, return/parameter custom modifiers, properties,
   events and explicit method implementations. Cache projections without creating
   a second managed type identity.
2. Lookup overloads by the selected binding API, including ambiguous/no-member
   outcomes and declared-only/static/instance rules. Constructor lookup never
   accidentally inherits a base constructor. Default binder conversion is explicit;
   missing metadata requires a retention diagnostic rather than invented shape.
3. Check target and argument count/conversions before invoking. Copy argument slots;
   ref/out locations refer to those copied slots. Invoke the exact real managed
   body under the Runtime-compatible catch/wrap policy. Copy ref/out back at the
   source-defined successful-return point; a throwing body does not automatically
   publish its temporary argument updates.
4. TargetInvocationException wrapping owns a real managed EH activation. Preserve
   inner identity and DoNotWrapExceptions behavior; an ordinary JS catch cannot
   correct first-pass filter ordering. Property access invokes exact accessors;
   field access preserves readonly/type/bounds policies and typed copy rules.
5. MakeGenericType/Method validates arity and full constraints before interning;
   Activator follows actual constructor/default value semantics. Type.GetType and
   Assembly scopes use admitted module identities; no browser reflection on JS shape.
6. Retain known reflection targets and propagate DynamicDependency/annotations.
   Unknown flow requires explicit retained scope. Dynamic load scopes keep open
   dispatch roots; a trimmed member cannot silently resolve after loading code.
7. CustomAttributeData does not run attribute constructors; GetCustomAttributes
   runs the actual permitted constructors/setters and preserves exceptions/order.
   Attribute inheritance and duplicate policy are separate tests.

## Required positive, negative and combination fixtures

R3-L17 requires an authoritative simple-name fact from each actual type
definition. Type.Name composes array/pointer/ref suffixes over that fact; scoped
runtime keys and constructed-type display strings are not a substitute. Propagate
the fact through every metadata producer, including independently compiled
assembly hosts. Preserve IsAbstract and public parameterless-constructor facts
for subsequent constraint validation without counting their presence as an
implementation of new()/unmanaged constraints. The six independently checked
name shapes include rectangular/jagged arrays, nested constructed generics,
closed framework generics, pointers and delegates.

The subsequent E06 producer audit requires the same facts from all single-PE,
multi-PE and serializer metadata producers. Compare every owned definition with
an independently enumerated defining PE; do not derive the expected owned set
from the producer being checked. Cross-check simple name, abstract flag and
public instance parameterless constructor against raw metadata as well as
reflection. Same-named types from different defining assemblies retain distinct
identities and constructor facts. Missing owned rows and missing/changed facts
must reject before publication. The reviewed private control covers nineteen
owned definitions and 546 external-header occurrences, plus seven mutations.
These counts are scoped source evidence, not complete constructor constraints.

When composing modules, preserve each authoritative table explicitly. Required
closed value-layout rows cannot be inherited only from the first module. Join
them by scoped closed type identity and require exact equality for duplicates;
reject conflicting rows or an absent table in a layout-aware profile. Ordinary
metadata generation must not execute source constructors or user hash methods.
The new layout/cache controls and their affected replays remain prerequisites to
accepting that layout profile. The existing public declaration and wire versions
are independent of these private research facts.

| Input / operation | Required result / observation |
| --- | --- |
| GetMethod exact int overload and invoke Add on X2 with3 | Result5, original X2, name Add |
| Invoke Mutate(ref2,out0) | Caller array receives5/10 after success |
| Setter reflection with side effect | Actual setter runs, trace and field match .NET |
| Private method with NonPublic/Instance versus default flags | Found only under the correct accessibility policy |
| Generic Echo<int> plus violated class constraint | Correct result9; invalid construction rejected before invocation |
| Throwing reflected method with finally and outer filter | TargetInvocationException retains inner; finally precedes outer filter as in Runtime invoker |
| Unknown reflection target without roots | Closure diagnostic naming the requiring member and source |
| Private implementation edit | Stable managed identity, revised body/cache content only |

Each generated case records original source, .NET control, compiler/profile/body
hashes, canonical IR verification, emitted output and actual runtime/provider
closure. Preserve failure observations before repair. Record method/member IDs
and scenario IDs separately from input permutations, variants and assertion count.
The component lane may validate an owned artifact; only the generated lane may
claim C# -> IR -> JS behavior. Negative input must produce a structured diagnostic
at the responsible boundary, not an unexpected host exception.

Future commands:

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/MetadataReflection/MetadataReflection.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite metadata-reflection --configuration Release --require-generated
```

These are implementation acceptance commands, not a claim the product projects
already exist. Use the named pinned upstream tests and add the adversarial
combinations below; do not substitute only the research happy-path examples.

## Costs and completion gate

Reflection data is separately reachable; ordinary static programs pay no full
metadata-table cost. Queries reuse interned projections. Invocation caches are keyed
by exact closed signature and policy, not only method name. Report retained bytes,
query/invoke allocations and actual reflection branch coverage independently.

Completion requires source/license mapping, exact implemented symbols/shapes,
actual command results, unresolved branch/member inventory and independent peer
review. Research experiments do not authorize product implementation. Any real
platform constraint requires a precise failing operation plus tested alternate
routes; difficulty is not evidence of impossibility.

## R3-L16 reviewed field-token context

Field ldtoken records the resolved caller declaring-type and field-type context
before passing a handle to a nongeneric helper. For the selected Runtime handle
APIs, distinguish the approximate shared owner of an instance field from the
exact constructed owner of a static field. Reference generic arguments can become
System.__Canon; generic value-type arguments recursively preserve their definition
and canonicalize their arguments. Do not confuse this CLR sharing descriptor
with the independently versioned public C03 canonical IR.

GetFieldFromHandle must preserve its actual default-owner and compatible explicit
owner behavior. GetValue validates the returned declaring type, retaining
TargetException for a null instance target and ArgumentException for an incompatible
nonnull target. Expression.Field validates its receiver against the same resolved
metadata. Field storage policies and reflection object identity stay within their
existing owners instead of manufacturing a second descriptor system.

Design language-validation-round3 §25 records the retained seven independent
controls, the 72-input owner/field/handle matrix and twenty TypeHandle observations,
including default-handle-to-null. Reproduce those actual source inputs against
.NET before extending more handle branches. They participate in the reviewed
2,543-request candidate and completed 5,679-request shared combination; none
executes managed varargs or closes arbitrary token, access or invocation APIs.

## R3-L19 closed layout discovery and selected-module producer gate

Implement the concrete producer/merge rules in Design
`language-implementation.md` §19 and `language-validation-round3.md` §28. The
private probe has now executed the layout profile; it does not alter this task's
fixed public contract version or authorization state. Metadata analysis owns the
facts and discovery pass; JS-TYPE-DISPATCH consumes their existing scoped type
identity and virtual slots. JS-LOCATIONS remains the storage/box owner.

1. Emit simpleName, isAbstract and hasPublicParameterlessConstructor for both
   owned definitions and reachable external headers. Independently enumerate all
   definitions in each actual PE for the expected set. Do not let a missing
   producer row remove its own expected comparison. Preserve initializer ownership
   on every definition, including types whose records gain additional fields.
2. Emit required closed layout rows with managed size, ordered instance fields,
   exact substituted field types/identities, offsets, sizes, categories, reference
   containment, overlay, InlineArray and exact Equals/GetHashCode override facts.
   An override must be virtual, have the exact Object base slot and signature;
   hidden methods and unrelated overloads do not qualify.
3. Keep declaredStorageSize separate from the pinned hash-profile
   declaredFieldSize. Ordinary nested values contribute one to the latter,
   following MethodTableBuilder's zero logarithmic field-size entry. Scalars,
   enums and pointers use the selected physical category. Do not replace this
   profile fact with a general sizeof sum. Validate every actual field extent.
4. Discover closed types from actual MethodSpec contexts, including locals and
   operands inside generic method bodies. Seed a queue from closed references;
   resolve metadata with the exact declaring/method argument environments and
   enqueue newly discovered contexts. For a multi-module producer, both seed and
   successor filters use the complete explicitly selected owned set. Keep emitted
   generic bodies unchanged; no user method, constructor or hash callback is run
   for discovery.
5. Deduplicate successfully scanned resolved contexts. Use the position-aware
   formal-variable flow and composed wrapping-cycle rule in the continuation
   below; an all-argument containment heuristic incorrectly rejects finite swaps
   and constant resets. Deferred paths do not mark a context completed. Product
   admission must provide an admitted runtime layout route or diagnose the missing
   profile; it must not silently omit a required row or declare legal CLR method
   recursion invalid. Broader dictionary support remains separately tracked.
6. Merge all selected modules explicitly: owned type/method identities are unique;
   external headers and closed layouts admit structurally identical duplicates
   once and reject inconsistent rows. A layout-aware profile requires a table in
   every input module, even when that table is empty. Reject duplicate assembly
   identities and owned definitions leaked into external headers. Preserve every
   initializer edge; using only the first module's layout table is invalid.
7. When adapting an existing metadata producer, count every source splice and
   fail on zero/multiple matches. The reviewed scoped probe has eleven exact
   adapter splices, two owned/external fact sites and two selected-owned discovery
   checks. Its repaired initializer anchor includes the full type-record prefix.
   Carry the same semantic obligations into formal producer code without a
   runtime dependency on text-patching scripts.

Required acceptance reconstructs two actual three-PE graphs. The first contains
public/private/abstract constructor types, nested generics, two same-named classes
and module initializers returning 17/29; its five generated initializer/name
inputs must agree with the unchanged PEs. The second has App calling a generic
method in B with value types from A. The body alone declares `Envelope<T>` with a
T field and byte tail. Execute 1/4/8-byte nested values, a nullable reference field
with observable hash calls, same-named structs in A/B and initializers 41/53.
The retained old assembly-only producer misses four closed Envelope layouts and
fails fifteen of eighteen generated requests; the corrected producer passes all
eighteen. Keep that actual failed producer as a test oracle for discovery coverage.

The reviewed source experiment independently checks nineteen and twelve owned
PE definitions, respectively; 546/538 header occurrences contain 197/180 unique
headers within their groups. Each group rejects seven deleted/changed type/fact
controls. All six modules union 36 layout occurrences into nineteen keys. Add
six explicit union refusals: conflicting size, containsReferences, Equals override,
hash override, absent table and duplicate assembly. Mutation counts do not replace
native execution, and header counts across the groups must not be added as unique
types. Both emitted variants must preserve the complete returned/error records
and zero residual EH frames. Retain source/PE/host/helper joins and transitive
publication freshness before and after the actual consumer run.

## Finite discovery and open layout fact production

Design `language-implementation.md` §20 and `language-validation-round3.md` §30
continue the earlier closed-layout producer with position-aware finite discovery,
open TypeDef templates and independently measured native alignment. Implement the
metadata contract below without executing user code or changing the eager generic
method/type IR. Producing a template, including one for an unsupported shape, does
not authorize its runtime use. Factory execution and its independent acceptance
remain separate evidence from these producer obligations.

### Position-aware discovery and completed-context policy

Capture the open method definition's references and its closed metadata scan in
matching order. Define each context vector as declaring-type arguments followed
by method arguments. For each source/destination formal position, record no edge,
a direct parameter edge, or an edge beneath a type constructor. Closed constants
have no dependency; equal instantiated values do not identify formal positions.
Compose matrices along the actual call path, preserving a wrapping edge whenever
any participating edge wraps. For every ancestor with the same method definition,
stop that metadata-discovery path only if the composed graph has a cycle containing
a wrapping edge. Permutations and constant resets are finite. A mixed path can
have an expanding composed cycle even when each individual transformation does not.

Use Runtime RecursionGraph.AddDependency/HasExpandingCycle for the formal-variable
and cycle reasoning; do not transplant its parent/interface declaration rejection
policy onto legal recursive method bodies. The pass may defer an unbounded family
without declaring the C# invalid. No fixed depth limit substitutes for the graph.
Only successfully admitted/scanned contexts belong to the completed set. Deferred
contexts must not mark that set; a later finite path can scan the same context and
remove its deferred record. Validate reference shape/definition matching before
publishing successful processing, and abort a failed scan without publishing
partial metadata. Both seed and successor ownership checks use the complete
selected-module set, not only the entry assembly.

### Additive template and alignment records

Emit two separately identified arrays in every selected module, including empty
arrays. Preserve existing closed valueLayouts and all eager executable IR.

| Record field | Required producer meaning |
|---|---|
| Template key/definition and genericArity | Same owned open generic value TypeDef key with full assembly scope; total arity includes enclosing-type parameters |
| layout, pack and declaredSize | Actual TypeDef layout flag and raw ClassLayout metadata; preserve raw Pack=0 and distinguish metadata Size from physical size |
| isByRefLike and InlineArray facts | Actual TypeDef/attribute metadata, including unsupported consumer profiles; no support inference from table presence |
| overridesEquals, overridesGetHashCode and hashMethod | Exact Object virtual slots; hidden methods and generic/unrelated overloads do not qualify |
| fields | Instance fields only, in strictly increasing valid FieldDef token order `0x04000001..0x04ffffff`; key/name/open TypeRef/metadataToken and an explicit offset only for Explicit layout, otherwise null |
| Open TypeRef | Parameter position and owning TypeDef, nested arguments and element information; nested Outer<T>.Inner<U> retains both parameters and their real owner |
| Alignment key/alignment/authority | An independently measured native alignment for each existing closed reference-free value row; no fabricated alignment for reference-containing or excluded byref-like values |

Produce templates directly from owned TypeDefs, excluding enums and nongeneric
definitions. Do not guess new closed instantiations to manufacture an open row.
For alignment, use a host-owned Sequential, Pack=64 probe with `byte Prefix; T Value`
and compute the address difference to Value using local/field-address IL. Pack 64
is the pinned native DEFAULT_PACKING_SIZE. Check a power of two in 1..64; do not
infer alignment from sizeof, maximum visible field width or a predicted factory
answer. The probe invokes no user constructor/hash/equality/initializer. Native
closed size/offset facts retain their separate established producer route.

Merge all selected modules by full identity. Require both arrays in every module,
accept equivalent keyed duplicates, reject conflicts and unowned/wrong-definition/
wrong-arity templates, and compare field identity/open type/order with the actual
owned TypeDef. Reject repeated, out-of-range or wrong-table FieldDef tokens and
invalid Sequential offsets. Alignment rows must refer to existing closed
reference-free rows, be valid native alignments and cover every eligible row.
Reject orphan rows, missing alignment and alignment attached to a GC-containing
row. Duplicate table insertion order may change the final array order; compare
keyed contents while keeping every pre-existing merged array unchanged.

### Required producer and composition controls

Reconstruct original32, supplement23 and alternate-path4 as 59 requests in both
single-PE and three-PE forms. Preserve the old and finite-only result stages. The
finite/physical-size baseline still has nine demands for growing closed layouts;
NoLayout controls establish that expansion alone is not a failure. Add the
42-request proof from fourteen families at depths 0/1/2, including nonaligned
Size=5/7 children and generic declarations, Pack=1, Boolean/enums, empty/nested
values, InlineArray, real override and hidden-slot cases. Before the factory,
its preserved baseline is 14 equal records, 26 KJS.ValueHashLayout failures and
two KJS.PhysicalLayout failures per PE form/output; do not weaken those inputs.

Independently measure 24 native types in each PE form with a separately declared
OracleProbe<T>: return actual sizeof(T), native field-address alignment and wrapper
size. Include Sequential Size=5 with alignment4/wrapper12, Explicit Size=13 with
alignment8/wrapper24, Pack=1 byte+Int64 size9/alignment1/wrapper10 and generic nested/
InlineArray/phantom/override values. These are native measurements, not generated
JS execution of the unsafe measurement probe. Include Zed-before-Alpha field names
to expose accidental alphabetical ordering and nested parameter-owner controls.

Retain all seventeen producer mutation refusals and the equivalent-duplicate
acceptance; add token values from another metadata table, zero RID and the two
valid range boundaries to the field-token integrity controls. Include the
explicit `valid token + 2^32` control: a bitwise table-byte test must not coerce an
out-of-range Number into a valid token. Preserve prior RID-zero and wraparound
acceptance failures as regression evidence. Check native facts without consulting
the runtime factory. Preserve the earlier equivalent-duplicate
checker correction as instrumentation history. A required final join compares
exact-row priority, factory demand and failure-cache behavior through actual C#
consumers; source/record checks alone do not certify that runtime stage. Pins,
public wire versions, graph ownership and task status remain unchanged.
