# JS-DYNAMIC — preserve reflection, C# dynamic and expression semantics

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C03/04/05 version 0.1.0 from Design `35a2f96fd5d0f567671989b9daf4d0eb426846ad`, profile
B01/B12/B26/B27/B32 and `runtime-semantics.md` metadata/binder/expression rules.
Managed reflection and C# dynamic operate on managed descriptors and C# binding
rules. Native JavaScript property access remains the separately declared C06 API.

Start after JS-FOUNDATION with frozen descriptor/token/copy/retention contracts.
Acceptance requires JS-DECLARATIONS, JS-LOCATIONS, JS-NUMERICS, JS-EXCEPTIONS,
JS-PORTABLE-IL and JS-VALIDATION. JS-PORTABLE-IL owns emitted/loaded code and has no
reverse dependency on this public metadata/binder facade. Test doubles may stand
in for text/culture scheduling in isolated tests; actual text/member/loader joins
are required by JS-BCL and JS-LANGUAGE-COVERAGE.

## Ownership and mature sources

| Owned path | Responsibility |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.Lowering/Dynamic/` | Bound dynamic call-site facts and expression-node construction |
| `src/JavaScript/Korda.JavaScript.Analysis/Metadata/` | Reflection-use analysis, preservation requirements and dependency reasons |
| `packages/javascript/runtime/reflection/` | Type/MemberInfo/attributes/Activator facade over existing descriptors |
| `packages/javascript/runtime/dynamic/` | C# runtime binder, guarded rules and call-site caches |
| `packages/javascript/runtime/expressions/` | Expression object model, validation, interpreter and provider contract |
| `tests/JavaScript/Dynamic/`, `tests/JavaScript/Conformance/Fixtures/dynamic/` | Metadata/binder/expression/retention oracles |

Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`: DS-19/20
DependencyAnalyzer and ILLink TrimAnalysis HandleCallAction/FlowAnnotations/
RequireDynamicallyAccessedMembersAction; DS-21 Microsoft.CSharp RuntimeBinder
Bind/BindCore/BindCall and Semantics symbol/overload/conversion helpers;
DS-33 System.Linq.Expressions LambdaExpression.Compile, LightCompiler
TryCatchFinallyHandler.HasHandler/FilterPasses and ByRefUpdater classes, and
Interpreter.Run. EF Core `9e685c7a52d1a344d133a3d370e458db97417b3f`, DS-22/23
QueryableMethodTranslatingExpressionVisitor.Translate and NotTranslated handling
are provider-boundary references, not a mandatory EF runtime dependency. Preserve
MIT source/test notices and replace CLR handles/invocation machinery with C05.

## Ordered implementation and interfaces

1. Project retained descriptors to Type/MemberInfo/ParameterInfo/CustomAttribute
   data without manufacturing a second type identity. Constructed generic types
   use existing interned descriptors, generic arguments/constraints and slots.
   Respect BindingFlags, inheritance/hiding, visibility, selected member order,
   overload signatures and attribute inheritance/constructor behavior. Dynamic
   metadata strings cross JS-TEXT's managed-string boundary, not shape coercions.
2. Invoke reflected methods/constructors through exact call adapters, preserving
   value-type receiver locations, argument conversion, ref/out copy-back,
   TargetInvocationException rules and original inner exception. Activator,
   MakeGenericType/Method and GetType(string) use explicit scope and constraints.
   Read/write fields and properties through the correct location/accessor path.
3. Analyze known reflection strings/type values into narrow roots; propagate
   DynamicallyAccessedMembers/DynamicDependency requirements through calls/returns
   and unknown flow. For unresolved names require a declared retention scope or
   issue a build diagnostic with source/reason chain. Loader-defined descriptors
   follow portable-IL scope retention; they cannot resurrect silently trimmed
   members from an already linked assembly.
4. For each C# dynamic site retain operation kind, caller accessibility context,
   compile-time argument flags/types, names, ref/out kind, checked context and
   type arguments. Port runtime-binder candidate lookup, generic inference,
   applicable-member/conversion selection and better-member rules. Selected
   operations use C05 calls/conversions; `dynamic` is not implicit native truthy
   conversion or JS overload selection. Emit RuntimeBinderException with the
   selected API's error timing for inaccessible/ambiguous/no-applicable cases.
