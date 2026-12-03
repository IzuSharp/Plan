# JS-REACT-LOWERING — Ordered Props lowering and proven React transforms

Status: `planned_candidate`; implementation authorization: `not_authorized`.
Design revision: `b181ecd9e2dcfd0d079ce8fd0b411577b4f7e465`; JS-C03 0.3.0 and JS-C06/C08 0.2.0 in the complete
Design public contracts, `react-props.md` and `interop-implementation.md`.

## Dependencies and exclusive files

Start dependency: JS-FOUNDATION. Acceptance dependencies: JS-REACT, JS-IR,
JS-LOWERING and JS-JS-AST. The frozen ElementPlan/intrinsic seams allow immediate
parallel development. Final tests use the real facade symbols, core semantic
passes and JS AST/emitter. JS-REACT does not accept-depend on this task; its
facade/adapter fixtures are narrower. JS-REACT-ECOSYSTEM requires both real
implementations and closes the full source-to-browser chain.

Own `src/JavaScript/Korda.JavaScript.ReactLowering/`,
`tests/JavaScript/ReactLowering/`, and
`tests/JavaScript/Conformance/Fixtures/react-lowering/`.
JS-REACT retains ownership of
`src/JavaScript/Korda.JavaScript.Contracts/React/` and the authoring facade.
This task does not own Hooks implementation, native renderer, C03 core nodes,
common effect/alias analysis, Babel printer or shared runner.

## Required interface and invariants

Implement an intrinsic provider that consumes resolved symbols and the canonical
body/analysis context and returns a `ScopedElementPlan` plus diagnostics. Its
PlanOwner names the module, method, current body hash and IR schema. The provider
checks that the actual call is the sole
`Element<P>(Component<P> component, P props) where P : Props` operation.
Neither a matching display name nor an arbitrary object initializer authorizes
React erasure. ElementPlan contains ordered Field/Spread/Children/Key operations,
native type/key identities and FreshUnique/SnapshotRequired ownership.

The core sees a registered intrinsic and ordinary managed expressions. React
metadata remains in the shared React namespace. Framework-specific adapters are
selected by exact symbols; ordinary C# constructors/setters retain their effects.

## Source basis

- React 19.3.1, MIT, `61aa00df822d0eb76d0362eb8b6fdd3527693efe`,
  `packages/react/src/jsx/ReactJSXElement.js`: `jsxProd`, ReactElement, key/ref,
  development getter/freezing and JSX runtime entry behavior. Call the upstream
  runtime; do not duplicate Fiber or reconciliation.
- Roslyn 5.12.0, MIT, `1324e1d34a0490454837a22370e75bbaeecffb87`,
  `LocalRewriter_ObjectCreationExpression.cs`, IInvocationOperation and
  IObjectCreationOperation initializer ordering. The selected constructor,
  assignment and conversion facts are authoritative.
- React Compiler 1.0.0, MIT,
  `5c15c1cd3442f28044217703b5625f98c40042ee`,
  `compiler/packages/babel-plugin-react-compiler/src/Entrypoint/Program.ts`:
  `findFunctionsToCompile`, `getReactFunctionType`, `applyCompiledFunctions`,
  `OPT_OUT_DIRECTIVES`; inspect actual infer-functions component/Hook/JSX tests.
- Kotlin Wrappers 2026.11.5, Apache-2.0,
  `8b01510fcad3e6dc985fdc759f5f52e3a9ca3f40`, Props/FC/ReactNode and JSX runtime
  bindings provide typed native-reference questions. Their builder API is not
  an additional Korda authoring form.

## Algorithms and required emitted behavior

1. Walk actual initializer/argument operations in C# evaluation order. Capture
   component, receiver, property/index expressions, callbacks, conversions and
   spreads once. Native property order and final JSX key position do not authorize
   reordering side effects. Preserve original origins in every generated step.
2. Query shared escape/effect/value analyses. Prove fresh single ownership only
   when construction/accessors/conversions are known safe and the Props value has
   no externally observable alias. Unknown getters, custom constructors, a surviving
   alias or unsupported control-flow proof require the safe snapshot path.
3. Lower fresh Props directly into the necessary native object. Reused/escaped
   Props gets one shallow snapshot after evaluating its source; copying a source
   with getters retains their order/effects. A directly consumed object created
   by an approved copy initializer is already fresh. Optimization cannot discard
   the proof's body hash or reuse it after a semantic rewrite.
4. Preserve missing/own undefined/null/false/zero/empty string through C06's
   conversions. Extract key without moving its evaluation and treat ref according
   to the current React API. Never read development key getters as ordinary Props.
   Use jsx/jsxs/development runtime according to verified Children shape, not
   simply the number of syntactic assignments.
5. Preserve scalar versus collection Children, empty/one/many arrays, iterator
   disposal and mutable/native identity. Use the common InlineArray/Span/collection
   lowering path; a private React-only memory representation is forbidden.
