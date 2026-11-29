# JS-DEBUG — Preserve C# source origins through maps and real debugger sessions

Status: `planned_candidate`; product implementation is **not authorized**.

Design: [IzuSharp/Korda-Design at 35a2f96fd5d0f567671989b9daf4d0eb426846ad](https://github.com/IzuSharp/Korda-Design/tree/35a2f96fd5d0f567671989b9daf4d0eb426846ad/docs/korda-react), contracts JS-C03, JS-C04, JS-C11, JS-C12, JS-C13 version 0.1.0.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Make original C# source locations and logical async/debug variables inspectable in actual Node/browser debugging without pretending JS has CLR stack/heap objects. Source exposure obeys the portability contract.

Kotlin `9180ce6a7a7d3627f88b424717583f28ddca052d`: SourceMap3Builder/SourceMapsInfo (KS-13). Babel `fea299601299eac3eb60ec645617ce040b7ad3a7`: SourceMap.mark and input/source content handling (BS-02). Vite `841132ea38d02036bf436375357779af51a68ce5`: map composition. KV-07 and FS-E04 actually verified Model.cs:4:40 maps; the browser probe hit a generated JS breakpoint, so original-C# breakpoint placement is a separate product gate.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-BUILD, JS-VITE, JS-ASYNC .
Develop map/sidecar fixtures immediately after Foundation. Final acceptance uses real compiled async/callback code, Vite map composition and actual Node/Chromium debug protocols. Do not modify semantic lowering merely to make a debugger display a guessed value.

| Files | Responsibility |
| --- | --- |
| `Debugging/{DebugSymbolModel,OriginProjection,SidecarWriter}.cs` | Versioned original names, locals/state fields and emitted ranges |
| `packages/javascript/debug/{maps,breakpoints,scopes,adapter}.mjs` | Existing inspector/CDP protocol integration and source selection |
| `Fixtures/debug/` | C# lambdas/async/throws/optimized scopes and protected sources |

## Concrete implementation

1. Consume actual C03 origins and C04 map outputs; retain synthesized markers instead of inventing source statements.
2. Associate module/runtime ABI with a debug sidecar of semantic locals, copies, state-machine fields and type descriptors. Optimized-away values are explicitly unavailable.
3. Compose mappings through the real bundler and normalize repository-relative paths. Never embed protected mixed/server sources by default.
4. Resolve original-source breakpoint requests into executable generated positions and report verified/unbound state. Handle one source statement mapping to multiple generated ranges.
5. Map thrown and logical async frames without claiming the native JS stack is a CLR stack. Avoid double-mapping an already composed trace.
6. Read locals through the declared representation only while the frame/state is valid; no eval is required for ordinary inspection. Do not fabricate a boxed C# object from a JS primitive when metadata is absent.

## Diagnostics and negative behavior

Implement KJSDEBUG0001/0002. Missing/invalid map or mismatched sidecar/runtime ABI reports unavailable debug information. Protected source exposure fails publication. An unbound breakpoint is not counted as a hit.

## Validation and expected results

Set breakpoints by original C# file/line in a normal method, branch, nested lambda, async continuation and generated callback; observe actual inspector pauses. Verify thrown stack location, captured variable identity and optimized-away status. Run debug and minified production maps, dynamic chunks, source path changes and two modules with equal basenames. Negative tests include malformed maps, stale sidecars and secret text in sourcesContent.

Future product acceptance command (not a command executed by this document PR):

```bash
node tests/JavaScript/Conformance/run.mjs --suite debug --configuration Release --require-generated
```

Debug sidecars/maps are excluded from ordinary production runtime unless requested. Measure map generation/composition size and time; avoid expanding one source record per AST character. Breakpoint resolution should index source segments rather than rescan every bundle on each request.

## Delivery and coordination

Deliver map/sidecar adapters and real debugger fixtures. JS-C04 remains the source-map writer authority; JS-SHARED owns exposure policy. IDE setup documentation must use normal C# language services and the actual installed debugger interface, not an assumed custom IDE.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.
