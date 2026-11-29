# ORM-BATCH — explicit provider batching and repeated commands

Status: `planned_candidate`; `implementation_authorized=false`.

## Outcome, fixed inputs and independent dependencies

Implement ORM-C09 **0.4.0** from the graph-pinned Design, especially
`execution-batch-results.md` sections 1–7 and `implementation-spec.md`. Keep the
original Dapper.AOT 1.1.0 single-command executor. This task owns the bounded
native DbBatch coordinator, sequential fallback and batch-facing result-reader
acquisition; it does not implement a provider protocol or a new mapper.

Start after ORM-FOUNDATION provides compiled C01–C09 declarations, session/argument
fakes and the project registration. Implementation can proceed independently of
Raw, the precompiler, generators and provider leaves. Acceptance requires actual
ORM-EXECUTION, ORM-TYPES and ORM-RENDER. Provider integration is
accepted in the corresponding driver/integration tasks; each driver can exercise
this module without making the other database services prerequisites.

## Owned files and dependency direction

Own `src/Orm/Execution/Batch/` and `tests/Orm/Batch/` only:

| File | Required implementation |
| --- | --- |
| Source registration | Compile this leaf into the existing Korda.Orm.Execution assembly; register independent CI module orm-batch; no new product package/project or Raw/MultiResult dependency |
| `BatchPlan.cs`, `BatchOptions.cs`, `BatchResult.cs` | Exact public surface below; immutable copied entry array and one-use plan state |
| `BatchPreflight.cs` | Full profile/options/typed input/output/result-boundary validation before resource creation |
| `BatchAdmission.cs` | Session lease, plan/ordered entry claims, cancellation order and failure context |
| `NativeBatchExecutor.cs` | Direct DbBatch construction/configuration, target binding, nonquery and reader acquisition |
| `SequentialBatchExecutor.cs` | Original Dapper.AOT calls in entry order, plus original repeated-command API with batchSize=0 when layouts are homogeneous |
| `BatchTransactionLease.cs` | None/Existing/Atomic rules; owns only a transaction it creates |
| `BatchFailureContext.cs` | Immutable diagnostic facts, nullable counts and Unknown outcome; no values/credentials |
| `BatchReadLease.cs` | Implements the core IExecutionReaderLease without mapping rows; supplies Native/Sequential current-reader and command transitions |

Execution core owns ExecutionCommand, ParameterTarget, closed argument adapters,
OutputValue<T>, IExecutionReaderLease and session admission primitives. This leaf
has no acceptance dependency on MultipleResults or Raw. MultipleResults accepts
this leaf, owns ResultReader and the source-adapted grid loop, and implements
`MultipleResults/BatchPlan.Results.cs` for the shared `public sealed partial class
BatchPlan`. It consumes this leaf's unmapped reader lease. These are independent
ownership/test boundaries inside one assembly, not circular project references.
Provider modules implement the shared batch/default-timeout hooks; this module
does not switch on assembly names or use reflection. Raw returns the same
ExecutionCommand and does not need a Batch dependency.

## Public and internal surface

Implement the exact BatchTransport, BatchTransactionMode, BatchExecutionKind,
BatchOutcome, BatchOptions, BatchCommandResult, BatchResult and BatchPlan declarations
in the pinned Design. In addition provide this convenience constructor:

```csharp
public static BatchPlan Repeat(RenderedMutationTemplate template,
    IReadOnlyList<ParameterValues> argumentSets);
```

Repeat snapshots the sequence once and binds each immutable argument set against
the same template; variable list arity must match that template. It does not read
an arbitrary IEnumerable twice, discover arbitrary object members, or execute a
statement during construction. Raw repeated SQL can create ordinary
`session.Command(sql, args)` entries with identical SQL and call Create; no new
Raw-specific executor is permitted.

Use an internal immutable `PreparedBatch` containing effective provider/profile,
selected transport, effective nonnegative timeout, effective transaction mode and the copied
ExecutionCommand references. Do not copy frozen request values into a global cache.
Use a `BatchOperationLease` for the session lease, opened-connection flag, owned
transaction, DbBatch/reader resources and output staging. Retain no request state
after completion/failure/disposal.

