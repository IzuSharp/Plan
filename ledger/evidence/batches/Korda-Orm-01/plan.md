# Korda-Orm-01 research and implementation-specification plan

Status: **fourth-round research, contract integration and paired document delivery complete**.
The third-round research and substantive paired document checks remain historical
evidence. The earlier two rounds retain their bounded
source/native evidence and mature execution choice. The retained third round fixes ordinary Fluent SQL precompilation across the full
reviewed jOOQ SQL surface. The fourth round closes automatic AOT usage, natural
Raw SQL and mature Batch/Grid execution through detailed contracts and task
packets, preserving that entire language scope.
Research, formal Design/Plan changes and ordinary document CI are authorized;
product implementation, merge, publication, cutover and deletion remain unauthorized.

## Fourth-round scope, ownership and acceptance

The current request reopens only the real product gaps in transparent Native AOT,
complete execution conveniences and natural Raw SQL. The verified starting heads
are Design `bf900cc93f6d0270244190376e97420f30a42ccb` and Plan
`0a37352f481552bb07fc4a9458322877c231c5a6`; PRs #23/#39 are open and unmerged.
The existing branch name and this single plan/handoff remain authoritative.
The SQL language denominator, pure C# architecture and unmodified Dapper.AOT 1.1.0
execution choice remain fixed. No product task becomes authorized.

| Parallel owner | Research and formal responsibility | Required evidence |
| --- | --- | --- |
| A: transparent compilation | Auto misses versus errors, trusted profile inference/dispatch, ordinary package build assets, automatic closed DTO discovery and static registration; affected compiler/generator specifications and packets | Real native static/finite/dynamic/unknown-profile paths; one-time C# evaluation and fault order; ordinary build/publish without framework configuration |
| B: execution extensions | Same-command many arguments, heterogeneous/native Batch, multiple results, cardinality/scalar/procedure/output conveniences; execution/provider specifications and packets | Fixed mature source APIs; real database Batch and result transitions, transaction/failure/cancellation/partial-read ownership, provider limitations |
| C: Raw SQL | Fixed/dynamic text, anonymous/record/struct/static and dynamic parameter shapes, static DTO mapping from reader metadata, shared execution and injection boundaries | Real native parameterization and typed mapping, zero Fluent AST path, finite/dynamic text and unsupported shapes, Batch/grid integration seams |
| Coordinator | Environment recovery, shared contracts/version, architecture, source/license integration, task DAG and ownership, performance/evidence boundaries, cross-review and paired PR delivery | Reconciled declarations and specifications, representative native execution, retained performance gates, local selected document checks and exact latest-head GitHub CI |

Research, formal document authorship and future implementation parallelism are
separate. Each owner first reports shared API changes; the coordinator edits shared
contracts and the graph. Disjoint task/specification files can be written in
parallel. Cross-review follows integration, with findings resolved before delivery.

The local earlier documentation repositories are reusable; the third-round ORM
prototype, upstream checkouts and SDK were not found in the current workspace.
The required isolated SDK/source/database research environment is therefore rebuilt
from official pinned inputs. This does not invalidate recorded earlier results or
claim that those experiments were rerun.

Milestones are: (1) restore and record this scope; (2) fixed-source investigation
and competing feasible adapters; (3) native executable and real database probes;
(4) reconcile all affected Design contracts and detailed Plan packets; (5) independent
cross-review, publish Design, pin its full SHA in Plan and check both current heads.
Legal optimization misses must retain an AOT runtime route, while invalid programs
and corrupt compiler/build output must fail. Internal compiler coverage remains a
mandatory product gate. Installed provider information is evidence, never permission
to guess a database version or to replay parameter side effects.

Completion requires the three core routes, automatic normal consumer experience,
honest provider/platform boundaries and implementation-ready contracts. If a real
obstacle remains after reasonable mature alternatives and actual attempts, record
its exact failure, feasible alternative and remaining gate without a success claim.
Existing performance budgets are unchanged. Raw code, scripts, generated files,
services, logs and samples stay outside both repositories and are never uploaded.

## Fourth-round completed milestones and current delivery

