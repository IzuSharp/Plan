# JS-UNICODE — Unicode scalar algorithms and pinned data

Status: `planned_candidate`; `implementation_authorized: false`.

## Frozen outcome, source pin and dependency boundary

Implement Design round-three **0.4.0 candidate**, publication pin `1d75dda37f26ad5082eb89a9ba00c82c532feaf0`,
`docs/korda-react/public-contracts.md`, `public-contracts-core.md`,
`bcl-members.md`, `bcl-implementation.md` and `bcl-validation.md`, for **B06/B18/B21**.
Historical 0.1.0 remains at `35a2f96fd5d0f567671989b9daf4d0eb426846ad`; it is not a
license to duplicate superseded contract declarations. Linux is the host baseline.

Start dependency: **JS-FOUNDATION**. Final acceptance dependencies:
**JS-DECLARATIONS, JS-LOCATIONS, JS-NUMERICS, JS-EXCEPTIONS, JS-JS-AST, JS-VALIDATION**.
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
| `packages/javascript/runtime/unicode/` | Algorithm, owned typed state and data assets |
| `src/JavaScript/Korda.JavaScript.Library/Unicode/` | Exact member contribution and helper registration |
| `tests/JavaScript/Unicode/` | Generated C# oracle/negative/cost fixtures |
| `tests/JavaScript/Conformance/Fixtures/unicode/` | Generated C# oracle/negative/cost fixtures |

No wildcard parent runtime directory is owned. Parent facade tasks consume this
module's contribution without duplicating its algorithms or exact-member registry.
Shared IDs/records come only from `Korda.JavaScript.Contracts`; provider objects,
reflection handles and prototype case names never become public protocol fields.

## Mature-source and present research evidence

Source pin: **dotnet/runtime v11.0.0**,
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT, preserving upstream notices and any
separate data license. Paths: **CoreLib System/Text/Rune.cs; System/Text/Unicode/Utf8Utility*.cs; System/Globalization/CharUnicodeInfo.cs, CharUnicodeInfoData.cs; Tools/GenUnicodeProp and its input data**.
Source functions: **Rune.TryCreate/DecodeFromUtf8/DecodeFromUtf16/EncodeToUtf8; CharUnicodeInfo.GetCategoryCasingTableOffsetNoBoundsChecks/GetNumericValue; UnicodeUtility scalar/range predicates**.

Research status: BCL-R2-E08 exercises Rune scalar and UTF8 maximal-subpart algorithms through 560 generated requests. E10/E11 additionally compile the full pinned category lookup and Regex-specific case-equivalence/property data used by the tested Regex patterns. E16 separately validates the normalization kernel with 399,300 official Unicode 16 relations and four exact String facade routes with 80,100 real compiled C# requests per emitted variant. These are bounded member/algorithm observations, not all public Char/Rune categories, general casing or normalization span acceptance.

Normalization source: unorm 1.6.0 `lib/unorm.js`, commit
`26c36c3ce6cd66d3c5bf7867736cb1f2b49fe6b1`, MIT selected from its dual offer;
`UCharIterator`, recursive decomposition, canonical-class ordering, composition and
Hangul arithmetic. Regenerate its historical data from Unicode 16.0.0
`UnicodeData.txt`/`DerivedNormalizationProps.txt` at unicodetools commit
`013a5971c6dd7b2129a4048a58a0db38d289f2dd`, Unicode License V3. Retain the proven
exclusive Hangul endpoint fix and remove the historical code-point bypass. Design
`bcl-implementation.md` section 18 records the exact adaptation and source map.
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

Owned internal state: **Rune is a validated scalar integer; Char remains a UTF-16 code unit. Decode result is status/scalar/consumed units. Data pack carries exact upstream revision, Unicode version, input hashes/license, category/case/numeric/grapheme and normalization tables and schema. Normalization records decomposition, canonical class, compatibility, full composition exclusions and composition mapping. Culture-specific policy belongs to JS-TIME-GLOBALIZATION.**

Type-policy copy/default operations are semantic, not JSON cloning. Ref/out accesses
use managed locations. Runtime results include exact values, managed exceptions and
observable post-failure state. Helper registration cannot rewrite a signature's meaning
based on the requested fixture. Generic dictionaries and runtime descriptors remain
available even if a specialization erases some proven unnecessary work.

## Ordered algorithm implementation

