# ORM-PERFORMANCE — finite, attributable public-path measurements

Status: `planned_candidate`; product implementation is **not authorized**.

## Consumer archive

Use the [single public package boundary](ORM-PACKAGE.md#public-release-boundary).
Record the exact `Korda.Orm` archive and its input fingerprint for public
consumer evidence. The per-component fixtures and four provider profiles remain
independently verifiable. Final consumer examples use one Korda.Orm reference.

## Fixed question, inputs and dependencies

Measure the accepted C# implementation's additional construction, rendering,
binding, strict mapping and invocation-policy costs relative to the mature
execution controls. The default architecture is already fixed: Dapper.AOT 1.1.0
runtime + typed-layout factory + generated mappings, with the fixed Fluent
compile-time route and C09 extensions from contracts 0.4. This task verifies the separate path budgets;
it does not choose a new executor or restart historical C++ optimization work.

Read the graph-pinned Design implementation-spec, mature-execution, validation,
execution-aot, compile-time-design, compile-time-validation and ORM-C03 through
ORM-C08/ORM-C09. Pin the product revision, .NET SDK/runtime,
Dapper/Dapper.AOT, three drivers, four actual server versions and release options
before the campaign. Research figures in mature-execution are mechanism evidence:
the small prototypes did not include the full public session lease, frozen values,
strict generated mapping or final one-occurrence-per-parameter policy. Do not paste
those figures into a product performance acceptance report.

Start after ORM-FOUNDATION to build fixtures and harness. Final acceptance requires
ORM-INTEGRATION's real implementation and every corresponding correctness lane.
The compiler correctness/coverage result from ORM-PRECOMPILE-VERIFY is mandatory
through that integration gate. Harness readiness does not accept performance.
jOOQ/GraalVM is a separately labeled
language/runtime reference; it is not the .NET execution baseline.

## Files and exact harness roles

Own `benchmarks/Orm/` and its maintained README only. Do not edit product providers,
DSL, generator or shared contracts to hide a result; return fixes to their owners.
Foundation/CI own project registration. Required files:

| File | Fixed responsibility |
| --- | --- |
| `Korda.Orm.Benchmarks.csproj` | net11.0 Native AOT executable, pinned product/driver/control references, Release and warning policy |
| `Program.cs`, `Options.cs` | Closed CLI parser, explicit profile/mode/workload/campaign/connection-env/output options |
| `Fixture.cs` | Deterministic data and expected checksums; setup/reset outside measured intervals |
| `Workloads.cs` | The fixed workload table below; creates one logical scenario consumed by every comparable path |
| `Paths/DirectDriver.cs` | Direct typed parameter/reader lower-bound control |
| `Paths/OriginalStatic.cs` | Concrete DTO original Dapper.AOT calls and generated-coverage assertion |
| `Paths/OriginalBag.cs`, `RuntimeBag.cs` | Fresh explicit-entry bags, no object template; same actual generated row factory body for attribution |
| `Paths/RuntimeLayout.cs` | Infrastructure-only known-layout control, deliberately separate from public product endpoints |
| `Paths/PublicPreRendered.cs` | Template.Bind(values).ToList(session), fresh BoundCommand each iteration, full validation/lease/strict mapping |
| `Paths/PublicFluent.cs` | Actual Query construction + public ToList/ToListAsync; same SQL/result as its controls |
| `Paths/ManualTypedDapper.cs` | Handwritten SQL, readonly typed arguments and original Runtime CommandFactory/RowFactory with the same mapping/codec work as the compiled control |
| `Paths/PublicCompiled.cs` | Original public fixed Fluent source compiled in Require mode; full capture, validation, session admission and mapping in the timer |
| `Paths/PublicFinite.cs` | Bounded structural branches with selectors/captures evaluated in their original order; actual selected generated plan executes |
| `CompilationScale.cs`, `BuildMeasurements.cs` | Deterministic 16/128/1024-site consumers, generated-code/native size, clean/no-op/edit builds and invalidation measurements |
| `Measurements.cs` | Warmup, rotation, counters, timer, result sink and immutable sample output |
| `Summary.cs` | Round-level paired ratios, median/min/max, confidence interval and budget classification |
| `manifest.json` | Fixed workload/sample/budget definitions, schema version1 and source/toolchain pins |
| `run.py` | Builds explicit native consumer, runs bounded campaigns, validates sample schema and emits summary |
| `README.md` | Commands, interpretation, environmental limitations and accepted concise conclusions |

The manifest is version-controlled before implementation measurement. Temporary
samples, full logs, databases, profiler traces and binaries stay out of Design/Plan;
maintain only meaningful summaries and reproduction instructions. Source-derived
control factory bodies retain attribution and the upstream pin.

## Comparable paths and what is inside the timer

Every execution path uses the same already-open connection, SQL text, physical
parameter count/order/types/values, DTO shape, row count, buffer mode, preparation
state and fixture. Initial campaign disables pooling/auto-prepare/command recycling.
Runtime shapes have no global template cache. Compiled immutable plans and their
bounded live-session/provider/profile/layout-specific prepared writers are part of
the declared architecture; report cold preparation and steady reuse separately.
A separate
pool-open lane reports connection acquisition and is not mixed into query costs.

| ID | Timed path | Construction boundary |
| --- | --- | --- |
| P0 | Direct driver command, typed parameters, reader and DTO materialization | Create/dispose command/reader each operation; known SQL, same parameter values and DTO constructor |
| P1 | Original Dapper.AOT concrete Query<User> with static argument object | Create the tiny anonymous/static argument object per call; generated call must be intercepted |
| P2 | Original Dapper.AOT concrete Query<User> with explicit bag | Create/add a fresh bag per call, then execute |
| P3 | Explicit mature Runtime + same explicit bag | Same bag creation and same emitted User row-factory body as P2 |
| P4 | Explicit mature Runtime + prebound layout | Known layout/value cells; full command creation/binding/reader cleanup, but no public session/consumption wrapper |
| P5 | Public pre-rendered Korda path | Frozen template/ParameterValues are outside timer; Bind creates a fresh single-use BoundCommand inside timer; ToList runs the actual session/strict mapping path |
| P6 | Public full Fluent Korda path | Construct the fixed AST and captured/frozen values, render, bind and execute inside timer |
| P7 | Handwritten SQL + original Dapper.AOT Runtime with direct typed arguments | Same physical parameter types, codec/copy obligations and strict DTO schema/getter work as P8; no AST, bag or compiler runtime; full command/reader cleanup |
| P8 | Public compile-time Fluent Korda path | Write the normal Fluent source; Require manifest proves it was compiled; evaluate original runtime values/captures, validate, enter the real OrmSession and return DTOs inside timer |
| P9 | Public finite dynamic compiled path | Evaluate a runtime selector and only its selected branch's values, choose a bounded compiled variant and execute the same public lifecycle |

P4 helps attribute the policy adapter; it must never be labeled the public product
result or used to pass P5's budget. P5 includes every declared Korda preflight and
lease cost. A BoundCommand is never illegally reused to improve a number. P1 has
finite statically known shapes; dynamic-cardinality workloads use P2/P3 as their
original-library controls, not an invented infinitely generated static baseline.

P8 is the fixed-query performance target. Its primary control is P7, with the same
row-name/type/null validation, physical types, snapshots/copy policy and returned
DTOs. Do not repeat the research control mistake of omitting schema-name checks
from the handwritten mapper: the resulting reader metadata allocation would be
misreported as DSL overhead. P0 may use known reader ordinals, but label that
omitted mapping preflight. P8 must use CompiledQuery/CompiledCommand and the real
session lifecycle; an infrastructure-only generated factory cannot pass its gate.
P6 remains explicitly Runtime or precompilation Off so the compiler cannot erase
the work that lane is meant to measure. P9 is finite selection, not arbitrary
runtime graph construction; record its exact variant count and chosen mask.

For original paths, inspect generated code and fail setup if the expected call
was not intercepted. Elevate the reviewed DAP non-generation diagnostics as
ORM-EXECUTION specifies. Do not benchmark a vanilla Dapper fallback by accident.
Use a dedicated generated factory shared by P2–P4 to isolate binding-path costs;
P5/P6 use the actual generated strict product mapping and are labeled accordingly.
P7/P8/P9 use equivalent actual strict mapping code. Direct Runtime calls in P7 do
not require Dapper's call-site generator; their concrete factories and absence of
SqlMapper fallback are inspected directly.

## Fixed datasets and workloads

SQLite uses a unique file, not an in-memory replacement, one already-open
connection and no timed setup. Create users with IDs1..1000, name
`user-` plus invariant five-digit ID, age NULL for multiples of5 and otherwise
`18 + (id % 50)`, active=1 except multiples of3, and department_id=1+(id%8).
Create departments1..8 with invariant `department-<id>`. Server lanes use the same
logical values and equivalent profile SQL. The small canonical five-user fixture
is retained separately for contract regression tests, not mixed with these samples.

| Workload ID | Exact operation / expected output | Applicable paths |
| --- | --- | --- |
| W00/W01/W02/W10/W100 | `id >= first AND id < last ORDER BY id`, first=1, last=1/2/3/11/101; return0/1/2/10/100 User rows, two parameters | P0–P6; original static P1 is the primary budget control |
| W-PRED | Four predicate masks: active=1 always, optionally age>=20 and name=user-00001; rotate mask by operation index modulo4 | P0–P6, with four inspected concrete P1 shapes |
| W-IN0/1/16/256 | `id IN (frozen list)` using IDs1..n; n=0/1/16/256, empty=false; sorted IDs exactly1..n | P0/P2/P3/P4/P5/P6; one physical parameter per list element |
| W-REPEAT | `(id=@p0 OR id=@p1)` with one logical slot1 emitted twice | Two physical parameters in every compared path, one returned row |
| W-JOIN | Users1..100 left join their departments, ordered by id |100 known JoinedUser DTOs; same aliases/getters and null policy |
| W-AGG | GROUP BY department_id, count and max(age), ordered by department_id |8 known aggregate DTOs, exact direct-driver expected values |
| W-NESTED | Eight department envelopes with fixed ordered child tuples and the accepted nested decoder | P0/P5/P6 only; each profile's approved SQL and byte budget, never compare unordered versus ordered SQL |
| W-SHAPE | Alternate the four W-PRED shapes with no cache; new template each operation | P6 and a separately labeled render-only lane |
| W-PAYLOAD | Two pre-captured text values of1 byte and1,048,576 bytes with otherwise identical AST/SQL type | Render-only: values must not enter SQL, template fingerprint or template-owned allocation |
| W-STREAM | Read100 rows completely, then a separate early-break-after-one scenario | Public StreamAsync and same mature/direct async streaming semantics; each enumeration disposed |

Apply P7/P8 to every statically shaped W00/W01/W02/W10/W100, W-REPEAT,
W-JOIN/W-AGG and the supported fixed nested/stream cases. Apply P9 to W-PRED with
exactly four bounded masks and compare each mask with the matching P7 SQL/layout.
Expanded IN/VALUES arities compile only when the fixture explicitly declares the
finite set; runtime unbounded arity is P6, not a secretly unbounded generated cache.
SQL array/JSON parameters with fixed SQL structure are their own typed fixed
workloads and must not be substituted for expanded-list semantics.

Add `W-COMPILE-16`, `W-COMPILE-128` and `W-COMPILE-1024` outside query timing.
Generate the exact site count from one committed fixture template, with stable
logical paths, fixed DTO/parameter shapes and deterministic structural constants.
Include both repeated identical plans eligible for deduplication and distinct
plans. Record admitted variants/profiles and total SQL bytes, so a small source
count cannot hide a large expansion. This is a scale test, not the SQL coverage
denominator; ORM-PRECOMPILE-COVERAGE owns the latter.

Do not execute unsupported profile/workload combinations by silently changing their
semantics. Report the already-approved capability rejection; required integration
coverage must separately confirm it. Arrays/nested/JSON are not compared against
a scalar-only baseline while claiming the same work.

## Isolated measurements and state boundaries

Use separate explicit operations rather than subtracting unrelated full-query
means. The isolated lanes are:

1. Construct immutable AST/captured values, without render or driver.
2. Render a prebuilt AST with a fixed RenderShape, without values or driver.
3. Bind frozen ParameterValues to a pre-rendered template and create its invocation.
4. Convert a known layout to an original explicit DynamicParameters bag.
5. Create/bind/dispose a driver command without executing it, separately for bag
   and typed layout. Include fresh bag creation in its named lane and provide the
   conversion-only lane above, so totals are interpretable.
6. Tokenize a real reader's first valid row and then map subsequent rows through
   the actual factory, measured only in a dedicated fixture with correct reader
   lifetime. Label the row-only fixture separately; never claim subtraction of
   full-driver time isolates mapping perfectly.
7. Shared ParameterCapture for primitive, nullable and mutable payload types,
   separately from prepared typed writer validation/addition. Count snapshots and
   enforce their original source positions before timing; never recapture during
   binding. Driver-required boxing is recorded separately from DSL carrier objects.
8. Trusted generated schema initialization: cold first access and warm barrier
   checks. Use the direct generated descriptor touch. The research native
   RunClassConstructor alternative allocated32 B/call and must not be assumed free.
9. Compiled plan/writer preparation for a fresh session/catalog/profile versus
   reuse within the same live session. Validate that a changed identity cannot
   reuse the old writer; do not amortize cold work without reporting it.

P5 deliberately starts from the pre-captured ParameterValues defined in its path:
their earlier capture is outside that lane's timer, while Bind, required
validation, strict mapping, lease and disposal remain inside. P6 includes its
original capture/snapshot and all query construction inside the timer. Do not
move any additional required work outside either declared boundary to improve a
result. Pre-captured values in render-only lanes answer a separate question.
The same restriction applies to P8/P9: source capture/snapshot/guards and public
session admission stay inside the timer. Static SQL/physical layout and immutable
generated result plans are outside because the build genuinely produced them.

## Bounded measurement algorithm

1. Validate result count, every DTO field and a deterministic checksum for every
   scenario/path before any timing. Run integration negatives first; do not time
   an incorrect or fallback path. Reset any mutation fixture outside timed loops.
2. Build native Release once per exact campaign revision. Assert dynamic code is
   unsupported and record publish options, executable byte count, CPU, affinity,
   OS/kernel, memory limit, SDK/driver/server versions and relevant connection
   options. Redact credentials/connection strings. Record preparation/pooling and
   whether the host is shared; do not describe a shared host as dedicated.
3. Run two independent process campaigns. Each execution path warms for1000
   operations; isolated lanes warm for2000. Each campaign has seven rounds.
   Synchronous SQLite batches contain20,000 operations per path/workload. Network
   async batches contain200 operations; nested/stream batches contain200. These
   counts are fixed before measurement and bounded by a per-process30-minute cap.
4. In round r visit path `(p+r) mod pathCount`. Use Stopwatch.GetTimestamp around
   only its loop. Consume count and a field checksum through a live sink; assert
   final sink consistency. Run full forced collections only between measured
   batches, outside their timers. Do not force a collection per query.
5. Synchronous SQLite records GetAllocatedBytesForCurrentThread before/after and
   divides by operations. Async/network lanes use process-wide
   GetTotalAllocatedBytes(precise:true) and report that scope; thread-local counters
   across awaits are invalid. Record GC.CollectionCount deltas separately. No
   unrelated application work runs inside the benchmark process.
6. Samples contain campaign, round, workload, path, operations, elapsed ticks,
   allocated bytes, GC deltas, result checksum and setup fingerprint. Preserve
   every valid sample. Do not discard a slow round because it changes the median.
7. Report median/min/max ns/op and B/op over seven rounds. For relative results,
   pair equal campaign/round/workload values, compute seven ratios, then their
   median. Use deterministic bootstrap seed1729,2000 resamples of whole paired
   rounds for a95% interval; never treat20,000 operations inside one interval as
  20,000 independent statistical samples.
8. If the direct-driver control's round coefficient of variation exceeds15%, or
   throttling/competing work invalidates the setup, mark the campaign
   `measurement-invalid`. Permit exactly one fresh process replacement with the
   same inputs; retain the invalid record and explanation. If still invalid, stop
   with unresolved measurement. Do not lower iteration counts, change budgets or
   select a favorable subset. Run correctness independently of this timing result.

Use Linux taskset when a stable CPU allocation is available; affinity failure is
recorded and investigated before budget acceptance. Network latency represents
local server+protocol+query+client work; it is not attributed entirely to Korda.
Do not infer a universal ordering from overlapping noisy intervals.

## Initial implementation budgets, fixed before product measurement

These are engineering gates for the stated workloads, not a promise derived from
the temporary research prototype. The contract owner reviews this manifest before
implementation begins; implementers must not tune thresholds after observing a
failure. Both valid independent SQLite campaigns must meet the gates.
PERF-COMPILED and PERF-FINITE are prospective full-product acceptance targets;
the research sample did not execute the complete public OrmSession/lifecycle
adapter and does not accept either product gate.

| Gate | Exact pass condition |
| --- | --- |
| PERF-CORRECT | Every compared valid scenario has equal SQL intent/parameter types/result fields/checksum; required negative behavior and native coverage pass |
| PERF-PREBOUND | P5 for W00/W01/W02/W10/W100: paired median ns/op ratio to P1 <=1.35 and median extra allocation <=1024 B/op |
| PERF-FLUENT | P6 for W02, the exact two-predicate/two-parameter/two-row case: paired median ns/op ratio to equivalent P7 <=1.75, median extra allocation <=8192 B/op |
| PERF-VALUE-SEPARATION | W-PAYLOAD render-only output SQL/layout/fingerprint identical; allocation difference between large/small pre-captured payload <=256 B; template retains no payload bytes/reference |
| PERF-BOUNDED | W-IN256/W-SHAPE/nesting complete within the declared process cap, without unbounded global caches; report size/allocation growth against input counts, not an invented constant-cost claim |
| PERF-NATIVE | All compared consumers are actually native; intended original calls intercepted; no broad warning suppression or runtime code generation |
| PERF-COMPILED-CORRECT | Every timed P8/P9 site is Compiled in Require's manifest; generated call-graph and instrumented native cases prove zero query AST/carrier creation, render, tree traversal and fixed-layout discovery |
| PERF-COMPILED | P8 for W00/W01/W02/W10/W100: paired median ns/op ratio to equivalent P7 <=1.15 and median extra allocation <=256 B/op in both valid independent campaigns |
| PERF-FINITE | P9 W-PRED: each mask separately has paired median ratio to its equivalent P7 <=1.15 and median extra allocation <=256 B/op; no unselected captures or unbounded shape cache |
| PERF-COMPILE-NOOP | With unchanged content/options/versions, no query analysis/lowering/emission occurs after manifest validation; generated output bytes/write times stay identical; record host and whole-build time |

The compiled gates are intentionally narrower than the existing runtime Fluent
budget. A fixed generated path uses the same mature executor and has no reason to
inherit P6's allowance for building/rendering a tree. The256 B allowance covers a
bounded public invocation/lifecycle cost; it is not permission to add parameter
bags, per-operation carriers or redundant shape discovery. The bounded primitive
research fixture measured equal allocation between direct typed Dapper and
compiled Fluent, but does not establish zero overhead for the complete public API.
Do not weaken these thresholds after a failure; attribute and return the defect.
The runtime Fluent gate now uses the equivalent strict P7 control and removes the
former additive10,000 ns escape. Its separate AST/render allowance remains; it
cannot pass the compiled gate by being classified as a runtime fallback.

## Build and generated-size measurement

For each W-COMPILE size and the representative SQL-family consumer, record:
original source/site count, compiled/fallback counts, distinct templates per
profile, capture/physical occurrence counts, SQL bytes, generated C# bytes,
managed assembly bytes, stripped native executable bytes, separate native-driver
asset bytes, warning count and toolchain identity. Also build the same consumer
with precompilation Off to report the executable delta; do not mix a minimal
direct-driver program with a full multi-family compiled harness.

Use a fixed local package cache and restore outside timed loops. Run three fresh
process repetitions of each stage, preserving all samples: clean managed build,
clean native publish, identical no-op build/publish, one runtime-value expression
edit, one SQL structure edit, source rename/delete, one schema/profile change,
same-directory Off/On transitions with old cached outputs, and missing/corrupt
generated output. Clean only the designated consumer's owned
build outputs; never clear unrelated package caches or user files. Preserve the
source revision and every relevant compiler option. Report median/range, host
analysis/emit duration, entire build duration, cache decisions and affected site
counts; a bare host stopwatch is not full developer build latency.

Cold/no-op/source-edit costs are separate. A verified cache hit must not rewrite
all files; a source rename is an input change even when source text is identical.
Source/mapping/metadata deletion must remove only previously owned stale outputs.
Wrong or incomplete output hashes trigger safe regeneration/failure before Csc.
No compiler/Roslyn/EF host dependency may appear in the runtime closure.
Execute a correctness sentinel after each mode transition before recording its
build cost. A successful On build reusing an Off native image is invalid evidence,
even if host generation/cache exit status is successful. Require the SDK compile
input cache and additional mode/input/mapping stamp from ORM-PRECOMPILE-BUILD.

Build/code/native growth is a mandatory reported gate and reviewed before product
acceptance. Do not invent an absolute cross-machine seconds or bytes guarantee
from the 26-site research sample. The source/options manifest, bounded variants,
deduplication and no-op obligations are exact; superlinear growth or unexpected
whole-program invalidation requires an attributed issue and a fixed finite
retest. This does not authorize an indefinite profiling campaign.

Network/advanced/stream timing and native binary size are reported with the exact
samples and limitations; they do not acquire ad hoc PR latency thresholds in this
initial campaign. Their correctness/native/lifetime gates remain mandatory. A
performance failure is a task failure requiring an attributed issue returned to
its module owner; it does not authorize removing strictness, snapshotting,
cancellation, physical-parameter policy or public leases to reach a number.

## Commands, CI and stop

The runner's CLI accepts exactly the documented workload IDs or `all`, profiles
sqlite/postgres/mysql/mariadb, mode=smoke/campaign, and explicit native=true.
Connection-env is required for server profiles and forbidden from being echoed.
Output is a caller-owned scratch directory; maintained summary export is a separate
explicit step. A smoke uses100 warmup/100 measured operations and one round,
asserting correctness/schema/native wiring only, with no performance pass claim.
W-COMPILE IDs dispatch to BuildMeasurements and emit build/size samples instead
of timed database operations; they still require native=true. The `all` campaign
includes the three declared scale sizes.

```sh
python3 benchmarks/Orm/run.py --profile sqlite --mode smoke --native true --workloads W01 --output artifacts/orm-perf-smoke
python3 benchmarks/Orm/run.py --profile sqlite --mode campaign --native true --workloads all --output artifacts/orm-perf-sqlite
python3 benchmarks/Orm/run.py --profile sqlite --mode campaign --native true --workloads W-COMPILE-128 --output artifacts/orm-perf-build128
python3 benchmarks/Orm/run.py --profile postgres --mode campaign --native true --workloads all --connection-env KORDA_TEST_POSTGRES --output artifacts/orm-perf-postgres
python3 benchmarks/Orm/run.py --profile mysql --mode campaign --native true --workloads all --connection-env KORDA_TEST_MYSQL --output artifacts/orm-perf-mysql
python3 benchmarks/Orm/run.py --profile mariadb --mode campaign --native true --workloads all --connection-env KORDA_TEST_MARIADB --output artifacts/orm-perf-mariadb
```

Register module orm-performance and its actual benchmark/product dependencies.
Routine CI selects the correctness/native smoke when relevant sources change;
finite campaigns are explicit acceptance/manual jobs with supplied services and
resource limits. Do not run long campaigns on every documentation change or start
profilers indefinitely. Stop after the finite campaign, maintained source-pinned
summary, pass/fail decisions and scoped attributable fixes. Publication, merging,
package release and product cutover are not authorized by this packet.


## Fourth-round Raw, Batch and multiple-result comparisons

Preserve every P0–P9 workload, process-validity rule and existing gate, including
P8/P9 <=1.15× and <=256 B/op in both valid campaigns. Auto fallback, Raw, batching,
a different row loop or a direct-factory microprobe cannot replace that primary
fixed/finite Fluent target. Add the following paths to the same harness and exact
native/public package identity, with `--paths` accepting P10/P11/P12. Keep long
campaigns manual; document CI never starts them.

| Path | Timed public operation | Required matched control |
| --- | --- | --- |
| P10 Raw | Construct the ordinary anonymous/named input, generate/capture frozen typed values, call session.Query/QueryAsync/Stream with runtime SQL, actual-column mapping and full lifecycle | P7 with equal SQL/physical types/snapshot obligations and the same actual-column RowFactory/NULL/conversion work; a second manually captured RawParameters lane isolates automatic argument discovery cost |
| P11 Batch | Create fresh single-use entries/plan, preflight/claim, execute native or sequential transport, complete transaction/output/cleanup and return counts | Direct provider DbBatch with identical entries/transaction/timeout/output/count semantics for native; original typed Dapper sequential commands with identical transaction for sequential |
| P12 Grid | Acquire one real command/batch, read two or three typed rowsets, exact-arity Complete and cleanup/commit/output | A handwritten source-attributed typed grid using the same row factories, SQL, connection state and navigation/cleanup obligations; no reflective Dapper mapper or separate SELECT executions |

Add W-RAW0/2/8 for 0/2/8 captured parameters and the existing 0/1/2/10/100-row
fixtures; W-RAW-SHAPE rotates valid reordered/case aliases for the same DTO and
keeps every negative schema case outside timing but required before measurement.
Use explicit typed bags for dynamic cardinality and report that path separately
from a known anonymous shape. Include immutable scalar and caller-mutable payload
capture lanes so excluded snapshot work is not hidden in setup.

Add W-BATCH1/4/16/64 with distinct same-named entry parameters and equal final
rows. Execute each size under None, Existing and Atomic when the selected
statements/provider support those semantics. Use transactional DML for Atomic;
do not compare an implicit PostgreSQL transaction against MySQL autocommit or
claim Raw DDL/procedures are generally rollbackable. Compare native versus
sequential only within one equivalent transaction policy and report the selected
transport. A native API call is not proof of one network round trip; record
provider submissions and the connection/server/latency conditions. SQLite has
only its declared sequential command-batch lane; text multiple statements are a
separately labeled SQL route.

Add W-GRID2/3 with different DTOs/scalar and 0/1/10 rows per rowset. Include equal
buffered and streaming pairs, all-declared versus all-Raw mapping modes, and exact
arity/Complete cost. Early disposal, failed mapping, extra results and output
withholding are correctness cases, not deceptively faster successful runs.
A batch/grid result cannot be compared with a control that skips commit, output
publication, shape checking or reader/command cleanup.

### Measurement and interpretation gates

Run the existing two independent-process/seven-rotated-round protocol. For async
paths use process-level allocation measurement only while the process is isolated
and quiescent; thread-local allocation counters across awaits are invalid. Record
elapsed distributions, total/normalized allocations, result checksums, actual
transport and count availability. Report cold generator/registrar/profile setup
separately; it cannot be removed from every end-to-end report or repeated inside
only one side. Every invocation receives fresh single-use entries/output slots.

Additional exact gates are correctness, native/static-code coverage, no retained
request objects/resources after disposal, and bounded storage proportional to
entries/columns/results. Inspect the implementation and size-series allocations
for growth inconsistent with those structures. A registry may retain the finite
set of generated known types; it must not retain SQL strings, request values,
arbitrary runtime type shapes or per-invocation plans. Report ns/op and B/op deltas
for every valid matched cell; mark invalid timing as measurement-unresolved and
never assert general time parity from a shared-machine microprobe. These new
operation-specific measurements do not introduce an alternative pass route or
relax any previously frozen timing/allocation budget.

The fourth-round short automatic-Fluent probe allocated 1,528 B/op on both sides,
but its two elapsed ratios (1.569 and 0.984) were unstable. The bounded Raw probe
allocated 1,848 B/op with ordinary anonymous arguments versus 1,824 B/op for the
same path's handwritten typed bag; that +24 B is a measured prototype difference,
not a full product allocation allowance. Raw elapsed medians also reversed between
campaigns. Preserve both observations and their limited scope; do not rerun until
a desired ranking appears. Final P7–P12 measurements use the actual complete public
wrapper and exact packages, and full compiled gates remain unaccepted meanwhile.
