# JS-TIME-GLOBALIZATION — implement tick time and versioned culture data

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C05 version 0.1.0 from Design `35a2f96fd5d0f567671989b9daf4d0eb426846ad`, B17/B18 and
DS-26/28/29. DateTime/Offset/Only/TimeSpan use managed tick/flag representations;
globalization uses portable algorithms plus pinned data. Intl is a tested adapter
or optimization, not a claim that all CultureInfo behavior matches a browser.

Start after JS-FOUNDATION with frozen string/format/clock interfaces and dataset
fixtures. Module acceptance dependencies: JS-NUMERICS, JS-DECLARATIONS,
JS-LOCATIONS and JS-VALIDATION. JS-TEXT consumes this shard's culture data; to avoid
a dependency cycle, isolated date/culture tests use the real interface with a
string/format test double. JS-BCL and JS-LANGUAGE-COVERAGE must subsequently
accept the public managed facade against actual JS-TEXT, not that test double.

## Ownership and exact source/data basis

| Owned path | Work |
| --- | --- |
| `packages/javascript/runtime/time/` | Tick arithmetic, calendar values, timezone rules, TimeProvider and monotonic timestamps |
| `packages/javascript/runtime/globalization/` | CultureInfo/TextInfo/CompareInfo, normalization/casing/collation and data readers |
| `src/JavaScript/Korda.JavaScript.Library/Globalization/` | Dataset manifest/generation and API/helper mapping |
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

1. Define immutable DateTime ticks plus kind/ambiguous-DST flags; DateTimeOffset
   retains offset and instant; DateOnly/TimeOnly/TimeSpan have exact ranges and
   100 ns arithmetic. JS Date is only a host-clock/native-boundary adapter.
2. Port Gregorian/calendar conversion, leap/range checks, add/subtract, parse/
   format rules and Kind-sensitive comparisons/conversions using the selected
   .NET source. Preserve values that differ by one tick below JS millisecond
   precision. Ambiguous/invalid local times are explicit cases.
3. Parse versioned TZif data and POSIX tail rules into the same adjustment-rule
   model. Ship data as separately loadable assets with version/hash and a declared
   available-zone set. A sync timezone call cannot unexpectedly fetch data.
4. Generate a portable culture data pack from the pinned source/data: names,
   number/date symbols, calendars, casing/normalization tables and collation
   tries/tailorings. Record per-file license and data-version hashes; invariant
   mode is explicitly named rather than silently selected on a missing culture.
5. Port ICU collation element iteration and contractions/expansions, normalization
   and weight comparisons, including script reorder, variable weights and
   backwards secondary levels. Map .NET CompareOptions to exact policy and
   sort-key/equality/hash behavior. Casing and normalization use the same data
   version, not unrelated ambient browser Unicode tables.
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
