# JS-NUMERICS — preserve fixed-width and IEEE arithmetic

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C03 0.3.0 and JS-C01/05 0.2.0 from Design `a905abd9206402c5e6885f425a4cda8acc571fce`,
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

## Round-four public-C03 division and observable effects

Design `numeric-validation-round4.md` records a real failure and repair in the
smaller clean-environment public-C03 core. This is distinct from the earlier
numeric implementation's already preserved remainder-overflow result. Eight
authored C# division/remainder roots for signed/unsigned 32/64-bit kinds produce
68 requests: 48 values and twenty complete exceptions. The same original PE is
used before and after repair. Eleven requests differed in each generated format:
Int32 minimum remainder by negative one, both signed Int64 minimum operations,
and eight wide zero-divisor requests. Reimporting that identical PE through the
frozen `r4-c03-emitter/3-values` recipe now matches all original native records in
ordinary and compact Babel output.

Lower each integral divide/remainder by evaluating left then right once into
temporaries, checking representation-exact zero, checking signed minimum and
negative one for both operators, and only then performing arithmetic and the
existing typed normalization. Preserve managed exception type/message/inner
records. Do not let BigInt's native zero-divisor error escape or wrap a signed
division overflow into a normal value. Native-width kinds use the selected Linux
x64 profile's 64-bit representation.

An independently authored additional PE checks 34 nint/nuint operations and
twelve side-effecting Int32/Int64 operations with 24 reset/read calls. All seventy
records agree in native and both generated formats. The left helper appends digit
1 and the right digit 2 to a static trace; every post-call trace is 12, including
zero-divisor and signed-overflow exceptions. Those reset/read calls remain
observation overhead in the count. Native integer arithmetic is independently
checked using exact integer quotient/sign and `a - quotient * b`.

All eight original imported arithmetic nodes incorrectly declared `Effects=None`.
The producer now emits Throw and the independent verifier requires it. Each
corpus has eight independently rehashed no-Throw mutations, all rejected with a
semantic missing-effect diagnostic; positive wire roundtrips are byte-identical
and accepted. Carry these exact cases into the owned numeric and conformance
directories, with JS-STATIC-IL-IMPORT/JS-IR effect admission and JS-DCE retention
of unused-but-throwing operations. Compact formatting provides no optimizer
acceptance or performance result.

The independent complete review is SHA-256
`0dea67cfd0ca67e64a636779d441867c9c192e4ec325a75986360454c40d0d79`;
all eleven frozen shared source/binary/contracts assets remain unchanged. These
are eighteen authored fixture roots, including observation helpers, and add zero
BCL member credit. Earlier floating/bit-carrier, widened arithmetic and generic
math publications retain their own scope; unexecuted remaining combinations stay
open. Product status and implementation authorization are unchanged.

## Fourth-round generated callback-fault evidence

Design `runtime-native-callback-faults-round4.md` records the new finite execution evidence.
The unchanged finite i32Divide primitive executes from runtime field operands in
actual generated callbacks. Zero divisors produce DivideByZeroException; MinValue
divided by -1 produces OverflowException. A later denominator of 1 recovers on
the same subscription. Actual CLR type/message/HResult/inner agree in the pinned
environment. This adds composition evidence, not a new numeric primitive or
general checked-opcode, floating-point or BCL coverage.

This adds research evidence and implementation obligations only. Task status and
product implementation authorization remain unchanged.

## Fourth-round generated managed-EH mechanism

Design `runtime-managed-eh-round4.md` records the current finite generated mechanism.
Preserve Throw effects on signed Int32 division even under Unchecked arithmetic;
zero divisor and MinValue divided by -1 remain distinct exact managed exception
identities during search/filter/unwind. Derive exceptions from actual runtime
operands, not fixture answers or case names.

Roslyn's filter normalization also requires cgt.un. For Int32 operands, normalize
unsigned greater-than through the shared typed operations by flipping each sign
bit before signed comparison. Keep reference-versus-null cgt.un as reference
inequality; these are separate type-directed rules. Eight independently supplied
unsigned high-bit/boundary inputs exercise the ordinary rule in both formats.
This does not add arbitrary checked opcodes, floating point, wider integer or
new BCL member coverage.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Classify and repair widths, signedness, checked conversions, constants, arithmetic and floating-point representations as common numerical mechanisms. Exact type and constant metadata must survive import, verification, lowering and observation. Do not reinterpret unsupported types or conversions as Int32 merely to admit more roots. Use mechanism-level edge and differential cases, then expand to all affected physical methods through the complete dependency frontier. Already completed Int32 Math.Min evidence remains inherited and does not establish unsigned, wider, floating, NaN, vector or additional overload behavior.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Profile27 original primitive instance algorithms

