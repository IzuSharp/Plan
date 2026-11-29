# ORM-MULTIRESULT — ordered typed grids with bounded mature-source adaptation

Status: `planned_candidate`; `implementation_authorized=false`.

## Outcome, inputs and independent start

Implement C09 **0.4.0** ResultReader and typed multiple-result/cardinality facades
from the graph-pinned Design `execution-batch-results.md` sections 3–9. Reuse the
original Dapper.AOT RowFactory<T> and the static mapping/codec infrastructure.
Ordinary single-query/nonquery execution continues through the original Runtime.
The selected exception permits a small source-adapted ordered grid loop and
resource lease, with explicit upstream provenance and bounded corrections.

Start when ORM-FOUNDATION supplies exact C01–C09 declarations and deterministic
fakes. Acceptance requires ORM-EXECUTION and ORM-BATCH. Raw, the generator,
precompiler and each concrete driver are independent implementation workers;
real provider acceptance joins in integration/driver tasks. A representative
research native program does not authorize product implementation.

## Owned files and assembly direction

Own `src/Orm/Execution/MultipleResults/` and `tests/Orm/MultipleResults/` only.
Compile into the existing Korda.Orm.Execution assembly; add CI module
`orm-multiresult`, no new product package or project cycle. Core owns the shared
ExecutionCommand, ParameterTarget, IExecutionArguments, pending output and
IExecutionReaderLease contracts. Batch owns nonquery execution and an unmapped
reader lease. This task accepts Batch; Batch does not accept this task.

| File | Required responsibility |
| --- | --- |
| `ResultReader.cs` | Public typed surface; Ready/Reading/Exhausted/Completed/Failed/Disposed state and one active operation |
| `ResultReader.Read.cs`, `ResultReader.ReadAsync.cs` | Source-adapted typed buffered/First/Single loops; matching sync/async navigation |
| `ResultReader.Stream.cs` | One enumerator, no overlapping MoveNext/Dispose, early-row-exit advance, primary error preservation |
| `ResultSequenceContract.cs` | Strict declared rowset list versus all-Raw unknown arity; no command-index guessing |
| `SingleCommandReadLease.cs` | Direct public factory/reader acquisition and shared ownership seam for one ExecutionCommand |
| `ExecutionResultExtensions.cs` | ExecutionCommand QueryMultiple and 2-/3-list typed helpers |
| `BatchPlan.Results.cs` | Public QueryMultiple/QueryMultipleAsync and typed helpers for sealed partial BatchPlan |
| `ResultDiagnostics.cs` | Fixed missing/extra/busy/boundary failures, safe result ordinal context |
| `UpstreamNotice.md` | Exact upstream paths/commits/license and every intentional adaptation |

Do not expose SqlMapper.GridReader, an arbitrary runtime Type result overload,
untyped reflection Read<T>, DbDataReader, a live command or a mutable batch. Raw's
QueryMultiple facade forwards to this shared entry/result reader; no second Grid
implementation is permitted.

## Frozen public surface

Implement ResultReader's exact public declarations in Design section 3: Read<T>/
ReadAsync<T>, ReadFirst/ReadFirstOrDefault/ReadSingle/ReadSingleOrDefault and Async
counterparts, Stream/StreamAsync, Skip/SkipAsync, Complete/CompleteAsync, Dispose/
DisposeAsync, ResultIndex and IsCompleted. Complete is explicit success; Dispose
is resource release and does not publish output values. Complete is idempotent
after success. IsCompleted remains true after later disposal of a successfully
completed reader; it remains false for early disposal or failure. ResultIndex is
the next/current rowset ordinal, equal to the consumed count after exhaustion. Include these entry
facades (methods on BatchPlan are implemented by its partial class here):

```csharp
public static ResultReader QueryMultiple(this ExecutionCommand command, OrmSession session);
public static Task<ResultReader> QueryMultipleAsync(this ExecutionCommand command,
    OrmSession session, CancellationToken cancellationToken = default);
public ResultReader QueryMultiple(OrmSession session, BatchOptions? options = null);
public Task<ResultReader> QueryMultipleAsync(OrmSession session,
    BatchOptions? options = null, CancellationToken cancellationToken = default);
```

For ExecutionCommand and BatchPlan provide QueryMultiple<T1,T2> and
QueryMultiple<T1,T2,T3> returning `(List<T1>,List<T2>)` or the three-list tuple,
and Async overloads returning Task of that tuple. Exact parameters match the
untyped facade, with optional BatchOptions only for BatchPlan. Read every required
rowset in order, reject missing/extra rowsets, call Complete and return the tuple
only after success. Async operations preserve synchronous public capture/preflight
errors through a non-async outer facade; only provider completion is asynchronous.

