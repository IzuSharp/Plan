# ORM-PACKAGE — one public distribution and exact component verification

Status: `planned_candidate`; `implementation_authorized: false`.

## Public release boundary

`Korda.Orm` is the sole public package for the new ORM. Its consumer restores
one direct Korda package reference from a feed containing only the public
candidate. Third-party packages resolve at their declared versions. The core,
Execution, three provider components, Generators, Schema and Precompile retain
their own internal build and verification inputs. The component-specific asset
and test matrices below still apply. Where earlier examples use separate public
IDs, exercise them as private component fixtures and run the public scenario
through the aggregate archive. The promotion gate checks the exact tested archive
hash and rejects any public dependency on a private Korda component.

Test the public archive with one matching NuGet import pair,
`buildTransitive/Korda.Orm.props` and `buildTransitive/Korda.Orm.targets`.
Verify all three adapter identities and all four profile candidates are registered
and the analyzer and host each activate once. Invoke the schema tool using
`dotnet exec` on the DLL under `tools/net11.0/schema/` in that restored
archive and exercise offline help, validation and generation. Its runtime config,
deps file and dependencies travel with the tool. Standalone tool installation
below exercises the private component only.

Keep a pure-core fixture with the same ID and version as the public aggregate
in a separate feed and cache. Validate the final archive's SHA256 on restore
and once more at the promotion gate. The pure fixture cannot substitute for the
public archive at either step.

## Fixed package boundary

Use the graph-pinned Design architecture, `implementation-spec.md`,
`generation-integration.md`, `mature-execution.md`, `compile-time-design.md`,
`precompile-coverage.md`, ORM-C01–ORM-C09 version 0.4.0 and provenance policy.
Package boundaries are decided here; the implementer does not choose a
new product split or silently swap the execution backend.

| Component verification ID | Component assets | Internal dependency closure |
| --- | --- | --- |
| `Korda.Orm` | net11.0 pure Core/language/render/declared dialect/neutral Schema assemblies, XML docs and public metadata | BCL only; no Dapper, ADO/provider, generator runtime, Java or native executor |
| `Korda.Orm.Execution` | The single net11.0 execution assembly, generated-mapping infrastructure and exact runtime adapter | Matching core product plus Dapper.AOT 1.1.0 runtime; no database driver or requirement to use Fluent/source generation |
| `Korda.Orm.PostgreSql` | PostgreSQL provider/metadata adapter | Matching Execution, Generators and Precompile; Npgsql 11.0.0 runtime closure only |
| `Korda.Orm.Sqlite` | SQLite provider/metadata adapter | Matching Execution, Generators and Precompile; Microsoft.Data.Sqlite 11.0.0 and its SQLitePCLRaw/native runtime closure only |
| `Korda.Orm.MySql` | MySqlConnector adapter with separate MySQL/MariaDB profiles | Matching Execution, Generators and Precompile; MySqlConnector 3.0.0 runtime closure only |
| `Korda.Orm.Generators` | `analyzers/dotnet/cs/Korda.Orm.Generators.dll`, required private helper dependencies and `buildTransitive` property registration | Automatic build dependency of provider products; independently installable for explicit pure-core generation; no lib/runtime payload or driver |
| `Korda.Orm.Schema` | net11.0 framework-dependent .NET tool, command `korda-orm-schema`, static acquisition adapters and offline emitter | Tool-owned closure of the three adapters and their drivers; not an application dependency |
| `Korda.Orm.Precompile` | Isolated net11.0 compiler host, lightweight MSBuild task, props/targets and exact private semantic/catalogue/Roslyn closure | Automatic build dependency of provider products; independently installable for advanced use; no lib/analyzer/driver or application runtime payload |

Provider packages depend on the same Execution package. They must not each bundle
another assembly with the same Execution identity. Internal modules remain
independently buildable/testable; they are not individually published products.
The schema tool's multi-provider closure is intentional for explicit acquisition;
it must not leak into a provider or pure-core application.

`Korda.Orm.Execution` is independently usable: an application can supply a rendered
command/typed values, a `DbConnection` and explicit static factories without using
Fluent queries, the Korda generator or a Korda-specific provider package. Its
archive consumer must prove that use case.

All eight products belong to the initial coordinated 0.4.0-contract cohort and
use the accepted candidate version supplied by NW_VERSION. Each consumer selects
only its required products. Precompile's private pure implementation DLLs must
match the exact application-side semantic implementations and catalogue contract,
not merely share a version string. The build host validates those hashes through
ORM-C08; mixing an older compiler payload with a newly changed Core is an error.
Do not introduce a ninth public compiler, protocol or MSBuild micro-package.

## Exact internal assembly and module manifests

Every normal managed asset below is `lib/net11.0/<AssemblyName>.dll` plus the
matching XML file. The names are fixed; an implementation owner does not choose
a different split during packaging.

