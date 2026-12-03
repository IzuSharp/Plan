# Korda JavaScript implementation execution protocol

Direction: Korda-React-01. Status: planned candidates; **implementation is not
authorized** by this research. This protocol supplements every JS task packet.
The graph is the authority for task identities/dependencies; the pinned Design
is the authority for technical decisions.

Design baseline:
[IzuSharp/Korda-Design at becba34ecf8c7d369d65f2c0dcfabca9a819fc22](https://github.com/IzuSharp/Korda-Design/tree/becba34ecf8c7d369d65f2c0dcfabca9a819fc22/docs/korda-react),
JS-C01–JS-C15 declaration candidate version 0.4.0; C07/C10 wire schemas 0.3 and
C03 wire schema 0.3 retain their independent versions. Current operating-system
scope is Linux only; other OS ports are not pending acceptance requirements.
Do not substitute moving main or infer a product pass from these documents.
Earlier profile-specific packet evidence keeps its recorded schema version;
current implementation obligations consume this C03 0.3 Design binding.

The current bounded checkpoint is accepted Profile40 frame storage, as recorded
in the maintained Plan 3.60 handoff. Source002/deployed002 reuse actual build001;
the intervening change is runner-only, with zero additional compiler executions.
The 14/64 positive oracle, four unknown-byte guards, six canonical controls and
failed full 1,084-root request are separate evidence domains. Their publication
does not authorize product implementation or accept a future comparer mechanism.

The accepted route is the pinned Design's `platform-bcl-feasibility-round4.md`:
official shared algorithms, JS platform implementations, a general Runtime and
one static IL/IR pipeline. The user's subsequent instruction authorizes research
integration as specified in `platform-bcl-integration-round4.md`. Join the
component providers and ordinary assemblies to the retained canonical compiler
and Runtime, accept a complete BCL component, then extend the same mechanisms to
thousand-method source reuse and remaining research questions. The standalone
feasibility probe must not become a second long-term compiler.

This authorization covers temporary research, experiments, Design, Plan and the
handoff. It does not authorize changes to the product repository. Historical
feasibility-stop language is superseded by the current instruction; the product
implementation gates below remain in force. Keep semantic Runtime and compiler
layers independent of the selected host adapter. Future hosts may use that seam;
this round does not add mobile-platform studies.

## 1. Before any future product execution

Obtain explicit implementation authority and read the actual current product
AGENTS/build rules. Create an isolated task worktree from the authorized product
baseline. The present study has modified only Korda-Design and Plan; it has not
prepared product commits or granted future workers permission to do so.

Read the packet, each named contract, its exact upstream source symbols and the
bounded evidence relevant to that module. Architecture choices are fixed here;
implementation work should not restart a broad route-selection study. A genuine
new semantic contradiction is reported with a minimal counterexample and a
contract amendment, not silently worked around or excluded.

Dependency acceptance must refer to exact implementation revisions and compatible
schema/runtime ABI. A passing test using a test double is not acceptance of the
real dependency's behavior.

## 2. Start and acceptance are different edges

A start dependency supplies stable types/protocols needed to write and test the
module. An acceptance dependency supplies real behavior needed to accept its
complete delivery. Both edge sets form one acyclic graph.

Most modules start after JS-FOUNDATION because it supplies frozen real types,
seeded project seams and fixtures. They can develop concurrently against
interface-conforming doubles. A compiler frontend does not need a completed React
binding, and an AST printer does not need a completed C# compiler.

This does not remove real integration dependencies. Task/Promise conversions
require actual async semantics; native wrappers require actual numeric/string/
identity/exception representations; Code First codecs require actual wire/runtime
models; app integration requires actual modules. Each packet names those gates.
JS-INTEGRATION and JS-PERFORMANCE can prepare their harnesses early, but cannot
claim final acceptance before their real upstreams pass.

An independent module gate may validate a frozen IR or graph fixture. It reports
that earlier boundary explicitly. Only a case with actual compiler lineage can
be counted as a C#-source-to-JS pass under --require-generated.

## 3. File ownership and foundation handoff

JS-FOUNDATION instantiates the already determined 16 complete declaration files in
one pure Korda.JavaScript.Contracts assembly, without semantic algorithms. It does
not reopen unresolved architecture or design missing records. It records the file, owner, contract version and
hash, then transfers the file to that domain when Foundation is accepted.
The broad foundation setup scope therefore does not create concurrent writers.

After handoff:

- A domain owner edits only its packet's production/test directories.
- JS-IR owns the sole Identity/IrModel declaration files, verifier, visitors and serialization.
- JS-LOWERING owns scheduling/analysis framework, while numeric, value, exception,
  async, pattern and other pass owners edit separate subdirectories.
- JS-C06/C07 owns native/binding metadata; React consumes those seams without a
  React dependency in the compiler core.
- BCL implementation shards own their own runtime algorithms; JS-BCL owns the
  RuntimeContracts declaration file, compatibility manifest/resolver and coverage gate.
- JS-FRONTEND captures source plans and official Emit output; JS-STATIC-IL-IMPORT
  owns verification and canonical body freezing. JS-PORTABLE-IL owns the separate
  dynamic domain. Exact pre-Emit carrier identities survive into validated canonical
  anchors; PDB/source span guesses cannot substitute for that join.
- JS-JSON-READER and JS-JSON-WRITER own token algorithms; JS-WIRE-MATERIALIZATION
  owns ordinary managed read/write schedules; JS-WIRE-CODECS joins typed roots and
  context generation. JS-WIRE-MODEL alone owns WireContracts.
- JS-SOURCE-MAPS owns original/generated origin projection and map composition;
  JS-DEBUG owns debugger sessions and typed variable storage views.
- JS-BUILD owns SDK targets/service, JS-INCREMENTAL owns semantic cache decisions,
  and JS-VITE owns the bundler/dev adapter.
- JS-INTEGRATION is the sole writer for final solution/dependency/suite registration
  and shared npm lockfiles after the foundation setup.
- JS-VALIDATION owns runner/protocol machinery; fixture authors cannot weaken
  the comparator or provenance checks to make their suite pass.

Foundation's independent projects live under `tests/JavaScript/ContractProtocols/`
and run directly before the central runner exists. That fixture directory transfers
to JS-VALIDATION; the seeded `tests/JavaScript/Conformance/Suites/registry.json`
transfers to JS-INTEGRATION. Their temporary creation scopes and permanent owners
are both explicit in the graph.

A packet's parent directory does not confer authority to overwrite another
explicitly assigned subtree. Submit a precise registration/contract-change request
to the shared owner. If a new file genuinely crosses owners, resolve ownership
before parallel edits; do not rely on later merge conflict cleanup.

File tables may use the following explicit path abbreviations. The graph's
write_scopes always supplies the full repository-relative ownership boundary.
An abbreviation must resolve to exactly one owned module; it does not grant a
second root or permission outside those scopes.

| Abbreviation in a packet | Repository-relative base |
| --- | --- |
| Korda.<module>/... | src/JavaScript/Korda.<module>/... |
| Compiler/... in JS-WIRE-MODEL | src/JavaScript/Korda.Contracts.Compiler/... |
| Extraction/... or Validation/... in JS-WIRE-MODEL | src/JavaScript/Korda.Contracts.Compiler/Extraction/... or src/JavaScript/Korda.Contracts.Compiler/Validation/... |
| CodeGeneration/... in JS-WIRE-CODECS | src/JavaScript/Korda.Contracts.Codecs/CodeGeneration/... |
| Registry/... or ScalarPolicies/... in JS-WIRE-CODECS | src/JavaScript/Korda.Contracts.Codecs/ followed by that directory |
| Reader/..., Writer/..., Materialization/..., Serialization/... in their named JSON/wire tasks | src/JavaScript/Korda.Contracts.Codecs/ followed by that directory |
| Maps/... in JS-SOURCE-MAPS | src/JavaScript/Korda.JavaScript.Debugging/Maps/... |
| Build/..., Cli/..., Sdk/... | src/JavaScript/Korda.JavaScript.Build/..., src/JavaScript/Korda.JavaScript.Cli/..., src/JavaScript/Korda.JavaScript.Sdk/... respectively |
| Portability/..., Debugging/... | src/JavaScript/Korda.JavaScript.Portability/..., src/JavaScript/Korda.JavaScript.Debugging/... respectively |
| Fixtures/<suite>/... | tests/JavaScript/Conformance/Fixtures/<suite>/... |
| Harness/..., Schemas/..., Suites/... | tests/JavaScript/Conformance/Harness/..., tests/JavaScript/Conformance/Schemas/..., tests/JavaScript/Conformance/Suites/... respectively |
| Integration/... | tests/JavaScript/Integration/... |
| vite/src/... | packages/javascript/vite/src/... |
| Controls/..., Generated/..., Compiler/..., Runtime/..., React/..., FullStack/... in JS-PERFORMANCE | benchmarks/JavaScript/ followed by that directory |
| Bare Directory.Build.props or Directory.Packages.props in JS-FOUNDATION | src/JavaScript/ followed by that filename, unless an explicit tests path is given |

## 4. Stable test and artifact interface

The central future command is:

```bash
node tests/JavaScript/Conformance/run.mjs \
  --suite <registered-suite> --configuration Release --require-generated
```

C13 defines case/report schemas, tool identities, exact numeric/identity/trace
observations and pass/fail/skipped_with_reason/environment_blocked states.
Foundation's initial contract unit tests can run before the runner exists;
the combined accepted harness subsequently executes the foundation suite too.
No cyclic Foundation -> Validation acceptance dependency is introduced.

Each fixture declares its starting layer: C# source, typed IR, binding graph,
native call plan, wire model or public built application. Expected errors identify
diagnostic category and source, not merely any nonzero exit. A crashing tool is
not the expected rejection of an unsupported source construct.

The domain suite contains positive, negative, boundary and lifecycle cases plus
differential/integration cases where meaningful. Runtime/helper unit tests alone
cannot accept that helper's compiler lowering. Upstream fixtures keep exact
source/test identities and attribution.

Product artifacts are staged and published atomically by manifest. Tests record
their provenance and hashes. Raw output, dependency caches, profiles, generated
bindings, binaries and temporary prototypes never belong in Design or Plan.
This document CI must not run product suites or upload their artifacts.

Require a complete publication/run/manifest identity before executing generated
code. Check output and transitive runtime/provider/binding content hashes; a failed
compile may leave old files on disk but cannot make them eligible for a new pass.
Count features, scenarios, input permutations and output variants separately.
Exact registered helpers, static references and attempted runtime calls are not
interchangeable with asserted per-overload behavior. Preserve arbitrary native
UTF-16 names/literals using their typed code-unit payload, not lossy UTF-8/SerString.

When composing separately reviewed compiler/provider changes, preserve their old
publications and create fresh outputs from the exact original source or PE and
request bytes. Relocate the entire selected import closure: replacing only a
top-level binding manifest can still load an old provider transitively. Audit
intentional exact-key overrides and compare actual dependency paths/hashes before
claiming a common revision. Required multi-module metadata tables are unioned
from every selected owning module with conflicts rejected; the entry module's
table alone is insufficient. Keep independent source reconstruction, current-gate
audits and actual semantic replay distinct in the result, and retain failed
setup attempts separately from language or library failures.

## 5. Performance and semantic responsibility

C13 budgets are candidate implementation gates, not proven product results.
Measure semantically equivalent controls: checked arithmetic, identity, copying,
exact wire values, cancellation and disposal remain inside both compared paths.
A native JS primitive cannot replace an observable C# reference just to reduce
allocations.

Transparent erased representations have no avoidable wrapper when that erasure
is lossless. An observable boxing/nominal/identity requirement may need a wrapper
and is measured honestly. Ordinary compiled code executes directly as JS; an
explicit dynamic-code capability may link its separate portable-IL interpreter.
There is no mandatory interpreter on every ordinary call.

Do not broaden tests indefinitely. Run the packet's meaningful gates, resolve
concrete failures, and stop optional campaigns once the stated evidence is
sufficient. JS-PERFORMANCE owns finite campaigns; module owners provide
attributable controls and fixes.

## 6. Review and change procedure

Before acceptance, an independent reviewer checks:

1. The implementation matches the pinned source semantics and contract.
2. The module's public path was actually exercised and evidence labels are honest.
3. Failure paths, source order, type identity and resource cleanup are preserved.
4. Upstream ports carry exact source/license/test provenance.
5. Owned files and dependency boundaries remain intact.
6. Required real dependencies and affected suites have passed.

A fix changes its owner files and affected fixtures; interface changes also
update all affected consumers and schemas/cache keys. Record the reason and
whether the same Design pin remains sufficient or a formal revision is required.
Do not retain mutually contradictory definitions in separate task packets.

Final product acceptance is JS-ACCEPTANCE, not an individual module's successful
sample. Publication, deployment and merging require the user's later authority.

## 7. Current document CI boundary

Plan registers the new graph through the existing IndependentGraph mechanism.
React graph/packets have their own schema/link checks. Ordinary direction prose
selects zero checks. A shared independent schema change reaches all registered
independent consumers; CI infrastructure changes run self-tests plus current
content checks. Historical graph identities and accepted states remain unchanged.

CI checks the Design SHA format but does not fetch the external repository.
The coordinator verifies the actual published commit and every packet pin.
The final handoff records commands, selected checks, independent review, PRs and
the distinction between research acceptance and future product execution.
