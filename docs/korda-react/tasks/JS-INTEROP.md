# JS-INTEROP — Native calls, conversions and public export ABI

Status: `planned_candidate`; implementation authorization: `not_authorized`.
Boundary ownership: JS-FOUNDATION seeds the frozen records/interfaces once in
their final directories, without behavioral implementations, then transfers those
files to this module owner. Consume those real shared types; do not create a
second private BindingGraph/NativeCallPlan/protocol copy. Later shared changes
require coordinated contract review, not concurrent edits by multiple owners.
Design revision: `f12fbdc3688302232e85b7469c5bc0f96d098104`; JS-C06 v0.2.0 in
`docs/korda-react/interop-bindings.md`. Read the pinned target/runtime contracts
as well. This packet does not authorize product changes before the user's gate.


The complete 0.4.0 declaration candidate units in Design `public-contracts.md` and
`public-contracts-ecosystem.md` supersede abbreviated first-round records. Shared
immutable models live in `Korda.JavaScript.Contracts`; provider algorithms and
React authoring facades remain separate. All execution/host acceptance is Linux.

## Dependencies and owned files

Start dependency: JS-FOUNDATION. Acceptance dependencies: JS-FOUNDATION,
JS-ASYNC, JS-NUMERICS, JS-DECLARATIONS, JS-EXCEPTIONS, JS-TEXT and JS-JS-AST.
Develop against frozen JS-C02/C03/C05
fixtures and emitter/test doubles, then replace semantic substitutes with those
real modules before accepting Task/Promise, numeric and object/value conversions.
Final native call/export fixtures use the real frontend and value runtime
available through JS-TEXT's dependencies and the real JS AST/emitter chain.
JS-INTEGRATION later joins the complete application/build path. Development can
start before that integration; protocol tests do not accept semantic adapters.

Own `src/JavaScript/Korda.JavaScript.Contracts/Interop/`,
`src/JavaScript/Korda.JavaScript.Interop/{NativeCallPlanner,ConversionPlanner,
ExportPlanner,Diagnostics}.cs`,
its `Analysis/`, `Lowering/`, `Metadata/` subdirectories,
`packages/javascript/interop-runtime/`, `tests/JavaScript/Interop/`, and
`tests/JavaScript/Conformance/Fixtures/interop/`.
Foundation owns initial shared project/contract registration; coordinate new
references there. Do not edit React, host declarations, core numeric lowerers or
the printer. Public API documentation/examples belong to this module owner.

## Exact source basis

- Kotlin 2.4.21 `9180ce6a7a7d3627f88b424717583f28ddca052d`:
  `compiler/ir/backend.js/src/org/jetbrains/kotlin/ir/backend/js/tsexport/ExportModelGenerator.kt`
  and `TransitiveExportCollector.kt`; `libraries/stdlib/js/runtime/coroutinesInteropJs.kt`.
  Use export/adapter separation, not Kotlin runtime semantics as C# semantics.
- Roslyn 5.12.0 `1324e1d34a0490454837a22370e75bbaeecffb87`:
  `src/Compilers/CSharp/Portable/Lowering/LocalRewriter/LocalRewriter_ObjectCreationExpression.cs`,
  `VisitObjectCreationExpression`; public IInvocation/IArgument/IConversion operations.
- .NET Runtime 11.0.0 `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`:
  `src/libraries/System.Private.CoreLib/src/System/Threading/Tasks/{Task,ValueTask}.cs`
  and `CancellationTokenSource.cs`; preserve completion/token/registration semantics.
- TypeScript 6.0.3 `050880ce59e30b356b686bd3144efe24f875ebc8`:
  `src/compiler/checker.ts`, signature/assignability and optional-property handling.

The source map records Apache-2.0/MIT and file-level notice checks. Call mature
libraries through their public APIs; selectively port algorithms only with origin,
license and translated tests. Do not copy the whole Kotlin coroutine runtime.

## Interfaces and algorithm

