# Korda-React-01 maintained handoff

Status: research in progress. Revision 0.2, 2026-11-29.

## Authoritative scope

Read [research-plan.md](research-plan.md) first. This is a new, independent modern
C# JavaScript compiler/ecosystem study. Kotlin/JS + Kotlin Wrappers is the minimum
capability reference; the full stable C# inventory is independent. React has one
declarative, strongly typed Props API. A Fluent Builder is not a parallel UI API.

Only Korda-Design and Plan may be modified on `task/Korda-React-01`. Product Korda
is read-only. No main push, merge or product implementation is authorized. Future
implementation packets remain candidates. Existing ORM and historical task graphs
and acceptance records retain their identity and status.

## Actual published checkpoints

| Repository | Starting main | Most recent published checkpoint | PR |
| --- | --- | --- | --- |
| IzuSharp/Korda-Design | ca66e1150122377a893d44b0c6456cabaa2e4233 | ae365749d4d12439fe87a61fdb6dafbde49a8cfe: seven source/evidence records | Not opened yet |
| IzuSharp/Plan | ab712769a54d1870a73c07f2b8f356aa4821d545 | aa4d66d2772b05f4427df31c57b88adf9e16852a: initial plan/handoff, published before parallel research | Not opened yet |

The commit containing this revision is identified by Git history. The final Plan
must consume a later, exact reviewed Design SHA, not this interim checkpoint.

## Confirmed mechanisms and provisional decisions

- Pinned stable research baselines include Kotlin 2.4.21, .NET SDK 11.0.100/C# 15,
  reusable Roslyn NuGet 5.12.0, TypeScript native 7.0.2 and React 19.3.1. SDK and
  package/source provenance gaps are explicitly recorded instead of hidden.
- The selected route is Roslyn semantic binding, Korda-owned typed IR and passes,
  Korda JS AST, isolated build-time Babel printer, ordinary ESM/maps/declarations.
  Runtime helpers are selective. No CLR or Wasm is required in the browser.
- Use TypeScript's actual Program/Checker for bindings. TS6's stable public API
  is the selected extraction adapter; TS7 is a required consumer check and its
  explicitly unstable embedding API was also tested behind the adapter seam.
- Internal C#, BCL, JS imports and JS/TS exports remain four distinct acceptance
  dimensions. Kotlin export limits never silently reduce the C# language target.
- Typed Props use actual React JSX runtime/components and npm libraries. Final
  C# inference, optional callback, composition and allocation rules are being
  frozen from compilation and runtime evidence; no API is accepted from syntax
  examples alone.
- C# Task cannot be replaced universally by Promise: completed-await ordering is
  observably different. Explicit numeric, copy/reference, exception and async
  lowerings remain required even with a mature JS printer.
- Full Stack uses a canonical serialization contract and exact wire codecs.
  Source-generated System.Text.Json, optional ASP.NET integration and Native AOT
  are compatible. Existing client generators need numeric/requiredness adapters.

## Research state and evidence

| Area | Current evidence | Remaining work |
| --- | --- | --- |
| Kotlin/JS and backend | Real CLI/KLIB/ESM, DCE, incremental inline-body invalidation, upstream TS fixtures, 37 language/stdlib assertions, common JVM/JS rule, mature printer/maps | Complete parity matrix, IR/backend contracts, seven detailed packets and independent review |
| C# and runtime | Stable feature compilation; Roslyn-to-IR-to-JS numeric differential, decimal and semantic mechanism probes | Full language/BCL inventory, frontend/runtime contracts, thirteen packets and review |
| TS/npm/React | Actual TS6/TS7 checker/negative tests, real Radix/TanStack, JSX identity/presence, SSR/hydration and Hooks | Finish compiled Props/binding/browser evidence, interop/React contracts and eight packets |
| Full Stack/tooling | Ten-kind source-generated codec; managed and Native AOT HTTP each pass 31 assertions; Vite maps/splitting/DCE; Chromium dev/production, refresh/state and breakpoint | Shared-logic closure experiment, concrete wire/toolchain/package contracts and tasks |
| Plan/CI | Generic second-direction registration designed; 54 real-Git/self tests pass locally | Complete graph/packets, applicable committed-diff checks and independent CI review |
| Research acceptance | No overall acceptance claimed | Cross-review, resolve findings, immutable Design pin, both PRs and final delivery audit |

Formal Design evidence lives under `docs/korda-react/`: `dotnet-sources.md`,
`kotlin-sources.md`, `kotlin-validation.md`, `typescript-sources.md`,
`npm-validation.md`, `full-stack-sources.md`, `full-stack-validation.md`.
These records distinguish inspected source, bounded execution, proposed design
and unexecuted product gates. They do not claim complete compiler conformance,
full upstream-suite execution, cross-platform coverage or product performance.

## Continuation and parallel ownership

Four actual owners work concurrently: C# semantics/frontend/runtime;
Kotlin/parity/IR/backend; TypeScript/npm/React; and Full Stack/tooling/integration.
Contracts and packets have disjoint file ownership. The coordinator owns the
graph, contract index, handoff, root navigation, shared CI and publication.

Finish the evidence-backed contracts, then cross-review with different authors.
Implementation startup may use versioned interfaces and test doubles; acceptance
must use real upstream modules. Publish the reviewed Design first, replace every
temporary Design pin in Plan, validate the complete independent graph, commit
only maintained documents and necessary CI, and create two unmerged PRs.

Keep all clones, probes, dependencies, generated files, binaries, raw logs and
agent intermediate material outside both repositories and out of Git history.
No workflow may upload document-task artifacts. A green document CI result is
not product compiler, React, Native AOT or performance acceptance.
