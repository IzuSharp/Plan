# JS-CALENDAR — Tick arithmetic and Gregorian calendar kernels

Status: `planned_candidate`; `implementation_authorized: false`.

## Frozen outcome, source pin and dependency boundary

Implement Design round-three **0.4.0 candidate**, publication pin `a8bb639bd0babf317ba8eda18673a945e2a17b02`,
`docs/korda-react/public-contracts.md`, `public-contracts-core.md`,
`bcl-members.md`, `bcl-implementation.md` and `bcl-validation.md`, for **B17**.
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
| `packages/javascript/runtime/time/calendar/` | Algorithm, owned typed state and data assets |
| `src/JavaScript/Korda.JavaScript.Library/Calendar/` | Exact member contribution and helper registration |
| `tests/JavaScript/Calendar/` | Generated C# oracle/negative/cost fixtures |
| `tests/JavaScript/Conformance/Fixtures/calendar/` | Generated C# oracle/negative/cost fixtures |

No wildcard parent runtime directory is owned. Parent facade tasks consume this
module's contribution without duplicating its algorithms or exact-member registry.
Shared IDs/records come only from `Korda.JavaScript.Contracts`; provider objects,
reflection handles and prototype case names never become public protocol fields.

## Mature-source and present research evidence

Source pin: **dotnet/runtime v11.0.0**,
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT, preserving upstream notices and any
separate data license. Paths: **CoreLib System/{DateTime,DateTimeOffset,DateOnly,TimeOnly,TimeSpan}.cs**.
Source functions: **DateTime.DateToTicks/DaysToYear/GetDate/AddMonths/AddYears/AddUnits/AddTicks; DateOnly.FromDayNumber/AddDays; TimeOnly.AddTicks(out wrappedDays); TimeSpan.IntervalFromDoubleTicks/operators**.

Research status: BCL-R2-E09: 75 actual generated requests, 9 methods / 621 nodes, both variants pass; tick precision, EAF date extraction, month/year clamps, wrap days and TimeSpan rounding/overflow. Timezone/culture conversion remains elsewhere.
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

Owned internal state: **DateTime exact ticks plus kind/ambiguous-DST flags; DateOnly day number; TimeOnly ticks within day; TimeSpan signed64 ticks; DateTimeOffset ticks+offset with instant/range invariants. Values copy by value, preserving fields; managed constructor-through-location and newobj are both supported.**

Type-policy copy/default operations are semantic, not JSON cloning. Ref/out accesses
use managed locations. Runtime results include exact values, managed exceptions and
observable post-failure state. Helper registration cannot rewrite a signature's meaning
based on the requested fixture. Generic dictionaries and runtime descriptors remain
available even if a specialization erases some proven unnecessary work.

## Ordered algorithm implementation

1. Implement exact integer representations and source bounds. One tick remains observable below native Date precision. Establish type policy defaults/copies/field access and constructor writeback.
2. Port Gregorian DateToTicks and Euclidean-affine GetDate using exact high/low multiplication; preserve 400-year rules, month lengths and minimum/maximum date boundaries.
3. Port AddMonths negative quotient and end-of-month clamp; AddYears leap-day clamp; AddUnits integral/fractional truncation and AddTicks checked range. Preserve kind and residual sub-day ticks.
4. Port DateOnly day arithmetic/conversion and TimeOnly wrap/day-count division. Preserve validation order and exact exception ParamName.
5. Port signed TimeSpan arithmetic, min negation, total/component conversions, double-to-ticks truncation and ties-to-even multiply/divide. NaN/Infinity/range behavior is per overload, not one generic Number conversion.
6. Implement DateTimeOffset offset/UTC constraints and pure arithmetic. Delegate timezone transitions, parsing/formatting, alternate calendar data and clocks to JS-TIME-GLOBALIZATION through the frozen contracts; do not read ambient browser timezone in a pure kernel.

## Per-overload admission and diagnostics

Join the exact BCL member ledger by full assembly/load scope/canonical signature,
including accessors and explicit interface implementations. For each admitted overload
record input layout, source function, selected branch, validation order, helper/body
closure, copy/identity requirements, data/host policy and actual conformance IDs.
A registered but uncalled helper is not observed invocation; an observed call is not
complete branch/assertion coverage. Source-derived generic bodies can implement many
overloads, but every public mapping remains exact and auditable.

