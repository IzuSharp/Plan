# JS-EXPRESSION-TREES — execute typed expression factories and provider graphs

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Implement the proposed 0.4.0 declaration contracts from Design `0d1c8a51c164ba0b81d386a0f57a2740577cce1d`.
`public-contracts-core.md`, `public-contracts-backend.md`,
`compiler-frontend.md`, `language-implementation.md`, `runtime-semantics.md`
and `language-validation-round2.md` define the shared data and experimental limits.
Contracts: JS-C01, JS-C03, JS-C05, JS-C10, JS-C13. Linux is the only build-host scope.

Start dependency: **JS-FOUNDATION**. Foundation seeds the actual declaration
assembly, project registrations and fixture protocols; it implements no domain
algorithm. Work may begin using those real interfaces and independently verified
frozen inputs. No duplicate BoundModule/TypeId/runtime ABI is permitted.
Acceptance dependencies: **JS-METADATA-REFLECTION, JS-NUMERICS, JS-LOCATIONS, JS-CLOSURES-DELEGATES, JS-EXCEPTIONS, JS-VALIDATION**. Acceptance consumes their actual
modules. A mock run cannot establish generated C# language coverage.

The current14scenario metadata/expression experiment establishes only named
subsets. This packet must implement and test full selected factory/node families,
including EH/loops/capture, rather than treating that bounded evaluator as complete.
JS-DYNAMIC consumes this component; source statement methods stay static JS.

## Exclusive files

- `packages/javascript/runtime/expressions/**`
- `src/JavaScript/Korda.JavaScript.Library/Expressions/**`
- `tests/JavaScript/ExpressionTrees/**`
- `tests/JavaScript/Conformance/Fixtures/expression-trees/**`

The shared contract declaration files retain their separately named original
owners. This packet does not edit project/solution registration, another domain's
algorithms, graph, conformance runner or registry. JS-INTEGRATION owns final joins.

## Mature source and adaptation

Runtime deae2e32 LambdaExpression.Compile and Interpreter/LightCompiler.cs
CompileBinaryExpression, CompileLambdaExpression, CompileTryExpression,
TryCatchFinallyHandler and ByRefUpdater classes are MIT algorithm sources. EF Core
9e685c7a52d1a344d133a3d370e458db97417b3f QueryableMethodTranslatingExpressionVisitor
is a provider boundary reference, not a mandatory browser EF runtime.

## Concrete algorithm and handoff

1. Build immutable typed expression nodes through exact factory member adapters.
   Validate operands, selected operator/member, lift/null flags, labels and
   parameter scopes at construction. Preserve parameter object identity, quoted
   lambdas and declared delegate signature. C# expression-lambda conversion
   restrictions do not limit the richer graph that factories can construct.
2. Compile valid graphs to an owned typed expression execution plan with frame
   slots, shared captured cells and explicit locations. This is a library-level
   interpreter route for Expression.Compile, not the ordinary compiler backend.
   No eval or Function constructor is required; default/preferInterpretation may
   choose this conforming route where code generation is unavailable.
3. Evaluate arguments left-to-right and copy values by declared type. Checked and
   lifted arithmetic use C05 helpers; custom operators call exact generated methods.
   Member/call/new nodes use shared metadata/call adapters without reflection's
   extra invocation wrapper when the expression semantically calls directly.
4. Implement Block/Assign/Conditional/Loop/Label/Goto and closure frames. Nested
   lambdas capture shared cells; each invocation has independent ordinary locals.
   Ref arguments use locations and required copy-back boundaries, not raw arrays.
5. Expression try/filter/finally/fault nodes participate in the same first-pass
   managed search as generated callees. A nested evaluator native catch cannot
   let a caller filter observe an exception before its own intended handler.
6. IQueryable exposes its expression/provider graph. A provider either returns
   the declared translation or an explicit unsupported node/member; it cannot
   silently enumerate on the client. Preserve expression metadata for tooling and
   closure roots, with explicit descriptor revisions.

