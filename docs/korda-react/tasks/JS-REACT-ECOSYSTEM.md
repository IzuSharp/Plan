# JS-REACT-ECOSYSTEM — React DOM, server rendering and real npm packages

Status: `planned_candidate`; implementation authorization: `not_authorized`.
Boundary ownership: JS-FOUNDATION seeds the frozen records/interfaces once in
their final directories, without behavioral implementations, then transfers those
files to this module owner. Consume those real shared types; do not create a
second private BindingGraph/NativeCallPlan/protocol copy. Later shared changes
require coordinated contract review, not concurrent edits by multiple owners.
Design revision: `951a69f222c0bb055627a2451c12303242a3a3de`; JS-C08/C09 v0.2.0,
`docs/korda-react/react-props.md`, `interop-bindings.md`, `typescript-sources.md`.


The complete 0.3.0 declaration candidate units in Design `public-contracts.md` and
`public-contracts-ecosystem.md` supersede abbreviated first-round records. Shared
immutable models live in `Korda.JavaScript.Contracts`; provider algorithms and
React authoring facades remain separate. All execution/host acceptance is Linux.

## Dependencies and ownership

Start dependency: JS-FOUNDATION. Acceptance dependencies: JS-REACT, JS-DOM and
JS-NODE, JS-REACT-LOWERING and JS-NPM-CONFORMANCE. Frozen contracts/generated declarations permit parallel package work;
real renderer/third-party acceptance must use those actual implementations and
their binding-generator/interop dependencies. JS-INTEGRATION joins the complete
toolchain and application/full-stack paths.

Own `src/JavaScript/Korda.JavaScript.ReactDom/`,
`src/JavaScript/Korda.JavaScript.ReactServer/`,
`packages/javascript/bindings/{radix-dialog,tanstack-query,mui,antd,tanstack-router,
tanstack-table,react-router,react-hook-form,recharts}/`,
`tests/JavaScript/ReactEcosystem/`, and
`tests/JavaScript/Conformance/Fixtures/react-ecosystem/`. Core React, native DOM,
native Node and the shared runner have different owners. Coordinate shared
lock/registration updates with JS-INTEGRATION, local archive/provenance checks
with JS-PACKAGES and dev integration with JS-VITE. Public publication requires
separate authorization.

## Exact source inputs

- React/React DOM 19.3.1, MIT, `61aa00df822d0eb76d0362eb8b6fdd3527693efe`:
  `packages/react-dom/src/client/ReactDOMRoot.js`, root lifecycle;
  `packages/react-dom/src/server/` and Fizz entry points, server rendering;
  actual JSX runtime and ref behavior in ReactJSXElement.js.
- Kotlin Wrappers 2026.11.5, Apache-2.0,
  `8b01510fcad3e6dc985fdc759f5f52e3a9ca3f40`: kotlin-react-dom declarations,
  `kotlin-react-dom/karakum/build.gradle.kts` and the `generatorlegacybuild`
  React DOM generator path; maintain corrections with provenance, not regex types.
- Actual npm `@radix-ui/react-dialog@1.3.1`, MIT, input integrity
  `sha512-+0E4qvVTwjAWra9sEhJ+9BTsvHE00zkUuNw1VGh7S+Gc13dfYk+S1PVQdchWDj+XYHhAai7Z7IpzXVDCGsDplg==`;
  `dist/index.d.mts`, DialogProps/onOpenChange bivariance, inherited Trigger Props,
  Content/Portal/Title/Description/Close and runtime implementations.
- Actual npm `@tanstack/query-core@5.108.4`, MIT, integrity
  `sha512-2Ks5dlLWz4eXJrthOyG0qW3SLt3xx0RrQmAmN0rnmogiaaOYuWiAe6HAm9KE2b2v8nig+vraNz8fsfZ6fF6zFg==`;
  `build/modern/hydration-DArUEfp7.d.ts`, QueryObserverOptions/Result/FunctionContext;
  QueryClient/QueryObserver/retryer runtime source. Six result alternatives are
  actual types, not a fabricated generic example.

