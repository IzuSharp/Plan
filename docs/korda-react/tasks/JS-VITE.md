# JS-VITE — Integrate emitted modules, source maps and actual React Fast Refresh

Design baseline: [e4ea4749cad8b36847435d432b54daa2abcc8aa0](https://github.com/IzuSharp/Korda-Design/tree/e4ea4749cad8b36847435d432b54daa2abcc8aa0/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.

Design revision: 0.4 candidate; use the final immutable `design.commit` in the implementation graph and the complete public-contracts declaration units.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Provide a normal Vite application/dev experience over the real C# build service, preserving source maps and React refresh identity. The plugin is an adapter to Vite and React, not a new bundler/renderer.

Vite 8.4.0 `841132ea38d02036bf436375357779af51a68ce5`: transformRequest pending timestamp, pluginContainer._getCombinedSourcemap and hmr.getSortedPluginsByHotUpdateHook (FS-S10). @vitejs/plugin-react6.3.0 source `0e95069a8f90489da74371c9ad35dfc619c1b72e`: actual refresh wrapper/export handling. FS-E04 verified maps, splitting, DCE, dev/production rendering and a state-preserving edit, but did not establish the complete C# SDK pipeline.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-BUILD, JS-REACT, JS-EMITTER, JS-REACT-LOWERING, JS-SOURCE-MAPS.
Use frozen module manifests/build-service messages to develop resolve/load/update behavior. Final acceptance consumes real generated C# React modules and actual Vite/React packages. JS-DEBUG owns debugger-local representation; this task must still preserve the complete map chain.

| Files | Responsibility |
| --- | --- |
| `vite/src/{plugin,resolve,load,hot-update,diagnostics}.ts` | Project virtual IDs, code+map loading, actual Vite hotUpdate and overlay |
| `vite/src/{refresh,service-client}.ts` | Official React refresh eligibility/registration and build-service protocol |
| `templates/javascript-app/` | Normal csproj/package/HTML/Vite files with locked dependencies |
| `Fixtures/vite/` | Real compiled app, lazy chunks, CSS and invalid-edit fixtures |

## Concrete implementation

1. Resolve only the plugin's canonical virtual module IDs; allow normal npm/CSS/assets to pass through Vite resolution.
2. Return code and input source map together from load. Correlate build generation with Vite environment/module graph; reject stale completions.
3. Use hotUpdate for the pinned Vite baseline and invalidate the reported affected module set. ABI-incompatible changes trigger an explicit full reload.
4. Ensure generated .mjs/virtual filenames actually enter the official React plugin transform. Verify refresh registration/signature output, not uppercase-name heuristics.
5. Preserve stable component handles and Hook signatures. Body-compatible edits can retain state; incompatible Hook/export changes remount according to React rules.
6. Surface original C# diagnostics in the overlay and preserve last complete output on failure. Clear the error only after a genuinely successful newer generation.
7. Build ordinary production assets with dynamic chunks, maps, base paths and asset manifest; no compiler/printer/runtime tooling enters the browser bundle.

## Diagnostics and negative behavior

Unknown module IDs, stale build responses, missing map chains, incompatible service protocol and failed C# edits produce actionable diagnostics. Do not swallow errors into empty modules, silently reload for every edit, or preserve state across a change React marks incompatible.

## Validation and expected results

Real Chromium dev and production preview: state update, event/ref/effect cleanup, dynamic import and CSS. Change a C# component label with state 2 and verify retained 2 plus a refresh registration in transformed output; change Hook order and verify expected reset. Invalid C# edit shows original source and no partial output. Decode final maps to C# throw location; assert unused sentinel removal and lazy chunk separation. Run base-path and two-project isolation cases.

Future product acceptance command (not a command executed by this document PR):

```bash
node tests/JavaScript/Conformance/run.mjs --suite vite --configuration Release --require-generated
```

Measure hot-update invalidation/work and end-to-end refresh time separately from compiler time. A leaf edit must not rebuild unrelated chunks unless semantic dependencies require it. Production dependency audit excludes Roslyn, TS Checker, Babel generator and the build-service client. Apply C13 bundle/resource gates.

## Round-two React and source-map boundary

Consume JS-REACT-LOWERING's proof-bearing native component/Hook projection and
JS-SOURCE-MAPS's explicit original/generated origins. An opaque runtime invoke
wrapper is not automatically eligible for React Compiler memoization: the observed
forced wrapper cached stale state. Admit optimization only when the compiler can
see the real Hook/dependency/effect shape; otherwise retain native React correctness
and an explicit non-memoized boundary. No second UI authoring API is introduced.

Verify the official React plugin/React Compiler sees the actual generated filename
and syntax. Compose maps without attributing generated control wrappers to the last
C# statement. Original-source debugger resolution belongs to JS-DEBUG, but this
plugin must preserve the map/content/provenance chain through every transform.

## Delivery and coordination

Deliver the plugin/template and real generated-app tests. No hosting deployment or public package release is authorized. Normal Vite CLI remains the user workflow; JS-INTEGRATION combines Code First and SSR profiles.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.

## Round-three actual MSBuild artifact and map integration

TG-R3-07 runs six real Vite 8.4 builds from ordinary/optimized output of three
MSBuild generations. Supply the owned source map from the load hook, preserve
source text and compose through bundling. Read the installed package version and
hash rather than hardcoding a report label. The resulting Chromium sessions pass
72 runtime requests, 30 source-breakpoint checks and 60 actual pauses with no
page errors or retained EH frames.

Consume JS-BUILD's committed generation manifest and snapshot token. The measured
TG-R3-08 stale/cancelled/crash publication controls establish the coordinator
contract; the Vite plugin must not read uncommitted staging output or independently
choose the newest directory. These map/bundle results complement the existing
React refresh evidence; they do not by themselves establish watcher coalescing
or every React Refresh boundary.

## Round-three installed package map loading

Implement Design toolchain section 9.5 in `vite/src/load.ts`, consuming the
JS-PACKAGES admitted JS-C04 artifact table. Let Vite resolve normal npm exports;
only load a resolved path belonging to that accepted table. Return verified code
and map together. Recheck immutable manifest, declaration/code/map hashes and
profile/variant uniqueness at build start, load and output. Relative components
must reject `.`, `..`, empty segments, backslashes, absolute paths and symlinks.
The independently retained `/./` input previously overwrote one physical lookup
entry; it now rejects while the original pinned package still has four artifacts.

TG-R3-09's default package path lost all C# origins. Its repaired actual Vite 8.4
build keeps 29 source entries, eight C# indexes and four unique exact C# texts.
Use an absolute reserved virtual source namespace during composition if the
bundler interprets custom URIs as relative; map back only the recorded identities
and chain other source transforms. Do not infer original text from a basename.
The final Browser entries were selected by Vite's real conditions. Nine negative
controls cover missing/changed/stale/duplicate/escaping/origin-invalid artifacts.
The post-alias-fix bundle and map are byte-identical to the browser-tested output.
JS-DEBUG separately owns cold attachment and the tested retained-breakpoint reload;
a composed source map alone does not prove an actual debugger hit.
