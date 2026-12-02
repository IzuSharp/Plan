# JS-SOURCE-MAPS — Original C# origins and composable source maps

Design baseline: [349286d96ae679030752564401c1cdec32d37701](https://github.com/IzuSharp/Korda-Design/tree/349286d96ae679030752564401c1cdec32d37701/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.
Platform: Linux only. Design revision: 0.4 candidate; use the graph's final pin.
Read [execution-protocol.md](../execution-protocol.md).

## Goal and frozen inputs

Project module-qualified JS-C03 origins onto JS-C04 JavaScriptAst/emission ranges,
and produce accurate composable maps. Original C# and generated control code must
have distinct truthful origins. JS-DEBUG owns debugger UI/protocol/variable views;
JS-EMITTER owns printing and the sole BackendContracts declaration unit.

Use Kotlin `9180ce6a7a7d3627f88b424717583f28ddca052d`
SourceMap3Builder/SourceMapsInfo, Babel `fea299601299eac3eb60ec645617ce040b7ad3a7`
SourceMap.mark and its maintained mapping packages, and Vite
`841132ea38d02036bf436375357779af51a68ce5` map composition. Directly reuse maintained
map encoding/composition packages; implement C# origin and emission projection.
The round-two toolchain experiment maps two actual C# files through both compiler
variants, hits a real original-source Node breakpoint and checks an exception stack.

## Dependencies and exclusive files

Start: JS-FOUNDATION. Acceptance: JS-IR, JS-LOWERING, JS-EMITTER, JS-SHARED,
JS-VALIDATION. Begin from frozen typed origin/emission records; final maps consume
actual generated compiler output and exposure policy, not hand-labeled JS.

Own `Korda.JavaScript.Debugging/Maps/`, `packages/javascript/debug/maps/` and
`Fixtures/source-maps/`. All contract records remain in their existing single
declaration units; no provider AST or process-local path becomes a stable identity.
JS-JS-AST retains origin attachments under each EmissionUnit; this packet is the
single algorithm owner for resolving documents, source coordinates and generated
map regions. Its downstream join supplies those locations to the actual printer,
without making AST-builder acceptance depend back on this task.

| Files | Concrete responsibility |
| --- | --- |
| `Maps/{OriginProjector,DocumentRegistry,EmissionRanges}.cs` | Exact module/document/origin joins through lowering |
| `Maps/{SourceContentPolicy,GeneratedDocument,MapManifest}.cs` | Approved contents, synthetic controls and artifact identity |
| `debug/maps/{encode,compose,query}.mjs` | Versioned provider adaptation and indexed source/range queries |

## Concrete algorithm

1. Resolve an origin by module identity plus local origin ID. Keep source document
   identity/content/path/UTF-16 span separate. Two modules may both contain origin
   1 and files named Model.cs without collision.
2. Preserve origin sets through node replacement, inlining, generated methods,
   async state transitions and structured control-flow emission. Synthetic nodes
   explicitly identify their generated origin and any explanatory parent.
3. Pass exact source locations to the printer at executable output nodes. Missing
   location fields are not proof of an unmapped region: Babel can inherit a prior
   source position. Emit an explicit generated document or deliberate unmapped
   segment where appropriate, and verify the resulting segments after printing.
4. Store source text only when JS-SHARED admits it. Generated control text has its
   own content hash. Do not misattribute dispatch/wrapper/runtime frames to the last
   user's C# statement, and do not hide protected mixed files in sourcesContent.
5. Compose maps across Babel/React compiler/Vite transformations in order. Preserve
   file identity, names and useful columns. Validate bounds/encoding and reject
   a stale map/content/artifact combination before publication.
6. Provide indexed reverse queries from original position to candidate generated
   ranges. A debugger must intersect candidates with executable engine locations;
   nearest map segment alone may relocate a breakpoint onto generated control code.

## Validation and diagnostics

Reconstruct the two-file 17-instruction probe: original Beta.cs line 5 breakpoint
pauses with the actual parameter 2; result is 15; the negative path stack points
to Alpha.cs line 7; Module.invoke remains generated control. Both C# source
contents and generated content hashes match exactly in both variants.

Extend to same-basename modules, multiple generated locations per statement,
inline/lambda/callback/async bodies, missing/synthetic regions and protected source
files. Compose through the real production minifier and Vite. Assert map queries
and actual debugger observations separately. Invalid source coordinates, stale
content, malformed VLQ and forbidden source exposure fail with typed diagnostics;
an unbound or relocated breakpoint is never credited as a hit.

```bash
node tests/JavaScript/Conformance/run.mjs --suite source-maps --configuration Release --require-generated
```

Measure mapping generation/composition time and encoded bytes. Intern documents
and sparse ranges, not one record per character. Debug metadata can be excluded
from ordinary production output according to the explicit build/exposure policy.

## Delivery

Deliver origin projection, maintained map-provider adapter and source truth tests.
JS-DEBUG consumes the resulting maps and typed debug storage; JS-VITE composes
them. No C# expression evaluator or invented IDE is implied by this task.

## Round-three PE/PDB pairing and composed maps

TG-R3-07 validates thirteen actual PE/PDB generations and rejects wrong-generation,
wrong-module and truncated PDBs before map output. Match PE CodeView Guid/Stamp/Age
to the portable PDB identity. Decode embedded-source raw/Deflate format using the
pinned Roslyn algorithm, verify decompressed length and document hash, and retain
the actual generated source including valid BOM handling. Join origins by scoped
method identity plus IL offset; identical metadata tokens across assemblies are
not the same method.

Map origins onto the emitted AST before the printer. Vite's load hook must return
code and map together; six actual Vite 8.4 builds preserve all four C# source texts
and exclude ServerOnly.cs. An origin-only two-line edit keeps JS bytes unchanged
and changes maps. Generated-control frames retain their explicit origin class.
Use source provenance and installed bundler package identity in fresh admission;
a prior valid hash chain is historical evidence after its provider changes.

## Round-three package-qualified source identities

TG-R3-09 carries actual PDB source text through local npm packing, installed files
and a Vite production bundle. Bind source identity to ecosystem/package/version/
content, module and document hash; the prototype's shorter one-package URI is a
bounded fixture. Reject unqualified or changed C# source identity before output.
Use JS-C04/JS-C14 ownership and the Design toolchain 9.5 algorithm; no new public
package-map schema is needed.

A source URI may appear at multiple map source indexes. The two variants produce
eight C# indexes for four unique documents. Reverse mapping must visit all matching
indexes, then narrow by generated range and actual executable locations. A
first-index-only query silently loses a real variant. Preserve known source URIs
through an absolute virtual namespace and explicit inverse table where bundler
path handling otherwise rebases them. Verify source contents against accepted
PDB documents and generated-control origins separately. The four installed-package
browser checks/77 pauses are actual observations; late-attach behavior remains a
JS-DEBUG session policy, not a source-map equality assertion.
