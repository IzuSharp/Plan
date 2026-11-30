# JS-METADATA-REFLECTION — retain metadata and invoke exact managed members

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Implement the proposed 0.2.0 contracts from Design `8a7754388976442d3530a4d7825ed927d332a089`.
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