1. **Complete:** verified the existing PR/branch heads and read-only Korda revision;
   published the opening Plan checkpoint `fdf5ff163cc86bb08d630d9572d8963c32a22307`.
   Its [Documentation CI46235308110](https://github.com/IzuSharp/Plan/actions/runs/46235308110)
   passed. No replacement PR/branch was created.
2. **Complete:** three actual parallel owners inspected fixed upstream source,
   rebuilt the isolated official SDK/database fixtures and compared feasible
   adapters. The original single-result Dapper.AOT runtime and full jOOQ SQL
   denominator remain selected.
3. **Complete:** ran native transparent Auto/Off (24 assertions), independent
   public replay bridges (21), frozen-value/pure guards (36), natural Raw
   SQLite/PostgreSQL (44/14), and the final four-provider batch/grid suite (125).
   These are bounded independent mechanisms, not a summed product-coverage score.
4. **Complete:** froze 0.4 C01–C09, automatic exact tool dependency/import policy,
   unannotated/producer/consumer mapping, Raw argument fingerprints, frozen
   dispatch/replay, typed command/result/output ownership and provider differences.
   Added ORM-BATCH, ORM-MULTIRESULT and ORM-RAWSQL, producing 39 planned candidates.
5. **Complete:** independently reviewed cross-owner APIs, declarations, source
   inheritance, task ownership, start/acceptance DAGs and evidence boundaries.
   Fixed real factory/DbBatch, typed mapping/result-kind, future-Read timing,
   anonymous-symbol identity, scalar/DynamicRecord and hidden dependency gaps.
   Separate public signature/negative compilation checks supplement the native
   probes; neither substitutes for actual final product implementations.
6. **Complete:** published Design `524bf3d71568ee2aa37a8a8baa502193bec498d5`
   and fixed that full SHA in Plan. Its exact-head Documentation CI46239339062
   passed. Substantive Plan `9382df5091292e3f123300d98f336448e387f251` passed
   [Document CI46239508919](https://github.com/IzuSharp/Plan/actions/runs/46239508919)
   and the ordinary local five-check PR selection. The maintained handoff records
   these observed results; any later metadata-only checkpoint also requires its
   own latest-head PR check before final delivery. Both existing PRs remain open
   and unmerged, and product implementation remains unauthorized.

Ordinary provider consumers need no direct tool reference, DTO annotation,
profile JSON, mode property or Interceptor configuration. Auto may retain a legal
statically mapped runtime path; missing mandatory optimization bindings remain
internal coverage failures. Invalid program/generated output and execution errors
never cause a hidden rerun. Explicit templates retain exact-profile semantics.

No timing success is inferred from the short campaigns. Compiled/control allocation
was equal in the bounded sample, while elapsed ratios varied 1.569/0.984; Raw added
24 B versus its matched hand-captured control with unstable time ranking. The
existing <=1.15×/+256 B compiled/finite gates remain unchanged. Batch/Grid timing
was not measured. Full language/combined API/package/platform/performance gates
remain precisely assigned implementation work, with authorization still false.

## Objective and fixed result

Design a Native AOT-first C# SQL framework by translating reviewed jOOQ language,
rendering, binding/conversion and nested-result semantics, while reusing mature
execution wherever practical. The supported selected route is unmodified
Dapper.AOT 1.1.0 Runtime, a small typed-layout CommandFactory adapter, statically
generated RowFactory subclasses and mature .NET providers. Normal incremental
generation writes those subclasses directly. The execution choice is now fixed;
implementers do not choose an alternative engine. C09 permits only the precisely
source-attributed typed multiple-result loop and DbBatch orchestration, while the
ordinary single-result Runtime remains unchanged.

Original Dapper.AOT with controlled explicit DynamicParameters, stable prebuild
generation and C# Native AOT calling Graal/JDBC were demonstrated separately.
Original object-template bags and unhandled generic interceptor calls have concrete
AOT limitations. LINQ alternatives were source-reviewed and attempted within the
recorded limits. The comparison selects the smallest supported adaptation with a
complete typed native path; it does not mistake an API limitation or one failed
prototype for proof that a whole technology is impossible.

Only IzuSharp/Korda-Design and IzuSharp/Plan may change. Both continue the existing
`task/Korda-Orm-01-linux` branch and paired PRs
[Design #23](https://github.com/IzuSharp/Korda-Design/pull/23) /
[Plan #39](https://github.com/IzuSharp/Plan/pull/39). IzuSharp/Korda remains read-only
at the inspected revision. No new branch or PR is needed. Historical database,
C++, Rust and Server task graphs provide context and do not govern the ORM DAG.

## Formal deliverables and reading order

The [single Linux handoff](handoff-linux.md) records actual revisions, results,
reviews, CI and future product gates. The
[implementation entry](../../../../docs/korda-orm/README.md) and
[39-node graph](../../../../docs/korda-orm/implementation-graph.json) are the
implementation navigation and scheduling authority. The graph pins the immutable
Design input, including ORM-C01–C09 version0.4.0, compile-time-design.md and the full
precompile-coverage.md catalogue.

Design contains architecture, exact common declarations and node layout, immutable
capture/template protocols, profile/rule dispatch, execution ownership, generation,
source mappings, capability tables, alternatives and bounded validation. Each Plan
packet adds exact owned files and APIs, ordered algorithms, concrete state
transitions, error codes, positive/negative inputs and expected results, command
arrays, integration seams and stop gates. The plan is intentionally more precise
than a feature list. Any contradiction requires a coordinated contract correction;
it is not an open implementation choice.

The selected compiler is a separate Roslyn host using the same pure SQL semantic
builder and renderer. It proves ordinary Fluent regions, preserves runtime value
and grouped snapshot evaluation, and emits typed captures, static SQL/layouts and
direct Dapper.AOT factory wiring into intermediate source copies. The normal
mapping/registrar generator and final SDK Csc remain in place. Korda.Orm.Precompile
is the eighth package; normal local build/publish needs no custom user command.
The four new Design compiler/coverage/source/validation documents and six new task
packets are part of the immutable implementation input, not optional follow-up
architecture research.

## Completed research work and independent ownership

| Workstream | Actual work and formal output |
| --- | --- |
| Mature .NET execution | Original Dapper.AOT bags/interceptors, public runtime CommandFactory/RowFactory, four native provider paths, command initialization faults, typed-cell binding and execution/provider/integration/performance packets |
| Generator integration | Normal SG factory emission, final-consumer roots, closed row registration, stable staged alternative, analyzer host compatibility, portable offline schema, tool, package and documentation protocols |
| Java/jOOQ and SQL semantics | Execution/conversion/nested source inheritance, native shared-library/JDBC feasibility, dialect and nested real SQL edge cases, exact relational/expression/mutation surfaces and corresponding packets |
| Coordination | Read-only product/CI inspection, controlled comparisons, alternative LINQ attempts, shared contracts/signature probes, DAG/ownership, package-runner extension, cross-review and paired delivery |

These were actual parallel assignments with disjoint formal-file ownership.
Reviewers inspected other owners' sources and authored packets. Significant
findings changed the specification: library-only mapping initialization was not a
sufficient native root; template/runtime ownership and conversion provenance needed
explicit seams; SQLite scalar/RETURNING and MariaDB JSON budget behavior required
profile-specific rules; existing package validation needed an exact dependency
closure protocol. The handoff records the final repairs and evidence boundaries.

## Completed second-round milestones

1. **Complete:** preserve the existing task branches/PRs, formal reopening and
   read-only product scope; retain valid earlier jOOQ work without ritual reruns.
2. **Complete:** inspect pinned sources and distinguish direct reuse, extension,
   source translation, unavailable code and unsuccessful attempts.
3. **Complete:** run bounded complete typed DSL-to-database-to-result Native AOT
   experiments for promising routes and record exact environment/result limits.
4. **Complete:** compare attributable costs/maintenance and select the supported
   Dapper.AOT Runtime route. Research stop condition A is met: a route merits
   implementation. Further equivalent runtime experiments are not a prerequisite.
5. **Complete:** replace all 30 generic task packets with concrete execution
   specifications; reconcile exact contracts, snapshots, conversion propagation,
   provider catalog injection, dependency direction and package/CI ownership.
6. **Complete:** final Design is published at
   `8962dceda119d66eba00425a0500bcfcdb93553b` and pinned by substantive Plan
   `5c6a646dabcef9a442de725d265af97b54056d43`. Independent consistency/file-purpose
   review and normal local/GitHub document CI passed; exact runs are in the handoff.
7. **Complete:** this same handoff and the existing PR descriptions record the
   supported decision, actual results, review fixes and limits. Stop for paired
   review without implementing, merging, publishing or deleting the product.
   Metadata-only follow-ups are identified and checked by the latest PR head.

Start dependencies are separate from acceptance dependencies. Foundation provides
compiled shared contracts and ownership, then language/rendering/dialects,
schema/generation, execution/providers and verification harnesses start in parallel.
Real modules and services become mandatory at each declared acceptance gate.
Four database profiles plus specified advanced/nested slices are mandatory final
scope; Parser is optional. Product cutover and retirement have later independent
review and concrete authorization requirements.

## Third-round milestones and delivery gates

1. **Complete:** reverify and retain the existing branches and PRs, prior research
   and product read-only boundary. Opening Plan revision is
   `9685523279e98630d95b2c6a0569022350d22595`; its ordinary CI succeeded.
2. **Complete:** inspect fixed EF Core 11, SDK/Roslyn, MSBuild, ASP.NET Core,
   ComputeSharp and jOOQ sources. The SQL denominator combines 2,165 DSL declarations,
   552 names, dialect DSL, public Step APIs, 433 nested QOM interfaces and concrete
   renderers. Sixty-two families and exhaustive source-name appendices distinguish
   usable implementation, source gaps and non-language APIs.
3. **Complete:** execute full-DAG interception and whole-source transformation
   alternatives. The selected actual SQLite Native AOT suite passed 210 assertions
   across 26 compiled sites, with zero query AST/render/layout/visit/carrier work at
   accepted sites, typed DTOs and unchanged Dapper.AOT Runtime. Preserve exact
   boundaries: this is not full product/four-provider compiler acceptance.
4. **Complete:** fix shared SQL/type/rendering semantics, portable CLR identity,
   schema attributes, compiler stages, typed capture groups, public generated
   factories, normal local build/publish, manifests, diagnostics, profiles, finite
   variants and explicit dynamic fallback. No business-code execution or runtime
   expression interpretation is part of static analysis.
5. **Complete:** reconcile affected architecture/contracts/language/generation/
   schema/execution/package/CI specifications. The 36-node graph separates start
   from real acceptance dependencies and keeps all candidates unauthorized. Every
   available mandatory SQL operation has owned implementation and compiler gates;
   missing bindings cannot masquerade as dynamic structure or unsupported SQL.
6. **Complete:** measure distinct compiled, pre-rendered and runtime paths against
   matched provider and strict handwritten Dapper controls in two native campaigns.
   Record allocations, variance, single-project build costs and generated/native
   size honestly. Prospective product budgets and 16/128/1024-site scale fixtures
   are specified, not claimed to have passed.
7. **Complete:** independent
   owners reviewed other packets, exact source/rights boundaries and dependency
   seams. Published the reviewed Design first, pinned its full immutable commit in
   Plan, passed ordinary local/GitHub document CI and updated the same PR descriptions
   and maintained handoff. The handoff records the observed substantive revisions and
   runs; its latest metadata-only head is checked separately by normal PR CI.

Research stop condition A is met for this round: an extensible, actually
executed route merits implementation. The complete SQL catalogue, schema/build
protocol and component/final-package gates are fixed for the executor. Further
representative experiments are not a prerequisite for choosing the route. Product
implementation, merge, publication, cutover and deletion remain outside this task.

## Source and evidence policy

Every selected upstream is pinned to a release and full commit. Cite the exact
implementation path/symbol and the behavior it establishes. Preserve Apache/MIT
and transitive notices according to source/package ownership; do not equate a
commercial description, API stub or incomplete public test corpus with available
implementation. Reviewed jOOQ semantics are translated into deliberate C# contracts,
not a claim that Java's entire object model was copied unchanged.

Native research uses the isolated official .NET11.0.100 toolchain and the versions
recorded in Design validation. Actual generation, native execution, database rows,
resource behavior and timing are distinct observations. Signature-only compiles
are not functional implementations. Research probes do not satisfy the future
full public API, all package-consumer, platform, feature or performance gates.
The final strict public execution wrappers and complete plan are not claimed to
have been measured or shipped.

The implementation packets freeze prospective correctness and performance gates,
including negative tests and invalid/noisy measurement outcomes. They never
promote skipped cells or warnings suppressed for a diagnostic experiment into a
successful Native AOT result. Full product parity and zero-allocation claims remain
unestablished.

## Document CI and persistence

The existing docs/ledger prose rules select zero checks. The independent ORM graph
uses its registered schema/reference checks; the historical graph and existing
Python dispatcher/workflow semantics are preserved. No product build, database,
benchmark, cross-repository checkout or raw evidence upload is added to document CI.
Future product CI adaptations are fully specified in ORM-CI/ORM-PACKAGE but are not
implemented by this research delivery.

Commit and push reviewable formal milestones in the two allowed repositories.
Keep decisions, source references, concise results, reproduction methods and next
work in Git. Upstream checkouts, generated code, disposable prototypes, binaries,
logs, benchmark outputs, temporary scripts and agent notes remain only in scratch
and are never uploaded to Git, another application or a file library.
