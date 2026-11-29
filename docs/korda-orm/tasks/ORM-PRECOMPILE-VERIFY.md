# ORM-PRECOMPILE-VERIFY — full language, C# semantics and native execution proof

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Verify the graph-pinned Design 0.3 contracts ORM-C07/ORM-C08 and the complete
`precompile-coverage.md` denominator through ordinary consumer source, automatic
local builds and actual native database execution. Read `compile-time-design.md`,
`compile-time-sources.md`, `compile-time-validation.md`, the existing execution
lifetime/strict-mapping contracts and the three compiler implementation packets.
The Linux research probe is evidence that the selected mechanism works; it is not
the accepted product or the maximum language scope.

Start after `ORM-FOUNDATION`; create fixtures, structural failure checks and
protocol-valid test hosts without waiting for the complete compiler. Acceptance
requires `ORM-PRECOMPILE-BUILD`, `ORM-PRECOMPILE-EMIT`,
`ORM-PRECOMPILE-COVERAGE`, `ORM-POSTGRES-DRIVER`, `ORM-SQLITE-DRIVER`,
`ORM-MYSQL-DRIVER`, `ORM-NESTED` and `ORM-ADVANCED-TYPES`. Integration consumes
this task's result. Performance campaigns are separate, so correctness does not
wait for a timing budget or form an Integration/Performance dependency cycle.

This task does not require ORM-PACKAGE to have been accepted. Component/native
verification uses the actual public implementations through ProjectReferences
and Build's real props/task/host assets, or exact cohort candidate archives that
need not yet have aggregate package acceptance. Record that input mode and its
source/artifact hashes. Protocol fixtures support early development but cannot
pass final behavioral cases in place of the real implementation. ORM-PACKAGE and
Integration subsequently rerun this same harness against the final exact nupkgs
in isolated caches, establishing archive fidelity without a reverse dependency.

## File ownership and fixture interfaces

Own `tests/Orm/Precompile/Conformance/`, `tests/Orm/Precompile/Native/` and
`tests/Orm/Precompile/verify.py`. Frontend/Emit/Build owners retain their unit and
component tests; reuse their fixture utilities instead of copying compiler code.
The conformance harness calls the real public product APIs in the input mode above.
It must not substitute a fake API, miniature renderer, direct driver call or
handwritten factory for a measured public compiled endpoint.

| Path | Required content |
| --- | --- |
| `Conformance/CatalogCases.cs` | Load the reviewed operation/profile/case inventory; dispatch every required fixture and reject missing/duplicate IDs |
| `Conformance/SqlParity.cs` | Compare canonical SQL, physical layout, result shape, type/conversion provenance and profile fingerprints |
| `Conformance/EvaluationTrace.cs` | Append-only event records, per-occurrence counts, thrown-object identity and synchronous/async completion observation |
| `Conformance/GeneratedCodeChecks.cs` | Rebind generated consumers and inspect their symbol/call graph for forbidden runtime query work |
| `Conformance/TypeIdentityVectors.cs` | Runtime Type adapter versus Roslyn metadata adapter golden vectors, including user types and forwarding |
| `Conformance/CaptureCases.cs` | Shared ParameterCapture/token/snapshot/null/facet/duplicate-occurrence tests |
| `Conformance/SourceContextCases.cs` | Named/default arguments, overloads, generics, checked, nullable, caller attributes, await and refused contexts |
| `Conformance/BuildConsumerCases.cs` | Invoke Build's real targets/task/host from the staged asset layout or exact candidate archive; preserve original hashes and verify manifests/output ownership; final archive consumers reuse the same cases |
| `Native/Shared/` | Typed data setup, result checksums, test-only counters/fault hooks and exact expectation data |
| `Native/Sqlite/Sqlite.csproj` | Real native SQLite consumer; local self-contained correctness fixture |
| `Native/Postgres/Postgres.csproj` | Npgsql native consumer; environment-selected disposable database/schema |
| `Native/MySql/MySql.csproj` | MySqlConnector native consumer; run separately for MySQL and MariaDB profiles |
| `Native/Models/`, `Native/Schema/` | Separate referenced assemblies to test generated DTO/schema contracts and final-consumer roots |
| `verify.py` | Bounded orchestration, actual process/native checks, warning gate, case manifest and concise maintained summary |