| Package module | `includes` | Initial managed assembly names |
| --- | --- | --- |
| `orm-package-core` | orm-contracts, orm-types, orm-language, orm-render, orm-postgres-dialect, orm-sqlite-dialect, orm-mysql-dialect, orm-mariadb-dialect, orm-schema, orm-advanced-types, orm-nested | Korda.Orm.Contracts, Korda.Orm.Types, Korda.Orm.Language, Korda.Orm.Rendering, Korda.Orm.Dialects.PostgreSql, Korda.Orm.Dialects.Sqlite, Korda.Orm.Dialects.MySql, Korda.Orm.Dialects.MariaDb, Korda.Orm.SchemaModel, Korda.Orm.AdvancedTypes, Korda.Orm.Nested |
| `orm-package-execution` | orm-execution | Korda.Orm.Execution |
| `orm-package-postgres` | orm-postgres-driver | Korda.Orm.PostgreSql |
| `orm-package-sqlite` | orm-sqlite-driver | Korda.Orm.Sqlite |
| `orm-package-mysql` | orm-mysql-driver | Korda.Orm.MySql |
| `orm-package-generator` | orm-generator | No lib asset; Korda.Orm.Generators under analyzers/dotnet/cs |
| `orm-package-schema-tool` | orm-schema-tool | Korda.Orm.SchemaTool and its private tool closure under tools/net11.0/any |
| `orm-package-precompile` | orm-compiler, orm-precompile-build and the exact private pure semantic/emitter inputs | No lib asset; Korda.Orm.Compiler under tools/net11.0/any and Korda.Orm.Precompile.Build under tasks/net11.0 |

`orm-language` includes query/expressions/DML/relational/language-expansion leaves
once. The compiler aggregate includes coverage/frontend/emission/hosting leaves;
the build-task leaf remains a separate project. Source projects
are `src/Orm/<Module>/<AssemblyName>.csproj`, with the fixed exceptions
`Schema/Korda.Orm.SchemaModel.csproj`, `Generation/Korda.Orm.Generators.csproj`,
`SchemaTool/Korda.Orm.SchemaTool.csproj`, dialects under `Dialects/<Family>/`, and
provider projects under `Providers/<Family>/`, plus
`Compiler/Korda.Orm.Compiler.csproj` and
`Precompile.Build/Korda.Orm.Precompile.Build.csproj`. The optional Parser assembly
is not an initial mandatory payload; accepting it later does not create another
public micro-package.

The generator's archive contains
`buildTransitive/Korda.Orm.Generators.props` and
`buildTransitive/Korda.Orm.Generators.targets`. The props file registers
CompilerVisibleItemMetadata for AdditionalFiles metadata `KordaOrmGeneration`.
Its required metadata registration is:

```xml
<Project>
  <ItemGroup>
    <CompilerVisibleItemMetadata Include="AdditionalFiles"
                                MetadataName="KordaOrmGeneration" />
  </ItemGroup>
</Project>
```

The targets file adds the archive's normalized absolute analyzer DLL path exactly
once, after ResolvePackageAssets and before _GenerateCompileDependencyCache/
CoreCompile. Remove an equal existing analyzer item before adding the canonical
one, and preserve all unrelated analyzers. Resolve required private helpers next
to that DLL. Record/check the cohort and payload identity; never select the first
of two different generator versions. This explicit target is required even when
the package is reached transitively and NuGet does not promote its analyzers asset.
Do not add Microsoft.CodeAnalysis to consumer Reference/CopyLocal items.

Schema input is ordinary business metadata, separate from enabling optimization.
When the application uses a snapshot, the consumer supplies it, for example:

```xml
<ItemGroup>
  <AdditionalFiles Include="schema/app.korda-schema.json"
                   KordaOrmGeneration="Incremental" />
</ItemGroup>
```

The generator reads `build_metadata.AdditionalFiles.KordaOrmGeneration` from
AnalyzerConfigOptionsProvider.GetOptions(file). Omitted or exact `Incremental`
means enabled; exact `None` means ignore that schema input. Any other value is
ORMGEN007. Do not glob every JSON file or run a target that connects to a database.
Physical CLI output uses None/omission of the corresponding AdditionalFile and
contains no DbRow attributes that would trigger duplicate mapping generation.

### Exact Precompile archive and consumer setup

The Precompile archive has the following fixed asset roots. Its reviewed package
manifest lists every file, identity, version, input fingerprint and SHA-256;
wildcard copying of restore output is not an implementation of this manifest.

