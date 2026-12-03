# JS-JS-AST — verified semantic operations to typed JavaScript syntax

Status: `planned_candidate`; `implementation_authorized: false`.

## Frozen outcome and dependencies

Canonical declarations are Design `public-contracts-core.md` and
`public-contracts-backend.md`, compiled in the single provider-free
`Korda.JavaScript.Contracts` assembly. The algorithm documents explain invariants;
the canonical units supply the complete signatures. Foundation seeds each complete
file once and transfers it to the one declared owner; consumers never duplicate
or edit another owner's shared records.

Implement JS-C03 v0.3.0 and JS-C04 v0.2.0 candidates from Korda-Design `7742a627efd00dcf9a0c88cd6d0a122100ab2e2c`,
`docs/korda-react/compiler-ir.md` and `compiler-backend.md`. Consume JS-C05/06/08
and JS-C13. The output is provider-independent JS/declaration AST; Babel objects
exist only in JS-EMITTER. The backend never chooses C# overloads or guesses
runtime semantics from a source token.

Start dependency: **JS-FOUNDATION**. Acceptance dependencies: **JS-IR,
JS-LOWERING, JS-EMITTER**. Foundation seeds the frozen shapes and hands off
their final-owner files. Domain semantic tasks can provide versioned fixtures
while being implemented; actual combined source execution is accepted through
JS-LANGUAGE-COVERAGE/JS-INTEGRATION. The emitter can finish independently first. JS-STATIC-IL-IMPORT is a real
   producer used by JS-INTEGRATION; this task's structural fixture acceptance
   deliberately does not depend on that consumer of the shared IR. The backend
   cannot accept the research stack/CFG format as a substitute for RegionBody.

## Owned files and source provenance

Own `src/JavaScript/Korda.JavaScript.Backend/` subdirectories:

| Directory/file | Responsibility |
|---|---|
| `src/JavaScript/Korda.JavaScript.Contracts/Backend/JavaScriptAst.cs` | Sole post-Foundation owner of provider-independent syntax declaration unit |
| `Ast/AstVerifier.cs`, `AstVisitor.cs`, `AstFactory.cs` | Exhaustive validation/visiting/construction of those shared declarations |
| `Lowering/JsReadyOperationVisitor.cs`, `RuntimeCallLowerer.cs`, `ExternalCallLowerer.cs` | Already semantic-lowered operations to syntax |
| `Structuring/ControlFlowPlanner.cs`, `RegionEmitter.cs`, `DispatcherEmitter.cs` | Structured control planning and legal local dispatch emission |
| `Names/BindingAllocator.cs`, `NameTable.cs` | Deterministic scope-safe internal/public names |
| `Declarations/PublicAbiSyntaxWriter.cs` | Frozen PublicAbiModel to declaration syntax, with no semantic widening |
| `Origins/OriginAttachments.cs`, `AstWireWriter.cs` | Preserve node origins within their EmissionUnit module and exact emitter wire format; source coordinate projection belongs to JS-SOURCE-MAPS |
| `tests/JavaScript/Backend/`, `tests/JavaScript/Conformance/Fixtures/js-ast/` | Input IR, expected semantic behavior, emitted syntax and diagnostics |

Kotlin 2.4.21 source pin
`9180ce6a7a7d3627f88b424717583f28ddca052d`, Apache-2.0:
`compiler/ir/backend.js/src/org/jetbrains/kotlin/ir/backend/js/transformers/irToJs/IrElementToJsExpressionTransformer.kt`
and `IrModuleToJsTransformer.kt`, especially source attachment, typed constant
conversion, export-model collection and fragment generation. Adapt this staged
visitor architecture. Do not port Kotlin numeric/type semantics. Printer-specific
precedence/escaping remains in the mature Babel adapter (BS-01–04).

## Ordered implementation and fixed algorithms

1. Gate the visitor on JS-ready capabilities. Reject unresolved symbols, unknown
   representation, unfinished Copy/Box/Task/filter/Leave protocols or unbound
   external imports. A later printer cannot repair these omissions.
2. Build lexical scopes and freeze names from canonical binding IDs. Reserve JS
   keywords and compiler names; use stable digest suffixes with collision
   extension. Keep public ABI names separately fixed. Never use a nondeterministic
   global temporary counter shared by parallel workers.