Original Int32, Int64 and Char GetHashCode bodies now execute through typed scalar
ManagedRef this in the same compiler. Their actual per-output invocation counts
are 22, 18 and 18 in the 45-case receiver gate. Preserve the original indirect
loads, widths, signed/unsigned shifts, masks and exact fixed-64-bit carriers;
values above 2^53 must not pass through a Number approximation. This proves the
selected original methods and receiver mechanism, not every primitive instance
API or a raw scalar-field ABI. The original primitive-static221 observations
also pass freshly on the new core with unchanged CLR expectations.

Boolean's original initializer remains a real Producer refusal even though its
hash body contains a typed indirect read. Floating hashes, checked floating-to-
integral conversion and other recorded domains keep their existing boundaries.
The unchanged source-closure retry reaches sizeof in Vector<T>.get_Count; its
target vector size/element representation must be an explicit shared contract,
with ordinary behavioral and independent semantic gates. Scalar/native-size
support does not establish arbitrary vector layout or hardware SIMD execution.

## Profile28 Boolean initialization evidence

The profile27 Boolean refusal is now superseded by bounded original-state
integration. Original TrueString/FalseString FieldDefs and the managed `.cctor`
pass with physical owner/order/modifier checks; the private instance backing
field stays excluded. Reverse first-read order passes two complete cases per
output. A separate two-case original hash gate passes without importing or
executing an untriggered BFI initializer. Preserve typed indirect reads and the
existing scalar representation; static state does not establish physical layout.

The unchanged profile28 source-root retry still stops at original
Vector<T>.get_Count0600abc9 IL5 SIZEOF_SCALAR_PROFILE. Continue the explicit
vector-size/supported-element/target-representation contract and ordinary
semantic gate. Checked floating conversion, floating hash and other unaccepted
primitive domains retain their existing boundaries. Product state and authority
are unchanged.

## Profile29 explicit software-vector size

Use the declared 16-byte software-vector, hardware-false, native64 policy for
Count. The exact supported set is Byte, SByte, Int16, UInt16, Int32, UInt32,
Int64, UInt64, NativeInt, NativeUInt, Single and Double. Ten legal unsupported
arguments, including Boolean, Char, Half, Int128, UInt128, Decimal and reference
types, retain IsSupported false and Count's modeled NotSupportedException.
Do not manufacture a struct constraint absent from the original Vector<T> binder.

All 22 cases and 462 Int32 observations pass per final output. Original
Vector<T>.IsSupported and Scalar<T>.IsSupported are generated managed bodies;
Count/HW are exact platform leaves. Width metadata does not establish vector
storage, arbitrary sizeof or hardware acceleration. The unchanged-root frontier
is now Unsafe.SkipInit in original Vector<T>.get_Indices. Keep owned storage,
controlled views, original software loops and later generic numeric conversions
as shared unresolved mechanisms. Existing checked-conversion and hash boundaries
remain unchanged.

## Profile31 raw floating bits and numeric operations

Use private immutable width/bits carriers for bit-origin Single/Double values.
Original loads/stores, arguments/returns, value copies and boxing preserve exact
raw bits, including quiet/signaling and positive/negative NaNs, signed zero and
infinities. Unary negation flips the sign bit. Numeric comparison and arithmetic
explicitly decode; finite results, infinities and signed zero encode exactly
when written through the common live codec. Existing views observe those writes.

An arithmetic-produced numeric NaN has no admitted payload and byte observation
must explicitly refuse FLOAT_NUMERIC_NAN_BITS_PROFILE. The separate ordinary
boundary gate observes three Runtime refusals and four managed returns in seven
calls per output, with zero CLR payload-oracle execution. A partial cross-cell
write must not commit an earlier cell before discovering unknown old bits; a
full-cell overwrite must succeed without reading the discarded old payload.
Do not infer arithmetic NaN payload parity from the raw-pattern positives.
All 12 supported Vector scalar domains remain present, including Single/Double;
see the maintained handoff for exact primary, regression and boundary counts.

## Profile32 finite scalar and enum widths

Preserve fourteen scalar physical widths, including Boolean one, Char two,
Single four, Double eight and the target's eight-byte native integers. Enum
width comes from its actual integral value__ field; do not infer numeric
conversion, enum byte reinterpretation or broader generic arithmetic from a
successful size query. Exact Vector size is sixteen for all twelve supported
scalar T domains. Reference categories report eight-byte slots rather than
numeric or object-layout information.

The original managed SizeOf body executes across forty closed domains in the
41-case positive gate. Concrete enum sizeof expressions are compiler-folded
constants; the generic enum calls provide the real managed-size evidence. The
38-case primitive-view and 14-case Vector-storage regressions preserve the prior
raw-bit/finite-write behavior, while the 22-case Vector-query regression retains
its own scope. Unknown numeric-NaN byte observation and unsupported aggregate
size boundaries remain explicit. The next BitCast managed fallback is research
work and establishes no new raw-bit or general numeric acceptance yet.

