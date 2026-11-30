# ORM-DOCS — exact API reference and executable local guides

Status: `planned_candidate`; `implementation_authorized: false`.

## Consumer archive

Use the [single public package boundary](ORM-PACKAGE.md#public-release-boundary).
Record the exact `Korda.Orm` archive and its input fingerprint for public
consumer evidence. The per-component fixtures and four provider profiles remain
independently verifiable. Final consumer examples use one Korda.Orm reference.

## Fixed outcome and dependencies

Document the graph-pinned Design API and behavior in `implementation-spec.md`,
`contracts.md` ORM-C01–ORM-C09 version 0.4.0, `generation-integration.md`,
`mature-execution.md`, `compile-time-design.md`, `compile-time-validation.md`,
`precompile-coverage.md` and the source-linked language/dialect specifications.
The selected execution
backend is Dapper.AOT runtime with generated/static factories. Do not describe an
unimplemented custom executor or original-Dapper interception as the default.

Start after `ORM-FOUNDATION`. Author prose and sample contracts in parallel with
implementation, using the fixed signatures rather than inventing a new public
surface. Final acceptance requires the actual query, generator, execution, dialect,
provider, schema-tool and mandatory advanced/nested inputs named by the graph:
`ORM-QUERY`, `ORM-GENERATOR`, `ORM-EXECUTION`, all four dialect tasks,
`ORM-POSTGRES-DRIVER`, `ORM-SQLITE-DRIVER`, `ORM-MYSQL-DRIVER`,
`ORM-SCHEMA-TOOL`, `ORM-ADVANCED-TYPES`, `ORM-NESTED`,
`ORM-LANGUAGE-EXPANSION`, `ORM-PRECOMPILE-COVERAGE`, `ORM-PRECOMPILE-BUILD`
`ORM-PRECOMPILE-VERIFY`, `ORM-RAWSQL`, `ORM-BATCH` and `ORM-MULTIRESULT`. Frontend and Emit arrive through Build's acceptance
dependencies; the complete mandatory SQL denominator remains Coverage's input.
A missing implementation keeps the corresponding sample pending; prose cannot
mark it compiled. The package task later repeats sample consumption against exact
archives, so this task does not depend on packaged archive acceptance.
Samples may use actual public product projects with the real Build assets, or
exact cohort candidate archives not yet accepted by ORM-PACKAGE. Record which
mode passed. Fake implementations and copied prototype factories cannot satisfy
a runnable example; final Package/Integration archive rechecks use the same samples.

## Owned files and required contents

Own `docs/orm/**` and `samples/orm/**`; module owners own source XML comments and
public signatures, and the CI owner owns shared module registration. Produce:

| Path | Required content |
| --- | --- |
| `docs/orm/README.md` | Eight product entry points, supported profiles, local workflow and explicit evidence labels |
| `getting-started.md` | Pure SQL first; provider execution, unannotated DTO discovery, ordinary build/publish/run and expected rows |
| `api/` | Compiled public signatures, type/member summaries, parameters/defaults, nullability, exceptions, ownership and XML links |
| `guides/sql-language.md` | The complete mandatory source-derived family catalogue: typed scalar/aggregate/document/array/SQL-lambda operations, rows/joins/CTE/set/windows, DML/DDL/MERGE/routine/control forms, scope and capability failures |
| `guides/execution.md` | Rendered template/value split, typed binding, default and manual mapping, async/streaming/transaction ownership |
| `guides/generation.md` | Automatic result/argument discovery, optional `[DbRow]`/`[DbCompileRow]`, constructor policy, idempotent fingerprints and compiled registrar roots, Tables/TableRefs/Rows/Types output names, schema-only use, exact diagnostics and host boundaries |
| `guides/precompilation.md` | Ordinary Fluent package setup, fixed/finite/runtime classifications, typed capture semantics, profiles, Auto/Require/Off, source opt-outs, diagnostics, manifests, source mapping and build/cache ownership |
| `guides/schema-tool.md` | Exact acquire/validate/generate commands, credentials by environment name, filtering, external FKs and output safety |
| `guides/raw-sql.md` | Natural string/anonymous arguments, immutable typed bag, actual-column DTO mapping, provider-owned placeholders/arrays and explicit unsupported shapes |
| `guides/batch-and-results.md` | ExecuteMany versus native/sequential Batch, single-use entries, mixed Raw/Fluent boundary, transaction/output ownership, ResultReader ordering and exact-arity helpers |
| `guides/providers.md` | Separate PostgreSQL/SQLite/MySQL/MariaDB profiles, codecs, native dependencies, async/cancel limits |
| `guides/native-aot.md` | SDK/RID/native linker prerequisites, local publish/run, generated code inspection, Auto misses/Off and the prohibition on reflective fallback or execution retry |
| `guides/errors-and-lifetimes.md` | Stable errors, first-row shape checks, empty results, early stream disposal, cancellations and unknown commit outcome |
| `guides/packages-and-compatibility.md` | Fixed dependency/asset closure, API/semantic compatibility and proposed migration boundary |
| `samples/orm/manifest.json` | Case ID, project, exact profile/configuration, dependencies, expected result, evidence state, precompile mode/classification and native requirement |
| `samples/orm/check.sh` | Build/run one named case; accepts explicit candidate feed/version for archive rechecks |

Each public reference entry states what is checked at compilation, pure semantic
validation, binding, first materialized row and database execution. Do not imply
all invalid SQL is a C# compile error or every empty result detects schema drift.
Import operation and profile states from the accepted catalogue rather than
maintaining a shorter documentation support list. Source-unavailable, unsupported
profile, unimplemented compiler binding and deliberately dynamic C# structure
remain different outcomes. An unimplemented mandatory family is unfinished work;
the research prototype's 26 sites and 210 assertions do not establish product
coverage. Keep build diagnostics ORMPC001–027 separate from runtime KORM errors.

## Exact sample suite

Reuse ORM-INTEGRATION's exact fixture and independent expected values. Departments
are `(1,"Engineering")`, `(2,"Operations")`. Users `(id,name,age,active,department_id)`
are `(1,"Alice",32,1,1)`, `(2,"Bob",18,1,1)`, `(3,"Carol",NULL,0,2)`,
`(4,"Dana",44,1,2)` and `(5,"Eve",18,1,NULL)`. Active is the fixture's Int64 0/1
column; a separate Boolean-codec sample must declare that storage explicitly.
Keep ordering explicit and source aliases equal to mapped DTO descriptor names.
Do not invent a second users/orders fixture for the documentation.

| Case / project directory | Required operations | Expected result/gate |
| --- | --- | --- |
| `render-only` / `01-render-only` | Core package only; typed parameter, optional age predicate, render SQL/layout for each profile | Bound values absent from SQL; layout has 1 or 2 declared slots as specified; no driver/Dapper/Roslyn/native executor dependency |
| `dto-query` / `02-dto-query` | Unannotated local/external record, struct and public-init DTO; natural `Query<T>.ToListAsync` | INT-Q01/Q02: active IDs 1/2/4/5; age >=20 gives 1/4; Carol age remains null |
| `dynamic-shapes` / `03-dynamic-shapes` | Optional name filter, repeated logical slot, changed typed parameter combination, expanded IN | INT-Q03–Q07: Alice gives 1; IN(1,3,5) gives 1/3/5; empty IN gives none; same-name slots 1/2 remain distinct |
| `join-aggregate` / `04-join-aggregate` | Left join users/departments; group an inner join by department | INT-Q08/Q09: five joined rows, Eve.Department=null; Engineering count2/max32, Operations count2/max44 |
| `stream-lifetime` / `05-stream-lifetime` | Async stream, break after first row, then another command on borrowed connection | First id1; stream resources released; connection usable; pre-cancelled call sends no command |
| `transaction` / `06-transaction` | Borrowed transaction insert, read, rollback; separate committed example | INT-L09: insert ID6 gives count6, rollback restores5; explicit commit sets Alice age33; reset before another case |
| `schema-offline` / `07-schema-offline` | Validate/generate a committed schema fixture with no credentials/network | Generated declarations/DTO compile; application publishes and runs natively |
| `schema-acquire` / `08-schema-acquire` | Explicit local acquisition for each profile, review canonical snapshot, rebuild | Expected types/keys/defaults captured; subsequent build makes no database discovery call |
| `manual-mapping` / `09-manual-mapping` | Explicit static mapping overload; no generated mapping is required for this DTO | Same DTO values through packaged execution runtime; default global mapping is not replaced |
| `advanced-nested` / `10-advanced-nested` | Accepted JSON/array/domain/enum and nested presence/order slice for the selected profile | Exact JSON/array/range/presence/duplicate subcases below; unsupported profile cells fail before send |
| `negative-contracts` / `11-negative-contracts` | Wrong generic operand, missing mapping, ambiguous constructor, unsupported profile, unexpected NULL/reader shape | Exact compile/runtime diagnostic IDs; no reflection or vanilla Dapper fallback |
| `precompile-fixed` / `12-precompile-fixed` | Ordinary Fluent with only the provider product in the application, automatically supplied build assets and optional offline schema; Auto for normal use plus a separate Require acceptance lane; sync/async SELECT and typed INSERT/DELETE | Active age>=20 returns IDs1/4; insert ID6 and delete each affect1; compiler manifest says Compiled, full query AST/render/layout fault hooks remain untouched; normal DTO registrar is present |
| `precompile-finite` / `13-precompile-finite` | Require with one bounded optional-age selector and separate fixed branches | Selector runs once; selected true branch returns1/4, false returns1/2/4/5; unselected values never run; both plans remain typed/precompiled |
| `precompile-policy` / `14-precompile-policy` | SQLite-only automatic profiles/Auto plus explicit Require/Off, reasoned source opt-out and same-obj mode transitions | Escaped/mutable-query fixture records ORMPC003 in Auto and fails it in Require; build Off executes the runtime route without a Compiled claim; enabled-build source Off retains its reasoned manifest record; an invalid explicit profile declaration fails ORMPC006; a valid actual profile absent from optimization candidates uses proved frozen replay; explicit template mismatch still fails KORM-EXEC-001 |
| `raw-natural` / `15-raw-natural` | QueryAsync<User> with anonymous args and runtime SQL text; unannotated external DTO; explicit typed NULL/positional bag and reordered aliases | Active/age filter yields IDs1/4; getter once; correct required/nullable values; SQLite implicit list/unnamed positional rejection and PostgreSQL native array/positional cases are explicit |
| `batch-commands` / `16-batch-commands` | Mixed Fluent mutation/Raw update entries, provider native or explicit sequential route, Existing rollback and Atomic failure | Correct final rows/count availability/transport; repeated entry fails; SQLite NativeRequired fails before send; caller transaction is never committed/disposed |
| `multiple-results` / `17-multiple-results` | Two different DTO rowsets plus a scalar, ordered Read/Skip/Stream, exact two-/three-result helpers | Correct each-result mapping/order, exact missing/extra errors, early cleanup restores session; mixed unknown Raw/declared Fluent boundary rejects before dispatch |
| `execution-conveniences` / `18-execution-conveniences` | First/Single/default/scalar, returned rows through supported RETURNING, typed OUT/INOUT destinations where supported | Zero/one/many and SQL NULL remain distinct; outputs publish only after successful completion/cleanup/owned commit; unsupported procedure/output cells reject before send |


The advanced-nested project contains four fixed subcases, routed by profile:

- `json-four-states`: SQL NULL, JSON `null`, JSON string `"null"`, and `{}` remain
  distinct. Missing property versus existing-null follows INT-A04 and the typed
  JSON path contract; no object deserializer is substituted.
- `pg-array-range`: PostgreSQL-only INT-A01 uses SqlArray<int> `[2,4,8]`, JsonbText
  with `n=17` and `O'Reilly`, and SqlRange<int> `[1,5)`. Non-PostgreSQL profiles
  assert the declared unsupported diagnostic for native array/range identities.
- `optional-presence`: INT-A07 returns None for the missing key while skipping
  required child getters, Some for a present child whose projected nullable
  values are all null, and KORM-MAP-003 for presence1 plus a required NULL.
- `ordered-duplicates`: use ORM-NESTED's parents1/2 and children
  `(seq,id,parent,name,score)` `(0,3,1,"z",30)`, `(1,1,1,"a",null)`,
  `(2,1,1,"a",null)`, ordered by id,seq. Parent1 is exactly
  `[[1,"a",null],[1,"a",null],[3,"z",30]]`; parent2 is `[]`. Repeated rows remain
  repeated. Scalar collection `[1,2]` is transported as `[[1],[2]]` and decoded
  to ImmutableArray<long> with two elements.

The manifest records these exact integration/feature IDs and expectations.
Examples may be shortened in prose only after their maintained project has passed
its full case; a prose excerpt does not replace executable coverage.

The fixed and finite compiler samples run on each applicable four-profile lane.
Their exact expressions and expected rows are shared with Integration/Verify;
full catalogue conformance remains mandatory outside this small tutorial suite.
The policy project additionally preserves an unchanged fixed query as a behavioral
sentinel through Auto → Off → Auto without Clean and with old generated
timestamps. Check the actual native result/counters and compiler-input state,
not merely host-cache output or a successful publish exit.

## Exact ordinary project setup and profile guide

Show one complete, copyable ordinary consumer project using only its provider
product; substitute the accepted exact version for the token:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <LangVersion>15.0</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <PublishAot>true</PublishAot>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Korda.Orm.Sqlite"
                      Version="ACCEPTED_EXACT_CANDIDATE_VERSION" />
  </ItemGroup>
</Project>
```

There is no required DTO attribute, profiles.json, KordaOrmPrecompileMode property,
Interceptor setting, direct Generators/Precompile reference or user generation
script. Provider-owned exact NuGet build dependencies import the normal mapping
analyzer and Auto compiler once. Their private host/analyzer assemblies have no
runtime lib/ref assets. Multiple providers deduplicate the same cohort; a mismatch
is an error. Automatic candidate profiles come from verified schema/catalogue and
registered provider/session symbols, never a connection string or driver-name guess.
Unannotated external accessible records/classes/structs receive static mappings;
referenced producer markers and mapping fingerprints avoid duplicate registration.

Show ordinary `dotnet build`, `dotnet publish` and the actual native executable.
For example, a known User DTO can use `session.QueryAsync<User>(sql, new { age =
20L })`; the default generator captures that known member directly, while the SQL
string can vary at runtime. Explain the Raw alias policy and explicit typed bag
for NULL/output/dynamic count. Do not add a custom argument interface to the
beginner example or require manual registration as the normal AOT experience.

### Advanced profile and optimization controls

Require, Off, source attributes and explicit profile files remain documented
advanced controls. An optional profile file retains the exact C08 formatVersion=1
and complete setting map; the SQLite example uses family Sqlite, interval
3.45.0–4.0.0, Named placeholders and settings rules_version=0.3.0,
max_parameters=32766, json=required, returning=required and
double_quoted_string_literals=disallowed. Publish the complete validated JSON in
the advanced guide and test it; it is not a prerequisite for the ordinary project.

Explicit authoritative configuration is strict: invalid declarations fail
ORMPC006. MySQL/MariaDB retain their complete maps and
command_transport=mysqlconnector.text; invalid pure profiles fail KORM-DIALECT-001
and explicit-template/transport mismatches fail KORM-EXEC-001. A valid runtime
profile absent only from optimization candidates is a normal Auto profile miss:
select proven frozen replay, or leave the entire original site unmodified if
replay cannot be proved. Do not catch execution failures to rerender/retry.
Unavailable opportunistic candidate profiles may be omitted; an explicit required
or statically proved actual profile with unsupported SQL is a capability error.

Auto missing bindings keep the ordinary source route with a reasoned manifest;
the internal full-catalogue check still fails. Require rejects unproved sites.
Invalid generated C#, identity conflicts and semantic inconsistency remain errors
in Auto. Off disables optimization while retaining ordinary static parameter/DTO
generation and Native AOT capability. All mode changes preserve source and same-obj
SDK invalidation, with no required Clean. A source Off needs its explicit reason;
source Auto cannot weaken a build Require requirement.

Each query-bearing project receives the transitive build assets when its provider
reference permits them. The final app cannot rewrite an already compiled library;
that library was transformed at its own build. Library producer markers plus final
consumer registrar calls root DTO and raw binders without relying solely on an
unobserved library initializer. The net11 host's private Roslyn 5.12 and portable
analyzer's Roslyn 4.14 remain separate, with no EF runtime or user app execution.

Document the full fixed-query claim precisely: supported complete invocation DAGs
lose per-query AST/carrier construction, rendering and layout discovery. Parameter
evaluation, conversions, typed snapshots/guards and schema initialization keep
their original order and exception timing. Runtime codecs, ADO.NET parameters,
session lifetime and materialization still run.

Explicit Param/ListParam bindings read already frozen opaque tokens without a
second snapshot. Even a list lowered to zero placeholders retains its required
list shape: missing is not an empty list. Explain that explicit Bind/RenderAndBind
checks occur at their original source point before later session expressions;
implicit terminal binding runs its pure validator before codec preparation, and
reusing a bound invocation still fails EXEC-006. Occurrence-specific frame guards
are not restrictions on every value of that SQL type.

Fixed SQL in CommandText does not
promise identical wire bytes; MySqlConnector's ordinary parameter transport can
support MariaDB frame offsets that its server-prepared grammar rejects. Preserve
the selected transport condition in examples and supported-profile tables. On
the admitted MySQL/MariaDB profiles the generated factory keeps CanPrepare=false;
DescribeCapabilities and provider preflight validate the declared transport.

## Authoring and implementation sequence

1. Copy public signatures from the compiled API baseline and XML output supplied
   by module owners. Include namespace and generic constraints. Raise a concrete
   mismatch if Design, compiled API and generated samples disagree; do not change
   code only to make an incorrect tutorial pass.
2. Write the no-driver guide and run its native sample before provider guides.
   Explain that runtime query structure and parameter count may change while
   CLR types and generated mappings remain known. Dynamic SQL is not dynamic IL.
3. Show unannotated local/external records, structs and init DTOs with normal
   provider-only package setup and direct static construction. Referenced producer
   markers are preferred when present; otherwise the consumer generates an
   accessible closed mapping. Preserve final-consumer roots without requiring a
   separate tool reference in every ordinary DTO project. A pure DTO producer may
   optionally use DbRow/DbCompileRow plus independent generator tooling as an
   advanced proactive-generation scenario. Show manual mapping separately.
   Exact provider build dependencies import Generators and Precompile once; their
   host assets stay out of runtime. Auto/Off never disable normal static mapping.
   Only the owned schema inputs switch to physical generation on the enabled
   compiler build path, retaining the specified design-time behavior.
4. Write resource ownership beside each relevant call: who opens/disposes the
   connection/transaction, when a stream begins, and what early disposal releases.
   State SQLite's actual synchronous async behavior/cancellation limitations;
   do not wrap database work in hidden `Task.Run` to make an example look async.
5. Make every runnable sample a real project using the declared public products.
   Avoid copied generated output as a substitute for loading the analyzer. Never
   use internals, research-only helper types or undeclared package references to
   make a public sample compile.
6. Implement the manifest runner. Each case has `pending`, `compiled`, `native_run`
   or `blocked` state with a scoped reason. A negative compilation case passes
   only on its exact expected diagnostic, not on any nonzero compiler exit.
7. Execute provider samples on disposable fixtures and compare complete typed
   values/order/nullability. Native samples must run the emitted executable and
   verify dynamic code is unavailable. Capture concise maintained results; keep
   raw outputs/builds local.
8. Cross-check dependency closures: core-only sample has no Dapper or driver;
   individual provider examples contain no unrelated provider; generator/compiler
   helpers do not appear in native application runtime closure.
9. Write the fixed local commands below and test them from a clean sample checkout.
   GitHub is not a prerequisite for developing, compiling, publishing or running.
10. Give `ORM-PACKAGE` the exact sample manifest and invocation protocol for its
    candidate-archive recheck. Only that later check establishes published-input
    fidelity; keep the distinction visible in the reference.

## Local command contract

```sh
bash samples/orm/check.sh --all
bash samples/orm/check.sh --case render-only
bash samples/orm/check.sh --case dto-query --profile sqlite-3.45
bash samples/orm/check.sh --case dto-query --profile postgres-18
bash samples/orm/check.sh --case schema-offline
bash samples/orm/check.sh --case precompile-fixed --profile sqlite-3.45
bash samples/orm/check.sh --case precompile-finite --profile postgres-18
bash samples/orm/check.sh --case precompile-policy --profile sqlite-3.45
bash samples/orm/check.sh --case raw-natural --profile sqlite-3.45
bash samples/orm/check.sh --case batch-commands --profile postgres-18
bash samples/orm/check.sh --case multiple-results --profile mysql-8.4
bash samples/orm/check.sh --case execution-conveniences --profile mariadb-11.8
bash samples/orm/check.sh --case dto-query --profile sqlite-3.45 \
  --feed <candidate-feed> --version <exact-candidate-version>
```

`--all` is mutually exclusive with --case and --profile. It iterates all eighteen
manifest cases, every applicable profile, required negative cases and all fixed
advanced subcases, building each distinct native consumer once per profile. A
missing required network fixture endpoint is a configuration failure, not a skip
or a successful empty selection. It accepts the same optional exact archive
feed/version pair. Per-case --profile remains the scoped local/CI entry; the
aggregate --all is the complete documentation acceptance gate.

The script validates case/profile/feed/version before executing. Archive mode
creates an isolated cache and uses exact package versions; source-development mode
uses the reviewed product projects and reports that distinct evidence level.
Database credentials come only from each documented profile's environment
variable. No default production endpoint, hidden secret lookup or mandatory CI run.

The Native AOT guide includes `dotnet publish -c Release -r linux-x64` and the
actual executable invocation; it names required native linker/system prerequisites
and only the verified RID/OS support. It must not suggest that ordinary
`dotnet build` proves native execution.

The precompilation guide also runs the ordinary SDK commands directly from the
copyable project: `dotnet build -c Release`,
`dotnet publish -c Release -r linux-x64 -p:PublishAot=true`, and the emitted native
executable. Show `-p:KordaOrmPrecompileMode=Off` as an explicit runtime route,
without requiring source regeneration or file deletion. Explicitly state that
Off and legitimate Auto runtime paths still execute under Native AOT. Explain the intermediate
coverage/manifest paths, source-mapped diagnostics, no-op preservation, separate
concurrent build roots and same-root ORMPC018 failure. Clean is an explicit owned
output cleanup boundary, not a mandatory step to make mode changes work.

## CI, acceptance and stop

Propose independently selectable sample source/test inputs and real module
prerequisites to the CI owner. A sample change compiles/runs that sample and its
required provider lane; ordinary guide prose selects no product compilation.
Compiled API/XML changes reach relevant reference and sample checks; do not
rebuild every provider for a spelling edit.

Acceptance requires every mandatory sample in the task scope to have its actual
compiled/native evidence, consistent API/XML references and checked local links.
Unsupported or future features are clearly labeled and cannot appear in runnable
examples as if shipped. Package and final acceptance re-run the sample matrix
against exact archives and complete provider profiles.

Stop at the reviewed documentation/sample PR. Do not publish packages, claim old
code was removed, merge, perform cutover or start a new research campaign.