Preserve package artifact/source provenance separately; do not invent commit
correspondence where only package integrity is verified. Upgrade inputs only with
an explicit coverage diff and rerun.

## Implementation

1. Generate React DOM client and server bindings from the exact declaration set;
   keep server-only Node/web-stream entries in their correct target partitions.
   Implement roots, hydration, unmount, portals, resource/root options, events,
   styles, ARIA/data attributes and typed DOM refs through real React.
2. Maintain all stable React 19.3 APIs in the coverage inventory, including newer
   hooks, Activity, ViewTransition and Fragment refs. Distinguish declaration,
   compiler/native-call, runtime and browser-capability evidence per API.
3. Produce independent Radix, TanStack, MUI, AntD, router, form and chart binding packages from the actual
   extractor/normalizer/generator. Their manifests pin npm peers/conditions and
   host requirements. Library fixes are narrow versioned extensions with tests.
4. Radix Props retain inherited DOM attrs, exact callbacks/ref targets, asChild/
   composition behavior and portals. Expose only the canonical Element/Props
   authoring form. Do not add a second Fluent wrapper for third-party components.
5. TanStack generic option/result/fetch/selector/cancellation relations remain
   strong types. Preserve query key tuple, unique-symbol skip alternatives and
   discriminated result data/error. Closed projections must preserve their actual
   relationship; never use object to avoid generic/conditional complexity.
6. Bind SSR/streaming/hydration and cancellation/error paths without reimplementing
   React renderer internals. Framework RSC/private build protocols require their
   own explicit versioned adapter and evidence; client parity doesn't accept them.
7. Include real MUI/AntD components, generic TanStack Router/Table consumers,
   React Router navigation, typed form validation and a chart callback/rendering
   fixture. JS-NPM-CONFORMANCE owns independent non-UI/runtime/resolution cases;
   this task adds mounting, events, layout/focus, SSR/hydration and renderer
   integration. Uncorrected upstream declaration roots stay quarantined.
8. Integrate Hooks/refs/event lifecycles with the native runtime. Verify focus and
   portal behavior in actual browsers; jsdom is an additional fast lane, not a
   substitute for layout/focus/capability validation.

## Required acceptance

| Fixture | Expected behavior |
| --- | --- |
| C# generated component versus direct React reference | Identical DOM initially/after clicks, same callback and effect/ref cleanup results |
| SSR escaped title A&B and child 42, then hydration | Exact `<section><h1>A&amp;B</h1><span>42</span></section>` for the defined fixture; zero recoverable mismatch |
| SSR/web or Node stream success, error, early abort | Correct stream lifecycle and typed error/cancel handling; no retained work after abort |
| Controlled Radix Dialog | Absent→open→absent, callbacks `[true,false]`, portal content, accessible title/description, focus returns to Trigger after close processing |
| Invalid open/callback/button literal/ref | Source compiler/binding negative; no silent cast or extra runtime wrapper |
| TanStack typed query 42, cached repeat, select and cancel | One fetch, cached 42, selected `#42`, actual AbortSignal and TanStack cancellation |
| Wrong query result/select type and missing tuple key | Compile/binding rejection; preserved source relation in diagnostic |
| Generic result variants including overlapping discriminants | Accurate narrowing; no false exhaustive match based only on status |
| MUI/AntD plus typed router/table/form/chart consumers | Actual generated bindings and C# component bodies, meaningful events/state results and independently failing type negatives |
| React Compiler eligibility | Direct visible Hook region updates correctly; opaque dispatch retains no-memo boundary; the measured forced-memo stale-state counterexample remains a negative |
| Memo/lazy/Suspense/error boundary/ref replacement | Native identity, suspension/error and cleanup behavior |
| Server-only import in browser plus unavailable browser feature | Target diagnostic for the former; explicit runtime capability distinction for the latter |