| Archive path | Required payload and isolation rule |
| --- | --- |
| `buildTransitive/Korda.Orm.Precompile.props` | Supported Auto/Require/Off/profile/limit defaults, exact private task/host paths and schema metadata registration |
| `buildTransitive/Korda.Orm.Precompile.targets` | ORM-C08 staged build, root lease, compiler-input replacement/state stamp, retained FileWrites and exclusive Clean |
| `tasks/net11.0/Korda.Orm.Precompile.Build.dll` | Lightweight in-process task; source-linked protocol and BCL JSON only; resolve MSBuild interfaces from the selected MSBuild host, without bundling another Microsoft.Build assembly |
| `tools/net11.0/any/Korda.Orm.Compiler.dll` | Framework-dependent net11.0 compiler entrypoint; no RID apphost is required |
| `tools/net11.0/any/Korda.Orm.Compiler.deps.json` and `.runtimeconfig.json` | Exact private closure and Microsoft.NETCore.App 11 runtime requirement |
| `tools/net11.0/any/<pure-assembly>.dll` | The eleven exact Core assembly names listed above, with matching implementation bytes; no Execution or provider DLL |
| `tools/net11.0/any/Microsoft.CodeAnalysis.dll` and `Microsoft.CodeAnalysis.CSharp.dll` | Pinned SDK-compatible Roslyn 5.12.0-1.26529.118 host dependencies and only their reviewed private nonframework closure |
| `tools/net11.0/any/catalog/` | Coverage-owned package catalog.json, 62 operations/<familyId>.json files, four exact profile files, method-bindings.json and coverage-manifest.json; fixed names and per-file hashes from the shared catalogue protocol |
| `korda/public.json`, package README, license and notices | Existing input-fingerprint/provenance protocol plus compiler source-adaptation notices |

No task/host dependency goes into `lib/`, `ref/`, `analyzers/`, application
runtime targets or consumer CopyLocal items. No EF, database driver, Java/native
query executor, app assembly or whole SDK is copied into the private tool closure.
The host links the neutral schema emitter against its single net11.0 SchemaModel;
it does not load Generators.dll. Its Roslyn 5.12 pin is independent of the ordinary
netstandard2.0 generator's Roslyn 4.14 compile references. The task process never
loads either Roslyn set or the SQL semantic assemblies.

The four profile payload names are `profiles/postgresql-18.json`,
`profiles/sqlite-3.45.json`, `profiles/mysql-8.4.json` and
`profiles/mariadb-11.8.json`. Package catalog.json has Kind=package,
SourceCatalogHash and the 68 payload entries with SHA-256, preserving the 66
source payloads and adding the two build-derived manifests. Follow Coverage's
exact canonical schema and case ordering; do not produce a second catalogue index.
The installed task starts the selected dotnet host with ArgumentList containing
the absolute packaged compiler DLL, `--request`, its absolute request path,
`--result` and its absolute result path. ORM-C08 section 7.5 owns the outcome/exit,
bounded stream-drain and cancellation protocol; the package adds no wrapper shell
or alternate command discovery mechanism.

### Automatic provider dependency and import protocol

Each provider nuspec has three exact owned dependencies: Korda.Orm.Execution,
Korda.Orm.Generators and Korda.Orm.Precompile. Their versions are closed ranges
`[ACCEPTED_EXACT_VERSION]`, resolved from the reviewed cohort/manifest. The two
build-tool dependency entries have no exclude/include filters and are **not**
PrivateAssets=all at the provider's publication edge. Their packages contain no
application lib/ref/runtime assets, so including build dependencies does not ship
Roslyn in the application. Execution's dependency and the external driver retain
their existing runtime asset policy.

NuGet imports each dependency's buildTransitive props/targets through its generated
project imports. Provider targets must not manually Import the same target again.
This avoids MSB4011/double-host invocation. Multiple providers resolve the same
exact tool versions and the common package targets import once. Assert cohort and
actual payload hashes before applying a host result; mixed copies fail ORMPC001.

Each provider adds `buildTransitive/<ProviderPackageId>.props`. Its only new item
is KordaOrmProviderFamily, with Family, ContractVersion and ProfileCatalogHash
metadata. Emit one PostgreSql entry for PostgreSql, one Sqlite for Sqlite, and
separate MySql/MariaDb entries for the shared MySql provider. Names and hashes come
from the reviewed source catalogue at pack time, never from user connection data.
At the ordinary preparation target, after all imports are present, the common
Precompile target maps those exact families to its private fixed
`tools/net11.0/any/catalog/profiles/` files, verifies the supplied hashes/cohort,
and passes those files as explicit host inputs. Do not assume evaluation-order
availability of a dependency's path property, search the global package cache,
or load provider DLLs. Do not copy another full compiler into each provider.

A normal SQLite application uses only:

```xml
<PropertyGroup>
  <TargetFramework>net11.0</TargetFramework>
  <PublishAot>true</PublishAot>
</PropertyGroup>
<ItemGroup>
  <PackageReference Include="Korda.Orm.Sqlite"
                    Version="ACCEPTED_EXACT_CANDIDATE_VERSION" />
</ItemGroup>
```

Normal build/publish gets Auto, profile candidates, DTO/Raw binder generation and
consumer roots without a direct tool reference, JSON profile file, Interceptor
setting or user script. Ordinary connection/schema configuration remains business
input. Add an AdditionalFile only when using an offline schema. Advanced Require,
Off, explicit profiles and direct tool references remain supported choices, not
ordinary prerequisites.

A query-bearing library receives the same assets from its provider reference;
its consumers receive buildTransitive assets as well. An already-built library
cannot be retroactively rewritten by the final application, but its runtime path
remains Native AOT-safe and the final consumer roots exposed DTO/Raw registrars.
A source library using only pure SQL core intentionally gets no compiler/driver;
its final runtime query can still execute normally. Off keeps mapper/binder and
registrar generation active. It disables SQL rewriting under the C08 lifecycle.

