# JS-TIME-GLOBALIZATION — implement tick time and versioned culture data

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Canonical declaration source: Design `public-contracts.md` and its core/backend/ecosystem units.
Use the single `Korda.JavaScript.Contracts` assembly; do not duplicate earlier draft records.
Foundation seeds the specified interfaces in final owner files and hands them off before
parallel domain edits; JS-INTEGRATION owns shared registration and workspace lockfiles.

Implement JS-C05 round-three declaration candidate version 0.4.0 from Design `d48d1b88375e2018b77c16e8fd896f5fe0670c5a`, B17/B18 and
DS-26/28/29. DateTime/Offset/Only/TimeSpan use managed tick/flag representations;
globalization uses portable algorithms plus pinned data. Intl is a tested adapter
or optimization, not a claim that all CultureInfo behavior matches a browser.

Start after JS-FOUNDATION with frozen string/format/clock interfaces and dataset
fixtures. Module acceptance dependencies: JS-NUMERICS, JS-DECLARATIONS,
JS-LOCATIONS, JS-UNICODE, JS-CALENDAR, JS-COLLATION, JS-EXCEPTIONS, JS-JS-AST and JS-VALIDATION. JS-TEXT consumes this shard's culture data; to avoid
a dependency cycle, isolated date/culture tests use the real interface with a
string/format test double. JS-BCL and JS-LANGUAGE-COVERAGE must subsequently
accept the public managed facade against actual JS-TEXT, not that test double.

## Ownership and exact source/data basis

