# JS-WIRE-CODECS — Generate exact typed JSON and binary wire codecs

Status: `planned_candidate`; product implementation is **not authorized**.

Design: [IzuSharp/Korda-Design at 35a2f96fd5d0f567671989b9daf4d0eb426846ad](https://github.com/IzuSharp/Korda-Design/tree/35a2f96fd5d0f567671989b9daf4d0eb426846ad/docs/korda-react), contracts JS-C03, JS-C04, JS-C05, JS-C10, JS-C13, JS-C14 version 0.1.0.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Convert WireContractBundle to typed managed codec plans/IR and .NET serializer configuration. Preserve numeric/date/presence, actual DTO construction, identity and failure timing, including effects that the chosen serializer performs before rejecting input.

Runtime v11.0.0 `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`: System.Text.Json ObjectDefaultConverter, ObjectWithParameterizedConstructorConverter, JsonPropertyInfoOfT.ReadJsonAndSetMember, ReadStackFrame, JsonConverterOfT.ReadCore and Utf8JsonReader.ReadSingleSegment/Consume*/GetString/CurrentState/Skip (FS-S12/13). Numeric/date algorithms retain their domain source manifests. FS-E01/02/06/08/09 are bounded evidence; the eight generated DTO decoders use explicit hand-modeled method bodies and do not establish the product compiler path.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-WIRE-MODEL, JS-NUMERICS, JS-DECIMAL, JS-TEXT, JS-TIME-GLOBALIZATION, JS-COLLECTIONS, JS-EMITTER, JS-DECLARATIONS, JS-LOCATIONS, JS-EXCEPTIONS, JS-JS-AST, JS-MODULE-LINK.
Codec plans can be developed from frozen wire fixtures. Final acceptance uses actual managed construction/value/EH/backend modules and numeric/text/date/collection representations, plus real module-link resolution for exact managed facade/body mappings. Number in a fake runtime cannot accept Int64/decimal parity, and hand-modeled constructors cannot accept C# DTO behavior. Schema/extraction ownership remains JS-WIRE-MODEL.

| Files | Responsibility |
| --- | --- |
| `Korda.Contracts.Codecs/{CodecPlan,ReadState,PlanBuilder,Validator}.cs` | Construction/occurrence/read-mode plans, recursive codecs and explicit helper dependencies |
| `CodeGeneration/{ManagedCodecModuleBuilder,CSharpContext,SchemaBridge}.cs` | Ordinary JS-C03 managed functions, exact facade/body binding, .NET context/config and optional schema |
| `packages/javascript/codecs/reader/{cursor,state,strings,numbers}.mjs` | Focused Utf8JsonReader scalar/state port over Uint8Array with exact marks and typed failures |
| `packages/javascript/codecs/{json-writer,scalar,date,binary,collections}.mjs` | Typed token writing and versioned scalar helpers |
| `Fixtures/wire-codecs/` | Cross-runtime positive/negative corpus, including exact bit policies |

## Concrete implementation

1. Select codec IDs by declared wire policy; keep decimal-text-v1 distinct from decimal-bits-v1 and DateTime ticks/kind distinct from JS Date.
2. Build managed materializer functions using JS-C03 Call/NewObject/location operations and exact MethodReference targets. Bind the generated typed codec facade to this semantic artifact before closure/lowering; it is not a native import. Constructors, setters/init accessors and callbacks execute ordinary managed bodies.
3. Parse wide integer strings to BigInt and validate declared widths. Decimal text checks scale/coefficient before parsing; bits codec validates reserved bits and exact GetBits words.
4. Generate JsonWireWriter numeric-token calls. Finite float/double preserve -0 through an Object.is test and trusted '-0' token; NaN/infinity need a selected explicit policy. Whole-object JSON.stringify cannot implement this guarantee.
5. Preserve DateTimeOffset offset/seven fractional digits, DateOnly calendar values, DateTime ticks/kind and byte[] base64/binary choices. Use maintained BCL helpers, not millisecond coercions.
6. Port the pinned reader's scalar state machine, keeping Read versus GetString/number conversion, exact raw numeric spans, UTF-8 byte positions, depth/options and complete Save/Restore/SkipValue state. No whole-object JSON.parse, eager document validation or production jsonc-parser dependency. Nested objects consume the cursor at their actual conversion point.
7. Lower EarlyObject and BufferedFactory schedules exactly as C10 section 6.2: retain duplicate occurrences, constructor defaults, deferred cursor replay, generated initializer order and the correct missing/duplicate checks. Keep nonempty decoded string identities fresh, empty canonical and absent members untouched. StreamingContinuation caches converted values and has a distinct plan/gate.
8. Emit ReadCore's ordinary managed catch/decorate/rethrow and trailing-input check through the shared exception passes. Freeze Metadata source-generation mode and the selected WriteCore getter/callback/disposable-cleanup scope too; other SerializeHandler modes have separate behavior versions and gates. Scalar readers have no managed callbacks and report typed failures. Do not introduce a foreign-call barrier or a second exception-search implementation in this generator.
9. Use safe data-property writes for extension maps; __proto__/constructor/prototype are data. Enforce cycle/depth/size policy without losing valid recursive schemas. Serialization invokes actual getters in selected order; it does not assume every DTO is a plain object.
10. Emit only reachable helpers and .NET source-generated context inputs. Keep schema interpretation build-time. Retain the source commit/symbol/license and adapted test inventory for each reader/serializer algorithm port.

## Diagnostics and negative behavior

Preserve ReadCore's JsonException/user-exception categories and identity rules inside materialization. The generated HTTP client maps JsonException to CodecException with the original cause and operation/path data on both targets. Reject number-token Int64, decimal overflow/excess scale, invalid dates/base64/enums, missing required/null mismatch, invalid float token and cyclic data without policy at their selected phases. Never silently round, truncate, replace with zero or reveal full payload/credentials.

## Validation and expected results

Repeat the ten-kind exact invoice on .NET/JS in both directions; add all numeric boundaries, negative zero, decimal raw-word mode, leap/calendar/offset limits and split UTF-8. The FS-E06 six-pair corpus must pass 12 bit comparisons; plain stringify remains a failing control. Include malicious-looking own keys, unknown-field policies, recursive depth, missing versus null and default false/zero/empty string. Generated code is real printer output linked to real helpers.

Migrate FS-E08's 42 construction/string/mode cases, four shortcut controls and
four EH comparisons to actual compiled DTO bodies. Add nested DTO errors and
callback/getter/record/struct behavior, including writer exceptions/cleanup in the
selected Metadata-mode entry. Migrate FS-E09's 16 reader inputs, then
adapt the exact upstream reader tests: number EOF/delimiters, late GetString
surrogate/UTF-8 failures, byte offsets, property-colon consumption, marks/skips,
trailing input after callbacks and chunked continuation. Test Populate,
references and polymorphism as explicit branches before advertising them.

Future product acceptance command (not a command executed by this document PR):

```bash
node tests/JavaScript/Conformance/run.mjs --suite wire-codecs --configuration Release --require-generated
```

Against a direct JS control with identical validation/zero/copy policy, measure small/large DTO encode/decode and allocations under C13 <=1.15 candidate latency gate. Assert no general schema interpreter or unused scalar helper in the bundle. Do not compare an exact decoder with unchecked JSON.parse alone.

## Delivery and coordination

Deliver codec plans, source generators, granular helpers and maintained exact corpus. Preserve the public protocol distinction between decimal numeric identity and raw zero-bit identity. JS-CLIENT owns response lifecycle; JS-SERVER owns endpoint registration.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.
