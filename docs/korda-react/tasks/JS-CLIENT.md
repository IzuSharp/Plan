# JS-CLIENT — Generate typed service clients and explicit HTTP transport lifecycles

Design baseline: [ff1d120571ac15e0e197b8bbbda0308d734e60e1](https://github.com/IzuSharp/Korda-Design/tree/ff1d120571ac15e0e197b8bbbda0308d734e60e1/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.

Design revision: 0.4 candidate; use the final immutable `design.commit` in the implementation graph and the complete public-contracts declaration units.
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

## Fourth-round serializer state and request retry

The native prerequisite in Design FS-R4-E01 keeps serializer effects separate from
request completion. A converter or OnDeserialized callback may already have run
when later EOF validation or stream cancellation prevents result delivery. A
fresh stream and uncancelled token do not reset a retained converter/options scope;
the next request can observe its accumulated state. Retry policy must name that
scope and application side-effect ownership, in addition to whether the request
body can be replayed.
Independent native controls additionally show that copying options and rebuilding
type metadata can still share the converter instance. Reusing an already cancelled
token stops the new operation before conversion. Do not treat either a fresh
stream or a copied options object as proof of an isolated application scope.

The original serializer leaves its supplied Stream undisposed; the enclosing
client/response owner performs its explicit cleanup. Preserve the default
BufferedSynchronous mode and the separately admitted StreamingContinuation
schedule. The 52-input native experiment uses an instrumented pending Stream,
not new HTTP/Fetch/browser or public-C03 execution. Its current-profile refusal
and product `planned_candidate` state remain explicit.

FS-R4-E02 adds output-side native prerequisites. A retained converter and
OnSerialized can finish before the first destination write succeeds; a smaller
buffer can commit a prefix before a later callback or enumeration failure. A
fresh output stream does not reset that converter. Request retry must therefore
track already committed bytes and application effects separately from whether
the encoder Task completed. A Stream FlushAsync observation is not proof of
remote delivery or application commitment.

The serializer may await an application-owned pending MoveNext even after its
write fails or the caller cancels. Cleanup can remain pending, and its independent
failure can replace the original error. The client cannot assume a token forcibly
settles arbitrary application enumeration. Preserve actual body-owner cleanup and
the selected encoder's state before deciding whether another request is safe.

The fixed provider's resumed-predicate counterexample returns Task success and
runs OnSerialized while producing invalid JSON and leaving the original iterator
undisposed. Treat that combination as an explicit unsupported provider capability;
a completed Task alone cannot certify a valid encoded body. A conservative guard
or snapshot adapter requires its own declared semantics and actual evidence.
The 21 native inputs/33 calls, independent terminal-state review and ten new
independent controls do not execute new HTTP/Fetch/browser or generated-C03 paths.
Keep E02's later Array-candidate importer refusal distinct from E01's historical
refusal and from any future compiler/serializer integration.

## Fourth-round explicit encoder policy and per-request scope

FS-R4-E03 supplies native execution evidence for two declared responses to the
started-property failure. RejectDrift adds a conservative rejection after an
observed selection change; Snapshot reuses the first property value/decision and
intentionally removes later getter/predicate effects. Choosing either changes
the encoder's contract and must be explicit. A selected enumerable reference is
not a deep snapshot of the request body, element values or converter state.

Bind the chosen encoder metadata and policy before the request can produce user
callbacks or encoded bytes. A missing or changed installation cannot silently
fall back to unmodified metadata. Validate the exact root and supported mode,
then atomically claim a fresh scope for each attempt. A failed second admission
must leave an active first request's scope intact. The native controls distinguish
safe reuse of options/converter with new scopes from invalid reuse of the same
active or closed scope. An ambient-scope policy must declare and enforce its
execution-context-flow precondition; the tested Native control under suppressed
flow remains valid and is not silently forced into that policy.

The fifty-call matrix and independent entry/metadata controls prove the bounded
native adapter behavior, including cleanup and selected overlap. They do not
establish HTTP delivery, arbitrary concurrent converter safety or generated-C03
execution. A policy failure can follow an already committed output prefix;
Snapshot does not make output transactional, and a fresh scope does not undo a
retained converter's effects. Keep these facts in retry/body-ownership decisions.
The corrected adapter has its own actual Array-candidate-2 producer refusal,
distinct from E01/E02, with no canonical publication or consumer execution.

## Fourth-round repeated-object encoding occurrences

FS-R4-E04 separates a request operation from each serialization occurrence of an
object inside it. The same child can appear at two request properties and select
different source values on those appearances. Reusing a receiver-wide cached
value or omission decision changes the encoded body. An explicit snapshot option
must identify each admitted occurrence and retain its own selection across awaits;
it must not silently become a whole-object or whole-request snapshot.

The finite native candidate binds metadata through a factory, creates occurrence
state at the actual before callback, removes it in finally around the after
callback, and clears unmatched state on operation failure. Retain exact callback/
cleanup errors and already committed output. A new retry scope clears selection
state, not the converter's previous application effects. A different-root nested
call restores its caller's operation; a new scope does not authorize re-entry of
an already active mutable root. The independent A-to-B-to-A counterexample
demonstrates that checking only the immediately current root is insufficient.
The corrected candidate checks every active parent before native effects and
releases only its own scope references. This is execution-context ancestry,
not general concurrent request-state safety.

Independent base replays before and after the ancestor repair each execute
21 groups/33 native calls and pass 1,337 assertions. Final effects/bytes/errors and
event sequences agree; eight intermediate snapshot records differ in each
comparison and remain retained. The same independent ten-control executable
runs fourteen entry attempts per revision: the repair reduces native calls from
nine to eight by rejecting the third A before source effects, while outer A and B
retain their correct bodies. The 63 before checks preserve the actual defect;
70 after checks verify the limited repair and the other declared entry/cleanup
controls. Three metadata assignment refusals and one invalid-mode Bind refusal
are additional actions, not entry attempts.

The original provider can still report a completed Task while producing malformed
JSON and repeating a child after callback; eventual iterator disposal does not
certify a valid body. Keep this distinct from the local receiver-cache defect and
from an admitted transport result. No HTTP, Fetch, browser or new C03 request
executes in this increment.

## Fourth-round retained-reader native C10 and HTTP evidence

Design `full-stack-retained-http-read-round4.md` records this native input and its concrete generated obligations.
The retained-read study compiles one real C10ClientInput.ReadAsync and reuses that exact PE in the native HTTP harness. It consumes the existing ValueTask<HttpResponse> SendAsync signature, typed async body enumeration and response DisposeAsync. This source explicitly chooses original STJ DeserializeAsync continuation and a byte-window bridge as a native composition reference. It does not alter this packet's default bounded-buffer ordinary JSON mode or silently substitute serializer continuation for asynchronous transport. Retry is a new caller-selected request with a fresh response/reader and the same retained JSON scope; a consumed request body is not replayed implicitly. Generated service extraction, client code, host binding and Fetch remain open acceptance obligations.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round pending-cleanup and finite source-control evidence

Design `full-stack-pending-cleanup-round4.md` and `runtime-returned-native-failures-round4.md` §12
record separate native and frozen-core admission evidence.

PC01–03 extend the native reference at the existing C10 ReadAsync call: cancellation can remain pending across inner byte-bridge cleanup and outer response cleanup, and later cleanup can replace the earlier exception. Each retry uses the retained converter/options/type-info scope and returns a distinct complete DTO. Keep ordinary service-client JSON bounded-buffer then synchronous materialization as already selected; the explicit native async reference does not change that default or count as a generated client/codec implementation.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.