Implement `BindExternal(SymbolReference, BindingManifest) -> ExternalBinding`,
`PlanNativeCall(BoundCall, ExternalBinding) -> NativeCallPlan`, and
`BuildPublicAbi(ExportRoots, SemanticModel, AbiPolicy) -> PublicAbiModel` exactly as
the pinned contract. Immutable plans carry receiver, import/export kind, ordered
arguments, presence, conversion, exception, lifetime and source-origin data.

1. Bind metadata by resolved assembly/member identity. Resolve named/default,
   namespace/CommonJS/global members, properties and constructors separately.
   Reject a missing export/profile requirement before constructing a valid plan.
2. Capture receiver and arguments in C# source order, including named arguments.
   Reorder only captured values to native parameter positions. Preserve native
   `this`, optional omission, explicit undefined, null, rest and `arguments.length`.
   Preserve source ArgumentKind before IL erases omission. The static-IL route
   emits a provenance-bearing call-site trampoline before Emit; ordinary source
   lowering creates the same plan directly. Omitted slots have no evaluation
   index; trim only omitted trailing slots and retain interior undefined positions.
   Extend the bounded static/nongeneric prototype to generic, receiver, ref and
   rest forms with equivalence tests, not argument-value/PDB heuristics.
3. Check the native signature against C# selected overload and conversion metadata.
   Keep exact property write types; implement flow-aware KJSI1203 so an unknown
   Optional value cannot bypass a known-defined requirement.
4. Use direct native values when representation-compatible. Register adapters
   explicitly for delegates, structs, numeric ranges, Promise/Task, ref cells and
   exception shapes. Ordinary C# union/value semantics remain intact.
5. Preserve callback identity and lifecycle. A direct native callback passes
   unchanged; a required delegate adapter has a stable identity for its actual
   target/method/invocation contract. A BoundHandle also keys the native receiver:
   shared prototype functions on different objects must keep distinct receiver
   views, while repeated reads of one receiver remain stable. Use the managed and
   native conversion ABI, not Checker node IDs or callback parameter spellings;
   R2-N15 on/off declarations deliberately have different local callback IDs.
   Reverse associations remain weak and contract-specific. Subscription disposal
   releases strong roots.
6. Build exports before DCE, preserving reachable public signatures and the chosen
   representations. Produce typed diagnostics/adapters for non-plain-JS forms,
   not inaccurate `any` declarations. Send the same PublicAbiModel to JS and DTS
   emission; retain export roots, metadata and adapter dependencies.
7. Preserve arbitrary thrown JS values in the declared exception wrapper. Do not
   imply Promise rejection is equivalent to C# cancellation; use AbortSignal only
   for an operation that explicitly accepts it.
8. Install ForeignCallBarrier at native calls and ForeignCallbackBarrier at every
   host reentry, including delayed callbacks. Convert an unhandled managed error
   to a native Error with private original identity; never expose an EH token.
   Native catch/finally runs before a returning error begins managed outer search.
   Internal managed callers bypass ForeignEntry. Promise faults initiate search
   only at the correct managed continuation, not suspended ambient activations.
9. Use JS-TEXT's managed string identity/intern representation. Native strings
   unwrap/wrap under the explicit policy; do not collapse distinct managed string
   references into primitive equality. Elide only identity-unobservable wrappers.

## Mandatory acceptance fixtures

| Input | Required result |
| --- | --- |
| Native method reading `this`, then an extracted unbound method | Bound call sees original receiver; unsafe extraction is diagnosed or explicitly bound |
| Named C# arguments with logged receiver/argument effects | Exact C# source log, correctly arranged native values, each effect once |
| Missing trailing argument / explicitly identical default / explicit undefined / null / missing middle slot | Correct `arguments.length`, own presence and value distinctions |
| `name?: string` assigned Undefined or a possibly undefined variable | KJSI1203; defined/narrowed string accepted; required `string \| undefined` still requires presence |
| Add/remove same method-group or saved callback, 10,000 cycles | No residual listeners or live subscription roots; correct target and function identity |
| Task success/fault/cancel and native Promise rejection | Exact declared result/error/cancel mapping; adapter cleanup once; no swallowed rejection |
| BigInt limits, decimal boundary, mutable struct and ordinary C# union | Compare to .NET; no Number precision loss, reference substitution or wrapper erasure |
| Generic/nullable/readonly/ref-cell exported API | Strict TS6/TS7 positive consumers compile; wrong argument/property negative fails; actual JS module export names/calls match |
| Structural interface used as native runtime class | Diagnostic; no invented `instanceof` target |
| Native host catch/finally around a reentrant generated callback | Swallow means no outer filter; rethrow means native finally precedes outer filter; replacement/identity preserved and no EH token leaks |
| Deferred Promise callback plus unrelated managed work | Correct continuation owns search, zero stale ambient frames; pure-managed calls keep filter-before-finally |
| Native string returns twice, literal/intern, wrapper boxing | JS-TEXT's exact reference/intern expectations; no primitive-only identity shortcut |
| Unsupported host import or unknown export projection | Stable diagnostic with member, types, capability and adapter route; no partial successful artifact |