The entry binder must accept `in ParameterTarget`. DbBatchCommand has its own
parameter collection. It must never use `UnifiedCommand.Command!`, construct the
upstream internal UnifiedCommand, move attached DbParameters from a temporary
DbCommand, or rewrite user SQL/parameter names. Typed provider parameter factories
are reused exactly as for ordinary execution.

## Ordered implementation algorithm

1. Create validates/copies entries and rejects nulls and duplicate reference
   identity. Repeat uses each frozen ParameterValues once. Neither operation
   claims a session or creates a DbCommand/DbBatch.
2. Execute/QueryMultiple perform public argument checks, session disposed check
   and pre-cancellation, then full available entry/profile/value/codec/result-kind/output/options
   preflight (future Read<T> DTO timing is owned by ORM-MULTIRESULT). A known invalid entry at index N prevents all earlier sends.
3. Validate entry output-slot uniqueness and single use. Reject a strict Fluent
   result mixed with an unknown-arity Raw entry in QueryMultiple (GRID-BOUNDARY).
   UnknownRaw plus NonQuery uses Raw mode; all known DeclaredSingle/NonQuery
   contracts use strict order. Keep the result-kind discriminant and explicit
   closed mapping carrier; nullable DeclaredResult is not enough. Execute may naturally mix Fluent mutations and Raw nonquery commands.
4. Empty plans perform the same non-I/O argument/options/capability/transaction
   preflight and pre-cancel/disposed checks, then CAS-claim the plan without a
   session execution lease and complete it with zero commands/count. Reusing that
   empty plan still fails. No connection opens. Kind records its selected route
   only; no native or sequential command was dispatched. A positive-arity tuple
   over an empty grid fails as missing results.
5. Select ProviderBatch for Auto when supported, otherwise Sequential. NativeRequired
   without capability fails before creating any resource. Sequential is observable
   in BatchResult and failure context; never report it as one network round trip.
6. Resolve transaction mode: null selects Existing iff the session has one,
   otherwise None. Explicit None with a transaction, Existing without one, and
   Atomic with an existing transaction all fail preflight. Existing never changes
   caller transaction ownership. Atomic creates one local transaction only after
   admission. Known nontransactional statements are rejected; arbitrary Raw text
   remains a caller semantic escape with documented database implicit-commit limits.
7. Resolve timeout: explicit batch/entry values must be nonnegative and consistent.
   Otherwise use the session/provider configured default. Native batching has one
   timeout, not independent per-entry budgets. Do not inherit MySqlBatch's default
   property value zero when the session's command default is finite. No hidden
   end-to-end timer changes CancellationToken semantics.
8. Acquire the session lease; CAS the plan Fresh→Claimed, then entries in order.
   If an entry race fails, send nothing. Already claimed entries stay consumed,
   unclaimed entries stay fresh, the plan is Failed, and the session lease is
   released. Record only failed index/claimed count. Do not roll back claims or
   hold multi-plan locks. A new invocation requires new entries.
9. Recheck cancellation after admission. Admission-before-dispatch cancellation
   consumes already claimed entries, records NotSent, creates/sends no command,
   and releases the lease. Before-admission cancellation leaves entries fresh.
10. Open a closed borrowed connection and record restoration ownership. Native:
    create DbBatch, assign its exact connection/transaction/timeout, then create
    one command per entry, set exact Text/StoredProcedure type, and bind with
    ParameterTarget. Add each fully constructed command once. Keep CanPrepare=false
    on the existing MySQL/Maria text transport; do not enable error barriers.
11. ExecuteNonQuery/ExecuteReader and async variants call the provider API once
    per native batch. Async passes the effective caller token. Read-result APIs
    transfer reader/resource ownership to ResultReader and retain session/transaction
    lifetime. No background worker converts SQLite synchronous calls into async.
12. Sequential execution uses the original Dapper.AOT public command runtime.
    Homogeneous Repeat may call its array overload with batchSize=0, explicitly
    avoiding the incomplete original native-batch path. In heterogeneous sequential
    execution invoke each original typed command in order under the one outer
    session/transaction lease; do not reacquire the public session terminal lease.