1. Port scalar validity and UTF-8/UTF-16 decode/encode exactly. Invalid sequences return U+FFFD plus the exact maximal-subpart consumption; TryCreate failure writes default Rune 0.
2. Preserve UTF-16 units through compiler literal transport, IR, strings and data assets, including isolated surrogates. A JSON serializer cannot normalize source data as a convenience.
3. Reproduce the pinned Unicode data-generation inputs and table layout (11:5:4 lookup where selected). Record actual data version from source inputs; do not substitute Node/browser Unicode version silently.
4. Port category, numeric value, whitespace, case mapping and scalar/rune enumeration against those tables. UTF-16 Char APIs and scalar Rune APIs have different supplementary-plane behavior.
5. Expose scalar/table functions without dependency on the higher managed String facade. String/Encoding/Regex/Globalization wrappers consume the same data pack; no duplicate case/category tables with drifting versions. Regex-specific equivalence sets and property-block data remain distinct typed datasets in that pack; they cannot substitute for String casing or normalization algorithms.
6. Adapt official scalar boundaries and all table ranges, including unmapped/default pages. Test generated managed calls and isolated full-data invariants separately; version changes require fixture/cache invalidation and license review.
7. Implement C/D/KC/KD by the selected decomposition/order/composition algorithms. Equal combining classes preserve order; blocking and full composition exclusions are mandatory. Expose a code-unit-preserving kernel to JS-TEXT, which owns the exact String facade entries and managed identity/error timing. Do not create a second String registry here. Span APIs additionally preserve Runtime overlap, destination-shortage and partial-write rules before their separate admission.
8. Include normalization algorithm/data version and malformed-input/invariant policy in semantic cache/provider identity. The actual E16 Linux ICU 76.1/Unicode 16 versus Node ICU 78.3/Unicode 17 probe has 138 differences in 140 requests. Ambient native `normalize` is not an exact default backend; an acceleration needs evidence for the declared provider domain. Code First endpoints must satisfy the same chosen data contract.

## Per-overload admission and diagnostics

Join the exact BCL member ledger by full assembly/load scope/canonical signature,
including accessors and explicit interface implementations. For each admitted overload
record input layout, source function, selected branch, validation order, helper/body
closure, copy/identity requirements, data/host policy and actual conformance IDs.
A registered but uncalled helper is not observed invocation; an observed call is not
complete branch/assertion coverage. Source-derived generic bodies can implement many
overloads, but every public mapping remains exact and auditable.

Malformed module-local type/member references or incompatible runtime ABI are rejected
before execution (`KJSB2701`). A missing exact overload or dependency reports the member
and dependency path (`KJSB2702`); no `any`, stub result, native coercion or broad catch
is inserted. An unprovided required data/host policy reports its explicit requirement
(`KJSB2703`). Ordinary invalid managed API arguments raise the source-defined managed
exception; they are not compiler diagnostics and must retain timing/ParamName/identity.

## Positive, negative and integration fixtures

| Input/operation | Required observation |
|---|---|
| Rune.TryCreate -1, surrogate interval, 0x10FFFF, 0x110000 | Correct bool and default/out value; no surrogate accepted as Rune. |
| E2 82 final buffer versus incremental prefix | NeedMoreData consumes 2; final fallback supplied by Encoding emits one replacement. |
| ED A0 80 / F4 90 80 80 / overlong sequences | Invalid maximal subparts and counts match Runtime; no overlong acceptance. |
| C# literal with lone UTF-16 surrogate | Exact ushort transported to generated string; no U+FFFD before an explicit encoding operation. |
| Category/case at data-page and supplementary boundaries | Matches pinned data; different host Unicode cannot change result. |
| Every official Unicode 16 normalization relation, all four forms | Exact expected scalar sequence; full composition exclusions and stable canonical ordering. |
| U+D7A4 and version-17-only combining/decomposition entries | Hangul endpoint stays unchanged; results follow the declared Unicode 16 data, not the current host's data. |
| Invalid form with ASCII; malformed surrogate; U+FFFE versus U+FFFF | JS-TEXT facade preserves form-check order, exact managed parameter name and provider-specific rejection rule. |
| Nonstarter runs and unchanged text | Stable equal-class order and exact output; facade returns the original managed String when unchanged. |

Official test adaptation anchors: **System.Runtime/tests/System.Runtime.Tests/System/Text/RuneTests.cs, RuneTests.TestData.cs; CharUnicodeInfo and Char tests; UTF8EncodingDecode literal/ASCII data used in E08**. Preserve test method and data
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
dotnet test tests/JavaScript/Unicode/Unicode.Tests.csproj --configuration Release
node tests/JavaScript/Conformance/run.mjs --suite unicode --configuration Release --require-generated
```

Cost contract: Scalar decode O(1) per scalar, traversal O(n); table lookup bounded constant time; shared compressed data asset loaded once per version. Count-only consumers avoid allocating per Rune.
The proven normalization reference uses O(n + sum of squared combining-sequence
lengths) work. Buffer-cursor/stable-class-bucket optimizations require the same full
relations and long-sequence tests; do not claim linear time for the existing splice/shift
implementation. Record normalization data/code bytes separately from generic runtime.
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

## Round-three public Rune continuation

BCL-R3-E12 binds exact Rune.DecodeFromUtf16(ReadOnlySpan<char>,out Rune,out int)
and TryEncodeToUtf8(Span<byte>,out int) to their selected original generated bodies.
Five hundred and fifty boundary requests compare literal UTF-16 status/value/consumed
results and independently encoded UTF-8 bytes, with destination capacities 0..4 and
unchanged canaries. The same publication exercises Rune(Int32), ReplacementChar,
TryCreate(Char/out Rune), TryCreate(Char,Char/out Rune) and exact Char surrogate
predicates through Encoder dependency closure. The original location-write failure
in the Rune constructor adapter is retained and fixed. These calls do not admit
all Rune classification/normalization or other scalar overloads; use Design's E12
source and exact-member joins for their bounded acceptance evidence.
