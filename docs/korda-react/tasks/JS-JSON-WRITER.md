# JS-JSON-WRITER — Exact JSON scalar encoding and incremental token output

Design baseline: [95ce19726f6d9f36a420a1d7cafdf4983ef64456](https://github.com/IzuSharp/Korda-Design/tree/95ce19726f6d9f36a420a1d7cafdf4983ef64456/docs/korda-react), candidate contracts 0.2.0.

Status: `planned_candidate`; product implementation is **not authorized**.
Platform: Linux only; Browser and Node output adapters remain distinct.
Design revision: 0.2 candidate; use the graph's final immutable `design.commit`.
Read [execution-protocol.md](../execution-protocol.md).

## Goal and frozen inputs

Implement JS-C10 IJsonWireWriter and exact scalar token output. DTO getter,
predicate, callback and reference scheduling belongs to JS-WIRE-MATERIALIZATION;
this module writes the tokens it receives and manages destination storage.

Use Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce` (MIT):
`System.Text.Json/.../Writer/Utf8JsonWriter*.cs`, `JsonWriterHelper.Escaping.cs`;
Text.Encodings.Web `DefaultJavaScriptEncoder.EscaperImplementation` and
`OptimizedInboxTextEncoder.Encode/EncodeUtf8`; CoreLib/Utf8Formatter numeric
algorithms selected by JS-NUMERICS/JS-DECIMAL. Preserve source function/license and
adapted test identities, not a broad claim to reuse all of Utf8JsonWriter.

FS-R2-E09 verifies the Default/BasicLatin scalar path for 65,544 UTF-16 inputs.
FS-R2-E08 links its primitives to actual generated writers. These do not accept
custom encoder ranges, all number formats or asynchronous destination failures.

## Dependencies and exclusive files

Start: JS-FOUNDATION. Final acceptance: JS-NUMERICS, JS-DECIMAL, JS-TEXT,
JS-ENCODING, JS-UNICODE, JS-EXCEPTIONS, JS-ASYNC, JS-JS-AST, JS-VALIDATION.
Own `packages/javascript/codecs/writer/`,
`src/JavaScript/Korda.Contracts.Codecs/Writer/`, and
`tests/JavaScript/Conformance/Fixtures/json-writer/`.

| File group | Concrete responsibility |
| --- | --- |
| `writer/{tokens,state,destination}.mjs` | Object/array/property state, depth and buffer ownership |
| `writer/{escape-default,escape-configured,utf8}.mjs` | Selected encoder policies and UTF-16/UTF-8 scalar handling |
| `writer/{numbers,scalar-bindings}.mjs` | Exact numeric helper integration and typed scalar output |
| `Writer/{WriterBindings,WriterOptions,WriterDiagnostics}.cs` | Managed declaration/registration and validated configuration |

WireContracts remains solely owned by JS-WIRE-MODEL. Shared numeric/Unicode
algorithms remain with their domain owners; do not fork their implementations.

## Algorithms and representation

1. Validate object/array nesting, property-name/value alternation, root count and
   maximum depth. Track pending name and byte position independently from the
   serializer's managed JSON path. WriteNull is distinct from WriteString.
2. Decode managed strings by UTF-16 code unit/scalar. Default BasicLatin uses the
   pinned allowlist; quote, apostrophe, HTML-sensitive characters, plus and grave
   accent must follow the selected .NET encoder. Use its short escapes and
   uppercase hexadecimal policy. Valid supplementary scalars emit two surrogate
   escapes; invalid UTF-16 units use the source-defined replacement scalar.
3. Implement configured allowed ranges and the global encoder blocklist through
   pinned Unicode data. UnsafeRelaxedJsonEscaping is a separate selected policy,
   not an accidental optimization of the default path. UTF-8 input uses the
   source-defined strict/replacement behavior and pending scalar state.
4. Write integer tokens from exact widths. Long/ulong wire-as-string modes are
   codec decisions outside this primitive; a raw numeric Int64 writer still
   formats all bits exactly. Float/double shortest formatting, exponent rules,
   signed zero and non-finite policy use the selected numeric source algorithm.
   Decimal coefficient/scale and raw-bit wire codecs stay distinct.
5. Maintain destination ownership across partial writes/FlushAsync. A pending
   flush cannot overwrite leased bytes. Propagate cancellation and sink failures
   without pretending partial output is a complete document. The owner of the
   response/stream disposes it; the writer does not silently close caller storage.
6. Expose only typed, validated scalar/token operations. A trusted internal raw
   token path must have verified grammar and declared scalar provenance. Whole
   object JSON.stringify cannot replace managed serialization or exact tokens.

## Diagnostics and validation

Reject invalid state/depth, invalid options, malformed raw tokens and unsupported
selected encoder configuration explicitly. Numeric overflow and writer-state
errors remain distinguishable from user getter exceptions, which never originate
inside this primitive module.

Reproduce all E09 inputs and E08 generated consumers. Adapt pinned official
Utf8JsonWriter tests for default/custom encoder, property versus value escaping,
UTF-8 overloads, segmented destination, indentation/options and invalid state.
Include all single code units, boundary pairs, long strings cut inside surrogate
pairs, control/HTML-sensitive names and exact default/relaxed differences.
Compare emitted bytes and failure boundaries with .NET, including exact-limit
destination capacity and canceled/failing FlushAsync.

For numbers, compare .NET bytes on min/max/zero, subnormal/normal boundaries,
roundtrip-sensitive floats and decimal scale/zero representations; the relevant
scalar profile identifies any intentional wire-format difference. Run generated
C# callers with both JS variants and a Linux browser adapter as well as Node.

```bash
node tests/JavaScript/Conformance/run.mjs --suite json-writer --configuration Release --require-generated
```

Measure emitted bytes, copies and buffer retention. Optimize allowlist scanning
and block copies after correctness; no faster JSON control can omit required
escaping or exact numeric semantics when used for performance acceptance.

## Delivery

Deliver writer algorithms, typed registrations, source/test mapping and maintained
byte comparisons. JS-WIRE-CODECS selects format policies; JS-CLIENT owns transport
backpressure. Register through Integration without editing another task's files.

