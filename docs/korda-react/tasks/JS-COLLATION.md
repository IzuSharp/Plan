# JS-COLLATION — portable culture comparison, sort keys and search

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependency boundary

Implement Design round-three **0.4.0 candidate**, publication pin
`3340d73223d7f5fb84cf463fc0b0090be0bd8a59`, JS-C05/C14/C15 and B18, using the canonical declarations
in `public-contracts.md`. Read `bcl-implementation.md` section 20 and
`bcl-validation.md` BCL-R2-E18 before implementation. Linux is the build/oracle
host. The product algorithm runs as ordinary generated JavaScript with versioned
data; a native ICU process is a build-time data producer and research oracle.

Start dependency: **JS-FOUNDATION**. Final acceptance dependencies:
**JS-UNICODE, JS-NUMERICS, JS-LOCATIONS, JS-EXCEPTIONS, JS-JS-AST,
JS-VALIDATION**. JS-LOCATIONS reaches JS-FRONTEND and JS-STATIC-IL-IMPORT
transitively for actual generated C# tests. Source-free fixtures establish only
local protocol invariants. Begin against the frozen interfaces and controlled
data fixtures after Foundation; acceptance dependencies need not delay development.

There is no JS-TEXT dependency: this owner consumes the primitive UTF-16/value
boundary and uses a facade test double locally. JS-TIME-GLOBALIZATION consumes this
owner, JS-TEXT consumes that public culture facade, and JS-BCL/JS-INTEGRATION close
the actual combined managed String/CompareInfo paths. Foundation seeds declarations
in their final files and transfers ownership before parallel edits.
JS-INTEGRATION owns shared project registration and workspace lockfiles.

## Exclusive ownership

| Path | Responsibility |
| --- | --- |
| `packages/javascript/runtime/globalization/collation/` | Typed data, iterator, comparison, key and search kernels |
| `src/JavaScript/Korda.JavaScript.Library/Globalization/Collation/` | Selected managed ports, exact member contribution and Linux data generation |
| `tests/JavaScript/Collation/` | Kernel, pack-reader and generated managed tests |
| `tests/JavaScript/Conformance/Fixtures/collation/` | Same-data Linux oracle and bounded native-adapter fixtures |

No parent globalization wildcard is owned. JS-TIME-GLOBALIZATION owns CultureInfo,
CompareInfo/public facade policy and data availability; JS-UNICODE owns Unicode
properties and normalization; JS-TEXT owns managed String facade/identity. This
task owns the collation algorithms and pack format, not three duplicate registries.

## Source selection and bounded existing evidence

