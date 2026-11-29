# Korda JavaScript and React implementation plan

Direction: **Korda-React-01**. **48 planned candidate tasks; product implementation
is not authorized.** This is an independent plan for the complete C# JavaScript
target and ecosystem. Kotlin/JS plus Kotlin Wrappers is the minimum capability
reference; the stable C# inventory independently determines language scope.
React has one strongly typed declarative Props API.

Design baseline:
[IzuSharp/Korda-Design at 35a2f96fd5d0f567671989b9daf4d0eb426846ad](https://github.com/IzuSharp/Korda-Design/tree/35a2f96fd5d0f567671989b9daf4d0eb426846ad/docs/korda-react),
contracts JS-C01–JS-C15, proposed version 0.1.0. Every task packet and the graph
must carry that same immutable revision. These documents do not change historical
ORM/database task identities or acceptance states.

## Read and execute the plan

1. Read the pinned Design README, architecture, Target Profile, C# inventory,
   Kotlin parity matrix and authoritative contract index.
2. Read [execution-protocol.md](execution-protocol.md), then the selected packet
   and its upstream source/evidence references.
3. Use [implementation-graph.json](implementation-graph.json) as the authority for
   identities, start/acceptance dependencies, owned paths and required contracts.
4. Obtain separate product implementation authority before creating product
   changes. The current delivery modifies only Design and Plan.

The maintained [research plan](../../ledger/evidence/batches/Korda-React-01/research-plan.md)
and [handoff](../../ledger/evidence/batches/Korda-React-01/handoff.md) record the
actual research, review, CI and publication state. Future acceptance commands in
packets describe product work; they were not executed as document-repository CI.

## Task groups and public boundaries

Each packet specifies frozen inputs, exact owned paths, relevant source revisions
and symbols, concrete algorithms, diagnostics, positive/negative/differential
tests, acceptance commands, performance responsibility and integration rules.
Cross-module records have one Design owner; packets consume those records instead
of redefining them.

| Group | Count | Task packets |
| --- | ---: | --- |
| Foundation, evidence and final gates | 5 | [JS-FOUNDATION](tasks/JS-FOUNDATION.md), [JS-VALIDATION](tasks/JS-VALIDATION.md), [JS-INTEGRATION](tasks/JS-INTEGRATION.md), [JS-PERFORMANCE](tasks/JS-PERFORMANCE.md), [JS-ACCEPTANCE](tasks/JS-ACCEPTANCE.md) |
| C# frontend and semantic lowering | 12 | [JS-FRONTEND](tasks/JS-FRONTEND.md), [JS-DECLARATIONS](tasks/JS-DECLARATIONS.md), [JS-LOCATIONS](tasks/JS-LOCATIONS.md), [JS-NUMERICS](tasks/JS-NUMERICS.md), [JS-DECIMAL](tasks/JS-DECIMAL.md), [JS-PATTERNS](tasks/JS-PATTERNS.md), [JS-EXCEPTIONS](tasks/JS-EXCEPTIONS.md), [JS-ASYNC](tasks/JS-ASYNC.md), [JS-ITERATORS](tasks/JS-ITERATORS.md), [JS-PORTABLE-IL](tasks/JS-PORTABLE-IL.md), [JS-DYNAMIC](tasks/JS-DYNAMIC.md), [JS-LANGUAGE-COVERAGE](tasks/JS-LANGUAGE-COVERAGE.md) |
| IR, backend, modules and optimization | 7 | [JS-IR](tasks/JS-IR.md), [JS-LOWERING](tasks/JS-LOWERING.md), [JS-JS-AST](tasks/JS-JS-AST.md), [JS-EMITTER](tasks/JS-EMITTER.md), [JS-MODULE-LINK](tasks/JS-MODULE-LINK.md), [JS-DCE](tasks/JS-DCE.md), [JS-INCREMENTAL](tasks/JS-INCREMENTAL.md) |
| Compatible standard library | 7 | [JS-COLLECTIONS](tasks/JS-COLLECTIONS.md), [JS-TEXT](tasks/JS-TEXT.md), [JS-REGEX](tasks/JS-REGEX.md), [JS-TIME-GLOBALIZATION](tasks/JS-TIME-GLOBALIZATION.md), [JS-IO-HOST](tasks/JS-IO-HOST.md), [JS-MATH](tasks/JS-MATH.md), [JS-BCL](tasks/JS-BCL.md) |
| Native interop and typed npm generation | 4 | [JS-INTEROP](tasks/JS-INTEROP.md), [JS-TS-EXTRACT](tasks/JS-TS-EXTRACT.md), [JS-BINDING-IR](tasks/JS-BINDING-IR.md), [JS-BINDING-GENERATOR](tasks/JS-BINDING-GENERATOR.md) |
| Browser, Node and React ecosystem | 4 | [JS-DOM](tasks/JS-DOM.md), [JS-NODE](tasks/JS-NODE.md), [JS-REACT](tasks/JS-REACT.md), [JS-REACT-ECOSYSTEM](tasks/JS-REACT-ECOSYSTEM.md) |
| Code First and shared business logic | 5 | [JS-WIRE-MODEL](tasks/JS-WIRE-MODEL.md), [JS-WIRE-CODECS](tasks/JS-WIRE-CODECS.md), [JS-CLIENT](tasks/JS-CLIENT.md), [JS-SERVER](tasks/JS-SERVER.md), [JS-SHARED](tasks/JS-SHARED.md) |
| Local build, debug and distribution | 4 | [JS-BUILD](tasks/JS-BUILD.md), [JS-VITE](tasks/JS-VITE.md), [JS-DEBUG](tasks/JS-DEBUG.md), [JS-PACKAGES](tasks/JS-PACKAGES.md) |

JS-BCL is the exact-member compatibility manifest, resolver and aggregate gate.
Its owner does not implement all library algorithms in one directory. The
language/collection/numeric/dynamic owners and five additional library shards
provide separate modules and reports. Full Stack and application tests join them
at Integration; they do not create a BCL-to-Build dependency cycle.

JS-PORTABLE-IL supplies validated IL-to-owned-IR and the optional no-eval dynamic
executor. JS-DYNAMIC consumes it for expression compilation, Reflection.Emit and
portable dynamic assembly capabilities. Ordinary C# output remains statically
compiled JavaScript and has no mandatory interpreter.

## Actual parallelism and exclusive ownership

The graph has 47 start edges: every task after Foundation can begin from its
accepted interfaces, seeded project seams and fixtures. This is potential module
parallelism, not a claim that 47 workers ran during this research. Four research
owners actually ran concurrently, and formal documents/packets were also written
concurrently under disjoint ownership.

Foundation seeds public records/interfaces in their final owner directories,
without production semantic stubs. Once accepted, it transfers those files to
their domain owner. Backend, runtime, checker, React, wire and tool workers can
then test against interface-conforming doubles. They do not wait for a complete
frontend to begin writing code or claim that doubles satisfy final acceptance.

After the one-time handoff, graph scopes have no overlapping domain writers.
JS-INTEGRATION exclusively owns shared solution references, dependency pins,
central suite registration and npm lockfiles. JS-VALIDATION owns the registry
schema/loader and consumes the registry as read-only input. Domain workers submit
specific registration changes to the shared owner.

Acceptance edges retain real behavior dependencies. Native interop consumes actual
async, exception, value/string and backend modules; React/browser/Node require
real iterator adapters; wire materialization requires actual managed construction
and runtime semantics. The final gate transitively includes all 48 tasks.

## Dependency depth and critical paths

The combined start/acceptance graph is acyclic. It contains 204 acceptance edges
and 245 distinct combined edges; six Foundation prerequisites appear at both
gates. Its unweighted longest prerequisite path has **16 nodes / 15 edges**.
This is dependency depth, not a calendar-duration estimate: task effort and team
capacity have not been measured.

One longest path is:

| Segment | Ordered tasks on that path | Why this segment is a real acceptance gate |
| --- | --- | --- |
| Semantic representation | FOUNDATION → IR → FRONTEND → DECLARATIONS → LOCATIONS | Exact binding, construction and managed value/reference behavior |
| Runtime/native boundary | TIME-GLOBALIZATION → TEXT → INTEROP | Complete selected text/culture behavior and identity-preserving native conversion |
| Build artifacts | MODULE-LINK → INCREMENTAL → BUILD | Real ABI resolution, semantic invalidation and reproducible project orchestration |
| Application completion | VITE → DEBUG → INTEGRATION → PERFORMANCE → ACCEPTANCE | Actual dev/debug workflow, composed application, attributable measurement and independent final reconciliation |

IR/emitter/checker/binding-model/harness acceptance can proceed in the first
post-Foundation layer. Numeric, decimal, frontend, pass scheduling and binding
generation occupy the next layer. Runtime, code generation, npm/React and Full
Stack branches then converge independently. Parallel preparation is possible at
every layer because start gates are distinct; the table does not require workers
to remain idle until every earlier acceptance finishes.

There are other equally deep paths. Do not use this one path to omit DCE, dynamic
IL, full language coverage, Code First, Node/SSR or package consumers. The final
transitive-closure check includes all of them. A future schedule should attach
measured effort/capacity to this graph and recalculate, without inventing new
technical prerequisites merely for scheduling convenience.

## Acceptance and evidence discipline

The profile covers 193 official historical C# entries plus 24 base/current
supplements, 34 BCL families and 60 Kotlin parity rows. Four support axes remain
separate: internal C#, compatible library members, JS imports, and JS/TS exports.
The matrices define future coverage; bounded research observations do not mark
the product rows implemented or verified.

Domain gates report actual compiler/module lineage. Generated C# behavior is
compared with .NET; native boundaries use actual JS libraries; declarations have
strict TS6 and TS7 consumers. Positive/negative tests retain exact diagnostic and
source expectations. Exceptions, identity, overflow, optionality, cleanup and
platform restrictions are not removed to make the output look more like JS.

JS-INTEGRATION composes the real compiler/runtime/binding/build packages. It runs
ordinary C# source, React and real npm packages, shared logic, exact Code First
clients and managed/Native AOT server fixtures. JS-PERFORMANCE measures matched
controls and future candidate budgets. JS-ACCEPTANCE reconciles all coverage,
source/license records, platform limitations and independent reviews.

No product deployment, public package publication, main push or merge is implied
by any packet. A future scope change needs explicit authority and a versioned
contract/plan amendment.

## Document CI and isolation

The new graph is one additional `IndependentGraph` registration. It reuses the
existing schema, checker and router; it does not add product test jobs or change
historical graph membership. CI infrastructure changes run self-tests and current
registered content checks; React-only graph/packet changes select only React
consumers, and ordinary prose selects zero checks.

Applicable commands, run against committed bounds, are:

```bash
python3 eng/ci/run.py --all --install-dependencies
python3 eng/ci/run.py --event pull_request --base origin/main --head HEAD --list
python3 eng/ci/run.py --event pull_request --base origin/main --head HEAD
```

The handoff records final selections/results and the exact Design pin. CI verifies
SHA format; the publication audit independently verifies the actual published
Design commit and matching packet pins. No source clone, prototype, generated
binding, raw log, benchmark output, binary, screenshot or agent report belongs in
either document repository or an Actions artifact.
