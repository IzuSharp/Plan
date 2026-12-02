# JS-ENCODING — Stateful encoders, decoders and fallback buffers

Status: `planned_candidate`; `implementation_authorized: false`.

## Frozen outcome, source pin and dependency boundary

Implement Design round-three **0.4.0 candidate**, publication pin `e0d76d90fabbd4961c8601183e6d26c5714f2c35`,
`docs/korda-react/public-contracts.md`, `public-contracts-core.md`,
`bcl-members.md`, `bcl-implementation.md` and `bcl-validation.md`, for **B21**.
Historical 0.1.0 remains at `35a2f96fd5d0f567671989b9daf4d0eb426846ad`; it is not a
license to duplicate superseded contract declarations. Linux is the host baseline.

Start dependency: **JS-FOUNDATION**. Final acceptance dependencies:
**JS-DECLARATIONS, JS-LOCATIONS, JS-NUMERICS, JS-EXCEPTIONS, JS-JS-AST, JS-VALIDATION, JS-UNICODE, JS-TEXT**.
Use the actual frozen interfaces and contract fixtures immediately after Foundation;
full dependency implementations are acceptance gates, not reasons to serialize all work.
The generated-C# caller gate consumes JS-LOCATIONS → JS-FRONTEND →
JS-STATIC-IL-IMPORT transitively. Frozen source-free IR fixtures can establish
local protocol invariants, but cannot substitute for that real compiler chain.
Foundation seeds specified declarations in their final owner files, then transfers them.
It never edits those domain files concurrently afterward. JS-INTEGRATION owns shared
solution/workspace registration and lockfiles; this packet changes none of them.

## Exclusive product ownership

| Path | Responsibility |
|---|---|
| `packages/javascript/runtime/encoding/` | Algorithm, owned typed state and data assets |
| `src/JavaScript/Korda.JavaScript.Library/Encoding/` | Exact member contribution and helper registration |
| `tests/JavaScript/Encoding/` | Generated C# oracle/negative/cost fixtures |
| `tests/JavaScript/Conformance/Fixtures/encoding/` | Generated C# oracle/negative/cost fixtures |

No wildcard parent runtime directory is owned. Parent facade tasks consume this
module's contribution without duplicating its algorithms or exact-member registry.
Shared IDs/records come only from `Korda.JavaScript.Contracts`; provider objects,
reflection handles and prototype case names never become public protocol fields.

## Mature-source and present research evidence

Source pin: **dotnet/runtime v11.0.0**,
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT, preserving upstream notices and any
separate data license. Paths: **CoreLib System/Text/{Encoding,EncodingNLS,UTF8Encoding,UnicodeEncoding,UTF32Encoding,ASCIIEncoding,EncoderNLS,DecoderNLS,EncoderFallback,DecoderFallback}.cs**.
Source functions: **Encoding.GetBytes/GetString; UTF8Encoding.GetByteCount/GetCharCount/GetPreamble/GetMaxByteCount; DecoderNLS.DrainLeftoverDataForGetChars/Convert; EncoderNLS.Convert; fallback buffer InternalFallback**.

Research status: BCL-R2-E08: one-shot UTF-8, strict fallback index/units, BOM identity and maximum counts; 511 official decode data adaptations plus 49 targeted requests. At that round-two publication, stateful/custom fallback and other encodings were unverified; the E09/E12 continuation below supplies bounded stateful UTF-8 evidence.
That status is distinct from this future product task's acceptance. A fixed source
file or a passing fixture does not certify every overload/branch on its containing type.

## Input, representation and result contract

Input is an already-bound `SymbolReference` with its owning module, exact canonical
signature, explicit closed type/method arguments, checked/ref semantics and ordered
evaluated arguments. Use `IRuntimeHelperCatalog.Find(SymbolReference,
ImmutableArray<TypeId>, ImmutableArray<TypeId>)`; its resolver has an explicit owning
module for local IDs. Return `RuntimeMemberImplementation` and `RuntimeTypePolicy`
from the complete C05 declarations. Each implementation records source authority/path/
symbol, content hash, exact helper signature, effects, ABI version and dependencies.
The call boundary is **Managed**. Source callbacks run through exact managed slots;
BCL-private catches are real EH activations before callback invocation.

Owned internal state: **Encoding policy: code page, endian/BOM, replacement-or-exception/custom fallback, read-only/clone state. Encoder retains pending high surrogate and fallback cursor; decoder retains pending bytes and fallback cursor. Convert reports consumed input, written output and completed independently, with caller-owned typed destination slice.**

Type-policy copy/default operations are semantic, not JSON cloning. Ref/out accesses
use managed locations. Runtime results include exact values, managed exceptions and
observable post-failure state. Helper registration cannot rewrite a signature's meaning
based on the requested fixture. Generic dictionaries and runtime descriptors remain
available even if a specialization erases some proven unnecessary work.

## Ordered algorithm implementation