ReadFirst requires at least one row and permits more; ReadSingle requires exactly
one; the OrDefault variants return default(T) on zero rows and SingleOrDefault
still rejects many. For nonnullable value T, T? annotation does not invent a
Nullable<T> carrier. Required database NULL is a codec failure, independent of
zero-row cardinality. These grid loops reuse the same upstream first/single
algorithm; ordinary single-command convenience terminals call original Runtime.

## Mature-source selection and bounded patches

Use these pinned primary sources; preserve license attribution in the product
implementation if adapting their code:

- Dapper.AOT 1.1.0 [`AotGridReader.cs`](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT.Analyzers/AotGridReader.cs): token rental, first-row Tokenize, typed Read and first/single semantics.
- Its [`ManualGridReaderTests.cs`](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/test/Dapper.AOT.Test/Integration/ManualGridReaderTests.cs): static factory integration candidate.
- Dapper 2.1.100 [`SqlMapper.GridReader.cs`](https://github.com/DapperLib/Dapper/blob/188094784256da61d7a37c43ea54c64213c2ce7c/Dapper/SqlMapper.GridReader.cs) and [`SqlMapper.GridReader.Async.cs`](https://github.com/DapperLib/Dapper/blob/188094784256da61d7a37c43ea54c64213c2ce7c/Dapper/SqlMapper.GridReader.Async.cs): ordered grid/reader lifetime reference.
- Dapper.AOT [`CommandFactory.cs`](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT/CommandFactory.cs): public direct command acquisition and typed argument binding.

Do not claim ordinary QueryMultiple interception is supported: the pinned analyzer
still diagnoses it, despite its embedded source implementation and manual tests.
Do not select a runtime-derived public GridReader exposing reflective overloads.
The actual strict net11 Native probe of WrappedDbDataReader produced IL2093 on
GetFieldType and GetProviderSpecificFieldType annotation mismatches. The selected
adapter acquires the provider reader directly and composes the RowFactory. It
must not suppress those warnings or inherit the rejected wrapper incidentally.

Record these intentional patches: async finally uses NextResultAsync; error
paths do not navigate again; primary exceptions survive secondary failures;
reader/owner/connection cleanup proceeds independently; resource ownership is
atomically taken exactly once; public reflection entry points are absent; output
publication waits for explicit successful completion. This is a maintained small
grid adapter, not a claim of zero Korda row loops or a replacement ORM runtime.

## Result attribution and mapping modes

Before admission classify the whole operation. A single Raw command/all-Raw batch
uses Mapping<T>.Get().BindRaw(services) for each actual requested rowset. An
all-declared command sequence with known zero/one rowset contracts uses strict
Bind(shape,services) and exact physical metadata validation. The caller's
SqlTemplates.Declare asserts the raw text has that contract; Korda does not parse
or prove it. A mixed unknown-arity Raw entry plus a strict Fluent result fails
KORM-GRID-BOUNDARY before any command creation or send. All mixed nonquery batches
remain allowed because they do not attribute rows.

Never apply one declared shape to all results or guess a rowset's command index.
A raw statement may emit zero/many rowsets; public DbDataReader does not provide a
portable command-boundary oracle. Merely comparing total arity at the end is too
late to justify mapping an earlier rowset. A future reliable provider boundary
extension is a separate contract, not an assumption in this task.

Normalize provider statuses with FieldCount==0 before choosing a rowset descriptor
or incrementing ResultIndex. Navigate them with normal error observation and
retain affected counts in the lease. A rowset with columns but zero rows is a real
rowset and returns an empty list. Do not tokenize an empty rowset or add a hidden
metadata query: the original first-row Tokenize boundary remains intact.

BindRaw matches actual names through the already emitted closed DTO/constructor
plan and provider BindRawReader<T>; it does not create arbitrary CLR types.
Ordinary Bind retains exact Fluent projection order/aliases/nullability and
explicit conversions. Missing mapping, schema mismatch and missing result ordinal
are different errors. Query<T> registration uses the new same-identity generated
registration rule; manual registration remains strict.

## Read, navigation and ownership algorithm

1. Validate session/entry/options, pre-cancellation and complete capabilities,
   available declared mappings, boundary contracts and typed parameter/output
   ownership before admission or provider-command creation. Single command follows C04; Batch uses
   its complete preflight/claim rules, including empty plan and consumed prefix.
2. Acquire IExecutionReaderLease through the single direct factory adapter or
   Batch.OpenReader. Pass explicit transaction and effective timeout. Open a
   closed borrowed connection and remember restoration; keep an open one open.
3. Establish Ready at the first column-bearing result; an empty source is
   Exhausted. ResultIndex is zero-based rowset ordinal, never command ordinal.
4. A Read/Skip/Stream acquires the reader's atomic active flag. Reject overlapping
   operations and repeated rowset consumption. Rent token storage once; on the
   first row call Tokenize once and then the original typed Read algorithm. Return
   token storage in all paths. Async forwards the effective cancellation token.
5. On successful EOF or early row-stream exit, call exactly one matching
   NextResult/NextResultAsync for navigation. Skip remaining rowless statuses.
   When the provider reader exhausts, call lease.FinishCurrent, then
   OpenNextCommand; a Sequential batch may supply the next reader. Never dispatch
   another command after a mapping/read/navigation/cancellation failure.
6. After all provider commands exhaust, enter Exhausted. Lease finishes current
   output staging/command cleanup, but holds session/owned transaction pending
   explicit Complete. Reading again is GRID-MISSING. An exact tuple's extra or
   missing result invalidates the operation and publishes no outputs.
7. Complete in unknown-arity mode drains/navigates remaining rowsets explicitly,
   observing their errors, then calls lease.Complete. Fixed-arity operations reject
   extras. Only successful Complete makes IsCompleted true and publishes staged
   outputs. CompleteAsync uses asynchronous navigation/cleanup/commit.
8. An operation error transitions Failed, calls Abort(primary), and rethrows the
   original object/stack. Abort attempts all cleanup independently; secondary
   failures are attached under KordaCleanupException. Never replace a mapping
   exception with a NextResult/Dispose exception from a finally block.
9. Early grid Dispose transitions Disposed, calls Abort(null), attempts owned
   rollback and resource cleanup, and discards outputs. It is idempotent after
   owned references are taken. It is not Complete; SQLite may execute trailing
   statements while disposing its reader and may suppress drain errors.

A row Stream wrapper is single-enumeration. Acquire its slot on first enumeration;
lazy creation alone reads nothing. The grid stays busy until EOF/Dispose; reject
concurrent MoveNext/Dispose and an external grid Dispose while an active read is
outstanding. A successful early row-enumerator Dispose advances to the next
rowset; an early whole-grid Dispose releases the operation. Combine distinct
cancellable method/enumerator tokens once and dispose only an owned linked CTS.
Cancellation before admission preserves Fresh; after admission claims remain
consumed. In-flight cancellation cannot prove no server effects.

## Exact failures and evidence-bearing tests

Use the shared error contract and no values/credentials in diagnostic context.
GRID-MISSING identifies an unavailable required rowset; GRID-EXTRA identifies a
rowset beyond fixed arity; GRID-BUSY rejects overlap; GRID-BOUNDARY rejects
ambiguous mixed attribution. Mapping failures keep MAP codes/provider causes.
Disposal-only failure throws the first cleanup error after attempting the rest.
Attached cleanup failures never imply that the operation succeeded or was rolled
back. Existing transaction ownership stays with the caller.

| Case | Required observable behavior |
| --- | --- |
| MR01 | DTO → scalar → empty DTO → another result, sync and async, correct result indexes and Tokenize counts |
| MR02 | An empty rowset has columns and consumes one ordinal; FieldCount==0 status does not |
| MR03 | Distinct per-result DTO mappings; Fluent strict order/aliases and Raw member-name binding remain different |
| MR04 | Missing and extra 2-/3-tuple results fail; no tuple or output slot is published |
| MR05 | First/Single/default empty/one/many and required/nullable NULL distinctions |
| MR06 | Full/partial row streaming, correct next result after break, single enumeration and overlap rejection |
| MR07 | Mapping failure plus NextResult/Dispose failure retains exact primary; no NextResult is attempted after mapping failure |
| MR08 | NextResult failure plus reader and owner disposal failures; all attempts occur once and secondary failures attach |
| MR09 | Async path uses NextResultAsync/DisposeAsync; sync path uses synchronous methods; repeat disposal is idempotent |
| MR10 | Initially closed connection restored closed, borrowed open remains open, session lease released once |
| MR11 | Failed initialization/reader creation releases command and connection; exception-setter guard does not erase primary |
| MR12 | Pre-cancel no admission/command; post-admission and during Read/NextResult cancellation consumes claims and aborts |
| MR13 | Whole-grid early dispose does not publish outputs or commit owned transaction; normal Complete does |
| MR14 | Actual SQLite trailing INSERT may run during early Dispose; late SQL failure is observed through explicit navigation |
| MR15 | Explicit procedure OUT/INOUT captured before command disposal and published after successful complete/cleanup |
| MR16 | Unknown Raw arity + strict Fluent result rejects before creation; caller-declared exact contract succeeds |
| MR17 | Native and Sequential Batch source transitions preserve per-entry binding and one lease; a failed first reader never dispatches next |
| MR18 | Empty Batch returns completed zero-result reader; positive tuple fails missing; disposed/pre-cancel still validated |
| MR19 | Existing transaction is never disposed/committed/rolled back; Atomic early disposal rolls back only its own transaction |
| MR20 | Consumer native executable uses static/generated mapping; no reflective fallback or trim/AOT suppression |

Use deterministic fault readers for paths real databases cannot reliably trigger.
The leaf itself is accepted with real Core/Batch peers and native deterministic
unit/protocol fixtures. A direct upstream SQLite driver/test-services fixture may
exercise real reader behavior without depending on Korda.SqliteDriver; label it
as a control, not accepted Korda provider integration. The real selected-provider
compositions must subsequently run on SQLite, PostgreSQL, MariaDB and MySQL under
the driver/Integration acceptance owners, including distinct DTO results and
parameter reuse. Pin package/server versions there; fake/control-only tests do not
accept a provider claim or the final candidate. The research prototype's exact executed subset and counts are in the pinned
Design, separated from these future implementation obligations.

## Verification commands, budgets and stop condition

```sh
python tests/Orm/MultipleResults/check.py --mode native
python tests/Orm/MultipleResults/check.py --mode native --provider sqlite
python tests/Orm/MultipleResults/check.py --mode native --provider postgres
python tests/Orm/MultipleResults/check.py --mode native --provider mariadb
python tests/Orm/MultipleResults/check.py --mode native --provider mysql
```

Foundation registers these selectors and builds the same Execution assembly with
strict trim/AOT warnings-as-errors. Actual Native execution is required; compiling
or publishing alone is not the gate. Keep native source/protocol exceptions
visible. Do not weaken prior 1.15×/+256 B compiled-Fluent performance gates or use
extra queries/transactions to make a benchmark look equivalent. Grid costs must
compare equal buffering, arity, mapping, connection and transaction work against
the reviewed direct-provider/typed-upstream baseline. New unmeasured throughput
claims remain unmeasured, not inferred from CanCreateBatch.

Stop this leaf after the typed/public contract, independent CI routing and native
deterministic lifetime/protocol cases pass with real Core/Batch peers and exact
license provenance. The real Korda provider-family Native paths are downstream
driver/Integration acceptance requirements, not reverse prerequisites for this
leaf. Do not make its default native action wait for Korda.SqliteDriver. Return signature disagreements to Foundation/core owner. Do not expand
into batching protocols, general SQL parsing, runtime code generation or a full
Dapper fork. Do not commit temporary research source/logs/binaries.


### Fixed CI fixture directories

The common native action runs deterministic fixtures and an optional direct
upstream SQLite/test-services control without an external service or an accepted
Korda SQLite driver. This is not a passing real Korda provider composition. Family-specific test-only owners are the more specific roots
`tests/Orm/MultipleResults/Native/Sqlite/`, `Native/Postgres/`, `Native/MySql/` and
`Native/MariaDb/`; their Actions are `orm-multiresult-native-{sqlite,postgres,mysql,mariadb}`.
The family Actions depend on the common leaf and selected real driver only.
`check.py --mode native` is the independent control/protocol suite; explicit
`--provider sqlite|postgres|mysql|mariadb` selects the corresponding downstream
Korda driver composition and requests only its required service. CI uses existing `eng/ci/impact.py` and `eng/ci/worker.py` routing, not a
new runner. The graph and ORM-CI packet define exact service injection and selectors.


### Typed mapping timing and result-kind clarification

ExecutionCommand.Result uses UnknownRaw/NonQuery/DeclaredSingle, with the exact
closed DeclaredExecutionResult<T> carrier defined by ORM-EXECUTION. Preserve an
explicit bound/compiled mapping; do not silently replace it with Mapping<T>.Get.
UnknownRaw plus known NonQuery entries is unambiguous Raw result mode; unknown
Raw plus DeclaredSingle is rejected. All NonQuery requires zero rowsets. The
nullable public DeclaredResult does not distinguish those states.

Untyped QueryMultiple cannot prebind the future Read<T> DTO. Validate all known
entry/parameter/output/result-kind contracts before dispatch, then perform that
requested T's static mapping lookup before reading its first row. A mapping error
at that stage aborts the already acquired reader and publishes nothing; it is not
a no-SQL guarantee. Two-/three-result helpers know all T values in advance and
prebind them before command creation. Known declared typed carriers also permit
preflight strict binding. The future native acceptance must test both timing
boundaries explicitly, including a throwing missing registration.
