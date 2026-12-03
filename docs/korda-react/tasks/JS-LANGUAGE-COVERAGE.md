# JS-LANGUAGE-COVERAGE — verify every stable C# feature on the real target

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement the JS-C03 0.3.0 and JS-C01/02/04/05/13 0.2.0 acceptance corpus from Design
`a905abd9206402c5e6885f425a4cda8acc571fce`, `language-coverage.md`, `csharp-target-profile.md` and
`semantic-validation.md`. The independently audited baseline contains all
193 official historical feature entries and 24 base-language/release supplements,
plus 20 implementation families and B01–B34 library families. These are planning
coverage keys, not 217 automatically implemented capabilities.

Start after JS-FOUNDATION using the real fixture schema and .NET reference corpus.
Final acceptance requires JS-FRONTEND, JS-DECLARATIONS, JS-LOCATIONS, JS-NUMERICS,
JS-DECIMAL, JS-PATTERNS, JS-EXCEPTIONS, JS-ASYNC, JS-ITERATORS, JS-COLLECTIONS,
JS-DYNAMIC, JS-PORTABLE-IL, JS-BCL, JS-BUILD, JS-IR, JS-LOWERING, JS-MODULE-LINK,
JS-DCE, JS-JS-AST, JS-EMITTER and JS-VALIDATION. The BCL dependency includes every
algorithm shard. No reverse dependency on JS-INTEGRATION or JS-PERFORMANCE exists;
they consume this gate and close product/export/React/Code First behavior later.

## Exclusive ownership

| Owned path | Responsibility |
| --- | --- |
| `tests/JavaScript/LanguageCoverage/` | .NET oracle project, generated-compiler corpus orchestration and result joining |
| `tests/JavaScript/Conformance/Inventory/` | Stable feature/BCL/kotlin-join IDs, evidence references and coverage validation |
| `tests/JavaScript/Conformance/Fixtures/language/` | Cross-domain source/expected/error fixtures beyond individual owners' corpora |

JS-VALIDATION owns `run.mjs`, schemas and result protocol. Consume that runner and
actual compiler API; don't create a parallel runner or copy another domain's
fixtures into an unowned directory. Domain owners keep their original fixture
files. This task joins stable IDs, adds cross-feature cases and supplies the
authoritative language/BCL acceptance summary.

## Sources and ordered work