1. Port one-shot wrappers and scalar fast/slow fallback loops, preserving null/range parameter order and original index units. Use JS-UNICODE scalar kernels and JS-TEXT managed string creation/identity.
2. Implement stateful GetEncoder/GetDecoder with pending input, flush semantics and exact fallback state. Read-only singleton configuration, mutable clone and custom fallback objects use managed dispatch.
3. Port Convert partial-buffer behavior. Count-only calls must not consume pending state as a side effect; completed is not equivalent to input exhausted. Destination shortage, fallback recursion and callback exceptions preserve partial writes/indices.
4. Implement UTF-8/UTF-16/UTF-32/ASCII with endian/preamble policies and malformed input grouping. GetBytes never prepends a BOM implicitly; nonempty preamble arrays are fresh where required.
5. Port maximum count overflow checks and encoding equality/hash configuration behavior. Native TextEncoder/TextDecoder may specialize only exact option/overload combinations with proof; defaults are not assumed.
6. Register exact array/span/pointer overloads and typed-buffer lifetime requirements. A pointer overload can use a checked arena adapter; an unprovided arena is an exact capability diagnostic rather than an accidental JS RangeError.

## Per-overload admission and diagnostics

Join the exact BCL member ledger by full assembly/load scope/canonical signature,
including accessors and explicit interface implementations. For each admitted overload
record input layout, source function, selected branch, validation order, helper/body
closure, copy/identity requirements, data/host policy and actual conformance IDs.
A registered but uncalled helper is not observed invocation; an observed call is not
complete branch/assertion coverage. Source-derived generic bodies can implement many
overloads, but every public mapping remains exact and auditable.

Malformed module-local type/member references or incompatible runtime ABI are rejected
before execution (`KJSB2801`). A missing exact overload or dependency reports the member
and dependency path (`KJSB2802`); no `any`, stub result, native coercion or broad catch
is inserted. An unprovided required data/host policy reports its explicit requirement
(`KJSB2803`). Ordinary invalid managed API arguments raise the source-defined managed
exception; they are not compiler diagnostics and must retain timing/ParamName/identity.

## Positive, negative and integration fixtures

| Input/operation | Required observation |
|---|---|
| 511 official UTF8 decode data rows and slices | All returned UTF-16 code units agree with .NET. |
| Strict malformed UTF8 / isolated UTF16 surrogate | Managed fallback exception type, byte/char index and original units agree. |
| Split 4-byte sequence over several calls; flush false then true | No premature replacement, exact consumed/written/completed results. |
| Output destination stops inside fallback expansion | Correct partial writes and retained fallback cursor on next Convert. |
| Preamble mutation / negative and overflowing maximum count | Later preamble unaffected; exact parameter name/error; no native allocation attempt before validation. |

Official test adaptation anchors: **System.Runtime/tests/System.Text.Encoding.Tests/UTF8Encoding/{UTF8EncodingDecode,UTF8EncodingEncode,UTF8EncodingGetDecoder,UTF8EncodingGetEncoder,UTF8EncodingGetMaxByteCount}.cs; UnicodeEncoding/UTF32Encoding/ASCIIEncoding and fallback tests**. Preserve test method and data
provenance. Generate .NET oracle and ordinary/optimized JS from the same real C#
source. Assert return values, mutation/copy/identity, callback order, exception phase
and cleanup. Handwritten IR fixtures are allowed for malformed protocol verification,
with an explicit structural-fixture label; they do not satisfy source-to-JS acceptance.
The generated lane must have actual compiler/helper provenance and complete publication,
not stale files left by a failed previous compilation.

Expected IR has bound exact calls and typed locations/copies; after representation
lowering it has declared helper requirements and no unrecognized fallback. Expected JS
contains ordinary generated functions calling the managed helper/descriptor ABI, with
source maps and stable module identities. No browser CLR/Wasm or ordinary-code interpreter
is introduced. Domain interpreters such as Regex execution have their separately specified
purpose and are not a substitute for compiling ordinary C#.

## Validation commands and cost gates

```sh
dotnet test tests/JavaScript/Encoding/Encoding.Tests.csproj --configuration Release
node tests/JavaScript/Conformance/run.mjs --suite encoding --configuration Release --require-generated
```

Cost contract: O(input+output) conversion; O(1) pending state plus bounded fallback buffer; avoid full-output allocation for counts and unnecessary copies for caller-provided spans. Pin encoding/fallback/data policy in relevant cached helper artifacts.
Measure cold/warm construction, steady operations and failure paths on declared Linux
Node/browser versions. Publish operation counts, allocated bytes and data/module bytes;
avoid arbitrary millisecond thresholds without a recorded hardware baseline. Regression
gates compare the chosen algorithm's growth/complexity and the accepted measured baseline.

## Completion evidence and handoff

