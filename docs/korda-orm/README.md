# Korda.Orm implementation specification and task plan

At the research handoff, the graph recorded **39 planned candidates** and
reserved product implementation for separate authorization. Research
has selected a supported mature-runtime route and ordinary Fluent SQL precompilation.
These packets fix implementation
choices in enough detail to execute against one reviewed contract; they are not
production implementations or evidence that those future product gates passed.

The [implementation graph](implementation-graph.json) is the scheduling authority.
Its reviewed immutable Design input is
[`704f2ad1630105757680141fae56af1d4d56fdd9`](https://github.com/IzuSharp/Korda-Design/tree/704f2ad1630105757680141fae56af1d4d56fdd9/docs/korda-orm),
with **ORM-C01–ORM-C09 version 0.4.0**. Cross-file contract and packet review is
complete for this delivery. Branch links are navigation, not an immutable
implementation input. Any later contract change must update the graph pin and
affected packets together before starting or accepting its consumers.

The [research plan](../../ledger/evidence/batches/Korda-Orm-01/plan.md) and single
[Linux handoff](../../ledger/evidence/batches/Korda-Orm-01/handoff-linux.md) record
actual research, revisions, review findings and document CI. This independent
ORM graph has no historical R/D/A/B, DB-Exec-Parity-01, C++, Rust, Server or Go
scheduling prerequisite.

## Outstanding implementation work

The 2026-12-01 review covers Task-01 through Task-06 on Korda's `korda-orm`
branch. These records identify the responsible node, work that can proceed,
evidence still missing, and acceptance that requires a later consumer or
integrated candidate. The product baseline is [Korda `a1e051db`](https://github.com/IzuSharp/Korda/commit/a1e051db626dbd7493527ca60ad7235768e1ea7a)
under the [reviewed Plan graph](https://github.com/IzuSharp/Plan/blob/6e5ac051443e7c84a9bca570628b2e7321f508de/docs/korda-orm/implementation-graph.json).

| Packet | Outstanding work and acceptance evidence |
| --- | --- |
| Task-01–02 | [Foundation, CI, Oracle and the six language nodes](../../ledger/evidence/batches/Korda-Orm-01/task-01-02-outstanding.md) |
| Task-03–05 | [Rendering, execution, generators, dialects, drivers, Batch, Grid, Raw and schema acquisition](../../ledger/evidence/batches/Korda-Orm-01/task-03-05-outstanding.md) |
| Task-06 | [Compiler work by owner and the exact missing-signature inventory](../../ledger/evidence/batches/Korda-Orm-01/task-06-outstanding.md) · [Parallel signature work by family](../../ledger/evidence/batches/Korda-Orm-01/precompile-binding-work.md) · [Status of all 204 numbered acceptance conditions](../../ledger/evidence/batches/Korda-Orm-01/precompile-acceptance.md) |

Task-04 and Task-05 share the [MySQL/MariaDB signed XOR driver verification](../../ledger/evidence/batches/Korda-Orm-01/task-03-05-outstanding.md). Task-02
and Task-04 track the same dialect catalogue cells. Cross-packet links
refer to the same work. The accepted graph continues to govern start and
acceptance dependencies.

## Fixed route and first reading order

The default is pure C# SQL semantics translated from reviewed jOOQ sources,
unmodified **Dapper.AOT 1.1.0 Runtime**, a small typed-layout CommandFactory adapter,
normal incremental generation of RowFactory subclasses, and mature .NET drivers.
The selected build-time frontend analyzes ordinary strongly typed Fluent calls,
uses the same SQL semantics/renderer, and replaces approved whole query regions
in intermediate source copies with typed captures and static executable plans.
The sole public ORM package, Korda.Orm, brings in the provider adapters, normal
mapping generator and precompiler automatically. Ordinary consumers need no direct tool references, profile JSON, DTO annotation,
mode property or Interceptor configuration. Auto misses and Off retain the static
runtime execution path under Native AOT. Applications retain the normal Fluent API.
C09 adds natural Raw SQL, provider batching and a narrowly source-adapted typed
multiple-result reader. The plan does not delegate a replacement single-result
executor, pool, scheduler, retry engine or architecture choice to an implementer. Original explicit-bag
Dapper.AOT and the earlier physical Dapper-wrapper generation remain demonstrated
alternatives; they
do not create two competing default implementations.

Read the pinned Design files in this order:

1. `architecture.md` and `execution-aot.md`: selected route, alternatives and limits.
2. `contracts.md`, `implementation-spec.md`, `language-surface.md` and
   `precompile-coverage.md`: exact shared types, foundational APIs plus the complete
   jOOQ-derived catalogue, internal seams,
   dependency direction, immutable values/templates, diagnostics and algorithms.
3. `compile-time-design.md`, `compile-time-sources.md` and
   `compile-time-validation.md`: fixed compiler, capture/evaluation, profile,
   source/build protocols and the precise actual research evidence.
4. `mature-execution.md`, `generation-integration.md` and the applicable source
   mapping: actual upstream mechanisms to reuse, exact source adaptations and
   generator/driver ownership.
5. `raw-sql.md`, `execution-batch-results.md` and `fourth-round-validation.md`:
   automatic closed parameter/result generation, common command ownership,
   provider differences and actual new native evidence.
6. The assigned task packet, its graph edges, the neighboring interface-owning
   packets and `validation.md`: concrete work and the evidence needed to accept it.

Each packet fixes owned paths, API signatures, representations, ordered algorithms,
state/ownership transitions, error codes, positive/negative fixtures and expected
results, exact local entrypoints, integration inputs and stop conditions. Those
sections are an execution specification. An actual contradiction goes back to the
contract owner for a coordinated patch; an implementer must not choose an
unrecorded fallback, introduce a parallel interface or label a stub as complete.

## Authorization and launch

The current user instruction authorizes implementation, verification and
closure of Task-01 through Task-06, including reconciliation of existing topic
branches and PRs. Work and merge targets are `korda-orm` in Korda, Plan and
Korda-Design. Read the current Korda AGENTS, module and CI rules, preserve
unrelated work, and complete the relevant checks before merging. Resolve
contract conflicts through coordinated Design and Plan revisions.

The graph preserves the initial research-handoff record: all nodes remain
`planned_candidate` and `implementation_authorized` remains false. These are
historical graph fields; the active continuation scope is recorded in
[CURRENT-PHASE.md](../../CURRENT-PHASE.md#active-implementation-direction).
Use the maintained evidence ledgers and exact source revisions to determine
implemented, verified and accepted work. The present scope does not complete
the separate final-package, publication, cutover or retirement gates merely
by updating those records.

## Parallel scheduling and ownership

`start_dependencies` permit substantive work against accepted shared contracts.
`acceptance_dependencies` require real peer implementations before accepting that
work. Check both edge sets for cycles, without turning acceptance inputs into a
serial start queue. ORM-FOUNDATION compiles the full agreed shared surface, initial
project/reference map and data invariants. It is not the implementation of every
language, renderer, driver or generator module.

After Foundation, the following owners can work concurrently:

| Parallel group | Packets | Interface and acceptance responsibility |
| --- | --- | --- |
| Language and types | [TYPES](tasks/ORM-TYPES.md), [QUERY](tasks/ORM-QUERY.md), [EXPRESSIONS](tasks/ORM-EXPRESSIONS.md), [DML](tasks/ORM-DML.md), [RELATIONAL](tasks/ORM-RELATIONAL.md) | Shared immutable nodes in Contracts; disjoint Language subdirectories; exact typed composition and validation |
| Full language and catalogue | [LANGUAGE-EXPANSION](tasks/ORM-LANGUAGE-EXPANSION.md), [PRECOMPILE-COVERAGE](tasks/ORM-PRECOMPILE-COVERAGE.md) | Complete source denominator, shared SQL family recipes, exact MethodBindings and operation/profile cases; no silent compiler omissions |
| Fluent compiler | [FRONTEND](tasks/ORM-PRECOMPILE-FRONTEND.md), [EMIT](tasks/ORM-PRECOMPILE-EMIT.md), [BUILD](tasks/ORM-PRECOMPILE-BUILD.md), [VERIFY](tasks/ORM-PRECOMPILE-VERIFY.md) | Exact Roslyn analysis, typed evaluation groups, full-source preservation, automatic SDK build and actual four-profile native acceptance |
| Pure SQL | [RENDER](tasks/ORM-RENDER.md), [POSTGRES](tasks/ORM-POSTGRES-DIALECT.md), [SQLITE](tasks/ORM-SQLITE-DIALECT.md), [MYSQL](tasks/ORM-MYSQL-DIALECT.md), [MARIADB](tasks/ORM-MARIADB-DIALECT.md) | Rendering depends on a Contracts strategy seam; dialect factories attach rules; dialects accept actual advanced/nested lowerings |
| Schema and generation | [SCHEMA](tasks/ORM-SCHEMA.md), [GENERATOR](tasks/ORM-GENERATOR.md), [SCHEMA-TOOL](tasks/ORM-SCHEMA-TOOL.md) | Offline portable schema and emitters; static factories/consumer roots; explicit provider-owned acquisition |
| Execution and transport | [EXECUTION](tasks/ORM-EXECUTION.md), [POSTGRES](tasks/ORM-POSTGRES-DRIVER.md), [SQLITE](tasks/ORM-SQLITE-DRIVER.md), [MYSQL](tasks/ORM-MYSQL-DRIVER.md) | Mature runtime adaptation, exact admission/cleanup, strict codecs and provider catalog readers |
| Additional execution operations | [RAWSQL](tasks/ORM-RAWSQL.md), [BATCH](tasks/ORM-BATCH.md), [MULTIRESULT](tasks/ORM-MULTIRESULT.md) | Independent Raw/Batch/MultipleResults leaves in one Execution assembly; one immutable command entry, codec catalogue and mapping registry |
| Advanced language/results | [ADVANCED-TYPES](tasks/ORM-ADVANCED-TYPES.md), [NESTED](tasks/ORM-NESTED.md), optional [PARSER](tasks/ORM-PARSER.md) | Pure representations, deterministic lowering and bounded typed decoding; parser excluded from initial mandatory package scope |
| Engineering and composition | [ORACLE](tasks/ORM-ORACLE.md), [CI](tasks/ORM-CI.md), [PACKAGE](tasks/ORM-PACKAGE.md), [DOCS](tasks/ORM-DOCS.md), [INTEGRATION](tasks/ORM-INTEGRATION.md), [PERFORMANCE](tasks/ORM-PERFORMANCE.md) | Harnesses start early; acceptance waits for their actual modules, exact archives and database inputs |

[FOUNDATION](tasks/ORM-FOUNDATION.md) owns initial Contracts, node declarations,
project files and module entries. After its acceptance, ORM-CI owns shared routing,
registry, solution and root build files. Language owners edit separate Query,
Expressions, Dml, Relational and Extended directories; facade partial files stay in
one assembly. Language Expansion owns Rendering/Expansion; Render owns the common
files named in its graph entry. Compiler owners have separate Catalog,
Analysis/Metadata/Lowering, Emission/Rewrite and Hosting/Inputs/IO directories.
Execution has one aggregate project with shared core, Raw, Batch and MultipleResults
leaves. Batch owns nonquery orchestration and reader acquisition; MultipleResults
owns the partial BatchPlan result methods and depends on Batch for acceptance,
not the reverse. Packaging owns composition; leaf owners own source/API baselines.
Use one task/repository worktree per owner and return shared changes to that owner.

No test double creates an alternative shipping interface. Rendering has no hard
reference to concrete dialects; each profile factory attaches immutable rules via
Contracts. Nested lowering is pure. Provider metadata readers live in Providers,
SchemaTool consumes them, and the analyzer links the portable schema/emitter
sources appropriate to its netstandard2.0 host. These directions prevent project
cycles and leave the agreed independent work genuinely startable.

PostgreSQL, SQLite, MySQL and MariaDB are all mandatory final profiles, as are the
specified advanced and nested slices. PostgreSQL/SQLite may be the first live wave;
that sequencing does not block other workers or authorize a smaller release.
Parser remains an explicit optional module. Eight public products share one core
and one Execution assembly; provider packages do not copy either implementation.
The exact dependency-feed staging and existing-runner extension are fixed in
ORM-PACKAGE and ORM-CI, including hashes, exact versions and dependency-first
publication. Packaging is not an invitation to redesign the existing dispatcher.

The jOOQ coverage denominator combines complete core/dialect DSL declarations,
public Step/model operations, QOM and actual renderers at the fixed source pin.
All available required SQL families receive a shared semantic recipe, a compiler
binding and owned profile fixtures. `unimplemented` is unfinished work; it cannot
be renamed `unsupported` or hidden behind Auto fallback. Profile-specific syntax,
single-command transport, unavailable source and genuinely dynamic C# structure
retain distinct documented dispositions. DDL construction and compilation are
included; automatic migration orchestration is not implied.

## Acceptance and migration

Module acceptance requires actual outputs from its graph dependencies. The
aggregate [INTEGRATION](tasks/ORM-INTEGRATION.md) gate executes the four real native
provider lanes and exact package consumers. [PERFORMANCE](tasks/ORM-PERFORMANCE.md)
uses declared comparable public paths and prospective budgets; research medians
are not product parity evidence. [ACCEPTANCE](tasks/ORM-ACCEPTANCE.md) independently
reviews source, packages, behavior, resources, generation, CI and costs.

Only then may a separately authorized [CUTOVER](tasks/ORM-CUTOVER.md) switch a
concrete consumer/file manifest. [RETIRE](tasks/ORM-RETIRE.md) removes only the
reviewed obsolete closure after successful cutover and separate deletion scope.
No task inherits permission to merge, publish, migrate or remove old code simply
because its tests pass.

## Validation and stop policy

Distinguish declaration compilation, pure semantic fixtures, actual rendering,
real databases, real generated output, Native AOT execution and exact shipped
package consumption. A completed harness cannot count missing product outputs as
passing. Use the pinned Design and each packet's literal commands/fixtures; record
unsupported cells and invalid measurements explicitly. Long campaigns remain
outside ordinary CI. Product evidence must use the final public path, including
strict mapping and invocation ownership, rather than only the small research
adapter that justified this design.

## Document CI

The maintained Python runner registers this direction independently. Graph edits
select `orm-graph-schema` and `orm-task-links`; packet edits select their reference
check; ordinary prose selects zero checks. Schema changes reach their registered
graph users, and CI infrastructure changes run self-tests/current content checks.
The historical graph is unchanged and is not an ORM prerequisite.

```sh
python3 eng/ci/run.py --event pull_request --base origin/main --head HEAD --list
python3 eng/ci/run.py --event pull_request --base origin/main --head HEAD
```

Document CI does not fetch another repository, compile the product, start a
service or run benchmarks. The immutable Design binding and semantic consistency
are reviewed separately. All research checkouts, generated code, scripts, binaries,
raw logs and benchmark outputs remain outside both document repositories.
