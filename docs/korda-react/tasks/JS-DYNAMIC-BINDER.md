# JS-DYNAMIC-BINDER — bind managed dynamic operations and guard call-site rules

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Implement the proposed 0.2.0 contracts from Design `7b5dfab070687dbcfd1c09b0ca375a1b04a645aa`.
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
receiver[name] calls. The current nine scenarios are a bounded scalar/member proof.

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
