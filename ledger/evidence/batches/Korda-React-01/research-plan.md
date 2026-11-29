# Korda-React-01 research and delivery plan

Status: research, design, implementation planning and repository delivery complete.
No production implementation or product acceptance claim.
Revision: 1.1. Date: 2026-11-29.

## Mandate and authority

Design a modern C# JavaScript target with Kotlin/JS and Kotlin Wrappers as the
minimum product capability reference. Research the entire stable C# language
independently: Kotlin is not a ceiling on C# support. Deliver source-backed
architecture, bounded executable experiments, public contracts and an independent,
implementation-ready parallel task graph. This study does not implement the
production product.

The user's final supplement supersedes the earlier invitation to use a React
Fluent Builder: React has one strongly typed, declarative Props model. Investigate
object initializers, target typing, required/init properties, collection expressions,
generics and lambdas. Do not maintain multiple equivalent component authoring APIs.
Type representation, children, callbacks, optional values, property composition,
binding generation and lowering must be determined from source and experiments.

Only IzuSharp/Korda-Design and IzuSharp/Plan may change, on
`task/Korda-React-01`. IzuSharp/Korda is read-only. Do not push main, merge PRs,
execute future product tasks or modify unrelated directions. Deliver two reviewable
PRs after the research gates pass; external blocks must remain explicit if they do not.

## Baselines and isolation

| Repository | Initial main commit | Role |
| --- | --- | --- |
| Korda-Design | ca66e1150122377a893d44b0c6456cabaa2e4233 | Maintained research conclusions, target profile, contracts and design |
| Plan | ab712769a54d1870a73c07f2b8f356aa4821d545 | This plan, handoff, task packets, dependency graph and delivery status |

No task branch or matching PR was found at startup. Use independent task-named
worktrees. Proposed formal paths are `docs/korda-react/` in each repository;
maintain this plan and [handoff.md](handoff.md) in this batch directory. Preserve
historical task identities, statuses and accepted conclusions. Check current remote
heads again before publishing final changes.

## Product scope

The target emits standard JavaScript and normal web assets. C# application logic,
React, npm, browser APIs, Node extensions, shared contracts and compatible shared
business logic are first-class concerns. React and npm implementations remain
upstream dependencies. A browser CLR or .NET WebAssembly runtime is not the main
execution mechanism. Necessary, independently trimmable semantic helpers are
allowed; JavaScript still has its own garbage collector.

Keep frontend, compiler core, IR/lowering, emitter, optimizer, standard library,
interop, binding generation, framework bindings, Code First and tooling separated.
No compiler dependency on React, one npm package, an ORM or a server implementation.
Do not assume arbitrary NuGet/OS APIs can run in a browser, or that C#-to-TypeScript
automatically preserves C# semantics.

## Research streams and ownership

The first plan and handoff must be committed and pushed before large parallel
research starts. The environment currently exposes four concurrent agent slots;
one coordinator and up to three independent researchers can work simultaneously.
Research, formal document writing and future product implementation are three
separate parallelism requirements.

| Stream | Questions and authoritative inputs | Expected outputs and validation |
| --- | --- | --- |
| R1: Kotlin baseline and compiler | Stable Kotlin compiler/stdlib, IR, JS passes, linker, DCE, incremental caches, exports, tooling, official tests | Pinned source map; real support/limitations per capability; pass and module contracts; executable local probes where available |
| R2: C# semantic frontend and runtime | C# specification; Roslyn public operations/CFG versus Bound Tree/lowerers; IL; Runtime/CoreLib/AOT/ILLink; EF Core and Razor | Complete language inventory; CLR-versus-JS semantics; frontend route comparison; numeric/value/ref/async probes; runtime and trimming contracts |
| R3: interop, bindings and React | Kotlin Wrappers and its actual generator; TypeScript and typescript-go; React/DOM and representative real npm declarations | Checker-driven mapping; strong Props model; import/export separation; real-library positive/negative tests; React behavior and integration evidence |
| R4: Full Stack, toolchain and integration | ASP.NET Core, System.Text.Json generation, client generators, Node/browser build tools, source maps and tests | Wire contracts, shared-code target filtering, build/IDE/debug and deployment contracts; differential harness; integration and review |

