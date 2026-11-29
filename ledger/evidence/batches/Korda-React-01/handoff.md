# Korda-React-01 maintained handoff

Status: research, design and implementation planning reviewed; final repository
delivery in progress. Revision 1.0, 2026-11-29. Product implementation remains
unauthorized.

## Authoritative scope and continuation boundary

Read [research-plan.md](research-plan.md) and the
[implementation plan](../../../../docs/korda-react/README.md).
This is the independent modern C# JavaScript target/ecosystem direction.
Kotlin/JS plus Kotlin Wrappers is the minimum product capability reference;
the complete stable C# inventory independently determines language scope.
React has one declarative strongly typed Props API.

Only IzuSharp/Korda-Design and IzuSharp/Plan change, on task/Korda-React-01.
IzuSharp/Korda is read-only. No main push, merge, deployment or product task
execution is authorized. Historical database/ORM graphs, contract identities
and acceptance states are unchanged. Every future node remains planned_candidate
with implementation_authorized false.

## Published revisions and exact linkage

| Repository | Starting/current main baseline | Published task revision | Review PR |
| --- | --- | --- | --- |
| IzuSharp/Korda-Design | ca66e1150122377a893d44b0c6456cabaa2e4233 | **35a2f96fd5d0f567671989b9daf4d0eb426846ad**: complete reviewed Design | Pending creation |
| IzuSharp/Plan | ab712769a54d1870a73c07f2b8f356aa4821d545 | ba860989de4e140589b6f3dcbe99d84dd75a278f: prior research checkpoint; final plan publication pending | Pending creation |

Both remote main heads were checked again and remain at the listed baselines.
The initial Plan/handoff commit aa4d66d2772b05f4427df31c57b88adf9e16852a was
published before the large parallel research. Design source checkpoint
ae365749d4d12439fe87a61fdb6dafbde49a8cfe and contract checkpoint
be376c34c4215d0c4fc595c3548d4f892f3b8d77 preserve the staged research progression.

The final graph and all 50 direction Markdown files (48 packets, README and
execution protocol) pin the complete Design SHA above and contracts JS-C01–15,
proposed version 0.1.0. There is no moving-main substitute or provisional pin.
The commit containing the final handoff is identified by Git history/PR head;
this file does not manufacture a self-referential commit hash.

## Final architecture and important decisions

- Public Roslyn binding plus explicitly verified syntax/semantic adapters and
  selected synthesis/lowering ports feed one owned BoundModule IR. Stable
  symbol identities are separate from content, ABI and profile revision hashes.
- C# semantic passes preserve widths/overflow/decimal/raw float bits, copy/refs/
  boxing/generic identity, first-pass filters and unwind, custom awaiters/builders,
  iterator disposal and managed string identity. Dynamic IL has a separate
  validated no-eval route; ordinary compiled code remains direct JavaScript.
- A provider-independent JS/declaration AST feeds an isolated build-time Babel
  printer. Output is standard ESM/explicit alternate module formats, declarations,
  source maps and semantic artifacts; no mandatory browser CLR or Wasm runtime.
- The actual TS6 public Program/Checker API supplies the extraction adapter.
  TS7 is a required strict consumer lane, and its shipped unstable embedding API
  was separately tested. BindingGraph retains generics/unions/conditionals and
  exact optional read/write/presence information.
- React uses Component<P> and React.Element(handle, new() { ... }). Optional
  callbacks use the actually compiled new(lambda) shape. Fresh transparent Props
  can erase; observable nominal/boxing/nested optional identity is retained.
  Actual React/npm implementations remain unmodified peers.
- Code First freezes a canonical wire/construction model, generates typed clients,
  exact managed codecs and optional ASP.NET adapters. The built Contracts unit
  precedes consumer context/client generation and final STJ compilation.
- Managed codec functions preserve constructor/init/accessor/callback and duplicate/
  required schedules, fresh decoded string identity and the serializer-owned
  ReadCore/WriteCore scopes. A focused Utf8JsonReader scalar/state port supplies
  ordered byte tokens. Default ordinary bodies buffer bytes then materialize
  synchronously; NDJSON does so per raw-byte frame.
