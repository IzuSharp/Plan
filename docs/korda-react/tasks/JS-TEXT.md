# JS-TEXT — preserve managed text, parsing and encoding semantics

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Canonical declaration source: Design `public-contracts.md` and its core/backend/ecosystem units.
Use the single `Korda.JavaScript.Contracts` assembly; do not duplicate earlier draft records.
Foundation seeds the specified interfaces in final owner files and hands them off before
parallel domain edits; JS-INTEGRATION owns shared registration and workspace lockfiles.

Implement JS-C05 candidate contracts version 0.4.0 from Design `636d5362d2fed9115bfdeaa26d9c61be4d21f23c`, target profile
B06/B18/B21 and runtime text/numeric boundary rules. This shard owns managed String identity/ordinal operations, StringBuilder,
interpolation handlers and numeric parse/format. JS-UNICODE owns scalar/Char/Rune
algorithms and Unicode tables; JS-ENCODING owns encoders/decoders; JS-MEMORY-SPANS owns
BinaryPrimitives exact public mappings and typed-buffer/endian operations.
JS-TIME-GLOBALIZATION owns culture data/casing/collation/calendar policy; this
task consumes its frozen data interfaces. JS-DECIMAL owns Decimal arithmetic and
exact value representation; shared formatting uses that contract.

Start after JS-FOUNDATION. Acceptance dependencies: JS-NUMERICS, JS-DECIMAL,
JS-LOCATIONS, JS-MEMORY-SPANS, JS-UNICODE, JS-TIME-GLOBALIZATION, JS-EXCEPTIONS, JS-JS-AST and JS-VALIDATION. Isolated work begins with
invariant culture data fixtures and the real frozen interfaces, avoiding copies
of shared type definitions.

## Ownership and mature source

| Owned path | Work |
| --- | --- |
| `packages/javascript/runtime/text/` | Managed String/StringBuilder and interpolation-handler support; consumes Unicode kernels |
| `packages/javascript/runtime/formatting/` | Numeric parse/format, NumberStyles and format-provider integration |
| `src/JavaScript/Korda.JavaScript.Lowering/Text/` | UTF-8 literal data and selected interpolation-handler calls |
| `tests/JavaScript/Text/`, `tests/JavaScript/Conformance/Fixtures/text/` | Text identity/format/handler oracle fixtures and facade member manifest |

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
3. Consume JS-UNICODE scalar/Char/Rune operations under the same pinned data
   identity. Encoding implementations and their exact member registry are owned
   by JS-ENCODING, which depends on this real managed String facade. Do not add a
   reverse TEXT-to-ENCODING acceptance edge; JS-BCL accepts their combined closure.
   This facade also owns exact String Normalize/IsNormalized entries over the
   JS-UNICODE normalization kernel. Follow Runtime Normalization.cs/Icu.cs:
   validate form before the ASCII shortcut, reject malformed UTF-16/U+FFFE under
   the selected noninvariant provider, preserve `strInput` versus `source` error
   parameter names, and return the original managed String for unchanged output.
   BCL-R2-E16 validates these routes; ambient native normalization is not a substitute
   for the fixed Unicode provider. No duplicate normalization table is owned here.
4. Implement NumberStyles-aware parsing with sign, whitespace, radix/group/decimal
   separators, exponent, rounding and overflow. Retain bounded significant digits
   plus sticky/overflow state, rather than parse an enormous BigInt then reject it.
5. Port correctly rounded formatting/round-trip paths and numeric format strings,
   consuming versioned culture data. Preserve float/decimal distinctions and
   signed-zero API behavior; don't use String(value) universally.
6. Lower interpolated-string handlers using the bound constructor/AppendLiteral/
   AppendFormatted calls and boolean short-circuit protocol. Expressions skipped
   by a handler must not run. Raw strings/constants come from Roslyn values.
7. Consume JS-MEMORY-SPANS BinaryPrimitives/arena layout operations; UTF-8 literal
   lowering uses exact source bytes and does not normalize string units. Binary
   and encoding assertions below are joint JS-BCL acceptance obligations, not
   algorithm ownership transferred back into this text module.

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
| Normalize/IsNormalized under pinned Unicode 16 with Unicode 17 host data | Portable-provider results match the selected server policy; no ambient-data substitution |
| Unchanged Normalize, invalid form on ASCII, malformed UTF-16 | Original managed identity; form validation first; exact parameter name and exception category |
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


## Round-three research continuation