Streams may be regrouped after source inspection. The coordinator owns this plan,
the handoff, cross-stream contracts, graph assembly, scope isolation and final
publication. Each researcher owns distinct formal files; raw reports and experiments
remain outside both repositories. No simultaneous edits to the handoff or graph.

## Version and evidence policy

Independently establish the latest stable releases actually verifiable at execution
time, with release source, release status, tag and immutable commit. Do not infer a
version from the calendar, previous conversations or a main-branch feature. Record
prerelease or unverified status explicitly. Separate upstream stable capability,
local tool availability and proposed Korda support.

Every important conclusion must identify appropriate specification/source symbols,
upstream tests, local reproduction, positive/negative cases and limitations.
Use distinct labels: source-confirmed, locally-validated, design-inference,
unverified, falsified and environment-blocked. A handwritten JS example is not a
C# compiler result, and a TypeScript type-check is not a C# semantic proof.

## Mandatory coverage record

Create a capability matrix and C# JavaScript Target Profile covering language,
standard library, interop, exports, ecosystem, modules, optimization, shared code
and tooling. Each capability records:

1. Kotlin/JS counterpart, exact source and actual support/platform limitations.
2. C# counterpart and official Roslyn/.NET semantic authority.
3. Proposed lowering, direct reuse/port and independently implemented portions.
4. Separate C# internal language, standard library, JS import and JS/TS export status.
5. Local verification, missing evidence and diagnostic/boundary behavior.
6. Implementation task, acceptance cases and justification for any true exclusion.

Independently enumerate all stable C# feature generations and current feature
specifications. Do not group language constructs so broadly that important C#-only
features disappear. Difficulty is not a platform impossibility. If an important
Kotlin capability lacks a credible Korda route, inspect further mature sources and
test alternatives rather than reduce scope or declare completion.

## Experiments and decisions to resolve

- Compare Roslyn public semantic APIs, selected source-level lowerers, a maintained
  frontend fork and IL input on semantic fidelity, source maps and maintenance.
- Compare direct JS, TS intermediate and JS plus declarations. Establish whether
  a mature emitter/checker can be reused without losing C# integer, value, generic,
  exception, evaluation-order and lifetime behavior.
- Exercise overflow/division/64-bit/decimal, mutable struct copies, boxing,
  constrained dispatch, refs, closures, iterators, async/cancellation and disposal
  against .NET; distinguish full prototype results from isolated helper probes.
- Inspect actual Kotlin pass ordering, module/link and standard-library decisions.
- Exercise missing/null/undefined, overloads, callbacks, receivers, Promise and
  modules through the proposed interop mechanism.
- Run TypeScript Checker against real npm declarations, including unions,
  intersections, conditionals, mapped/indexed/template literal types and generics.
  Do not hide mapping gaps behind object/dynamic.
- Validate one canonical Props API, required/optional fields, children, key/ref,
  callback identities, property ordering and real React rendering behavior.
- Validate Code First serialization, errors, cancellation and compatible shared
  logic, including server-only code exclusion. Network calls remain explicit.
- Establish source-map, incremental invalidation, module, local build and browser
  test contracts. Measure bounded baselines with stated limitations.

## Formal design and implementation planning

The Design deliverable must define concrete data structures, stage interfaces,
pass ordering, conversion rules, diagnostics, package boundaries, lifecycle,
extension mechanisms and real developer examples. Pin mature source reuse and its
license/maintenance consequences. Alternatives need evidence-based decisions.

Each future Plan packet must contain a unique ID; pinned Design contract; upstream
version/SHA/path/symbol; owned files; inputs/outputs; signatures; algorithms;
implementation steps; diagnostics; prerequisites/non-goals; positive, negative,
boundary, differential and integration cases; exact expected results; validation
commands; measurable performance gates; and coordination rules. Future tasks stay
`planned_candidate` and `not_authorized`.

