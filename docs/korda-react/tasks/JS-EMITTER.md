# JS-EMITTER — isolated mature JS/declaration printer and maps

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Canonical declarations are Design `public-contracts-core.md` and
`public-contracts-backend.md`, compiled in the single provider-free
`Korda.JavaScript.Contracts` assembly. The algorithm documents explain invariants;
the canonical units supply the complete signatures. Foundation seeds each complete
file once and transfers it to the one declared owner; consumers never duplicate
or edit another owner's shared records.

Implement JS-C04 v0.2.0 candidate's `korda.emit/1` adapter from Korda-Design
`a9d8b5e572d78fb5df2ace01a4fcee9e4c02145a`, `docs/korda-react/compiler-backend.md` sections 3–4/8.
Consume JS-C03/06/12/13/15. Direct JS plus declarations is fixed; the printer
does not bind C#, infer managed runtime behavior or become a TS semantic frontend.

Start and acceptance dependency: **JS-FOUNDATION**. Foundation seeds the wire
records/interfaces/project files in final-owner directories and transfers them.
Accept this task with frozen, provenance-labeled wire AST fixtures and the real
provider. It does not depend on JS-JS-AST; that task later consumes the real
emitter, avoiding a circular acceptance dependency.

## Exclusive files and versions

| Owned path | Implementation |
|---|---|
| `src/JavaScript/Korda.JavaScript.Contracts/Backend/BackendContracts.cs` | Sole post-Foundation owner of emitter/linker/cache declaration unit; linker/incremental workers are consumers/reviewers |
| `packages/javascript/emitter/package.json` and package-local lock | Exact dependency versions and scripts; shared workspace lock remains with JS-INTEGRATION |
| `packages/javascript/emitter/src/index.mjs`, `protocol.mjs` | Framed worker, handshake, batch dispatch and diagnostics |
| `src/hydrate.mjs`, `validate-ast.mjs` | Wire nodes/literals/locations → validated Babel nodes |
| `src/print.mjs`, `module-formats.mjs`, `maps.mjs` | JS/declaration generation, optional transforms and source maps |
| `src/JavaScript/Korda.JavaScript.Emitter/EmitterClient.cs`, `FramedTransport.cs`, `WorkerPool.cs`, `EmitterDiagnostics.cs` | C# transport, worker lifetime, cancellation and result validation |
| `tests/JavaScript/Emitter/`, `packages/javascript/emitter/test/`, `tests/JavaScript/Conformance/Fixtures/emitter/` | Wire, syntax, execution, declaration and mapping fixtures |

Use Babel source release `v8.1.4`,
`fea299601299eac3eb60ec645617ce040b7ad3a7`, MIT. Actual npm pins are generator
8.1.4, types/parser 8.1.3; optional core/CommonJS/AMD 8.1.4 and UMD 8.1.2.
Do not assume all packages share the release number. Exact source symbols:

- `packages/babel-generator/src/index.ts`, `generate`.
- `packages/babel-generator/src/source-map.ts`, `SourceMap`, `mark`.
- `packages/babel-generator/src/node/parentheses.ts`, `BinaryLike` and precedence.
- `packages/babel-types/src/definitions/core.ts`, literal/operator validators.
- `packages/babel-plugin-transform-modules-{commonjs,amd,umd}/src/index.ts` and
  `packages/babel-helper-module-transforms/src/get-module-name.ts`.

Directly use these MIT packages; preserve notices in distribution. KV-07/09/10
are actual initial evidence: expression/map checks, six upstream exact-output
fixtures, strict TS6/TS7 consumers and twelve module-format assertions.

## Ordered implementation

1. Parse 4-byte little-endian length + UTF-8 JSON frames. Enforce declared 64 MiB
   default bound, exact request IDs and protocol/schema version. Stdout contains
   only framed responses; stderr is diagnostic. Reject malformed/truncated frames
   and reset the worker without publishing results.
2. Use canonical WorkerHello, EmissionRequest/EmissionResult, EmissionUnit and
   ArtifactContent. RequestId is a string; unit identity scopes local origins;
   artifact bytes are immutable. Handshake exposes roots/formats and exact installed
   versions. C# client validates them against the tool manifest before reuse.
   Spawn one persistent worker for a batch/project context, not per method.
3. Validate every wire node kind/operator/binding/location. Map to public Babel
   builders; there is no eval of input source strings and no provider AST object
   accepted as the wire contract. Reject TS-only nodes in JavaScript roots.