| Owned path | Work |
| --- | --- |
| `packages/javascript/runtime/time/facade/` | Date/time public facade and parse/format integration |
| `packages/javascript/runtime/time/timezone/` | TZif/POSIX rules, offsets and ambiguous/invalid conversion |
| `packages/javascript/runtime/time/providers/` | TimeProvider wall/monotonic clocks and timer scheduling |
| `packages/javascript/runtime/globalization/facade/` | CultureInfo/TextInfo/CompareInfo public validation and kernel integration |
| `packages/javascript/runtime/globalization/culture/` | Versioned culture records, names and formatting/casing policy |
| `src/JavaScript/Korda.JavaScript.Library/Globalization/Facade/` | Exact public API/helper mapping |
| `src/JavaScript/Korda.JavaScript.Library/Globalization/Culture/` | Culture dataset manifest/generation and availability |
| `tests/JavaScript/TimeGlobalization/`, `tests/JavaScript/Conformance/Fixtures/time-globalization/` | Boundary/timezone/culture/data-version oracles |

Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`: DateTime.cs tick/kind
flags, DateTimeOffset/DateOnly/TimeOnly/TimeSpan and calendar algorithms;
TimeZoneInfo.Unix.cs TZif_ParseRaw/TZif_GenerateAdjustmentRules; CultureData.cs,
CultureData.Browser.cs and `src/mono/browser/runtime/globalization-locale.ts`.
The latter normalizes locales and uses Intl.DisplayNames; its Wasm-pointer
marshalling is replaced, and its scope is not inflated to full collation support.

Portable globalization basis: ICU `release-76-1`,
`8eca245c7484ac6cc179e3e5f7c1ea7680810f39`, collationcompare.cpp
compareUpToQuaternary, collationiterator.cpp CE expansion/contractions,
normalizer2impl.cpp decomposition/reordering, associated casing/trie/data readers
and intltest collation/normalization/culture tests. License is Unicode-3.0 plus
applicable listed notices, not MIT. The research oracle host reports ICU 76.1,
Unicode 16.0, CLDR 46, ICU timezone data 2024b; the OS timezone database separately
reports 2026c. Do not conflate those two timezone sources.

## Ordered implementation

1. Consume JS-CALENDAR exact tick/kind/offset/day value policies and arithmetic.
   This parent owns timezone/culture/clock and public formatting integration, not
   a second calendar kernel. JS Date is only a host-clock/native-boundary adapter.
2. Integrate calendar kernels with alternate calendars, parse/format rules and
   Kind-sensitive timezone conversions using the selected source. Preserve all
   ticks through the facade; ambiguous/invalid local times and DateTimeOffset
   offset constraints are explicit. Scalar Gregorian arithmetic remains JS-CALENDAR.
3. Parse versioned TZif data and POSIX tail rules into the same adjustment-rule
   model. Ship data as separately loadable assets with version/hash and a declared
   available-zone set. A sync timezone call cannot unexpectedly fetch data.
4. Generate a portable culture data pack from the pinned source/data: names,
   number/date symbols and calendars. Consume JS-UNICODE normalization/property
   packs and JS-COLLATION tries/tailorings by exact version/hash, rather than owning
   duplicate kernels or datasets. Record per-file license and data-version hashes; invariant
   mode is explicitly named rather than silently selected on a missing culture.
5. Consume JS-UNICODE category/scalar/base-case/normalization tables with an exact
   version join; this owner retains culture selection and culture-specific casing
   policy. JS-COLLATION owns element iteration, contractions/expansions, weights,
   keys/search and Runtime option-tailoring generation. This facade maps exact
   CompareInfo overloads and validates CompareOptions before dispatching to that
   kernel. JS-TEXT owns String normalization overloads and managed identity;
   JS-UNICODE owns their normalization algorithm. Do not recreate either here.
6. Reuse native Intl only for a member/option/data combination with differential
   proof; retain portable fallback for unsupported or mismatching cases. Record
   host ICU/CLDR versions when available, and invalidate native-adapter decisions
   on host/data changes. Locale display-name differences are not hidden.
7. TimeProvider separates UTC wall time, monotonic timestamp/frequency and timer
   callback scheduling. Host clock precision is reported honestly; exact stored
   ticks do not imply the host produces nanosecond-resolution current time.

## Acceptance and resource gates

| Fixture | Required result |
| --- | --- |
| UnixEpoch.AddTicks(1), Min/Max bounds and DateTime.Kind | One tick survives; correct overflow/Kind, no millisecond truncation |
| DateTimeOffset equal instant/different offsets; TimeOnly wrapping | Correct equality/arithmetic and retained offset/time value |
| DST gap/fold, historical/future transition, southern hemisphere | .NET oracle under the same explicit zone-data version |
| Invariant/tr-TR/de-DE/ja-JP/Arabic culture cases | Correct formatting/parsing/casing/collation for the pinned data; malformed or absent culture diagnosed |
| Composed/decomposed text, contractions, IgnoreSymbols/case/width/kana options | Correct comparison/sort keys; native Intl shortcut cannot change results |
| Missing dataset/zone, mismatched data hash | Structured member/data-capability diagnostic or explicit load failure; no silent locale substitution |
| Wall clock changes while Stopwatch/timer runs | Monotonic elapsed measure remains coherent; wall time handled separately |

Future commands: `dotnet test tests/JavaScript/TimeGlobalization/TimeGlobalization.Tests.csproj
-c Release --disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs
--suite time-globalization --configuration Release --require-generated`. Component
algorithm fixtures must be labeled separately from the final managed facade lane.
Use Runtime calendar/timezone/globalization tests and selected ICU intltest data;
pin actual oracle data rather than assuming SDK version determines it.

Resource gates: no full culture pack in an invariant-only artifact; per-culture
data loaded once and cached with bounded policy. Collation/normalization work and
temporary buffers scale with text/expansion length, not repeated full-string
copies. Time arithmetic is constant-time except documented rule/calendar lookup.
Record dataset compressed bytes and load latency as well as execution cost;
review >15% regression against accepted identical-data workloads.

## Result and review

Record selected data manifests, source/algorithm ports, exact culture/zone tests
and native specialization proofs. Broad ICU/source reading is not broad local
execution. Shared graph/manifest schema/project registration is coordinator-owned.


## Round-three research continuation

BCL-R3-E08 maps 32 exact public CompareInfo keys to actual Runtime validation and
slicing bodies plus the portable ICU source closure: six String Compare overloads,
twelve String/Char IndexOf and twelve LastIndexOf overloads, GetCompareInfo(String)
and Name. Both generated variants pass 5,606 requests; 115 initialize fixed data.
Original Runtime expectations independently cover 2,196 comparisons/searches from
517 rows and 218 exact exception-type/ParamName assertions. Name lookup is bounded
to ten registered cultures and 57 option packs, including selected sort aliases.

The facade must preserve empty-source culture comparison, backward zero-length
end adjustment and the external customized search-break iterator in pal_collation.
Default ICU usearch and standard Unicode16 GCB alone failed twelve original CRLF
observations. The separate Runtime rule profile now passes those inputs and 1,911
independent native boundary checks, with cross-script Indic and noninitial RI
cases. Keep original null/range/options precedence and the exact ASCII locale/
options/Boolean-table policy; no culture or comparison option is silently ignored.

Design `bcl-validation-round3.md` E08 and `bcl-implementation-round3.md` record
this source/dependency closure. Prefix/suffix, SortKey/hash, Rune/span/out-match
length APIs, arbitrary culture/LCID lookup, full cache/provider/data policy and
all time/calendar/timezone work remain separate obligations. Neither the 32 row
join nor this continuation changes the planned-candidate authorization state.
