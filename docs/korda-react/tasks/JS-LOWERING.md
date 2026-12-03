# JS-LOWERING — deterministic pass pipeline and analysis lifecycle

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Canonical declarations are Design `public-contracts-core.md` and
`public-contracts-backend.md`, compiled in the single provider-free
`Korda.JavaScript.Contracts` assembly. The algorithm documents explain invariants;
the canonical units supply the complete signatures. Foundation seeds each complete
file once and transfers it to the one declared owner; consumers never duplicate
or edit another owner's shared records.

Implement the common JS-C03 v0.3.0 candidate pass framework and P00–P10 schedule from
Korda-Design `b181ecd9e2dcfd0d079ce8fd0b411577b4f7e465`, `docs/korda-react/compiler-ir.md` and
`compiler-backend.md`. Consume JS-C01/02/04/05/06/13. Do not reselect a frontend,
IR, printer or C# semantic policy.

Start after **JS-FOUNDATION** with seeded final-owner contracts and frozen
semantic modules. Acceptance depends on **JS-IR**. Foundation hands off seeded
files and stops editing them. Actual numeric/value/EH/async/binding pass bodies
have their own task owners; this task must not create competing implementations.
Ordinary structured/goto JS control emission belongs to JS-JS-AST.

## Exclusive files and exact sources

Own `src/JavaScript/Korda.JavaScript.Lowering/Pipeline/`:
`PassRegistry.cs`, `PassScheduler.cs`, `PipelineRunner.cs`,
`AnalysisCache.cs`, `PassContextFactory.cs`, `CapabilityOperations.cs`, `PassDiagnostics.cs`,
`DefaultPipeline.cs`, plus `tests/JavaScript/Lowering/Pipeline/` and
`tests/JavaScript/Conformance/Fixtures/lowering-pipeline/`.

Kotlin `v2.4.21`, full SHA
`9180ce6a7a7d3627f88b424717583f28ddca052d`, Apache-2.0, supplies:

- `compiler/ir/backend.js/src/org/jetbrains/kotlin/ir/backend/js/JsLoweringPhases.kt`:
  validation/inlining/export/storage/suspension/type/cleanup ordering.
- Sibling `compilerWithIC.kt`, `JsIrCompilerWithIC.compile`, `lowerPreservingTags`:
  cached compilation retains stable declaration identities through transforms.
- Sibling `optimizations.kt`, `optimizeProgramByIr`: reachability precedes
  dedicated optimization passes and JS AST postprocessing.

Use this as an explicit-phase architecture reference; C# EH/await/copy rules are
specified by JS-C03/05 and their domain packets, not copied from Kotlin.

## Algorithm and interface

Use the canonical `IIrPass.Run(BoundModule, PassContext, CancellationToken)`
and `PassDescriptor` / `PassResult` in the JS-IR-owned `IR/IrModel.cs`.
`PassResult` fields are Module, Diagnostics, Dependencies, Proofs and Metrics.
This worker implements scheduling/cache services, not duplicate declarations.

1. Registry entries use unique stable PassIds and owning contract/task versions.
   Reject duplicate providers that claim incompatible representations. A domain
   owner registers a pass descriptor/factory through this registry; the common
   runner contains no React/npm/database special case.
2. Construct an ordered graph from the frozen P00–P10 stage constraints plus
   explicit requires/provides edges. Topologically sort with stage ordinal and
   PassId as deterministic tie-breakers. Diagnose unsatisfied requirements,
   removed capabilities still needed later, or a cycle with its minimal chain.
3. Verify the module at P00 and pre-emission in all modes. Development/tests
   verify after each semantic stage. Intermediate-verifier policy is a versioned
   option, never an opportunity to skip the final check.
4. Preserve public ABI extraction before destructive representation/DCE work;
   order storage/capture before filter environments, EH preparation before
   suspension conversion, and final representations before JS AST generation.
   Official Roslyn.Emit synthesis already present in imported method bodies must
   not be repeated by closure/pattern/async synthesis passes. A source-route
   high-level node still requires its declared lowering. The schedule records this
   capability distinction; source-plan/presence joins happen before destructive
   normalization. Domain-declared folds use typed semantic helpers.