The harness output schema is version 1. A case record contains case ID, catalog
family/operation IDs, exact profile and server version, classification, source
site ID, expected/actual result checksum, required diagnostic/span or passed
invariants, native artifact identity, input mode and toolchain/source/package hashes. It contains no
connection string, source runtime values or credentials. Logs, binaries and raw
traces remain in the caller's scratch output directory.

## 1. Mandatory coverage construction

1. Read the exact operation catalog pinned by the product build. Every admitted
   operation signature must have positive fixed-shape compilation, dynamic-value
   and relevant negative/profile fixtures. Resolve IDs from the catalog; do not
   maintain a second handpicked denominator in this harness.
2. Import every family-specific fixture/expected result specified in Design's
   coverage document and the language-expansion packet. Include joins, derived
   tables, lateral/table functions, recursive CTEs, windows, grouping/sets,
   predicates/functions, DML/returning/merge, DDL, supported routine/block forms,
   arrays/JSON/XML/spatial/UDT/domain types and nested row/MULTISET results.
3. For every four-profile row, require either real valid execution with expected
   semantics, a reviewed equivalent lowering with matching values/order/nulls,
   or its exact evidence-backed capability diagnostic. A database limitation is
   not a missing compiler binding; an unavailable source/license is not a passed
   implementation. No missing row becomes an implicit skip.
4. Compile each SQL construction through the same frontend/catalog/shared builder.
   Adding a family must not introduce an independent SQL string emitter. Compare
   shared compile/runtime canonical output after deterministic identity renaming;
   never erase repeated-slot relationships to make fingerprints match.
5. Validate the complete machine-readable consumer coverage manifest. Under
   Require, every candidate is Compiled or an explicitly reasoned source opt-out.
   Under Auto, preserve each exact runtime/miss reason. A deliberate missing binding
   lets a legal consumer execute natively but fails the separate catalogue/internal
   coverage gate and Require. The two observations must be recorded separately.

## 2. Fixed baseline SQL fixture

Use the existing integration users/departments fixture as the authoritative schema;
add the following minimal four-user subset for compiler semantics tests only:
1/Ada/35/active/department1, 2/Bob/17/active/department1,
3/Cid/45/inactive/department2, 4/Dee/26/active/department2. Departments are
1/Engineering and 2/Research. Id/Age/Active/DepartmentId are typed integers; Name
is required text. Schema generation uses an offline snapshot with exact types.

| Case | Required result |
| --- | --- |
| `PC-SQL-01` Project/Select/From/Where/Ge/And/Eq/OrderBy | age >= 20, active = 1 gives IDs 1,4, both sync and async |
| `PC-SQL-02` INNER/LEFT JOIN | Inner age filter gives 1:Engineering,3:Research,4:Research; left gives all four |
| `PC-SQL-03` GROUP/HAVING/MAX/COUNT | count >= 2 gives 1:Bob,2:Dee |
| `PC-SQL-04` IN/correlated EXISTS/scalar subquery | IN age >= 30 gives 1,3; EXISTS gives four; scalar gives matching department names |
| `PC-SQL-05` CTE/window | CTE age >= 30 gives 1,3; ROW_NUMBER partition Active ordered Id gives 1:Ada,2:Bob,1:Cid,3:Dee |
| `PC-SQL-06` UNION ALL/INTERSECT/EXCEPT | Two branches return 2,3 / 1,4 / 3 respectively as Design's fixture specifies |
| `PC-SQL-07` Nested boolean and limit/offset | age >= 30 OR inactive, excluding Bob, descending ID gives 3,1 |
| `PC-SQL-08` INSERT/UPDATE/DELETE | Insert ID5 Eve; rename Eva asynchronously; observe Id5 DTO; delete; each count1 |
| `PC-SQL-09` Capture/physical layout permutation | Outer CTE predicate captures Id>=2 before inner Age>=20; SQL occurrence order is inner then outer; return IDs3,4 |
| `PC-SQL-10` Finite branch | One selector evaluation; selected fixed template gives 1,4 or 1,3,4; unselected captures never run |

