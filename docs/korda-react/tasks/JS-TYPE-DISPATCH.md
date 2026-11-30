# JS-TYPE-DISPATCH — intern constructed types and resolve exact semantic slots

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Implement the proposed 0.2.0 contracts from Design `8a7754388976442d3530a4d7825ed927d332a089`.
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