13. Preserve total/per-command count availability. Native provider totals retain
    their integer/sentinel. PostgreSQL per-command counts come from that actual
    BatchCommand; MySQL/Maria per-command counts are null because upstream returns
    constant zero. Sequential totals are checked sums only when every count is
    nonnegative; otherwise total is null and individual driver sentinels remain.
14. Stage output values only on successful completion. Commit only an owned Atomic
    transaction, then complete cleanup, then publish output slots. Existing returns
    with the transaction still caller-owned/uncommitted. Premature grid disposal or
    failure rolls back only an owned transaction and never publishes outputs.
15. On failure retain the original exception and stack. Attempt rollback, reader,
    command/batch, transaction and connection cleanup independently, append secondary
    failures under KordaCleanupException, and release the session lease in all cases.
    The first cleanup-only failure is thrown after attempting remaining cleanup.

## Source reuse and exact exclusions

Read Dapper.AOT `CommandT.Batch.cs`, `CommandT.Execute.cs`, `CommandFactory.cs` and
`UnifiedCommand.cs` at `0e071bf05e54caecfa98c885b075fa3e247f3ecc`. Native DbBatch
methods do not set Command's transaction/timeout; async arrays do not open a closed
connection, List/IEnumerable async routes are sequential, and sub-batching is TODO.
Do not call a different overload and assume those gaps disappeared. Positive
batchSize is not used as a promised partitioner.

Read NpgsqlBatch/NpgsqlBatchCommand/BatchTests at
`4d174200ed48e3e3ab16419dbf84dd655da59de6`; MySqlBatch/MySqlBatchCommand/
ConcatenatedCommandPayloadCreator/BatchTests at
`95875a195369f0dd804f63ded2f95da3fed59ec2`; and SqliteCommand/SqliteDataReader at
`9e685c7a52d1a344d133a3d370e458db97417b3f`. Microsoft.Data.Sqlite provides text
multiple results but not DbBatch. MySqlConnector performs its own safe parameter
serialization and packet splitting; no Korda literal substitution is permitted.
A connection-local transaction is not the same as portable implicit batch atomicity.

Do not implement multi-row SQL INSERT, COPY, LOAD DATA or a bulk transfer protocol
here. Preserve their language/provider extension ownership. Do not make automatic
retry, pipelining, parallel execution of entries, command pooling or PreparedStatement
cache behavior part of this task.

## Error codes and observable outcomes

Use InvalidOperationException/ArgumentException according to the existing C04
convention, with full codes under Data["KordaCode"]. Preserve provider and
OperationCanceledException types. Add these stable reasons:

| Code | Exact condition |
| --- | --- |
| KORM-BATCH-ENTRY | Null/duplicate entry or a plan/entry already claimed; metadata identifies ordinal only |
| KORM-BATCH-OPTIONS | Inconsistent timeout, invalid mode, wrong existing transaction or Atomic ownership conflict |
| KORM-BATCH-CAPABILITY | Required native batching or parameter creation is unavailable |
| KORM-GRID-BOUNDARY | Unknown Raw rowset count cannot be mixed with a strict declared Fluent result |
| KORM-EXEC-OUTPUT | Invalid/duplicate/consumed output destination or premature output Value access |

A failure context identifies actual transport, dispatch-started flag, known failed
index, confirmed counts and outcome. Before-send failures are confirmed NotSent.
Successful owned rollback can record RolledBack; an unsuccessful/unknown rollback,
network loss or commit uncertainty records Unknown. In-flight cancellation/timeout
does not prove the server did nothing. MySQL/Maria cannot supply precise per-entry
counts just because DbBatchCommand exposes a property. Do not parse exception text
to guess an ordinal. None still permits Npgsql's server implicit transaction.

## Required positive and negative acceptance

Run the real Dapper runtime in fake tests; do not copy its executor into the fake.
Every test ID has deterministic expected observations. Leaf acceptance uses the
real Core/Types/Rendering peers plus native deterministic protocol suites; it does
not wait for a Korda provider implementation. BA16–18 and the complete cross-leaf
variants of BA19/22/24 are provider/MultipleResults/Integration acceptance duties
when their real peers exist. They remain mandatory for the final candidate.