5. Implement guarded call-site rules keyed by runtime type and relevant argument
   facts, native shape only when an explicit dynamic object protocol requires it.
   Expando/dynamic-object mutation invalidates shape-dependent rules. Bound cache
   growth per site and use a bounded polymorphic cache plus megamorphic lookup;
   descriptor/module revisions invalidate affected guards. Respect dynamic
   operator, indexer, event, conversion and delegate cases including named/ref
   arguments; do not skip difficult forms as unsupported aliases.
6. Implement expression factories and immutable typed node graph with exact
   MethodInfo/MemberInfo, checked/lifted operators, constants, parameters, lambdas,
   quotes, blocks, assignments, loops/labels and supported factory EH nodes.
   Factory argument validation and C# source-lambda conversion are separate:
   Roslyn's expression-tree restrictions do not prohibit richer nodes built by API.
7. Interpret validated expressions without eval, using typed frames/locations,
   closure cells, C05 arithmetic/calls/exception protocol and selected delegate
   signatures. Compile(preferInterpretation) can use this interpreter; default
   Compile uses the selected portable-IL dynamic executor or precompiled semantic
   module route with the same return/error contract. It cannot become asynchronous
   or rely on a browser Function constructor. Constant build-time expressions may
   lower into the ordinary compiler pipeline under a semantic proof.
8. Preserve IQueryable's expression/provider contract. A provider reports a typed
   translation result or explicit unsupported node/member with source context.
   Keep server database execution/EF integration in C10/C11; a failed provider
   translation does not silently enumerate on the client.

## Acceptance

| Scenario | Expected result |
| --- | --- |
| Type identity after a private method-body change; two closed generic types | Existing stable identity unchanged; distinct type arguments/constructed statics preserved |
| Reflection Invoke on value-type receiver and ref/out parameters | Correct copy/location mutation and argument-array copy-back; TargetInvocationException wraps the original failure |
| BindingFlags, hidden/private members, inherited attributes and generic constraints | Selected .NET visibility/search/instantiation behavior; deterministic constraint failures |
| Unknown Type.GetType/member name without a retention root | Build diagnostic naming required scope and caller, not silent successful trimming |
| `dynamic` overloads int/long/object plus typed/null and named arguments | Same chosen method or ambiguity as .NET binder; JS coercion is irrelevant |
| Dynamic checked arithmetic, user conversion, indexer, event and ref argument | Exact selected C# operation, overflow and mutation behavior |
| Dynamic object changes member shape after a cached lookup | Old guarded rule invalidated; new value/error observed |
| Expression closure captures a variable mutated after Compile | Delegate observes shared capture cell with C# value/reference rules |
| Factory-created loop/try/filter/checked nodes under CSP without eval | Interpreted/portable execution agrees with .NET; no Function construction |
| Statement lambda cannot be converted to an expression tree in C# | Original Roslyn diagnostic; API-built Block/Loop remains independently supported |
| IQueryable provider rejects a method | Explicit translation failure; no automatic client evaluation |

Future commands: `dotnet test tests/JavaScript/Dynamic/Dynamic.Tests.csproj -c
Release --disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs
--suite dynamic --configuration Release --require-generated`. Use actual binder
and expressions upstream cases selected by API/operator, plus loader integration
from JS-PORTABLE-IL. Module-level runtime cases do not stand in for generated C#
dynamic-call-site acceptance at JS-LANGUAGE-COVERAGE.

Resource gates: ordinary static programs retain zero dynamic/reflection/expression
executor bytes. Every metadata root has an inspectable reason. Repeated reflection
queries reuse descriptor projections without duplicate type identities; dynamic
call sites have a bounded cache and release invalidated rules. Expression closures
retain only captured state. Measure monomorphic/megamorphic binding and interpreted
execution separately; use a reviewed 15% regression budget against the accepted
same-semantics baseline, not a comparison with incompatible native property access.

## Result and review

Report member/node coverage, source/test ports, generated call-site evidence,
retention explanations, cache invalidation and loader integration. Any remaining
platform limitation names a concrete member, host constraint and tested alternate
route. Shared registry/project/graph edits remain coordinator-owned.