Provider runtime manifests retain only their selected driver and shared execution
closure. Tool/analyzer package identities may exist in the restore graph, but
host/MSBuild/Roslyn/private JSON helper assemblies must be absent from runtime
assets, CopyLocal output and native link inputs. Core remains BCL-only, and
standalone Execution still permits explicit factories without tooling.

MySQL/MariaDB catalogues retain the complete 0.4.0 settings, including
command_transport=mysqlconnector.text and CanPrepare=false where specified.
Malformed authoritative catalogue/profile settings fail; a normal candidate miss
uses proved frozen replay or the untouched source. A corrupted template/factory
identity or unsupported actual transport is not a retry opportunity.

## Owned dependency staging in the existing runner

The current product runner assumes one standalone owned package. The new public
Core/Execution/provider dependency edges require the narrow ORM-CI extension
below; silently passing an empty dependency map would fail the existing
compatibility validator before restore. Preserve the existing runner and its old
product branch.

Each new orm-package entry sets `package_manifest` to its reviewed
`packaging/orm/<NuGetId>.json`. The manifest contains `ownedDependencies`, a map
from owned NuGet ID to `{ "module": "orm-package-...", "version": "candidate" }`
or a reviewed exact previously accepted version. `candidate` is the only token
and resolves to NW_VERSION for the first coordinated cohort. No ranges/floating
versions are accepted. `externalDependencies` maps external IDs to exact pinned
versions permitted in the nuspec. The initial owned edges are:

- Core, Generators, Schema tool and Precompile with their declared private payloads: no owned NuGet edge.
- Execution: Korda.Orm → orm-package-core.
- Each provider: Korda.Orm.Execution → orm-package-execution,
  Korda.Orm.Generators → orm-package-generator, and
  Korda.Orm.Precompile → orm-package-precompile; Core is transitive through Execution.

The tool bundles its own declared managed/native tool closure, not application
lib assets, and therefore does not acquire the provider packages as NuGet-owned
edges. It still records their source/module inputs and exact external versions.
Precompile likewise records all embedded pure/Roslyn implementation inputs but
does not acquire Core/Execution/provider packages as hidden consumer dependencies.
Its cohort and content checks still require the explicit application's semantic
packages to match. A later independent package release is allowed only when the
complete accepted compatibility/input closure remains exact; a changed semantic
implementation requires a matching reviewed Precompile payload.
The direct runtime Execution edge needs Dapper.AOT 1.1.0 only; that package's
net10.0 runtime group has no Dapper dependency. Dapper 2.1.100 belongs to the
original-SqlMapper/DynamicParameters compatibility fixture, not the default
runtime product. Provider pins remain Npgsql 11.0.0, Microsoft.Data.Sqlite 11.0.0
and MySqlConnector 3.0.0. The inspected net11 resolved SQLite closure is
Microsoft.Data.Sqlite.Core 11.0.0, SQLitePCLRaw.bundle_e_sqlite3,
SQLitePCLRaw.config.e_sqlite3, SQLitePCLRaw.core and
SQLitePCLRaw.provider.e_sqlite3 all at 3.0.5, and SQLite 3.53.4. Npgsql/MySqlConnector
in the inspected net11 closure add no other external runtime package. SDK
ILCompiler/ILLink 11.0.0 are build inputs, never runtime nuspec dependencies.

ORM-CI adds stage_owned_dependencies to the existing module_job path. It walks
this manifest DAG, produces each candidate dependency using its normal single-ID
pack entry into a separate directory, or reuses an exact accepted archive after
verifying its metadata/hash. It exposes a read-only NW_DEPENDENCY_FEED and
NW_DEPENDENCY_MANIFEST. NW_FEED continues to contain exactly the requested target
nupkg; do not put dependencies, manifests or logs into it.

The dependency manifest is schema_version=1 and contains packages in ordinal
ID order. Each item records id, version, module, origin (`candidate` or `published`),
source_commit, inputs, archive (relative filename within NW_DEPENDENCY_FEED),
upload_archive_sha256, unsigned_entries and dependencies. These digest/edge fields
reuse the compatibility validator's package-record spelling and meaning. It binds
each exact archive and its declared edges; absolute/escaping archive paths fail. The consumer creates a temporary
NuGet.Config with the target feed and this verified dependency feed, plus only the
explicitly permitted external closure. It restores into the isolated cache and
requires the resolved owned package set/versions to equal the manifest closure.
No project reference, unverified global-cache DLL or same-version different archive
can satisfy a dependency. Missing/wrong/undeclared archives fail before execution.

release.json retains schema_version=1 and contains the target plus its complete
owned closure. Each package entry has real nuspec-owned dependencies, source_commit,
archive hash and unsigned entries. The target source is current HEAD; an accepted
published dependency retains its own verified source provenance, not a fabricated
HEAD. The declared input fingerprint must match that dependency's accepted inputs.
Reuse compat.validate_closure on the whole graph. ORM-CI's new package_manifest
branch of validate_public computes the exact closure, checks both directories and
allowed external dependencies, and returns/publishes only the requested target.
The existing products retain their unchanged standalone branch.

