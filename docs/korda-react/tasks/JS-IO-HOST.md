# JS-IO-HOST — map managed I/O and host services explicitly

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C05 host facades for B19/B24/B25/B28/B30/B31/B33 from Design
`e4ea4749cad8b36847435d432b54daa2abcc8aa0`, declaration contracts 0.4.0. JS-C09 owns native browser/Node bindings;
this task owns .NET API behavior over those host services. JS-CLIENT/JS-SERVER own
Code First generation and transport interfaces, not these BCL implementations.

Start after JS-FOUNDATION with frozen host-stream/clock/cancel/crypto interfaces.
Acceptance requires JS-TEXT, JS-ENCODING, JS-NUMERICS, JS-LOCATIONS, JS-ASYNC,
JS-ITERATORS, JS-TIME-GLOBALIZATION, JS-DOM, JS-NODE and JS-VALIDATION.
Real browser/Node adapters are exercised
in this task and JS-BCL; unsupported host operations get exact capability errors.

## Ownership and source basis

| Owned path | Work |
| --- | --- |
| `packages/javascript/runtime/io/` | Stream/readers/writers/buffering and file facade adapters |
| `packages/javascript/runtime/http/` | HttpClient/handler/request/content/header/response behavior |
| `packages/javascript/runtime/host-services/` | Guid, Random/crypto, resources/environment/process/socket capability adapters and diagnostics |
| `src/JavaScript/Korda.JavaScript.Library/Host/` | Member-to-host capability maps and dependency closure |
| `tests/JavaScript/IoHost/`, `tests/JavaScript/Conformance/Fixtures/io-host/` | Native host + .NET facade tests, not just mocks |