6. Register stable component handles per module/closed generic instantiation.
   Never replace React component invocation with a direct managed render call.
   Memo/lazy/portal/Context retain native handles and Hook ownership. Constructor
   caching cannot merge observably different captures or closed generic contexts.
7. For React Compiler, expose direct component regions and Hook dependencies in
   the emitted code before enabling compilation. A wrapper around opaque managed
   dispatch is insufficient. If proof is unavailable, emit the deliberate
   `use no memo` boundary. Verify actual state updates, not just a successful
   Babel transformation or a reported CompileSuccess event.
8. Emit KJSR diagnostics for invalid intrinsic shapes, stale ownership proof,
   unsupported component/lifecycle patterns and unsafe transform eligibility.
   Give a source origin and actionable repair. Open language features remain work
   for their owning compiler passes, not undocumented React-specific exclusions.

## Acceptance corpus and exact expectations

| Input | Required output/observation |
| --- | --- |
| Inline typed Props with only validated auto setters | One necessary native Props object, no builder/dictionary/per-property wrapper or extra snapshot |
| Saved Props used for one element, mutated and reused | First element retains the earlier title; at most one snapshot per use |
| Key/Title/Children side effects | KTC trace, one evaluation each; key still supplied through the runtime's separate key channel |
| Reordered named component/Props arguments | Original source order with captured native positions preserved |
| Copy with source getter and overriding initializer | Getter runs before overrides; exception and alias observations match C# |
| Required/init, wrong generic item/callback/ref, missing optional write proof | Actual C# or KJSI/KJSR rejection, never a permissive alternate UI API |
| Collection Children using InlineArray/Span and dynamic iterator | Correct shape and cleanup through shared memory/iterator implementations |
| Generic handles across rerenders, memo and lazy handles | Stable native identity, retained state and correct suspension/error behavior |
| Boxed/nested transparent values and observable GetType/reference cases | Required typed boxes/descriptors/views remain; no flattening of distinct states |
| Native Hook component and opaque managed wrapper under React Compiler | Native direct region updates 0→1; unsupported opaque forced-memo negative reproduces stale 0; guarded wrapper updates 0→1 |
| Body changed after ownership analysis | Proof invalidated and recomputed or diagnosed; no stale FreshUnique acceptance |

Use real source compilation for semantic fixtures and separately labelled IR
fixtures for malformed plans. Recreate the measured round-two fifteen fresh/two
snapshot sites and KTC/reuse counterexamples; execution counts are not site counts.
The fourteen browser comparisons are independent React integration evidence,
not an argument to omit untested initializer/identity paths.

## Final compilation and React Compiler control

Reconstruct the admitted R2-N07 source graph, including fifteen proven fresh sites,
two snapshot sites, key/title/children order and capture-dependent callback-ref
identity. R2-N14 adds imported Props inheritance without a second backing-field
policy. Run R2-N09 against the actual emitted component: the opaque forced-memo
control stays stale while native and opt-out controls update. Final direct-region
eligibility requires the real Hook/effect operations to be visible; a successful
Babel transform alone is insufficient. Record original/optimized source, IR,
helper closure and browser-bundle hashes for every comparator run.

## Commands and performance acceptance

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/ReactLowering/Korda.JavaScript.ReactLowering.Tests.csproj -c Release
node tests/JavaScript/ReactLowering/verify-emitted-shapes.mjs
node tests/JavaScript/ReactLowering/verify-react-compiler.mjs
node tests/JavaScript/Conformance/run.mjs --suite react-lowering --configuration Release --require-generated
```

Compare optimized/unoptimized semantics and development/production React. Count
Props snapshots, key temporaries, collection arrays, typed boxes, callback adapters
and captured closures separately from allocations required by native React.
Fresh compatible Props adds zero redundant copy; reused Props adds at most the
necessary shallow copy. Measure warmed mount/update/unmount, retained roots and
emitted bytes against equivalent native components. Research dispatch scaffolding
is not evidence that final zero-overhead emission is already implemented.

## Third-round safe compiler-region baseline

Design R3-N01 derives a direct Context/Props region from the admitted bound body
and keeps state/lifecycle managed bodies behind an always-invoked custom Hook
containing use no memo. The actual React Compiler may infer the public wrapper
because its Hook call is visible; it does not thereby optimize the opaque body.
Retain the ordinary no-memo public wrapper when even that proof is unavailable.

Reconstruct the three positive regions and seven rejection controls: direct and
hidden conditional Hooks, conditional helper call, loop, early return, protected
Hook and an indirect render delegate lacking an effect summary. Build CFG edges
from semantic branch kinds; a br-prefix test misses ble. Propagate Hook effects
through known managed helpers and bind every proof to its exact body. Preserve
React use's distinct legal control-flow rules. Require the actual eight browser
configurations and 96 native/generated DOM comparisons, state 0→1→2, prop/context
updates, effects 3/3 and refs 4/4 for that fixture. The historical forced opaque
memo wrapper remains a negative; CompileSuccess is not semantic acceptance.
