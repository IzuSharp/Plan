# JS-DOM — Typed browser, DOM and worker bindings

Status: `planned_candidate`; implementation authorization: `not_authorized`.
Boundary ownership: JS-FOUNDATION seeds the frozen records/interfaces once in
their final directories, without behavioral implementations, then transfers those
files to this module owner. Consume those real shared types; do not create a
second private BindingGraph/NativeCallPlan/protocol copy. Later shared changes
require coordinated contract review, not concurrent edits by multiple owners.
Design revision: `0d1c8a51c164ba0b81d386a0f57a2740577cce1d`; JS-C09 v0.2.0 in
`docs/korda-react/interop-bindings.md`; consume JS-C06/C07 without redefining them.


The complete 0.4.0 declaration candidate units in Design `public-contracts.md` and
`public-contracts-ecosystem.md` supersede abbreviated first-round records. Shared
immutable models live in `Korda.JavaScript.Contracts`; provider algorithms and
React authoring facades remain separate. All execution/host acceptance is Linux.

## Dependencies and files

Start dependency: JS-FOUNDATION. Acceptance dependencies: JS-BINDING-GENERATOR,
JS-INTEROP and JS-ITERATORS. Develop with fixed graph/projection/native-call fixtures; final
acceptance generates declarations through the real binding pipeline and executes
native calls through the actual interop implementation. Native iterable and
collection adapters use the real iterator protocol and cleanup implementation.

Own the shared `src/JavaScript/Korda.JavaScript.Contracts/Host/HostContracts.cs`
declaration unit after Foundation handoff and `src/JavaScript/Korda.JavaScript.Browser/{Bindings,Profiles,Adapters,Metadata}/`,
`packages/javascript/browser-bindings/`, `tests/JavaScript/Browser/`, and
`tests/JavaScript/Conformance/Fixtures/dom/`. The shared Conformance runner belongs
to JS-VALIDATION. JS-REACT-ECOSYSTEM owns React SyntheticEvent/DOM Props, not this
native browser package. Coordinate shared tool/lock/registration updates with
JS-INTEGRATION and local archive/provenance checks with JS-PACKAGES. Public
publication requires separate authorization.

## Source basis

TypeScript 6.0.3 `050880ce59e30b356b686bd3144efe24f875ebc8`, Apache-2.0:
`src/lib/{dom,dom.iterable,dom.asynciterable,webworker,webworker.iterable,webworker.asynciterable}.generated.d.ts`.
Inspect `Document.createElement`, tag/event maps, EventTarget overloads,
AbortSignal, ReadableStream and Window/Worker scope declarations. Retain generated
declaration and Web IDL provenance; check notices before copying upstream files.

Kotlin Wrappers `2026.11.5` at `8b01510fcad3e6dc985fdc759f5f52e3a9ca3f40`,
Apache-2.0:
`kotlin-browser/src/webMain/generated/web/dom/Document.kt`,
`kotlin-web/src/webMain/kotlin/web/events/EventTarget.kt`,
`kotlin-web/src/webMain/generated/web/abort/AbortSignal.kt`, and the maintained
React DOM generator entry
`build-logic/generatorlegacybuild/src/main/kotlin/karakum/react/Generator.kt`.
Reuse versioned mapping/correction ideas; React-specific text substitutions are
not the browser type frontend. Browser behavior is checked in actual engines,
not inferred from a TypeScript declaration alone.

## Implementation

`EnvironmentProfile` contains host kind, ECMAScript features, ambient libraries,
conditions, capability set and runtime versions. `HostBinding` maps a symbol to
profile predicate, native module/global, optional adapter and lifetime.

1. Define separate BrowserMain, DedicatedWorker and ServiceWorker profiles with
   exact ambient sets. Generate native bindings from pinned DOM/worker inputs,
   preserving property mutability, overloads, nullable results and event maps.
2. Map tag/event literal families into typed literal handles or verified overloads.
   A button tag returns its typed element; event callbacks preserve the event
   payload, native receiver and add/remove identity. Don't widen every event to
   object or invent a more specific target than upstream declares.
3. Preserve native property accessors, DOM identity, prototypes, live collections
   and nullable node lookups. DOM collections/iterables and C# collections need
   explicit adapters; live views must not turn into undocumented snapshots.