| ID | Required result |
| --- | --- |
| BA01 | Empty Execute returns count0, empty commands and no Create/Open/lease; cancellation/disposed session still fails |
| BA02 | Null/duplicate identities rejected before resources; caller array mutation after Create has no effect |
| BA03 | Wrong profile/codec/value in last entry prevents all prior dispatch; one-use flags still fresh |
| BA04 | Plan reuse and entry reuse fail; two plans racing for one entry never both dispatch it |
| BA05 | Race on entry N consumes claimed prefix only; zero sends; suffix fresh; failed plan cannot execute again |
| BA06 | Pre-admission cancel preserves entries; post-admission/pre-send cancel consumes claims, sends0 and releases lease |
| BA07 | Auto/NativeRequired/Sequential select exactly the documented route; unsupported native never silently falls back |
| BA08 | Same SQL/three sets creates isolated parameters; original source arguments can mutate after capture without changing values |
| BA09 | Different SQL and repeated names retain independent values; Fluent mutation+Raw UPDATE use the same binder/entry contract |
| BA10 | Existing transaction object assigned exactly; caller retains commit/rollback/dispose ownership |
| BA11 | Atomic creates/commits once; failing middle statement rolls back owned transaction; Atomic with existing tx rejected preflight |
| BA12 | None with existing tx rejected; default selects Existing/None without creating a new transaction |
| BA13 | Null timeout retains configured default; 0 is unlimited; 7 passed; conflicting/negative timeout rejected |
| BA14 | Bind/create/reader/execute faults dispose every created owner once and restore initially closed/open connection state |
| BA15 | Primary failure survives reader/owner/rollback/close failures; all cleanup attempted and attached in order |
| BA16 | Npgsql actual native batch succeeds, enlists, reports available counts and default implicit rollback; no error barriers added |
| BA17 | MySQL and Maria actual native batch succeeds; explicit transaction works; original Dapper native transaction gap is a negative witness |
| BA18 | SQLite native requirement rejected; Auto sequential succeeds with transaction rollback and no network/async claim |
| BA19 | Mixed-grid unknown Raw/strict Fluent rejected before command creation; all-Raw and fully declared result sequences work |
| BA20 | Provider error after possible dispatch/commit/rollback uncertainty is Unknown; no retry or invented confirmed prefix |
| BA21 | OUT/INOUT stage after completion, publish after cleanup/owned commit; early stop/error/cancel never publishes |
| BA22 | Native scalar/typed closure/nullable codecs execute; no reflection fallback or compiler assembly in runtime deps |
| BA23 | Homogeneous sequential Repeat uses original runtime with batchSize0; per-command negative sentinel does not become a fake sum |
| BA24 | Unmapped reader lease transfers once to a deterministic consumer, retains session ownership and ends only at Complete/Abort; actual ResultReader composition is accepted by MultipleResults/Integration |

Actual provider tests are downstream family Actions, not prerequisites of this
leaf acceptance. They use disposable per-profile services. MySQL and Maria remain
separate cells. Test optional prepared/error-barrier/import behavior only if another
explicit task adds those capabilities; this task must not accidentally enable them.

## Commands, module selection, performance and stop

Create `tests/Orm/Batch/check.py --mode native` for the contract/fault executable,
then driver selection through `--provider postgres|sqlite|mysql|mariadb`. These
commands publish and run net11.0/linux-x64 with warnings-as-errors and inspect
dynamic code support. The default runs deterministic protocol fixtures and may
use a direct upstream SQLite driver with test services as a control, without the
Korda.SQLiteDriver peer. Explicit --provider selects the downstream real Korda
provider composition; fakes/control fixtures alone do not accept that matrix. The scripts are future product files, never document-CI jobs.

```sh
python3 tests/Orm/Batch/check.py --mode native
python3 tests/Orm/Batch/check.py --mode native --provider postgres
python3 tests/Orm/Batch/check.py --mode native --provider sqlite
python3 tests/Orm/Batch/check.py --mode native --provider mysql
python3 tests/Orm/Batch/check.py --mode native --provider mariadb
python3 eng/ci/impact.py origin/main --output artifacts/orm-batch-plan.json
```