4. Hydrate BigInt from canonical decimal text. Preserve Float32/64 representation
   decisions made by JS-C05, including -0/NaN/infinity. An explicit raw-bit
   carrier/helper for a bit-observable NaN remains a call; the adapter cannot
   replace it with plain `NaN`. Use typed buffers only for the native-number
   literal representations already proven appropriate by lowering.
   Reconstruct exact UTF-16 units using the versioned canonical wire mapping,
   retaining unpaired surrogates for values/property keys. Validate identifier or
   module-name grammar separately; JSON UTF-8 encoding cannot replace code units.
   A Babel 8 BigInt node receives native bigint, not a Babel 7-style string.
5. Apply source origin file/line/column/name to nodes; embed only supplied original
   sources. Map synthesized nodes according to parent/unmapped policy. Generate
   v3 maps, range extensions disabled. No absolute worktree path leaks.
6. Generate ESM directly. For requested CommonJS/AMD/UMD, invoke the pinned module
   transform with `configFile:false`, `babelrc:false`, explicit importInterop and
   globals. `moduleId` is a plugin option in Babel 8. Do not enable loose or
   constant-reexport assumptions without an ABI proof.
7. Generate declaration roots using the same printer with JS-C06's explicit
   syntax model. Emit `.d.mts` for ESM and `.d.cts` for CommonJS as appropriate.
   Never derive public types from minified implementation text.
8. Return code/map/hash/diagnostics as a complete batch result. The C# publisher
   stages and atomically commits only successful batches. On timeout/cancel
   during a synchronous provider call, terminate worker, discard batch and start
   a fresh worker for later requests. A stale generation ID cannot publish.
9. Preserve input map composition for optional module transforms; a downstream
   bundler receives the original C# map. Test the worker under paths containing
   spaces and non-ASCII characters, and under arbitrary chunking of framed bytes.

## Acceptance fixture table

| Input | Expected result |
|---|---|
| `(2+3)*4`, `10-(7-2)`, `(-2)**2`, mixed nullish/logical syntax | Correct parentheses, reparses, expected execution; no accidental precedence rewrite |
| Int64 max BigInt, -0, NaN, infinity, quote/newline/astral/unpaired-surrogate strings | Exact values/code units after execution; no JSON precision loss |
| JS-C05 raw-bit NaN carrier/helper AST, including SV-09 negative NaN sign | Helper/bit payload preserved; no substitution with the host's default plain NaN |
| Invalid operator, unknown node, TS node in JS program | KJSBE0002 at node path; no emitted module |
| Generic identity, Promise, BigInt, required/readonly/optional/callback declarations | TS6 and TS7 strict/exact-optional positives pass; five KV-09 negative cases must be rejected |
| Named import + mutable count + named/default function identity | ESM/CJS/AMD/UMD each preserve count update and identity; missing global mapping diagnosed |
| `Model.cs` throw source fixture through ESM and CJS transform | Node mapped stack at the frozen original line/column; decoded mappings match exact source |
| Two EmissionUnits with equal local origin IDs, immutable returned artifact bytes | Each map uses its own module's sources; client mutation cannot alter a completed result |
| Six untouched upstream generator fixtures listed in KV-07 | Exact expected output and reparse; retain provenance/license |
| Interleaved partial frames, truncated length, wrong version, worker crash/cancel | Deterministic protocol error, discarded partial output, successful fresh-worker retry |
| Ambient `.babelrc` requesting unrelated transforms | No change, because ambient config is disabled |
| Ten repeated print requests under different absolute checkout roots | Byte-identical code and normalized maps; names/path policy stable |

Use an actual TS consumer with `@ts-expect-error`, not a textual declaration
snapshot as the only oracle. Use parser + execution for expressions, not a
printer reparse alone. Node stack checks and decoded mapping positions both run.

## Future commands and cost gates

```bash
npm --prefix packages/javascript/emitter ci
npm --prefix packages/javascript/emitter test
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Emitter/Korda.JavaScript.Emitter.Tests.csproj -c Release
node tests/JavaScript/Conformance/run.mjs --suite emitter --configuration Release --require-generated
```

The emitter suite's generated lane means produced by the real wire adapter;
it must not claim Roslyn compiled the hand-built AST. Full source-origin
compilation is accepted by integration/tooling.

Measure cold process start, warm batch hydration/printing/map generation and wire
bytes separately on 1/20/200-module fixtures. Exactly one worker startup occurs
for an unchanged warm session. Cap in-flight batches and release prior AST/output
buffers; memory must scale with bounded active batches rather than cumulative
watch-build count. Check 100 rebuilds for unbounded retained AST growth. Establish
same-runtime baselines and fail unexplained >15% warm-time/peak-memory regressions.
No Babel/TypeScript/compiler package is reachable in the emitted application
bundle. Printing does not add any application runtime helper by itself.

Return package pins/license notices, fixture provenance, exact commands and
provider-upgrade compatibility findings. Do not broaden a provider upgrade into
an unreviewed semantic IR schema change.