- Codec facade signatures resolve to one compatible managed implementation
  artifact before closure/lowering. This is not a native import or foreign
  exception boundary. Streaming continuation and optimized serializer entry
  modes have distinct hashes and acceptance gates.
- Shared business rules compile from the same C# source for .NET and JS.
  Transitive capability closure includes generated calls, delegates, static
  initialization and retained metadata. Source/map/asset exposure is checked
  separately from dead-code elimination.
- Normal MSBuild/npm/Vite workflows own local builds, watch, maps, refresh and
  deployment artifacts. Compiler, runtime, bindings, React client/server, Code
  First and optional server packages remain independently usable.

The authoritative details and alternatives are in the pinned
[Design](https://github.com/IzuSharp/Korda-Design/tree/35a2f96fd5d0f567671989b9daf4d0eb426846ad/docs/korda-react).
This handoff is an index, not a second definition of those contracts.

## Coverage and actual bounded evidence

The maintained coverage join contains **193 official C# history entries + 24
base/current supplements**, **33 BCL families**, and **60 Kotlin parity rows**.
Internal C#, compatible library members, JS imports and JS/TS exports remain
four distinct support axes. These are required scope, not implemented-feature
counts.

| Area | Executed evidence | Precise limit |
| --- | --- | --- |
| Current baselines | Kotlin 2.4.21; SDK 11.0.100/.NET 11/C# 15; verified Roslyn NuGet 5.12.0; TS6 6.0.3/TS7 7.0.2; React 19.3.1 | Source/package provenance gaps and Kotlin opt-ins are recorded, not hidden |
| C# numeric compiler | 20 actual methods through Roslyn -> typed IR -> JS; 6,225 comparisons for each conservative/optimized route | Bounded accepted operations, not the complete frontend |
| Runtime semantics | 768 Decimal model comparisons; 15 manual semantic models; five EH trace groups; ten string assertions and ten actual native-substitution differences | Hand-lowered/model evidence is explicitly distinct from compiler output |
| Portable IL | Five real DynamicMethod Emit bodies; 612 generated-JS + 612 interpreted comparisons; four verifier negatives | Bounded Int32 instruction set, not a complete PE loader or IL runtime |
| Kotlin and backend | Actual KLIB/ESM/import/export/upstream fixtures, DCE, inline-body invalidation, JVM/JS shared rule and printer/maps/declaration consumers | Not complete Kotlin/Gradle/upstream suite execution |
| TS/npm/React | Real TS6/TS7 positive/negative consumers, 149-node checker graph and C# facade generation, compiled Props, actual JSX output, Chromium/Radix, TanStack, SSR/hydration and Node | Representative libraries and bounded source compilation, not every npm API |
| Full Stack/AOT | Ten-kind wire codec; managed and Native AOT HTTP each pass 31 assertions; 12 exact float-bit wire comparisons | Explicit codec/host fixtures, not product acceptance or throughput |
| Shared C# logic | Four source-compiled pricing methods, 680 differential cases; seven transitive capability cases and two output-exposure controls | No arbitrary business-logic/compiler coverage claim |
| DTO construction/reader | 46 actual .NET observations; 42 generated-plan comparisons; four rejected shortcuts; four EH comparisons; 16 reader inputs/15 real scanner controls | Plans and JS DTO bodies were explicitly hand-modeled; no complete extractor/reader or JS streaming implementation claim |
| Local tools/browser | Actual Vite dev/production, map composition, splitting/DCE, refresh retaining state and generated debugger breakpoint | Linux/one Chromium build; original-source map relation verified separately from debugger UI |

Exact source paths/symbols, immutable SHAs, fixture definitions, commands, failures
corrected and limitations are in the four Design source/validation sets. EF Core,
Razor, Native AOT/ILLink, ICU, client generators and other sources have narrow
reuse/port decisions and licensing records. No complete upstream suite execution
or unmeasured product performance is claimed.

## Independent review and parallel plan

Four actual owners worked concurrently, both in research and formal writing.
C# and Kotlin/backend owners reviewed one another's contracts; the C# owner also
challenged Props representation. The interop owner independently reviewed Full
Stack/tooling/packages/CI and the root-owned packets. Final codec reader/materializer
changes were reread by two other owners; affected .NET/JS experiments were rerun.

Design review records 20 finding groups and their closure: public-operation gaps,
one stable IR, early control-flow planning, legal Props inference, optional/boxing
identity, native/async EH, string interning, portable IL, staged generators,
negative zero, real DTO materialization, ownership/name collisions, server packages,
validation cycles, NoPIA equivalence and suspended logical EH identities.
No blocking architecture question remains from this review.

The graph has **48 nodes**, **47 start edges**, **204 acceptance edges**, and
**245 distinct combined edges**. It is acyclic and final acceptance reaches all
48 tasks. The longest unweighted prerequisite path has **16 nodes / 15 edges**.
These are dependency facts, not a time estimate.

Foundation supplies frozen real interfaces and one-time project seams, then
hands files to domain owners. All 47 other tasks can start against those
interfaces; actual runtime/backend/host modules remain acceptance dependencies.
After that handoff, domain write scopes do not overlap. Integration alone owns
shared project/dependency/suite registration and lockfiles. BCL algorithm shards
are separate from the BCL manifest/resolver/aggregate gate. No task depends on a
finished compiler merely to begin development.

## Actual document CI and scope audit

Design published revision's committed-diff command:

```bash
python3 eng/ci/run.py --base origin/main --head HEAD --event pull_request
```

Result: **Selected checks: none; 0 checks, 0.023 s**. Ordinary Markdown uses the
existing zero-check route. Design CI implementation/workflow did not change.

Plan adds one IndependentGraph registration and meaningful tests of the second
direction. The existing schema, checker, router, diff semantics and Actions
workflow remain in use. Both root and an independent reviewer ran **54 passing
CI self-tests** before final graph integration. Final complete checks are pending
the committed final Plan revision:

```bash
python3 eng/ci/run.py --all --install-dependencies
python3 eng/ci/run.py --event pull_request --base origin/main --head HEAD --list
python3 eng/ci/run.py --event pull_request --base origin/main --head HEAD
```

The final branch includes CI infrastructure changes, so its expected selection
includes self-tests and all current historical/ORM/React content checks.
A React-only graph/packet change remains isolated to React consumers; ordinary
prose selects zero; a shared independent schema reaches its registered consumers.
Running current historical-content checks does not replay product acceptance.

The complete staged Design was reviewed by file owners and the coordinator;
all final graph/packet scopes and references were independently checked.
A focused audit found 129 valid local Design links and 83 valid local Plan links,
consistent table columns and no unregistered JS task references. Allowed changes
are 25 Design direction articles plus root navigation, and the Plan direction,
this maintained batch and necessary CI registration/tests/documentation.
No historical content file is edited.

Raw clones, prototypes, generated bindings, dependencies, binary outputs, browser
captures, logs, benchmarks and agent review material remain outside both
repositories. They are not uploaded as commits or Actions artifacts. No workflow
was changed to upload documents or research output.

## Remaining delivery steps and future product gates

Current delivery steps: publish the committed final Plan, run its applicable
checks, open two unmerged PRs, update this record with actual PRs/results and
perform the final branch/history audit. Stop after that delivery.

Future product work requires separate authority. It must implement and accept the
48 packets, including exhaustive stable-language/member coverage, actual compiled
DTO/reader/writer cases, all selected import/export branches, full host/OS/browser
matrix and finite performance campaigns. True host limits remain explicit:
browser APIs do not supply arbitrary OS/COM/process-address services; portable
arenas or declared Node/native/server adapters are separate capabilities.
No language family was dropped merely because its implementation is difficult.

The SDK Roslyn informational revision and TS7 npm-source identity limitations
remain provenance facts. The chosen frontend uses the separately verified
NuGet/source pair; TS7 published package integrity and source tag are distinguished.
These facts do not block the chosen architecture, and they cannot be silently
converted into a reproducible source-build claim.
