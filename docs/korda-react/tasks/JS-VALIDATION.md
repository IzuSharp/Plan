# JS-VALIDATION — Implement attributable differential and module test harnesses

Status: `planned_candidate`; product implementation is **not authorized**.

Design: [IzuSharp/Korda-Design at 35a2f96fd5d0f567671989b9daf4d0eb426846ad](https://github.com/IzuSharp/Korda-Design/tree/35a2f96fd5d0f567671989b9daf4d0eb426846ad/docs/korda-react), contracts JS-C01, JS-C13, JS-C15 version 0.1.0.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Implement the C13 case/report protocol and one central runner for real .NET, Node, browser, compiler-component and TypeScript lanes. A handwritten fixture may validate a module, but cannot impersonate a source-compiled result.

Use C13's exact observation model. Roslyn oracle package/source is 5.12.0 / `1324e1d34a0490454837a22370e75bbaeecffb87`; Runtime oracle v11.0.0 / `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`. Adapt Roslyn CodeGenOperators/Async/EH and Runtime DecimalTests fixture methods identified in dotnet-sources.md's upstream-test inventory only when the domain owner supplies attribution. Kotlin compiler/TS consumer tests at `9180ce6a7a7d3627f88b424717583f28ddca052d` provide a separate language reference, not C# expected values.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-FOUNDATION .
The harness can be implemented against declared executable/component doubles. Acceptance proves that false output/provenance is rejected; it does not require every future compiler feature to exist. Domain fixture directories are not owned here. JS-INTEGRATION owns final central suite registration changes after initial setup.

| Files | Responsibility |
| --- | --- |
| `tests/JavaScript/Conformance/run.mjs` | Closed CLI, suite/profile selection, process lifecycle and final exit status |
| `Harness/{Manifest,Provenance,Observation,Compare,Processes}.mjs` | Input validation, artifact lineage, exact comparisons, timeouts and cleanup |
| `Harness/{DotNet,Node,Browser,TypeScript}.mjs` | Actual tool adapters with captured identities and deterministic environment |
| `Schemas/{case,report,suite-registry}.json` | Versioned protocol and suite-map schema; read the registry seeded by Foundation and owned by Integration |
| `tests/JavaScript/Oracle/` | Same-source .NET compilation/execution and tagged observations |

## Concrete implementation

1. Validate manifest/schema before starting processes. Resolve each named input/hash/tool identity and refuse empty/unknown suites.
2. Compile the same C# fixture for .NET and the requested JS path; retain input, compiler invocation and output manifest hashes. Component lanes record their earlier entry boundary.
3. Convert observations into exact tagged trees: integer strings, floating bits, decimal words, identity tokens, exception types and ordered event traces.
4. Run positive and negative TS consumers independently under TS6 and TS7 strict/exact-optional settings. Distinguish expected diagnostics from tool failure.
5. Launch HTTP/browser fixtures and clients within one orchestrated lifetime; readiness is an observable endpoint, never a fixed sleep. Always dispose roots, servers and child processes.
6. Implement pass/fail/skipped_with_reason/environment_blocked without coercing missing tools to pass. --require-generated enforces declared compiled-lane provenance.
7. Publish concise machine-readable results and human summaries to product test output, keeping generated/raw material out of Design/Plan.

## Diagnostics and negative behavior

A missing oracle, changed source hash, manually replaced generated body, unsupported schema, timeout, nonzero unexpected process, expected-error absence or mismatched trace must fail. A negative test passing requires its expected diagnostic category and source, not just any crash.

## Validation and expected results

Harness self-tests inject wrong float sign, Int64 precision loss, different object identity, changed filter/disposal order, stale generated artifact and unavailable browser. Each must fail with a distinct reason. Run a real C#/.NET oracle, a separately labeled native-JS control and a manually constructed IR module case to verify the adapters; none is recorded as a Korda source-compilation pass. The real source-compiled smoke belongs to JS-INTEGRATION once the compiler exists, avoiding a Validation/frontend acceptance cycle. Concurrent cancelled cases must leave no subprocesses.

Future product acceptance command (not a command executed by this document PR):

```bash
node tests/JavaScript/Conformance/run.mjs --suite harness --configuration Release --require-generated
```

Harness overhead is outside runtime timers. Bound case output and process time/memory; streaming reports cannot retain every raw trace in memory. A 1,000-case protocol campaign must have storage growth proportional to retained summaries. No benchmark acceptance is inferred from the harness's own speed.

## Delivery and coordination

Deliver the runner/schema/oracle and adversarial harness tests. Publish a clear extension recipe for a domain fixture; do not duplicate per-domain runners. JS-PERFORMANCE uses the same correctness/provenance envelopes but owns its measurement campaign.

`Suites/registry.json` is a read-only input to this task. Foundation seeds it and
JS-INTEGRATION is its only subsequent writer; submit suite registration changes
to that owner. This task owns the registry's validation schema and loader, not
the shared registration data.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.
