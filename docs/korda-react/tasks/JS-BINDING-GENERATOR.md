# JS-BINDING-GENERATOR — Strong C# facades and independent binding packages

Status: `planned_candidate`; implementation authorization: `not_authorized`.
Boundary ownership: JS-FOUNDATION seeds the frozen records/interfaces once in
their final directories, without behavioral implementations, then transfers those
files to this module owner. Consume those real shared types; do not create a
second private BindingGraph/NativeCallPlan/protocol copy. Later shared changes
require coordinated contract review, not concurrent edits by multiple owners.
Design revision: `962282510ecb0123532a889b9d3d37c0a5b993a8`; JS-C07 v0.3.0 in
`docs/korda-react/interop-bindings.md`, with JS-C08 Props projection rules.


The complete 0.4.0 declaration candidate units in Design `public-contracts.md` and
`public-contracts-ecosystem.md` supersede abbreviated first-round records. Shared
immutable models live in `Korda.JavaScript.Contracts`; provider algorithms and
React authoring facades remain separate. All execution/host acceptance is Linux.

## Dependencies and ownership

Start dependency: JS-FOUNDATION. Acceptance dependencies: JS-BINDING-IR and
JS-TS-EXTRACT and JS-BINDING-PROJECTION. Start with frozen real-package graph fixtures; final acceptance
must regenerate them through both actual services and compile the results.

Own `src/JavaScript/Korda.JavaScript.BindingGenerator/{Naming,Emission,Extensions,Manifests,Diagnostics}/`, its incremental generator and
offline driver, `tests/JavaScript/Bindings/Generation/`,
`tests/JavaScript/Conformance/Fixtures/binding-generator/`, and binding package author
documentation. Foundation seeds shared projects and transfers their registration
and the workspace-wide lock to JS-INTEGRATION; JS-BUILD owns build orchestration.
JS-PACKAGES owns local packing and package provenance. Public publication requires
separate authorization. Keep library-specific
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

Implement `EmitBindings(VerifiedProjectionModel, EmissionPolicy) -> CsSources +
BindingManifest + Diagnostics`. The manifest pins package identity/integrity,
peers, target conditions, graph/generator/extension hashes, C# symbol mappings,
native signatures, exact write types, adapters and provenance.

1. Build a deterministic naming table with namespace/type/member/overload identity,
   escaped C# keywords and collision diagnostics. Renames must be explicit and
   reversible in metadata; do not key symbols by their displayed TS string.
2. Consume JS-BINDING-PROJECTION's verified primitive/literal/union/intersection,
   signature/generic/tuple/indexer and readonly/optional projections. Do not
   reimplement conditional/mapped/index/template inference in this emitter.
   Generate `required` for mandatory presence even if the value admits undefined.
   Emit `init` Props, native property names, CanOmit/ReadType/WriteType metadata and
   typed delegates. Optional callbacks use the actually compiling `new(lambda)`
   constructor target; don't generate the falsified direct-Lambda spelling.
3. Retain overlapping union alternatives and discriminants; generate typed
   narrowing/views with explicit guards. Ordinary C# 15 unions are not automatically
   native TS unions. Reject invalid exhaustive matches or ambiguous literal names.
4. Pass required closed requests to JS-BINDING-PROJECTION and emit only its
   verified result. Preserve its origin/constraint/diagnostic chain and typed key
   witnesses. A deferred or rejected relation cannot become an Any/Object stub
   merely to let source generation complete.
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

## Native text and stable names

Use the canonical UTF-16-unit payload for native observable text. The C# regular
string token writer escapes controls, NEL, line/paragraph separators and every
surrogate unit. Actual metadata attributes with isolated surrogate names use a
ushort-array carrier; a source escape alone does not make CLI SerString lossless.
Validate the original twelve-unit R2-N12 negative and corrected generated getter,
initializer and native property in both variants. Never delimiter-join arbitrary
literal payloads in an attribute string.