| Authority and license | Actual source/functions and use |
| --- | --- |
| ICU `release-76-1`, `8eca245c7484ac6cc179e3e5f7c1ea7680810f39`, Unicode-3.0 and listed notices | `icu4j/main/collate/src/main/java/com/ibm/icu/impl/coll/CollationDataReader.java::read`, `CollationIterator.java::appendCEsFromCE32`, `UTF16CollationIterator`, `FCDUTF16CollationIterator`, `CollationCompare::compareUpToQuaternary`, `CollationKeys::writeSortKeyUpToQuaternary`; corresponding ICU4C data, iterator and comparison source |
| ICU4N `v60.1.0-alpha.440`, `4862d1788a610266d25587c3f5ec1e74d6c14d02`, Apache-2.0 with applicable upstream ICU notices | Existing C# `CollationCompare`, `CollationSettings`, `Trie2`, `Trie2_32`, iterator/data-reader structure as a mechanical port starting point. Each selected body must be reconciled with the ICU76 semantic source and data schema. Do not reuse its old bundled data as Unicode16. |
| Runtime `v11.0.0`, `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT | `src/native/libs/System.Globalization.Native/pal_collation.c::CloneCollatorWithOptions`, `FillIgnoreKanaRules`, `FillIgnoreWidthRules`, `NeedsEscape`, width/kana mappings; managed `CompareInfo.Icu.cs` validation and public result policy |

E18 has an actual generated C# comparison kernel: 14,336 requests per emitted
variant, joined to native ICU76 and independent .NET CompareInfo results. Its
input is explicitly **predecoded collation elements**, not ordinary text. A
separate ordinary-JS format-v5/UTrie2 reader checks 1,115,138 entries against the
actual native root data: all 1,114,112 code points, two out-of-range values and
1,024 lead-surrogate code-unit lookups. These prove the comparison and data seams;
they do not certify the entire text-to-element iterator, all sort keys or search.
ICU4N's old package version is not represented as full ICU76 compatibility.

## Input, representation and output

Use canonical `SymbolReference` and C05 `RuntimeMemberImplementation`/type-policy
contributions, with full owning module, canonical signature, closed type arguments,
effects, source hash and managed call boundary. No foreign barrier is inserted
around the selected managed algorithm. Public validation order and exception
ParamName remain the Runtime facade's responsibility.

Internal pack identity contains provider/schema version, ICU/Unicode/CLDR versions,
root and tailoring hashes, culture identifier, supported option domain and license
map. Decode bytes with explicit endianness and checked bounds into immutable
index16/data32/CE32/CE64/context/reorder tables. CE64 uses the declared exact 64-bit
representation, not a Number that loses low bits. Iterator state contains original
UTF-16 offsets, normalized-segment bounds, direction, pending expansion/skipped
elements and buffered collation elements. Search results report original UTF-16
positions and match length, never offsets into a temporary normalized segment.

Comparison returns negative/zero/positive according to exact facade requirements;
sort keys have versioned bytes and compare consistently with the same collator.
String hashing consumes this policy's equality/key stream and the declared managed
hash seed. It does not promise a stable cross-process .NET hash integer. Preserve
raw UTF-16 code units until the selected algorithm consumes them.

## Ordered implementation

1. Build an offline Linux pack producer with the pinned ICU76 data. Export the
   full `ucadata.icu` root plus locale tailoring and option settings. A root
   `ucol_cloneBinary` result can contain only settings; it is not the full root
   trie. Record complete source/data/input hashes and required licenses. Use
   Runtime's exact option-clone logic to generate the selected six-bit 0x3f
   case/nonspace/symbol/kana/width/numeric combinations, sharing the common root.
   E18 includes NumericOrdering (0x20) on/off in native-produced elements; the
   portable numeric iterator still requires its independent source-port fixtures.
2. Port `CollationDataReader.read` format-v5 validation and selected `Trie2`
   deserialization/lookups. Validate header, byte order, value width, monotonically
   bounded segment offsets, index/data lengths and referenced ranges before
   publishing the immutable pack. Preserve the distinct surrogate code-point and
   lead-code-unit lookup paths. Root/tailoring version mismatches fail closed.
3. Port current `CollationIterator.appendCEsFromCE32` tag dispatch: simple and
   long weights, Latin/CE32/CE64 expansions, base fallback, prefixes,
   contractions including skipped/discontiguous marks, digit/numeric runs,
   U+0000, Hangul, lead-surrogate, offset and implicit weights. Preserve iterator
   rollback and longest applicable context. Builder-only CE32 encodings cannot
   silently pass into a runtime pack. Use exact typed CE buffers and source
   sentinel rules rather than native string comparison.
4. Integrate current UTF-16/FCD iterator segmentation with JS-UNICODE's exact
   canonical combining class/decomposition data. FCD is a collation iterator
   condition, not an unconditional whole-string NFC rewrite. Maintain original
   offsets across normalization and both iteration directions; numeric segments
   follow the upstream bounded encoding rather than Number parsing.
5. Use the selected source `compareUpToQuaternary` and `CollationSettings` masks/
   reorder functions. Preserve primary/secondary/case/tertiary/quaternary order,
   variable-weight shifting, French backwards secondary, case-level and script
   reordering. Runtime IgnoreWidth/IgnoreKana can require actual tailored rules;
   translating flags only into Intl strength is insufficient.
6. Port `CollationKeys.writeSortKeyUpToQuaternary` level buffers/compression and
   pinned StringSearch/CE processing and boundary algorithms. The keys/search
   implementation must use the same iterator/data/settings as comparison.
   Port the corresponding current ICU76 body where the older C# port differs.
   Preserve contractions, expansions, ignorable characters, grapheme boundaries,
   forward/backward matches and exact Runtime zero-length/ordinal fast paths.
7. Expose kernel contributions to JS-TIME-GLOBALIZATION's managed CompareInfo
   facade. Preloaded data is available synchronously; separately requested pack
   loading is explicit. A missing culture/option pack is a declared dependency,
   not a fallback to a random ambient locale or a hidden asynchronous fetch.
8. Add native Intl acceleration only for an exactly characterized provider/data/
   member/option subset that passes the same fixtures. Keep the portable path as
   the semantic implementation. No browser CLR, Wasm ICU or generic IL
   interpreter is required by this design.

## Exact admission, diagnostics and conformance

Every public overload joins B18's exact declaration/accessor index. Registering a
helper, reaching a source method and asserting every behavior of an overload are
different evidence states. Each mapping records the selected source body, ordered
validation, pack dependency, copy/ref behavior and actual test identifiers.

| Fixture | Required observation |
| --- | --- |
| Same ICU76 root code-point and lead-unit trie domains | All 1,115,138 E18 lookups match; malformed lengths/offsets/endianness are rejected |
| Seven E18 cultures × 64 options × 32 pairs | The real text iterator reaches comparison results already established by the three-way E18 core oracle |
| Contraction/expansion/prefix, combining marks and supplementary/lone-surrogate input | Correct CE sequence, source offsets, rollback and comparison; no accidental replacement during transport |
| IgnoreCase/NonSpace/Symbols/Width/Kana combinations, French secondary and script reorder | Same explicit Runtime/ICU76 policy; no option silently discarded |
| Numeric runs, long runs, leading zeros and non-ASCII digits | Source numeric ordering/segment bounds without precision loss |
| Compare versus sort-key byte order; forward/backward search and match length | Consistent same-version ordering and exact original UTF-16 offsets |
| Same managed strings through actual facade and a callback comparer | Correct equality/identity, result/exception timing and zero leaked EH activations |
| Unknown/mismatched pack; unsupported public option; corrupt table reference | Exact managed validation or structured missing-data diagnostic, never a plausible result |

Adapt ICU76 `CollationTest`/`CollationMiscTest` and Runtime CompareInfo.Compare,
GetSortKey, IndexOf/LastIndexOf/IsPrefix/IsSuffix data, retaining original test
method/input provenance. Existing E18's 14,336 requests are a seed, not all those
tests. Malformed provider data reports `KJSB3201`; unavailable exact culture/option
closure reports `KJSB3202`; inconsistent version/hash reports `KJSB3203` with the
full dependent member and pack path. Ordinary invalid API arguments remain managed
exceptions at the Runtime-defined point.

```sh
dotnet test tests/JavaScript/Collation/Collation.Tests.csproj --configuration Release
node tests/JavaScript/Conformance/run.mjs --suite collation --configuration Release --require-generated
```

Measure text units, produced/skipped CE count, comparison levels, temporary bytes,
root/tailoring/loaded-pack bytes and cold/warm cost. Sequential CE production is
bounded by consumed text plus expansions/context work; normalization and pathological
context input retain the selected source algorithm's measured bound. Do not claim
constant-time culture comparison. E18's root payload is 577,472 bytes before
packaging; do not import every culture into an invariant-only bundle. Cache entries
include all data/settings versions and use a declared memory policy. Regressions
are judged against the same data and algorithm workload, not a different Intl host.

## Handoff

Deliver source/data/license map, exact C05 contributions, generated positive and
negative evidence, pack format checks, cost profile and independently tested facade
integration. Public API coverage remains per member and option. The mature
iterator/key/search route is selected; branches not yet exercised by E18 remain
explicit product acceptance work, not proof that collation is unavailable in JS.


## Round-three research continuation

BCL-R3-E04 now executes actual portable UTF-16/FCD text-to-CE, numeric/context
iteration, complete sort-key generation and comparison bodies. The 81,145 generated
requests include 505 data initializations and 80,640 semantic observations; both
emitted variants agree with the source-port .NET oracle, and all 80,640 independently
agree with native ICU 76. CHECK_FCD selection and omitted tailoring unsafe-set
inheritance were corrected using failed controls. This replaces the earlier
comparison-only experiment's native CE input boundary. Public CompareInfo/SortKey/
CultureInfo facade mapping, reverse/search offsets and all option/data validation
remain separate acceptance work. Use Design `bcl-validation-round3.md` E04 and
`bcl-implementation-round3.md`; no family-wide completion is inferred.

BCL-R3-E05 extends the portable source closure to first/last culture search,
forward/reverse CE offsets and grapheme boundaries. Both emitted variants pass
71,645 requests. Independent native ICU/Unicode checks pass all 71,293 semantic
observations, including every one of the 1,093 Unicode 16 GraphemeBreakTest rows.
The nine-culture grid includes 39 nonnumeric option profiles and 50 text/pattern
pairs. Retain the unsigned-CE, backward all-ignorable/surrogate and shared conv.u8
failed controls, plus exact List interface-slot dependencies. This closes that
bounded algorithm experiment; public CompareInfo overload validation, provider
selection/caching and complete search-state facade behavior remain unaccepted.

BCL-R3-E08 now integrates 32 original public CompareInfo keys with the portable
algorithm closure. Its 5,606 requests per variant comprise 115 data initializations
and 5,491 semantic observations. The independent audit checks 2,196 literal results
from 517 original Runtime rows, 218 original invalid-argument assertions, six
profile names and 1,911 native-custom-break expectations. Thirty-two exact B18
rows now have registered/static/observed joins under the declared ten-culture,
57-option-pack profile.

Preserve two distinct search boundary modes. E05 executes default ICU usearch with
standard Unicode16 grapheme rules. Runtime's public facade supplies its own
BreakIteratorRuleNew as an external iterator: no CR×LF, a six-script Indic rule
with nonzero-CCC Extend/ZWJ, and no default-only midcluster match permission. The
original 12 CRLF public-overload failures pass after this source-backed adaptation.
All code-point membership in the three additional sets agrees with native ICU76,
and cross-script Indic/noninitial RI rules retain independent native checks.
The Runtime ASCII eligibility/table route also preserves the official long input;
its original Boolean table required a shared one-byte memory fix.

Public validation/profile-cache policy belongs to JS-TIME-GLOBALIZATION, while
this task owns the selected custom boundary/data/search mechanism. Prefix/suffix,
key/hash/span/Rune public entries, provider revisions, old-ICU fallback rules and
complete search-state behavior remain unaccepted. See Design E08 for exact counts,
source adaptation and failed-control consequences; do not rewrite E05's bounded
native-default evidence as full public Runtime equivalence.