The final gate additionally includes every catalog case above. Passing PC-SQL-01
through PC-SQL-10 alone is insufficient.

## 3. Exact C# and capture regression matrix

Each pair runs original runtime Fluent and compiled Fluent against the same
fixture. Compare ordered trace, call counts, values, thrown type/object and throw
timing relative to Task creation/await. Reset the database outside each case.
For identity tests inject a known business exception and require that exact
instance to propagate within each execution. A BIND-005 wrapper is checked by
diagnostic code, inner-cause identity and preserved cause stack. Do not require
separately constructed wrappers from two independent executions to be the same
reference; the comparison must reflect the actual shared exception contract.

| ID | Construction and exact required observation |
| --- | --- |
| `PC-CS-01` | Two identical-looking Next() expressions are separate occurrences and run twice left to right; one explicit Param reused twice captures once and binds both physical occurrences |
| `PC-CS-02` | Receiver.Next().Value() records receiver then value once; a null user receiver throws before later terminal arguments |
| `PC-CS-03` | Named arguments in reversed declaration order keep source evaluation order; Parameter.Ordinal selects roles only |
| `PC-CS-04` | Explicit user implicit-conversion argument is retained even if its IArgumentOperation.IsImplicit is true; conversion operator runs exactly once |
| `PC-CS-05` | Ge(checked(GetMax()+1)) throws OverflowException before session; copy the complete original ArgumentSyntax.Expression, not only operation.Syntax |
| `PC-CS-06` | Checked/unchecked enclosing blocks, explicit casts, target-typed expressions and overload selection retain their bound semantics after rewrite |
| `PC-CS-07` | Capture snapshot throws in Ge(GetAge()) before Limit(GetLimit()); trace excludes limit/token/session |
| `PC-CS-08` | Limit validation throws after its value expression but before later token/session arguments; exact parameter name/error classification is preserved |
| `PC-CS-09` | Business exception occurs once and no later argument runs; synchronous throws remain synchronous, not merely a faulted Task |
| `PC-CS-10` | Pre-cancel still evaluates preceding C# expressions and terminal arguments; admission/driver work does not occur after terminal cancellation check |
| `PC-CS-11` | await in a value, conditional branches and short circuit keep branch/await order; no unused branch capture or hoisting |
| `PC-CS-12` | Default parameter constants are materialized from original binding; CallerArgumentExpression/FilePath/LineNumber/MemberName preserve the original compiler-bound values, including ancestor calls |
| `PC-CS-13` | Same short-name methods in user/other assemblies are not DSL operations; generic/extension/static-call syntax and supported cross-assembly fragments bind exact symbols |
| `PC-CS-14` | Original nullable warnings, unsafe/checked/defines/path-map options and enclosing overload/conversion identities remain; unsupported contexts get ORMPC005/013/016, never speculative rewrite |
| `PC-CS-15` | Quoted Expression trees, ref/out aliases, pointers/ref-like captures, mutated/escaped local builders and unsupported local-function contexts are rejected/fallback according to exact policy; retained original path still runs where AOT-safe |
| `PC-CS-16` | Generated schema cold initializer executes at the original first access; warm executions do not reconstruct metadata; throwing initializer/custom getter is preserved or ORMPC012 rejects the site |
| `PC-CS-17` | Between(MarkA(),MarkB()) and expanded scalar Values/In arguments run both raw expressions/conversions before that method's first snapshot; a throwing first snapshot stops subsequent Fluent/session work, not the second raw argument |
| `PC-CS-18` | EvaluationGroup helper returns one readonly typed result; extracting two tokens does not rerun it. Nested Sql.Val captures retain their earlier inner boundaries; no object[]/delegate carrier is introduced |
| `PC-CS-19` | Empty/compiler-expanded T[] and explicit-array/ParamCollection forms obey their distinct admitted recipes. Retain explicit collection/builder/spread effects or report the prescribed dynamic-context diagnosis |
| `PC-CS-20` | Explicit template.Bind(values) and RenderAndBind(query,profile,values) preserve all receiver/argument evaluation, then list-shape/occurrence validation at that original boundary; a failure prevents a later session/token argument from running |
| `PC-CS-21` | TerminalInternalBind retains session/disposed/pre-cancel and profile/basic-metadata ordering, then invokes pure CompiledArgumentValidator before cache/codec/mapper preparation; a missing codec cannot replace an earlier pure Bind failure |
| `PC-CS-22` | Explicit Param/ListParam handles keep their actual caller identities; equal labels or normalized template IDs cannot alias distinct values; repeated token extraction performs no new snapshot/conversion/enumeration |
| `PC-CS-23` | A proved single-use complete binding region may remove BoundCommand/BoundMutation construction; escaped, aliased or potentially multiply consumed objects receive ORMPC003 and keep original EXEC-006 ownership in Auto |
| `PC-CS-24` | A zero-token binding group still returns its explicit boundary marker and runs required Count=0 list checks exactly once before later source effects; absence of captured fields does not erase the boundary |

