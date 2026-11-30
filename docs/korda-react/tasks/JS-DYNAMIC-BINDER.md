# JS-DYNAMIC-BINDER — bind managed dynamic operations and guard call-site rules

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Implement the proposed 0.4.0 declaration contracts from Design `9681ba890243fd82f44eb844d57e958c58e1f755`.
`public-contracts-core.md`, `public-contracts-backend.md`,
`compiler-frontend.md`, `language-implementation.md`, `runtime-semantics.md`
and `language-validation-round2.md` define the shared data and experimental limits.
Contracts: JS-C01, JS-C03, JS-C05, JS-C06, JS-C13. Linux is the only build-host scope.

Start dependency: **JS-FOUNDATION**. Foundation seeds the actual declaration
assembly, project registrations and fixture protocols; it implements no domain
algorithm. Work may begin using those real interfaces and independently verified
frozen inputs. No duplicate BoundModule/TypeId/runtime ABI is permitted.
Acceptance dependencies: **JS-METADATA-REFLECTION, JS-EXPRESSION-TREES, JS-TYPE-DISPATCH, JS-NUMERICS, JS-LOCATIONS, JS-CLOSURES-DELEGATES, JS-VALIDATION**. Acceptance consumes their actual
modules. A mock run cannot establish generated C# language coverage.

JS-METADATA-REFLECTION supplies managed symbols/constraints and JS-EXPRESSION-TREES
supplies typed rule execution where used. JS-DYNAMIC owns the integrated exact-member
manifest/retention gate. None of these tasks depends back on that integration gate.

## Exclusive files

- `src/JavaScript/Korda.JavaScript.Lowering/Dynamic/**`
- `packages/javascript/runtime/dynamic/**`
- `tests/JavaScript/DynamicBinder/**`
- `tests/JavaScript/Conformance/Fixtures/dynamic-binder/**`

The shared contract declaration files retain their separately named original
owners. This packet does not edit project/solution registration, another domain's
algorithms, graph, conformance runner or registry. JS-INTEGRATION owns final joins.

## Mature source and adaptation

Runtime deae2e32 Microsoft.CSharp/RuntimeBinder.cs BindCore,
CreateArgumentArray, PopulateSymbolTableWithName, CSharpArgumentInfoFlags,
CSharpBinderFlags, Semantics/ExpressionBinder overload/conversion routines,
ExpressionTreeRewriter and CallSite rule caches supply the mature algorithms.
Reuse narrow source ports and exact tests; do not replace the C# binder with JS
receiver[name] calls. The original nine scenarios are a bounded scalar/member
proof; the later R3-L17 invocation candidate below has separate evidence.

## Concrete algorithm and handoff

1. Preserve the actual compiler-emitted Binder payload and CallSite<T> delegate
   signature: operation, checked context, accessibility context, type arguments,
   argument names, compile-time-type/constant/ref/out/static-type flags. A statically
   typed object argument and a dynamic boxed int may select different overloads.
2. Populate symbols and conversions from retained managed metadata; implement
   candidate lookup, accessibility, inference, applicability, lifted/user/numeric
   conversion and better-member selection using pinned semantic routines. Preserve
   named source evaluation while reordering the already-evaluated arguments into
   parameter positions. Unknown shape is a diagnosed implementation gap, not a
   fallback to native truthiness or arbitrary property invocation.
3. Emit a typed rule plan with exact MethodReference/location/operator/conversion
   operations. Invoke real generated targets through shared dispatch. Bind failures
   have RuntimeBinderException identity/timing; user body exceptions retain their
   original managed identity and participate in caller EH.
4. Cache guarded rules by exact runtime types, relevant constants/null and context.
   Limit the polymorphic cache per site, then use a bounded megamorphic cache keyed
   by full guard. Module/descriptor changes invalidate dependent rules. A cache
   hit must not reuse captured argument values from the first call.
5. Implement Get/Set/Invoke/InvokeMember/Constructor/GetIndex/SetIndex/Convert/
   Unary/Binary/IsEvent payloads, including dynamic event add/remove and ref/out.
   ExpandoObject/DynamicObject implement explicit dynamic protocols with shape
   revisions and invalidation; they do not change ordinary managed object identity.
6. CallSite Target/Update delegates use ordinary nominal delegate semantics and
   preserve runtime return typing/boxing. Native dynamic access only occurs through
   an explicit C06 contract and foreign barrier.

