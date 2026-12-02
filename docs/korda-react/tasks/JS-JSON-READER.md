# JS-JSON-READER — Incremental UTF-8 JSON token and checkpoint algorithms

Design baseline: [e4ea4749cad8b36847435d432b54daa2abcc8aa0](https://github.com/IzuSharp/Korda-Design/tree/e4ea4749cad8b36847435d432b54daa2abcc8aa0/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.
Platform: Linux only, with Browser and Node capabilities tested separately.
Design revision: 0.4 candidate; the final immutable Design pin is the graph's
`design.commit`. Read [execution-protocol.md](../execution-protocol.md).

## Goal and frozen inputs

Implement JS-C10 IJsonTokenReader, JsonReaderState, JsonReaderCheckpoint and
JsonReaderOptions exactly. This task owns byte grammar, token conversion and
input leases. It never invokes a DTO constructor, getter, setter or callback.

Runtime v11.0.0 `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT:
`System.Text.Json/.../Reader/Utf8JsonReader.cs` ReadSingleSegment, ConsumeValue,
ConsumeNumber, ConsumePropertyName, ConsumeStringAndValidate, TrySkip;
`Utf8JsonReader.TryGet.cs` GetString/TryGetInt32/TryGetInt64/TryGetDouble;
`JsonReaderHelper.Unescaping.cs` transcoding and escaped scalar validation.
Port the scalar algorithms and keep the pinned test/member map. SIMD and segmented
fast paths are later optimizations under the same observable contract.

FS-R2-E04 verifies 72 inputs in five supply modes. E05 adapts official BasicSkipTest
and BasicTrySkipIncomplete and checks four owned checkpoint rules. These are
bounded algorithm evidence, not the full upstream reader suite.

## Dependencies and exclusive files

Start: JS-FOUNDATION. Final acceptance: JS-NUMERICS, JS-TEXT, JS-ENCODING,
JS-EXCEPTIONS, JS-JS-AST, JS-VALIDATION. The initial grammar work uses declared
scalar/string helpers; final acceptance uses their actual implementations.

Own `packages/javascript/codecs/reader/`,
`src/JavaScript/Korda.Contracts.Codecs/Reader/`, and
`tests/JavaScript/Conformance/Fixtures/json-reader/`. JS-WIRE-MODEL owns the single
WireContracts declaration unit. JS-WIRE-MATERIALIZATION owns DTO scheduling;
JS-CLIENT owns network buffers and response disposal.

| File group | Concrete responsibility |
| --- | --- |
| `reader/{grammar,tokens,number,string,comments}.mjs` | Scalar UTF-8 state machine and typed token access |
| `reader/{state,checkpoint,buffer}.mjs` | Container stack, offsets, immutable checkpoint and input revision |
| `Reader/{ReaderBindings,ReaderDiagnostics}.cs` | Exact managed helper declarations/member registration and diagnostics |
| `Fixtures/json-reader/` | Official-test adaptations, chunk campaigns and lifetime negatives |

## Algorithms and data transitions

1. Maintain global byte offset, line/byte-in-line, current block offset, previous
   token, root completion and explicit object/array phases. Read consumes a colon
   at the source-defined property-name transition. Return Token, NeedMoreData or
   EndOfInput; malformed final data never becomes NeedMoreData.
2. Save transient grammar/cursor state before a token. Incomplete non-final input
   restores it. Invalid final input retains the precise Runtime failure position,
   including a committed final number before a missing closing container.
3. Supply retains unconsumed token bytes and releases consumed storage. Increment
   the input revision. Define current RawValue lease invalidation at Supply; the
   caller copies or retains an owned value before crossing that boundary.
4. Read checks lexical string/control/escape structure. GetString separately
   checks escaped surrogate/scalar and strict UTF-8 conversion, producing the
   managed string identity specified by JS-TEXT. Do not eagerly decode an entire
   document before its first DTO effect. Native JSON.parse is permitted only as a
   verified single-string unescape helper with equivalent late-error behavior.
5. Scan JSON number grammar before invoking exact numeric conversions. Preserve
   raw numeric bytes and signed zero. Reject out-of-range Int32/Int64 correctly;
   Double uses the selected exact parsing algorithm, not an unchecked coercion.
6. SavePosition includes reader identity, revision, complete state/current token
   and final status. Restore rejects another reader or revision. TrySkipValue
   saves once, walks to the matching depth, restores on NeedMoreData and retains
   the selected final-error state. Final-only SkipValue rejects non-final input
   even when the complete object is buffered. Value copies have independent
   reader identities/cursors and retain the same immutable input lease; Supply
   invalidates this reader's checkpoints without overwriting live copies. Preserve
   the complete supplied block, current-block offsets and actual final flag.
   Neither operation allocates an intermediate object graph.
7. Apply comment, trailing-comma, multiple-root and depth options independently.
   Share scalar conversion helpers; do not couple these options to transport mode.

## Diagnostics and validation

Report typed JSON reader failures with byte locations; argument/lifetime misuse
is distinct from malformed JSON. Never report UTF-16 indices as UTF-8 positions.
An input-revision mismatch fails before reading stale memory.

Reproduce E04/E05, then adapt the pinned official tests for numbers, comments,
trailing commas, multi-segment input, UTF-8/transcoding and depth. Cover every split
position for small boundary tokens and randomized chunks for longer documents.
Compare token kind/start/end/depth/raw bytes, conversion results, exact numeric
bits, failure phase and error position with real Utf8JsonReader. Test no-new-data,
EOF after number, invalid final literal, invalid GetString after a valid Read,
restore/skip rollback and large-token memory retention separately.

Run actual generated C# consumers using the reader in both JS variants, plus the
independent algorithm differential. The former proves member integration; the
latter isolates grammar defects. Browser fixtures must use Uint8Array/TextEncoder
and admitted encoding helpers; no implicit Node Buffer dependency is allowed.

```bash
node tests/JavaScript/Conformance/run.mjs --suite json-reader --configuration Release --require-generated
```

Measure bytes scanned, copies and maximum reader-owned retained bytes. Linear
scanning with bounded consumed-buffer retention is the goal; large unfinished
tokens can require proportional storage. Do not claim constant memory from the
small-number buffer experiment.

## Delivery

Deliver the source-attributed port, helper registrations, exact member/test map
and differential corpus. No general JSON schema interpreter is bundled. Register
the suite through JS-INTEGRATION; use the shared runner and Contracts assembly.

## Fourth-round retained-reader native C10 and HTTP evidence

Design `full-stack-retained-http-read-round4.md` records this native input and its concrete generated obligations.
Original STJ's retained-reader observation requires a partial object's converter/setter effects before cancellation, then a distinct successful DTO under the same retained scope. The native transport's windows and observed Stream capacities do not define JSON token-reader input blocks. Preserve fill-capacity-or-EOF behavior, actual final-input state, unconsumed bytes, offsets and input leases through awaits. The native scalar converter observes a non-final Number token at BytesConsumed 10, TokenStartIndex 9 and depth 1 in these runs; these observations do not add new grammar coverage to historical E01. The byte bridge only copies ranges and supplies no generated reader. Keep the selected buffered/continuation modes explicit and require an actual generated reader/codec/transport join.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.