Capture-specific cases must test required NULL (BIND-004), snapshot failure
(BIND-005), invalid/default tokens (BIND-001), descriptor conflicts (BIND-002), snapshot-result validation,
byte-array/list snapshot ownership and codec/facet validation. Accepted NULL does
not call the snapshot. Freeze, merge, bind, execute and repeated SQL occurrences
must not snapshot again. The runtime and compiler call the same capture helper.

Add the following C03/C07 binding matrix using real public infrastructure:

| ID | Required observation |
| --- | --- |
| `PC-BIND-01` | GetCaptured<T>(Param<T>) returns an opaque already frozen token from the original handle.Id; absent slot is BIND-001 and scalar/list-kind, closed-T or descriptor conflict is BIND-002 |
| `PC-BIND-02` | GetCapturedElement<T>(ListParam<T>,expectedCount,index) uses exact frozen count and order; count mismatch is BIND-003; repeated reads neither re-enumerate nor recapture; invalid public count/index arguments retain their declared argument validation |
| `PC-BIND-03` | ValidateCapturedList(slot,shape) checks presence, list kind, closed T, template ElementType and count; use caller handle.Id rather than normalized shape.Slot; matching count with wrong element descriptor is BIND-002 |
| `PC-BIND-04` | Required Count=0 list survives SQL lowering and FromCompiled/ListParameters metadata even when Parameters is empty; present typed empty succeeds, missing fails BIND-001, wrong kind/type BIND-002, nonempty value BIND-003; no sentinel element read or DbParameter |
| `PC-BIND-05` | All retained list shapes are checked before any scalar/element occurrence; a missing empty list therefore precedes a later occurrence failure, regardless of physical SQL parameter order |
| `PC-BIND-06` | The same negative Int64 token is ordinarily valid with Constraint=None but fails BIND-005 at a direct frame occurrence marked NonNegativeInt64; unknown constraint/wrong carrier fails BIND-002; no provider codec is needed for this pure check |
| `PC-BIND-07` | Runtime Bind visitor, ParameterCapture.Validate and PreparedParameterWriter share the one pure constraint implementation; repeated validation invokes no snapshot/conversion/user callback, and pure validator failure occurs before createFactory/PrepareWriter/mapping |
| `PC-BIND-08` | ListParameters and Constraint are present in normal/compiled static templates and all template/layout/cache identities; declared SQL uses declared-sql-v2; different required list shapes cannot reuse an otherwise identical SQL plan |