Public names use the chosen canonical semantic fingerprint/qualified nominal
identity, with full-key collision validation. Do not hash snapshot-local tN IDs,
source offsets or TS __@symbol@N spellings. R2-N16's three actual insertion/change
programs and six graph controls are mandatory regression inputs; exact C# consumer
compilation follows regeneration. Private research compact graphs are not a
substitute for the canonical C07 producer/consumer wire gate.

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

## Third-round generated tuple surface

Reconstruct R3-N03 from Design `npm-round3-validation.md`: the facade compiles
with zero warnings/errors after suppressing only CS9113 for intentionally unused
external-attribute parameters. Required arity, optional omission, explicit
undefined, nullable values and readonly mutation have independent consumer
positives/negatives. Generate constructor/accessor native metadata from the
projection plan and bind the exact emitted members; a compiling stand-in body
alone is insufficient. Actual C# consumers execute tuple construction, suffix
indexing, mutation/identity and rest-copy behavior in both output variants.
Preserve the original upstream declaration lineage and distinguish the five
additional boundary cases from the sixty adapted upstream aliases.

R3-N06 additionally reconstructs selected real npm entries through Checker,
graph normalization, facade generation and actual C# consumer execution. The
24 roots, 94 nodes and eleven facade declarations yield fifteen positive/negative
C# checks. Preserve imported ComponentProps/event relations and concrete callback
and Promise types. The entry's store/form/router adapters are explicit application
code, while Radix props select actual package members; do not erase that boundary
or infer automatic whole-package generation from their successful projection.

R3-N07 adds direct original React Router imports with no runtime application entry.
Bare package specifiers must not become compiled-directory paths. The repaired
two-declaration facade passes ten C# checks and eighteen inputs per emitted Node
variant and per four browser configurations. Keep type-only export aliases typed,
and distinguish package import conditions from CommonJS require conditions when
admitting the actual provider closure. Canonical C07 serialization and the rest
of the native package surface remain separate gates.


## Third-round canonical consumer and actual execution

R3-N09 closes a bounded actual C07 wire route. The generator receives only the
independent contract consumer's admitted projection input, produces eighteen C#
declarations from sixteen roots, and passes thirty Roslyn surface checks. Its
actual source consumers execute 44 scenarios per Node variant and per four
Chromium configurations: eighteen direct original React Router inputs and
twenty-six tuple/object/index/union/literal/array scenarios. Keep protocol and
C# compilation counts separate from source execution. The template Parse surface
in this increment is not a runtime membership acceptance.

Require the canonical-to-consumer-to-facade-to-compiler publication chain,
including actual provider and contract/consumer binaries. No live-Checker fallback
is permitted when the admitted wire input is absent or invalid. Reproduce the
four wrong-discriminant/member-type values that defeated the old presence-only
object union guard; retain their actual before-publication evidence and reject
them after the repair. This remains a finite guard profile, not arbitrary
recursive assignability or automatic whole-package generation.

The N09 independent review adds a separate real Checker two-module fixture:
twelve exports, twenty-four types and six signatures. Preserve both Shared roots
by module identity and generate distinct typed facades; cross-module wrong fields
must fail C# compilation. Five predicate records retain all fields through wire
admission. Until explicit narrowing can be represented, diagnose their C# requests
with KJSB1214; never emit an ordinary function by discarding the predicate. Seven
other roots remain projectable, including the valid rest/tuple forms and exact
BigInt/Unicode literals. These are additional surface controls, not extra baseline
runtime cases. The repaired baseline still executes 44 scenarios in each host/
variant configuration with its refreshed 278-file publication chain.

R3-N10 generates fifteen declarations and thirty C# positive/negative checks for
direct closed Zustand factories. Assign public root names before recursive
emission. Callable handles need private constructors; an admitted single closed
call can expose a typed delegate factory that produces an actual native
function and retains optional metadata. Overloaded native function handles must
not accept an empty C# object. Optional reads that include undefined require
separate setters when the declared write domain excludes it. Reproduce the old
empty initializer and Undefined object-init counterexamples before validating
the repaired facade. The 243-file chain and actual Node/Chromium consumers are
separate from compilation alone; N11 separately exercises the bounded independent
binding NuGet distribution gate.

## Independently installed binding package evidence