3. Convert exact constants to semantic wire literals, operations to operator enums,
   resolved calls to their exact callee/slot/helper and member accesses to their
   declared native or managed shape. Use computed string keys when necessary.
   Preserve left-to-right evaluation and existing argument temporaries.
4. Emit ordinary sequences/branches/loops as ordinary JS. The shared
   ControlFlowPlanner can run before EH lowering: derive CFG from RegionTree,
   compute dominators/backedges/SCCs and record region modes `Structured` or
   `LocalDispatcher` plus each Leave's exited-region path. Store the analyzed
   body hash with that plan so an edit cannot reuse stale routes.
5. JS-EXCEPTIONS consumes the plan before P04 conversion and owns native-finally
   versus explicit-unwind cleanup semantics. P05 may introduce state-machine
   control and invalidate/recompute plans. Final AST emission uses the resulting
   already-lowered transfer protocol. It must not invent cleanup or move a filter
   into an outer JS catch because it discovered a goto late.
6. For a remaining same-protected-region irreducible component, assign block states
   in deterministic preorder and emit a local while/switch dispatcher. Legal
   outgoing transitions use the pre-lowered exit protocol. No transition may
   enter a protected region without its entry path. Structured methods must not
   acquire a dispatcher merely because the implementation has one fallback.
7. Lower generic interop intrinsics through registered JS-C06 plans. Element
   creation preserves ordered field/spread/children/key operations and source
   temporaries. Key's third-argument placement cannot reorder effects. Existing
   Props uses the declared snapshot; fresh Props omits only the proven redundant
   copy. Do not recognize React by an unqualified method name.
8. Retain each node's local OriginId under its exact EmissionUnit module/origin
   table, and use QualifiedOrigin whenever a reference leaves that scope. Keep
   inline/generated parentage without inventing source coordinates. JS-SOURCE-MAPS
   alone resolves documents, UTF-16 line/column/name data and synthetic map regions;
   the actual printer receives that projection at the downstream build/map join.
   This packet does not implement a second OriginProjector.
9. Convert PublicAbiModel types/members mechanically to declaration nodes.
   Required/optional/nullable/readonly and callback/ref/opaque policies are
   already semantic decisions. An unresolved node raises KJSBE0008; never emit
   `any` as an unrecorded fallback.
10. Verify the AST and serialize exact wire nodes to the real emitter. Parse and
    execute its output in the owned tests. AST snapshots can help review but do
    not replace runtime or TypeScript consumer oracles.

## Specific acceptance fixtures

This module gate consumes frozen valid already-lowered IR/ABI/element plans,
executes the actual AST builder and emitter, and checks their emitted operations.
It does not require frontend-dependent exception, numeric or React producers to
exist first. JS-LANGUAGE-COVERAGE and JS-INTEGRATION join those actual producers
to the same fixtures with source-to-JS provenance; a fixture-supplied semantic
plan is never counted as that end-to-end pass.

| IR input | Required output/observation |
|---|---|
| Unchecked Int32 add/multiply already lowered by its provider | `(a+b)\|0` / Math.imul-equivalent native operations; no Decimal/Task/reflection import |
| Same-spelled overloaded methods from different types/assemblies | Distinct internal names/calls; fixed public names from ABI |
| Named arguments with b-then-a temporaries | Runtime trace b,a and formal a,b call order |
| Shared captured cell in two closures | Both see the same mutable storage; emitter does not copy the cell |
| Natural loop and labeled break/continue | Ordinary structured loop; no fallback switch state machine |
| Three-block irreducible region with legal exits | Deterministic dispatcher, same result/trace as independent .NET fixture |
| Leave through finally without prepared cleanup plan | KJSBE0001 with origin and JS-EXCEPTIONS owner, no output |
| Frozen valid lowered filter plan | No filter evaluation moved after finally; selected activation/token operations retained; actual JS-EXCEPTIONS producer joins in JS-LANGUAGE-COVERAGE/JS-INTEGRATION |
| Props writes Key→A→Spread→Children with counters | Exactly one evaluation each in original order; separate key parameter; snapshot rules respected |
| Same source content under a different worktree root | Same code, normalized maps and symbol names |
| Identifier keywords, Unicode, duplicate readable bases | Valid parser result and collision-free binding references |
| PublicAbi optional String versus required String-or-undefined | Different emitted declaration forms; strict TS negatives demonstrate distinction |