Public CompiledQuery/CompiledCommand constructors require the static
CompiledArgumentValidator<TArgs>(in TArgs) before createFactory. Exercise the exact
constructor signatures and their staged pure/provider checks; no test may satisfy
the ordering by already preparing the codec before entering the measured path.
Explicit source Bind remains earlier than terminal session evaluation; buffered
Task facades preserve synchronous validation and Stream keeps its first-MoveNext
preflight. These new binding and ownership cases were not part of the existing
26-site/210-assertion Native research probe and must receive new product evidence.

Bind a provider writer to the session's actual provider/catalog/profile/layout;
change each identity independently and prove the stale prepared writer is not
reused. Default/invalid tokens fail before command creation. No app assembly is
loaded into the host to discover a CLR type or converter. Portable type identity
vectors cover primitives, enum, nullable, arrays, nested generics, forwarded
platform types and equal names in distinct assemblies.

## 4. Prove the whole fixed query disappears

Instrument nodes **and frontend wrappers**: node base constructors alone miss
record copy/with paths. The test build provides thread-safe named counters and
fault switches for query AST creation, projection/condition/query carrier creation,
semantic tree traversal, renderer entry, physical-layout discovery and reflection
mapping/runtime compilation. Every compiled baseline/advanced catalog case runs
with these fixed-query operations forbidden and must return correct data.

Track shared schema metadata initialization separately. Assert its cold count and
exception order, then its warm stability. Do not warm everything before testing
and claim process-wide zero metadata creation. User scalar expressions remain
observable user code; instrumentation attributes query work to the compiled site
rather than incorrectly forbidding unrelated queries deliberately invoked by it.

Inspect the generated symbol/call graph: no original Select/From/Where/Ge or nested
Project/Asc/function/CTE calls remain on the admitted site. Generated execution
contains typed CapturedParameter fields, fixed physical occurrence writes and
static mapping references; no object[] carrier, per-call SlotId dictionary,
delegate interpreter, Expression.Compile or reflection DTO discovery is permitted.
Set the same switches on the runtime control and require an immediate positive
failure. Disable only instrumentation for production timing, never validation.

## 5. Real build, generator and output lifecycle gates

Run the real packed NuGet assets through ordinary local build/publish. Record
original source checksums before/after. Exercise schema-only, DTO-only, separate
schema/model assemblies, final consumer rooting, consumer changes and incremental
generator coexistence. An observer ordinary generator must not be assumed to see
a peer's emitted schema in the same pass. The pre-stage shared schema emitter must
make it visible; final generation suppresses only its owned schema files, retaining
normal DTO/registrar output. Check exactly one schema declaration.

Add the exact version-1 CompiledSchemaAttribute protocol cases, using the same
SchemaSnapshotCodec/SchemaIdentifierMap as the producers:

| ID | Input/action | Required observation |
| --- | --- | --- |
| `PC-SCHEMA-01` | Consume generated models via ProjectReference and packaged implementation/reference DLLs, with no schema AdditionalFile in the application | Exact assembly attributes survive reference emission; metadata binds the correct generated members and ordinary Fluent precompiles |
| `PC-SCHEMA-02` | Canonical Unicode payload crosses the 16,384 UTF-16 chunk boundary | No split surrogate, exact chunk index/count/hash, byte-identical codec re-encoding and identical member map |
| `PC-SCHEMA-03` | Missing/duplicate chunks, inconsistent count/hash, noncanonical JSON, unsupported schema version or mismatched member signature | ORMPC007; no stale plan or guessed getter execution |
| `PC-SCHEMA-04` | Same schema namespace in distinct defining assemblies; same-name attribute from an unrelated assembly | Assembly/member identities remain distinct; unrelated attribute cannot satisfy the required schema contract |
| `PC-SCHEMA-05` | Physical/ordinary/CLI generation and changed referenced schema | One metadata/declaration owner; duplicate ownership ORMPC024; changed reference/schema invalidates plans; host never runs an initializer/getter to discover the schema |