Use Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`: CoreLib IO
Stream/MemoryStream/reader/writer, Guid/Random variants; System.Net.Http
HttpClient.SendAsync/CheckRequestBeforeSend/PrepareCancellationTokenSource/
ShouldBufferResponse and HttpContent implementations; corresponding Runtime
tests. DS-30 verifies synchronous request validation outside async Core. Browser
Fetch/Streams/Web Crypto and Node official APIs are the host authority; library
binding metadata does not change their CORS/header/process restrictions.

## Ordered implementation

1. Build Stream adapters around an owned byte-source/sink protocol with position,
   seek/read/write/flush/dispose capabilities. Preserve partial reads, zero-byte
   versus EOF, buffering and cancellation. MemoryStream is portable storage;
   nonseekable host streams reject seek precisely.
2. Layer readers/writers on JS-ENCODING encoders/decoders with incremental state,
   leave-open and disposal order. Async stream adapters preserve backpressure and
   early DisposeAsync; don't read an entire response to simulate every operation.
   JS-TEXT supplies managed string identity and text-facing APIs. JS-DOM/JS-NODE
   supply the actual C09 host adapters; component doubles permit parallel startup
   but cannot satisfy the final native-host acceptance rows.
3. Implement HttpClient's synchronous pre-send validation, async transport,
   cancellation/timeout ownership, completion options and optional buffering.
   Dispose response/content/transport resources on each failure path. Header/URI/
   credential behavior reflects the declared browser or Node transport.
4. Implement Guid field/byte/format semantics, including mixed-endian ToByteArray
   versus network-order representations. Guid.NewGuid and cryptographic RNG use
   real host cryptography; seeded Random uses the selected .NET algorithm/version,
   not Math.random. HashCode's process-local behavior is not a stable wire hash.
5. Map supported crypto algorithms/key formats to native crypto with tested
   padding/hash/import/export/error semantics; portable managed algorithms are
   separate fallbacks where needed. An unavailable algorithm is a symbol/host
   capability diagnostic, never a silent weaker algorithm.
6. Implement embedded resources/localization manifests and explicit host
   Environment/filesystem/process/socket access. Browser process creation or
   arbitrary DLL/PInvoke has no ordinary Web API; require an available declared
   adapter or report the exact requested operation.
7. Expose diagnostic/Stopwatch/stack-trace adapters honestly. WeakReference and
   finalization use host facilities only where their contract matches; a host
   lacking forced-GC access cannot fabricate GC.Collect completion or CLR heap
   counters. IDisposable remains deterministic. Record each such member boundary
   in the BCL manifest with source/platform proof and alternative adapter.

## Acceptance and resource gates

| Fixture | Required result |
| --- | --- |
| Stream yields short chunks, read zero bytes, end-of-stream and seek attempt | Correct count/state; nonseekable error; no dropped/repeated bytes |
| Reader splits UTF-8 character over chunks, cancellation then dispose | Correct decode state, token/error and one cleanup; no hanging reader |
| Invalid HttpRequestMessage passed to SendAsync | Synchronous argument/state error where .NET checks synchronously |
| HeadersRead versus ContentRead; canceled large response | Correct buffering/streaming and resource release; host cancellation mapped |
| Browser forbidden header/CORS failure versus Node request | Honest host-specific result/diagnostic; no fake universal HttpClient promise |
| Guid `00112233-4455-6677-8899-aabbccddeeff`.ToByteArray | `33221100554477668899AABBCCDDEEFF` under the default overload |
| Seeded Random and cryptographic RNG | Deterministic selected seeded sequence; crypto uses actual host entropy |
| Resource missing/culture fallback and file capability absent | Deterministic result/error and no undeclared network/file access |
| Forced-GC/native-process call on unsupported browser profile | Exact member/capability explanation; no successful no-op stub |

Future commands: `dotnet test tests/JavaScript/IoHost/IoHost.Tests.csproj -c Release
--disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs --suite
io-host --configuration Release --require-generated`, including a local test HTTP
server and actual browser/Node runs. No external service credentials are required.

Resource gates: streaming memory bounded by declared buffer/high-water marks,
correct backpressure, zero leaked listeners/timers/streams after cancellation and
early disposal. Crypto keys/resource handles have explicit ownership. Browser
bundles contain no Node-only imports. Record throughput/peak retained bytes and
review >15% same-semantics regressions; network latency is not compiler overhead.

## Result and review

Record exact symbol/host coverage, actual native-host tests, portable source ports
and proof for any host restriction. Do not call stub declarations implemented I/O.
The coordinator owns shared project files, graph and manifest schema.

## Fourth-round retained-reader native C10 and HTTP evidence

Design `full-stack-retained-http-read-round4.md` records this native input and its concrete generated obligations.
The native reference runs original HttpClient.SendAsync with ResponseHeadersRead against two real loopback TCP requests, then reads its actual ContentLengthReadStream. The token chain and response-reader identity are explicit; actual client pending tasks select cancellation, not a sleep or server write. The body cursor releases its window, while the response owns its HttpResponseMessage/request and content stream. Cleanup ordering and exact source-owned counters are checked; raw stream ownership is not duplicated in the enumerator. Preserve partial-read versus EOF distinctions and cancellation categories in a future admitted host implementation. This native HttpClient result is not generated Fetch/browser execution or evidence of framework-internal registration, pool or OS leak freedom.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round pending-cleanup and finite source-control evidence

Design `full-stack-pending-cleanup-round4.md` and `runtime-returned-native-failures-round4.md` §12
record separate native and frozen-core admission evidence.

Three fresh native processes issue six real loopback HTTP requests through unchanged original transport adapters and the fixed C10 PE. Each first call has two authored pending cleanup gates while the original enumerator, message/request/raw stream and response owners complete successfully in their recorded order. Distinguish the authored gate from the original owner's DisposeAsync and its one actual consumption. Retry owns distinct response resources. No generated Fetch/HttpClient facade, browser transport or hidden pool/OS-resource guarantee is accepted.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Keep portable managed algorithms separate from runtime-provided or host-dependent effects. Native/internal calls, process services, diagnostics, barriers and lifetime contracts require their actual runtime/host authority and applicable profile; static import never supplies those semantics. Bind source claims to the actual installed VM provenance, including a verified VMR-to-split-source correspondence where their commit namespaces differ. A source catalog, fallback certificate or native assembly snapshot does not prove a host operation executed. Group these gaps into mechanisms and keep unsupported roots explicitly blocked rather than substituting successful no-op stubs.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.