BCL-R3-E01 adds generated differential evidence for exact static
String.Equals(String,String,StringComparison) in Ordinal/OrdinalIgnoreCase modes
and Int32.Parse(String) under a declared invariant NumberFormatInfo profile:
1,561 inputs per emitted variant, zero differences. The leaf uses Unicode 16 simple
uppercase with Runtime's ordinal exceptions and source-defined Integer grammar,
including format/overflow precedence and trailing NUL. Culture comparisons and
arbitrary current-culture parsing require their provider closure; the compiler must
reject an unbound comparison mode rather than discard it. This is bounded research
in Design `bcl-validation-round3.md`, not acceptance of every text overload.

BCL-R3-E11 adds five exact String entries reached by real Regex evaluator
dependencies: ToUpper/ToLower and their invariant variants, plus Format(String,Object)
with String/null argument. Generated source retains TextInfo's unchanged ASCII
identity policy, Runtime's invariant simple-codepoint casing and UTF-16 behavior;
the Unicode 16 maps independently agree with ICU 76 for all codepoints in both
directions. The format route compiles the original ValueStringBuilder grammar,
brace/alignment checks and output loop. Its provider is null and general
ICustomFormatter/IFormattable/ISpanFormattable, numeric/date and other overloads
remain open. E11 supplies 5,866 generated mapping, 64 casing-boundary and 155
format-boundary requests within its completed combined publication. These are
five additional member rows, not closure of the B06 type or culture/formatting
surface. Read the exact scopes and source adaptations in the round-three Design
implementation/validation companions.

BCL-R3-E12 adds the exact String.ToCharArray() dependency from original Runtime
String.cs, with managed UTF-16 copy stores replacing Buffer.Memmove. Eight explicit
null/empty/freshness/alias/lone-surrogate controls and the original Encoder test
callers pass in both generated variants. Empty storage sharing and fresh nonempty
arrays are observed separately from character equality; the range overload is
not inferred from this no-argument signature.

BCL-R3-E16 closes finite text dependencies exposed by the original Dictionary test
bodies on an independently reviewed private composition. Char.ToString retains one
UTF-16 code unit through direct, boxed Object, generic and constrained routes; the
exact Object virtual slot is necessary. Its original IFormattable implementation
ignores format/provider. Seventeen code units through six paths give 102 actual
requests, including a provider that throws if queried. Preserve the Cyrillic test
failure and 51 virtual-routing failures that a direct leaf did not resolve.

The same publication executes 36 boxed Int32 formatting controls for null/empty
format and null provider under the explicit invariant profile, plus 22 exact
Int32.Parse(String) requests reusing E01's audited Integer grammar. Formatting
retains the original default decimal quotient/remainder algorithm with a bounded
owned buffer; general format strings and providers are outside this finite adapter.
Original duplicate-key formatting callbacks retain both their normal and throwing
behavior. These are scoped dependencies within E16's 434 requests, not complete
IFormattable/culture acceptance or a fresh shared-provider run. The Design E16 source,
signature and validation records identify the original bodies and exact boundaries.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Address ldstr, managed string identity, UTF-16 storage, indexing and text-dependent operations through common import/runtime mechanisms. The complete dependency frontier determines which BCL roots become applicable when those mechanisms are implemented. Preserve exact constants, nullability, identity and exception behavior across native and both emitted formats. Do not introduce a string-method whitelist, a JavaScript string substitution with different semantics or an optimistic text-family coverage count from successful metadata import. Existing text evidence is reused only under its exact mechanism and input authority.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Profile28 exact ordinal leaf and managed-string identity

Use one exact original static String.Equals(String,String)->Boolean platform
leaf with complete physical owner/MethodDef/signature/modifier and RuntimeAbi
checks. Original String.op_Equality stays a managed body. Instance/object/
StringComparison overloads and other operators are not implicitly mapped.
Compare ordinal UTF-16 content with null handling, preserving embedded NUL,
unpaired surrogates and canonical-distinct text. Do not normalize text or replace
content equality with managed-object identity.

The 12-case supplemental gate includes literal/null edge cases, distinct
runtime-created equal text and constructor order; counts remain separate from
broader string coverage. Exact exception Message projection preserves the explicit
nonnull managed-string carrier. Two default/null-message inputs remain actual
Runtime refusals. A rehashed control removing the ordinal leaf's RuntimeAbi edge
rejects independently. This bounded public observation route does not admit
String raw storage, string hashing or cultural comparison.