## Required positive, negative and combination fixtures

| Input / operation | Required result / observation |
| --- | --- |
| dynamic int5 +2 and *3 | 7/15 through real generated CallSite<T> |
| dynamic target plus statically object versus dynamic int argument | Picks object1 versus int2; string overload3 |
| Named second:Mark2,first:Mark1 | Result12 with source trace21 |
| Dynamic property setter/getter and Add callback | Real generated accessor/method bodies and trace, no fixture-specific replacement |
| Checked dynamic MaxValue+1 | OverflowException |
| Missing member or invalid string->int conversion | RuntimeBinderException caught by generated C# |
| One site sees int,long,int | Guard changes preserve promotions and values; no cached first arguments |
| Ambiguous overload, inaccessible member, generic constraint and user operator | Same selection/error as .NET runtime binder |
| Expando changes member shape after a hit | Old rule invalidated and new result/error observed |

Each generated case records original source, .NET control, compiler/profile/body
hashes, canonical IR verification, emitted output and actual runtime/provider
closure. Preserve failure observations before repair. Record method/member IDs
and scenario IDs separately from input permutations, variants and assertion count.
The component lane may validate an owned artifact; only the generated lane may
claim C# -> IR -> JS behavior. Negative input must produce a structured diagnostic
at the responsible boundary, not an unexpected host exception.

Future commands:

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/DynamicBinder/DynamicBinder.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite dynamic-binder --configuration Release --require-generated
```

These are implementation acceptance commands, not a claim the product projects
already exist. Use the named pinned upstream tests and add the adversarial
combinations below; do not substitute only the research happy-path examples.

## Costs and completion gate

Ordinary static code retains zero binder/expression rule bytes. Per-site rule
cache is bounded and collectible; report hit/miss/megamorphic behavior separately.
No global cache may root arbitrary user receiver instances. Preserve exact/member
coverage and adapted upstream tests; successful nine-case scalar prototype is not
full dynamic language acceptance.

Completion requires source/license mapping, exact implemented symbols/shapes,
actual command results, unresolved branch/member inventory and independent peer
review. Research experiments do not authorize product implementation. Any real
platform constraint requires a precise failing operation plus tested alternate
routes; difficulty is not evidence of impossibility.

## R3-L17 reviewed invocation algorithm

Keep source evaluation, applicability, better-member selection and constraint
validation as distinct stages. Named arguments are evaluated in source order and
then assigned to real parameter positions. Ref/out arguments carry exact element
types and original locations. Delegate Invoke metadata supplies names; do not
guess framework Action/Func names from the caller. Static type receivers retain
their separate binder flag.

Use exact/lower/upper inference bounds over arrays and inherited generic
interfaces with declared variance. Validate the uniquely selected method's
constraints after overload selection; a rejected selected constraint must not
fall back to another overload. Nullable boxing admits the underlying type's
object, ValueType and interface targets. Apply the predefined signed-integral
target table after identity and one-way conversions. Convert the selected return
value using its actual method type and the call-site result type.

R3-L17 preserves the original 40/47 baseline failures, 13/38 extension failures,
18/36 independent failures and the two Int32 IComparable dependencies subsequently
exposed by the nullable repair. The final private candidate executes 157 inputs
per ordinary/optimized output: 47 main, 38 extended, nine original, 36 independent
and 27 exact Int32 comparison controls. All complete fixture observations match
the actual .NET PEs with zero frames. Four publications import the exact preceding
PEs; only the 27-input comparison fixture is a new source Emit in this delta.
The independent review hash is
008a8f43f2774e8ff5656f1afce326f56f44354bb04d304f71832e8ad05c2d07.

Integrate the required authoritative Type.Name metadata fact in every producer.
The private ten-rule cache does not discharge full DLR layering, megamorphic
behavior or invalidation. Optional/params, complete accessibility/hiding,
new()/unmanaged constraints, SetIndex, remaining operators and C03 dynamic
admission remain required. Compose the reviewed candidate and rerun affected
publications before treating any shared result as current.

The separate research composition is now complete for the affected corpus:
Design language-validation-round3 §29 records fresh import/emission and actual
native/dual-JS execution of 63 publications / 8,547 executions per output on the
reviewed combined core. Its source/record/replay review scopes are explicit;
original private publications retain their identities. Future product integration
and any subsequent changed core still require their affected acceptance gates.