Use exact compiler provenance for generated fixtures. The existing research
run's effects 2/2 and refs 4/4 are expected for its defined two-root/ref-identity
fixture, not universal React counts. New fixtures state their own expected counts.

## Expanded compiled library baseline

R2-N14 adds actual MUI Button, AntD Select<number,Choice>, numeric React Hook Form
and Recharts Row/number data-key callbacks through generated C# Props. Require
both-variant SSR for those four trees and Linux Chromium comparisons for four
initial states, three interactive changes, two form-validity results and one
TanStack client navigation. The selected package's Node server branch deliberately
keeps the initial route; do not miscount it as client navigation. Pin the transitive
router-core 1.171.39 separately from @tanstack/react-router 1.170.46 and retain the
actual bundle branch. Exact chart scheduling counts and focus-dependent aria-live
text are not universal DOM equality obligations. These finite examples supplement
the remaining full inventory, accessibility and lifecycle gates.

## Commands, costs and review

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/ReactEcosystem/Korda.JavaScript.ReactEcosystem.Tests.csproj -c Release
node tests/JavaScript/Conformance/run.mjs --suite react-ecosystem --configuration Release --require-generated
```

Run development and production React separately, browser interactions through
the shared test host, and Node SSR through the correct package entry. Await
observable dialog/focus/effect conditions; no fixed long sleep hides a failure.
Unmount roots, clear QueryClient, abort streams and close test hosts.

Compatible generated packages add no independent UI renderer, builder runtime or
per-Props reflection. Measure emitted binding/helper bytes, wrapper/allocation
sites, native React baseline, cold import and warmed render/update/unmount costs.
The unused third-party package must disappear from a tree-shaken application;
dependency metadata and explicit side effects must make that test honest.

Return the exact generated packages, source/lock identities, full stable API
inventory, positive/negative/runtime/browser results and clear remaining framework
integration work. A successful Counter or one Dialog is finite evidence, not
acceptance of Kotlin Wrappers/npm product parity.

## Third-round source-to-browser integration

Design R3-N01/R3-N02 adds eight React Compiler mode/configuration executions and
four current-runtime API executions with actual generated C# bodies. Keep native
controls independent and verify both compiler publications and browser bundle
inputs/outputs. The direct Context region and guarded custom-Hook wrappers must
retain state/props/context, effects and ref cleanup with the plugin on and off.
External-store, effect-event, action-state, use(Task), Activity and Fragment
scenarios retain their own observable expectations and cleanup counts.

These additions supplement R2-N11/N14's real router/state/form/component consumers;
they do not accept more npm packages by association. Continue meaningful package
lifecycle, cancellation, server stream/error and hydration cases. Worker/Node host
capabilities and arbitrary shared managed objects require separate evidence.

R3-N06 adds real package lifecycle cases: Zustand selector equality, replacement
and unsubscribe; React Hook Form invalid/valid/reset transitions and a real third
validation after unsubscribe; React Router Request-signal cancellation and a late
obsolete loader result; and Radix Escape/Close/unmount with actual Trigger focus
restoration. Keep the explicit application adapters visible in the coverage
record. Fifteen C# surface checks, three Node scenarios per variant, three browser
scenarios per configuration and 24 paired Dialog observations have distinct
counts. Independent native controls call the original packages directly. Do not
count these selected entries as automatic projection of each complete package.

R3-N08 adds actual generated imperative/optimistic Hooks, server Suspense streams
and hydration. Reconstruct 24 Node stream pairs and four exact server HTML pairs,
then twelve real browser stream pairs and eleven paired lifecycle checkpoints in
each of four configurations. Preserve handle dependency/identity and cleanup,
optimistic pending/commit/no-commit rollback, server snapshot seven to client nine,
stable useId, click/store updates and zero recoverable hydration errors. Renderer
abort and application-task cancellation are separate explicit operations; do not
claim arbitrary Task cancellation from a completed renderer stream. Pre-shell
errors/abort, backpressure, resumable prerender and ViewTransition remain separate.
