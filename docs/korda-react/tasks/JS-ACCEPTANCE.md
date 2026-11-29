# JS-ACCEPTANCE — Reconcile complete coverage, independent review and product evidence

Status: `planned_candidate`; product implementation is **not authorized**.

Design: [IzuSharp/Korda-Design at 35a2f96fd5d0f567671989b9daf4d0eb426846ad](https://github.com/IzuSharp/Korda-Design/tree/35a2f96fd5d0f567671989b9daf4d0eb426846ad/docs/korda-react), contracts JS-C01, JS-C02, JS-C03, JS-C04, JS-C05, JS-C06, JS-C07, JS-C08, JS-C09, JS-C10, JS-C11, JS-C12, JS-C13, JS-C14, JS-C15 version 0.1.0.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Check the entire independently inventoried C# target and Kotlin baseline against actual implementation evidence, packages and review. This is a future product acceptance task, separate from completing the present research/design PRs.

Consume the exact graph-pinned Design contracts and source inventory plus actual accepted product revisions. Kotlin `9180ce6a7a7d3627f88b424717583f28ddca052d`, Roslyn `1324e1d34a0490454837a22370e75bbaeecffb87` and Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce` are baseline references; any upgrade requires a fresh inventory/source comparison. Research pass counts cannot replace product reports.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-INTEGRATION, JS-PERFORMANCE, JS-LANGUAGE-COVERAGE, JS-PACKAGES .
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

## Delivery and coordination

Deliver the future product acceptance record and traceable evidence index. It does not grant publishing/merge/deployment authority. The present Plan remains implementation_authorized false until the user explicitly starts product execution.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.