Malformed module-local type/member references or incompatible runtime ABI are rejected
before execution (`KJSB2901`). A missing exact overload or dependency reports the member
and dependency path (`KJSB2902`); no `any`, stub result, native coercion or broad catch
is inserted. An unprovided required data/host policy reports its explicit requirement
(`KJSB2903`). Ordinary invalid managed API arguments raise the source-defined managed
exception; they are not compiler diagnostics and must retain timing/ParamName/identity.

## Positive, negative and integration fixtures

| Input/operation | Required observation |
|---|---|
| Last tick of years 1,4,100,400,1600,1700,1900,2000,2100,9999 | Exact components, tick remainder and kind. |
| Jan31 AddMonths negative/positive; Feb29 AddYears | Source quotient/clamp plus precise months/value failure name. |
| TimeOnly 01:02:03 plus hours -100,-25,-24,-2,-1,0,1,23,24,25,100 | Normalized time and signed wrappedDays. |
| TimeSpan MinValue negation / MaxValue+1 | OverflowException before a wrapped result escapes. |
| Odd positive/negative ticks multiplied by .5 versus FromSeconds fractions | Ties-to-even multiplication; separately specified fraction truncation. |

Official test adaptation anchors: **System.Runtime/tests/System.Runtime.Tests/System/{DateTimeTests,DateTimeOffsetTests,DateOnlyTests,TimeOnlyTests,TimeSpanTests}.cs; BCL-R2-E09 exact generated requests**. Preserve test method and data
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
dotnet test tests/JavaScript/Calendar/Calendar.Tests.csproj --configuration Release
node tests/JavaScript/Conformance/run.mjs --suite calendar --configuration Release --require-generated
```

Cost contract: O(1) bounded integer arithmetic per operation. BigInt ticks require no per-tick loops or Date conversion. Formatting/timezone dataset costs are measured in their separate owner.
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

## Round-three original TimeSpan research continuation

BCL-R3-E15 now executes 1,729 requests per generated variant on the frozen,
independently reviewed comparison/field/constant compiler candidate. Complete
fixture result records match the original .NET PE and every invocation leaves
zero frames. This is bounded research evidence; product status and implementation
authorization above remain unchanged. A subsequent shared-composition publication
`c43441bebdbcfc3375a5b47aa8bc95b7bb0b67903d2cd129f27a840d56c35bd0`
freshly compiles the same nine source files and original two binding manifests,
then passes the same 1,729 requests against its actual .NET PE and both generated
variants. Its complete fixture records and binding/field counts match the private
run, with zero frames per invocation. Keep the separate publications and original
failures; the replay adds no distinct inputs, assertions or declaration rows.

The contribution retains 112 original TimeSpan members and 18 numeric dependency
members. Multi-component integer factories use original scalar BigMul and private
two-word Int128 arithmetic before their range check. Floating factories,
multiply/divide, signed components, total properties, comparison/equality/hash,
min negation and static values keep their exact source algorithms. Five constructor
bodies and the exact public value/field/virtual-slot boundaries compose those
generated bodies. General public Int128 and hardware intrinsic behavior are not
accepted by the private arithmetic dependency.

Of 71 private-manifest keys, 69 have direct MethodRefs and positive calls in both
passing variants. They join 64 B17 TimeSpan rows, two Int64 rows, two Math rows and
one already recorded exception constructor. TimeSpan.Equals(Object)/GetHashCode
have separate actual virtual-slot evidence; Zero/MinValue/MaxValue retain separate
field-reference and type-policy read evidence. The original official adaptation
executes 374 requests, 665 original assertions and 698 instrumented checks. Its
captured-field expression construction statements remain intact. Localized
exception messages are outside the fixture observations; exact result ticks,
Double bits, exception categories and selected ParamName checks are retained.

Design `bcl-implementation-round3.md` and `bcl-validation-round3.md` E15 record the
source/license adaptations, publication identity, original failures and precise
join. TimeSpan parsing/formatting/provider/span/UTF-8 APIs and remaining interfaces,
DateTime/DateOnly/TimeOnly/DateTimeOffset, Gregorian calendar boundary combinations
and timezone providers remain separate closure obligations. Do not mark the whole
504-declaration B17 selection accepted from this arithmetic batch.