## Commands, performance and result

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Backend/Korda.JavaScript.Backend.Tests.csproj -c Release
node tests/JavaScript/Conformance/run.mjs --suite js-ast --configuration Release --require-generated
```

The suite records whether each input is frozen IR or actually frontend-generated.
It always uses the actual AST writer and emitter. Full C# claims require the
source-generated lane; a manually provided JS-ready operation does not prove its
numeric/async lowerer exists.

Visitor work is proportional to retained nodes plus scope lookup/structuring
work. Cache line-start tables per source, never scan the complete file for every
node. Ordinary scalar fixtures produce no extra application helper or allocation
due solely to AST translation. Report wire bytes and AST allocation/print cost
separately; fail unexplained >15% same-fixture time/allocation regressions after
the reviewed baseline. A 100k-node test must complete with finite recursive-type
references and no recursive call-stack overflow in the walker.

Return the exhaustive node mapping, control-plan fixtures, source-origin vectors,
actual output/consumer results and product commit. Coordinate schema changes
through JS-C03/04 owners; do not fork emitter wire shapes privately.

## Fourth-round generated managed-EH mechanism

Design `runtime-managed-eh-round4.md` records the current finite generated mechanism.
Represent protected bodies, filters, typed handlers and finally bodies with
ordinary static JavaScript functions and region closures emitted from verified
public C03. Keep the one method-local/expression environment and explicit typed
parameter/result boundaries. Use distinct normal, return and leave completions
so a method return is not confused with natural filter/finally completion.

Nested Try and branch regions retain their own labels and source arm; static
control-flow dispatch is generated at compile time and does not execute a runtime
IL or C03 instruction interpreter. Evaluate the Boolean filter expression in its
correct owning frame while inner managed activations remain available for later
unwind. Ordinary and compact formats must preserve the same verified tree and
actual body/effect order.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round managed/native exception composition

Design `runtime-managed-native-eh-round4.md` records the current finite research route.
Emit conversion, callback and native-binding definitions from the verified public model with exact helper symbols and the owning ABI. Preserve ordinary static managed functions and existing region closures; the new boundary hooks do not introduce an IL/C03 interpreter or special-case fixture results.

The outgoing conversion resolves its inverse only from the explicit policy/catalog association. ForeignEntry receives the exact wrap/restore owner, and actual native invocations preserve their own argument/result conversion boundaries. Ordinary and compact output must agree on all original managed bodies, callback entries, runtime helpers, native calls and separate foreign-error events.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round shared static switch and EH recovery evidence

Design `switch-eh-recovery-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.

Traverse every public SwitchStatement arm and translate its captured selector once to a static JavaScript switch discriminant. Keep each signed-Int32 ordinal, duplicate destination and final default arm distinct, and route existing Goto/flow handling without adding a runtime interpreter. Ordinary/compact observations match all eight sealed rows. Selector occurrence and single-Goto arm checks are semantic admission obligations; a printer's ability to render extra arm code does not establish valid C03. Runtime and public-contract bytes are unchanged.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round saved-field and value-receiver evidence

Design `switch-state-flow-round4.md` records finite current-path evidence
and its specific remaining source/metadata obligations.
Emit the accepted public Locations, TypeOperationExpression with TypeOperationKind.Default, Load/Store, CopyExpression and DirectInstance records as concrete static JavaScript operations with exact descriptor/field identities and required child effects. Struct This must refer to writable caller storage; ordinary value captures use the declared copy behavior. The public switch discriminant still evaluates its captured saved scalar once and retains ordinal/default destinations and existing region control flow. Neither PE nor C03 is interpreted at target runtime.

Only the actual four Load/four Store copy-required nodes and receiver composition are exercised by FieldState; source support for CopyExpression at by-value arguments/results is not execution credit. Preserve the finite rejection of non-null Struct Declare initializers, since the accepted producer uses Evaluate(Store). This guard was repaired in source review, not through a recorded malformed target.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round ordinary argument and return value copies

Design `value-copy-boundaries-round4.md` records finite current-core execution
and its remaining source/metadata obligations.

Emit the admitted copy boundaries as real static operations: Load/Store retain their exact copyRequired flags and argument/return CopyExpression becomes r.copy with the exact type. The actual helper result is captured once; detached-field writes must use their local Location rather than aliasing the result carrier. In this emitted input l10 retains the result and l2 holds the detached local; another correct emitter may choose other names.

