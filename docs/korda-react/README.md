# Korda JavaScript and React implementation plan

Direction: **Korda-React-01**, maintained Plan **3.59**. **75 planned candidate
tasks; product implementation is not authorized.** The operating-system scope
is **Linux only**. Browser, Node, worker and server-rendering capabilities have
separate declared profiles. Kotlin/JS plus Kotlin Wrappers is the minimum product
reference; the independent stable C# inventory determines language scope. React
has one strongly typed declarative Props API.

This revision records accepted bounded Profile39. The graph, all 75 task packets
and execution protocol bind published Design
[`b181ecd9e2dcfd0d079ce8fd0b411577b4f7e465`](https://github.com/IzuSharp/Korda-Design/tree/b181ecd9e2dcfd0d079ce8fd0b411577b4f7e465/docs/korda-react),
tree `f46c472998c5877ddc9fecba4061134682efbb46`. Its exact-head
[Documentation CI run 47039036102](https://github.com/IzuSharp/Korda-Design/actions/runs/47039036102)
succeeded. The Design and Plan PRs remain open and unmerged. JS-C01–JS-C15
remain declaration candidate 0.4.0, public C03 remains **0.3**, and all sixteen
shared declaration sources and the Runtime template are unchanged from accepted38.

## Current research and finite results

Continue official shared BCL algorithms, exact JavaScript platform contracts and
one retained Producer → independent Verifier → public C03 Consumer/Babel → shared
Runtime route. Ordinary SDK-reference assemblies use that same compiler.

Profile39 admits the original adjacent constrained Object.ToString call only for
a concrete closed ordinary or ref-struct receiver with an admitted representation
and its own exact physical managed override. Producer and Verifier separately
resolve the original class slot. They retain original evaluation, readonly and
borrow permissions, original defensive-copy IL and strict target initialization.
A slot-only Object declaration has null C03 Body; it is not a platform binding
or a generated method. A later executable demand must still upgrade or retain the
original body. Global physical body closure remains conservative.

| Actual gate, per ordinary or compact output | Complete result | Generated / invoked / contexts | Base Object.ToString calls |
| --- | --- | --- | ---: |
| Ordinary mutable/in/readonly/throw, reference shadow, borrowed mutable/in/readonly/throw | 9 cases; 65 Int32 values | 37 / 37 / 37 | 0 |

Both outputs match every prewritten integer and the same original CLR oracle.
Eight original constrained sites, zero box instructions and two original
defensive-copy paths retain their physical identities. Value and referent
mutations, string contents, strict cctor count, catches and finally counts agree.
The recorded final Runtime snapshots match, with no active frame/EH state or host
operation. The independent core/retained-positive audit verifies 1,041 distinct
pins without additional compiler or target execution.

Six canonical single-cause controls reach their exact independent Verifier rules.
An interrupted fourth-control coordinator check confused equivalent enum-flag
spelling; its original canonical artifact is reused without rerunning completed
controls or changing the expectation. Combined actual totals are six Canonicalize
and six Verifier processes, zero Consumer and zero targets. A separate file-only
audit reconstructs complete canonical transport and applicable hashes. The omitted
body retains its old edge digest and is rejected by physical body closure before
digest validation; no valid replacement-body digest is claimed.

A separate legal no-own-override fixture receives the prewritten Producer refusal.
Its initial coordinator summary searched stderr instead of the structured failure;
file-only review confirms the exact original category/code without rerunning it.
N0 has zero CLR, Verifier, Consumer or target executions. Inherited boxing fallback,
open allows-ref-struct domains and complete generic/ref-like dispatch remain open.
Accepted39 freezes 155 implementation/tool files, sixteen unchanged declarations
and 26 evidence pins. Prior cloning, Sqrt, RVA, native64 and vector gates retain
their original scope; they are not new Profile39 executions.

## Current complete-root frontier

The same ordered **1,084 roots, 184 PEs and five provider families** now pass the
old constrained precheck. One Producer attempt stops after **29.334 seconds** at
original **String.FormatHelper 0600094d, IL17 localloc**, with
`UNKNOWN/PROFILE_REFUSED`. All 903 frozen pins remain unchanged. The seven-method
physical dependency chain remains ICollectionToArray → grouping ICollection.CopyTo
→ ThrowIfNegative → ThrowNegative → SR.Format → String.Format → FormatHelper.

This is progress into actual instruction inference; IL17 precedes IL73/79 in
bytecode order. It is not execution through the later constrained call. The
attempt has zero Verifier, Consumer, CLR and JavaScript runs, no imported failed
body and no accepted combined publication. The historical profile23/campaign014
partitioned union remains 1,078 eligible original/source-generated LINQ MethodDefs
plus six resource adapters, with no new whole-source generated count.

At this checkpoint, common frame-owned stack storage and the original Span
constructor are read-only research, with no execution or acceptance. Preserve
allocation size, initialization, typed bounds, lifetime, nonescape and unwind
cleanup, plus original formatting callbacks and Span-to-string dependencies.
Keep every root/provider and original exceptional branch. Retry only after a
material shared mechanism change and its finite gate.

The [research plan](../../ledger/evidence/batches/Korda-React-01/research-plan.md)
and [handoff](../../ledger/evidence/batches/Korda-React-01/handoff.md) record current
ownership and evidence. Recovery requires one verified standalone current package;
an older package does not gain accepted39 status from this document publication.

## Read the plan

1. Read the pinned Design target profile, independent C# inventory, Kotlin parity
   matrix, exact BCL member index, source maps and complete public contracts.
2. Read [execution-protocol.md](execution-protocol.md), then the selected task and
   its named algorithms, actual evidence and acceptance observations.
3. Use [implementation-graph.json](implementation-graph.json) for task identity,
   separate start/acceptance dependencies, owned paths and required contracts.
4. Product implementation requires separate authority. This round changes only
   Design and Plan; temporary experiments are not product commits.

The [research plan](../../ledger/evidence/batches/Korda-React-01/research-plan.md)
and [handoff](../../ledger/evidence/batches/Korda-React-01/handoff.md) record actual
research, review, publication and CI. Product commands inside packets are future
acceptance commands, not document-repository test results.

## Actual algorithm and ownership splits

Every packet gives exact inputs/outputs, source pins and named functions,
implementation sequence, negative behavior, tests, costs and exclusive files.
Nodes separate real algorithms and public boundaries; their parents retain
explicit integration and facade scopes.

| Group | Count | Task packets |
| --- | ---: | --- |
| Foundation, evidence and final gates | 5 | [JS-FOUNDATION](tasks/JS-FOUNDATION.md), [JS-VALIDATION](tasks/JS-VALIDATION.md), [JS-INTEGRATION](tasks/JS-INTEGRATION.md), [JS-PERFORMANCE](tasks/JS-PERFORMANCE.md), [JS-ACCEPTANCE](tasks/JS-ACCEPTANCE.md) |
| C# frontend, static import and language semantics | 20 | [JS-FRONTEND](tasks/JS-FRONTEND.md), [JS-DECLARATIONS](tasks/JS-DECLARATIONS.md), [JS-STATIC-IL-IMPORT](tasks/JS-STATIC-IL-IMPORT.md), [JS-LOCATIONS](tasks/JS-LOCATIONS.md), [JS-NUMERICS](tasks/JS-NUMERICS.md), [JS-DECIMAL](tasks/JS-DECIMAL.md), [JS-PATTERNS](tasks/JS-PATTERNS.md), [JS-EXCEPTIONS](tasks/JS-EXCEPTIONS.md), [JS-ASYNC](tasks/JS-ASYNC.md), [JS-ITERATORS](tasks/JS-ITERATORS.md), [JS-PORTABLE-IL](tasks/JS-PORTABLE-IL.md), [JS-DYNAMIC](tasks/JS-DYNAMIC.md), [JS-LANGUAGE-COVERAGE](tasks/JS-LANGUAGE-COVERAGE.md), [JS-TYPE-DISPATCH](tasks/JS-TYPE-DISPATCH.md), [JS-CLOSURES-DELEGATES](tasks/JS-CLOSURES-DELEGATES.md), [JS-MEMORY-SPANS](tasks/JS-MEMORY-SPANS.md), [JS-TASKS-CANCELLATION](tasks/JS-TASKS-CANCELLATION.md), [JS-METADATA-REFLECTION](tasks/JS-METADATA-REFLECTION.md), [JS-EXPRESSION-TREES](tasks/JS-EXPRESSION-TREES.md), [JS-DYNAMIC-BINDER](tasks/JS-DYNAMIC-BINDER.md) |
| IR, backend, modules and optimization | 7 | [JS-IR](tasks/JS-IR.md), [JS-LOWERING](tasks/JS-LOWERING.md), [JS-JS-AST](tasks/JS-JS-AST.md), [JS-EMITTER](tasks/JS-EMITTER.md), [JS-MODULE-LINK](tasks/JS-MODULE-LINK.md), [JS-DCE](tasks/JS-DCE.md), [JS-INCREMENTAL](tasks/JS-INCREMENTAL.md) |
| Compatible standard-library algorithms | 19 | [JS-COLLECTIONS](tasks/JS-COLLECTIONS.md), [JS-TEXT](tasks/JS-TEXT.md), [JS-REGEX](tasks/JS-REGEX.md), [JS-TIME-GLOBALIZATION](tasks/JS-TIME-GLOBALIZATION.md), [JS-IO-HOST](tasks/JS-IO-HOST.md), [JS-MATH](tasks/JS-MATH.md), [JS-BCL](tasks/JS-BCL.md), [JS-SEQUENCE-COLLECTIONS](tasks/JS-SEQUENCE-COLLECTIONS.md), [JS-HASH-COLLECTIONS](tasks/JS-HASH-COLLECTIONS.md), [JS-ORDERED-COLLECTIONS](tasks/JS-ORDERED-COLLECTIONS.md), [JS-PERSISTENT-COLLECTIONS](tasks/JS-PERSISTENT-COLLECTIONS.md), [JS-CONCURRENT-COLLECTIONS](tasks/JS-CONCURRENT-COLLECTIONS.md), [JS-LINQ](tasks/JS-LINQ.md), [JS-UNICODE](tasks/JS-UNICODE.md), [JS-ENCODING](tasks/JS-ENCODING.md), [JS-CALENDAR](tasks/JS-CALENDAR.md), [JS-COLLATION](tasks/JS-COLLATION.md), [JS-REGEX-PARSER](tasks/JS-REGEX-PARSER.md), [JS-REGEX-ENGINE](tasks/JS-REGEX-ENGINE.md) |
| Native interop and typed npm generation | 6 | [JS-INTEROP](tasks/JS-INTEROP.md), [JS-TS-EXTRACT](tasks/JS-TS-EXTRACT.md), [JS-BINDING-IR](tasks/JS-BINDING-IR.md), [JS-BINDING-PROJECTION](tasks/JS-BINDING-PROJECTION.md), [JS-BINDING-GENERATOR](tasks/JS-BINDING-GENERATOR.md), [JS-NPM-CONFORMANCE](tasks/JS-NPM-CONFORMANCE.md) |
| Browser, Node and one Props React API | 5 | [JS-DOM](tasks/JS-DOM.md), [JS-NODE](tasks/JS-NODE.md), [JS-REACT](tasks/JS-REACT.md), [JS-REACT-LOWERING](tasks/JS-REACT-LOWERING.md), [JS-REACT-ECOSYSTEM](tasks/JS-REACT-ECOSYSTEM.md) |
| Code First and shared business logic | 8 | [JS-WIRE-MODEL](tasks/JS-WIRE-MODEL.md), [JS-WIRE-CODECS](tasks/JS-WIRE-CODECS.md), [JS-JSON-READER](tasks/JS-JSON-READER.md), [JS-JSON-WRITER](tasks/JS-JSON-WRITER.md), [JS-WIRE-MATERIALIZATION](tasks/JS-WIRE-MATERIALIZATION.md), [JS-CLIENT](tasks/JS-CLIENT.md), [JS-SERVER](tasks/JS-SERVER.md), [JS-SHARED](tasks/JS-SHARED.md) |
| Local build, maps, debugging and distribution | 5 | [JS-BUILD](tasks/JS-BUILD.md), [JS-VITE](tasks/JS-VITE.md), [JS-SOURCE-MAPS](tasks/JS-SOURCE-MAPS.md), [JS-DEBUG](tasks/JS-DEBUG.md), [JS-PACKAGES](tasks/JS-PACKAGES.md) |

The primary frontend captures public Roslyn semantic/source plans, reuses official
Emit synthesis and imports verified static IL into the canonical owned IR.
SourceOperations remains targeted analysis/direct import; it is not a second
mandatory full C# synthesizer. JS-STATIC-IL-IMPORT owns static decoding/freezing;
JS-PORTABLE-IL owns the separately rooted dynamic loading/execution domain. Ordinary
compiled methods execute directly as JavaScript without a mandatory IL interpreter.

JS-BCL owns component/provider selection, generated exact member routes,
dependency resolution and aggregate coverage. Shared source components and type
families supply ordinary algorithms; explicit platform contracts supply runtime
intrinsics and host services. Exact identity checks remain mandatory, but an
ordinary method does not need its own handwritten compiler admission rule.
Sequence/hash/ordered/persistent/concurrent collections, LINQ, Unicode, encoding,
calendar, culture collation and Regex parser/execution have independent algorithm owners. A selected
signature or a registered helper is not a behavioral pass. Required dependency
closure can extend the selected type inventory without changing that distinction.

JS-BINDING-PROJECTION owns semantic TS-to-C# projection; generation owns source and
package production; NPM-CONFORMANCE owns real original-library consumers. React's
public facade is separate from its proof-bearing Props/Hook lowering. JSON token
reading, token writing and managed materialization are separate algorithms, while
WIRE-CODECS joins their typed roots and .NET context generation. SOURCE-MAPS owns
origin projection; DEBUG owns actual sessions and variable storage views.

## Parallel starts and unique files

There are **74 start edges**. Every task after Foundation can begin from
its accepted types, project seams and fixtures. This is potential preparation
parallelism, not a claim that 74 workers ran.

Foundation instantiates the already determined **16 complete declaration files**
in one pure `Korda.JavaScript.Contracts` assembly. Candidate 0.4.0 has 807 public
types. The current C03/C07 producer-consumer and alias/scope contracts require
real observations. Foundation does not design missing interfaces or install
success-returning production stubs. Its packet records the
single final owner of every file. React authoring facades and provider algorithms
are separate projects, and providers depend on the contract assembly.

After the one-time handoff, the graph has **zero overlapping active write scopes**.
JS-INTEGRATION alone owns shared solution/dependency/suite registration and npm
lockfiles. JS-VALIDATION owns the loader/schema, not the shared registration data.
Domain workers use declared doubles for early module work; actual acceptance
requires the real dependencies and observable behavior named in each packet.

## Dependency depth

The combined start/acceptance graph is acyclic. It has **438 acceptance
edges** and **506 distinct combined edges**. Final acceptance reaches all
**75 tasks**. Its longest unweighted prerequisite path has
**20 nodes / 19 edges**.
This is dependency depth, not an estimate of elapsed development time.

One computed longest path is:

JS-FOUNDATION → JS-IR → JS-DECLARATIONS → JS-STATIC-IL-IMPORT → JS-FRONTEND → JS-LOCATIONS → JS-UNICODE → JS-COLLATION → JS-TIME-GLOBALIZATION → JS-TEXT → JS-INTEROP → JS-MODULE-LINK → JS-SHARED → JS-SOURCE-MAPS → JS-BUILD → JS-VITE → JS-DEBUG → JS-INTEGRATION → JS-PERFORMANCE → JS-ACCEPTANCE

Other branches include independent emitter/Checker/model/harness acceptance,
BCL algorithms, dynamic capabilities, typed npm/React, Code First and package
consumers. Do not turn one critical path into permission to omit another branch.
Future scheduling should attach measured effort/capacity to the actual graph,
while preserving the difference between an early start and final acceptance.

## Coverage and evidence discipline

The baseline joins 193 official historical C# entries and 24 supplements, 34 BCL
families and 60 Kotlin parity rows. The selected BCL index now lists exact types,
declarations and accessors with per-overload routes and owners. Four support axes
stay separate: internal C#, compatible library, native JS imports, and JS/TS
exports. Source-only diagnostics and actual runtime observations are separate too.

Count capabilities, scenarios, inputs, variants, exact declarations, statically
referenced members, attempted calls and asserted behavior independently. A
thousands-input Unicode or Regex campaign is not thousands of language features.
Failed rebuilds, stale outputs, substituted bodies and changed provider/binding
content must not reuse a previous pass. Each source-generated result retains an
exact run/manifest/implementation lineage.

Actual .NET is the C# oracle, real libraries are native-boundary controls, and
strict TS6/TS7 consumers validate declarations and exports. Foundation cannot take
ownership of unresolved foundational research. Research experiments establish
specific mechanism evidence; they do not mark these product candidates complete.
A new medium-sized React application is not a completion criterion for this round.

Linux is the only current operating-system requirement; other OS ports are outside
this scope and are not pending acceptance gates. Linux x64 or one engine's result
must still be labeled with its actual architecture/runtime/browser. No product
release, public package publication, deployment, main push or merge is implied.

## Document CI and isolation

The React direction uses the existing IndependentGraph registration and unchanged
shared schema/checker/router mechanisms. A React graph/task change selects React
consumers; ordinary prose selects zero checks. Route checks from the actual
current diff and registered dependencies. Document CI
never runs compiler/product suites or uploads temporary experiment artifacts.

```bash
python3 eng/ci/run.py --all --install-dependencies
python3 eng/ci/run.py --event pull_request --base origin/main --head HEAD --list
python3 eng/ci/run.py --event pull_request --base origin/main --head HEAD
```

CI checks the Design SHA's format. Publication review separately verifies the
actual remote commit, exact matching packet pins, full staged diff and immutable
tree contents. Source clones, compiler/runtime prototypes, generated bindings,
metadata dumps, raw logs, binaries and agent reports stay outside both repositories.
