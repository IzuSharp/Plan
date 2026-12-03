# Korda JavaScript and React implementation plan

Direction: **Korda-React-01**, maintained Plan **3.58**. **75 planned candidate
tasks; product implementation is not authorized.** The operating-system scope
is **Linux only**. Browser, Node, worker and server-rendering capabilities have
separate declared profiles. Kotlin/JS plus Kotlin Wrappers is the minimum product
reference; the independent stable C# inventory determines language scope. React
has one strongly typed declarative Props API.

This revision records the completed finite Profile38 gates. The graph, all 75 task
packets and execution protocol now bind published Profile38 Design
[`a905abd9206402c5e6885f425a4cda8acc571fce`](https://github.com/IzuSharp/Korda-Design/tree/a905abd9206402c5e6885f425a4cda8acc571fce/docs/korda-react),
tree `64db19db27c1f93d17c6001149dedeff7c6ba522`, whose exact-head
[Documentation CI run 47034341321](https://github.com/IzuSharp/Korda-Design/actions/runs/47034341321)
succeeded on that exact head. Accepted38 is frozen and both documentation PRs
remain open and unmerged. Contracts remain JS-C01–JS-C15, candidate version 0.4.0 and public C03
**0.3**; all 16 declaration source files remain unchanged.

## Current research and finite results

Continue official shared BCL algorithms, exact JavaScript platform contracts and
one retained Producer → independent Verifier → public C03 Consumer → shared
Runtime pipeline. Ordinary SDK-reference assemblies use that same compiler.

Profile38 maps original CoreLib `Object.MemberwiseClone`, MethodDef `06000633`,
to `object.memberwise-clone` version 1 / ABI 0.3. Independent physical checks retain
its real FamilyOrAssembly/ManagedIl/FlagsNone header, signature and attributes;
the 68-byte CoreCLR implementation receives no generated or executed managed-body
credit. Original `Array.Clone`, `Delegate.Clone` and shared collection/LINQ callers
remain ordinary managed bodies.

The finite storage contract creates a fresh object, array or typed box; recursively
copies value fields/elements; and retains reference identities, including aliases
and self references. Arrays preserve their actual descriptor, rank, bounds and
lengths. Ordinary classes require complete inherited/private/readonly field plans.
Runtime-owned or host sidecar carriers refuse before any ordinary-object fallback.
Constructors, type initializers and user hooks do not run during the copy, and
identity hashes or storage-view caches are not copied.

| Current gate, per ordinary/compact output | Complete result | Generated / invoked / contexts | Clone Runtime calls |
| --- | --- | --- | ---: |
| Ordinary cloning corpus | 20 cases; 244 Int32 values | 56 / 55 / 60 | 19 |
| Nominal Array interface upcasts | 3 cases; 31 Int32 values | 3 / 3 / 3 | 0 |
| Direct-null and opaque-carrier boundary | 4 calls across 3 roots: managed NRE, exact carrier refusal, 2 Observe returns / 10 Int32 values | 7 / 7 / 7 | 2 |

The main gate calls original `Array.Clone` 13 times and the ordinary
`SingleFromBits` helper four times per output. Its unchanged 20/244 prewritten
matrix passes CLR and both target outputs. The three Array upcasts use exact
same-scope nominal identities for nongeneric IEnumerable/ICollection/IList;
Conversion rules, generic interfaces and the existing ArrayRank/Vector branches
are unchanged. The separate boundary gate is target-only, with zero CLR target
runs: original Array.Clone and Delegate.Clone run once each, and both clone service
calls fail as expected, with zero successful clone returns. Complete safe
observations follow with clean Runtime/EH
state. All clone service calls have zero managed-clone body credit.

Seven single-cause, canonically rehashed mutations reach their exact independent
Verifier refusals. They cover physical headers, role identity, effects, receiver
evaluation, both NullReferenceException dependencies and an unrelated upcast target.
None reaches Consumer or target execution. Independent main-positive and combined
control/boundary reviews pass, including complete proof/Runtime/module/observation
checks and 1,507 unchanged file pins in the combined review. Accepted38 pins 152
source/deployed files, 16 unchanged contract sources and 58 evidence records.
This revision binds that published Design. Prior Sqrt,
readonly-RVA, native64 and vector results remain separate historical evidence.

## Current complete-root frontier

The unchanged complete request retains **1,084 roots, 184 PEs, five provider
families and 891 frozen pins**. The initial Profile38 Producer-only diagnostic
stops after **28.115 seconds** with `DISPATCH/CONSTRAINED_INSTANCE_PROFILE` in
original `String.FormatHelper 0600094d`. The diagnostic names unsupported
Object/ValueType/Enum constrained boxing fallback. Physical follow-up shows IL73
constrained ValueStringBuilder → IL79 Object.ToString and an existing original
ValueStringBuilder override `060047ba`; that diagnostic does not prove this call
requires boxing. The earlier clone/native-pointer frontier has been passed.
This diagnostic has zero Verifier, Consumer, CLR and target executions, and no
accepted combined publication; it is not a rerun of the final corrected Runtime.
The partitioned baseline remains 1,078 eligible source methods plus six resource
adapters.

Investigate common constrained Object-slot dispatch and original override selection
at that call site, with separately bounded boxing cases. Preserve shared
collection/LINQ algorithms, formatting and exception paths,
exact dependencies and every root/provider. The finite clone gate grants no native
pointer, MethodTable or GC permission and no high-level collection replacement.
The [research plan](../../ledger/evidence/batches/Korda-React-01/research-plan.md)
and [handoff](../../ledger/evidence/batches/Korda-React-01/handoff.md) record current
ownership, evidence and continuation. Recovery requires one verified standalone
current package, without historical raw archives or an old ZIP chain; an older
package does not gain accepted38 status from this document publication.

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