4. Bind fetch/Request/Response, headers, URL, AbortController, streams, timers,
   storage, observers, typed arrays, SVG/CSS and worker messaging as capability
   families. Add real API inventory records; declaration existence is distinct
   from permissions, secure context and runtime API availability.
5. Check incompatible imports transitively. Browser compilation rejects Node fs,
   process-only and server implementation symbols even if their types exist in
   the development environment. Worker compilation rejects Window-only DOM APIs.
6. Share the host-type identities used by React ref/event Props without depending
   on React. Generate independent package metadata and only the adapters required
   by the reachable API. Don't install browser polyfills silently.

## Required tests

| Input | Expected observation |
| --- | --- |
| Typed button creation, click listener and removal | HTMLButtonElement shape; correct native callback event/receiver; removal stops later delivery |
| Missing querySelector target | Nullable result remains null; no fabricated element wrapper |
| Append/remove node and live HTML collection | Actual live view changes; object identity retained |
| Fetch with local test server and AbortSignal | Success body/headers; cancellation rejects through native/interop exception contract; resources closed |
| ReadableStream reader and early cancellation | Ordered chunks, cancellation/lock release once |
| SVG attributes, CSS property, FormData/URL overloads | Correct original keys and declared coercions; incompatible type rejected |
| DOM ref round trip shared with React package | Same actual node; no untyped shadow type or duplicate wrapper identity |
| Browser imports node:fs / worker imports document | KJSH10xx with dependency path; nothing emitted as a successful compatible bundle |
| Invalid event payload/tag/ref assignment | C# or binding diagnostic at the original source; no dynamic fallback |
| Restricted API absent in engine or secure context | Explicit capability result/diagnostic, distinct from a generation failure |

The research Chromium run establishes finite React/Radix DOM/ref/focus evidence;
it does not accept all these native API families. Use Chromium plus Firefox and
WebKit on Linux in product acceptance where supported, and record any objectively unavailable
engine instead of substituting jsdom for it.

## Host condition and actual artifact admission

Use separate Linux browser/worker/Node roots and library/type inputs. Record the
actual runtime branch selected by package conditions together with its declaration
branch. R2-N15 verifies that a Node-only module cannot enter a browser bundle and
that DOM declarations are absent in its Node-only TS configuration. These controls
are inputs to the product host diagnostic, not a replacement for typed DOM event,
fetch/abort and browser lifecycle execution. Admit compiler artifacts and browser
bundle input/output hashes before running the host comparator.

## Commands, costs and review

Implement local scripts and use the shared runner:

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Browser/Korda.JavaScript.Browser.Tests.csproj -c Release
node tests/JavaScript/Conformance/run.mjs --suite dom --configuration Release --require-generated
```

Fixtures label pure declaration/native-oracle and generated-C# lanes explicitly;
the latter must carry real compiler provenance. Browser tests use a loopback
server, real interactions, cleanup and observable wait conditions. Do not disable
web security. Generated compatible DOM calls add no per-access proxy or reflection
lookup; event registration retains only necessary listeners and releases them on
disposal. After 10,000 register/remove cycles, listener/root instrumentation returns
to baseline. Record bundle/helper size, actual browser versions and runtime costs.

Return package coverage with per-family source, compile/runtime status, host
restrictions, exact tests and remaining work. Missing bindings are implementation
work; absence of browser OS APIs is a host constraint with a Node/server route.

## Third-round actual worker and memory ownership baseline

Design R3-N05 executes the same generated C# in Chromium main and an actual
module DedicatedWorker for ordinary/optimized output. Reproduce native DTO copy,
sender ArrayBuffer detachment/returned transfer and explicit SharedArrayBuffer
Int32 Atomics. The main window has document; the worker has neither document nor
process. A managed envelope with Task raises DataCloneError on postMessage.
This counterexample forbids claiming arbitrary managed-object sharing from
native shared Int32 storage or the separate queue probe.

Use real COOP/COEP headers for the isolated positive lane; the nonisolated control
retains Worker but has no SharedArrayBuffer. Preserve the distinction between
ambient declarations, runtime availability and permission. The 24 root/profile
admission controls (nineteen admitted/five rejected) are bounded static closure
checks; complete linker/package/dynamic dispatch and ServiceWorker remain gates.
