# JS-ACCEPTANCE — Reconcile complete coverage, independent review and product evidence

Design baseline: [b4bd59c639f7db5ac36876c1c642ca3b407e263b](https://github.com/IzuSharp/Korda-Design/tree/b4bd59c639f7db5ac36876c1c642ca3b407e263b/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.

Design revision: 0.4 candidate; use the final immutable `design.commit` in the implementation graph and the complete public-contracts declaration units.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Check the entire independently inventoried C# target and Kotlin baseline against actual implementation evidence, packages and review. This is a future product acceptance task, separate from completing the present research/design PRs.

Consume the exact graph-pinned Design contracts and source inventory plus actual accepted product revisions. Kotlin `9180ce6a7a7d3627f88b424717583f28ddca052d`, Roslyn `1324e1d34a0490454837a22370e75bbaeecffb87` and Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce` are baseline references; any upgrade requires a fresh inventory/source comparison. Research pass counts cannot replace product reports.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-INTEGRATION, JS-PERFORMANCE, JS-LANGUAGE-COVERAGE, JS-PACKAGES.
Acceptance machinery and schemas can be prepared after Foundation. Final completion requires the real integration/performance/coverage/package gates and every transitive task. Do not mark this task or any candidate implemented during the document-only research phase.

| Files | Responsibility |
| --- | --- |
| `eng/javascript/acceptance/{collect,coverage,provenance,review}.py` | Validate report identities, evidence joins and unresolved gates |
| `docs/JavaScript/acceptance/` | Maintained target/matrix/review/limitation/release-candidate conclusions |
| `Fixtures/acceptance/` | Forged/missing/stale evidence and false-completion negatives |

## Concrete implementation

1. Join each stable C# history/base-spec row, BCL family/symbol manifest, Kotlin parity row and ecosystem capability to its implementation and actual fixture reports.
2. Keep language, BCL, imports and exports separate; verify every intentionally limited boundary has platform evidence and a concrete diagnostic/adapter route.
3. Check exact product/design/compiler/runtime/package hashes, generator lineage, upstream attribution and no substituted handwritten output in compiled lanes.
4. Require independent reviews by people/agents who did not author each major subsystem. Record findings, fixes, affected reruns and explicit unresolved items.
5. Validate local build/debug/package/deploy artifacts on Linux and each declared Linux browser/Node profile. Linux is the only current operating-system scope; other OS ports are not pending acceptance gates. Missing environment evidence cannot become universal support.
6. Reconcile performance budgets and resource cleanup separately from correctness. An unstable benchmark is unresolved even when semantics pass.
7. Produce a concise acceptance decision with exact scope, remaining product limitations and future work. No language feature is removed merely to make the matrix green.

## Diagnostics and negative behavior

Reject missing capability rows, unexplained exclusions, stale/unmatched reports, unreviewed source ports, incomplete cross-runtime lineage, fake platform passes and suppressed budget failures. Unsupported implementation is not evidence of platform impossibility. Product release cannot be accepted from document CI.

## Validation and expected results

Seed acceptance inputs with a missing C# feature, falsely merged import/export state, unsupported member labeled platform-limited, forged output hash, skipped browser labeled pass, unclosed review issue and unresolved timing budget. Each must fail with a precise trace. A complete valid small synthetic manifest tests the machinery; real final acceptance then consumes the full product reports.

Future product acceptance command (not a command executed by this document PR):

```bash
node tests/JavaScript/Conformance/run.mjs --suite acceptance --configuration Release --require-generated
python3 eng/javascript/acceptance/collect.py --require-all --require-independent-review
```

Acceptance aggregation should stream summaries and scale with coverage/report references. It neither reruns indefinite benchmarks nor relaxes their thresholds. The final report distinguishes irreducible semantic cost from avoidable abstraction overhead.

## Round-two coverage reconciliation

Join exact C# feature and compile-time diagnostic identities, exact BCL
member/overload obligations, Kotlin's real platform restrictions, native imports,
JS/TS exports and real npm/runtime consumers separately. A statically referenced,
registered, attempted or behaviorally verified member has a different evidence
state. Every important source algorithm has its actual implementation owner,
positive/negative acceptance and explicit deferred product branch.

The frozen canonical IR and complete producer/consumer contracts must be resolved
before product Foundation starts; Foundation does not absorb open research.
Validate the full rebuilt task graph with unique active write ownership and
acyclic start/acceptance edges. Task count is derived from real responsibilities;
the original 48 nodes are a historical checkpoint, not a maximum or a target.

Accept Linux only in this direction. A current browser engine or Linux x64 run is
not evidence for every engine or CPU; report only actual declared profiles.
Normal local build/test/package/deployment artifacts are assessed without granting
external publication authority. Document/graph CI remains separate from compiler
and product execution evidence.

## Delivery and coordination

Deliver the future product acceptance record and traceable evidence index. It does not grant publishing/merge/deployment authority. The present Plan remains implementation_authorized false until the user explicitly starts product execution.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Reconcile target entries, method/accessor entries, resolved physical methods, known deferrals, attempted discovery roots, actual imports, verified roots, static publications and finite behavior methods separately. Current counts are 10,589 pipeline roots, 97 imported roots, 43 verified/published roots and two finite behavior methods; The five bodyless GC helper declarations are secondary dependencies of instance closures and add no distinct roots or official-body credit. The first-12 selector partition is not the all-43 qualification; overlapping initializer/receiver/runtime tags are not added as disjoint counts. Maintain all actual failures and unknown joins/contexts with complete family totals. Inherited assertions are not added to a new reviewer count. The historical MethodDef/dependency totals remain documented_not_recounted unless their original raw inventory is actually checked. A fully attempted queue is not full BCL behavior support; preserve the historical mixed union and all 75 planned-candidate states.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.