Roslyn `1324e1d34a0490454837a22370e75bbaeecffb87` and C# specification/proposals
`6ff98c92eea1f76b65912a3f122bb2f67e47671b`, standard
`c81a425cd353e5d904d2dc3fb1c1865bb0d77176`, Runtime
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce` are the exact semantic/test bases.
`dotnet-sources.md` names inspected symbols and candidate upstream tests. Preserve
code/test notices; link normative text under its actual license. Kotlin 2.4.21
`9180ce6a7a7d3627f88b424717583f28ddca052d` parity rows are joined as the minimum
product baseline, never used to remove C#-only features.

1. Materialize the Design CS-001–CS-193 and CB-01–CB-24 inventory with original
   source URL, family, C# version/stability, owner, acceptance fixture IDs and
   evidence. Validate unique IDs and full joins. Documentation/compiler-service
   entries remain explicitly classified; do not invent runtime behavior for them.
   Preview proposals stay outside the stable profile and have distinct diagnostics.
2. Track four independent statuses for each relevant capability: internal C#
   semantics, standard-library member closure, JS import and JS/TS export. This
   task accepts internal language and managed-library axes; C06/C07/integration
   owners provide import/export evidence. A JS/TS restriction cannot mark the
   internal language unsupported, and .NET syntax success cannot mark JS output
   complete. Keep design-only/model/generated/runtime-host evidence distinct.
3. Adapt exact upstream tests by method/data set into observable .NET-versus-JS
   behavior instead of IL snapshot expectations. Each semantic runtime family
   has positive, boundary and negative cases. Compile-time-only features compare
   binding/diagnostics and resulting semantic facts, not fictional runtime calls.
4. Compile the same source/content hash against the pinned .NET reference and
   actual public Korda build/compiler path. Record frontend/IR/pass/emitter/runtime
   versions, output hashes and dependency manifests. Run generated output on
   Node and the supported real browser. Reject a supplied hand-written JS module
   when the case claims generated-language acceptance.
5. Compare typed values, exception classes/identity, side-effect traces, reference
   identity and observable raw bits. Canonicalize only deliberately unobservable
   or documented platform-dependent data. Separate NaN-value comparisons from
   exact-bit tests; never normalize all strings to text for ReferenceEquals tests
   or all Task traces to eventual results.
6. Extend SV-01–SV-10 beyond their stated limits. C#15 union/closed hierarchy/
   extension indexer/collection arguments/labeled transfers must execute through
   generated output. Numeric coverage adds all conversions/widths; Decimal adds
   GetBits/scale/parsing; runtime models become actual generated C# fixtures;
   portable IL adds real PE/public builder cases. Do not sum overlapping probe
   counts into a fabricated independent conformance metric.
7. Test interactions that isolated tasks can miss: generic struct/ref/readonly
   copies; record/union boxing and reflection; exception filters through generic
   callbacks and native reentry; async custom builder/filter/cleanup; async iterator
   cancellation/disposal; source generators with static initialization; nullable/
   dynamic overloads; string identity through objects/collections/native boundaries;
   runtime-created types under trimming; protected host closure after generation.
8. Run complete clean and incremental builds for the same corpus and compare
   semantic artifacts/observable outputs. Private-body edits preserve stable
   identities; changed inline/constant/closed-hierarchy/metadata/culture-data
   inputs invalidate the required consumers. Debug/release and DCE on/off paths
   preserve semantics. Illegal syntax, missing members and host failures produce
   source-mapped diagnostics with no partial new accepted output.
9. Publish a matrix keyed by every inventory/member/Kotlin parity ID with source,
   implementation route, fixture/provenance, exact current result and remaining
   obligation. Any important mature Kotlin capability without a resolved Korda
   route fails the product coverage gate. A hard C# feature cannot be dropped
   because Kotlin lacks it. Genuine host limitations require the specific API,
   official basis and available adapter/alternate route; unresolved implementation
   work remains a failing task, not a permanent platform limit.

## Acceptance cases and gates

| Case | Required outcome |
| --- | --- |
| Remove one stable feature or base supplement from inventory | Coverage join fails with the missing ID |
| Mark a .NET-only or hand-lowered model fixture as generated | Provenance/evidence-lane rejection |
| All five C#15 stable source examples, including normal union identity | Real generated results match .NET; no ordinary union erasure to disguise missing semantics |
| Struct/ref/generic/boxing plus string identity and NaN bit observations | Exact selected managed semantics across module boundaries |
| Caller filter, native reentrant callback and synchronously faulted async method | Correct foreign boundary and AsyncCompletion ordering, no premature caller filter or leaked token |
| Early async-enumerator disposal with pending exception/cancellation | Cleanup once, original token/exception policy and no leaked resource |
| Reflection.Emit body/new derived type under DCE and a prepared synchronous load | Correct execution/dispatch; dynamic roots retained; no implicit async return |
| Unsupported export type but supported internal method | Internal result remains supported; export axis has its own precise diagnostic/adapter |
| Generated source introduces unavailable server/host dependency | Real closure diagnostic and no protected output leak |
| JS import/export matrix lacks owner evidence | Those axes remain pending; they cannot inherit this task's language acceptance |

Future commands:

```bash
dotnet test tests/JavaScript/LanguageCoverage/LanguageCoverage.Tests.csproj -c Release --disable-build-servers
node tests/JavaScript/Conformance/run.mjs --suite language --configuration Release --require-generated
```

Set `DOTNET_CLI_TELEMETRY_OPTOUT=1` and `DOTNET_CLI_USE_MSBUILD_SERVER=0` in the
recorded test environment. Require a machine-readable result for every fixture;
skipped/unknown fixtures are not passes. Runtime cases need real execution,
compile-only cases need actual compiler diagnostics/semantic artifacts. Keep
upstream runtime/platform-specific assertions classified with an explicit reason,
and replace their observable portable obligations rather than deleting them.

Resource acceptance consumes the domain correctness/cost gates and C13 counters:
dead helper families absent, expected copy/identity objects only, completed await
fast paths synchronous, bounded caches and no-op incremental work absent. The
full application/performance budget is JS-PERFORMANCE; do not add a dependency
back to it. This task may not pass by making every feature an interpreter call or
by suppressing user-visible semantics to reach a microbenchmark target.

## Result and review

Deliver the complete feature/member matrix and actual generated corpus results,
with precise current limitations and independent import/export statuses. Request
cross-domain review of the joins and semantics. This gate is necessary for overall
compiler acceptance; React success, source-binding success or a small arithmetic
prototype cannot substitute for it.

## Round-two aggregate and profile ownership

Add actual acceptance dependencies JS-STATIC-IL-IMPORT, JS-TYPE-DISPATCH,
JS-CLOSURES-DELEGATES, JS-MEMORY-SPANS, JS-TASKS-CANCELLATION,
JS-METADATA-REFLECTION, JS-EXPRESSION-TREES and JS-DYNAMIC-BINDER. Their independent
algorithms start after Foundation; this aggregate never blocks their start and
has no reverse dependency on JS-INTEGRATION or JS-PERFORMANCE.

After Foundation seed, uniquely own
`src/JavaScript/Korda.JavaScript.Contracts/Profiles/TargetProfileContracts.cs`.
Resolve TargetProfileDefinition by ID plus semantic content hash: exact reference/
compiler/library/ABI pins, Linux host, numeric/memory/globalization/retention/
dynamic-load policies. Int32 and Int64 Enumerable.Sum reduction lanes/thresholds
are separate. Profile changes invalidate artifacts/cache without changing managed
logical symbol identities. Use the shared ITargetProfileResolver, not a private
untyped option dictionary.

For each of193 historical and24 supplemental rows, record compile-time, .NET-only,
manual model, source-port, actual hybrid-generated, canonical-freeze and final
backend evidence independently. Method count, assertion count, input variants and
static member references are not feature/branch coverage. Canonical acceptance
must execute real source-derived RegionBody/FilterPlan/location/loop/EH/async
semantics through a verified independent consumer; a typed CFG JSON dump or record
roundtrip cannot satisfy it.

## Round-three base-language evidence partition

R3-CB01 adds 24 actual lexical/name/tuple-alias inputs, 23 separate compiler cases
(ten successful Emits, thirteen binding rejections), and ten executed inputs from
four libraries actually emitted against netstandard 2.0 references. C# 14/15 and
runtime capability diagnostics remain distinct; execution uses the current .NET
oracle, not an installed old CLR. The existing TG-R3-05 extern-alias/runtime
identity evidence is joined without recounting its inputs.

The current 193 historical rows partition into 181 generated-associated, ten
compiler/.NET-only and two non-executable; none is model-only or blank. The
24 supplements have 22 generated-subset associations and two projection-only
entries (CB-23/24). These are evidence strata and do not discharge full-feature
acceptance. TypedReference/vararg execution, source-operation adaptation and the
remaining semantic combinations are still explicit work.
