# ORM-INTEGRATION — compose and verify the selected mature runtime

Status: `planned_candidate`; product implementation is not authorized by this plan.

## Consumer archive

Use the [single public package boundary](ORM-PACKAGE.md#public-release-boundary).
Record the exact `Korda.Orm` archive and its input fingerprint for public
consumer evidence. The per-component fixtures and four provider profiles remain
independently verifiable. Final consumer examples use one Korda.Orm reference.

## Frozen decision and input contract

Compose the graph-pinned Design `implementation-spec.md`, `contracts.md` ORM-C01–C09 version0.4.0,
`mature-execution.md`, `generation-integration.md` and the accepted leaf modules.
The selected executor is Dapper.AOT's existing Command/RowFactory runtime. Do not
substitute a new single-result reader loop, reflection mapper, JDBC bridge or
scheduler. The C09 multiple-result loop is the precisely attributed adaptation,
with its own ownership/error tests in execution-batch-results, not a new engine.
The original Dapper.AOT controlled-bag route and direct providers are independent
controls. The integration task consumes the exact generated Korda adapters, not the
small research probe's permissive UserRows implementation.

Start after ORM-FOUNDATION supplies the frozen source signatures and fixture types.
The fixture runner and profile routing can be authored immediately against its test
doubles. Acceptance requires the real mandatory modules listed in the graph:
language/types, renderers and four dialect profiles, schema/schema-tool/generator, execution and
three provider leaves, Raw/Batch/MultipleResults, advanced/nested, oracle, CI and exact package outputs. Parser
remains optional. No provider waits for another provider's implementation to start.

## Files owned by this task

| Path | Required implementation |
| --- | --- |
| `tests/Orm/Integration/Korda.Orm.Integration.csproj` | Executable net11.0 consumer with conditional references for exactly the requested provider; Native AOT publish enabled by the native command |
| `tests/Orm/Integration/Program.cs` | Parse `--profile`, `--cases`, `--connection-env`; dispatch the selected profile; nonzero exit on any failed required case |
| `tests/Orm/Integration/Fixture.cs` | Create/reset only the named disposable fixture; construct independent expected rows without querying through Korda |
| `tests/Orm/Integration/QueryCases.cs` | INT-Q01–Q12 below through the real Fluent/render/bind/generated/execution pipeline |
| `tests/Orm/Integration/LifetimeCases.cs` | INT-L01–L10 below; state/disposal/cancellation assertions |
| `tests/Orm/Integration/MutationCases.cs` | INT-D01–D04 through actual mutation render/bind/Execute/returning paths |
| `tests/Orm/Integration/AdvancedCases.cs` | INT-A01–A07, with exact provider applicability and negative cells |
| `tests/Orm/Integration/PackageCases.cs` | Independently restored consumer checks and managed/native dependency closure |
| `tests/Orm/Integration/check.py` | Local/CI entry; select a profile, publish once, run the exact produced binary, summarize assertions and fail closed |
| `tests/Orm/Integration/README.md` | Maintained commands, expected fixture results and supported test environment; no raw samples/log archive |

The CI owner registers these paths and real dependencies in the shared module
registry. This task submits the exact registration change to that owner; it does
not edit shared workflow/registry files concurrently. Leaf implementation defects
return to the owning task. Do not modify historical product tests or old engines.

## Exact common fixture

Use a separately created disposable database (or SQLite file). Never infer a
permission to drop arbitrary tables in a user database. Within that fixture create:

```sql
CREATE TABLE departments(id BIGINT PRIMARY KEY, name VARCHAR(100) NOT NULL);
CREATE TABLE users(
  id BIGINT PRIMARY KEY, name VARCHAR(100) NOT NULL, age BIGINT NULL,
  active BIGINT NOT NULL, department_id BIGINT NULL
);
INSERT INTO departments VALUES (1,'Engineering'),(2,'Operations');
INSERT INTO users VALUES
  (1,'Alice',32,1,1),(2,'Bob',18,1,1),(3,'Carol',NULL,0,2),
  (4,'Dana',44,1,2),(5,'Eve',18,1,NULL);
```

Generate the table model from its offline schema input. Define known result types
User `(long Id, string Name, long? Age)`, JoinedUser `(long Id, string Name, string?
Department)`, and DepartmentTotal `(string Department, long Total, long? MaxAge)`.
Use automatic unannotated result discovery and final-consumer registrar roots from implementation-spec;
do not write a test-only reflection mapper or bypass the generated factory.

Build a query from typed users.Id/Name/Age/Active fields. All projection labels and
physical parameter placeholders must come from the real renderer. Compare SQL and
layout with ORM-ORACLE, then compare each returned cell with a separately authored
direct-provider command using identical SQL, parameter types/values and transaction.
Never call the Korda binder to prepare the control command.

## Query cases and exact expectations

| ID | Input | Required result |
| --- | --- | --- |
| INT-Q01 | No WHERE, zero arguments; order by id | IDs 1,2,3,4,5; Carol.Age is null |
| INT-Q02 | Active=1; optionally Age>=20; optionally Name=Alice | No options: 1,2,4,5; age only: 1,4; name only or both: 1; bind exactly 1/2/2/3 entries |
| INT-Q03 | Reuse one Id slot in `Id>=p AND Id=p`, p=2 | ID 2; two physical occurrences in textual order; PG uses $1/$2 with empty names, others @p0/@p1 |
| INT-Q04 | Two distinct slots both labelled `id`, values 1/2, joined with OR | IDs 1,2; slots remain distinct and no dictionary overwrite occurs |
| INT-Q05 | `Age = typed-null` and separate `Age IS NULL` | First empty; second ID 3; no rewrite of equality into IS NULL |
| INT-Q06 | Id IN [], [2], [1,3,5] | Empty, ID 2, IDs 1,3,5; binding rejects an invocation arity different from the rendered template |
| INT-Q07 | Name parameter `Alice' OR 1=1 --` | No rows; parameter content absent from SQL and default diagnostics |
| INT-Q08 | LEFT JOIN departments into JoinedUser | Five rows; Eve.Department=null; Alice.Department=Engineering |
| INT-Q09 | Inner join/group by department, COUNT and MAX(age) | Engineering=(2,32), Operations=(2,44) |
| INT-Q10 | Distinct valid WHERE shapes to User; same shape to another known projection | Correct rows for both mappings; each uses its generated factory |
| INT-Q11 | Required slot missing, conflicting logical type, wrong provider/profile; separate unused-superset case | BIND-001/BIND-002/EXEC-001 before command creation; unused captured/explicit slots remain allowed and produce no DbParameter |
| INT-Q12 | Nonempty result with wrong width/order/alias/type/required NULL; empty result | Strict generated mapping fails before producing a wrong row; empty result returns empty and does not promise runtime schema-drift detection; direct-reader oracle checks its schema |

For INT-Q12 induce schema differences through the public SqlTemplates.Declare<T>
caller-declared SQL boundary with explicit result metadata. Do not corrupt a supposedly immutable rendered template. Required NULL
is a row-conversion failure; nullability metadata alone is not a substitute for
checking actual cells.

## Lifetime and failure cases

| ID | Procedure | Required observation |
| --- | --- | --- |
| INT-L01 | Execute with already-open borrowed connection | Connection remains open; command/reader disposed once |
| INT-L02 | Execute with initially closed borrowed connection | Runtime opens it and restores closed state; connection object itself is not disposed |
| INT-L03 | Execute via owned data-source connection | Reader/command disposed after buffered completion; connection stays owned by the session until its DisposeAsync, then is disposed |
| INT-L04 | Stream all rows, then repeat with `break` after row 1 | Full stream gives 1–5; early exit gives 1; resources released and a subsequent query succeeds |
| INT-L05 | Dispose before first MoveNext, duplicate enumeration, overlapping MoveNext, repeated BoundCommand | No command for the first; EXEC-004/005/006 for the corresponding invalid reuse; pre-cancel does not consume the command; no hidden Task.Run |
| INT-L06 | Pass a pre-cancelled token | No provider command sent; OperationCanceledException carries the caller token |
| INT-L07 | Network query waits 10 seconds; cancel after 250ms | Cancellation observed within the five-second test bound, then same connection can execute SELECT 1; never apply this promise to SQLite native interruption |
| INT-L08 | Set explicit command timeout 1 second without caller cancellation | Provider timeout evidence retained and distinguishable from caller cancellation; subsequent usable connection or explicit broken state recorded |
| INT-L09 | Insert id=6 inside explicit transaction; read within it; rollback; then update Alice age=33 and commit | Six rows only before rollback; five afterward; committed age becomes 33; reset fixture before unrelated comparisons |
| INT-L10 | Inject CreateParameter/bind, ExecuteReader, Tokenize, Read and Dispose failures | Every acquired resource has an accountable owner; initialization catch disposes its local command; binding+Dispose double fault retains the binding failure with KordaCleanupException; post-handoff dual-fault behavior is recorded without claiming the initialization patch covers it; no retry after ambiguous commit |

INT-L02 uses the low-level OrmSession.Borrow with already verified immutable
provider services and a connection subsequently closed by the test. The public
provider BorrowAsync convenience intentionally requires an open connection to
verify its profile. This distinguishes mature operation state restoration from
network/profile acquisition.

For PostgreSQL INT-L07/L08 use `SELECT CAST(1 AS BIGINT) FROM pg_sleep(10)`.
For MySQL/MariaDB use `SELECT id FROM users WHERE SLEEP(10)=0 ORDER BY id`.
Do not use a standalone MySQL SLEEP expression as an error oracle: its documented
interrupt result may be 1 without an error. SQLite tests pre-cancel, explicit
between-read boundaries and busy timeout separately; they do not manufacture
in-flight interruption with a worker pool.

INT-L10's deterministic fakes count creation/disposal and ensure failure occurs at
the requested phase. A finalizer or connection-wide implicit cleanup does not count
as exactly-once explicit command ownership. Commit-failure injection classifies an
unknown outcome without asserting a real server committed or rolled back.

## Mutation composition

Add INT-D01–D04 in `MutationCases.cs`. D01 inserts ID6 through Mutation.Execute,
checks affected count1 and a direct SELECT, then rolls back the caller transaction.
D02 updates Alice age33 through ExecuteAsync, checks affected count under the
profile's declared driver setting and commits explicitly. D03 executes supported
INSERT/DELETE RETURNING as ReturningMutation<User> with the ordinary generated
query mapper; unsupported MySQL/SQLite contexts fail the dialect diagnostic before
command creation. D04 reuses a BoundMutation and gets EXEC-006; a new template Bind
works. No lane appends an implicit generated-key query or auto-retries an unknown
commit outcome.

## Advanced and nested cases

| ID | Profile | Required live test |
| --- | --- | --- |
| INT-A01 | PostgreSQL | `SqlArray<int>` [2,4,8], JsonbText containing n=17 and O'Reilly, and SqlRange<int> [1,5); closed provider conversions and neutral typed results; non-1 PG lower bounds normalize to sequence order |
| INT-A02 | MySQL and MariaDB separately | Explicit JSON parameter; JSON_EXTRACT/JSON_UNQUOTE yields number 17 and unchanged text; profile-specific JSON storage semantics remain recorded |
| INT-A03 | All four | Department with Nested.Collect returning ImmutableArray<User> through positional row-array JSON and generated readers; Engineering is Alice/Bob in declared total order, retaining duplicates |
| INT-A04 | All declared JSON profiles | Distinguish SQL NULL, JSON null, empty object and empty child collection; test missing/extra JSON cells, wrong row arity and invalid scalar token type |
| INT-A05 | Profile applicability matrix | Every declared advanced codec's boundary values and round trip; unsupported array/range/composite/storage cells fail explicitly before send |
| INT-A06 | Native consumer | Known JsonCodec<T> uses supplied JsonTypeInfo<T>; nested uses generated typed cell readers; Dapper factories/provider codec closures are rooted; reflection JSON and dynamic IL are absent |
| INT-A07 | All four | Optional nested presence0 returns None without reading required child cells; present all-null nullable payload remains Some; presence1 required NULL fails; physical/logical degree and collection-width distinction are enforced |

The research's nested smoke case proves known-type transport/decoding feasibility,
not all INT-A03–A07 semantics. This task must run the stronger production corpus.

## Local commands and CI routing

`check.py` has this fixed CLI contract:

```sh
python3 tests/Orm/Integration/check.py --profile sqlite --mode native --cases all
python3 tests/Orm/Integration/check.py --profile postgres --mode native --cases all --connection-env KORDA_TEST_POSTGRES
python3 tests/Orm/Integration/check.py --profile mysql --mode native --cases all --connection-env KORDA_TEST_MYSQL
python3 tests/Orm/Integration/check.py --profile mariadb --mode native --cases all --connection-env KORDA_TEST_MARIADB
```

The runner first executes its fixture preflight, then uses `dotnet publish -c Release
-r linux-x64 -p:PublishAot=true -p:TreatWarningsAsErrors=true` for the selected
consumer, executes that exact native file, and verifies RuntimeFeature.IsDynamicCodeSupported
is false. Generator/fallback diagnostic policy is part of the consumer project.
Use the configured local package feed for package acceptance; do not fall back to
an older installed package if the exact candidate package is absent.

CI module IDs are `orm-integration-sqlite`, `orm-integration-postgres`,
`orm-integration-mysql`, and `orm-integration-mariadb`. Each depends on actual common
source modules and its provider/profile only. An isolated provider change selects
its integration leaf, while a shared contract/runtime/generator change selects all
actual consumers. Local commands remain usable without GitHub. Long benchmarks and
raw experiment archives are excluded from routine integration and document CI.

## Acceptance and stop

Deliver per-profile case IDs with actual results, exact native/package/server inputs,
remaining unsupported cells and a source-pinned candidate for ORM-PERFORMANCE and
ORM-ACCEPTANCE. Inspect generated code, required fallback diagnostics and package
closure. A zero exit from an empty case selection is an error. Final acceptance
requires all four mandatory profiles and the declared advanced/nested corpus;
PostgreSQL/SQLite being the first validation wave grants no partial-release waiver.

Stop after the reviewed integration scope. Do not publish, cut over, merge or delete
historical code. Any failed mandatory case returns to its actual owner and remains
failed until its real implementation passes.


## Third-round compiled/public product integration

Final acceptance additionally requires ORM-LANGUAGE-EXPANSION,
ORM-PRECOMPILE-COVERAGE, ORM-PRECOMPILE-BUILD and ORM-PRECOMPILE-VERIFY. Compose
actual public packages and the normal compiler/mapping pipeline, not handwritten
stand-ins for generated code. Keep the existing runtime lanes and add the same
fixed query/DML/DDL families in Require-mode compiled lanes for every profile.

For each supported case compare exact SQL/occurrence/result metadata, independent
expected rows and the direct-provider control. Fixed, finite and intentional
RuntimeDynamic sites have separate expected manifest classifications. AST/render/
layout-discovery counters are faulted for compiled hot calls; cold static schema
metadata is counted separately. A fallback cannot satisfy a compiled case.

Add INT-PC01 fixed public query+DTO; PC02 four bounded optional predicate shapes;
PC03 CTE source-order versus physical-parameter order; PC04 expanded family cases
from the complete catalog; PC05 custom type/snapshot/codec and final-consumer roots;
PC06 sync/async/stream/nonquery/DDL; PC07 normal archived NuGet local build/publish;
PC08 same-obj Off→On→Off mode invalidation and real binary behavior; PC09 diagnostic
and explicit runtime opt-out manifests; PC10 no runtime Roslyn/EF/build-host assets.
The exact broad semantic/source-order/lifetime fixture inventory is owned by
ORM-PRECOMPILE-VERIFY and consumed here without duplicating another test protocol.


## Fourth-round ordinary consumers and composed execution

The new acceptance inputs are ORM-RAWSQL, ORM-BATCH and ORM-MULTIRESULT in addition
to the existing graph. Add AutoCases.cs, RawCases.cs, BatchCases.cs,
MultipleResultCases.cs and ConvenienceCases.cs in this task's existing directory.
Use actual source/product packages and the final generated shared interfaces. The
bounded research probes are neither test doubles for a missing product nor proof
that final public declarations already compile. Keep all earlier cases and the
complete SQL corpus; no fourth-round feature replaces their gates.

### Automatic compilation and mapping

| ID | Required public scenario | Exact outcome |
| --- | --- | --- |
| INT-AUTO01 | Application references only one provider; unannotated local and external record/init/struct DTOs | Ordinary build/native publish/run succeeds; Auto and normal SG activate once; no direct tool/config/Interceptor/attribute requirement |
| INT-AUTO02 | Same obj/bin Auto→Off→Auto, unchanged source and fixed/finite/dynamic sites | Actual result and classification/counters switch correctly; all three native executables run; no stale generated source and original files unchanged |
| INT-AUTO03 | Captures and a side-effecting later Session expression, actual valid profile not in candidate set | Frozen replay builds the shared AST once, snapshots/getters/selectors once, preserves throw order and original bind boundary; exact hit builds no AST |
| INT-AUTO04 | Deliberately removed known binding versus ambiguous binding and corrupt emitted C# | Auto missing binding runs original source with manifest while completeness check fails; Require fails; ambiguity/corrupt output fail Auto |
| INT-AUTO05 | Two provider packages and a transitive query-bearing library | Exact candidate union/deduplication, one tool/analyzer import, per-project transformation, producer/raw registrar roots and no runtime tool DLL |
| INT-AUTO06 | No optimization candidate, unknown helper, dynamic cardinality or explicit Off | Legal static runtime path remains AOT-compatible; invalid actual SQL/profile still fails; no catch-and-retry of a failed execution |

### Natural Raw SQL

| ID | Required public scenario | Exact outcome |
| --- | --- | --- |
| INT-RAW01 | Runtime text `SELECT id AS Id,name AS Name,age AS Age FROM users WHERE age>=@age ORDER BY id`, anonymous age=20L | User IDs1/4 with correct values; generated getter once and no user mapping/parameter interface |
| INT-RAW02 | Reorder aliases/name case, then missing/duplicate/ambiguous columns and required NULL | Valid Raw name mapping succeeds; invalid rowful schema/NULL fails its exact code; declared Fluent ordered checks remain strict |
| INT-RAW03 | External record/struct/init class, closed generic result and arguments in a library | Native direct constructors/typed reads work; referenced registrar is rooted; no library-initializer-only assumption |
| INT-RAW04 | Explicit typed NULL, repeated names, unused fields, quoted/comment/literal parameter-looking text and injection-shaped value | Correct provider semantics and unchanged SQL text; values remain parameters, no regex name/statement/list rewriting |
| INT-RAW05 | PG typed array ANY/ALL including empty/null and explicit contiguous $1 bag; other provider unsupported array/unnamed bag cells | Exact PG semantics and provider types; unsupported cells fail before command creation, never IEnumerable→IN rewriting |
| INT-RAW06 | Erased unknown object, unsupported carrier, throwing getter and dynamic-column result | Exact generator/runtime diagnosis before send; known typed bag/DynamicRecord alternatives work without reflection |
| INT-RAW07 | Sync/async/stream, pre-cancel, early break, schema/conversion/provider error then next query | Actual common session/command state and cleanup; no independent Raw executor or hidden retry |

### Batch and multiple results

| ID | Required public scenario | Exact outcome |
| --- | --- | --- |
| INT-BAT01 | Mixed bound Fluent update plus Raw UPDATE in one plan, independent same-named parameters | Two intended rows change; inputs stay isolated; actual ProviderBatch/Sequential and count availability reported |
| INT-BAT02 | SQLite Auto and NativeRequired; each network provider native and explicit Sequential | SQLite Auto runs ordered sequential commands; NativeRequired fails before creation; network lane actually uses its DbBatch API |
| INT-BAT03 | Existing caller transaction, explicit None conflict, owned Atomic success/failure | Existing remains borrowed and caller rollback restores fixture; None conflict fails; Atomic commits only on success and reports rollback/unknown accurately |
| INT-BAT04 | Invalid final entry, duplicate entry, cross-plan claim race, reused original after AsCommand | No dispatch before full preflight/admission; consumed-prefix/fresh-suffix ownership follows C09; originals cannot execute after transfer |
| INT-BAT05 | Closed/open borrowed connection, explicit/default/zero/conflicting timeout, cancellation and partial server failure | Exact restoration, capability and timeout rules; no false count/rollback or automatic replay |
| INT-BAT06 | Empty plan and ExecuteMany versus multi-row INSERT/native batch | Empty opens nothing after argument/session/cancel checks; distinct operation/transport semantics stay visible |
| INT-GRID01 | Single Raw text returns User then DepartmentTotal then long count | Three differently typed rowsets map in order; untyped requested-T binding happens at Read, with abort on failure; result index advances once and one lease owns resources |
| INT-GRID02 | Two/three-result convenience with exact, missing, extra and empty rowsets | Known tuple types prebind before dispatch; exact arity required and no tuple escapes before successful Complete; empty rowsets preserve no-Tokenize boundary |
| INT-GRID03 | Multiple declared Fluent rowsets, intervening nonquery statuses | Strict per-result contracts align after zero-field statuses; actual reader order is not assumed equal to command index |
| INT-GRID04 | Unknown-arity Raw plus strict declared Fluent rowset | GRID-BOUNDARY before send; all-Raw or explicit declared-result alternative works without weakening Fluent mapping |
| INT-GRID05 | Row-stream partial exit followed by next result; grid early Dispose | Row stream advances once and next result remains usable; grid cleanup releases lease and withholds outputs; SQLite unread-statement effects are explicitly observed |
| INT-GRID06 | Read/NextResult/Dispose/connection-close failures, including simultaneous faults | Preserve primary exception in owned lease, record secondary failures, dispose every owned resource once and keep borrowed resources untouched |
| INT-GRID07 | Async Read/Skip/Stream/Complete, precancel/timeout and overlapping calls | Async provider navigation/disposal where supported; no sync-finally hidden path, parallel reader or duplicate enumeration |
| INT-GRID08 | Provider-native batch result reader on PG/MySQL/Maria; SQLite text/sequential | Actual provider route/SQL/results verified, not only a fake or the earlier rejected WrappedDbDataReader candidate |

INT-BAT03 uses transactional DML. It does not claim to make MySQL implicit-commit
DDL or arbitrary procedure bodies transactional. Known nontransactional Fluent
statements are rejected in Atomic; Raw author-controlled SQL retains the provider
boundary. Do not claim confirmed rollback after an uncertain server outcome.
MySqlConnector per-command batch RecordsAffected is unknown, not zero. Preserve
provider total counts and explicit unavailable sentinels separately.

### Conveniences and output completion

| ID | Required public scenario | Exact outcome |
| --- | --- | --- |
| INT-CONV01 | First/FirstOrDefault/Single/SingleOrDefault sync/async over 0/1/2 rows | Required/optional/cardinality policies match C09; nonnullable value default is not Nullable<T> |
| INT-CONV02 | ExecuteScalar with no row, required/nullable SQL NULL and overflow | No row is declared default(T); required NULL and conversion overflow remain errors; extra rows/columns ignored by the scalar contract only |
| INT-CONV03 | Typed returned row using each supported explicit RETURNING route | Correct actual result, unsupported capability before send; provider-specific key/follow-up SELECT extensions remain outside this candidate and are never implicit |
| INT-CONV04 | Supported procedure OUT/INOUT slots; PostgreSQL CALL result-row policy; SQLite rejection | Typed input snapshot once; outputs visible only after successful Complete/nonquery completion, cleanup and owned commit; unsupported direction/provider before send |
| INT-CONV05 | Early grid disposal, mapping/cleanup/commit failure and output-slot reuse/race | Destination remains unavailable on failure; exact single claim/publication and no user-object mutation or Reset |

Run the same existing `check.py --profile ... --mode native --cases all` commands;
`all` now includes these cases and their expected unsupported cells. Extend its
closed case selector with `auto`, `raw`, `batch`, `grid`, and `conveniences` for
scoped local work. A selected network profile requests only that provider's
service; deterministic fault suites use no database. Every required public case
runs from the emitted native executable, with dynamic code false, and exact
archives are restored into isolated caches. No skipped service, empty selection,
old probe or declaration-only build counts as a product pass.