Create an independent DAG using stable contracts and test doubles so frontend,
IR, lowering, emitter, runtime, interop, binding generation, React, Code First and
tooling can proceed in real parallel worktrees. Keep true dependencies and explicit
file ownership. Do not make the finished compiler a universal prerequisite.

## Repository and CI policy

Read and preserve the repositories' current Path -> Type -> Check -> Dependency
Impact CI. Startup plan/handoff are prose covered by `ledger/*.md` and require no
new check. Design `docs/*.md` already covers nested articles. The current Plan
IndependentGraph mechanism can host a new isolated direction; inspect its fixtures
before registering the graph. Reuse schemas and checks where they fit; change
runner/workflow only for a demonstrated general requirement.

Respect the different PR diff semantics of the repositories. Run applicable local
checks and, for CI changes, meaningful positive/negative and real-Git selection
self-tests. Do not add product compiler/npm/database test jobs or artifact uploads.

Only maintained plans, designs, contracts, concise final evidence and necessary
document CI may be committed. Keep clones, prototypes, generated bindings,
dependencies, raw logs, benchmarks, binaries and temporary scripts outside the
repositories. Inspect the full staged diff before every commit; no blanket add.

## Review and completion gates

Independent reviewers must challenge source fidelity, C# semantics, realistic
parity, compiler/ecosystem separation, Props consistency, task readiness, parallel
ownership, CI routing and evidence honesty. Repair findings and repeat affected
validation. Simple React success, document count or green document CI cannot
establish overall compiler acceptance.

Completion requires source-backed route selection, necessary local experiments,
full target/matrix/source mapping, detailed Design and Plan, reviewed independent
DAG, passing applicable CI, clean branch/history audit, pinned cross-repository
versions, current handoff and two unmerged PRs. An objectively blocked gate stays
open with attempted alternatives, impact and a precise continuation action.

## Progress

| Stage | State | Exit evidence |
| --- | --- | --- |
| Repository baseline and constraints | Complete | Current main SHAs and contributor/CI audit; isolated worktrees and direction |
| Initial plan/handoff publication | Complete | Plan aa4d66d2772b05f4427df31c57b88adf9e16852a, pushed before parallel research |
| Parallel source research and experiments | Complete for this research scope | Four actual concurrent owners; four maintained source/validation sets distinguish generated paths, manual models, source inspection and limits |
| Formal contracts and target profile | Complete and published | Reviewed Design 35a2f96fd5d0f567671989b9daf4d0eb426846ad; JS-C01–15, 193 C# history entries +24 supplements, 33 BCL families, 60 Kotlin parity rows |
| Detailed parallel implementation packets | Complete | 48 packets and acyclic graph; separate start/acceptance gates, exclusive domain ownership and exact Design pin |
| Independent technical review | Complete | Cross-owner review, affected reruns and final rereads; 20 recorded finding groups closed, including DTO construction/reader/EH and exact managed codec mapping |
| Repository CI and final PR delivery | Complete | [Design PR #25](https://github.com/IzuSharp/Korda-Design/pull/25) and [Plan PR #42](https://github.com/IzuSharp/Plan/pull/42) are open and unmerged; local Design selects zero, Plan full/PR modes pass seven checks and 54 self-tests each, and both checkpoint Actions runs succeeded; exact revisions and final prose delta are in the maintained handoff |

The final codec review added a bounded 46-observation .NET source-generated
serializer oracle, 42 generated-plan comparisons, four rejected shortcut controls,
four EH comparisons and the ordered-reader source/experiment decision. It did not
relabel hand-modeled constructor bodies as source-compiled product output.

The graph has 48 nodes, 47 start edges, 204 acceptance edges and 245 distinct
combined edges, with a longest prerequisite path of 16 nodes/15 edges. Every
node reaches final acceptance. These are structural scheduling facts, not effort
estimates. The final handoff is the authority for actual PRs and CI delivery state.
