# JS-BINDING-GENERATOR — Strong C# facades and independent binding packages

Status: `planned_candidate`; implementation authorization: `not_authorized`.
Boundary ownership: JS-FOUNDATION seeds the frozen records/interfaces once in
their final directories, without behavioral implementations, then transfers those
files to this module owner. Consume those real shared types; do not create a
second private BindingGraph/NativeCallPlan/protocol copy. Later shared changes
require coordinated contract review, not concurrent edits by multiple owners.
Design revision: `35a2f96fd5d0f567671989b9daf4d0eb426846ad`; JS-C07 v0.1.0 in
`docs/korda-react/interop-bindings.md`, with JS-C08 Props projection rules.

## Dependencies and ownership

Start dependency: JS-FOUNDATION. Acceptance dependencies: JS-BINDING-IR and
JS-TS-EXTRACT. Start with frozen real-package graph fixtures; final acceptance
must regenerate them through both actual services and compile the results.

Own `src/JavaScript/Korda.JavaScript.BindingGenerator/{Projection,Naming,Emission,
Specialization,Extensions,Manifests,Diagnostics}/`, its incremental generator and
offline driver, `tests/JavaScript/Bindings/Generation/`,
`tests/JavaScript/Conformance/Fixtures/binding-generator/`, and binding package author
documentation. Foundation/JS-BUILD own shared project and build orchestration;
JS-PACKAGES owns the workspace-wide lock and publishing. Keep library-specific
React/DOM/Node patches in their owning packages, not this general generator.

## Exact mature code

- TypeScript 6.0.3 `050880ce59e30b356b686bd3144efe24f875ebc8`, Apache-2.0:
  `src/compiler/checker.ts`, closed mapped/conditional and signature evaluation.
- Kotlin Wrappers `2026.11.5`, `8b01510fcad3e6dc985fdc759f5f52e3a9ca3f40`,
  Apache-2.0: `kotlin-node/karakum/src/jsMain/kotlin/wrappersgenerator/node/main.kt`,
  `plugins/{convertConflictingEntityNames,convertOmittedTypeAlias}.kt`; use explicit
  extension registration, alias identity and diagnosable package corrections.
- Same Wrappers revision:
  `build-logic/generatorlegacybuild/src/main/kotlin/karakum/react/{Generator,Converter,TypeConverter}.kt`.
  Its text replacements are domain history, not a universal parser to transplant.
- Karakum `64c35307615e4a8b45af736cbb1a2c6afbf8861c`, alpha.133,
  `generate.kt`, file conflict handling and generated fixture directories.
- Roslyn 5.12.0 `1324e1d34a0490454837a22370e75bbaeecffb87`, MIT:
  public incremental generation/syntax/compilation APIs; compile generated output
  with the actual compiler rather than validate only text templates.

## Interfaces and implementation steps

Implement `ProjectBindings(BindingGraph, ProjectionRequests) -> CsSources +
BindingManifest + Diagnostics`. The manifest pins package identity/integrity,
peers, target conditions, graph/generator/extension hashes, C# symbol mappings,
native signatures, exact write types, adapters and provenance.

1. Build a deterministic naming table with namespace/type/member/overload identity,
   escaped C# keywords and collision diagnostics. Renames must be explicit and
   reversible in metadata; do not key symbols by their displayed TS string.
2. Project primitives, literal values, typed unions, intersections, signatures,
   generics, tuples/indexers and readonly/optional forms using JS-C07 rules.
   Generate `required` for mandatory presence even if the value admits undefined.
   Emit `init` Props, native property names, CanOmit/ReadType/WriteType metadata and
   typed delegates. Optional callbacks use the actually compiling `new(lambda)`
   constructor target; don't generate the falsified direct-Lambda spelling.
3. Retain overlapping union alternatives and discriminants; generate typed
   narrowing/views with explicit guards. Ordinary C# 15 unions are not automatically
   native TS unions. Reject invalid exhaustive matches or ambiguous literal names.
4. For open generative TS relations, request actual Checker specializations for
   declared closed arguments, then generate exact named facades or a verified
   generic projection. Preserve symbolic relations not yet requested. An unresolved
   relationship returns KJSB12xx with the relation and projection route, never object.
5. Run package-level extensions in a deterministic declared order. Each extension
   specifies symbols/version range/reason/test/hash; prohibit untyped fallbacks.
   Fail if a correction no longer matches the upstream declaration.
6. Generate C# and manifest transactionally. The Roslyn incremental generator reads
   precomputed AdditionalFiles/metadata and performs no network/process invocation.
   Checker specialization and package resolution occur in the ordinary offline
   build service before compilation, coordinated through JS-BUILD's protocol.
7. Compile generated sources and positive/negative consumers, then validate
   native assignability, exact optional writes and target capabilities. Public
   metadata must let JS-INTEROP/JS-REACT identify symbols without textual guesses.

## Mandatory results

| Input | Expected result |
| --- | --- |
| Actual Radix Dialog projection | Four typed optional booleans/callback fields; `OnOpenChange = new(value => ...)` compiles; string-open and wrong callback rejected |
| Mapped save:number/close:string events | `OnSave: JsOptional<Action<double>>`, `OnClose: JsOptional<Action<string>>`; correct names and forbidden undefined writes retained |
| OptionalCases/intersection fixture | Required ExplicitUndefined and Nullable, omittable Absent, both Id and Count; no object/dynamic |
| Native button literal union/ref target | Invalid literal and incompatible ref type rejected with origin |
| Closed generic query/select/result family | Preserve query key, function context/result relation and typed result variants; negative query string for numeric data rejected |
| Open conditional with no registered facade | Explicit symbolic diagnostic/projection request, not a compiling Any stub |
| Recursive type and method overload name collision | Finite generated references; explicit stable names or conflict error, never overwritten files |
| Required key copied from verified source Props | Correct SetsRequiredMembers; unverified/incomplete copy source cannot claim it |
| Extension input changed or package version outside range | Extension applicability failure and no successful package publication |
| Clean checkout and no-op rerun | Byte-identical output; zero rewritten generated files on no-op |

## Commands, costs and acceptance boundary

Implement and run:

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Bindings/Generation/Korda.JavaScript.BindingGenerator.Tests.csproj -c Release
python3 tests/JavaScript/Bindings/Generation/verify-real-packages.py
node tests/JavaScript/Bindings/Generation/verify-native-consumers.mjs
node tests/JavaScript/Conformance/run.mjs --suite binding-generator --configuration Release --require-generated
```

JS-VALIDATION owns the shared runner. Declare compilation/metadata/native and
generated-runtime lanes accurately; a generated C# declaration is not evidence
of a working C#-to-JS compiler by itself.
The real-package runner invokes the real extractor and normalizer, emits C#,
compiles positive/negative fixtures and validates manifest mappings against real
JS packages. Stub declarations are labelled compilation fixtures and cannot
accept missing runtime lowering. End-to-end C# execution joins JS-INTEGRATION.

Generated compatible facades add no runtime dictionary, reflection lookup or
per-property wrapper. Report generated source size, public symbol count, helper
count and source-generator cold/warm memory/time. No-op generation changes zero
files; a single shape change touches only its dependency closure. Stop generation
with actionable diagnostics rather than weaken types under resource pressure.
Return source/manifest golden hashes, actual compiler diagnostics and extension
provenance with the reviewed implementation commit.