Before publication, every owned dependency must already have a verified registry
archive. First-cohort publication is dependency-first; subsequent reviewed
manifests pin unchanged dependencies to their accepted versions instead of
republishing Core merely to force version equality. Publishing remains separately
authorized. The package consumer uses this same exact-version protocol for an
already-published root; it never silently substitutes the latest dependency.

Required CI fixtures: missing dependency, wrong version, wrong hash, undeclared
owned dependency, cycle, old-product unchanged behavior, and successful fresh-cache
Execution and provider archive consumers. Tests verify the target feed still has
one nupkg and no dependency archive is accidentally published as that target.

### Fixture-only cohort inputs

The analyzer and Precompile have no owned runtime NuGet edge, but their executable
consumers need other public products. Declare those test inputs separately in
the same package manifest as `consumerDependencies`: canonical owned NuGet ID to
`{ "module": "orm-package-...", "version": "candidate" }` or a reviewed exact
accepted version. Use `consumerExternalDependencies` for exact external fixture
roots that are absent from the target's own closure. These two maps never become
nuspec dependencies, release.json dependency edges or publication targets.

The initial consumer roots are fixed:

| Target | consumerDependencies roots | Additional external fixture roots |
| --- | --- | --- |
| Korda.Orm | None | None |
| Korda.Orm.Execution | None | Microsoft.Data.Sqlite 11.0.0 for the application-supplied driver; Dapper 2.1.100 only for its original-SqlMapper compatibility fixture |
| Korda.Orm.PostgreSql, Korda.Orm.Sqlite, Korda.Orm.MySql | None; both build products are real ownedDependencies | None beyond the declared product closures |
| Korda.Orm.Generators | Korda.Orm.Sqlite | None beyond the declared product closures |
| Korda.Orm.Schema | Korda.Orm.PostgreSql, Korda.Orm.Sqlite, Korda.Orm.MySql, Korda.Orm.Generators | None beyond the declared product closures |
| Korda.Orm.Precompile | Korda.Orm.PostgreSql, Korda.Orm.Sqlite, Korda.Orm.MySql, Korda.Orm.Generators | None beyond the declared product closures |

Each consumer root uses its exact package-module row and the initial candidate
cohort version. Expand its real ownedDependencies transitively with the **same**
staging helper, without recursively expanding that dependency's consumerDependencies.
For example, a Generators or Precompile fixture stages SQLite, whose real owned
closure includes the tested target. Reuse that already-validated target archive
by exact ID/version/hash; do not repack it, recursively run its consumer fixture,
or report a false cycle. A different hash/version is an error. Fixture edges are
never traversed as public dependency edges. This is test-root expansion over an
acyclic real dependency graph. Build/stage archives as needed without requiring their
aggregate Package acceptance state; only their actual artifact/input validation
is required before the consumer executes.

Keep NW_FEED and NW_DEPENDENCY_FEED unchanged. Place only extra fixture archives,
excluding the target and its already staged real owned closure, in a separate
read-only `NW_CONSUMER_FEED`. Write `NW_CONSUMER_MANIFEST` with the following
exact version-1 shape:

```text
schema_version: 1
role: "consumer-fixtures"
target: { id, version, module }
roots: [ { id, version, module } ]
external_roots: { externalNuGetId: exactVersion }
contexts: [ { id, kind, owned_roots: [ id ], external_roots: [ id ] } ]
packages: [ packageRecord + { feed: "target" | "dependency" | "consumer" } ]
```

`target` matches NW_PACKAGE/NW_VERSION and the reviewed module. `roots` equals
the resolved consumerDependencies set; `external_roots` equals the declared
consumerExternalDependencies map. Arrays/maps use ordinal canonical ID order.
`contexts` equals the package manifest's reviewed `consumerContexts` records;
kind is exactly `application` or `dotnet-tool`, and all root IDs resolve to the
validated owned or external sets. Use these initial restore contexts:

| Target | Context ID/kind and exact owned roots |
| --- | --- |
| Core | app/application: Korda.Orm |
| Execution | app/application and compat/application: Korda.Orm.Execution; external app root Microsoft.Data.Sqlite, compat roots Microsoft.Data.Sqlite and Dapper |
| Each provider | app/application: that provider only; tools flow through its real owned closure; MySQL/Maria run separately from the same MySql restore context |
| Generators | app/application: Korda.Orm.Generators and Korda.Orm.Sqlite |
| Schema tool | tool/dotnet-tool: Korda.Orm.Schema; postgres/sqlite/mysql application contexts: the corresponding provider only; mysql also runs MariaDB |
| Precompile | postgres/sqlite/mysql application contexts: the corresponding provider only, whose closure includes the exact tested Precompile target; mysql also runs MariaDB |

External context roots are empty except the explicit Execution cases above;
real external dependencies of each owned root remain its normal restored closure.
Subcases reuse their context rather than create a different dependency set.
Schema tool installation is a separate tool restore, never an application
PackageReference to a DotnetTool package. Each application must still exclude
unrelated providers despite the consumer staging feed containing all required
profile fixtures.

