# JS-CLIENT — Generate typed service clients and explicit HTTP transport lifecycles

Design baseline: [95ce19726f6d9f36a420a1d7cafdf4983ef64456](https://github.com/IzuSharp/Korda-Design/tree/95ce19726f6d9f36a420a1d7cafdf4983ef64456/docs/korda-react), candidate contracts 0.2.0.

Status: `planned_candidate`; product implementation is **not authorized**.

Design revision: 0.2 candidate; use the final immutable `design.commit` in the implementation graph and the complete public-contracts declaration units.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Generate normal C# implementations of declared service interfaces and run them with explicit Fetch/HttpClient transports. Local shared methods stay local; only declared generated service calls perform network requests.

Full-stack.md sections 2/6/7 own the request and HttpResponse contracts. NSwag `9fa77c87ad2653e8f29903b1c0bdecc96d3df165`: TypeScriptClientGenerator and Templates/Fetch.Client.liquid provide source-attributed transport patterns; Kiota `ba380a30ec1388a4f48111a7dff36a05d821de5e`: CreateUriSpace/CreateSourceModel/ApplyLanguageRefinementAsync show separate model/writer stages. Do not adopt their default numeric or optional-property mappings. FS-E02 actually passed 31 assertions in each server mode.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-WIRE-CODECS, JS-INTEROP, JS-ASYNC, JS-ITERATORS, JS-TASKS-CANCELLATION, JS-JSON-READER.
Use seeded request/response/codec interfaces and a deterministic fake transport to start. Final Task/Promise/cancellation behavior links real JS-ASYNC and JS-INTEROP. Endpoint/server ownership is JS-SERVER; client tests also use a minimal independent HTTP control to prevent both generated sides sharing one unnoticed defect.

| Files | Responsibility |
| --- | --- |
| `Korda.Client/{ApiException,CodecException,ClientOptions}.cs` | Client configuration/errors; consume request/response/transport declarations from shared C10 |
| `Korda.Client.Generator/{ClientWriter,RouteEncoder,ResponseSwitch}.cs` | Typed interface implementation and deterministic operation code |
| `Korda.Client/Transports/{FetchTransport,HttpClientTransport}.cs` | Explicit JS/.NET host implementations through approved bindings |
| `packages/javascript/client/{request,ndjson,binary,multipart}.mjs` | Thin host primitives only where native bindings require them |
| `Fixtures/client/` | Real generated clients, transport controls and lifecycle negatives |

## Concrete implementation

1. Emit one method per canonical operation with the original typed parameters/return and exact selected codec references. Freeze configuration per request.
2. Evaluate and encode path/query/header/body arguments once in source declaration order. Encode path segments individually; retain declared explode/null/list rules.
3. Reject a pre-cancelled token before network submission. Register AbortController cancellation through the real token/Task adapters, and release registrations in finally.
4. Await headers, select status/content-type descriptor and buffer a size-bounded ordinary JSON body. Synchronously materialize full input under the managed codec plan, decode success or declared typed problem, then dispose. JsonException maps to CodecException with its original cause on both targets; unrelated user constructor/accessor/callback exceptions propagate unchanged. Preserve cancellation, transport, HTTP and decode categories.
5. NDJSON frames raw bytes on newline with bounded incomplete-frame buffering, then synchronously materializes each complete frame through its UTF-8 cursor. Preserve split multibyte input and late string conversion errors without replacement decoding. Yield first item before producer completion; early iterator disposal cancels reader/request and releases resources. Do not silently select the distinct serializer continuation schedule merely because transport I/O is asynchronous.
6. Binary/multipart uses separate body plans and explicit stream ownership. Never automatically replay a consumed body; retries require a caller policy.
7. Define SSE/WebSocket extensions as distinct registered transport modes with event/connection/reconnect state; their tests cannot be satisfied by ordinary HTTP success.

## Diagnostics and negative behavior

Emit KJSWIRE diagnostics for invalid generation input. Runtime CodecException/ApiException/cancellation remain distinct. A timeout/abort must not return default(T), success with truncated data or a leaked body reader. Invalid routes and multipart names fail before sending. Unexpected content type cannot be treated as an empty DTO.

## Validation and expected results

Unit: URI escaping for slash/space/Unicode, nullable and empty query values, status selection and callback order. Integration: GET/POST exact invoice, 400 invalid token, declared 404, preabort, midflight abort observed by server, NDJSON first item/early disposal, split multibyte UTF-8, malformed/oversize line, binary and multipart. Run generated C# client on .NET and JS; compare with a direct Fetch control using identical codecs. Test SSE reconnect IDs and WebSocket close/abort separately before advertising those extension modes.

Include a DTO with an observable constructor/default/init/setter sequence and a
throwing accessor. Asynchronous network reads followed by buffered synchronous
decode must match the selected full-input .NET schedule. Verify byte/frame limits,
decode-failure disposal, original exception cause and the managed codec artifact
binding; no native import may replace that managed method implementation.

Freeze initial configurable C10 limits in options: 16 MiB ordinary JSON body,
1 MiB NDJSON frame and depth 64. Test explicit endpoint overrides and exact-limit/
one-over-limit input. Invalid UTF-8 inside a later string must not be replaced
while framing or rejected before the decoder's selected GetString phase.

Future product acceptance command (not a command executed by this document PR):

```bash
node tests/JavaScript/Conformance/run.mjs --suite client --configuration Release --require-generated
```

Use matched request/codec/cancel/disposal paths under C13. Measure encode/decode and transport overhead separately from network wait. Repeated success/error/abort/early-stream disposal must not retain per-call registrations or buffers; peak NDJSON memory is bounded by configured line/buffer limits, not total stream length.

## Round-two generated transport integration

JS-C10's request/response/IHttpTransport declarations live only in the shared
WireContracts unit; this task consumes them and owns concrete transports, client
options/error facades and generation. Task completion/cancellation services come
from JS-TASKS-CANCELLATION; async method/state-machine import comes from JS-ASYNC.

FS-R2-E06 now executes actual generated async C# against real pending Fetch body
reads and a fresh .NET HttpClient/DeserializeAsync control: 41 serializer cases
per variant. E07 independently checks six cancellation/status/broken-body/disposal
branches. Reconstruct these as explicit StreamingContinuation acceptance alongside
the existing BufferedSynchronous default; asynchronous transport alone must not
change selected serializer timing. Test original token identity, one registration,
one body-owner disposal, lock release and zero retained EH frames.

On cleanup, suppress only an identical recorded native failure or this controller's
own abort reason if canceling an already failed stream repeats it. An independent
disposal error remains observable and follows managed finally replacement. Do not
classify an AbortError name without checking the caller's actual token state.

## Delivery and coordination

Deliver generated C# client source, transports and fixtures. Core compiler/BCL/React directories are out of scope. JS-INTEGRATION combines this client with the separately generated ASP.NET adapter and the normal build pipeline.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.
