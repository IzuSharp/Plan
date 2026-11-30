# ORM-ACCEPTANCE — independently verify the concrete product candidate

Status: `planned_candidate`; product implementation, release and migration remain
unauthorized by this research plan.

## Consumer archive

Use the [single public package boundary](ORM-PACKAGE.md#public-release-boundary).
Record the exact `Korda.Orm` archive and its input fingerprint for public
consumer evidence. The per-component fixtures and four provider profiles remain
independently verifiable. Final consumer examples use one Korda.Orm reference.

## Entry gate and ownership

Start after actual Integration, Performance and Docs acceptance, including their
pinned transitive eight-package/provider/generator/compiler inputs and the accepted
LanguageExpansion/Coverage/Frontend/Emit/Build/Verify results. The reviewer must be
independent
of the implementation being accepted; an author cannot approve their own work as
the only review. Optional Parser is excluded unless explicitly included in the
candidate feature manifest. Read current product/user authorization separately.

Own `docs/orm/acceptance/candidate.md`, `features.json` and `findings.md` in the
product repository once authorized. Read all source/tests/packages but send fixes
to their owning tasks. No release, cutover, deletion or merge follows automatically.
Use graph-pinned Design contracts 0.4.0, ORM-C01–ORM-C09, implementation-spec,
compile-time design/sources/validation, complete precompile coverage, provenance
and the final source/package commits. Do not accept against mutable branch names alone.

## Fixed report structure and decision algorithm

candidate.md records Candidate source commit, Design commit, Plan commit, SDK/runtime,
platform/architecture, exact eight package IDs/versions/input fingerprints, upstream
pins, database versions/settings, mandatory feature matrix, evidence summary,
performance budgets/results, independent findings, remaining exclusions and decision.
Record the exact 0.4.0-contract cohort, compiler/protocol/catalogue hashes, selected
profile-file hashes, build modes and reviewed source opt-outs. Do not describe a
build-time tool as an application runtime package.

features.json imports the accepted Coverage manifest by content hash and preserves
its complete signature/family/profile/availability denominator. Each review row
adds context, sourceSymbol, testIds, compiler binding/classification and evidence
identity without replacing the canonical catalogue with an easier subset. Status
is supported, rejected-with-diagnostic, unimplemented or excluded-optional. Native,
proved emulation, source unavailability, server/transport restriction and dynamic
C# structure retain the catalogue's separate reasons. No supported entry may lack
positive/negative evidence; no mandatory unimplemented row or missing MethodBinding
can be accepted as unsupported or optional. Reconcile all source-ledger entries and
public Step/renderer cases, not only the basic DSL names or research prototype.

findings.md uses IDs ACCEPT-001 onward, severity(blocker/major/minor), exact
contract/implementation location, reproducible input, expected/actual result,
owner, fix commit and verification. Correctness/lifetime/AOT/license/packaging/
unsupported-behavior failures are blockers. A performance budget miss is major and
blocks a claim that the declared budget is met. Cosmetic wording is minor unless
it overstates safety, supported semantics or actual evidence.

Decision is one of: `accepted-for-cutover-review`, `changes-required`, or
`measurement-unresolved`. Accept only when every mandatory matrix cell passes,
all blockers/majors are resolved, exact package consumers pass and the preregistered
performance campaign is valid and meets its budgets. A noisy/incomplete campaign
is unresolved; do not turn it into pass by editing the threshold after measuring.
The output is a recommendation for a separate authorized action, not permission.

## Independent review sequence

1. Reconcile source diff against packet ownership. Identify any replacement reader
   loop, connection pool, scheduler, retry or reflected mapper that contradicts the
   selected mature-runtime route. Verify Dapper.AOT remains the pinned runtime and
   the only initialization override is the documented defensive factory adapter.
2. Inspect compiled public surface/XML/defaults/nullability/exception/lifetime
   contract and actual generated source. Check consumer registration roots, DTO
   constructors/init, scalar/closed Row mapping, nested logical/physical ranges and
   no runtime Roslyn dependency. Inspect actual rewritten complete query DAGs and
   generated typed CaptureGroup/Args/writer/mapper wiring. Original value order,
   conversions, snapshots/guards and schema initialization must survive; a terminal
   call replacement or a clean build does not prove whole-query removal.
3. Inspect eight exact nupkgs and their input fingerprints/native/license closure.
   Core has no Dapper/driver; Execution is shipped once; provider leaves do not
   install unrelated drivers. Analyzer host dependencies load from its private
   closure and do not become application runtime references. Precompile has only
   reviewed build/task/private host assets; each query-bearing consumer explicitly
   opts in with PrivateAssets=all. Its Roslyn 5.12 and semantic implementation hashes
   are distinct from ordinary Generators' 4.14 load context. Normal DTO/registrar
   generation must still run. No app/provider code executes in the build host.
4. Reproduce the targeted cases below from exact packages in isolated caches and
   disposable databases. Use native executables with IsDynamicCodeSupported=false.
   Retain concise outcomes in the report; logs/builds remain temporary.
5. Verify comparable benchmark SQL, row counts, types, connection/transaction/
   preparation strategy, complete public terminals, warmup/order and process-level
   repeats. Separate rendering, binding, mapping and end-to-end results. Apply the
   fixed Performance budget, including its allocation and invalid-measurement rules.
   P8/P9 use the real public compiled OrmSession paths with capture/lifetime work
   inside the timed operation and an equivalent P7 mapper. The research microprobe
   does not establish the prospective full-product 1.15 ratio/256-byte gates.
6. Reconcile actual module selection and package checks after any fix. Rerun only
   affected tests plus concrete remaining risks; do not replay unrelated historical
   campaigns or claim a documentation CI check accepted the product.

## Required independent cases

| ID | Reproduction | Pass condition |
| --- | --- | --- |
| ACCEPT-API | Positive natural Fluent + incompatible field/parameter type | Positive compile and intended compile diagnostic |
| ACCEPT-PURE | Core-only render/native consumer | No execution/driver/Roslyn dependency; deterministic layout |
| ACCEPT-PARAM | Optional0–3 parameters, repeated slot/name, mutable list input | Exact typed values/occurrences; no retained caller mutation |
| ACCEPT-NULL | Age=NULL vs IS NULL, nullable DTO and integer/decimal overflow | Correct SQL truth, actual null, preserved/typed failure |
| ACCEPT-MAP | Declared reorder then unexpected actual reorder | Valid declared layout; strict actual mismatch before first materialized row |
| ACCEPT-EMPTY | Wrong schema with no result row | Documented empty return; separate direct-reader oracle checks metadata |
| ACCEPT-RESOURCE | Early stream break, precancel, timeout, command-init+cleanup faults | Correct lifetime/primary error; next session operation usable |
| ACCEPT-ONCE | Concurrent session, overlapping MoveNext, reused BoundCommand | Exact KORM-EXEC diagnostics; no queued work/double execution |
| ACCEPT-GEN | Cross-assembly DTO/closed Row through generic facade, no user Dapper call | Final-consumer roots static registrations and native query succeeds |
| ACCEPT-FOUR | PG/SQLite/MySQL/Maria actual declared matrix | Every mandatory lane passes with actual server/profile identity |
| ACCEPT-NESTED | Absent vs present-null child; ordered/duplicate/empty collections; Maria truncation | Correct objects/order/count; explicit budget failure |
| ACCEPT-PACK | Eight exact nupkg consumers, private analyzer/task/host dependencies | Exact cohort/semantic closure, ordinary build/publish and native/host behavior; no tool payload in app runtime |
| ACCEPT-CI | Provider leaf, shared contract and Markdown-only diffs | Only genuine impact/resources selected |
| ACCEPT-PERF | Fixed public-path benchmark protocol | Valid repeats meet frozen budgets; no unsupported parity/zero-GC claim |
| ACCEPT-PC-CATALOG | Full pinned source/signature/renderer/profile inventory | Every mandatory operation has actual implementation, compiler binding and required cases; missing known binding leaves internal coverage failed; ordinary Auto reports ORMPC002 and retains source, while Require fails |
| ACCEPT-PC-EVAL | Named/default/converted/checked arguments, nested capture, multi-input CaptureGroup, exception/cancel and schema initialization | Original once-only ordered observations, typed tokens and exact failure timing; unknown C# context has its truthful dynamic diagnostic |
| ACCEPT-PC-ZERO | Native fixed/finite endpoints with DSL/AST/render/layout work forbidden; explicit runtime positive control | Compiled sites perform none of that per-query work; control fails the fault sentinel; cold static schema work is reported separately |
| ACCEPT-PC-BUILD | Packaged local build/publish; fresh/no-op/edit/rename/profile-only change and warm Auto→Off→Auto plus explicit Require | Correct Compile identities/state stamp and actual native behavior; original files unchanged; no stale successful binary |
| ACCEPT-PC-SCHEMA | Source and referenced ref/implementation schema metadata, real versus DesignTime config | Exact attribute/chunk/hash/member validation, one physical schema owner and normal mapper/registrar generation |
| ACCEPT-PC-OWNERSHIP | Distinct concurrent roots, same-root contention, retained generations and exclusive Clean | Separate outputs succeed; conflict is ORMPC018; lease covers Publish; cleanup preserves unrelated files and the persistent lock |
| ACCEPT-PC-PROFILE | Automatic candidates, optional explicit subset and actual runtime session; MySQL/Maria transport distinction | Invalid explicit profiles/required unsupported operations fail; legal candidate miss uses proved frozen replay before dispatch, exact hit has zero AST work; explicit template mismatch still fails EXEC-001; no retry or invalid Prepare policy |
| ACCEPT-PC-LIFETIME | Existing transaction/stream/strict-mapper/failure/cancel cases through compiled endpoints | Same public OrmSession behavior and cleanup guarantees as runtime Fluent; no direct-factory shortcut |

The reviewer also inspects translation provenance against actual inherited files,
including jOOQ Apache notices, Dapper runtime distribution and driver/native assets.
Include actual EF/Roslyn/RDG/ComputeSharp source adaptations and private compiler
dependencies with their reviewed licenses; source inspection alone is not copied
source. The bounded research proof is preserved with its actual limits and must
not be relabeled as completed full-language, full-session or four-profile compiler
acceptance.
Do not replace that evidence with a general statement that 'open source is allowed'.

## Failure handling and stop

Return each failed case to its module owner with exact inputs and required outcome.
After a fix, record the new candidate commit and invalidate only evidence whose
inputs changed; package fingerprints must still match the candidate. Do not mark
unexecuted OS/architecture/server-version cells supported. Stop at the recorded
independent decision. A pass permits consideration of ORM-CUTOVER after its own
concrete manifest/authorization, and never starts ORM-RETIRE automatically.

The cancellation/timeout reproduction is provider-specific: PostgreSQL/MySQL/
MariaDB exercise actual in-flight cancellation and one-second execution timeout.
SQLite exercises pre-cancel and its declared busy-timeout behavior; it does not
claim an interrupt of an already-running sqlite3_step. Unsupported cancellation
capability is an explicit recorded outcome, not a fake Task.Run timeout test.


## Fourth-round independent acceptance cases

Use the final graph-pinned 0.4 Design, actual shared API declarations and exact
candidate archives. Require all three new tasks in Integration/Package acceptance;
a small independent probe can justify a design choice but cannot satisfy a
missing final public implementation. Keep the full jOOQ/source catalogue and all
existing ACCEPT cases; no new convenience path narrows the SQL requirement.

| ID | Independently rerun | Required finding |
| --- | --- | --- |
| ACCEPT-AUTO-SETUP | Clean provider-only project, no DTO attributes/profile JSON/mode/tool/Interceptor configuration | Mapping and Auto tools activate exactly once; ordinary build/publish and native execution work; pure Core still has no tools/drivers |
| ACCEPT-AUTO-MISS | Missing known binding, genuine dynamic source, absent candidate, valid runtime profile miss and Off | Legal runtime path remains AOT-capable with truthful manifest; internal missing-binding gate stays red; no AST work on compiled hits and no repeated value/session effects |
| ACCEPT-AUTO-ERROR | Duplicate binding, corrupt generated C#, changed enclosing C# semantics and invalid actual profile | Auto fails at the correct boundary; no silent original-source rollback or catch-and-retry after dispatch |
| ACCEPT-REGISTRATION | Local/external record/init/struct/closed generic DTO, two assemblies emit same mapping, conflicting fingerprint, anonymous parameter library | Identical generated registrations idempotent, conflict diagnosed; producer/consumer roots survive trimming; no runtime member/type discovery |
| ACCEPT-REPLAY | Public independent consumer for all five frozen bridges and representative full emitted replay | No friendship/internal calls, no second snapshot, empty list shape retained and original guard/throw/session ordering preserved |
| ACCEPT-RAW | All INT-RAW01–07 plus exact Raw negative diagnostics | Natural typed captures and actual-column mapping; provider placeholder/array semantics; no Regex parser, reflection bag or weakened Fluent shape checks |
| ACCEPT-BATCH | All INT-BAT01–06 through real four-profile consumers | True DbBatch versus sequential is reported, options/transactions/counts accurate, whole-plan preflight and claim race state precise |
| ACCEPT-GRID | All INT-GRID01–08, including the final chosen source adapter and simultaneous read/navigation/disposal faults | Correct order/arity/typed rows/primary error/owned lease; actual async navigation; no rejected wrapped-reader path hidden by warnings suppression |
| ACCEPT-OUTPUT | OUT/INOUT, early disposal, late error, commit uncertainty, duplicate/racing slot reuse | Staged values publish only after successful completion/cleanup/owned commit; borrowed transaction untouched and failed destinations unavailable |
| ACCEPT-TERMINALS | First/Single/default/scalar/returned-row policies from INT-CONV01–05 | Zero/one/many, required NULL, conversion and supported RETURNING/procedure paths stay distinct |
| ACCEPT-BUILD-CLOSURE | Direct and transitive providers, multiple providers, tool fixture closure returning to its target archive | Exact real dependency DAG, target archive reuse by identity/version/hash, one import/analyzer, no runtime tool assets or hidden unrelated driver |
| ACCEPT-LEAF-CI | Raw/Batch/Grid-only source and fixture diffs plus shared Execution project/core diff | Scoped leaf and genuine consumer checks, no sibling unit-test fan-out or all-database startup from a pure unit case |
| ACCEPT-NEW-COST | P10/P11/P12 matched public operations and unchanged P7/P8/P9 gates | Complete controls, allocation attribution/retention bounds and distributions reported; unstable timing explicitly unresolved, no weakened <=1.15×/+256 B compiled gate |

Cross-check the eighteen executable documentation samples against these exact
public operations and the package manifest. Ordinary prose alone cannot satisfy
an example; a known unsupported profile uses its exact negative outcome instead
of a skip. Verify current upstream provenance for the small grid adaptation,
provider batch limits, static parameter/mapping generation and the .NET11 IL2093
boundary. The original Dapper.AOT runtime stays pinned and unchanged for its
selected single-result paths.

A release recommendation requires all mandatory product behavior and prior
performance gates to pass. Separate report-only new transport/cost observations
from failed or unexecuted mandatory gates; measurement-unresolved is not a pass.
The current research delivery has no product implementation to accept. Stop at
the reviewed recommendation and existing authorization boundary: no publication,
merge, migration, old-code retirement or edits to Korda follow automatically.
