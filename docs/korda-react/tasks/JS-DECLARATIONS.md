# JS-DECLARATIONS — preserve managed types, synthesis and dispatch

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C02/03/05 version 0.1.0 from Design `35a2f96fd5d0f567671989b9daf4d0eb426846ad`,
`compiler-frontend.md`, `runtime-semantics.md` and `language-coverage.md` F04/05/07/08/09.
Use shared generic bodies with required type dictionaries, explicit semantic
slots and synthesized-member recipes. React native Props specialization remains
JS-C08; ordinary C# class/struct/union semantics cannot change to simplify it.

Start after JS-FOUNDATION with test doubles implementing its actual frozen
symbol/IR and CopyValue interfaces; do not copy their definitions. Acceptance
requires JS-FRONTEND, JS-IR and JS-VALIDATION. Final integration with actual location,
metadata and backend implementations belongs to JS-LANGUAGE-COVERAGE and
JS-INTEGRATION; mocks cannot count as generated-program language coverage.

## Owned files and exact sources

| Owned path | Responsibility |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.Frontend.Roslyn/Synthesis/` | Constructor/property/event/record/union/anonymous/delegate recipes |
| `src/JavaScript/Korda.JavaScript.Lowering/Declarations/` | Recipe expansion, constructor/initializer ordering and extension normalization |
| `src/JavaScript/Korda.JavaScript.Lowering/Generics/` | Type dictionaries, static context, constrained dispatch and optional specialization inputs |
| `src/JavaScript/Korda.JavaScript.Lowering/Closures/` | Capture-cell plan, function lifting and delegate identity |
| `packages/javascript/runtime/types/`, `packages/javascript/runtime/delegates/` | Type descriptors, slots, initialization state and multicast delegates |
| `tests/JavaScript/Declarations/`, `tests/JavaScript/Conformance/Fixtures/declarations/` | Synthesis/dispatch/identity fixtures |

Foundation owns shared contracts/project files. Source DS-06/07/11/13/14 is Roslyn
`1324e1d34a0490454837a22370e75bbaeecffb87`: compound assignment, object/with creation,
ClosureConversion, SynthesizedRecordEquals/CopyCtor/GetHashCode and
SynthesizedUnionCtor/ValuePropertySymbol. Runtime DS-16 uses
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`. Reuse public bound symbols; port selected
MIT synthesis rules into owned IR and record each adapted upstream test.
DS-34 adds Runtime TypeDesc.TypeEquivalence, EcmaType.ComputeTypeIdentifierData,
CastingHelper.IsEquivalentToDefType/structure/delegate checks, and the
ILCompiler.TypeSystem.Tests TypeEquivalenceTests matching/nonmatching/generic/
loadability fixtures. Those are metadata semantics, independently of an OS COM
service's availability.

## Implementation sequence

1. Generate recipe records for implicit members, including constructor chains,
   backing fields, init/required semantics, primary-constructor captures and
   partial definitions. Preserve source/parameter/initializer order.
2. Expand records with the actual runtime equality contract, base/field equality,
   comparer/hash behavior, copy constructor, clone/with, deconstruction and
   PrintMembers/ToString. Struct and class recipes have different copy behavior.
3. Expand C# 15 unions with their generated Value storage and identity/reference/
   boxing conversions. Default and null cases follow the selected compiler.
   Closed hierarchies store case dependencies for exhaustive analysis/cache
   invalidation. Do not invent IsUnion/IsClosed public symbol properties.
4. Build interned constructed-type descriptors. Share generic bodies but pass
   only the required descriptor/copy/default/new/equality/interface/static slots.
   Generic static fields and initialization are keyed by constructed type.
5. Assign semantic virtual/interface slots including default implementations,
   explicit implementations, generic virtual methods and covariant returns.
   Emit selected extension methods/indexers/operators as exact bound calls.
6. Lower closures to shared mutable cells; foreach iteration captures receive a
   fresh cell, for captures retain the original. Static functions avoid capture.
   Delegate equality/invocation lists preserve target/method identity and event
   add/remove semantics; callback adapters are a separate interop boundary.
7. Implement static-init state transitions uninitialized -> initializing ->
   initialized/failed, recursion behavior and cached TypeInitializationException.
   Module initializer execution is distinct from per-type initialization.
8. Emit dependency facts for synthesis, constructed slots, metadata and generic
   static state. Remove dictionaries/allocations only with explicit proof.
9. Preserve embedded interop TypeIdentifier data and implement a separate
   AreEquivalentTypes relation using DS-34: explicit scope/name or eligible GUID
   derivation, category/visibility/nesting eligibility, exact delegate signature
   and struct/enum field/layout/marshalling comparison, with visited type pairs.
   Generic interfaces require the same definition and equivalent arguments;
   generic classes/structs do not inherit this equivalence rule. Keep loadability
   checks distinct from signature comparison and canonical identity unchanged.
   JS-DYNAMIC calls this relation for IsEquivalentTo; native COM execution remains
   an explicit host service. Ordinary JS object shape cannot opt into equivalence.

## Acceptance

| Positive/negative fixture | Required result |
| --- | --- |
| `record Base(int X); record Derived(int X,int Y):Base(X);` | Base/derived equality honors EqualityContract; same fields do not erase runtime type distinction |
| `record R(List<int> Values); var b=a with {}; b.Values.Add(2);` | With-copy retains the list alias; ordinary record fields do not deep-clone |
| `union U(int,string); U u=42; object value=u.Value;` | Value case is boxed according to Roslyn recipe; native TS union erasure cannot change observable identity/type |
| `Cache<int>.Value=1; Cache<string>.Value=2;` | Independent static storage and cctor invocation per constructed type |
| `T M<T>() where T:new()=>new T();` plus default/typeof/equality | Dictionary supplies the correct constructor/default/type/comparer without recompiling inference |
| Explicit interface method plus same-named public method | Calls select distinct semantic slots |
| for/foreach closures and `event += handler; event -= equivalentHandler` | `[3,3,3]` versus `[0,1,2]`; correct invocation-list removal |
| Cctor throws then two accesses | Initialization not repeated; failure wrapper/cause retained |
| Two admitted NoPIA definitions with equal TypeIdentifier/layout; mismatched field or generic class | Separate canonical identities, correct equivalence only for eligible matching definitions; explicit nonmatching/loadability outcomes |
| Invalid closed derivation, required member omission or illegal static-abstract call | Roslyn diagnostic before emission |

Future commands: `dotnet test tests/JavaScript/Declarations/Declarations.Tests.csproj
-c Release --disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs
--suite declarations --configuration Release --require-generated`.
Adapt the specifically relevant Roslyn record, union,
closure, interface and constructor tests rather than merely citing directories.

Resource gates: one interned descriptor/static context per closed type; no
unbounded duplicate descriptors from repeated calls. A noncapturing delegate must
not allocate a capture cell. Unused reflection metadata must remain separately
reachable. Static descriptor lookup and dispatch use constant-time keyed/slot
access after initialization. Record copy cost is linear in its value fields and
does not traverse referenced object graphs. Measure claimed erasure with emitted
code and allocation/identity tests; no blanket zero-allocation claim.

## Result and review

Record recipe/symbol coverage, exact ports and licenses, test results and unresolved
cases. This packet's Plan task-path registration is maintained by the coordinator.
No production implementation or acceptance is established by the research models.
