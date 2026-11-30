# JS-FRONTEND — bind C# and preserve semantic plans through official Emit

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement proposed declaration contracts 0.4.0 from Design `fa5cce8d2715d1ef1be3e6cdc93af939a34a3331`.
The authoritative declarations are `public-contracts-core.md`,
`public-contracts-backend.md` and `public-contracts-ecosystem.md`; selected language
architecture is `compiler-frontend.md` and `language-implementation.md`.
Product implementation remains unauthorized. Linux is the build-host scope.

Start after **JS-FOUNDATION**, which seeds real contract types and project/fixture
registration without domain algorithms. Acceptance requires **JS-STATIC-IL-IMPORT, JS-IR, JS-VALIDATION**.
Use frozen real interface fixtures to begin in parallel; substitute components
cannot establish emitted C# language coverage. This packet owns no graph, registry,
solution-wide edits or another module's source.

## Exclusive paths

- `src/JavaScript/Korda.JavaScript.Contracts/Frontend/FrontendContracts.cs`
- `src/JavaScript/Korda.JavaScript.Frontend.Roslyn/Binding/**`
- `src/JavaScript/Korda.JavaScript.Frontend.Roslyn/SourcePlans/**`
- `src/JavaScript/Korda.JavaScript.Frontend.Roslyn/Operations/**`
- `src/JavaScript/Korda.JavaScript.Frontend.Roslyn/Diagnostics/**`
- `src/JavaScript/Korda.JavaScript.Frontend.Roslyn/Frontend.cs`
- `tests/JavaScript/Frontend/**`
- `tests/JavaScript/Conformance/Fixtures/frontend/**`

## Source and selected route

Use Microsoft.CodeAnalysis.CSharp5.12.0, Roslyn source
1324e1d34a0490454837a22370e75bbaeecffb87 (MIT). Public SemanticModel/IOperation,
GetForEachStatementInfo/GetAwaitExpressionInfo, body-level CFG and actual
CSharpCompilation.Emit are the selected route. SourceOperations is a targeted
analysis/direct-import option; a second full record/closure/async synthesizer is
not an acceptance requirement. JS-STATIC-IL-IMPORT owns the real binary importer.

## Implementation sequence

1. Build CSharpCompilation from FrontendRequest's exact sources, references,
   settings and tracked generator output. Run generators once in the managed
   build/generator host. Original errors stop publication; keep warning IDs/spans.
2. Bind explicit and implicit symbols, but keep Roslyn objects provider-private.
   Stable keys contain assembly/load scope and canonical declaration signatures;
   content hashes are separate revisions. Declaration shapes are normalized by
   JS-DECLARATIONS, not guessed from display strings.
3. Obtain supported executable roots, then public operation/CFG facts. Preserve
   selected overload/conversion/foreach/awaiter/deconstruction, checked mode,
   definite assignment/nullability/ref escape and exact source evaluation order.
   Unknown projection gaps matter only to a required source plan/direct adapter;
   the main Emit route is not rejected merely because an operation projects None.
4. Before Emit, capture NativeSourceCallSite with exact target/containing method,
   parameter versus source ordinals, Explicit/DefaultValue/ExpandedParams presence,
   bound types/ref kinds/defaults and source snapshot hash. Retain imported binding
   identity; a native argument omitted in source differs from an explicit default.
5. Introduce durable unique marker/trampoline symbols for plans erased by IL.
   Rebind the original argument list under the chosen exact signature so named
   evaluation remains unchanged. Emit attributed carrier metadata; validate the
   .NET pre/post-rewrite oracle equivalence. No PDB-span or source-text heuristic
   correlates plan to emitted operation.
6. Run official Emit once, producing PE/PDB and compiler/source hashes. Supply
   SourceSemanticPlans plus carrier uses to IStaticIlFrontend. SourcePlanConsumption
   requires exact marker/payload/hash matching and a real canonical owner/node.
   Missing/duplicate/stale/unconsumed plans fail closed. Generic/ref/conditional
   shapes require concrete adapters and tests; unsupported experiment shapes stay
   in the implementation backlog, not permanent exclusions.
