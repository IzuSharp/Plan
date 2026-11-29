# JS-DECIMAL — implement the .NET decimal value and API contract

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C05 version 0.2.0 from Design `fab0c08380be94091e79ab0c914eb50e0591140b`,
`runtime-semantics.md` Decimal section, B03/B04 in `csharp-target-profile.md`,
`dotnet-sources.md` DS-15 and `semantic-validation.md` SV-05. Use BigInt-backed
96-bit coefficient, scale and sign with .NET rounding/overflow policy. Do not
replace Decimal with Number or choose an arbitrary decimal package by example.

Start after JS-FOUNDATION with exact decimal literal/helper fixtures. Acceptance
dependencies: JS-IR and JS-VALIDATION. JS-NUMERICS consumes declared conversion
hooks; JS-WIRE-CODECS owns serialization transport. Their work can proceed from
frozen signatures without waiting for this implementation.

## Owned files and mature code

| Owned path | Implementation |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.Lowering/Decimal/` | Decimal constants/operators/conversions to typed helper calls |
| `packages/javascript/runtime/decimal/` | Coefficient/scale/sign representation, arithmetic, conversions and numeric digit conversion hooks |
| `tests/JavaScript/Decimal/` | Oracle generation and selected upstream DecimalTests adaptations |
| `tests/JavaScript/Conformance/Fixtures/decimal/` | Bit-level, numeric, exception and export-adapter fixtures |

Port Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`,
`src/libraries/System.Private.CoreLib/src/System/Decimal.DecCalc.cs`:
ScaleResult, VarDecAddSub, VarDecMul, VarDecDiv, VarDecMod, InternalRound and
conversion helpers; consult Decimal.cs for public behavior. Test basis is
`src/libraries/System.Runtime/tests/System.Runtime.Tests/System/DecimalTests.cs`
and `DecimalTests.GenericMath.cs`. Replace multiword integer primitives with
BigInt deliberately, preserving the algorithm's sticky-bit/range rules and MIT
notices. Record exact methods/data rows ported; whole-suite execution is not
presumed by a directory citation.

## Algorithm and behavior

1. Preserve 96-bit magnitude, sign and scale 0..28, including signed/scaled zero
   where GetBits exposes it. Constants never travel through a JSON Number.
2. Implement alignment/add/subtract, multiply, divide and remainder. Keep exact
   discarded remainder until the final rounding decision; round-to-even uses
   quotient parity and all sticky digits. Check coefficient overflow after carry.
3. Implement all rounding modes and scale reduction without double rounding.
   Validate constructor flags/scale and arithmetic overflow/divide-by-zero.
4. Port checked/unchecked conversion semantics to/from integral and IEEE values;
   decimal arithmetic overflow does not become unchecked binary wrapping.
5. Publish exact digit-to-Decimal and Decimal-to-digit/scale hooks for JS-TEXT,
   which owns public Parse/TryParse, NumberStyles/culture scanning and formatting.
   This packet tests numeric conversion/rounding using frozen text interfaces;
   JS-TEXT and JS-BCL later accept the actual joined public APIs. Keep arithmetic,
   Compare/Equals/hash and GenericMath members through the symbol manifest.
   Parse long input incrementally so an overflowing string does not first allocate
   an unbounded giant BigInt merely to reject it.
6. Share the immutable semantic value contract with BCL and interop adapters.
   Native JS/TS callers use a declared opaque/structured/string adapter;
   decimal-to-Number precision loss is never an implicit export optimization.
7. Keep Decimal helper modules separately reachable and allow constant evaluation
   only through the same semantic implementation/oracle-proven algorithm.

## Acceptance and resource gates

| Input / API | Expected result |
| --- | --- |
| `0.1m + 0.2m` | Exact numeric 0.3, correct scale according to Decimal.GetBits oracle |
| `decimal.MaxValue + 1m` | OverflowException |
| `1m / 0m` | DivideByZeroException |
| `1m/3m`, tiny subscale values and half-way rounding | Exact .NET coefficient/scale and midpoint mode |
| `decimal.GetBits(-0.00m)` and equivalent numeric zero | Raw sign/scale preserved where observable, Equals remains true |
| Constructor invalid flags/scale, parse overflow or malformed input | Correct exception/TryParse result and no fabricated default success |
| All conversions near integral limits, NaN/infinity and large doubles | .NET result or exception, including conversion-specific rounding |
| Decimal Dictionary keys with differing trailing scale | Equals/hash consistency with selected comparer |

Begin with the SV-05 768 numeric comparisons but add raw GetBits comparison rather
than normalizing away the representation. Port the identified upstream rounding,
conversion, parse/format and GenericMath tests. Future commands:
`dotnet test tests/JavaScript/Decimal/Decimal.Tests.csproj -c Release
--disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs --suite
decimal --configuration Release --require-generated`.

Bound arithmetic intermediate size by the operand/operation algorithm; avoid
repeated arbitrary-precision rescaling loops proportional to formatted input
length. Parsing is linear in input length with bounded retained arithmetic state.
A program without Decimal retains zero Decimal modules. Measure each arithmetic
family against the same correct BigInt control; proposed warmed overhead limit
is 1.25x for the compiler-generated wrapper over that helper. This does not compare
Decimal to inexact native Number arithmetic or promise zero allocation.

## Result and review

Record bit-level coverage, exact source ports, license notices, missing symbols
and generated-program provenance. SV-05 is a manual numeric model with known
representation gaps; it is not task acceptance. Shared registration/graph stays
with the coordinator.


## Round-three research continuation

Round-three research now has 5,974 real generated requests per emitted variant,
zero differences, including 452 adapted official Runtime data rows with independent
expected-value checks. Thirty exact Decimal keys and an immutable coefficient/
scale/sign policy are registered; registration and invocation are distinct. The
caller is generated C# and the arithmetic is an explicit BigInt adaptation of
Decimal/DecCalc, not claimed as compiled DecCalc source. Constructor receiver
writeback, UInt64 transport, shared typed Int64 call normalization and currency-zero
scale were separately corrected. Generic Math, object overloads, remaining exact
conversions and text/facade closure remain required. Design
`bcl-validation-round3.md` BCL-R3-E03 and `bcl-implementation-round3.md` hold the
bounded evidence. This does not accept the task or the complete Decimal type.

BCL-R3-E03b extends the same caller to 6,049 inputs per variant, with all 30 exact
keys actually observed and the 452 independent Runtime expectations still passing.
The added cases cover UInt64 construction, invalid bit arrays/scale, digit/midpoint
validation and raw IEEE boundaries. Preserve E03 as its original completed batch;
E03b has its own compiler/provider provenance. The B04 inventory now joins these
30 declarations explicitly, without promoting the other Decimal rows.
