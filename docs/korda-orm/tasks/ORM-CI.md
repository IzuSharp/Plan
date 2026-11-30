# ORM-CI — register exact module ownership in the existing product runner

Status: `planned_candidate`; product implementation is not authorized.

## Public package scheduling

The [package boundary](ORM-PACKAGE.md#public-release-boundary) gives ORM-only
diffs either zero or one consumer package job, keyed by `Korda.Orm`. Compute
the affected internal checks, provider profiles and asset inputs from the
module graph. Deduplicate those checks within the selected consumer job.
Register only the aggregate archive as a publishable ORM candidate. Verify that
a PR and a korda-orm push publish nothing and that even a verified main event
cannot publish a component ID. Other independent products keep their own jobs.

## Inputs and scope

Start and accept registry scaffolding after Foundation. Read the graph-pinned
Design architecture/contracts 0.4.0 (ORM-C01–ORM-C09), full precompile coverage,
compile-time design/build protocol, execution-batch-results, Raw SQL and product `eng/ci/modules/README.md`,
impact.py, catalog.py, worker.py and existing module JSON. The inspected product
commit is 36bd5ba169b628ba4d61dd9fe260eaef5ff15599; reconcile any subsequently
reviewed changes before applying the fixed entries. Do not create another runner.

Own `eng/ci/modules/orm.json`, narrowly required eng/ci selection integration,
`tests/Tooling/test_orm_impact.py`, root solution/build registry integration and
workflow orchestration. Module workers own their local verify scripts. Foundation
creates project files initially, then hands shared root ownership to this task.
No historical database/Rust/Server graph or acceptance state is rewritten.

## Exact module catalogue

Use these module IDs, not dotted variants. Source and test roots are repository
relative; an entry ending `/` is a directory prefix. The exact command arrays below override any inferred filename; do not generate
verify.py wrappers for modules whose packet fixes check.py or check.sh. Resources
for checks that publish/run Native AOT are `["dotnet","native"]`; genuinely
host-only checks use `["dotnet"]`. The existing workflow prepares its pinned
native compiler only for the native resource. Database lanes additionally request
their own ORM service resource through the exact extension below.

| Module ID | Source root / special ownership | Test root / command | Extra semantic dependencies |
| --- | --- | --- | --- |
| orm-contracts | src/Orm/Contracts/ | — | none |
| orm-foundation-tests | test-only | tests/Orm/Contracts/ | Contracts, shared Language semantics, Compiler model and source-linked Precompile protocol, plus the project and restore inputs verified by this suite |
| orm-types | src/Orm/Types/ | tests/Orm/Types | orm-contracts |
| orm-language | Language project file and shared src/Orm/Language/Semantics/; includes query/expressions/dml/relational/language-expansion | no duplicate aggregate test command | those five includes |
| orm-query | src/Orm/Language/Query/ | tests/Orm/Query | contracts, types |
| orm-expressions | src/Orm/Language/Expressions/ | tests/Orm/Expressions | contracts, types |
| orm-dml | src/Orm/Language/Dml/ | tests/Orm/Dml | query, types |
| orm-relational | src/Orm/Language/Relational/ | tests/Orm/Relational | query, expressions |
| orm-language-expansion | src/Orm/Language/Catalog/ and Language/Extended/ | generated API action below | query, expressions, dml, relational, types |
| orm-render | src/Orm/Rendering/ except the more-specific Expansion owner | tests/Orm/Rendering | language, types; includes orm-render-expansion |
| orm-render-expansion | src/Orm/Rendering/Expansion/ | lowering action below | language, types, advanced-types, nested; no reverse dependency on orm-render |
| orm-language-expansion-tests | test-only tests/Orm/LanguageExpansion/ | tests/Orm/LanguageExpansion/verify.py | language-expansion, render and render-expansion |
| orm-postgres-dialect | src/Orm/Dialects/PostgreSql/ | tests/Orm/Dialects/PostgreSql | contracts, types, language, advanced-types, nested |
| orm-sqlite-dialect | src/Orm/Dialects/Sqlite/ | tests/Orm/Dialects/Sqlite | contracts, types, language, advanced-types, nested |
| orm-mysql-dialect | src/Orm/Dialects/MySql/ | tests/Orm/Dialects/MySql | contracts, types, language, advanced-types, nested |
| orm-mariadb-dialect | src/Orm/Dialects/MariaDb/ | tests/Orm/Dialects/MariaDb | contracts, types, language, advanced-types, nested |
| orm-schema | src/Orm/Schema/ | tests/Orm/Schema | contracts, types |
| orm-execution | src/Orm/Execution/Korda.Orm.Execution.csproj and shared project-level inputs only; includes execution-core, batch, multiresult, rawsql | no duplicate aggregate test command | those four includes; actual pure managed ProjectReferences |
| orm-execution-core | Common files directly under src/Orm/Execution/, plus Execution/Compiled/ and Execution/Metadata/; exclude the exact aggregate project by its more-specific file owner | tests/Orm/Execution | contracts, types, language, render, schema |
| orm-batch | src/Orm/Execution/Batch/ | tests/Orm/Batch | execution-core, types, render; no multiresult/rawsql/aggregate reverse edge |
| orm-multiresult | src/Orm/Execution/MultipleResults/ | tests/Orm/MultipleResults | execution-core, batch; generated mapping API inputs |
| orm-rawsql | src/Orm/Execution/Raw/ | tests/Orm/RawSql | execution-core, multiresult, types; generated binder inputs are build/check dependencies only |
| orm-generator | src/Orm/Generation/ | tests/Orm/Generation | contracts/schema declarations as linked input; execution factory API; build-only dependency |
| orm-postgres-driver | src/Orm/Providers/PostgreSql/ | tests/Orm/Providers/PostgreSql | execution, schema, advanced-types, postgres-dialect |
| orm-sqlite-driver | src/Orm/Providers/Sqlite/ | tests/Orm/Providers/Sqlite | execution, schema, advanced-types, sqlite-dialect |
| orm-mysql-driver | src/Orm/Providers/MySql/ | tests/Orm/Providers/MySql | execution, schema, advanced-types, mysql-dialect, mariadb-dialect |
| orm-advanced-types | src/Orm/AdvancedTypes/ | tests/Orm/AdvancedTypes | contracts, types, language |
| orm-nested | src/Orm/Nested/ | tests/Orm/Nested | contracts, types, language, advanced-types; no runtime Execution/Rendering reference |
| orm-schema-tool | src/Orm/SchemaTool/ | tests/Orm/SchemaTool | schema, three drivers and shared neutral generation emitter |
| orm-parser | src/Orm/Parser/ | tests/Orm/Parser | language, render, schema; optional |
| orm-oracle | eng/orm-oracle/ | tests/Orm/Conformance | contracts; native conformance consumers also declare the modules actually used |
| orm-docs | samples/orm/ executable samples only | samples/orm/check.sh | actual package/source dependencies per sample |
| orm-docs-render-only | samples/orm/01-render-only/; more-specific source ownership | samples/orm/check.sh --case render-only | actual pure Core dependencies; no provider/service |
| orm-integration-{postgres,sqlite,mysql,mariadb} | test-only entries | tests/Orm/Integration/check.py --profile <profile-id> | only selected driver/dialect plus common language, generation, advanced/nested |
| orm-performance | benchmarks/Orm/ | explicit manual command in performance packet | integration inputs; no ordinary PR timing run |
| orm-compiler | src/Orm/Compiler/Korda.Orm.Compiler.csproj only | no duplicate aggregate test command | includes compiler-model, precompile-coverage, precompile-frontend, precompile-emit and precompile-host; actual pure ProjectReferences |
| orm-compiler-model | src/Orm/Compiler/Model/ | consumed by compiler component checks | contracts, types, schema |
| orm-precompile-protocol | src/Orm/Precompile.Build/Protocol/ | consumed by Build protocol checks | source-linked protocol only; no compiler/task dependency |
| orm-precompile-coverage | src/Orm/Compiler/Catalog/ and eng/orm/catalog/ | tests/Orm/Precompile/Coverage/ | compiler-model, language-expansion, four dialects, advanced-types, nested |
| orm-precompile-corpus-tests | test-only tests/Orm/Precompile/Corpus/ | Coverage validation plus all Verify/native Actions | precompile-coverage, precompile-build, precompile-verify |
| orm-precompile-frontend | src/Orm/Compiler/Analysis/, Lowering/ and Metadata/ | tests/Orm/Precompile/Frontend/ | compiler-model, precompile-coverage, types, query, expressions, dml, relational, schema, render |
| orm-precompile-emit | src/Orm/Compiler/Emission/ and Rewrite/ | tests/Orm/Precompile/Emission/ | compiler-model, precompile-frontend, types, render, execution, generator; generated public API inputs, not runtime compiler references |
| orm-precompile-host | src/Orm/Compiler/Program.cs, Hosting/, Inputs/ and IO/ | consumed by Build and Verify checks | precompile-protocol, precompile-frontend, precompile-emit, schema, generator's linked neutral emitter, four pure dialects |
| orm-precompile-build | src/Orm/Precompile.Build/ except more-specific Protocol/ | tests/Orm/Precompile/Build/ | precompile-protocol, compiler, schema, generator; host process dependency, not a task CLR reference |
| orm-precompile-verify | tests/Orm/Precompile/Conformance/, Native/Shared/, Native/Models/, Native/Schema/ and verify.py, all test-only | exact aggregate Actions below | precompile-build, precompile-emit, precompile-coverage, execution, advanced-types, nested; provider edges belong to family lane modules |
| orm-precompile-native-{sqlite,postgres,mysql} | test-only corresponding tests/Orm/Precompile/Native/{Sqlite,Postgres,MySql}/ | one profile Action; MySql directory selects both family Actions | precompile-verify and only its selected driver/dialect |

In the dependencies column, short names expand to `orm-<name>`. Literal managed
ProjectReferences are read from Git by the existing runner; add depends for linked,
conditional, generated or runtime-loaded inputs invisible to that analysis. Do not
invent a reverse Rendering edge on dialects or on Nested. Generator test projects
consume Execution, but runtime Execution does not depend on the generator.

Language's single project is an aggregate with includes. Source ownership of each
language directory stays at the leaf. A leaf edit reaches real assembly consumers
and package acceptance; it does not automatically run independent sibling test
suites just because they share a shipped DLL. Register shared project-level inputs
on the aggregate. Tests changing only a fixture select its owning check.

Compiler, Rendering and Execution aggregates follow the same rule. Execution
ships one assembly and its aggregate includes four nonoverlapping leaves. Register
the project as an exact-file owner and the common Execution files as exact-file
inputs plus the two core directories; do not let a recursive execution-core root
also own Batch, MultipleResults or Raw. No leaf depends on orm-execution, whose
includes already point to those leaves. MultiResult depends on Batch; Batch never
depends back on MultiResult. The partial BatchPlan result implementation lives in
MultipleResults/BatchPlan.Results.cs and is owned by orm-multiresult. Shared
Execution API edits reach real provider/generated consumers, while a Batch-only
test edit does not fan out unrelated Raw/core unit tests merely because all are in
one DLL. The aggregate's project edit reaches all four included checks.

Register the Foundation suite once under `orm-foundation-tests` with resources
`["dotnet","native"]`. Its test-only edges point to the components it compiles or
inspects. The semantic inputs include `orm-contracts`, `orm-language`,
`orm-compiler-model` and `orm-precompile-protocol`. Include the actual compiler,
build task and schema tool projects it builds and the Parser and Generators
projects restored for its dependency checks. Use their existing project graph for
transitive inputs. Direct changes to `tests/Orm/Contracts/` or the ORM registry
`eng/ci/modules/orm.json` also select this suite. Preserve the existing CI
self-tests on registry edits. For shared roots, verify the specific changed
build input or solution project membership against its actual consumers.
Preserve existing product impact edges. Keep the test module outside package
inputs and `orm-contracts` a source module with its BCL-only dependency direction.

The LanguageExpansion
task has separate language and renderer module leaves because a Language aggregate
must not depend back on Rendering. The compiler's shared Model and source-linked
Protocol each have one owner. A host process dependency belongs in selection
metadata but does not add a CLR reference from the lightweight task to Compiler.
Use the more-specific directory rule above; no unsupported exclude field is added.
Do not create a compiler/Build cycle by making the host depend on the task project
merely to obtain the shared protocol source.

The shared orm-mysql-driver source entry has two existing-runner Action records,
one for mysql-8.4/KORDA_TEST_MYSQL and one for mariadb-11.8/KORDA_TEST_MARIADB. Each
action invokes the packet's single-profile check.py and requests only its service.
Family-only fixtures live in separate MySql and MariaDb subdirectories under the
driver test root, owned by test-only orm-mysql-driver-tests and
orm-mariadb-driver-tests entries respectively. Their more-specific directory
prefixes win over the shared test root using the existing ownership rule; do not
add an unsupported exclude field. Keep common test sources on the shared module.
A shared source/common-test edit reaches both actions; a family fixture reaches
only its owning action. Use the existing registry source/test distinction and
Action resources, without a second dispatcher or a wrapper that silently runs both.

### Exact ordinary command arrays

| Module or selected Action lane | Exact command array |
| --- | --- |
| orm-foundation-tests | `["python3","tests/Orm/Contracts/verify.py"]` |
| orm-types | `["python3","tests/Orm/Types/verify.py"]` |
| orm-query | `["python3","tests/Orm/Query/verify.py"]` |
| orm-expressions | `["python3","tests/Orm/Expressions/verify.py"]` |
| orm-dml | `["python3","tests/Orm/Dml/verify.py"]` |
| orm-relational | `["python3","tests/Orm/Relational/verify.py"]` |
| orm-render | `["python3","tests/Orm/Rendering/verify.py"]` |
| orm-postgres-dialect | `["python3","tests/Orm/Dialects/PostgreSql/verify.py"]` |
| orm-sqlite-dialect | `["python3","tests/Orm/Dialects/Sqlite/verify.py"]` |
| orm-mysql-dialect | `["python3","tests/Orm/Dialects/MySql/verify.py"]` |
| orm-mariadb-dialect | `["python3","tests/Orm/Dialects/MariaDb/verify.py"]` |
| orm-execution-core | `["python3","tests/Orm/Execution/check.py","--mode","native"]` |
| orm-postgres-driver | `["python3","tests/Orm/Providers/PostgreSql/check.py","--mode","native","--connection-env","KORDA_TEST_POSTGRES"]` |
| orm-sqlite-driver | `["python3","tests/Orm/Providers/Sqlite/check.py","--mode","native"]` |
| orm-mysql-driver, MySQL Action; orm-mysql-driver-tests | `["python3","tests/Orm/Providers/MySql/check.py","--profile","mysql-8.4","--mode","native","--connection-env","KORDA_TEST_MYSQL"]` |
| orm-mysql-driver, MariaDB Action; orm-mariadb-driver-tests | `["python3","tests/Orm/Providers/MySql/check.py","--profile","mariadb-11.8","--mode","native","--connection-env","KORDA_TEST_MARIADB"]` |
| orm-schema | `["bash","tests/Orm/Schema/check.sh"]` |
| orm-generator | `["bash","tests/Orm/Generation/check.sh"]` |
| orm-schema-tool, offline | `["bash","tests/Orm/SchemaTool/check.sh","--offline"]` |
| orm-schema-tool, PostgreSQL acquisition | `["bash","tests/Orm/SchemaTool/check.sh","--provider","postgresql"]` |
| orm-schema-tool, SQLite acquisition | `["bash","tests/Orm/SchemaTool/check.sh","--provider","sqlite"]` |
| orm-schema-tool, MySQL acquisition | `["bash","tests/Orm/SchemaTool/check.sh","--provider","mysql"]` |
| orm-schema-tool, MariaDB acquisition | `["bash","tests/Orm/SchemaTool/check.sh","--provider","mariadb"]` |
| orm-docs, aggregate acceptance | `["bash","samples/orm/check.sh","--all"]`; resources dotnet, native, pg-tools, orm-postgres-server, orm-mysql-server, orm-mariadb-server |
| orm-docs-render-only, scoped source check | `["bash","samples/orm/check.sh","--case","render-only"]`; resources dotnet, native only |
| orm-oracle | `["python3","tests/Orm/Conformance/verify.py"]`; Java regeneration remains explicit |
| orm-advanced-types | `["python3","tests/Orm/AdvancedTypes/verify.py"]` |
| orm-nested | `["python3","tests/Orm/Nested/verify.py"]` |
| orm-parser | `["python3","tests/Orm/Parser/verify.py"]` |
| orm-integration-sqlite | `["python3","tests/Orm/Integration/check.py","--profile","sqlite","--mode","native","--cases","all"]` |
| orm-integration-postgres | `["python3","tests/Orm/Integration/check.py","--profile","postgres","--mode","native","--cases","all","--connection-env","KORDA_TEST_POSTGRES"]` |
| orm-integration-mysql | `["python3","tests/Orm/Integration/check.py","--profile","mysql","--mode","native","--cases","all","--connection-env","KORDA_TEST_MYSQL"]` |
| orm-integration-mariadb | `["python3","tests/Orm/Integration/check.py","--profile","mariadb","--mode","native","--cases","all","--connection-env","KORDA_TEST_MARIADB"]` |
| orm-performance, changed-harness correctness smoke only | `["python3","benchmarks/Orm/run.py","--profile","sqlite","--mode","smoke","--native","true","--workloads","W01","--output","artifacts/orm-perf-smoke"]` |

### Exact Batch, MultipleResults and Raw actions

Use the same recipes()/Action mechanism as existing provider lanes. These are
future product entrypoints owned by the three packets, not commands for the
current documentation repositories. A common source edit selects its local checks
and real registered downstream native consumers; each selected Action executes
once. Common Batch/MultiResult acceptance uses the no-provider native contract/
fault Action with deterministic services; it must not secretly require the Korda
SQLite driver, which itself accepts those leaves. An optional direct upstream
SQLite control in that check is not a Korda-driver acceptance claim. The two Raw
compile/contract actions have no server/native resource because they only compile
and inspect diagnostics; a separate native Action must publish **and execute**.
Packaged actions remain the owning exact-package consumer's responsibility and
long Raw performance runs remain explicit, not automatic ordinary-PR Actions.

| Action ID | Exact command array | Resources |
| --- | --- | --- |
| orm.batch.contracts.native | `["python3","tests/Orm/Batch/check.py","--mode","native"]` | dotnet, native |
| orm.batch.sqlite.native | `["python3","tests/Orm/Batch/check.py","--mode","native","--provider","sqlite"]` | dotnet, native |
| orm.batch.postgres.native | `["python3","tests/Orm/Batch/check.py","--mode","native","--provider","postgres"]` | dotnet, native, pg-tools, orm-postgres-server |
| orm.batch.mysql.native | `["python3","tests/Orm/Batch/check.py","--mode","native","--provider","mysql"]` | dotnet, native, orm-mysql-server |
| orm.batch.mariadb.native | `["python3","tests/Orm/Batch/check.py","--mode","native","--provider","mariadb"]` | dotnet, native, orm-mariadb-server |
| orm.multiresult.contracts.native | `["python3","tests/Orm/MultipleResults/check.py","--mode","native"]` | dotnet, native |
| orm.multiresult.sqlite.native | `["python3","tests/Orm/MultipleResults/check.py","--mode","native","--provider","sqlite"]` | dotnet, native |
| orm.multiresult.postgres.native | `["python3","tests/Orm/MultipleResults/check.py","--mode","native","--provider","postgres"]` | dotnet, native, pg-tools, orm-postgres-server |
| orm.multiresult.mysql.native | `["python3","tests/Orm/MultipleResults/check.py","--mode","native","--provider","mysql"]` | dotnet, native, orm-mysql-server |
| orm.multiresult.mariadb.native | `["python3","tests/Orm/MultipleResults/check.py","--mode","native","--provider","mariadb"]` | dotnet, native, orm-mariadb-server |
| orm.rawsql.contracts | `["bash","tests/Orm/RawSql/check.sh","--mode","contracts"]` | dotnet |
| orm.rawsql.generator | `["bash","tests/Orm/RawSql/check.sh","--mode","generator"]` | dotnet |
| orm.rawsql.sqlite.native | `["bash","tests/Orm/RawSql/check.sh","--mode","native","--provider","sqlite"]` | dotnet, native |
| orm.rawsql.postgres.native | `["bash","tests/Orm/RawSql/check.sh","--mode","native","--provider","postgresql"]` | dotnet, native, pg-tools, orm-postgres-server |
| orm.rawsql.mysql.native | `["bash","tests/Orm/RawSql/check.sh","--mode","native","--provider","mysql"]` | dotnet, native, orm-mysql-server |
| orm.rawsql.mariadb.native | `["bash","tests/Orm/RawSql/check.sh","--mode","native","--provider","mariadb"]` | dotnet, native, orm-mariadb-server |

The public provider argument spelling is packet-specific: Raw uses postgresql;
Batch/MultipleResults use postgres. Do not normalize the argv to a nonexistent
option. These Actions borrow the corresponding KORDA_TEST_* variable prepared by
the existing service context; SQLite owns only its disposable file/database.

Common test sources stay with their leaf. Register more-specific test-only modules
`orm-{batch,multiresult,rawsql}-native-{sqlite,postgres,mysql,mariadb}` for
`tests/Orm/{Batch,MultipleResults,RawSql}/Native/{Sqlite,Postgres,MySql,MariaDb}/`.
Each has only its one family Action and selected driver/dialect edge. MySql and
MariaDb are separate directories even though their driver assembly is shared.
These test-only modules also depend on their actual execution leaf, so a source
change reaches the relevant completed-provider/integration consumers without a
leaf→provider edge. The Batch and MultiResult source modules' own checks list
only their contracts.native Action; common test-only changes select that check.
Raw's own checks list contracts, generator and sqlite.native because its accepted
graph explicitly includes the SQLite driver. Its other provider modules remain
downstream composition checks. A family-only test change selects its one Action
without starting other services. The two Raw host actions
also consume the generator's Raw emitter input through an explicit semantic
check dependency; `Generation/Raw/` retains its generator source owner. Do not
turn that build-time check dependency into an Execution-to-analyzer CLR reference
or a generator/Execution aggregate includes cycle.

### Exact expansion and precompile checks

Use the existing recipes()/Action registration for modules requiring several
commands. Every row below names one Action or one ordinary module run array;
do not invent an unimplemented `--all` option for a component runner.

| Module / Action ID | Exact command array | Resources |
| --- | --- | --- |
| orm-language-expansion | `["python3","tests/Orm/LanguageExpansion/verify.py","--generated-api","--all-families"]` | dotnet |
| orm-render-expansion | `["python3","tests/Orm/LanguageExpansion/verify.py","--lowerings","--truth-tables"]` | dotnet |
| orm-language-expansion-tests | `["python3","tests/Orm/LanguageExpansion/verify.py"]` | dotnet |
| orm-precompile-coverage | `["python3","tests/Orm/Precompile/Coverage/verify.py"]` | dotnet |
| orm.precompile.frontend.binding | `["python3","tests/Orm/Precompile/Frontend/verify.py","--suite","binding"]` | dotnet |
| orm.precompile.frontend.evaluation | `["python3","tests/Orm/Precompile/Frontend/verify.py","--suite","evaluation"]` | dotnet |
| orm.precompile.frontend.semantics | `["python3","tests/Orm/Precompile/Frontend/verify.py","--suite","semantics"]` | dotnet |
| orm.precompile.frontend.coverage | `["python3","tests/Orm/Precompile/Frontend/verify.py","--suite","coverage"]` | dotnet |
| orm-precompile-emit | `["python3","tests/Orm/Precompile/Emission/verify.py","--all"]` | dotnet |
| orm.precompile.build.protocol | `["python3","tests/Orm/Precompile/Build/verify.py","--suite","protocol"]` | dotnet |
| orm.precompile.build.schema-staging | `["python3","tests/Orm/Precompile/Build/verify.py","--suite","schema-staging"]` | dotnet |
| orm.precompile.build.incremental | `["python3","tests/Orm/Precompile/Build/verify.py","--suite","incremental"]` | dotnet |
| orm.precompile.build.failures | `["python3","tests/Orm/Precompile/Build/verify.py","--suite","failures"]` | dotnet |
| orm.precompile.build.native | `["python3","tests/Orm/Precompile/Build/verify.py","--suite","native","--runtime","linux-x64"]` | dotnet, native |
| orm.precompile.verify.catalog | `["python3","tests/Orm/Precompile/verify.py","--lane","catalog","--profile","all","--native","false","--configuration","Release","--output","artifacts/precompile-catalog"]` | dotnet |
| orm.precompile.verify.semantics | `["python3","tests/Orm/Precompile/verify.py","--lane","semantics","--profile","sqlite","--native","true","--configuration","Release","--output","artifacts/precompile-semantics"]` | dotnet, native |
| orm.precompile.verify.build | `["python3","tests/Orm/Precompile/verify.py","--lane","build","--profile","sqlite","--native","true","--configuration","Release","--output","artifacts/precompile-build"]` | dotnet, native |
| orm.precompile.sqlite.native | `["python3","tests/Orm/Precompile/verify.py","--lane","native","--profile","sqlite","--native","true","--configuration","Release","--output","artifacts/precompile-sqlite"]` | dotnet, native |
| orm.precompile.postgres.native | `["python3","tests/Orm/Precompile/verify.py","--lane","native","--profile","postgres","--native","true","--configuration","Release","--connection-env","KORDA_TEST_POSTGRES","--output","artifacts/precompile-postgres"]` | dotnet, native, pg-tools, orm-postgres-server |
| orm.precompile.mysql.native | `["python3","tests/Orm/Precompile/verify.py","--lane","native","--profile","mysql","--native","true","--configuration","Release","--connection-env","KORDA_TEST_MYSQL","--output","artifacts/precompile-mysql"]` | dotnet, native, orm-mysql-server |
| orm.precompile.mariadb.native | `["python3","tests/Orm/Precompile/verify.py","--lane","native","--profile","mariadb","--native","true","--configuration","Release","--connection-env","KORDA_TEST_MARIADB","--output","artifacts/precompile-mariadb"]` | dotnet, native, orm-mariadb-server |

Frontend checks lists its four frontend Actions; Build lists its five Build
Actions. Common Verify sources/tests list all seven Verify/native Actions, which
the existing runner deduplicates. Profile-specific native directories select
only their applicable Action. MySql shared sources select MySQL and MariaDB;
more-specific Native/MySql/MySql/ and Native/MySql/MariaDb/ fixture owners select
one family, using the same test-prefix technique as the existing driver lanes.
The shared Verify harness does not add a dependency on every driver: each native
lane owns its actual driver edge. Thus a PostgreSQL driver source change selects
its precompile native Action, while a genuinely shared compiler/harness change
selects all applicable lanes. Task-level Verify acceptance still requires every
mandatory profile; fine-grained CI selection does not reduce that final gate.
The shared Corpus test owner runs the Coverage validation array and lists those
same Verify/native Actions: changing expected SQL/layout/results must exercise the
consumers that use the corpus, even though the path is a test-only input and the
runner correctly does not fan out every unrelated test change to product packages.
Keep host-only catalogue/source binding checks free of service/native resources.
Full catalogue completeness includes the entire mandatory jOOQ-derived signature,
renderer and profile denominator; a short smoke corpus cannot replace it.

The normal managed mapper generator keeps Roslyn 4.14 and its separate analyzer
load-context gate. The Compiler host keeps its private Roslyn 5.12 and exact pure
semantic closure. Register their distinct package/linked-source inputs so a host
upgrade does not silently upgrade the analyzer or install either into a runtime
application. Local SDK build/publish is the same precompile entry used by CI;
the workflow must not add a separate generation step or database discovery stage.

The orm-docs aggregate is the complete documentation acceptance command; it is
not replaced by render-only. Source-scoped sample entries use the exact manifest
case/profile and command `bash samples/orm/check.sh --case <caseId> --profile
<profileId>`, omitting --profile only for the manifest's profile-independent cases.
Register their more-specific sample project directories independently and give each
only its actual family service resource. Whole documentation acceptance and the
package recheck select --all and all three services; a local render-only/sample
source edit selects its scoped entry. Ordinary prose still selects no product run.

Generator links portable Schema Model/Format/Generation source; it does not
ProjectReference net11 SchemaModel. SchemaTool references net11 SchemaModel and
links the neutral emitter source subset, excluding analyzer/type-symbol frontend;
it does not reference the analyzer DLL containing duplicate schema type identities.
These linked-source inputs are explicit selection dependencies. They are not
runtime cycles or a requirement for product applications to load Roslyn.

## Exact ORM service lifecycle extension

The inspected runner does not already support MySQL/MariaDB service resources.
Catalog currently recognizes dotnet/native/pg-tools/pg-server and the existing
documentation/emulation resources; worker.postgres exports legacy URL variables,
not the three ADO.NET endpoint variables used by these packets. Implement this
narrow extension in the existing runner, without inventing another dispatcher or
changing the legacy native-provider service/package behavior.

| File | Exact change |
| --- | --- |
| `eng/ci/catalog.py` | Admit only the three new resource IDs below; extend Catalog.resources closure as specified |
| `eng/ci/modules/orm.py` | recipes() returns the new Action records and exact argv from the command table; use runner.Action/Command |
| `eng/ci/database_plan.py` | all_recipes() merges database.recipes() and orm.recipes(), rejects duplicate names, and is used by catalog_steps; do not add ORM families to legacy PROVIDERS |
| `eng/ci/impact.py` | Include indirect ORM consumers that have checks in the Action selection, and detect changed checks/api_checks/resources/depends in registry comparison as specified below |
| `eng/ci/worker.py` | check_index uses all_recipes; both module-check/module-pack and action-group branches enter orm_services alongside the existing legacy postgres context |
| `eng/ci/orm_services.py` | prepare CLI, verified tool/cache resolution and the one contextmanager specified below |
| `eng/ci/orm-services.lock.json` | The fixed archive identities/URLs/digests below, platform linux-x64, schema_version1 |
| `.github/workflows/build.yml` | Conditional prepare calls/cache inputs for the selected new resources; retain its existing worker invocation |
| `tests/Tooling/test_orm_services.py` | Resource selection, process/environment ownership and bounded startup/cleanup faults CI-22..30 below |

Use these exact resources, including their complete Action resource tuples:

| Family / profile | Service resource | Action resources | Endpoint variable |
| --- | --- | --- | --- |
| PostgreSQL / postgres-18 | orm-postgres-server | dotnet, native, pg-tools, orm-postgres-server | KORDA_TEST_POSTGRES |
| MySQL / mysql-8.4 | orm-mysql-server | dotnet, native, orm-mysql-server | KORDA_TEST_MYSQL |
| MariaDB / mariadb-11.8 | orm-mariadb-server | dotnet, native, orm-mariadb-server | KORDA_TEST_MARIADB |
| SQLite / sqlite-3.45 | none | dotnet, native | none; disposable file owned by its runner |

Catalog.resources adds pg-tools/native for orm-postgres-server and native for
either other service. Action tuples explicitly include the full closure because
database_plan's action-resource union does not call Catalog.resources. A selected
provider/integration/schema-acquisition/sample action has only its family's service
resource. Generic package checks request the actual services used by that package's
consumer manifest; they do not start all databases by default.

Existing service Action IDs are `orm.postgres.driver`, `orm.mysql.driver`,
`orm.mariadb.driver`, `orm.<family>.integration` and `orm.<family>.acquire`, with
family postgres/sqlite/mysql/mariadb as applicable. SQLite actions use no server
resource. Precompile native Action IDs use the exact table above and the same
per-family resource/endpoint lifecycle. The shared
orm-mysql-driver checks list names both driver actions; the family test-only entries
name exactly one. A family Action's run calls ctx.call with the command table's
argv and the already prepared endpoint environment. It does not start another
server or interpret a connection string. Other ordinary offline checks can keep
their module run array. The existing runner executes each selected Action once.

Do not lose consumer checks at the existing run/Action seam. make_plan already
uses `direct | consumers` for module run arrays but currently passes only direct
to plan_actions. Compute `action_direct = direct | {name for name in consumers
if name.startswith("orm-") and catalog.modules[name].get("checks")}` and pass
action_direct into that existing call. Keep the actual direct set unchanged for
run-step/API/test ownership decisions and leave legacy provider selection rules
unchanged. During classify's old/new registration comparison, include checks,
api_checks, resources and depends alongside run/integration/pack/consume/includes;
changing one selects the affected module's current checks. Reuse the current
previous/current dependency graphs for changed edges; do not invent a second
consumer traversal or require an unrelated provider's Action to run.

### Pinned tool preparation

PostgreSQL reuses `NW_POSTGRES_BIN` or
`artifacts/postgres-tools/install/bin`, populated by the existing pinned
eng/postgres-tools.sh. Its current PostgreSQL18.0 installation is inside the
postgres-18 contract; record that actual version and do not relabel it18.7 because
the research used18.7. Do not change the historical PostgreSQL tool build/cache.

For the other families, add `python3 eng/ci/orm_services.py prepare --family mysql`
and `... --family mariadb`. Workflow runs only the selected prepare commands.
Their fixed lock entries are:

| Archive ID / URL | Exact bytes | SHA-256 |
| --- | ---: | --- |
| mysql-8.4.11; `https://cdn.mysql.com/Downloads/MySQL-8.4/mysql-8.4.11-linux-glibc2.28-x86_64-minimal.tar.xz` | 79777440 | `383f54e124d5f325d67f0c6912a8f96814eedc761a17ea30112e52fa4cc6b143` |
| mariadb-11.8.10; `https://archive.mariadb.org/mariadb-11.8.10/bintar-linux-systemd-x86_64/mariadb-11.8.10-linux-systemd-x86_64.tar.gz` | 413068258 | `15ca40274597af84fa8f89f8248b37740c5a712c003df80b4c7b32a4486e2027` |
| libaio1_0.3.113-4; `https://deb.debian.org/debian/pool/main/liba/libaio/libaio1_0.3.113-4_amd64.deb` | 13360 | `d1476e4beab3d85f8a7d31de94c27472711ed3ef399ce70708e24b259426125b` |

These three URLs were independently checked for successful responses and exact
Content-Length matching these local research archives; the digests are from the
archives themselves. This is not a claim that original download logs were recovered.
Keep downloads/installations under artifacts/orm-service-tools, with separate
downloads/mysql-8.4.11, downloads/mariadb-11.8.10 and installed family directories.
Verify exact byte count and SHA-256 before extraction; reject path traversal or
archive links escaping the installation root. Cache only verified tools and their
lock/input fingerprint, never databases, endpoint values or initialization files.

The MySQL binary needs libaio.so.1. Reuse KORDA_ORM_LIBAIO_ARCHIVE or the exact
verified archive in the tool download cache, otherwise download only its locked
URL above. Verify its digest, then use dpkg-deb --extract into the private
artifacts/orm-service-tools/libaio-root. Use only that directory's libaio.so.1 via
the child process's LD_LIBRARY_PATH. Ubuntu24's differently named libaio1t64 is
not assumed ABI/SONAME-equivalent, and no guessed symlink or system installation
is permitted. An unavailable/invalid locked dependency is a configuration failure
before starting a server, not a passing skip or permission to select another ABI.

Prepare validates server/client --version against 8.4.11 or 11.8.10 and verifies
all required binaries exist. Local overrides are KORDA_ORM_MYSQL_HOME and
KORDA_ORM_MARIADB_HOME; validate them by the same version/dependency gates and
record the actual tool paths. The worker never discovers a system service or
silently substitutes another installed server. All owned services use the current
nonprivileged account; do not invoke sudo, systemctl or a machine-wide installer.

### Ownership, health and cleanup algorithm

Implement `@contextmanager orm_services(ctx, resources)` and enter it around the
existing worker action/module operation. It uses ExitStack and a fixed startup
order PostgreSQL, MySQL, MariaDB; reverse cleanup is automatic. For each requested
family, do exactly this:

1. If its KORDA_TEST_* endpoint is already supplied, treat it as borrowed: preserve
   its exact value, do not spawn/stop a process, delete data or change server modes.
   The selected runner's mandatory provider-profile preflight validates its actual
   version/modes/connection before creating the named disposable fixture. Never
   print the connection string or infer a production default endpoint.
2. Otherwise allocate a private TemporaryDirectory and an ephemeral loopback TCP
   port using bind(127.0.0.1,0). Keep the chosen family/data/log/PID paths solely
   inside that directory. A startup collision/error fails with cleanup; do not
   connect to an unrelated process occupying the port or retry arbitrary SQL.
3. PostgreSQL: initdb with `-D <data> -U korda_orm -A trust --no-locale
   --encoding=UTF8`, then launch its postgres binary with `-D <data> -h127.0.0.1
   -p<port> -c unix_socket_directories= -c max_connections=20
   -c shared_buffers=32MB -c standard_conforming_strings=on`. Health uses psql
   `--no-psqlrc -h127.0.0.1 -p<port> -Ukorda_orm -dpostgres -Atc
   "SELECT version()"`. Create only the owned database korda_orm after readiness.
4. MySQL: initialize the empty data directory with `mysqld --no-defaults
   --initialize-insecure --basedir=<home> --datadir=<data>`.
   MariaDB: use `scripts/mariadb-install-db --no-defaults --basedir=<home>
   --datadir=<data> --auth-root-authentication-method=normal --skip-test-db`.
   Initialization has a 120-second subprocess timeout. Start the respective server
   with --no-defaults, explicit basedir/datadir, bind-address=127.0.0.1, the selected
   port, `--socket=`, private pid/log/init-file paths, `--max-connections=20`,
   `--innodb-buffer-pool-size=64M`, `--performance-schema=OFF`, `--skip-name-resolve`,
   `--sql-mode=NO_BACKSLASH_ESCAPES,ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES`,
   `--default-time-zone=+00:00`, `--character-set-server=utf8mb4` and
   `--collation-server=utf8mb4_bin`. MySQL additionally uses `--mysqlx=0`.
5. The private init file creates database korda_orm with utf8mb4/utf8mb4_bin,
   user `'korda_orm'@'127.0.0.1'` with the fixed disposable password
   `korda_orm_fixture`, and grants that user ALL only on korda_orm.*. It is not a
   credential for any existing service. MySQL/Maria health uses the pinned client
   with --no-defaults, --protocol=TCP, loopback/port/user, --batch,
   --skip-column-names and `SELECT VERSION(),CURRENT_USER(),@@sql_mode,@@time_zone`.
   Supply the disposable password in child MYSQL_PWD, not command-line output.
   Verify exact owned-server version, required modes and +00:00 before yielding.
6. Start processes with subprocess.Popen, start_new_session=True, and stdout/stderr
   directed to the private family log. After launch, poll the SQL health command
   every 100 ms, with each health subprocess capped at 3 seconds and an absolute
   45-second readiness deadline. Detect early server exit immediately. Readiness
   requires a successful SQL response and expected server identity, not merely an
   open TCP port or a matching log substring.
7. Export these exact owned ADO.NET endpoint forms for the duration of the worker
   scope: PostgreSQL `Host=127.0.0.1;Port=<port>;Database=korda_orm;
   Username=korda_orm;SSL Mode=Disable;Pooling=false`; MySQL/Maria
   `Server=127.0.0.1;Port=<port>;Database=korda_orm;User ID=korda_orm;
   Password=korda_orm_fixture;SslMode=None;Pooling=false;AllowPublicKeyRetrieval=True;
   TreatTinyAsBoolean=false;GuidFormat=None;DateTimeKind=Unspecified;
   AllowZeroDateTime=false;ConvertZeroDateTime=false;IgnoreCommandTransaction=false;NoBackslashEscapes=true`.
   The semicolon-separated values are assembled without the visual line breaks.
   Save and restore prior environment values; do not set legacy NW_TEST_POSTGRES
   or KORDA_TEST_POSTGRES_URL as a side effect of an ORM service.
8. On normal completion, failed health, failed test, cancellation or exception,
   stop only PIDs/process groups created by this context: SIGTERM, wait 10 seconds,
   then SIGKILL and wait 5 seconds if necessary. Reap processes, close log handles,
   restore the exact environment and remove only the private temporary directory.
   A cleanup failure fails the job; if a primary test/startup exception exists,
   retain it and attach cleanup context instead of replacing it. Never kill a
   process solely by an executable name/port or remove a caller's data directory.

Keep setup SQL in this fixture context; provider adapters still never issue hidden
SET/DDL. Separate family checks may share one owned family instance within the
same worker scope, but their fixture runners reset only their owned schema/tables.
Do not cache initialized data or let a failed test make a later worker appear healthy.

Required CI fixtures extend the existing temporary-Git/process tests: CI-22 rejects
unknown resources/check names; CI-23 host-only/Markdown selection starts no service;
CI-24 each family-only change starts exactly its requested service; CI-25 borrowed
endpoint leaves process/data/environment ownership with the caller; CI-26 early
exit/failed health cleans up; CI-27 a failing selected command still restores and
stops owned services; CI-28 timeout escalates only an owned process group;
CI-29 wrong archive length/hash prevents extraction/execution; CI-30 merged Action
names/resources and family-specific prefix ownership select the exact argv above;
CI-31 a shared Execution source edit selects its indirect ORM driver/integration
checks while a family-only fixture still selects one family; CI-32 changed
checks/api_checks/resources/depends registrations select the current owning checks
with the new resource/edge closure even if no product source file changed.
Actual driver/integration acceptance subsequently exercises these contexts with
the real pinned servers; fake lifecycle tests alone are not database conformance.

## Package entries and resource routing

Foundation establishes the eight aggregate identities and their graph. CI verifies
package planning, feed validation and command dispatch with real temporary package
fixtures. The registry owner enables each product's package/pack/consume fields
with ORM-PACKAGE when its scripts, manifest and required product inputs exist.
Verify the resulting product route on that activation commit.

Create eight aggregate package entries named orm-package-core, execution, postgres,
sqlite, mysql, generator, schema-tool and precompile. Use the IDs and include lists in
ORM-PACKAGE. Pack/consume are the exact no-argument arrays invoking
eng/orm-package/pack.py and consume.py; they read the runner's NW variables rather
than requiring an incompatible extra positional package key.
Pack receives NW_PACKAGE/NW_VERSION/NW_FEED/NW_INPUTS,
produces exactly one matching nupkg and embeds korda/public.json with inputs.
Consume restores that exact candidate from NW_FEED into an isolated cache. The
first eight products share the accepted 0.4.0-contract cohort. Precompile's private
pure implementation and catalogue hashes must match the runtime packages. Each
provider now has three **real** ownedDependencies: matching Execution, Generators
and Precompile. The tool packages introduce no runtime payload, but their build
assets and package edges must be present in the exact restore closure. Host-only analyzer/tool
checks are declared; runnable AOT consumers execute the native binary.

Package README/license/description inputs use metadata, while API/signature/source
inputs use sources. Ordinary `docs/orm/**/*.md` keeps the existing documentation
classification with zero product builds. Sample code is explicitly different.
A provider test/source edit must not start unrelated database services. A genuinely
shared schema CLI input can select all its driver dependencies as actual consumers;
that is explained in the selection reason, not hidden as an accidental global gate.

### Owned NuGet dependency closure: required narrow runner extension

The inspected existing module_job/validate_public assumes one self-contained
package and rejects all nuspec dependencies. Its compatibility.validate_closure
already supports an exact owned-package DAG. Reuse that checker and extend only
the existing runner branch for registered package manifests; do not weaken old
provider policy or create another dispatcher.

1. Add optional `package_manifest` to catalog's allowed fields. It is one validated
   repository-relative `packaging/orm/<NuGetId>.json` path, required for the new
   orm-package-* entries. Identity/module must match their existing package entry.
2. The manifest fixes `ownedDependencies` as NuGet ID → `{module,version}` and
   `externalDependencies` as the exact allowed NuGet pins. Owned version is either
   literal `candidate` (resolved to NW_VERSION for the initial cohort) or one
   reviewed exact published version. Reject ranges, floating/latest, undeclared
   IDs and cycles. Later independent releases pin unchanged accepted dependencies
   explicitly; they do not force unrelated Core publication just to share a number.
   Provider nuspec entries resolve the three owned edges above to closed exact
   version ranges `[ACCEPTED_EXACT_VERSION]`. The Generators/Precompile edges have
   no include/exclude asset filter or PrivateAssets=all publication edge. Tool
   packages have no application lib/ref/runtime assets. Do not manufacture the
   tool edges only as consumerDependencies: ordinary provider-only applications
   require them in a fresh restore and through query-bearing libraries.
3. module_job.stage_owned_dependencies walks this DAG in topological order. Build
   an unpublished candidate through the existing pack command in its own isolated
   single-output feed, or obtain the declared exact published archive from verified
   package metadata/cache. Check each archive's identity/version/input fingerprint,
   unsigned entries, provenance and owned edges. Reuse verified builds where valid.
4. Stage only that owned closure in a separate read-only NW_DEPENDENCY_FEED and
   write NW_DEPENDENCY_MANIFEST with ID/version/module/source commit/input fingerprint/
   archive SHA256/owned dependencies. NW_FEED still contains exactly the target
   archive. Consumer NuGet.Config uses these two explicit feeds and the declared
   pinned external source; an isolated NUGET_PACKAGES prevents accidental fallback.
5. release.json keeps schema_version1 and records target plus the full owned
   closure in packages, with each real dependencies map and existing hash/entries
   fields. The target source is current HEAD; a verified previously published
   dependency retains its own source commit, never a fabricated current commit.
   Its declared fingerprint must match the accepted input required by the target.
6. Invoke existing compatibility.validate_closure on the entire closure. Add a
   package_manifest branch in validate_public which computes the expected closure,
   checks allowed external nuspec dependencies, exact target/dep feed membership
   and all hashes/provenance, then returns **only the target** for publication.
   The old product branch and its no-dependency rule remain unchanged.
7. Before publishing a target, verify every owned dependency is already published
   as the validated exact version. Initial cohort publication therefore follows
   dependency order; failure to publish Core prevents publishing dependent Execution.
   PR checks stage/consume candidates only and never publish. Normal verified
   product package transfer may use the existing CI mechanism; research artifacts
   are never introduced into it.

For native analyzer/compiler/tool consumers, apply ORM-PACKAGE's separately
declared consumerDependencies and consumerExternalDependencies. Extend the same
stage_owned_dependencies helper with explicit fixture roots and the fixed
consumer-fixtures manifest role; do not introduce another dispatcher or treat
those roots as nuspec edges. Expand only each fixture root's real owned closure,
not its own consumerDependencies. The helper writes NW_CONSUMER_FEED and
NW_CONSUMER_MANIFEST in this invocation's temporary consumer directory. The
target and its real dependency feeds retain their exact memberships. When a
Generators/Precompile consumer fixture's real provider closure reaches the tested
target, resolve it to that already validated exact ID/version/hash/input archive.
Do not rebuild the target, recurse into its fixture roots, copy it into the
consumer feed or report a cycle merely because the fixture needs its target.
Real owned dependency cycles still fail. Conflicting identity/version/hash/input
or provenance is a hard error before restore, not a reason to choose another
cache copy. One normalized ID/version appears exactly once in the manifest and
has one target/dependency/consumer feed discriminator.

The ordinary build consumes each dependency's buildTransitive imports once through
NuGet's generated imports. Provider props contribute only the fixed
KordaOrmProviderFamily metadata. They must not manually Import either shared tool
target, scan the global cache or load provider assemblies to discover profiles.
After all imports, common Precompile preparation validates family/catalogue/cohort
hashes and resolves the known private profile catalogue paths. The Generators
target runs after ResolvePackageAssets and before _GenerateCompileDependencyCache/
CoreCompile; it removes its equal existing analyzer item and adds the normalized
own DLL exactly once while preserving unrelated analyzers. Record the actual
import and host/analyzer invocation counts in the archive consumer. One provider
reference must enable default Auto and ordinary DTO/Raw binder generation, and
Off must retain mapper/binder/root generation. Multiple providers reuse the same
exact targets and must not cause duplicate imports or native runtime Roslyn assets.

The version-1 consumer manifest fields are schema_version, role, target, roots,
external_roots, contexts and packages, exactly as ORM-PACKAGE defines. The reviewed
consumerContexts distinguish application from dotnet-tool restore and give each
context its exact root IDs; compare each resolved closure independently and check
the complete required-context union. A multi-provider staging feed is not a
license to add unrelated drivers to each application. Package records add
only the explicit target/dependency/consumer feed discriminator to the existing
provenance/hash/real-edge fields. Validate the declared root sets, normalized ID
uniqueness, exact versions/hashes/inputs, contained relative archive paths and the
three-way set partition before constructing a consumer NuGet.Config. Only consume
receives this extra feed; validate_public, release metadata and publication retain
the target's real owned closure. Cleanup covers the invocation's fixture feed,
manifest and isolated cache on success/failure/cancellation, without deleting
borrowed target/dependency inputs. Candidate artifacts need actual validation,
not a prior ORM-PACKAGE accepted state; Verify and Docs remain independently
startable with real source/build assets or exact staged candidate archives.

Add fixtures CI-15 through CI-21: fresh-cache Execution and provider consumers with
candidate dependencies pass; missing/wrong-version/wrong-hash/undeclared dependency
fails; cyclic owned graph fails; published unchanged dependency retains its actual
provenance; legacy self-contained provider behavior remains unchanged. Verify the
final consumer's assets JSON resolves the exact owned closure and pinned external
versions, rather than only inspecting a successful restore exit code.

## Ordered implementation and exact routing fixtures

1. Register all new paths without changing existing ownership. check-index must
   reject unknown/ambiguous paths before installing compilers or starting services.
2. Add the managed project/include/dependency edges above. Use the current catalog
   model, not a hard-coded substring test in YAML or a duplicate package list.
3. Keep local module commands independently runnable from the repository root.
   Store reusable internal build outputs only in artifacts/modules/<module>/.
4. Add actual temporary Git repository fixtures with base/head commits, not mocked
   changed-path lists. Assert selected checks, packages and required resources.
5. Validate the following required cases before accepting the registry:

| Case | Expected selection |
| --- | --- |
| CI-01 Markdown-only docs/orm edit | Zero product compilation/database/performance checks |
| CI-02 PostgreSql driver test-only edit | PostgreSQL owning checks; no SQLite/MySQL/Maria service |
| CI-03 PostgreSql driver source edit | Driver and actual PostgreSQL/schema-tool consumers plus affected package; unrelated provider tests excluded |
| CI-04 Contracts source edit | All actual managed consumers and affected exact-package checks. Independently change a Compiler Model file, a Precompile Protocol file, shared SqlSemanticBuilder, and a Foundation fixture. Each selects the Foundation check exactly once. A combined diff also selects it once. The Foundation fixture alone selects no product packages, provider services or legacy product checks. |
| CI-05 Schema snapshot/emitter input | Generator/schema-tool and generated consumers through explicit edges |
| CI-06 Generator private dependency/version edit | Host-load, emitted native consumer and analyzer package closure |
| CI-07 Core package description/license edit | Metadata fingerprint/package checks; no unrelated API baseline rerun |
| CI-08 Rename driver source across modules | Both deleted and added ownership processed |
| CI-09 Delete referenced module/project | Surviving dependency validation fails clearly |
| CI-10 Multi-commit PR and merge-base diff | All relevant changes selected once, not only last commit |
| CI-11 Unknown path/ambiguous ownership/cycle | Planner fails before resource setup |
| CI-12 Language leaf versus aggregate project edit | Leaf consumers without sibling test fan-out; aggregate edit exercises included components |
| CI-13 MySQL lane versus Maria lane | Shared driver change reaches both; family-specific fixture selects only that family |
| CI-14 Benchmark-source edit | Build/correctness where applicable; long timing campaign remains explicit |

The third-round additions use the same temporary-Git test mechanism:

| Case | Expected selection or invariant |
| --- | --- |
| CI-33 Language/Catalog or Extended operation edit | Its generated API/corpus checks, actual renderer/compiler consumers and affected Core/Precompile package inputs; complete denominator remains enforced |
| CI-34 Compiler frontend/emission source edit | Owning component Actions, host/build/Verify consumers and Precompile archive checks; no ordinary-generator Roslyn version change |
| CI-35 Linked Protocol or neutral schema-emitter source edit | Both actual task/host consumers or generator/SchemaTool/host consumers respectively; no dependency cycle or copied divergent definition |
| CI-36 Precompile props/targets/private asset manifest edit | Packaged ordinary build/publish, schema staging, Require/Off transitions, lease/cleanup and closure checks |
| CI-37 Precompile MySql versus MariaDb-only fixture | Exactly the requested family Action/service; common MySql fixture reaches both, never PostgreSQL |
| CI-38 Pure compiler/catalogue fixture | No database service; native compiler only when the selected Action actually publishes a native consumer |
| CI-39 Precompile package description/license only | Metadata fingerprint/notice checks; no invented runtime dependency or full performance campaign |
| CI-40 Consumer profile/configuration-only input | Owning sample/package build checks invalidate compiler/native outputs; runtime mismatch is KORM-EXEC-001, build identity mismatch stays ORMPC022 |
| CI-41 All new task prose or Design/Plan evidence edit | Existing document CI only; no product, upstream source download, database, benchmark or research-artifact upload |
| CI-42 Compiler aggregate/project edit | Included compiler leaves and actual private package consumers selected; a leaf-only edit does not fan out unrelated sibling unit checks |
| CI-43 Eight-package initial cohort | Exact owned/private closures verified; target feed still contains one requested archive; no extra compiler micro-package or host asset enters app lib/runtime |
| CI-44 Final sample or compiler corpus fixture changes | Scoped fixed/finite/policy samples and actual corpus consumers run; aggregate documentation acceptance includes all eighteen required cases |
| CI-45 Valid Generators/Precompile fixture roots | Extra exact cohort packages stage only into NW_CONSUMER_FEED; consumers run, target feed/nuspec/release closure remain unchanged |
| CI-46 Duplicate or case-colliding fixture ID; self-root; unlisted root/archive | Fail before restore without altering target or dependency feeds |
| CI-47 Wrong fixture version/hash/input/provenance or conflict with real dependency | Fail before execution; no global-cache or same-version different-archive substitution |
| CI-48 Fixture dependency's own test roots point back to the target | Expand only real owned edges; no recursive test-root staging or artificial package cycle |
| CI-49 Consumer failure/cancel and final cohort-docs staging | Owned temporary inputs cleaned; verified borrowed archives preserved; all eight aggregate inputs checked, no fixture package published |

The fourth-round additions preserve those cases and add the following exact
ownership/closure/negative checks in the same temporary-Git fixture harness:

| Case | Expected selection or invariant |
| --- | --- |
| CI-50 Execution project versus core source | Exact aggregate csproj edit selects the four included leaves and real consumers; a common/Compiled/Metadata API edit selects core plus actual dependent leaves/provider checks; no source is owned twice |
| CI-51 Batch leaf source versus Batch test | Batch source reaches MultiResult and Raw's actual grid consumer plus affected Execution/provider archives; Batch-only unit test selects the no-provider contracts.native Action, without a hidden KordaSQLiteDriver prerequisite or unrelated core/Raw unit-suite fan-out |
| CI-52 MultipleResults partial source | BatchPlan.Results.cs belongs to orm-multiresult; it selects typed-grid/native consumers without creating a Batch→MultiResult or leaf→Execution-aggregate edge |
| CI-53 Raw runtime or Raw emitter source | Raw runtime reaches Raw/grid consumers; Generation/Raw emitter reaches ordinary generator and Raw generator/native acceptance. No runtime analyzer reference, duplicate emitter owner or artificial module cycle |
| CI-54 Each leaf's family-only native fixture | Exact one Action/argv and actual family service; SQLite starts no server, PostgreSQL requests pg-tools, MySQL and MariaDB remain distinct despite one shared driver |
| CI-55 Raw contracts/generator-only fixture | Dotnet-only compile/diagnostic checks; no native linker, database startup, package publication or timing campaign |
| CI-56 Provider-only fresh archive consumer | Execution+Generators+Precompile are real exact owned dependencies; Auto/profile/DTO/Raw generation works with one provider reference; pure Core remains BCL-only and standalone Execution remains usable |
| CI-57 Transitive imports and Off | Query-bearing library and multi-provider application each import shared targets/analyzer once; no MSB4011, duplicate host or generator version; Off retains static mappings/binders/roots and emits no rewritten SQL |
| CI-58 Tool fixture reaches its target through provider | Reuse the validated target archive and its real closure by exact identity/version/hash/input; no recursive fixture expansion, target rebuild, duplicate feed member or false cycle |
| CI-59 Fixture overlap conflict versus real cycle | Changed hash/version/input/provenance for a target overlap fails before restore; a real owned-edge cycle independently fails; neither is silently resolved by global cache |
| CI-60 Provider props/target/private catalogue edit | Owning exact archive and packaged ordinary-build consumers rerun; malformed family/cohort/catalogue rejects before host result application; no arbitrary cache/profile discovery |
| CI-61 Tool runtime leakage or filtered dependency edge | Missing transitive build asset, PrivateAssets/exclude policy that drops the required tool, or host/Roslyn DLL in runtime/CopyLocal/native link inputs fails the archive consumer |
| CI-62 Eighteen-sample documentation set | Per-case edits select exact scopes/resources; aggregate --all validates all eighteen ORM-DOCS cases and exact candidate archives; Markdown-only changes still select zero product checks |
| CI-63 New leaf rename/delete/registry edge change | Old/new ownership is evaluated once; deleted public/partial files and stale dependency/check IDs fail clearly before services; no fallback recursive core ownership |

Do not add product native/database checks to the current Plan/Design documentation
workflow. Do not commit raw proof source, copied upstream trees, logs, binaries,+nupkgs or fixture data directories as CI inputs. Maintained future product tests
and concise source-pinned evidence remain distinct from those scratch artifacts.

Run the existing commands unchanged:

```bash
python3 eng/ci/worker.py check-index
python3 -m unittest discover -s tests/Tooling -v
python3 eng/ci/impact.py origin/main --output artifacts/plan.json
python3 eng/ci/worker.py run artifacts/plan.json linux
```

Registry acceptance proves selection mechanics and a fixture native consumer, not
unimplemented product modules. Every later owner supplies its real run command;
Integration/Package exercise the completed graph. Keep workflow YAML limited to
checkout/tool setup/cache/runner invocation. Stop after integration of these
registered checks; this task grants no release upload or product migration.