7. Preserve original PDB/debug origins and generated-source parentage. Do not
   assign fictional C# spans to generated control code. Record schema/package/
   profile revisions; no partial artifacts on cancel/error.
8. Track the complete stable language/syntax/operation inventory. The pinned
   package-upgrade gate classifies new shapes and source-only semantic obligations.

## Acceptance inputs

| Case | Required output |
| --- | --- |
| checked(a+b) under method-body operation | Checked bound fact and exact emitted arithmetic |
| F(b:Next(b),a:Next(a)) | Source trace b,a with formal positions a,b |
| Native Foo() versus Foo(explicitDefault) | Equal pre/post-rewrite .NET result, distinct presence plans and exact canonical marker consumption |
| Same-line repeated native calls | Different call occurrence IDs and no PDB ambiguity |
| Marker deleted/duplicated or source hash changed | Structured source-plan diagnostic and no accepted module |
| Missing required/init/ref-escape/ambiguous overload | Original Roslyn diagnostic and origin |
| Record/union/closure/async body | Actual official emitted synthesis imported, no fake empty member |

Compile/run positive and negative generated source under the pinned .NET control.
The existing34 compile-time snippets remain compile-time evidence; actual
11native-presence cases are distinct C06 generated evidence. This packet's final
gate ends at actual source binding/Emit and independently verified canonical
artifacts, using its accepted importer/IR dependencies. JS-INTEROP owns the real
native arity0/1 execution gate; JS-LANGUAGE-COVERAGE owns the full language/EH/
numeric execution join with the real backend/runtime. Both consume these exact
source/marker fixtures. Do not add a cyclic dependency or a private replacement
emitter/runtime to report those downstream observations as frontend acceptance.
The runner records the module lane and actual source/Emit/IR provenance. Future commands:

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Frontend/Frontend.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite frontend --configuration Release --require-generated
```

Use one semantic model per source snapshot and bounded per-body traversal. Do not
rebind per operation or execute user constructors/getters during compilation.
Measure binding/Emit/import separately; reject unreviewed15% same-fixture time or
allocation regressions. JS-FRONTEND uniquely owns FrontendContracts.cs after the
Foundation seed; StaticIL/PortableIL consume that same file.


## Round-three bounded research increment

Design's language-validation-round3.md R3-CT01 records 50 actual Roslyn driver
cases: 32 emitted metadata results, 17 binding negatives and one Emit-only
CS4007 ref-like lifetime failure. Preserve diagnostic phase, symbol/constant
selection, mapped source span, actual backing-field/attribute metadata,
reference-only stubs and the InitLocals flag. Successful binding is insufficient
to accept Emit; successful Emit is insufficient to claim generated runtime
behavior. R3-L05/L07 separately execute the selected binding-dependent programs
through the shared source/PE/typed-CFG/static-JS route. The public C03 and final
product gates remain unchanged. Toolchain TG-R3-01–04 owns the actual incremental
and classic generator driver observations and their cache/lifecycle limits.

R3-CB01 separately asserts 23 real compiler inputs, including old-reference
capability versus language-version checks, exact extern-alias assembly owners,
name/accessibility failures and literal types. The C# 15 nonvirtual static
interface relaxation is tested with real netstandard 2.0 metadata and C# 14
negative controls; default/abstract/virtual/protected runtime requirements are
not erased. Four emitted libraries then run through PE import/JS with ten
current-.NET comparisons. This is stronger than a current-reference positive,
but is not an old-CLR execution claim.


## R3-L13 static-IL extension admission

The reviewed ordinary importer decodes actual mkrefany/refanyval/refanytype and
retains source/external IsByRefLike metadata. Eight preserved PE negatives and
nine C# diagnostic sets distinguish exact typed-profile rejection from the CLR's
actual behavior; the executable nested-TypedReference PE remains an admitted
positive even though C# source forbids that construction. Do not infer a CLR JIT
rejection from every typed-profile rejection or treat ILVerify Code=None as a
successful proof. The five unchanged Roslyn TypedReference programs execute; this
does not close the OperationKind.None source-adapter obligation in CB-24.
See Design language-validation-round3 §21 for review, provenance and limitations.