Use BUILD's actual manifest/options/output fixtures for source edit, rename,
delete, profile/schema/catalog/reference/alias/compiler-version changes, missing
or corrupted outputs, interrupted writes, canceled host and concurrent builds.
No output set from a failed generation becomes a compiler input. A no-op preserves
output bytes/write times and reports a cache hit. Verify path containment and
ownership before cleanup, no original source modification and no unrelated Compile
item loss. DesignTimeBuild analyzes without mutating IDE Compile items or schema
AdditionalFiles metadata. The real enabled build uses its dedicated staged
analyzer-config path; the IDE/Off path cannot overwrite its None metadata. Run
the two paths in both orders and verify one physical schema owner plus normal
DTO/registrar generation in the final compilation.

Use independent intermediate/output/publish roots for successful concurrent
builds. A distinct invocation competing for the same normalized intermediate
root must fail ORMPC018 before modifying shared output. Verify the IBuildEngine4
Build-lifetime lease remains held through later Csc and Publish consumption,
including failure/cancellation cleanup; generation commit alone is insufficient.
Normal builds and Off retain prior immutable generations in the validated
FileWrites inventory. Exclusive Clean removes only validated owned outputs and
leaves the persistent lock file in place. These are the exact Build packet
expectations, not a promise of concurrent SDK writes to one output directory.

Add an explicit same-output-directory Off → Auto/Require → Off sequence with
unchanged source and a warm host cache. Execute the native artifact after each
transition and inspect its classification/behavior. Compile item replacement must
precede the SDK compile-dependency cache, and the additional mode/input/mapping
stamp must update even in Off. The research target hooked only before CoreCompile
and silently reused an Off binary on the next On publish; merely checking process
exit0, generated-file presence or host-cache success would have missed the defect.

Build negative consumers for every ORMPC001 through ORMPC027 condition defined by
Design. For dynamic diagnoses, assert Auto's exact fallback manifest and Require's
error at the original span; source opt-outs require their reason. A missing binding is never reported as optimized success; a parity defect, broken
rewritten code or stale/contradictory output remains a fatal integrity error. Inspect original path/line/column in
diagnostics and debugger sequence points/caller information, not merely a #line
directive's presence.

## 6. Native execution and existing lifecycle invariants

Publish every consumer for linux-x64 and execute the resulting native artifact
directly. Inspect artifact format plus publication outputs; a managed process with
IsDynamicCodeSupported=false is not sufficient evidence. Require zero trim/AOT
warnings, no blanket suppression and the real supported driver/server version.
Use the original Dapper.AOT package, not a copied executor or a vanilla-Dapper
fallback. Verify no compiler/Roslyn/EF tool assembly enters the runtime closure.

Run the same OrmSession lifecycle cases as ORM-EXECUTION/ORM-INTEGRATION through
compiled sites: owned/borrowed connection, transaction, timeout, pre/mid-flight
cancellation, synchronous/async buffered execution, deferred stream/early break,
reader exceptions, strict missing/duplicate/NULL/type mismatch mapping, zero rows,
nested budget failure and cleanup exceptions. Compiled entrypoints must use that
existing lifecycle rather than bypass it to reproduce the research microprobe.
A bound factory/template identity contradiction fails KORM-EXEC-001 before
command creation and is never retried. A normal actual-Session candidate miss
selects only the proved frozen-capture replay, before factory preparation, or
retains original source when no replay exists. ORMPC022 checks contradictory
generated profile/layout records; it does not describe a legitimate absent
opportunistic candidate.

MySQL and MariaDB are distinct runs through the shared driver package. A family
without a valid declared lowering must produce its approved profile diagnostic;
never run approximate SQL merely to mark all four cells green. Linux success
cannot accept Windows, macOS, Android or iOS client AOT claims.

