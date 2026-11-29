# JS-FRONTEND — bind stable C# and adapt complete semantic bodies

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and inputs

Implement JS-C02 version 0.1.0 from Korda-Design commit
`35a2f96fd5d0f567671989b9daf4d0eb426846ad`: `docs/korda-react/compiler-frontend.md`,
`csharp-target-profile.md`, `language-coverage.md`, `dotnet-sources.md` and
`compiler-ir.md`. Consume JS-C01/03/13; retain the single Props extension seam.
This packet authorizes no current product change and does not select a new
compiler architecture. The selected dependency is public Roslyn
Microsoft.CodeAnalysis.CSharp 5.12.0, matching source
`1324e1d34a0490454837a22370e75bbaeecffb87`.

Start after JS-FOUNDATION, using frozen reference-pack, syntax and IR fixtures.
Acceptance dependencies: JS-IR and JS-VALIDATION. Domain lowering and final emitted
execution are accepted by JS-LANGUAGE-COVERAGE/JS-INTEGRATION; their unfinished
implementations must not block work on binding and adaptation.

## Ownership and source reuse

| Owned path | Implementation |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.Frontend.Roslyn/Binding/CompilationFactory.cs` | Exact source/reference/options/generator-output snapshot |
| `Binding/SymbolKeyBuilder.cs`, `Binding/SymbolIndexBuilder.cs` | Canonical assembly-qualified symbols and deterministic local IDs |
| `Binding/ExecutableRootReader.cs`, `Binding/SpecialOperationAdapter.cs` | Body-level operations and explicit typed None/null projection adapters |
| `Operations/CoreOperationAdapter.cs`, `Operations/OperationCoverage.cs` | Typed operation dispatch, exact calls/conversions/effects and complete inventory |
| `Diagnostics/FrontendDiagnostics.cs`, `Frontend.cs` | ISourceFrontend result, source diagnostics, cancellation and no partial artifacts |
| `tests/JavaScript/Frontend/` | Frontend tests and package-upgrade inventory checks |
| `tests/JavaScript/Conformance/Fixtures/frontend/` | Positive/negative source, expected diagnostics and owned IR expectations |

JS-FOUNDATION owns shared contracts, project files and solution registration.
Other semantic tasks own their distinct adapter/synthesis directories. Consume
their registered recipes through the frozen registry; do not edit their files.
Reuse package APIs directly. DS-01–04 reference LanguageVersion,
CSharpOperationFactory, semantic pattern methods and ControlFlowGraph. DS-05
MethodCompiler is ordering guidance, not code that can be redirected to JS by
changing a printer. Preserve MIT notices on any selected algorithm port.

## Ordered implementation

1. Build CSharpCompilation from the resolved snapshot using C# 15.0 and exact
   .NET 11 reference assemblies. Run ordinary generator integration once through
   the build host; consume generated source. Retain all Roslyn error/warning
   identities and source spans. Binding errors stop module emission.
2. Enumerate explicit and implicit declarations. Canonical keys include assembly,
   containing types, metadata name, arity, parameter/ref/calling-convention shape
   and explicit-interface identity. Freeze IDs by sorted keys without reordering
   semantic initializers. Keep Roslyn objects only inside this project.
3. Obtain method/constructor/initializer/accessor executable roots. Preserve
   structured regions; derive CFG only for analysis. Obtain exact foreach,
   awaiter and deconstruction selections through public semantic information.
4. Adapt operations with type, checked mode, value/location/ref category,
   effects, source origin, generic context and exact selected MethodRef. Preserve
   argument source order separately from parameter ordinal. Never rerun overload
   resolution in the emitter.
5. Handle verified public API gaps through SpecialOperationAdapter. The whitelist
   includes stackalloc, pointer indexing/dereference, TypedReference and managed
   vararg packs. Combine bound child operations, TypeInfo/SymbolInfo and validated
   syntax under the containing executable body. Unknown None nodes are errors,
   not ignored syntax. SV-07 is the initial projection fixture.
6. Emit synthesis recipes for members without ordinary source bodies. Domain
   owners expand records/unions/constructors later; no fake empty method bodies.
7. Produce FrontendResult with BoundModule, diagnostics, dependency summary and
   compiler/package provenance. Cancellation discards incomplete results. Cache
   keys include references, options, generated output and public shape facts.
8. Generate operation/syntax/synthesis inventories from the pinned package and
   compare with committed classifications. A package upgrade must classify every
   new shape before passing the gate.

## Acceptance and resource gates

| Input | Expected observable result |
| --- | --- |
| `int F(int a,int b) => checked(a+b);` | Returned binary IR IsChecked is true even when the checked wrapper has no direct operation |
| `F(b: Next("b"), a: Next("a"))` | IR source-order trace b then a, formal argument order a then b; resolved method identity is fixed |
| `unsafe int P(){int* p=stackalloc int[2];p[0]=7;return *p;}` | Valid explicit arena/location IR with typed children; not an unsupported-language diagnostic solely because public Operation is None |
| `TypedReference r=__makeref(x); return __refvalue(r,int);` | Typed-reference node retains the original storage and Int32 descriptor |
| Overload ambiguity, illegal ref escape, missing required member | Original Roslyn error and span, no semantic module marked successful |
| Two referenced assemblies containing the same namespace/type name | Different canonical type IDs; a reference hash change invalidates the affected dependency |
| An injected unclassified operation/synthesis kind | Structured KJS frontend diagnostic naming origin/kind/owner, normal nonzero exit, no partial emitted artifact |

Future commands: `dotnet test tests/JavaScript/Frontend/Frontend.Tests.csproj -c
Release --disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs
--suite frontend --configuration Release --require-generated`; the suite checks
serialized IR and negative diagnostics. Run with telemetry disabled. The exact
future commands are execution requirements, not claims that these projects exist
or ran during research.

Adaptation work should scale with visited semantic nodes and symbols; do not
create a SemanticModel or rebind the compilation per operation. Assert one symbol
interning result per canonical key, bounded per-body working storage and
deterministic outputs under different worker orders. Performance tests report
binding and adaptation separately and fail a >15% adaptation-time/allocation
regression against the accepted same-fixture baseline unless reviewed. No adapter
may execute user constructors, property getters or initializers at build time.

## Result and review

Record classified operation coverage, selected upstream test methods, package
provenance, actual commands and remaining gaps. SV-02's numeric success and SV-07's
projection observation are starting evidence, not task acceptance. This packet
is registered under the Plan React task-packet path rule; the coordinator owns
the graph/registry and final Design pin. Product implementation remains pending.