Each packageRecord uses the existing dependency-manifest fields: id, version,
module, origin, source_commit, inputs, archive, upload_archive_sha256,
unsigned_entries and dependencies. The archive is a relative filename in the
selected feed; dependencies contains **only actual owned nuspec dependencies**.
packages is exactly the union of target, its real closure and fixture roots'
real closure, with each normalized NuGet ID/version appearing once. Identical
overlaps reuse the target/dependency archive rather than copy it; conflicting
version, hash, provenance or input fingerprints fail before restore.

Reject duplicate/case-colliding IDs, a target listed as its own fixture root,
unknown fields/roles/modules, unlisted roots or archives, unresolved owned edges,
cycles in real dependency edges, traversal and digest mismatch. Check exact feed
membership: one target in NW_FEED, its real closure in NW_DEPENDENCY_FEED and only
the set difference in NW_CONSUMER_FEED. Restore consumers from these three explicit
feeds plus the reviewed pinned external closure into an isolated cache. For each
context compare the resolved owned set with the exact real transitive closure of
its owned_roots; compare its external set with those packages' pinned dependencies,
the context's declared external roots and supported-framework closure. The union
of all required context results must account for the whole manifest package set.
A successful
restore with an unlisted global-cache artifact is a failure.

The Precompile archive consumer invokes the maintained Verify harness with
`--input-mode archive --archive-manifest <NW_CONSUMER_MANIFEST>
--restore-config <isolated-NuGet.Config>` and its existing lane/profile arguments.
The harness maps product references to these exact public archives and rejects
owned-product ProjectReferences/loose DLL substitutes. Component development uses
the same cases with `--input-mode source`; that earlier stage does not claim
archive fidelity or require this aggregate packaging task to have passed.

Reuse compatibility.validate_closure for the assembled real package edges.
validate_public and release.json continue to use only the target and its real
owned closure; they must not read fixture edges as release dependencies. Capture
target-feed membership and target nuspec/dependency hashes before staging and
assert they are unchanged afterward. Normal completion, failure and cancellation
remove only this invocation's temporary consumer feed/manifest/cache; leave target
archives and verified caller-owned dependency caches intact. No fixture archive
is automatically published or retained as an Actions research artifact.

At final aggregate documentation acceptance, the same verified-archive helper
collects the eight already produced cohort archives into a separate read-only
consumer feed for `samples/orm/check.sh --all --feed ... --version ...`. Its
record lists exactly those eight IDs/hashes and their real closures. This aggregate
test input is independent of every module's single-target NW_FEED and never feeds
publication metadata. It does not require a previously accepted Package state.

## Start, acceptance and file ownership

Start after `ORM-FOUNDATION`. Final aggregate acceptance requires the language,
expression/DML/relational/render modules, all four dialect tasks, generator,
schema tool, advanced/nested modules, three provider tasks,
`ORM-LANGUAGE-EXPANSION`, `ORM-PRECOMPILE-COVERAGE`,
`ORM-PRECOMPILE-FRONTEND`, `ORM-PRECOMPILE-EMIT`, `ORM-PRECOMPILE-BUILD`,
`ORM-PRECOMPILE-VERIFY`, `ORM-DOCS` and `ORM-CI`, exactly
as recorded in the graph. Each package can be built and consumed independently
as its own inputs become ready. Package work does not wait for the whole product
before testing the first archive.

Own `eng/orm-package/**`, `packaging/orm/**` and the package consumer fixtures
under the task's reviewed scope. The CI owner integrates shared registry entries;
module owners retain assembly/API semantics and root project settings. Use:

- `packaging/orm/<NuGetId>.json`: one manifest per product with package ID, public
  assembly names, source/metadata/include inputs, internal module list, dependency
  pins, license/NOTICE files and intended consumer command.
- `packaging/orm/assets/Generators/`: source for the generator package's
  buildTransitive props/targets, owned here; generation semantics remain with
  ORM-GENERATOR.
- `packaging/orm/assets/Providers/<Family>/`: source for each provider's small
  family/cohort/catalogue-hash props file, owned here. These assets do not copy
  compiler catalogues or import the tool targets manually. Precompile props/targets
  remain owned by ORM-PRECOMPILE-BUILD under its declared source directory.
- `eng/orm-package/pack.py`: producer following the existing `NW_PACKAGE`,
  `NW_VERSION`, `NW_FEED`, `NW_INPUTS` protocol; reuse existing packaging helpers.
- `eng/orm-package/inspect.py`: archive/dependency/native-asset/public-API checks.
- `eng/orm-package/consume.py`: one exact-ID/version consumer lane per product.
- `packaging/orm/consumers/<NuGetId>/`: maintained consumer source and assertions;
  restored archives/caches/output go only under local `artifacts/`/temporary paths.

The product CI's `eng/ci/modules/README.md` defines that pack/consume protocol.
Do not rename it, introduce a second dispatcher or move routing into YAML.

## Manifest and dependency implementation