Both MySQL/MariaDB profiles require the complete rules-version 0.4.0 settings map,
including `command_transport="mysqlconnector.text"`. Verify this identity through
profile configuration, capabilities, static template, FromCompiled, input/cache
hashes and provider preflight; do not invent another public execution-contract
property. Missing or changed transport settings must fail validation before a
command is created, including when a previously generated plan is cached. Build
invalid settings use ORMPC006; pure DescribeCapabilities rejects an invalid
profile with KORM-DIALECT-001; runtime factory/profile mismatch or unsupported
transport preflight uses KORM-EXEC-001. Invalid configuration must not become
ORMPC009 and be mislabeled unsupported SQL. On the admitted CanPrepare=false path,
bind Int64 frame offsets 1L/2L to one fixed CommandText and require counts 1,2,2
and 1,2,3 over IDs1,2,3. The real native MariaDB case must retain ordinary text
transport; server-prepared frame markers are not an interchangeable execution
strategy. The managed transport probe is supporting evidence, not this native gate.

## Commands, CI classification and stop

The runner accepts exactly `--lane catalog|semantics|build|native|all`,
`--profile sqlite|postgres|mysql|mariadb|all`, `--native true|false`,
`--configuration Release`, `--connection-env NAME`, `--output PATH`,
`--input-mode source|archive`, `--archive-manifest PATH` and `--restore-config PATH`.
Input mode defaults to source. Archive mode requires both extra paths, using the
verified version-1 consumer-fixtures manifest and isolated NuGet.Config supplied
by ORM-PACKAGE's existing consume path. Source mode rejects those archive-only
arguments. The harness creates temporary consumer projects from its maintained
fixtures; archive mode maps owned product references to the exact package IDs/
versions in the selected profile's application context from that manifest.
Ordinary provider fixtures reference only their provider product and receive the
exact Generators/Precompile closure through its published dependencies. Explicit
tool-reference fixtures retain only their separately declared advanced inputs.
The harness
rejects remaining owned-product ProjectReferences or unverified HintPath DLLs.
Test-harness-only references remain distinct. This changes inputs to the same
cases rather than replacing the product or implementing another package resolver.
Server native lanes require a connection-env; it is read by the consumer and never
echoed. Runtime-affecting cases cannot use native=false for final acceptance.

```sh
python3 tests/Orm/Precompile/verify.py --lane catalog --profile all --native false --configuration Release --output artifacts/precompile-catalog
python3 tests/Orm/Precompile/verify.py --lane semantics --profile sqlite --native true --configuration Release --output artifacts/precompile-semantics
python3 tests/Orm/Precompile/verify.py --lane build --profile sqlite --native true --configuration Release --output artifacts/precompile-build
dotnet publish tests/Orm/Precompile/Native/Sqlite/Sqlite.csproj -c Release -r linux-x64 -p:PublishAot=true -p:KordaOrmPrecompileMode=Require
python3 tests/Orm/Precompile/verify.py --lane native --profile sqlite --native true --configuration Release --output artifacts/precompile-sqlite
python3 tests/Orm/Precompile/verify.py --lane native --profile postgres --native true --configuration Release --connection-env KORDA_TEST_POSTGRES --output artifacts/precompile-postgres
python3 tests/Orm/Precompile/verify.py --lane native --profile mysql --native true --configuration Release --connection-env KORDA_TEST_MYSQL --output artifacts/precompile-mysql
python3 tests/Orm/Precompile/verify.py --lane native --profile mariadb --native true --configuration Release --connection-env KORDA_TEST_MARIADB --output artifacts/precompile-mariadb
```

Foundation/CI register the module and real compiler, semantic, generator, execution
and provider dependencies. Changed paths select affected catalog/semantics/build
checks and native consumers; documentation changes do not run this product suite.
Use bounded fixture timeouts: 2 minutes per compiler-negative consumer, 10 minutes
per native publish and 5 minutes per provider execution group. A timeout is a
failed/blocked gate, not a skipped case; retain a concise cause and owner.

Accept only when the complete catalog denominator, all required native/profile
cases, zero-query-work proofs, C# equivalence checks and build ownership tests pass.
Publish a concise source/toolchain-pinned summary and remaining platform limits.
Return defects to their owning compiler/language/provider task. Do not narrow the
catalog, weaken warnings/strictness, upload temporary probes or logs, merge, release
packages or modify product scope to obtain a pass.