5. AnalysisCache keys are immutable body identity + analysis kind + implementation
   version/config. Tree edits invalidate CFG/dominance/liveness/alias summaries
   declared by the pass. An analysis entry can be reused only when its semantic
   hash and dependencies still match.
6. Work on independent methods in parallel only when the descriptor declares
   method-local behavior. Whole-module passes run on frozen prior output. Merge
   results by canonical declaration order; diagnostics/proofs/metrics retain
   deterministic ordering. No global mutable Roslyn compilation is accessible.
7. A pass stages its result and dependency updates together. Cancellation or
   failure discards both. A successful pass cannot change a body's semantics
   without changing its structural hash or proof/dependency state.
8. Optional optimization passes require proven preconditions. Record original
   method hash, proof kind and observed dependencies. An optimization can be
   disabled without changing semantic output behavior. Do not interpret unknown
   imported calls as pure.
9. Emit per-stage metrics and a machine-readable schedule/capability dump through
   the product diagnostic channel. Keep metrics out of semantic hashes and
   ordinary application bundles.

The runner calls a pass exactly once per selected dirty unit. It must not use
fixed-point rerunning of every pass as an undocumented substitute for scheduling.
A pass that legitimately uses an internal fixed point documents it locally and
returns its dependencies/proof; the outer pipeline still has a bounded schedule.

## Required pipeline fixtures

| Input | Expected outcome |
|---|---|
| Minimal fake frontend→copy→EH→async→numeric→JS passes with explicit capabilities | Exact P00–P10 order; unchanged fixture returns byte-equivalent module |
| Register a new pass without its required capability | KJSIR0006 names pass and missing capability; no execution begins |
| Cyclic dependency among three passes | Deterministic cycle path, no hang |
| Pass removes managed-ref facts before a requiring pass | Rejected schedule, rather than a late guessed ref conversion |
| Stage leaves Await or TryFilter node after its declared elimination point | KJSIR0005 with original source location and owning pass |
| Rewrite a body while retaining stale CFG | Cache invalidated; recomputed CFG describes new successors |
| Different thread counts / randomized completion order | Identical output sections, diagnostics and dependency summaries |
| Cancellation after body result but before commit | Neither output nor dependency update published |
| Imported synthesized async/record/closure body plus retained source-route high-level node | Existing synthesis preserved once; only the high-level node is expanded; both reach the same verified capabilities |
| Optional no-op optimizer on/off | Same observable fixture results; no runtime/library imports introduced |
| Nested Props intrinsic and ordinary method with same source name | Only registered qualified intrinsic recognized; no name-based React rewrite |

Schedule fixtures are infrastructure tests, not a claim of implemented C# async
or exceptions. Their domain tasks provide genuine semantic cases; integration
verifies the actual registered set instead of a parallel mock pipeline.