Register `orm-batch` with actual Core/Types/Rendering dependencies and its own
source/test roots. A provider leaf selects only its service consumer; shared
Batch changes reach all real registered consumers. Ordinary document edits do not
start these commands. Keep the established P8/P9 compiled gates unchanged. Measure
new native/sequential batch paths against equivalently configured direct DbBatch
or original sequential Dapper controls, keeping transaction, timeout, affected
counts, error/cleanup semantics and payload cardinality equal. Report per-batch
allocation and per-command scaling, plus actual driver submission counts; do not
claim packet count from elapsed time. Final numeric gates live in ORM-PERFORMANCE.

Stop this leaf after C09 signatures and its native deterministic/unit obligations
pass with real Core/Types/Rendering. Selected real Korda provider/family Native
gates are accepted downstream by each driver/Integration, not a reverse dependency
from Batch onto those drivers. Direct upstream controls are labelled as such.
Do not publish, cut over, delete historical code or broaden the public protocol.
Changes to shared signatures return to the Foundation owner before consumers change.


## Exact unmapped reader seam and task direction

BatchPlan is a sealed partial class. This leaf implements Create/Repeat/Execute/
ExecuteAsync and these internal members; the public QueryMultiple methods are
implemented in MultipleResults/BatchPlan.Results.cs and accepted by that task.

```csharp
internal IExecutionReaderLease OpenReader(OrmSession session, BatchOptions options);
internal Task<IExecutionReaderLease> OpenReaderAsync(OrmSession session,
    BatchOptions options, CancellationToken cancellationToken);
```

IExecutionReaderLease is fixed in ORM-EXECUTION. OpenReader performs full grid
preflight (including mixed-result ambiguity), admission/claims, connection and
transaction setup, then creates the provider batch reader or the first sequential
command reader through IExecutionArguments.CreateCommand. It returns a resource
owner, never an exposed mutable DbBatch or reflective GridReader. An empty plan
returns a zero-command lease whose Reader is null. Acquisition errors run the same
complete cleanup and claim/failure policy as nonquery execution.

MultipleResults alone performs Read/NextResult rowset navigation. After its
NextResult reports no further result on the current provider reader, it calls
FinishCurrent: capture typed output values while the provider parameters are
alive, dispose that reader and its command/batch independently, and retain the
session/transaction/output staging. Native mode finishes every entry's outputs at
this point. Sequential mode finishes only its current entry, then OpenNextCommand
may create and execute the next frozen entry on the same lease/transaction.
OpenNextCommand never calls NextResult and never skips an unread current command;
FinishCurrent never reads rows or commits. The public ResultReader keeps the
ordering/active-reader state and normalizes rowless statuses.

Complete requires all commands exhausted, performs owned commit and remaining
cleanup/connection restoration/session release, then publishes pending outputs.
Abort/Dispose attempts owned rollback and all cleanup, marks the claimed entries
failed and discards pending outputs. The batch's DbBatch/DbCommand result counts
must be captured before their owner is disposed. A provider reader failure cannot
be changed into a successful BatchResult or a later command dispatch.

Test this seam with fake readers and typed argument fakes without referencing
MultipleResults. Its actual row mapping and tuple/cardinality tests belong to
ORM-MULTIRESULT. This preserves independent start/accept edges in graph and CI.


### Fixed CI fixture directories

The common native action runs deterministic fixtures and an optional direct
upstream SQLite/test-services control without an external service or an accepted
Korda SQLite driver. The control is not a passing Korda provider composition. Family-specific test-only owners are the more specific roots
`tests/Orm/Batch/Native/Sqlite/`, `Native/Postgres/`, `Native/MySql/` and
`Native/MariaDb/`; their Actions are `orm-batch-native-{sqlite,postgres,mysql,mariadb}`.
The family Actions depend on the common leaf and selected real driver only.
`check.py --mode native` is the independent control/protocol suite; explicit
`--provider sqlite|postgres|mysql|mariadb` selects the corresponding downstream
Korda driver composition and requests only its required service. CI uses existing `eng/ci/impact.py` and `eng/ci/worker.py` routing, not a
new runner. The graph and ORM-CI packet define exact service injection and selectors.