## Fourth-round transparent native acceptance matrix

Extend this task's existing native fixture runner and manifest validator; do not
create a separate product CI campaign. Classify each consumer under its real
compiler/generator/execution/provider dependencies. Required cases are:

| Fixture | Actual native result and instrumentation |
| --- | --- |
| TransparentSingleProvider | One normal product PackageReference, business DTOs, no profile/compiler/interceptor configuration; fixed and bounded Fluent sites auto-compile and hit zero AST/render counters |
| TransparentUnknownProfile | Opaque Session/valid changed settings use frozen replay or untouched source; exact values and ordering match original execution |
| TransparentTrueDynamic | Loop/opaque helper SQL executes under Native AOT with honest RuntimeDynamic disposition |
| TransparentBindingMiss | Remove one known binding: Auto builds/runs correct query; independent internal catalogue gate and Require fail the exact missing MethodBinding |
| TransparentFaults | Wrong binding, corrupt output, changed enclosing C# conversion and stale result hash fail Auto; no original-source retry |
| TransparentCaptures | Name/receiver/value/conversion/snapshot/Session order, selected branches and thrown values execute exactly once under both profile hit/miss |
| TransparentMapping | Unannotated class/record/struct and external DTO, init/required fields, closed generic shape, producer marker, duplicate equal/conflicting identities and Raw/Multi results |
| TransparentOff | Same source and obj/bin directory with Off: queries run natively through runtime AST and ordinary generated mapping; turn Auto back on and prove no stale binary |
| TransparentC09Factory | Consumer-generated factory derives through protected ctor(ProviderServices) and Add(in ParameterTarget,in Args); command/batch targets preserve identical frozen values without temporary-command parameter transfer |
| TransparentCardinality | All compiled First/Single/default/Async variants preserve original cardinality, NULL behavior, preflight and cleanup |
| TransparentCommandEntry | Compiled AsCommand preserves options and any explicit mapping, creates a fresh single-use entry after pure validation, distinguishes NonQuery/DeclaredSingle/UnknownRaw, defers codec preparation, keeps original explicit profile evaluation and retains escaped/reused Bound ownership |

Do not label compatibility fallback as a compiled pass. Full-language coverage
continues to require all supported static bindings and the existing four-profile
semantic/native corpus; the limited fourth-round research probe does not satisfy
this product gate. Existing 1.15×/+256 B compiled budgets remain unchanged. Profile
hits, profile-miss replay, original dynamic, Raw and multi-result paths have
separate matching baselines and lifecycle semantics. Missing platform tools are
reported as unvalidated cells, never native success.

Add an unrelated-assembly replay consumer using all five public bridge signatures.
Assert repeated source capture identity, distinct equal-valued slots, zero/missing
list shapes, pagination guard ordering and absence of callback reexecution. Direct
access to internal SqlSemanticBuilder/SqlNode must fail compilation. For a method
with no complete public replay recipe, Auto preserves the whole original query
and the mandatory compiler-coverage lane remains failing until that recipe exists.

### A02 integer value carriers

Verify strict rejection and Auto handling against existing policy for invalid or nonconstant BigInteger structural recipes, >96-bit constant/runtime parity and independent normal Value slot replay. Use actual wider MySQL/MariaDB literal result wires in provider integration.

### E13 MariaDB JSON integrity fixtures

Compare Fluent and compiled SQL/JSON aggregate results at both sides of the
documented MariaDB byte limit. Assert the complete final scalar and distinguish
zero rows from a present SQL NULL input. Include the ordinary server error
from a genuine scalar-subquery cardinality violation. Verify that unsupported
volatile, DISTINCT or ordered forms fail with their declared capability reason. Verify metadata width across
direct, derived, materialized and outer-aggregation uses, including valid JSON
and the complete final cell. Check the case-insensitive DISTINCT representative
and ordering against the native result. A one-NULL query yields [null] under
inclusion and [] under omission; a zero-row constructor always yields [].