## Commands and resource gates

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Lowering/Pipeline/Korda.JavaScript.Lowering.Pipeline.Tests.csproj -c Release
node tests/JavaScript/Conformance/run.mjs --suite lowering-pipeline --configuration Release --require-generated
```

Use 1k/10k-method immutable fixtures and instrument executed pass/unit counts.
An unaffected method must not be reprocessed due only to another worker's
completion. Registry scheduling is bounded by pass/dependency graph size; no
per-method recomputation of the whole schedule. No-op runner overhead is measured
separately from domain passes, with one schedule per module/config. Record the
initial same-host baseline and fail unexplained >15% overhead/allocation
regressions. Verify cancellation and deterministic merges under at least 1, 2
and 4 workers where the host supports them.

Acceptance returns the frozen schedule, capability transition fixtures and
analysis invalidation tests. It does not mark every registered pass semantically
accepted. JS-INTEGRATION and JS-LANGUAGE-COVERAGE own that combined gate.

## Profile27 integrated scalar instance and identity lowering

Use the existing Consumer and Runtime for the current receiver gate. Emit exact
owned primitive metadata even for a direct instance member with no selected
MethodImpl rows; actual interfaces and readonly facts come from the admitted
physical metadata. Lower scalar this as a typed managed cell while keeping the
scalar value representation and copy rules unchanged. Ordinary call, constrained
call and boxed virtual dispatch must select a receiver from the resolved target
owner: original value location or existing-box payload for a value target,
original carrier for a reference/base target.

The exact runtime.identity-hash leaf uses per-runtime branded reference/box
identity, returns zero for null and bypasses virtual GetHashCode. Retain original
Object.GetHashCode and primitive hash algorithms as generated IL-derived bodies.
Do not replace string/default-value hashing with identity, compare raw identity
hash integers across processes, or promise distinct hashes for distinct objects.
Current execution covers 45 ordinary cases and a separate two-case array gate
in each output. Implicit boxed base fallback and default value-hash layout remain
unimplemented current-core gates.

## Profile28 initialization at the actual operation

Use admitted owner metadata and the existing ready/running/failed initialization
state machine for exact scalar static fields and original managed initializers.
Strict static, constructor and value/primitive instance calls initialize their
actual physical owner before the body. Direct base-constructor calls retain
their own trigger; do not automatically walk base or interface initializers.
Ordinary reference-class instance calls and BFI method-only use do not acquire
an extra trigger. Form an ordinary static-field address only after initialization.

The main and supplemental gates observe cleanup, failure caching, reentrancy,
separate generic owner state and derived/base constructor ordering. Keep the
original explicit managed-string carrier for the exact Message leaf; default or
null-message states fail at the stated Runtime boundary. The exact static ordinal
leaf compares UTF-16 content with null handling, while original String.op_Equality
remains generated managed IL. No broader exception, string or primitive-layout
behavior follows from these bounded results.

## Profile29 software-vector target leaves

Emit only the admitted Count and hardware capability platform roles under the
explicit 16-byte, hardware-false, native64 target policy. Count returns width
divided by the exact supported element size and throws the modeled
NotSupportedException for unsupported legal arguments. Original support getters
remain ordinary generated managed code. Do not infer physical storage from a
JS carrier, silently substitute CLR hardware width or count leaf provenance as
a generated body.

The 22-case final gate compares 462 Int32 observations per output against the
actual software-CLR oracle; default host CLR observations remain calibration.
The whole-source attempt next refuses Unsafe.SkipInit in original Vector Indices.
Continue exact no-write/out behavior and owned storage/views without zeroing an
existing location or translating the high-level caller by hand. Hardware-false
must not remove original dependency branches or widen the accepted Vector scope.

## Profile30 no-op after original address evaluation

For exact SkipInit, evaluate the original address once and use the normal typed
Out-location validation before returning void. Preserve the location's exact
closed referent, writable rights, provenance and lifetime; perform no referent
read, store, default, copy or retention. A valid typed-null or existing one-past
handle needs no null/bounds dereference. Do not turn a no-write operation into
zero-initialization or discard the address expression because no store follows.

The 13-case gate observes scalar/reference/struct/Span preservation, caller-owned
returned aliases, argument side effects and static-address initialization with
failure caching. The exact Unsafe owner adds no initializer or placeholder
exception. The 44 platform invocations per output do not count as managed bodies.
Keep physical vector storage and other Unsafe members outside this bounded
acceptance until their shared mechanisms have their own evidence.

## Profile31 live views and exact setter adaptation

Lower exact As/ReadUnaligned/WriteUnaligned through the shared owned-byte path.
Keep source-cell width, byte offset, access width and Add stride separate, retain
original address evaluation order, and preserve current parent/cell access after
ordinary mutation. Formation performs no referent read; actual access checks
extent, permissions and lifetime. Partial writes preserve untouched storage.

Exact SetElementUnsafe retains the original In signature but receives the
caller's actual writable handle before readonly ABI adaptation. Do not lower
ordinary readonly AsRef into a writable location. Known Single/Double bits
survive copy/boxing/sign-bit negation; numeric operations decode and finite
writes return through the codec. Unknown numeric-NaN byte observation is an
explicit Runtime profile refusal. Original Vector loops and all branches remain
managed; the next whole-root boundary is generic sizeof, not another per-method
replacement. Refer to the maintained handoff for distinct execution counts.

## Profile32 original managed SizeOf and common size lowering

Keep original Unsafe.SizeOf<T> as a normal generated managed body. Lower its
sizeof instruction through the shared size operation using the current exact
closed descriptor. Do not replace the original call by a platform declaration,
a fixture-specific constant or a per-method algorithm. A size query has no
value/address evaluation, allocation, referent read/write or initializer effect.
Concrete Vector sizeof and generic formal operands retain their original sites.

The positive gate generates and invokes ten managed bodies in 321 contexts;
original SizeOf contributes 571 calls in forty contexts. The separate unsupported
gate admits the original calls before six exact Runtime-domain refusals. Managed
state updates before each call survive, its Phase99 continuation never runs,
and follow-up generated observations leave frame/EH state clean. Preserve these
ordinary execution and finite-domain distinctions; arbitrary layout and the
next original BitCast body remain outside this accepted size contract.

## Profile33 ordinary lowering of portable managed bodies

Generate original BitCast through the same sizeof, TypeOf, call, branch,
exception, copy and typed-location lowering as ordinary methods. Its seven
physical calls project to five C03 Calls plus two established TypeOf operations.
The source argument receives an ordinary private value copy; ldarga exposes that
cell to existing As/ReadUnaligned, and the return value is copied. No BitCast
Runtime leaf, high-level replacement algorithm or new public C03 shape is
introduced. Runtime bytes remain identical to accepted32.

The positive gate generates 116 bodies and invokes 25 in 409 contexts; original
BitCast supplies 357 calls in 84 pairs. Four rehashed controls retain physical
operand, binder, layout-site and managed-body identity. The existing 41-case
SizeOf fixture passes a fresh Profile33 chain with its frozen CLR oracle. The
separate boundary executes eleven original BitCast pairs before exact Runtime
refusals, with five generated/four invoked bodies and 24 contexts. Its first
host failure executes no target; only corrected JS resumes. Accepted33 preserves
the exact deployed revision with explicit byte-domain refusals; the graph and
packets bind the published Design revision in the handoff.

## Profile34 shared storage and original vector algorithms

Lower the existing C03 operations through the common owned-location codec and
ordinary fieldwise value plan. Recursive certified halves extend storage width;
they do not replace original Count, IsSupported, Create, element/part callers
or AsVector algorithms with handwritten high-level Runtime code. Both generated
formats preserve exact managed/platform registrations and original generic
context ownership.

The five-family publication generates 178 managed bodies and invokes 94 in
706 contexts while all 137 complete records match. Eighty-four retained bodies
remain uninvoked, including an original Vector128.ToVector256Unsafe branch.
Fresh affected outputs cover 168 cases across four separate publications.
Dynamic branch coverage, arbitrary aggregate layouts and complete source-closure
acceptance remain outside this bounded result.

## Profile36 non-evaluating data operands and original constructor calls

Lower admitted public FieldOperand as metadata through the common semantic
Runtime; do not evaluate a field location, initialize its owner, allocate an
observable managed array or introduce a private token/string representation.
Keep complete original InitialData bytes, exact scoped field identity and nominal
typed-view descriptors. Data-only blob metadata must not allocate an ordinary
runtime value or enter executable dispatch.

Preserve the independent projection's source order and original managed
ReadOnlySpan(ref T,int) constructor, then emit original getter/Length/Item and
consumer bodies normally in both JavaScript formats. Use the exact admitted
publication and whole Runtime source, with no method-specific result shortcut.
Join per-root materializations and managed invocations to physical definitions;
projected CreateSpan/GetSpanDataFrom helpers receive no execution credit. Retain
existing Fill hardware branches and their actual zero byte-offset call count.
Whole-root Producer failure remains distinct from the passing finite publications.
