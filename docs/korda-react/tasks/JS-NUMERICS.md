# JS-NUMERICS — preserve fixed-width and IEEE arithmetic

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C01/03/05 version 0.2.0 from Design `9681ba890243fd82f44eb844d57e958c58e1f755`,
`runtime-semantics.md`, `csharp-target-profile.md`, `compiler-ir.md`,
`language-coverage.md` F02 and `semantic-validation.md` SV-02/03/06. JavaScript
Number/BigInt and exact width/bit carriers are selected representations with
explicit C# arithmetic rules; Number erasure requires an observability proof.
Decimal is owned by JS-DECIMAL.

Start after JS-FOUNDATION with typed IR fixtures and .NET numeric oracles.
Acceptance dependencies: JS-IR and JS-VALIDATION. The final source-compiled matrix
also depends on frontend/backend integration at JS-LANGUAGE-COVERAGE; pure helper
tests must remain labeled as helper tests.

## Owned files and sources

| Owned path | Work |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.Lowering/Numerics/` | Promotion/conversion/operator lowering and safe specialization |
| `packages/javascript/runtime/numerics/` | Integer/IEEE/Half/Int128/BigInteger helper families |
| `tests/JavaScript/Numerics/` | Numeric .NET oracle and lowering/property tests |
| `tests/JavaScript/Conformance/Fixtures/numerics/` | Source, bit-preserving expectations, negative cases and helper reachability |

Roslyn source `1324e1d34a0490454837a22370e75bbaeecffb87`,
CodeGenOperators.cs and checked/conversion lowering; Runtime source
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, numeric CoreLib types and
System.Runtime numeric/GenericMath tests; DN-S expressions/conversions at
`c81a425cd353e5d904d2dc3fb1c1865bb0d77176`. Kotlin KS-15 is representation
reference only: its division policy is not C# semantics. Preserve MIT notices
for actual ports and record the exact selected upstream test methods.

## Ordered implementation

1. Retain semantic kind/width/signedness and checked mode on every operator and
   conversion. Apply C# numeric promotions before selecting representation.
   Bind user-defined and checked operators through their exact MethodRef.
2. For Int32/UInt32, specialize unchecked add/subtract and low-word multiplication
   using exact Number range reasoning and Math.imul. Narrow at the required
   boundary. Checked add/multiply validate the mathematical result before wrapping.
3. For 64/128-bit integers use BigInt with signed/unsigned normalization after
   unchecked operations; checked paths test the declared range. nint/nuint are
   profile-fixed 64-bit values, independent from JS object memory.
4. Implement division/remainder zero checks, truncate-toward-zero and the profile's
   signed MinValue/-1 overflow rule. Mask shift counts per source type; normalize
   Int32 unsigned-shift results back to the signed domain.
5. Round Single at required operation/store boundaries with fround; implement
   Half rounding/subnormals and exact bit conversions. Preserve negative zero
   and infinity; distinguish arithmetic NaN from comparer equality. Carry
   `RawFloat(width,bits)` or typed storage through bit-observable flows, including
   BitConverter/MemoryMarshal, constants and copied fields. Plain Number is an
   optimization only when the raw-bit observation is absent. Exact .NET NaN
   constants cannot all become the positive native NaN token. Specify per-operation
   quieting/payload policy using the .NET oracle; don't assume every engine's
   DataView/Number round trip preserves arbitrary payloads.
   The R2-L17 Single baseline keeps UInt32 payloads through copy/field/array/generic
   storage and typed boxes. Value-unbox copies bits; ref-unbox exposes the box slot
   through JS-LOCATIONS. Unary negation XORs the width's sign mask without quieting
   a signaling NaN; never lower floating negation as `0-x`. At the tested Linux
   arithmetic boundary, retain NaN sign/payload and set the quiet bit, selecting
   the left NaN when both operands are NaN; establish each width/conversion/API's
   complete policy independently. Number is not a lossless intermediate for these
   storage operations. DS-38 pins the JIT sign-mask source.
   R3-L01 supplies the executed repair: immutable NaN bit carriers for all three
   IEEE widths, retained through typed copies and integer-backed raw memory.
   Half negation follows Half-to-Single, negation and Single-to-Half, as the actual
   pinned library defines; it is not the Single/Double sign-XOR primitive.
6. Implement the full conversion table: integral widths, enum, floating/integral,
   decimal boundary hooks, nullable lifting, native integers and generic math.
   Freeze runtime-dependent out-of-range cases against the selected .NET oracle.
7. Keep parse/format APIs in the BCL symbol manifest while sharing primitive
   arithmetic helpers. BigInteger byte/sign API and fixed Int128 behavior are
   separate from native unbounded BigInt operations.
8. Publish helper dependency/effect facts. Constant folding uses the same exact
   semantic routines and must report compile-time overflow rather than silently
   using JS Number constants.

## Acceptance

| Input | Expected result |
| --- | --- |
| unchecked Int32 Max + 1 | Int32 Min |
| checked Int32 Max + 1 | OverflowException |
| unchecked `46341 * 46341` | Correct low 32-bit value, not rounded Number-to-int after an inexact general product |
| Int32/Int64 Min divided or remainder by -1 | OverflowException for this profile in both operations |
| integral divide by zero | DivideByZeroException; floating divide by zero follows IEEE |
| `-1 >>> 0` as Int32 | -1, despite the unsigned intermediate JS result |
| Int64 9007199254740993 + 1 | 9007199254740994 exactly |
| `16777216f + 1f` | Binary32 16777216; no unintended double result |
| negative zero, subnormal, infinity, NaN | Bit/special-value oracle matches selected APIs; NaN comparer tests are separate |
| Double.NaN / Single.NaN through BitConverter | Profile constants preserve `fff8000000000000` / `ffc00000`; exact-bit lane is separate from value-only NaN equivalence |
| Signaling/quiet NaN stored, copied, converted and exposed through MemoryMarshal | Declared operation-specific quieting/payload policy, not an arbitrary shared NaN pattern |
| R2-L17: Single `7f800001` / `ff800001` direct roundtrip, then negation | Roundtrip preserves input; negation gives `ff800001` / `7f800001`, with no premature quieting |
| Raw Single field/array/generic copy, separate boxes, copied unbox and ref-unbox mutation | Exact payload, distinct box identity, value-copy isolation and mutation of only the addressed box slot |
| checked/unchecked float-to-int boundaries and custom checked operators | .NET oracle result/error and selected operator; no generic JS coercion |

Extend the actual SV-02/03 seeded 6,225 cases to all widths, operations and
conversions, including right shifts, bitwise operations and unary negation.
Use boundary cross-products, deterministic randomized values and bit encodings;
exceptions and side effects are first-class expected results. Future commands:
`dotnet test tests/JavaScript/Numerics/Numerics.Tests.csproj -c Release
--disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs --suite
numerics --configuration Release --require-generated`.

Reconstruct R2-L17's 16 storage patterns, 420 arithmetic pairs/operators and two
invalid unboxes from the language ledger. Its 550 passing model observations are
an historical algorithm oracle. R3-L01b now executes the same C# and 550 inputs
through the shared static compiler and passes both variants. R3-L01a independently
reproduces the old failures and then passes all unchanged 48 negation and eight
roundtrip controls. R3-L01c passes another 2,947 inputs for Double/Half storage,
arithmetic, all six directed width conversions and Single raw ref/arena paths.
These are bounded research results, not acceptance of this product component or
new feature counts. Keep the original signaling-NaN values as positive cases;
never convert them to expected failures or value-normalized comparisons.

Performance gates: no allocation/helper import for the proven ordinary Int32
Add/Mul fast path. BigInt fixed-width operations use bounded-width values rather
than unbounded growth between stores. Warmed Add/Mul medians must remain within
1.10x of identical correctly warmed native controls on the reference host, with
the measured distributions and tiering controls recorded; this is a proposed
gate, not a universal speed promise. No numeric-only artifact may retain Decimal,
Task, reflection or collections. Correctness must pass before timing counts.

## Result and review

Record all conversion matrix results, actual generated provenance and exact
upstream test adaptations. Research already found/fixed the remainder-overflow
counterexample; keep it as a permanent regression. Graph/registry/project files
are coordinator/foundation-owned, and production work remains pending.

## Round-three BigInteger research continuation

BCL-R3-E06 executes 3,190 real generated inputs per variant with zero differences.
All 38 privately registered BigInteger keys have static references and observed
calls, now joined to exact B05 rows. The 228 original Runtime ToByteArray data rows
produce 396 independent export/import/overflow observations, all passing. Preserve
byte sign/padding/endian semantics and the pinned 64-bit-limb unsigned-right-shift
branches; a naive 32-bit unsigned interpretation caused 27 actual failures.

Generated C# GCD/exponentiation loops compose exact BigInt primitive helpers. This
is a documented algorithm adaptation, not the whole optimized BigIntegerCalculator
or a performance result. Generic static-interface dispatch, remaining BigInteger
conversions/text/object methods and Int128/UInt128 remain open. Design
`bcl-validation-round3.md` E06 and `bcl-implementation-round3.md` give the source,
dependencies, original official data methods and publication identity. The task
remains a planned candidate with no product implementation authorization.

E06b additionally passes 1,494 inputs through a real `IBinaryInteger<T>` consumer
and 19 exact BigInteger static interface slots. Its failed control repaired the
shared verifier's rejection of legal constrained static-interface calls. Checked
default-interface forwarding follows the three original Runtime operator bodies;
it is not a universal checked-arithmetic rule. Other numeric types and generic
conversion/default-interface combinations still need their own exact evidence.

## Round-three TimeSpan numeric dependency continuation

BCL-R3-E15 composes original TimeSpan arithmetic with two original Int64
comparison/hash bodies, four original Math rounding/absolute-value/CopySign bodies,
the Double sign mask, three scalar BigMul bodies and eight private Int128 members.
The private widened factory arithmetic preserves opposite-sign cancellation before
the final Int64 tick range check. Round(Double) retains its AMD AOCL BSD-3-Clause
notice and operation-specific raw floating behavior. No general public Int128 or
hardware intrinsic admission follows from these source dependencies.

The complete 1,729-request TimeSpan publication passes both variants on the
independently reviewed comparison/field/constant compiler candidate, including
55 direct Round(Double)/Abs(Int64) observations and 374 original official-test
requests with 665 original assertions. Two exact Int64 and two Math signatures
gain direct selected-row evidence. The initial original Int128 comparisons exposed
CLI signed-stack normalization errors; separate real nullable expression controls
guard the resulting shared semantic fix. Design's language and BCL round-three
ledgers keep those compiler controls separate from E15's BCL member counts.

The subsequent shared-composition publication
`c43441bebdbcfc3375a5b47aa8bc95b7bb0b67903d2cd129f27a840d56c35bd0`
recompiles the original nine source files and two binding manifests and again
passes all 1,729 actual .NET/ordinary/optimized fixture records, with zero frames
per invocation and unchanged admitted binding/field counts. Preserve the private
publication and original failures; the shared replay adds no new input, assertion
or member count.

This remains bounded research evidence. Each publication records its own compiler
revision and complete fixture observations. Remaining numeric overloads,
user-defined lifted operators and full parse/format/generic math closure retain
their existing acceptance gates.