Deliver the exact implementation contribution, canonical protocol/asset hashes, upstream
port/license map, generated positive/negative reports, observed invocation records and
unresolved member list. Domain acceptance requires all its declared fixtures and zero
unexpected EH/suspension leaks; JS-BCL/parent facade/JS-INTEGRATION later verify combined
closure. Any remaining algorithm or host/data difference stays named with its alternative
route and next concrete experiment; implementation difficulty is not impossibility.

## Round-three research continuation

BCL-R3-E09 executes the actual public UTF-8 Encoding.GetDecoder and selected
Decoder array/count/convert/reset/fallback signatures through compiled Runtime
DecoderNLS, Encoding.Internal and fallback-buffer bodies. Both generated variants
pass 605 requests with zero residual EH frames. The corpus distinguishes 438
incremental destination/state sequences, two identity/property sequences, 28
compiled custom-fallback callback traces, 119 invalid-argument intersections and
18 invocations of 14 original Runtime test methods. The latter preserve 331
original-test assertions and two separately recorded completion-only Reset cases.

Thirty-four exact private bindings are statically referenced and actually invoked;
20 keys join 19 selected declaration rows, with the two Fallback accessors joined
to their shared property. Outside-selected fallback and exception dependencies
remain visible. Source pointer wrappers become real typed spans, the four-byte
carry becomes owned storage, and the Runtime scalar reference loops use the
versioned UTF-8 Rune primitive. These adaptations do not claim SIMD equivalence.

Use Design `bcl-validation-round3.md` E09 and `bcl-implementation-round3.md` for
the exact source/signature and assertion boundaries. Preserve negative fallback
indices, bytesUnknown, retry/no-progress behavior, count-without-consumption,
pending-buffer assignment rejection and original custom object identity. E12 below
adds selected Encoder routes; E13 then adds selected UTF-8/ASCII Span profiles.
UTF-16/UTF-32, public pointers and arbitrary custom Encoding closures remain
separate implementation obligations. This evidence does not
change the task's planned-candidate or implementation-authorization state.

BCL-R3-E12 executes the corresponding UTF-8 Encoder array Count/Bytes/Convert,
Reset and fallback properties through original EncoderNLS/Encoding.Internal,
UTF8Encoding scalar and fallback-buffer bodies. Both variants pass 1,126 requests:
379 incremental states, two fallback property sequences, two cross-Encoder
identity sequences, 48 compiled custom callback
traces, 119 invalid intersections, 550 public Rune boundaries, eight String-copy
controls and 18 calls to 15 original Runtime test methods. The latter execute 131
original assertion calls, recorded as 146 semantic type/value/ParamName checks.
All records agree field by field; no uncaught error messages are excluded.

Its 43 private-manifest keys and shared String.ToCharArray dependency are directly
referenced and invoked. Twenty-nine keys join 28 selected rows, with 22 new rows
after earlier-publication overlap. Source-derived count-only carry preservation,
negative fallback indices, supplementary fallback rewinding, incomplete flush and
post-failure state remain acceptance obligations. The initial actual failures
required a Rune constructor location-write fix, shared Span.Empty entry and exact
String copy dependency. Two additional original failing identity controls required
private Encoding strategy storage keyed by the public Encoding object; fresh
Encoders share default fallback but own distinct buffers. All failures were retained.
The E12 publication alone does not establish public Encoder spans/pointers or
other encoding profiles. These research results do
not change planned-candidate status or authorize product implementation.

BCL-R3-E13 composes the six original public Encoder/Decoder Span wrappers with
NLS state bodies and adds the original ASCII fast/fallback paths. Both variants
pass 1,122 requests with full-record equality and zero remaining frames: 704
Encoder/Decoder state sequences, four cross-Decoder identity sequences, 160
compiled custom callback traces, four stack-backed integrations, 232 adaptations
of 58 original ASCII data rows, 11 original test methods with 111 assertions, and
seven existing UTF-8 one-shot dependencies. The original data generators and
expected helpers plus independent strict-unit derivation check 243 returned
results in all three lanes. The first four cross-Decoder identity failures are
retained; caching private strategy state by public Encoding identity fixes them.

Preserve ASCII's single-character replacement fast path: it can count and emit
separately for each surrogate half, and a NUL replacement writes NUL. The original
mixed ASCII conversion test also retains buffered replacement output after input
has been consumed. The custom Encoder valid-pair callback now executes under ASCII.
Of 83 private-manifest keys, 58 have direct references and actual positive calls;
25 uninvoked registrations confer no credit. Forty-eight selected keys join 46
rows, contributing 15 B21 rows after prior-record overlap. Seven separate generated
controls explicitly reject still-unadmitted ASCII one-shot Encoding methods while
.NET succeeds; these are diagnostic evidence, outside the semantic-match count.
Use Design E13 for the source/profile boundaries. UTF-16/UTF-32, ASCII one-shot,
public pointers, arbitrary/custom or mutable/cloned Encoding configuration and
remaining fallback APIs still require source and generated evidence. Task status
and implementation authorization remain unchanged.