1. Use the exact public assembly names and archive paths below and in the central spec.
   A provider managed manifest contains its adapter only plus its small family
   buildTransitive props. Execution, Generators and Precompile are real package
   dependencies; Core is transitive. It does not embed duplicate tool payloads. Include actual XML docs with every public managed assembly.
2. Pin external versions from the reviewed source/package inventory. Model-only
   consumers must not acquire a provider or Dapper dependency. Exclude Dapper.AOT
   analyzer/build assets from the runtime dependency edge; an application that
   explicitly opts into original Dapper interception can reference that tooling
   independently.
3. The generator targets netstandard2.0 with Roslyn Common/CSharp 4.14.0 private
   build references. Do not bundle Microsoft.CodeAnalysis assemblies or the host's
   System.Collections.Immutable beside the analyzer. Ship required private JSON
   parser dependencies beside it, never in application `lib/` or runtime targets.
4. The initial System.Text.Json 11.0.0 netstandard2.0 helper closure includes
   Microsoft.Bcl.AsyncInterfaces 11.0.0, System.IO.Pipelines 11.0.0,
   System.Text.Encodings.Web 11.0.0, System.Buffers 4.6.1, System.Memory 4.6.3,
   System.Runtime.CompilerServices.Unsafe 6.1.2 and
   System.Threading.Tasks.Extensions 4.6.3. Resolve/inspect their exact nuspec
   closure; an unexpected dependency is a failed manifest check, not permission
   to copy every restore-cache DLL. NETStandard.Library is a build reference and
   is not shipped as an analyzer DLL.
5. Generators props register AdditionalFiles metadata and its targets explicitly
   install one analyzer. Precompile props/targets implement ORM-C08 using exact
   private assets and verified provider-family catalogue inputs. Provider props
   contribute only family/cohort/hash items; NuGet imports dependency targets once. Neither package may run a database
   command, download tooling, write generated source into the project directory
   or enable an experimental compiler API.
6. Produce exactly one nupkg for the requested ID/version into `NW_FEED`. Include
   `korda/public.json` with the exact `NW_INPUTS` fingerprint. Preserve the existing
   distinction between metadata and managed-payload fingerprints.
7. Inspect every archive entry: reject traversal/absolute paths, raw research
   material, caches/logs, unintended sources, duplicate assembly identities and
   obsolete C++/Rust executor assets. SQLite's reviewed driver-owned native asset
   is expected and checked separately; it is not an old Korda executor.
8. Validate license expression, upstream notices and copied/adapted generator
   source notices. The package README describes this product and its exact
   dependency/feature limits. Do not claim unsupported IDE/OS/RID/database ranges.

## Exact archive consumption protocol

For each candidate, create a fresh isolated cache and consumer directory.
Use NW_FEED for the one requested target and the verified dependency staging
protocol above for its exact closure. Clear implicit package sources and restore the exact candidate version;
never use project references, an older global cache artifact, a floating version
or a locally built DLL in the final acceptance path.

Build, inspect dependencies, publish the intended Linux Native AOT application
and run the native binary. Confirm `RuntimeFeature.IsDynamicCodeSupported` is
false. Record a concise result; keep raw logs, nupkgs, binaries and caches local.
Do not upload research materials as package/Actions artifacts.

| Consumer | Required behavior and dependency assertion |
| --- | --- |
| Core | Construct/render fixed and runtime-composed SQL with typed layouts and a negative profile case; no driver/native library/Dapper/Roslyn in closure |
| Execution | Execute a manually declared C03 command through an application-supplied mature driver and explicit factories; no Fluent or generator required; runtime is the single packaged Execution assembly |
| PostgreSql | Native query with nullable parameters/results and selected advanced codec against its PostgreSQL fixture; no SQLite/MySQL driver |
| Sqlite | Native query and streaming/disposal fixture; inspect/load exact SQLite native asset on the claimed RID; no Npgsql/MySQL driver |
| MySql | One independently reported MySQL fixture and one MariaDB fixture; driver sharing does not combine support claims |
| Generators | Restore the analyzer archive in both Models and final consumer, compile DTO/schema and explicit registrar roots, inspect actual generated factories, run the native consumer, and confirm analyzer/Roslyn/JSON helper DLLs did not enter runtime closure |
| Schema tool | Install the exact tool archive into an isolated tool path; `--help`, `validate`, `generate` work offline, then selected acquisition lanes work; generated application publishes/runs natively |
| Precompile | Restore exact Core/Execution/provider/Generators/Precompile archives; ordinary build and publish automatically compile full Fluent through the packaged host, preserve original files, run native DTO/DML cases and verify task/Roslyn/pure-tool copies are absent from application assets |

Also consume PostgreSql+Sqlite and PostgreSql+MySql together in one application.
Require a single coherent Core/Execution assembly version; duplicate packaged
runtime identities or divergent dependencies fail. Test required/init/record DTOs
from another assembly through the packaged generator/runtime, not only monolithic
samples.

The Precompile consumer additionally runs these fixed archive cases:

| ID | Required archive observation |
| --- | --- |
| PKG-PC-01 | A fresh Require build with an offline schema emits physical schema once; normal DTO and cross-assembly registrars still generate; real native SELECT/DML succeeds |
| PKG-PC-02 | Auto records a known dynamic construction with its exact reason; Require rejects it; a reasoned source Off is recorded without being counted Compiled |
| PKG-PC-03 | Same obj directory Require → Off → Require, with old generated timestamps and a host cache hit, executes the correct native behavior after each publish |
| PKG-PC-04 | Provider/schema/profile-only changes invalidate output; malformed authoritative settings fail ORMPC006; ordinary unknown/changed valid Session profile selects proved replay or unchanged source; invalid transport/corrupt generated identity still fails before commands |
| PKG-PC-05 | Models may have no annotations/generator; known public DTOs auto-map at consumer. Producer markers are preferred, query libraries receive provider build assets, and final consumer roots DTO and CompiledRawBindings registrars |
| PKG-PC-06 | A downstream application with only a project/package reference to a provider-using library receives exactly one transitive host/analyzer activation, without direct Precompile/Generators references; real Native AOT executes, and tool assemblies never enter runtime/link inputs |
| PKG-PC-07 | Missing/mixed semantic/catalogue/host assets fail enabled builds; no fallback to runtime AST or globally cached tool DLL satisfies the archive |
| PKG-PC-08 | Distinct build roots coexist; competing same-root invocations fail ORMPC018; Off retains owned generations and exclusive Clean preserves unrelated files and the persistent lease file |

Load the complete mandatory jOOQ-derived catalogue/case manifest from the accepted
Coverage/Verify inputs; these archive fixtures are additional packaging
obligations, not a replacement denominator. Preserve PostgreSQL, SQLite, MySQL and
MariaDB profile and transport distinctions, including MariaDB's supported ordinary
frame-parameter transport and rejected server-prepared form.

The tool itself is framework-dependent by design; do not call its successful
`dotnet tool run` a Native AOT tool test. The generated application remains subject
to the native gate. Likewise, successful restore is not archive-consumer acceptance.

## API, XML, selection and commands

Reuse the existing product API and packed-DLL validators. Compare compiled public
signatures/nullability/defaults, shipped DLLs and XML docs for source/generator/API
changes. Metadata-only edits verify nupkg ID/version/README/description and
fingerprints without unrelated API/database work. Re-run the documentation task's
real examples against candidate archives; a project-reference example pass is not
a substitute.

```sh
NW_PACKAGE=Korda.Orm NW_VERSION=<candidate> NW_FEED=<local-feed> NW_INPUTS=<fingerprint> \
  python3 eng/orm-package/pack.py
python3 eng/orm-package/inspect.py --package <candidate.nupkg>
NW_PACKAGE=Korda.Orm NW_VERSION=<candidate> NW_FEED=<local-feed> \
  python3 eng/orm-package/consume.py
```

The registry's pack and consume command arrays are respectively
`["python3","eng/orm-package/pack.py"]` and
`["python3","eng/orm-package/consume.py"]`; both read the existing NW_* identity/feed
protocol. consume.py additionally accepts the local explicit triple
`--package ID --version VERSION --feed PATH`, but all three must be supplied and
must agree with any runner identity variables. Dependency staging uses the two
NW_DEPENDENCY_* inputs above. The owner implements the exact product IDs from the
manifest table. Reject missing/mismatched environment/arguments instead of
silently choosing defaults. Shared input changes select actual shipped consumers;
provider-local changes select that provider's package and real dependents only.

Stop at reviewed candidate archives and their scoped acceptance. No publication,
release attachment, merge, old-product replacement or new package split is
implicitly authorized by this task.

## Fourth-round archive acceptance additions

PKG-PC-09 uses one direct provider reference, no schema or compiler/profile file,
and an ordinary unannotated DTO/Raw anonymous object. Prove Auto compilation where
safe, Native AOT runtime compatibility elsewhere and ordinary generated mapping.
PKG-PC-10 restores two providers: one analyzer/host import, bounded candidates from
both profiles, one Core/Execution runtime identity and no duplicated compilation.
PKG-PC-11 consumes a public external DTO from a no-generator model library, then
two producer libraries with equal/conflicting mapping fingerprints; equal maps
root once or register idempotently, conflicts fail explicitly. PKG-PC-12 exercises
Off with Raw/Multi mapping and parameter generation still present.

Inspect the generated nuspec, project.assets.json, .nuget.g.props/.targets, final
Analyzer item list, runtime copy/link inputs and the actual native executable.
A successful project-reference experiment is not exact-nupkg acceptance. The
fourth-round single-provider temporary nupkg demonstrated automatic local native
consumption; complete production transitive, multiple-provider and package-input
fingerprint cases remain these mandatory product gates.

Add a narrow staging regression for a build-tool target reached again through a
provider consumer fixture: exact target archive reuse succeeds, different bytes
fail, no recursive consumer fixture starts and only the requested target is
published when separately authorized. Keep real ownedDependencies and fixture-only
consumerDependencies distinct; the automatic tool edge is now a real dependency
and must not be hidden in a fixture map. All eight package identities are retained.