## Required positive, negative and combination fixtures

| Input / operation | Required result / observation |
| --- | --- |
| Source lambda checked(x*2+3) compiled with interpretation | x4/-2 produces11/-1; actual C# factory calls are generated |
| Factory Block with variable assignment and multiply | Input3 returns25, variable identity/scopes respected |
| Conditional x>2 ? x+1 : x-1 | Inputs1/4 return0/5 without evaluating both branches |
| Expression.Call real source Twice | Exact generated method executes, result12 |
| Checked MaxValue+1 | OverflowException |
| Nested lambda captures changed variable | Shared cell observed after outer frame exits |
| Factory Loop/Try/Filter under no-eval CSP | Exact control and filter/finally order; verifier rejects unbound label/parameter |
| Provider cannot translate selected call | Explicit translation error, no client enumeration |

Each generated case records original source, .NET control, compiler/profile/body
hashes, canonical IR verification, emitted output and actual runtime/provider
closure. Preserve failure observations before repair. Record method/member IDs
and scenario IDs separately from input permutations, variants and assertion count.
The component lane may validate an owned artifact; only the generated lane may
claim C# -> IR -> JS behavior. Negative input must produce a structured diagnostic
at the responsible boundary, not an unexpected host exception.

Future commands:

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/ExpressionTrees/ExpressionTrees.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite expression-trees --configuration Release --require-generated
```

These are implementation acceptance commands, not a claim the product projects
already exist. Use the named pinned upstream tests and add the adversarial
combinations below; do not substitute only the research happy-path examples.

## Costs and completion gate

Static programs retain zero expression executor bytes after closure analysis.
Execution frames use bounded slots and captured cells only for actual captures.
Cache compiled plans by immutable graph/metadata revision; no unbounded global
lambda roots. Separate factory validation, compile cost and execution throughput;
apply reviewed15% same-semantics regression gates.

Completion requires source/license mapping, exact implemented symbols/shapes,
actual command results, unresolved branch/member inventory and independent peer
review. Research experiments do not authorize product implementation. Any real
platform constraint requires a precise failing operation plus tested alternate
routes; difficulty is not evidence of impossibility.

## R3-L16 reviewed comparison and constant-timing mechanisms

The independently reviewed 2,543-request candidate and its completed shared
5,679-request combination are recorded in Design language-validation-round3 §25.
The expression portion retains the original nullable, mutable-box and nested
lambda counterexamples; input counts do not close every factory/node family.

Resolve Nullable<T> to T before selecting a numeric comparison, then apply the
factory's lifted null/result rules. Preserve unsigned width and floating unordered
behavior. Required acceptance includes the actual six-type/six-operator/two-mode
matrix and the original 66-input independent control; truncating fractions to i4
or interpreting UInt64 as signed is a real semantic failure.

ConstantExpression.Value retains its original object identity. Default Compile
captures embeddable primitive values at that compilation, while admitted bound
struct constants retain their box. Count access edges, including repeated use of
one node; group by box identity and declared type. More than two uses require the
Runtime-compatible per-invocation entry cache. Nested lambdas have separate caches;
literal-lambda Invoke contributes to its caller's scope. Compile(true) retains its
separately observed constant path. A reusable structural plan must create fresh
per-Compile primitive captures and fresh per-invocation bound caches; graph identity
alone cannot justify reusing either mutable value snapshot.

Retain tests that mutate a box before Compile, between two Compile calls, before
invocation, inside the expression, and while evaluating a nested call argument.
Check original Constant.Value identity, both delegates' values, reference/type
grouping and nested/literal-lambda entry timing. The original twelve independent
cache controls and 24 scope controls remain required alongside the 44 constant
mode inputs. Factory validation, loops/EH, provider translation and full reflection
are still required work; this packet remains an unauthorized planned candidate.