## Commands, cost gate and review

Implement and run:

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Interop/Korda.JavaScript.Interop.Tests.csproj -c Release
node tests/JavaScript/Interop/native-calls.mjs
python3 tests/JavaScript/Interop/verify-consumers.py --typescript 6.0.3 --native-typescript 7.0.2
node tests/JavaScript/Conformance/run.mjs --suite interop --configuration Release --require-generated
```

Final module acceptance must execute Task success/fault/cancel against the actual
JS-ASYNC implementation, numeric edge cases against JS-NUMERICS and .NET, and
class/struct/generic/union exports against JS-DECLARATIONS.
Foreign reentry must run through JS-EXCEPTIONS and string boundaries through
JS-TEXT. NPM-E18 remains shared-model evidence. Round-two R2-N08 separately demonstrates
seventeen generated export scenarios, ABI-driven declarations, strict TS6/TS7
consumers and actual emitted TS execution; R2-N10 demonstrates eleven native
presence scenarios in two variants and thirteen equivalent .NET rewrite requests.
Reconstruct and extend those finite cases; they do not accept every conversion. A passing fixture-based
NativeCallPlan/ABI protocol check is a narrower milestone and cannot close this
packet while those real conversions are missing.

The tests must execute generated call plans through the actual JS-JS-AST and
JS-EMITTER implementations, not
rename handwritten JS as compiler output. Unit test doubles are labelled and
cannot accept full compiler integration. A direct compatible call adds zero
adapter objects; repeated subscription use does not recreate adapters unnecessarily;
after disposal, instrumentation reports zero owned subscription roots. Record
allocation sites, emitted helpers and warmed latency distributions for required
adapters against direct native calls. No zero-GC claim is permitted.

Return the real implementation/validation commit, exported ABI fixtures, measured
costs and remaining profile limits. Reject lossy type fallback, global receiver
binding and blanket Task=Promise substitutions. Changes to shared ABI return to
the contract owner with coordinated versioning; no unilateral interface drift.

## Third-round generated boundary baseline

Design `npm-round3-validation.md` R3-N04 replaces the earlier model-only gap with
22 generated source scenarios and seven explicit adapter controls per ordinary/
optimized output. Reconstruct native swallow/rethrow/replacement, repeated
reentry, ignored throwing filters and async callback finally order. Preserve the
original managed error identity and wrap arbitrary native throw/reject values,
including zero, undefined, null, false, Error, object and symbol, without exposing
an internal EH token. A broad Error catch predicate is not managed provenance.

Promise rejection explicitly selects faulted state; distinguish omitted error
from explicit undefined. Finish result conversion before task completion so a
continuation error cannot trigger double completion. Cache Task/Promise and
callback views by result and exception ABI, and permit reverse identity only for
the same contract. Verify completed internal await separately from Promise
microtask timing. Cancellation, realms, async-void and all untested result forms
remain required gates; React suspension has its separate declared protocol.

## Fourth-round typed original-package subscription evidence

Design `runtime-native-subscription-round4.md` records the current finite research route.
Statically import the original provider export and execute its real subscribe/off;
ordinary and compact generated callbacks come from admitted C03 bodies. Invoke
conversions once in declared source order, keep the nominal typed view identity,
and discard the returned off function's incidental boolean for native void. Public
helper boundary declarations must match actual ForeignCall/ForeignEntry segments.
Five independent schedules pass 28 steps, ten callbacks and 23 body calls per
format, with seven subscribe/off invocations each. Callback throws, arbitrary
native-thrown values, EH, realms, async and property contents remain separate gates.

This adds bounded research evidence and required implementation behavior; task
status and product implementation authorization remain unchanged.

## Fourth-round generated callback-fault evidence

Design `runtime-native-callback-faults-round4.md` records the new finite execution evidence.
Four new schedules execute original subscribe/off and actual generated callback
bodies. Each format records nine ForeignEntry and 48 ForeignCall entries, all
properly left after five managed faults. Release observes managedDepth 2 because
the root and RuntimeInvoke frames both exist; subscribe observes 1 and host
callback/conversion entries observe 0. No callback fault implicitly unsubscribes.
Host setState initiates this route; native/conversion failures and a managed-origin
EH round trip remain unaccepted until separately executed.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round native-input failure evidence

Design `runtime-native-input-failures-round4.md` records the new finite execution evidence.
Separate native input failure from adapter rejection and callback-body failure.
C01 commits replacement state before current/previous carrier conversion rejects;
P01 fails inside original Object.assign before state assignment or callback entry.
Preserve parameter-conversion order, the successful original registration and
per-handle release roots. Count callback attempts before conversion separately
from entered bodies. P01's host catch proves no managed/native transport.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round managed/native exception composition

Design `runtime-managed-native-eh-round4.md` records the current finite research route.
Connect a real generated managed caller to the original native function and generated callback. The current finite merge binding accepts one typed DemoState and no subscription lifetime; subscribe retains its outgoing callback lifetime. Determine the live managed invocation owner at the actual Reflect.apply boundary, excluding suspended frames below a pre-body ForeignEntry conversion. Only that invocation's own failure may acquire native-to-managed error normalization.

The outgoing structural view keeps the exact incoming Validate/GetView association. Select state.unwrap through the explicit type-policy dependency and real bodyless helper declaration; check the registered descriptor/contract and return its retained carrier without revalidation. Distinguish native invocation, argument/result conversion and release bookkeeping failures. The four executed native inputs do not cover associated-wrapper export/reimport, host export, failing release or arbitrary thrown values.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round associated native error composition

Design `runtime-associated-native-errors-round4.md` records this finite connected evidence.
Use the recorded original native functions and exact accepted binding/header closure for nested generated callbacks. The outer native state commits before callback delivery; a failing inner merge must not create another delivery or roll back that commit. Keep actual Reflect.apply failure separate from conversion and release bookkeeping. The successful off cases in this publication do not satisfy the separate failing-returned-callable gate, and an upstream wider callback type cannot be silently narrowed to the current profile.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round returned-native-callable source and lifetime evidence

Design `runtime-returned-native-failures-round4.md` records this finite source/admission/execution result.
Returned native invocation now has actual RF00/RF01 evidence through real typed C03/C06/C07: same original callable, exact nominal handle and public release member, native Error import after the ForeignCall barrier leaves, and root retention on a thrown invocation. Native registration deletion has already occurred; two explicit runtime roots remain until the same handle's successful retry. Optional state.unwrap registration and type-policy dependencies follow an actual matching managed-to-native view conversion; subscribe-only has six helpers without unwrap, while System.Exception keeps exact wrap/restore dependencies. The authored source branch and original Zustand branch have separate physical provenance. No callback delivery, inverse-view execution, arbitrary thrown value or GC behavior is added by these RF definitions.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round pending-cleanup and finite source-control evidence

Design `full-stack-pending-cleanup-round4.md` and `runtime-returned-native-failures-round4.md` §12
record separate native and frozen-core admission evidence.

On unchanged core 6, SourceKind and exact dependency roles select the existing authored or Zustand profile gates; N01 is rejected when those disagree. N04 and N06 retain distinct exact static-import resolution and selected-output identity checks. Every semantic negative has a real Producer refusal and a separately supplied independent Verifier candidate with no proof publication. No new conversion/helper, returned-callable execution, runtime error mapping or native target credit is added.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.