Both ordinary and compact modules have matching token streams under the reviewed passive lexical normalization, and both execute all six complete rows. That comparison is not a new JavaScript parser result or a general transformation equivalence proof. Preserve typed location rights, store RValue separation and original source evaluation order without eval/Function or a host implementation of the fixture. No new AST algorithm or broader format acceptance is claimed.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original C10 disposal component

Design `c10-dispose-component-round4.md` records the exact original-PE
component, completed independent evidence and remaining acceptance boundaries.

The actual ordinary/compact outputs execute original constructor, DisposeAsync, getter and synthesized MoveNext operations. Keep value versus Location category, full mixed-field policy, readonly writes, exact by-ref arguments, runtime helper context and MethodImpl-based call selection visible to the typed backend. The original control-flow branches and single catch govern business behavior; a helper may provide a general builder/awaiter/source operation but may not compute the C10 result from its case mode.

Five complete definitions in one Runtime per format enter the original bodies 72 times and mapped helpers 95 times, with two real pending resumptions. The Task-before-state-copy rule and exact context/interface owner must survive emission. Explicit static copy counts do not account for all runtime private operations. Broader filter/finally/native support retained in source is not accepted by this component profile; ReadAsync loops and class-owned addresses are also outside this result. Continue to require a faithful physical-to-public projection before lowering new shapes.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round explicit identity-tree representation

Design `identity-tree-round4.md` records exact structural identities,
completed codec and affected-component evidence, and remaining acceptance gates.

Read known Type/NestedType/Field/Method keys through their declared structural schemas: atoms remain exact strings, owners and signatures remain child frames. Feed printed literals through the existing string-literal emitter, preserving the ASCII canonical string and its outer JSON/JS escaping. Do not parse metadata text merely because it looks framed. The published identity module stays pure and has no prototype diagnostic crypto or harness metadata builder dependency.

Preserve all existing statement, value-copy, field-location, MethodImpl, ref and async/EH lowering semantics while the embedded identities change. Ordinary/compact source comparison uses complete bounded lexical streams and actual literal descriptors when no AST artifact was saved; it must not be advertised as a new AST parse. Fresh actual target execution is separately required for the affected component. This identity increment supplies no new language lowering or code-generation family.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Emit the independently verified original empty-stack cyclic CFG and structured
EH from public RegionBody. Preserve ordered receiver.nonnull capture and a live
typed FieldExpression location, original branch/backedge targets and typed
generic helper arguments. The emitter may not substitute a source-level Read
algorithm, unroll the actual loop, choose byte counts or duplicate async/EH
completion. The same semantic graph must feed both output formats.

Keep Int32 and Boolean results distinct, including false/zero versus missing
task result, and preserve exact closed owner/member identities in descriptors.
The full emitted ordinary/compact token comparison and literal descriptor/IR
inventory are required publication evidence. They must not be labeled as a new
independent AST parse when the reviewer only reads bytes and tokens. Mature
printer precedence/escaping and the complete actual Runtime template difference
remain explicit JS-EMITTER acceptance obligations.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

Emit the independently admitted physical Min body through the existing general
parameter, signed Int32 comparison, conditional/goto and return mechanisms.
Preserve evaluation order and the same semantic graph in ordinary and compact
formats. Do not emit a Math-name/token-specific result shortcut, JavaScript
Math.min, hand-authored replacement IR or a new Read algorithm. Both actual
emitted module forms pass full independent lexical and descriptor correspondence.
This bounded passive inspection is not a new JavaScript AST parse; actual
generated behavior has its own independent authority.

Mandatory next batch obligation:

Emit eligible methods in shared batches through general public-IR nodes and common
ordinary/compact recipes. Apply mechanism fixes to all eligible methods without
token/name-specific lowering. Preserve full descriptor correspondence and
per-method actual stages; share format/recipe checks instead of rebuilding per
leaf.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Lower every independently admitted physical body through the shared semantic operations into ordinary and compact JavaScript. Preserve evaluation order, type/context identity, control flow and declared effects in both formats. Static token or module checks establish publication correspondence only; actual generated entries and complete observations establish finite behavior. Never insert a method-name/token-specific result shortcut, host replacement algorithm or expected-value expression to satisfy a batch. A repaired lowering mechanism applies automatically to every accepted scope that uses it.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.
