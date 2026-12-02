# JS-REACT — One typed Props facade and native React lifecycle

Status: `planned_candidate`; implementation authorization: `not_authorized`.
Boundary ownership: JS-FOUNDATION seeds the frozen records/interfaces once in
their final directories, without behavioral implementations, then transfers those
files to this module owner. Consume those real shared types; do not create a
second private BindingGraph/NativeCallPlan/protocol copy. Later shared changes
require coordinated contract review, not concurrent edits by multiple owners.
Design revision: `636d5362d2fed9115bfdeaa26d9c61be4d21f23c`; JS-C08 v0.2.0 in
`docs/korda-react/react-props.md`; consumes JS-C06/C07 and JS-C03 intrinsic seams.


The complete 0.4.0 declaration candidate units in Design `public-contracts.md` and
`public-contracts-ecosystem.md` supersede abbreviated first-round records. Shared
immutable models live in `Korda.JavaScript.Contracts`; provider algorithms and
React authoring facades remain separate. All execution/host acceptance is Linux.

## Dependencies and exclusive files

Start dependency: JS-FOUNDATION. Acceptance dependencies: JS-INTEROP,
JS-BINDING-GENERATOR and JS-ITERATORS. Work against frozen graphs/IR seams
initially; final acceptance must use the actual interop/Props metadata and
native adapter and core runtime implementations, plus real enumeration/disposal for
dynamic collection children. Browser/Node
renderers and third-party components belong to JS-REACT-ECOSYSTEM.

Own `src/JavaScript/Korda.JavaScript.Contracts/React/` and
`src/JavaScript/Korda.JavaScript.React/{Component,Props,ReactNode,Hooks,Refs}.cs`,
its `HookAnalysis/`, `Generation/`, `Diagnostics/` directories,
`packages/javascript/react-bindings/`, `tests/JavaScript/React/` and
`tests/JavaScript/Conformance/Fixtures/react/`. Core compiler sees a registered
intrinsic, not a React dependency. JS-VALIDATION owns the shared runner.

## Fixed sources and what to reuse

React 19.3.1, MIT, `61aa00df822d0eb76d0362eb8b6fdd3527693efe`:
`packages/react/src/jsx/ReactJSXElement.js`, `jsxProd`, key warning getter,
ReactElement/ref handling; `packages/react/src/ReactHooks.js` delegates to the
actual dispatcher. Use unmodified npm React/runtime functions; don't port Fiber.

Kotlin Wrappers 2026.11.5, Apache-2.0,
`8b01510fcad3e6dc985fdc759f5f52e3a9ca3f40`:
`kotlin-react/src/jsMain/kotlin/react/{Props,FC,ReactNode,ChildrenBuilder,PropsWithChildren,useState,RefCallback}.kt`,
`jsx/runtime/jsx.kt`, and PropsTest/ChildrenTest. Reuse tested semantic questions
and typed binding concepts; user requirements replace the builder authoring form.

Roslyn 5.12.0, MIT, `1324e1d34a0490454837a22370e75bbaeecffb87`:
IOperation interfaces and `LocalRewriter_ObjectCreationExpression.cs`; preserve
source argument, constructor and initializer ordering. C# 15 ordinary unions have
observable synthesized storage/boxing and are not automatically transparent sums.
The actual public declaration input is `@types/react@19.3.3`, independently pinned
from the runtime and carrying its own integrity/license record.

## Required public surface and implementation

Implement the sole element operation:

```csharp
ReactNode Element<P>(Component<P> component, P props) where P : Props;
```

`Component<P>`, `ReactNode` and `JsOptional<T>` are readonly interop value structs.
The component handle is opaque, with a function-declaration
constructor accepting `Func<P, ReactNode>`; no public Invoke. A declaration uses
`Component<CardProps> Card = new(static p => ...)`. Imported/exotic/tag handles
carry native values. The ordinary call remains
`React.Element(Card, new() { Title = "Hi", Children = ["Total", 42.0],
OnChange = new(value => Save(value)) })`. Do not add Fluent UI builders or an
equivalent alternate component call API.

1. Generate/validate Props metadata from actual symbols: exact names,
   required/init, read/write/presence, Children, key and ref. Restrict transparent
   erasure to explicit interop types; normal C# constructors/accessors remain
   normal semantics or require a declared adapter.
2. Represent Component/ReactNode/Optional as explicit transparent interop values
   where their contract allows; preserve boxing/type/identity cases. Collection
   builders retain zero/one/many array shapes rather than collapsing arrays.
3. Register exact facade/intrinsic metadata and the canonical ElementPlan seam.
   JS-REACT-LOWERING owns source-order planning, fresh/alias proof, snapshots,
   key extraction and JSX selection. This task's adapter tests may consume a
   labelled frozen ElementPlan; that fixture does not accept source lowering.
4. Provide the native JSX/hook/context/ref/memo/lazy adapters and transparent-value
   policies consumed by the lowerer. Preserve all C06 presence/type/identity and
   foreign-entry rules; ordinary managed constructors/accessors are not erased.
5. Keep Dependency separate from ReactNode. Typed `Dependency.From<T>` conversions
   retain native/managed identity; omitted dependencies, null and an empty array
   are distinct call forms. Hook updater/value, reducer, effect/ref cleanup and
   Task-backed lazy adapters call the actual React dispatcher/runtime.
6. Preserve stable module/static generic component identity. A closed generic
   handle supplies Props inference; don't invent method-group/new() inference or
   construct a different component function each render. Memo/lazy/exotic handles
   retain native values and never become direct C# render calls.
