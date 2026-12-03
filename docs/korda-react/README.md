# Korda JavaScript and React implementation plan

Direction: **Korda-React-01**, maintained Plan **3.60**. **75 planned candidate
tasks; product implementation is not authorized.** The operating-system scope
is **Linux only**. Browser, Node, worker and server-rendering capabilities have
separate declared profiles. Kotlin/JS plus Kotlin Wrappers is the minimum product
reference; the independent stable C# inventory determines language scope. React
has one strongly typed declarative Props API.

This revision records accepted bounded Profile40. The graph, all 75 task packets
and execution protocol bind published Design
[`becba34ecf8c7d369d65f2c0dcfabca9a819fc22`](https://github.com/IzuSharp/Korda-Design/tree/becba34ecf8c7d369d65f2c0dcfabca9a819fc22/docs/korda-react),
root tree `0c05a265c346124be5840bf7ae8f6a8207b34db3`, docs subtree
`66b4aa3dfa1f1bb3b87f4d201f58b6205fd103bd`. Its exact-head
[Documentation CI run 47044283718](https://github.com/IzuSharp/Korda-Design/actions/runs/47044283718)
succeeded. Both documentation PRs remain open and unmerged. JS-C01–JS-C15 remain
declaration candidate 0.4.0, public C03 remains **0.3**, and all sixteen shared
declaration sources remain unchanged. Accepted39 is the immutable historical base.

## Current research and finite results

Continue official shared BCL algorithms, exact JavaScript platform contracts and
one retained Producer → independent Verifier → public C03 Consumer/Babel → shared
Runtime route. Ordinary SDK-reference assemblies use that same compiler.

Profile40 proves the original consecutive constant-size / conv.u / localloc /
constant-count / pointer-constructor sequence against original PE headers and IL.
The finite rule preserves actual InitLocals, nativeUInt size capture, scalar width,
exact byte/count product, single-entry and EH boundaries. It uses the existing
frame-storage-reference C03 intrinsic and the original managed ref-T constructor.
Its complete transitive effect is Read | Allocate | Throw; no pointer-constructor
body is imported or counted as generated execution.

The shared Runtime owns private byte storage and a per-byte initialization mask
for the actual allocating frame. Unwritten bytes remain unknown even when the
host buffer is zeroed. Existing typed access, readonly/borrow permissions,
nonescape and original cleanup remain authoritative. Owner-frame finally releases
the region, including unwind. Explicit profile budgets are 16 MiB per region,
64 MiB shared live bytes and 65,536 active regions; these are not CLR exception
equivalence claims or support for arbitrary pointer operations.

| Actual gate, per ordinary or compact output | Complete result | Generated / invoked / contexts | Frame allocations / bytes |
| --- | --- | --- | --- |
| Fixed positive fixture and original CLR oracle | 14 cases; 64 Int32 values | 33 / 30 / 55 | 23 / 146 |

Both outputs match every original CLR vector. Twenty-two original allocation
sites produce the dynamic totals above. The three uninvoked generated bodies are
original ThrowHelper methods, not observed calls. Both original pointer constructors
have zero generated-body/call credit; original managed Span and ReadOnlySpan ref
constructors execute. All 23 regions / 146 bytes are released with no active or
live storage left. The independently source-derived byteWrites total is 173; an
earlier textual total 193 was an arithmetic error, not a frozen matrix criterion
or an expectation change. It remains a supplementary observation.

Four separate fresh-Runtime unknown-byte invocations cover unwritten and partially
written storage in both outputs. Each stops with FRAME_STORAGE_UNINITIALIZED_READ
before any completed observation, with zero CLR runs and clean recorded release
predicates. Complete frameStorage objects and method call maps are retained;
raw frame/EH arrays are represented only by the pinned runner's stored predicates.
These guarded boundaries are separate from the positive CLR comparison.

Six first-attempt canonical single-cause controls reach their exact independent
Verifier rules: six Canonicalize and six Verifier processes, zero Consumer/targets.
Separate independent file audits reconstruct their complete canonical transport,
single mutations, physical witnesses and applicable dependency digests.

The actual compiler build is **build001**, which passed with zero warnings/errors.
Before the first target, source002 changes only the runner's missing frameStorage
observations and clean-state predicates. Deployed002 reuses the exact build001
binaries with **additionalCompiler = 0**; no build002 is claimed. Accepted40 freezes
157 implementation/tool files, sixteen unchanged declaration files and 41 evidence
pins. Creating that freeze and index performs no new execution. Earlier accepted
mechanisms retain their recorded scope; Profile39 targets were not replayed.

## Current complete-root frontier

One Producer-only attempt retains the exact ordered **1,084 roots, 184 PEs and
five provider families**. All **1,283 frozen pins** remain unchanged; only Scope,
MechanismRevision and RuntimeSource change from the prior complete request.
After **27.603 seconds**, it exits 2 at **UNKNOWN / PROFILE_REFUSED**. The physical
chain is TryGetLast → GetComparer → Comparer<T>.get_Default → .cctor → Create →
ComparerHelpers.CreateDefaultComparer → System.RuntimeTypeHandle.CreateInstanceForAnotherGenericParameter
06000658 IL19 → System.Runtime.CompilerServices.QCallTypeHandle..ctor(ref RuntimeType)
060082e2. The diagnostic is
`struct fields require ordinary typed value/reference storage Void* _ptr`.

The prior FormatHelper localloc boundary is no longer the first failure. This
does not establish complete FormatHelper import, formatting behavior or target
execution. The whole attempt has zero Verifier, Consumer, CLR and JavaScript runs,
no failed-body import credit and no accepted combined publication. The historical
profile23/campaign014 partitioned union remains 1,078 eligible original/source-
generated LINQ MethodDefs plus six resource adapters, with no new whole-source
generated count.

Continue physical closed comparer-factory, RuntimeTypeHandle and QCallTypeHandle
research without admitting arbitrary pointer storage or substituting a high-level
comparer. Keep every root/provider, original algorithm and exceptional branch.
Any new mechanism and unexecuted escape-fixture proposal remain outside accepted40;
a material shared mechanism change and its finite gate precede another full retry.

The [research plan](../../ledger/evidence/batches/Korda-React-01/research-plan.md)
and [handoff](../../ledger/evidence/batches/Korda-React-01/handoff.md) record current
ownership and evidence. Recovery requires one verified standalone current package;
document publication does not update an older archive or establish package availability.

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