R3-N11 packages the exact N10 generated facade plus its admitted graph/manifest
payloads into a real local NuGet. Reproduce fresh-cache restore, locked restore
and the new PackageReference consumer without adding the facade source to that
consumer's Compile items. Its evaluated buildTransitive item must select the
installed binding manifest. Match full assembly identity, MVID, exported method
tokens/attributes, original graph identity and every installed payload hash.
Actual installed facade and consumer PEs must retain assembly-qualified owners;
registration may replace package-owned native/helper methods, never consumer
method bodies. The selected two exact BCL predicates remain explicit dependencies.

The finite experiment passes thirty normal observations and two explicit native
domain rejections per Node/Chromium variant. Six NuGet payload entries and 52
freshly installed original npm files match their archives. Keep the 22 parsed
manifest/item perturbation controls separate from the actual NU1004 restore
failure, and retain the final 359-distinct-file publication chain. Its coincident
359 evaluated MSBuild item rows represent only 182 distinct paths. This evidence
does not accept arbitrary package schema versions, multiple binding packages,
middleware/generic combinations or full incremental generator distribution.

## Round-four admitted facts and complete name scopes

The R4-N05 real Zod data projection supplies actual generation failures for
case-distinct properties, keyword parameters, missing mutable-array carriers and
keyword/carrier/container exported aliases. Preserve their unchanged source or
same-graph inputs as generator regressions. Full public graph admission does not
make arbitrary caller-supplied projection facts trustworthy: bind consumed facts
to the exact independent typed consumer result before producing any source.

Allocate names for every complete scope: object and literal types together with
runtime carrier names, facade methods with their container name, object members
with inherited Object members, and constructor parameters. Count all preferred
names before allocation. Preserve a unique legal preferred name when it is not
reserved; otherwise use a deterministic prefix plus four hexadecimal digits per
UTF-16 code unit of the stable entry key. Choose that prefix outside every
preferred/reserved prefix so an authored name cannot collide with an encoded one.
Use C# escaped identifier tokens consistently in declarations and references.
Retain external alias/property names and their resulting managed mappings.
For the finite structural-type profile, the stable type key is its full admitted
structural fingerprint; facade/member keys are exact external names. Do not use
a truncated digest alone to resolve a collision.

The fixed independent inputs named event, JsNull and DataWitnesses must pass real
C# compilation with their complete admitted domains intact. The existing names
and original source/consumer package identities retain their stated boundaries.
The new generated data shapes, compile controls and native .NET witnesses are
not generated-JavaScript calls into Zod. Product status remains planned_candidate.

## Fourth-round typed original-package subscription evidence

Design `runtime-native-subscription-round4.md` records the current finite research route.
Generate and compile the real facade, listener, release delegate and opaque view
declarations from admitted C07 facts; re-admit and byte-compare the supplied facts
before source generation. Preserve the exact generated PE, actual runtime delegate
constructor/Invoke headers and InternalCall declarations. The prepared C06 header
is nonexecutable: caller NodeIds, imported bodies and actual NativeCallPlans are
created only from real IL import. Eighteen C# controls and two authored-entry
compilations keep distinct counts; internal object-valued view helpers do not
replace the public strongly typed call surface.

This adds bounded research evidence and required implementation behavior; task
status and product implementation authorization remain unchanged.

## Fourth-round managed/native exception composition

Design `runtime-managed-native-eh-round4.md` records the current finite research route.
Re-admit the actual supplied C07 snapshot before projection and compile the real declared helpers and merge method. C06 headers read actual new PE MethodDef/type rows; no pseudo token, fabricated Exception member or invented helper signature is accepted. Policy helpers are generated declarations, not claimed npm exports.

Compatibility with an old fixed fixture requires an explicitly new binding dependency publication. Preserve its full logical assembly/API/scope and resolve actual old fixture MemberRefs against the new PE in a separate load context. Record new PE/MVID/header/ABI/native-module identities and actual old/new MethodDef mappings. The reviewed compatibility probe joins five old types, sixteen old methods and three MemberRefs; changing that dependency does not mean the whole old closure is unchanged.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.
