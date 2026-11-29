# JS-TEXT — preserve managed text, parsing and encoding semantics

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C05 version 0.1.0 from Design `35a2f96fd5d0f567671989b9daf4d0eb426846ad`, target profile
B06/B18/B21 and runtime text/numeric boundary rules. This shard owns string/char/
rune/StringBuilder, encoders/decoders, numeric parse/format and BinaryPrimitives.
JS-TIME-GLOBALIZATION owns culture data/casing/collation/calendar policy; this
task consumes its frozen data interfaces. JS-DECIMAL owns Decimal arithmetic and
exact value representation; shared formatting uses that contract.

Start after JS-FOUNDATION. Acceptance dependencies: JS-NUMERICS, JS-DECIMAL,
JS-LOCATIONS, JS-TIME-GLOBALIZATION and JS-VALIDATION. Isolated work begins with
invariant culture data fixtures and the real frozen interfaces, avoiding copies
of shared type definitions.

## Ownership and mature source

| Owned path | Work |
| --- | --- |
| `packages/javascript/runtime/text/` | String/Char/Rune/StringBuilder and interpolation-handler support |
| `packages/javascript/runtime/encoding/` | UTF encoders/decoders, state/fallback and binary endian operations |
| `packages/javascript/runtime/formatting/` | Numeric parse/format, NumberStyles and format-provider integration |
| `src/JavaScript/Korda.JavaScript.Lowering/Text/` | UTF-8 literal data and selected interpolation-handler calls |
| `tests/JavaScript/Text/`, `tests/JavaScript/Conformance/Fixtures/text/` | Text/encoding/format oracle fixtures and member manifest |

Runtime pin `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`: CoreLib
String*.cs, Char.cs, Text/Rune.cs, StringBuilder.cs, UTF8Encoding.cs,
UnicodeEncoding.cs, UTF32Encoding.cs, Number.Parsing.cs, Number.Formatting.cs,
Common/src/System/Number.Parsing.Common.cs and the relevant System.Runtime,
System.Text.Encoding and System.Memory tests. DS-26 records actual UTF8 fallback
inspection. Preserve MIT notices for selected portable algorithms/tests; replace
pointer/intrinsic loops with typed-buffer operations, preserving boundary cases.

## Ordered implementation

1. Implement `ManagedString(text, identity)` with the frozen managed String
   descriptor; JS UTF-16 storage supplies text, not allocation identity. One
   runtime-realm intern pool owns literals and String.Empty. Intern(value) returns
   the existing entry or inserts the input value itself when absent; IsInterned
   returns null when absent. A nonempty char-array constructor allocates a fresh
   identity; an object cast does not create a new box. Concat empty fast paths
   preserve the selected operand's identity. Native imports wrap nonempty strings
   freshly and canonicalize empty; exports unwrap text under JS-C06. Primitive
   erasure requires a proven absence of identity/metadata observations and a
   correct escape strategy. Preserve managed null/bounds, Char code units,
   ordinal comparison/search and overload semantics. Rune enumeration decodes
   scalar values separately and handles invalid surrogate sequences as specified.
2. Implement StringBuilder chunk/capacity/append/insert/remove behavior without
   quadratic whole-string copying on each append. ToString creates the specified
   snapshot; mutable spans/ref APIs follow explicit buffer ownership.
3. Implement UTF-8/16/32 encoders and decoders with incremental state, BOM policy,
   malformed sequence handling and configured EncoderFallback/DecoderFallback.
   TextEncoder/TextDecoder are specialized only after the selected overload's
   behavior is proven equivalent; thrown JS errors need managed normalization.
4. Implement NumberStyles-aware parsing with sign, whitespace, radix/group/decimal
   separators, exponent, rounding and overflow. Retain bounded significant digits
   plus sticky/overflow state, rather than parse an enormous BigInt then reject it.
5. Port correctly rounded formatting/round-trip paths and numeric format strings,
   consuming versioned culture data. Preserve float/decimal distinctions and
   signed-zero API behavior; don't use String(value) universally.
6. Lower interpolated-string handlers using the bound constructor/AppendLiteral/
   AppendFormatted calls and boolean short-circuit protocol. Expressions skipped
   by a handler must not run. Raw strings/constants come from Roslyn values.
7. Implement BinaryPrimitives explicit endianness and exact 64/128-bit values,
   using DataView/typed buffers only where conversions and bounds match.

## Acceptance and cost gates

| Fixture | Required result |
| --- | --- |
| Literal, two equal nonempty string constructions, object cast, ReferenceEquals | Value equality true, distinct constructed identities, object cast retains original identity |
| Intern of guaranteed uninterned fresh text, then an equal second object | IsInterned initially null; first Intern returns input object; second returns first object |
| Empty construction/import; Concat(nonempty, Empty) | Canonical Empty; Concat returns the existing nonempty operand |
| UTF-16 surrogate pair plus isolated surrogate | String length/indexing are code-unit based; Rune path has its own correct decode result |
| UTF8Encoding(false,true) decodes overlong/truncated UTF-8 | DecoderFallbackException; replacement-mode overload yields the correct replacements |
| Incremental decoder splits one multibyte character across calls | One correct scalar after completion; flush handles incomplete state correctly |
| Int64/UInt64 extreme Parse/TryParse and invalid NumberStyles | Exact values/error or false, never rounded Number |
| Float R/G formatting, subnormal, negative zero; Decimal scale | Round-trip/representation contract matches the selected .NET oracle |
| StringBuilder repeated append then mutation after ToString | Prior string remains unchanged; append growth is amortized |
| Interpolation handler declines AppendFormatted | Traced expression is never evaluated |
| BinaryPrimitives mixed-endian 64-bit values | Bytes and round-trip exact; invalid slice length throws |

Future commands: `dotnet test tests/JavaScript/Text/Text.Tests.csproj -c Release
--disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs --suite text
--configuration Release --require-generated`. Adapt upstream tests by exact
method/data set and classify culture-dependent versus invariant expectations.
SV-09 provides ten passing model/oracle identity assertions, including the absent
Intern branch. Recreate these through the real generated library path; the manual
model alone does not accept this packet. Test separate module literals sharing
the same realm pool, native round trips, object/weak-reference observations and
metadata/boxing paths using the frozen type contracts.

Resource gates: linear scans and bounded decoder state; StringBuilder total append
work amortized linear in produced characters. Parse memory does not grow with
discarded overflow digits. Constant UTF-8 data is shared in the module and does
not allocate on every read unless C# requires a copy. Text-only code does not root
regex, all culture datasets or the entire numeric API. Use a 15% reviewed
regression budget per accepted same-semantics throughput/allocation fixture.
Interned entries are intentionally retained for the runtime realm's lifetime;
ordinary fresh strings are not globally interned. Cost accounting reports identity
objects when required and separately verifies proven primitive-erased paths.

## Result and review

Report exact symbol/overload coverage, port provenance and actual generated output.
No claim that native JS string/encoding APIs automatically supply the whole BCL.
Shared manifest schema, project and graph registration stay with the coordinator.