## Profile33 bit-preserving managed value copies

Original BitCast composes existing finite sizeof and owned byte codecs; it
introduces no numeric conversion algorithm. The ordinary positive fixture covers
47 equal-width scalar pairs, sixteen raw-floating cases and twelve supported
software Vector element domains, together with original guards and argument
evaluation. Preserve RawFloat bit-origin payloads through private argument,
return and ordinary value copies. Readonly caller values are loaded by value; no
writable caller alias is created.

Fourteen managed guards follow original size/type checks, while unmodeled codec
and numeric-NaN boundaries retain separate status. Boolean/enum size permission
does not imply byte reinterpretation. Runtime bytes and prior size semantics are
unchanged, and the affected 41-case SizeOf gate passes on Profile33. The next
exact fixed-vector storage/layout family remains research, not new lane
arithmetic, SIMD execution or general numeric acceptance. The separate boundary
now rejects six equal-width Boolean/enum codec cases, four arithmetic-NaN
bit/identity cases and one ordinary struct at its first sizeof. These exact
refusals and the completed state observations establish no raw Boolean/enum
codec or newly computed NaN payload support.

## Profile34 physical widths are independent of arithmetic lanes

Fixed family storage uses exact 8/16/32/64-byte certificates; Numerics remains
software16 with hardware queries false and native integers fixed at 64 bits.
Original twelve-type lane checks and full managed Count/IsSupported algorithms
remain distinct from physical storage. Legal phantom Boolean/Char/enum/reference
arguments do not authorize corresponding scalar reinterpretation or lane
arithmetic. Element setters retain the twelve original numeric/native-integer
domains; part setters instead require the full certified child descriptor.

Existing RawFloat bit-origin payload, value-copy and byte-store rules remain
unchanged. Newly computed numeric NaN payloads and arbitrary structs retain
explicit boundaries. The ordinary 137-case family gate and original BitCast,
SizeOf, query and storage regressions pass; no SIMD execution or broad new
numeric acceptance is inferred. BitCast's current Runtime boundary retains exact scalar-codec/NaN/size
refusals. The versioned SizeOf boundary now accepts Vector<Boolean>/Vector<Char>
as sixteen-byte physical payloads while four aggregate domains still refuse.
Independent boundary auditing passes with current proofs and complete records;
accepted34 freezes the same deployed revision with explicit storage limits.

## Profile36 exact data decoding and the scalar Sqrt frontier

Preserve exact native64 BigInt carriers, original signedness, full-width scalar
loads and nominal integral-enum identity. Derive the RVA span count only from
independently verified byte extent and element width. Retain RawFloat bits and
canonical Boolean/NaN boundaries through the separate readonly data codec;
forming a view is not permission for ordinary raw storage. Existing AddByteOffset
modulo-2^64 arithmetic and owned-region bounds remain unchanged. UIntPtr.MaxValue
from coordinate one reaches zero; IntPtr(-1) has the same bits with a distinct
physical overload. High bits never round through Number; host indices are formed
only after finite bounds checks.

Retain original managed generic guard bodies and all dependencies. Advancing the
complete-root importer past a guard does not establish every closed instantiation's
behavior. The Profile36 request stopped at Math.Sqrt 06000596, called by original
IsPrime. Its exact header has InternalCall, RVA 0 and no managed body; the RVA gates
alone did not accept its separate physical/numerical contract. Profile37 below
records that bounded continuation.
Do not replace GetPrime/IsPrime or infer a NaN/rounding promise from JavaScript
Number alone. Checked floating-to-integral conversion keeps its separate boundary.

## Profile37 numeric square root and retained raw-bit boundaries

Keep RawFloat input bits distinct from newly computed Number results. The exact
Double Sqrt role decodes once and returns a numeric result under the declared
ES2025-or-newer binary64 rounding/signed-zero/infinity/NaN contract. Its 20-case
matrix compares 14 non-NaN result bit patterns and six NaN classifications through
280 complete Int32 observations per output. Preserve the immutable original input;
no numeric NaN result acquires raw payload, sign or quiet-bit authority.

Three separate target-only result-bit probes must refuse with
FLOAT_NUMERIC_NAN_BITS_PROFILE, followed in the same Runtime by three complete
safe Observe vectors. The per-output 15 integers retain argument counts 2/4/6,
sqrt(4) bits and unchanged raw quiet-NaN input bits. Six Runtime Sqrt calls, six
ordinary argument/wrapper calls, one cctor and clean state prove the observed
sequence; these refusals have no CLR error oracle. They are distinct from the
scalar CLR differential gate and the original-prime 58-case gate. Keep existing
checked floating-to-integral, other scalar widths and ordinary codec boundaries.
Public C03 remains 0.3; none of the 16 declaration sources changes.