7. Bind the current stable Hooks/ref/context APIs to real React. Analyze Hook
   ownership/control flow using resolved metadata and Roslyn CFG. Preserve the
   special rules of `use`, updater-vs-value overloads, cleanup and error behavior.
   C# async-void is not silently rewritten into a Promise callback.
8. Surface KJSR/KJSI diagnostics with origin, related symbol and concrete repair.
   The general binding analyzer enforces exact write types; don't duplicate a
   weaker React-only optional rule.

## Acceptance corpus

| Case | Required result |
| --- | --- |
| Typed handle + target new + required/init + collection + optional new(Lambda) | Actual C# compilation and generated JSX; render controlled by React |
| Raw method group/new, direct Lambda to Optional, missing required, init mutation, wrong callback/generic item | The tested CS0411/1660/9035/8852/1661+1678/0029 failures or stable additional binding diagnostics |
| Missing / own undefined / null / false / zero / empty string | Distinct native values/presence, required presence enforced |
| Boxed Optional/Component/ReactNode, nested Optional and nominal imported view | Typed box/descriptors retained; no undefined-state flattening; weak cache and declared cross-realm/reference identity behavior |
| Logged key before children and reordered named arguments | Exact C# evaluation order, each expression once, key as separate runtime argument |
| Scalar child, empty/one/many collections, dynamic iterable | Preserve shape and identity; correct key diagnostics and enumeration/disposal |
| Source getter + copy initializer override | Getter before overrides, shallow identity, only necessary snapshot |
| Reuse Props in development and mutate original later | Caller object not frozen; element snapshot stable; React freezes its own Props |
| Callback/ref mount, update, replacement and unmount | Exact callback identity and cleanup counts; typed node ref, no React18 ABI assumption |
| State/reducer/context/effect/memo + invalid conditional hook | Native behavior and proper diagnostic; do not apply ordinary-hook prohibition to allowed `use` cases |
| Generic handle repeatedly rendered and memo/lazy exotic values | Stable component identity; state retained; correct suspend/error paths |

The round-two shared compiler executes real C# component and Hook bodies and
passes fourteen generated/native DOM comparisons. Keep that finite evidence
separate from the complete public API inventory. This facade task accepts its
actual symbol/type/adapter/lifecycle obligations using real C06/runtime services;
JS-REACT-LOWERING accepts initializer/proof/transform algorithms and
JS-REACT-ECOSYSTEM accepts their joined source-to-browser chain. Frozen IR/plan
fixtures never count as source compilation. Handwritten native code is only an
explicit comparator. React Compiler eligibility belongs to the lowering owner.

## Connected single-API evidence

R2-N07/R2-N11/R2-N14 execute this same Element(Component<TProps>, TProps) surface
for generated C# components, stable closed generic handles and imported MUI/AntD/
Recharts components. Their callback/state/form/SSR/browser results establish finite
consumers, not the entire React API inventory. Keep the facade separate from
ElementPlan's immutable contract records and from binding shape policies. Reuse
C06/C07's optional/index/receiver rules; no parallel React-specific binding model.

## Commands and performance gate

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/React/Korda.JavaScript.React.Tests.csproj -c Release
node tests/JavaScript/Conformance/run.mjs --suite react --configuration Release --require-generated
```

For fresh inline Props, emitted code adds no builder, dictionary, boxed Optional,
per-property wrapper or redundant Props snapshot. Reused Props incurs at most one
necessary shallow snapshot. Measure native React allocations separately from
compiler-added objects, arrays, captured closures and semantic adapters. Compare
warmed mount/update/unmount and retained memory with equivalent direct React,
report engine/mode/sample variance and inspect emitted code. Development key
getters/freezing and production identity tests are separate. Passing a counter
example or a microbenchmark does not accept the entire React API inventory.

Return the actual runtime/declaration pins, full API coverage state, compiler and
browser test provenance, emitted-shape counts and remaining risks for review.

## Third-round current runtime APIs

Design R3-N02 executes generated source against real useSyncExternalStore,
transition/deferred state, effect events, async action state, use(Task), Activity
and Fragment refs. Four browser configurations cover ordinary/optimized output
and production/development React. Reproduce subscription cleanup, latest committed
handler state, actual await, retained Activity state/effect reconnect, Fragment
focus/rectangles and ref cleanup. Per-root useId observations are separate from
hydration-ID stability acceptance.

Task/Promise adaptation preserves stable identity for its conversion contract;
a new Promise on each render cannot back use(Task). Native cleanup callbacks use
the declared boundary. Keep imperative/optimistic hooks, additional Fragment APIs,
streaming SSR/abort, ViewTransition, StrictMode and all remaining stable APIs in
the denominator. These finite cases add no alternate Props authoring model and
do not accept every signature or scheduler edge.

R3-N08 now executes selected imperative/optimistic and streaming/hydration cases.
An imperative handle preserves identity for unchanged dependencies, changes after
state updates and clears on unmount. An actual async C# transition drives pending,
committed and no-commit optimistic values. Actual server snapshot/useId output is
hydrated in Chromium, then responds to source event and store updates without
recoverable mismatch. Keep the measured 24 Node stream pairs, four server HTML
pairs, twelve browser stream pairs and 44 paired lifecycle checkpoints distinct.
Abort explicitly settles the owned application task as well as the renderer;
general cancellation, pre-shell failures, backpressure and the rest of the API
inventory still require their own declared contracts and observations.
