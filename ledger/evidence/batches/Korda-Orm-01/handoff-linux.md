# Korda-Orm-01 Linux handoff

Status: **fourth-round targeted research in progress on the existing paired PRs**.
The prior third-round substantive local and GitHub checks remain historical.
The selected ordinary Fluent precompiler reuses one SQL semantic
pipeline and the retained mature execution runtime. The source-wide catalogue,
contracts 0.3 and 36 detailed task packets are formal implementation inputs;
product implementation, merge, package publication, cutover and deletion remain
unauthorized. This is the single maintained result and continuation record for
Korda-Orm-01. Earlier results below retain their separate measured scope.

## Fourth-round opening and next work

The latest remote heads were verified as Design
`bf900cc93f6d0270244190376e97420f30a42ccb` and Plan
`0a37352f481552bb07fc4a9458322877c231c5a6`; both existing PRs are open and unmerged.
The [maintained plan](plan.md#fourth-round-scope-ownership-and-acceptance) now fixes
three independent research owners: transparent compilation/profile/mapping,
Batch/multiple results/provider execution, and natural Raw SQL/static binding.
The coordinator owns shared declarations, graph, validation and delivery.

The current workspace retained earlier document Git objects, but no reusable
third-round ORM prototype or SDK was found. Separate task-named worktrees restore
the exact remote heads. Official .NET 11.0.100 is available for rebuilding the
necessary local probes; prior native results below are not silently promoted into
new evidence. All three current repository AGENTS instructions have been read;
Korda remains read-only, and normal diff/type/dependency document CI is retained.

The immediate work is to inspect fixed mature source mechanisms and test safe
optimization misses, profile dispatch, ordinary consumer generation, Batch/Grid
ownership and Raw typed binding. Existing Auto/profile/explicit DTO policies are
under review, not yet replaced by an untested claim. Important decisions, concise
results, exact sources and reproducible conditions will be maintained here.
No new branch/PR, product implementation, merge, release or old-code removal is
authorized. The historical third-round completion section applies to that round.

## Scope and formal entries

- [Research and specification plan](plan.md).
- Existing review PRs: [Korda-Design #23](https://github.com/IzuSharp/Korda-Design/pull/23) and [Plan #39](https://github.com/IzuSharp/Plan/pull/39); both remain open and unmerged.
- [Implementation entry](../../../../docs/korda-orm/README.md), [independent graph](../../../../docs/korda-orm/implementation-graph.json) and 36 detailed task packets.
- [Third-round immutable Design](https://github.com/IzuSharp/Korda-Design/tree/bf900cc93f6d0270244190376e97420f30a42ccb/docs/korda-orm), with ORM-C01–C08 version 0.3.0; the implementation graph pins this full revision.
- [Second-round published Design](https://github.com/IzuSharp/Korda-Design/tree/8962dceda119d66eba00425a0500bcfcdb93553b/docs/korda-orm), with contracts ORM-C01–C06 version0.2.0 and implementation-spec.md; retained as the prior-round input, superseded by the new graph pin.
- [Execution selection and alternatives](https://github.com/IzuSharp/Korda-Design/blob/8962dceda119d66eba00425a0500bcfcdb93553b/docs/korda-orm/execution-aot.md), [mature-runtime analysis](https://github.com/IzuSharp/Korda-Design/blob/8962dceda119d66eba00425a0500bcfcdb93553b/docs/korda-orm/mature-execution.md) and [bounded validation](https://github.com/IzuSharp/Korda-Design/blob/8962dceda119d66eba00425a0500bcfcdb93553b/docs/korda-orm/validation.md).

Only IzuSharp/Korda-Design and IzuSharp/Plan are writable, on the existing
`task/Korda-Orm-01-linux` branches in separate worktrees. IzuSharp/Korda was inspected
read-only at `36bd5ba169b628ba4d61dd9fe260eaef5ff15599`; no product source, remote
branch, PR, workflow or setting was changed. All raw experiments, checkouts,
generated source, logs, archives, binaries and benchmark outputs remain outside
the document repositories and were not uploaded elsewhere.

## Third-round decision and exact deliverables

The further 2026-11-28 instruction requires ordinary strongly typed Fluent SQL to
compile into static SQL, typed parameter layout and execution wiring before the
application runs, with essentially the full reviewed jOOQ SQL surface. The selected
route is a separate Roslyn build host that proves complete query regions, lowers
them through the **same** non-generic SQL semantic builder and renderer, and emits
intermediate source copies with typed captures and static plans. Final Csc and
normal DTO/registrar generation run through the ordinary SDK. Application source
files remain unchanged. Runtime dynamic structure has an explicit recorded route;
a missing binding for a required supported SQL operation is a build error.

The retained execution is unmodified Dapper.AOT 1.1.0 Runtime and mature .NET
drivers. There is no EF Runtime, LINQ/IQueryable query layer, runtime expression
compilation or new reader loop. Multi-operation interceptors remain a demonstrated
alternative, not a mechanism dismissed as impossible. Whole-source transformation
was selected because it directly removes the entire known construction region
while making evaluation preservation and generated runtime work reviewable.

The formal Design additions are:

- [Compile-time contract](https://github.com/IzuSharp/Korda-Design/blob/bf900cc93f6d0270244190376e97420f30a42ccb/docs/korda-orm/compile-time-design.md): portable CLR identities in the existing SQL descriptor; exact MethodBindings/plans; grouped value/conversion/snapshot evaluation; compiled argument/runtime infrastructure; finite variants; profile configuration; diagnostics; source/build manifests and local SDK integration.
- [Compiler source analysis](https://github.com/IzuSharp/Korda-Design/blob/bf900cc93f6d0270244190376e97420f30a42ccb/docs/korda-orm/compile-time-sources.md): pinned EF Core 11, SDK/Roslyn, ASP.NET Core, ComputeSharp and MSBuild mechanisms, actual semantic probes, reuse distinctions and licenses.
- [Full SQL coverage](https://github.com/IzuSharp/Korda-Design/blob/bf900cc93f6d0270244190376e97420f30a42ccb/docs/korda-orm/precompile-coverage.md): 62 source-derived families, exact inventories, concrete shared lowerings, four-profile dispositions, source gaps and completeness gates.
- [Actual compiler validation](https://github.com/IzuSharp/Korda-Design/blob/bf900cc93f6d0270244190376e97420f30a42ccb/docs/korda-orm/compile-time-validation.md): complete native path, C# evaluation/fault controls, SDK invalidation, schema/reference/signature probes, transport evidence, comparable costs and honest limits.

The catalogue accounts for 2,165 core DSL declarations and all 552 method names;
433 public nested QOM interfaces; 122 dialect-DSL declarations across 41 owner/name
pairs; public Step/model APIs; and actual renderers outside QOM. The 505
accept(Context) file candidates are cross-checks, not 505 independent features.
All 173 additional renderer filenames and source-empty public/implementation files
have explicit classifications. Commercial placeholders, Java utilities and
service APIs are not misrepresented as usable SQL implementations. Available
required SQL operations cannot remain `unimplemented` at product acceptance.

Six new independent packets are ORM-LANGUAGE-EXPANSION,
ORM-PRECOMPILE-COVERAGE, ORM-PRECOMPILE-FRONTEND, ORM-PRECOMPILE-EMIT,
ORM-PRECOMPILE-BUILD and ORM-PRECOMPILE-VERIFY. Existing 30 packets are retained and
affected contracts/owners are reconciled. The graph has 36 planned candidates,
separate start/acceptance edges, no historical-task prerequisites, and one optional
Parser node. All product authorization flags remain false. Eight public packages
include the optional private build-host package Korda.Orm.Precompile; the core and
Execution assemblies are shared rather than copied into provider packages.

## Third-round actual evidence

| Experiment | Observed result and precise limit |
| --- | --- |
| Whole-Fluent compiler to real SQLite | Ordinary Fluent C# → actual Roslyn symbols → shared SQL semantics/renderer DLL → physical rewrite/static typed plans → .NET 11 Linux x64 Native AOT → unchanged Dapper.AOT Runtime → Microsoft.Data.Sqlite 11 / SQLite 3.53.4 → typed DTO. Final suite: **210 assertions, 26 compiled sites**, two explicit dynamic fallbacks and 17 runtime controls; publish had zero warnings/errors. This is a bounded prototype, not the complete public OrmSession/product implementation. |
| SQL family/equivalence checks | Nineteen family labels cover SELECT, joins, grouping/HAVING, subqueries, CTE, windows, set operations, mutations and finite branching. Twelve queries compare shared compile/runtime SQL and DTO results. The full 62-family catalogue and four-provider compiled product matrix remain future gates. |
| Eliminated runtime query work | Accepted compiled sites pass fault switches/counters for AST construction, rendering, layout construction, tree visits and DSL carriers, all zero. Cold shared schema initialization has six descriptors and is reported separately; no process-wide zero-allocation claim. The ordinary basic runtime control constructed seven AST objects, rendered once, built one layout and made twelve visits. |
| C# evaluation and faults | Actual cases cover named argument order, receiver/value/conversion evaluation once, source order different from SQL bind order, mutable snapshot timing, throwing snapshots suppressing later arguments, checked overflow, business exceptions, await and pre-cancellation. The production compiler additionally has explicit grouped-multiargument/caller-information/expanded-params rules and future fixtures; those are not all claimed as native prototype coverage. |
| Interceptor alternative | A real complete five-operation DAG interceptor path, including nested predicate construction, ran natively with value 42 and zero AST construction; it retained two carrier objects. Feasible alternative, not the selected no-carrier transformation route. |
| Build correctness | A real BeforeCoreCompile-only implementation reused an obsolete Off binary after toggling On with a host cache hit. Moving preparation before _GenerateCompileDependencyCache and always writing a stable mode/item/input stamp fixed On→Off→On and warm cache mode changes. Input edit/rename and missing/corrupt output cases were exercised. The complete packaged manifest/concurrency/IDE matrix remains specified future acceptance. |
| Schema and compiler semantics | Direct-csc/Roslyn probes verified named arguments, implicit conversion operations, expanded params grouping, original caller information, shared schema staging and chunked CompiledSchema metadata retained in implementation/reference DLLs without getter execution. Portable CLR identity probes expose framework forwarding/internal-name collisions. These are bounded managed/signature probes, with any CS1701 reference-unification warnings explicitly retained. |
| Build-root lifetime | A no-restore MSBuild micro-probe verified an IBuildEngine4 Build-lifetime exclusive file lease surviving later compile/publish targets and disposing once at build completion. SDK source inspection additionally requires retained-generation FileWrites under Off and private enabled-build editorconfig. This is not a claim that the complete production host has shipped. |
| Frame/transport SQL | Four engines accepted same-kind reversed window offsets as legal empty frames. PG/MySQL server-prepared frame parameters work; Maria server-prepared parameters fail. A direct-csc MySqlConnector 3.0.0 managed probe kept the same SQL and parameter object while changing long 1/2: Maria text execution succeeded and explicit Prepare failed 1064/42000; MySQL succeeded in both modes. Current CanPrepare=false therefore preserves Maria fixed-plan frame parameters. This is transport evidence, not new Native AOT coverage. |
| Nested source preservation | Direct SQL checks on PG18.7, SQLite3.53.4 and MySQL8.4.11 preserved a complete correlated SELECT under the JSON wrapper for limit, grouping/HAVING, window, DISTINCT, set and scalar-subquery cases. Maria11.8.10 rejected that correlated derived-table form but accepted the noncorrelated form. The exact required lowerings and narrow Maria limitation replace an old blanket rejection; these are SQL checks, not additional native assertions. |

All disposable database services were stopped. Experiments, source copies,
prototype scripts, logs, generated files and binaries stay only on the execution
machine. No research implementation was copied into either document repository.

### Third-round cost evidence

Two independent native process campaigns used SQLite in-memory, the same two
parameters/two rows, 2,000 warmups per path, seven rotated 20,000-operation rounds
and CPU affinity. The handwritten typed Dapper control was corrected to perform
the same strict schema-name checks as the generated mapper; the earlier unequal
control was rejected.

| Path | Campaign 1 median μs/query | Campaign 2 median μs/query | Allocated bytes/query |
| --- | ---: | ---: | ---: |
| Direct provider, known ordinals | 7.546 | 7.490 | 1,504 |
| Handwritten typed Dapper.AOT, strict mapper | 7.952 | 7.914 | 1,608 |
| Compiled Fluent | 7.902 | 7.909 | 1,608 |
| Pre-rendered template | 7.927 | 7.913 | 1,776 |
| Runtime Fluent construction/rendering | 10.853 | 10.731 | 6,288 |
| Finite compiled choice | 7.862 | 7.808 | 1,608 |

Paired compiled/Dapper median ratios were 1.0098 and 0.9947; empirical bootstrap
95% intervals were [1.0034,1.0836] and [0.9870,1.0096]. Shared-host variance and
seven rounds do not establish a strict speed ranking. The final public session
wrapper and full schema/codec/profile corpus were not measured. ORM-PERFORMANCE
separates each real public path and defines prospective P8/P9 limits of 1.15× its
matched P7 control and +256 bytes, requiring two valid campaigns; these are future
acceptance policy, not already passed product budgets.

The 26 entries contained 3,956 UTF-8 SQL bytes (20 distinct strings, 3,184 bytes)
and 51,137 generated C# bytes. The measured native executable increased from
3,331,896 to 3,409,944 bytes: +78,048 bytes (+2.34%); the 1,470,824-byte SQLite
asset is separate. One corrected local sample was Off 11.444s, On cold host
16.212s (host 1.059s) and unchanged On 1.977s (host 45.3ms). These are a small
single-project sample, not a build-time guarantee or the future 16/128/1024-site
scale gate.

### Third-round independent review and fixed seams

The compiler/source owner reviewed native evidence and performance boundaries;
the native owner reviewed frontend/build/capture declarations; the SQL coverage
owner reviewed shared semantics/emission and profile limits. The coordinator
reconciled old packets, ownership, graph, package composition and read-only product
constraints. Concrete repairs include:

1. Runtime and compiler share SqlTypeDescriptor with portable CLR identity;
   equality/hash/fingerprint exclude runtime Type payload, and record ToString
   cannot invoke the unavailable metadata-only ClrType getter.
2. A non-generic SqlSemanticBuilder prevents host reflection over application
   generic types. One shape-v2 canonical identity preserves slot/relation sharing
   while removing process-local IDs.
3. Multiargument calls evaluate all raw arguments/conversions before that method's
   own snapshots. Typed capture groups preserve Between/params/named-argument
   boundaries; nested calls retain their own groups.
4. Original checked expressions and implicit user conversions are not lost by
   simplistic IArgumentOperation.Syntax or IsImplicit filtering. Caller metadata,
   schema initialization and the outer C# binding require explicit preservation.
5. Generated writers use public SqlTypes.Define and exact public Dapper runtime
   signatures; neither internal UnifiedCommand construction nor private SqlType
   constructors are assumed available to a consumer assembly.
6. A session owns weakly keyed immutable plan metadata preparation, not request
   values. Normal and compiled execution share admission, cancellation, lazy
   streams, failure cleanup and strict mapping; runtime failures keep KORM codes.
7. Schema staging uses one canonical codec and assembly chunk protocol, retaining
   reference-DLL attributes. Only the handled schema inputs are suppressed before
   editorconfig generation; ordinary DTO/registrar generation remains active.
8. Build input ordering, mode stamps, private editorconfig, immutable generations,
   Build-lifetime same-root exclusion and retained FileWrites prevent stale SQL,
   concurrent consumers and SDK cleanup from invalidating the selected source map.
9. MariaDB nullable-row comparison UNKNOWN is detected by the verified CASE
   truth rule, not a failing direct IS NULL test; true/unknown, false/unknown and
   empty-set regression cases are fixed. Complete catalogue reconciliation
   distinguishes actual unsupported database
   behavior from an absent compiler binding. DISTINCT ON/QUALIFY, nullable
   quantified comparisons, row arities 1–22/N, DDL/MERGE, expanded windows/locks and
   full nested source forms have exact dispositions, algorithms and negative cases.
10. The common capability snapshot and expansion pass boundaries preserve the
    inward dialect dependency direction, one catalogue and one render pipeline.
    Later passes cannot reintroduce nodes requiring an already completed stage.
11. Exact package dependency feeds and separate consumerDependencies fixture
    feeds preserve archive fidelity without inventing target nuspec edges or
    creating a Package/Verify acceptance cycle. Eight-package composition
    isolates compiler tools/Roslyn from application and
    normal analyzer assets. Document CI remains the existing diff/classification/
    dependency runner; no native/database/product jobs or raw uploads were added.

A final cross-contract review additionally closed the explicit-parameter boundary:
ParameterValues exposes opaque frozen-token reads without another snapshot;
BindingBoundaryPlan preserves the original Bind/RenderAndBind checks and single-use
invocation origin; templates retain ListParameters even when arity zero emits no
physical parameter; direct frame offsets carry per-occurrence NonNegativeInt64.
One pure argument-validator delegate runs before codec/cache preparation, preserving
error precedence without accessing provider state at an earlier source Bind.
These are formal contract/fixture corrections, not additional claimed native or
performance results. The earlier signature-only compilation also predates these
final declarations; its results do not establish that the added protocol passed
the harness. The published Design follow-up and final pin include the reviewed
protocol and its required implementation fixtures.

## Third-round delivery checkpoints

The opening reverified Design #23 at
`8962dceda119d66eba00425a0500bcfcdb93553b` and Plan #39 at
`8eed7616c1965ba14d0674825ed2c74c7c87cc34`, both open/unmerged. Plan opening commit
`9685523279e98630d95b2c6a0569022350d22595` preserved the earlier work and recorded
this round. Its normal local checks passed and
[run 46187595823](https://github.com/IzuSharp/Plan/actions/runs/46187595823) succeeded.
The initial third-round Design checkpoint is `e1696f4cbfa0bdc5eefbca84dc976b39d3926d40` with a reviewed tree
identical to the local commit; normal local PR selection passed (registered prose,
zero checks). Design GitHub [run 46194541863](https://github.com/IzuSharp/Korda-Design/actions/runs/46194541863)
completed successfully. That checkpoint is superseded by the final follow-up below.
Final third-round Design is published at `bf900cc93f6d0270244190376e97420f30a42ccb`, including the explicit
binding/list-shape/constraint/pure-validator contract and the precise evidence
qualification. Its published tree matches the reviewed local tree. Normal local
PR selection passed with zero content checks; GitHub
[run 46198435499](https://github.com/IzuSharp/Korda-Design/actions/runs/46198435499)
completed successfully. The graph and current Design links pin this full revision.

Substantive Plan is published at `0519ab7251b05d189e5d1d016418c6cba9934e3d`.
Its 40-file formal-document/graph tree matches the reviewed local tree and pins
the final Design revision above. Normal local PR routing selected and passed all
five registered checks: 48 CI self-tests, current historical/independent schemas,
114 historical task IDs and 36 ORM task IDs. Start, acceptance and combined ORM
dependency graphs are acyclic. Relative document links, fenced blocks and
whitespace checks passed. GitHub
[run 46198594907](https://github.com/IzuSharp/Plan/actions/runs/46198594907)
completed successfully at that substantive revision.

Both existing PR titles and descriptions were updated for this full precompilation
delivery. They remain open and unmerged on the original branches. This follow-up
changes only the maintained handoff and research-plan completion status; the
latest PR head identifies that metadata revision and its normal CI independently.
The product checkout remains clean at the read-only revision recorded above.

## Retained runtime decision and second-round implementation specifications

The default is a driver-free C# DSL and renderer translated from reviewed jOOQ
semantics, **unmodified Dapper.AOT1.1.0 Runtime**, a small typed-layout
CommandFactory adapter, ordinary incremental generation of RowFactory subclasses,
and Npgsql/Microsoft.Data.Sqlite/MySqlConnector transport. jOOQ binding/conversion,
constructor/presence and nested-result rules inform the explicit C# adaptation.
There is no new Korda reader loop, pool, scheduler or retry engine.

The earlier independent Korda binder/projector default is superseded. Original
Dapper.AOT with explicit DynamicParameters remains a demonstrated compatibility
route and performance control; it is not rejected merely because SQL is dynamic.
A stable prebuild/interceptor route and a native Java/JDBC route are feasible
alternatives. Their additional integration or ownership cost is unnecessary for
the supported selected path. The comparison and unsuccessful alternatives retain
precise limitations rather than claims of universal impossibility.

The second round made all 30 original packets execution specifications. They fix file/module ownership,
shared/public/internal signatures, node fields, source/symbol inheritance, ordered
algorithms, state transitions, error codes, fixtures/expected results, commands,
acceptance inputs and stop gates. This includes otherwise easy-to-miss details:

- Typed captured cells and generic visitation; value-free templates; per-textual-
  occurrence parameters; structural list arity; canonical fingerprints.
- Exact normal SG output, public registrars, final-consumer rooting, closed row
  registrations and schema/physical-output duplicate diagnostics.
- Session admission and single-consumption rules; lazy single-use streams;
  command initialization cleanup limited to the actual factory-owned window.
- Logical versus physical result layouts, optional-child presence, strict NULL
  handling, checked conversion provenance and bounded nested JSON decoding.
- Pure profile-rule dispatch, scope/precedence/CTE/window/DML rules, explicit
  unsupported semantics, SQLite scalar proofs/RETURNING and MariaDB JSON budgets.
- Seven public packages, eleven pure-core assemblies, exact dependency closure,
  isolated consumers and the necessary narrow existing-runner extension.

The final Design pin and graph are the authority; an implementer returns a real
contradiction to the contract owner rather than designing a second protocol.
No throw-only declaration sample or research adapter is a production implementation.

## Retained second-round actual evidence

The principal environment was Debian13 Linuxx64, .NET SDK11.0.100 / C#15 / GCC14,
using isolated official toolchains and fixed sources. Individual suites overlap;
the following counts must not be added into an invented total.

| Experiment | Observed result and boundary |
| --- | --- |
| Original Dapper.AOT and runtime reuse | Explicit typed DynamicParameters and a known DTO completed a runtime small-DSL SQLite path; the fault-focused suite ended at96 assertions. Object-template bag construction published but failed in Reflection.Emit natively. An open generic vanilla call was not intercepted and produced DAP016 Info, requiring the planned elevated diagnostic gate. |
| Four-profile mature runtime | SQLite3.53.4:92; PostgreSQL18.7:99; MySQL8.4.11:97; MariaDB11.8.10:97 assertions. These include representative scalar, advanced and nested paths, not every proposed public operation. |
| Typed-cell visitor closure | A separate13-check suite covered SQLite3/PostgreSQL4/MySQL3/MariaDB3, exercising the closed generic visitor/provider seam without runtime generic construction. |
| Cancellation and timeout | Network-provider cancellation completed at about252/268/255ms, one-second command timeouts and subsequent connection reuse passed. A MySQL SLEEP-based first fixture had the wrong expectation and was replaced with the recorded row-scan query. |
| Normal SG and final-consumer roots | Core/Runtime/Models/Consumer with actual generated Dapper factories passed21 Native AOT checks, rerun after the rooting correction with the same21 checks; a separate7-check closed-row registration suite passed. Native publishes had zero warnings. Library-only initialization failed natively despite managed success, which directly caused the final-consumer registrar design. |
| Analyzer and schema host | netstandard2.0/Roslyn4.14/Immutable9 generator compiled and loaded in SDK11/Roslyn5.12 with zero warnings. Portable schema declarations compiled against net11 and netstandard references with zero warnings. This is not final NuGet/IDE consumer acceptance. |
| Staged interceptor alternative | Ordinary SG output yielded zero Dapper interceptors, experimental pre-compilation output and physical source each yielded one; a stable physical prebuild route passed3 native checks. The experimental compiler facility is not required by the default. |
| Native Java/JDBC bridge | C# Native AOT → GraalVM shared library → SQLite JDBC → typed DTO passed27 assertions, without a JVM/JIT process. The shared library was16.38MiB plus about1.1MiB SQLite native library; build1m26s/peakRSS1.32GiB, Java heap128MiB. One Xerial deprecated-argument warning remains explicitly recorded. |
| Java boundary-only timing | About22.78–24.32ns per bridge ping versus3.27ns C# noinline control. This measures a boundary, not database throughput or Java heap allocation. |
| Additional real SQL cases | Ordered nested SQL was exercised on PostgreSQL/MySQL/MariaDB. MariaDB46-byte budget succeeded at46 and rejected45; a UTF-8/quote/NUL case succeeded at88 and rejected87. SQLite multirow scalar returned its first row, and qualified RETURNING failed while unqualified target columns worked. |
| Common signature checks | Split Contracts/Types/Language/Rendering/Nested/dialect declarations and extended positive consumers compiled with zero warnings; incompatible operands failed CS1503. The final finite language check expanded694 methods with numeric/CASE/row/lock/window/DML-CTE positive coverage and two expected numeric negative failures. Exact Types snapshot/conversion helpers, nullable-lifting friend expressions and an independent consumer also compiled with zero diagnostics. These are declaration checks, not executed algorithms or production implementations. |
| Actual runtime signature checks | Dapper.AOT CommandFactory/RowFactory and selected sync/async/stream/nonquery methods compiled. Contracts/metadata had zero warnings; bare csc with net11 references plus Dapper's net10 reference emitted two visible CS1701 framework-unification warnings, made nonfatal only in this signature experiment. It is not new native proof or a zero-warning overall claim. |
| LINQ alternatives | EF's runtime QueryCompiler path has an explicit native compilation gate. Three LinqToDB6.4.0 attempts respectively failed strict trim/AOT diagnostics, trimmed SqliteTransaction reflection, then trimmed SqlExt/AsyncFactory initialization after an explicit SQLite assembly root. Later diagnostic builds retained254 IL2026 and106 IL3050 warnings each. No successful LinqToDB native query is claimed and no universal impossibility is inferred. |

Database and native build processes used by these experiments have stopped. The
selected implementation route does not depend on running research services.

### Controlled cost comparison and its limits

The SQLite comparison used the same two parameters/two rows,1,000 warmups,
20,000 operations per round, seven rotated rounds and CPU affinity. First-campaign
median microseconds / allocated bytes per operation were: direct14.024/1832,
original static15.259/2104, original explicit bag15.982/2664, runtime bag15.893/2664,
object layout14.864/2024 and small full DSL15.935/4208.

A follow-up included typed cells: median15.015us/2072B, versus original explicit
bag17.210us/2664B; typed bind-only317.03ns/480B versus bag739.89ns/960B. Allocation
savings were592B per complete operation and480B per bind in those probes. Timing
variance was too wide for a strict speed ranking or parity claim. The final full
public wrappers, strict mapping and ownership guards were not all in those probes.
ORM-PERFORMANCE fixes future public-path comparisons, budgets and noisy-run rules;
those prospective gates have not passed merely because the research is promising.

## Source pins and inheritance

| Upstream | Pinned revision |
| --- | --- |
| jOOQ3.21.10 | `3c58109e7ab69772de75e640852935ee7e284177` |
| Dapper.AOT1.1.0 | `0e071bf05e54caecfa98c885b075fa3e247f3ecc` |
| Dapper2.1.100, original-bag control | `188094784256da61d7a37c43ea54c64213c2ce7c` |
| Npgsql11.0.0 | `4d174200ed48e3e3ab16419dbf84dd655da59de6` |
| EF/Microsoft.Data.Sqlite11.0.0 | `9e685c7a52d1a344d133a3d370e458db97417b3f` |
| MySqlConnector3.0.0 | `95875a195369f0dd804f63ded2f95da3fed59ec2` |
| LinqToDB6.4.0, diagnostic alternative | `82fbf0f91399cc8c9cea22d09dcae20e4d7568c6` |

Design source maps distinguish unchanged dependency reuse, algorithm adaptation,
C# representation changes and Korda-owned composition. Dapper.AOT's selected net10
runtime dependency group does not require Dapper; Dapper is a control dependency,
not a hidden default Execution dependency. Compiler/linker build tools and analyzer
private dependencies are not misrepresented as application runtime requirements.

## Retained second-round independent review and repaired seams

Independent execution, generation and Java/SQL owners reviewed other owners'
authored specifications; the coordinator reconciled shared decisions and inspected
existing product CI read-only. Findings repaired during this continuation include:

1. Ordinary SG output is not automatically input to Dapper's generator. The default
   emits direct runtime subclasses; public registrars and final-consumer roots fix
   the observed Native AOT library-initializer gap.
2. Invocation identity, lazy stream admission, scalar/row/dynamic registration,
   typed parameter visitation and projection-specific prebound readers are explicit.
   Empty-result runtime behavior is preserved rather than claiming unexecuted
   physical reader validation.
3. The command cleanup override covers failures before its factory return. It does
   not claim to intercept later upstream connection/transaction/timeout setters;
   supported providers prevalidate and require no concurrent caller resource mutation.
4. Physical/logical nested layouts, optional presence, child access, shared JSON
   budgets and whole-reader validation are consistent. Ordered collections require
   order terms, with ties explicitly unspecified; there is no hidden key-proof rule.
5. Rendering uses Contracts rules/visitor seams; concrete dialects depend inward
   on pure language/advanced/nested modules. Contracts and Nested friend-assembly
   access are explicit. Scalar degree/cardinality, returning scope and integer
   arithmetic/cast conversion representations are fixed.
6. SchemaModel is portable where source-linked; the analyzer and CLI have separate
   host/dependency boundaries. Generated table keys/registrars and physical versus
   AdditionalFiles modes have deterministic names and duplication behavior.
7. Existing product package validation originally expected one target archive and
   no NuGet dependencies. The plan now fixes candidate dependency staging,
   NW_DEPENDENCY_FEED/MANIFEST, exact owned/external pins, hashes, whole closure
   validation and dependency-first publication, preserving the old product branch.
8. The graph separates start from acceptance, adds actual rendering/schema/nested/
   provider/package inputs, and leaves all four mandatory profiles independently
   startable after Foundation. Packet commands and scopes are reconciled with it.
9. SqlType<T> carries its snapshot policy into Contracts capture, eliminating an
   impossible reverse Types dependency. Generated consumers preserve it through a
   public snapshotSource overload. Unknown structs are not assumed immutable, and
   mutable JSON T is privately copied with explicit serialization cost.
10. Execution owns one immutable closed-generic codec catalog; custom registrars
    copy provider defaults explicitly. Generated columns preserve read conversion
    IDs, optional presence uses Int64, and collection transport has a fixed owned
    UTF-8 carrier. No reader type is inferred from the first returned row.
11. Read-only inspection found that existing CI lacked MySQL/MariaDB service
    resources and could omit indirect ORM Action consumers after shared-source
    changes. ORM-CI now specifies exact resource/setup/cleanup, selection and
    classification patches plus regression fixtures; no product CI was changed.

This is scoped independent research/specification review, not independent product
acceptance or exhaustive coverage of the entire jOOQ implementation.

## Retained second-round revisions and document checks

| Repository/milestone | Confirmed revision and observation |
| --- | --- |
| Design main | `80746769f11874ae917e17a0f02f5ee47a3e250d` |
| Plan main | `911c9764d0bfe10e78862251b43fcf108a8696e8` |
| Historical first Design delivery | `0c5f2c20cca4e386ac8f18c7a3d4c777f7f985d5`; superseded execution choice, valid bounded first-phase observations retained |
| Historical first Plan handoff | `e74b80af1df5377f1af473925b2e1dfd5abae5f2` |
| Continuation opening/progress | Plan `fb0079f649611927ac48ecab6486e35f69cdea91` and `74ccb558cb533b3ea6ab88d07eb66fa4b1922562` |
| Published mature-reuse Design checkpoint | `b67317b2a89245fe82337b9b69e2748626ac67cb`; twelve formal Markdown files, no product code |
| Checkpoint Design local PR selection | Passed; zero checks selected for registered prose |
| Checkpoint Design GitHub CI | [Run46179904662](https://github.com/IzuSharp/Korda-Design/actions/runs/46179904662) succeeded at the b67317b2 checkpoint |
| Published detailed Plan checkpoint | `d99ee56b1ad2a8dc253df3d067d9224fdaa0da36`; all30 task packets replaced with concrete execution specifications |
| Plan checkpoint local PR checks | All five passed in24.41s, including48 CI self-tests,114 historical IDs and30 ORM IDs |
| Plan checkpoint GitHub CI | [Run46180878804](https://github.com/IzuSharp/Plan/actions/runs/46180878804) succeeded at d99ee56b |
| Second-round final Design revision | `8962dceda119d66eba00425a0500bcfcdb93553b`; closes snapshot/codec/finite-language seams and records the declaration checks; pinned by that round's Plan graph |
| Final Design local PR selection | Passed; zero checks selected for registered prose |
| Final Design GitHub CI | [Run46182696083](https://github.com/IzuSharp/Korda-Design/actions/runs/46182696083) succeeded at `8962dceda119d66eba00425a0500bcfcdb93553b` |
| Final substantive Plan revision | `5c6a646dabcef9a442de725d265af97b54056d43`; final Design pin, complete task seams and exact product-CI/package specifications |
| Final Plan local PR checks | All five passed in24.61s, including48 CI self-tests,114 historical task IDs and30 ORM IDs |
| Final substantive Plan GitHub CI | [Run46182875587](https://github.com/IzuSharp/Plan/actions/runs/46182875587) succeeded at `5c6a646dabcef9a442de725d265af97b54056d43` |
| PR descriptions | Both existing PR titles/bodies updated with the selected route, concrete specification content, bounded evidence, exact Design input and scope |
| Final file-purpose and link review | Design15 changed Markdown files; Plan42 changed formal Markdown/graph/schema/document-CI files. Relative links/fences valid; no raw research or product implementation files |
| Handoff-only follow-up | Records these observed substantive-head results without changing the accepted Design input or any task/graph/CI implementation; the latest [Plan PR Checks](https://github.com/IzuSharp/Plan/pull/39/checks) identifies its own exact head and result |

The first delivery's Plan full/PR checks passed five registered checks, including
48 CI self-tests,114 historical task IDs and30 ORM IDs. Historical GitHub runs
[Design46168738533](https://github.com/IzuSharp/Korda-Design/actions/runs/46168738533)
and [Plan46168697427](https://github.com/IzuSharp/Plan/actions/runs/46168697427)
remain historical evidence, not the current continuation's checks.

A file cannot contain the hash of the commit that first contains that exact file.
Recorded substantive revisions plus the current branch/PR head identify subsequent
handoff-only commits. Consult the existing PR Checks tabs for the exact current
head instead of treating any older recorded milestone as the latest revision.

## Historical first-phase observations

Retained earlier work includes the selected-source jOOQ semantic mapping; Java
SQL-only oracle with two34-assertion branches; five actual SQLite SQL assertions;
two11-assertion pure C# native runs plus negative generic compilation; eight native
offline schema-generation assertions and negative schema/typed-comparison cases;
and a bounded Dapper dynamic SQL/known DTO native check. These were not rerun merely
to increase counts. The first own-binder/projector architectural default is
superseded by the current mature-runtime decision.

## Completion and future product boundary

The shared-surface corrections, independent consistency review, final Design
publication/pin, substantive-head local/GitHub document checks and existing PR
descriptions are complete. This maintained handoff records the final delivery;
its metadata-only follow-up is checked on the latest PR head. Research condition A
is satisfied, and no unresolved research/specification blocker remains. The task
stops at the user's paired review. No further equivalent Native AOT experiment is
needed to choose a route, and no product implementation is authorized by this result.

After later explicit product authorization, read the then-current Korda rules and
begin ORM-FOUNDATION from the accepted immutable Design/Plan revisions. Complete
its actual shared contract/API/native data tests, then start the independent
module owners against that surface. Real four-profile integration, exact package
consumers, full public-path performance, supported-platform gates and independent
product acceptance remain future work. Only a separately accepted concrete cutover
and retirement scope can migrate or delete the old implementation.
