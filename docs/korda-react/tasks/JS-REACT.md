# JS-REACT — One typed Props surface and React intrinsic lowering

Status: `planned_candidate`; implementation authorization: `not_authorized`.
Boundary ownership: JS-FOUNDATION seeds the frozen records/interfaces once in
their final directories, without behavioral implementations, then transfers those
files to this module owner. Consume those real shared types; do not create a
second private BindingGraph/NativeCallPlan/protocol copy. Later shared changes
require coordinated contract review, not concurrent edits by multiple owners.
Design revision: `35a2f96fd5d0f567671989b9daf4d0eb426846ad`; JS-C08 v0.1.0 in
`docs/korda-react/react-props.md`; consumes JS-C06/C07 and JS-C03 intrinsic seams.

## Dependencies and exclusive files

Start dependency: JS-FOUNDATION. Acceptance dependencies: JS-INTEROP,
JS-BINDING-GENERATOR and JS-ITERATORS. Work against frozen graphs/IR seams
initially; final acceptance must use the actual interop/Props metadata and
source-to-JS AST/emitter implementations, plus real enumeration/disposal for
dynamic collection children. Browser/Node
renderers and third-party components belong to JS-REACT-ECOSYSTEM.

Own `src/JavaScript/Korda.JavaScript.React/{Component,Props,ReactNode,Hooks,Refs}.cs`,
its `Analysis/`, `Lowering/`, `Generation/`, `Diagnostics/` directories,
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
3. Analyze the actual resolved Element symbol and produce ElementPlan with
   ordered Field/Spread/Children/Key operations, ownership proof and origins.
   Use the core IntrinsicCall extension; do not add React-specific types to core IR.
4. Capture arguments and copy getters in C# order, evaluate fields once, preserve
   exact missing/undefined/null, extract key at its original site and emit the
   selected jsx/jsxs/development runtime call. Ref remains a React 19 Props value.
5. A fresh inline object needs no extra Props copy; an existing/escaped Props value
   needs one shallow snapshot. A directly consumed copy-initializer is already
   fresh. Remove copies/temporaries only with effect/ownership proof.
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

The bounded research chain compiled five C# methods to six JSX calls and passed
a real Chromium/direct-React differential. Recreate those cases in the product
runner; handwritten JS oracle code is allowed only as the labelled comparator.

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
