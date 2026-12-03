# JS-MATH — implement mathematical BCL algorithms and vector values

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C05 version 0.2.0 from Design `a905abd9206402c5e6885f425a4cda8acc571fce`, target profile
B02/B03/B05/B34 and runtime numeric/equality rules. This shard owns Math/MathF,
portable Complex and vector/matrix/quaternion algorithms plus their declared
generic-math members. JS-NUMERICS owns primitive arithmetic, widths, conversion
helpers, Half and BigInteger/Int128 representation; JS-DECIMAL owns Decimal.

Start after JS-FOUNDATION with exact numeric/copy interfaces. Acceptance requires
JS-NUMERICS, JS-DECIMAL, JS-LOCATIONS and JS-VALIDATION. Do not impose a SIMD or
Wasm dependency on ordinary mathematical operations; optional acceleration must
preserve the same fallback semantics.

## Owned files and source

| Owned path | Work |
| --- | --- |
| `packages/javascript/runtime/math/` | Math/MathF and generic mathematical algorithms |
| `packages/javascript/runtime/numerics-values/` | Complex, Vector2/3/4, Matrix3x2/4x4, Quaternion and supported Vector<T> values |
| `src/JavaScript/Korda.JavaScript.Library/Math/` | Exact member/helper mappings |
| `tests/JavaScript/Math/`, `tests/JavaScript/Conformance/Fixtures/math/` | IEEE/rounding/vector/complex oracles and intrinsic fallback tests |

Runtime pin `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`: CoreLib
Math.cs/MathF.cs (IEEERemainder, Round, Clamp and edge policies),
System.Runtime.Numerics `Complex.cs`, `Complex.Generic.cs` and vector/matrix/
quaternion sources, with corresponding tests and SpecialValues/GenericMath data.
Some methods delegate to runtime/platform math intrinsics; those calls are not
portable algorithm bodies and need an explicit host mapping or portable kernel.
Record which route each member uses and preserve its actual notices. In particular,
Double/Single Hypot includes an AMD BSD-3-Clause notice in addition to the surrounding
Runtime licensing; do not flatten every selected body into a blanket MIT attribution.

## Ordered implementation

1. Inventory every advertised overload with exact return type/rounding/domain/
   NaN/signed-zero behavior. Route primitive operations through JS-NUMERICS.
2. Port managed edge algorithms first: Round midpoint modes, IEEERemainder,
   Clamp argument validation, sign/absolute-value overflow, ScaleB and bit-based
   functions. Native Math.round is not round-to-even.
3. Use native Math transcendental functions for the platform-dependent libm API
   lane, with explicit special-value policy and per-function ULP regression
   envelopes against the named .NET/host versions; do not assert cross-platform
   bit identity. Exact FusedMultiplyAdd uses IEEE decomposition into signed
   integer significands and binary exponents, an exact BigInt product and aligned
   sum, then one round-to-nearest-even conversion including subnormal/overflow
   and signed-zero rules. Handle NaN/infinity/zero cases before the integer path.
   MathF FMA rounds once to binary32, not double FMA followed by a second rounding.
   If an advertised API requires stronger guarantees than native Math supplies,
   implement its defined edge/rounding algorithm in this shard and retain the
   native call only behind a proven equivalent specialization; no unspecified
   numerical-kernel dependency is left to a later architecture decision.
4. Implement Complex algorithms with scaling to avoid spurious overflow/underflow
   and correct branch/NaN/infinity behavior. Generic Complex<T> operations use
   declared numeric dictionaries, not raw Number assumptions.
5. Port vector/matrix/quaternion layouts and algorithms, preserving Single rounding,
   value copy/equality, row/column conventions, transforms and inversion failure.
   Vector<T> hardware acceleration reports the real host capability; scalar
   fallback remains available for the advertised types.
   Freeze MultiplyAddEstimate separately from explicit FusedMultiplyAdd: the
   fused estimate helper uses one final rounding; the unfused Single helper rounds
   the product and then the sum. Bind the selected implementation and its hash in
   LibraryManifest/SemanticContent, not ambient JS hardware detection. Preserve
   the source's reduction order and logical lane width independently. Float32Array
   storage and raw `a*b+c` do not select the correct contract. A software-emulated
   fused result does not imply hardware acceleration is available.
6. Publish independently trimmable mappings and prohibit dead intrinsic paths from
   pulling in a native runtime. Compile-time folding uses the same exact policy.

## Acceptance and cost gates

| Fixture | Expected result |
| --- | --- |
| Math.Round(2.5), Math.Round(-1.5) | 2 and -2 with default midpoint-to-even |
| Math.IEEERemainder(3,2) | -1; native `%` result +1 is incorrect |
| Abs(Int32.MinValue), Clamp with min > max | Correct OverflowException / argument exception |
| Hypot/Complex.Abs at very large/small magnitudes | No unnecessary overflow/underflow from naive squares |
| Complex branch cuts, NaN/infinities, equality versus Equals | Selected .NET value/API behavior |
| Matrix inversion singular/non-singular; quaternion rotations | Correct success flag/result and numeric tolerance/bit policy |
| Vector<T> unsupported hardware instruction | Portable fallback or exact member/profile diagnostic, never illegal host instruction |
| Exact FMA cancellation/subnormal/overflow/signed-zero corpus | One rounding at declared width; BigInt decomposition kernel matches explicit Math/MathF FMA oracle |
| Matrix Multiply under fused and unfused estimate manifests | Each matches its named .NET hardware-control oracle; changing helper policy changes semantic content/cache identity |

Future commands: `dotnet test tests/JavaScript/Math/Math.Tests.csproj -c Release
--disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs --suite math
--configuration Release --require-generated`. Test integral/decimal outputs
exactly, IEEE special cases by bits where the contract permits, and explicitly
document ULP tolerances for platform-dependent transcendental functions.

Use the BCL R2-E17 source-port corpus as a retained reconstruction recipe: 52,243
inputs per generated variant include Complex/Hypot/matrix/FMA plus 9,850 adapted
official SpecialValues inputs. Non-NaN outputs are compared by bits, including
signed zero; NaNs in that corpus compare by classification, so R2-L17 owns the
separate payload/signaling obligations. Two actual oracle controls,
`DOTNET_EnableHWIntrinsic=0` and `DOTNET_EnableAVX=0`, each change 996 matrix
observations among 12,193 comparisons and leave all 10,592 explicit FMA observations
unchanged. The unfused helper passes its own 12,193-input no-hardware oracle.
Do not use an unrecognized environment variable as evidence that fusion was disabled.

Value algorithms must not allocate per element when fixed scalar/typed storage
suffices. Vector operations cannot deep-copy unrelated objects. An Int32 Add
program roots no transcendental/Complex/vector helper. Benchmarks compare the
same scalar/accelerated numerical contract; proposed regression gate is 15% from
the accepted host-specific baseline, after numerical correctness passes.

## Result and review

Record API coverage, kernel/host mappings, accuracy policy, source/test ports and
generated provenance. A native Math call's speed does not prove compatibility.
Shared registry/project/graph changes remain with the coordinator.

## Fourth-round original Memory ReadAsync component

Design `c10-readasync-component-round4.md` records the original component contracts,
completed reference/admission evidence, actual generated execution and separate
result-review gates.

Bind the selected Int32 Min mapping to its exact CoreLib MethodDef 060005dd,
declaring type and raw signature 0002080808. Both inputs and the result retain
Int32 semantics; no Boolean truthiness or untyped-number coercion may replace
zero. The original Read body chooses when to call Min and uses its actual
result for Slice/CopyTo and the retained remainder.

This component's nonnegative byte-window lengths supply only its finite call
evidence. They do not replace the packet's full Int32 boundary, overload,
floating-point or vector acceptance cases. The current route is an exact
RuntimeImplementation mapping, not proof that the official eight-byte CoreLib
method body was compiled or entered in generated code. Any later direct-body
route needs its own original-body import, dependency/verification and actual
result authority without reclassifying the existing mapping evidence.

This appends research evidence and existing acceptance obligations only. Public
declarations, task status, dependency edges and product authorization remain unchanged.

## Fourth-round original official Math managed-body selection

Design `math-min-managed-body-round4.md` records the actual selected framework
body, native reference, independent source/build/admission and generated results.
The required next research direction is automatic BCL batches by shared mechanism;
the prepared batch index is not admitted or executed coverage.

Select only the exact Int32 Min MethodDef 060005dd, raw signature 0002080808, and
original signed <= branch with its two return paths. The complete nine new
definitions cover reversed extrema, signed negative/zero order, equality at both
extrema and zero, and reversed negative values. Full native rows have 19
comparisons each; generated common rows have seven, with physical identity and
typed-result invariants handled separately. Equal outputs do not identify which
equal scalar operand returned. Other overloads, unsigned/floating/NaN/ vector
behavior, JIT body-entry instrumentation and performance remain unclaimed.

Mandatory next batch obligation:

Int32 Min closes the current mechanism probe. Next batch eligible Math methods
with the wider BCL universe. Group signed/unsigned/floating/overflow/NaN/host
needs by mechanism and automatically extend verified support. Preserve exact
definitions/selectors; only a genuinely new underlying mechanism warrants a
minimal separate probe.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Fourth-round automatic BCL batches and reusable mechanisms

Design `bcl-batch-compile-round4.md` records the exact batch authorities and
finite observations for these existing-owner obligations.

Preserve the completed original Int32 Math.Min body and affected Read evidence at their exact published authorities. Future Math members enter the same automatic BCL root queue and shared numeric/runtime mechanism classification as other families. Do not resume a complete independent research workflow for each simple Math method. Create a separate minimal experiment only for a genuinely new underlying issue, retain its first failure, then return immediately to batch validation of every applicable method. No old Math or Read execution is repeated solely to populate a new batch.

This appends research evidence and existing-owner obligations only. Public
declarations, task status, dependency edges and product authorization are unchanged.

## Profile29 target capability and numeric boundaries

The pure-JS target now declares software Vector width 16 bytes, hardware
acceleration false and native integers 64 bits. Exact Count and hardware getter
platform leaves implement that target contract; they do not report the CLR
host's capability or establish SIMD execution. Default-CLR observations actually
show 32 bytes/hardware-true and remain calibration. The hardware-disabled CLR
actually shows 16 bytes/hardware-false and supplies the matching oracle.

The twelve supported primitive element types retain their exact widths; Boolean,
Char and the other tested unsupported legal arguments do not become vector
operands merely because scalar sizes exist. Original support getters remain
managed algorithms. General arithmetic, conversions, Half/Int128 behavior and
checked floating-to-integral conversion keep their independent boundaries.
Continue common mechanisms without translating high-level Vector/Math methods
individually or increasing the retained source-generation count.

## Profile37 exact Double Sqrt platform contract

Select only original CoreLib System.Math.Sqrt 06000596 on owner 0200006b,
Double -> Double, signature 00010d0d, MethodFlags 0096, ImplFlags 1000 and RVA 0.
Producer and Verifier independently prove the exact physical declaration and
actual parameter/attribute metadata. Keep public ManagedIl/InternalCall and null
Body; `scalar.sqrt-f64` version 1 / ABI 0.3 earns Runtime calls, never managed-body
credit. Do not turn Math into an opaque owner or match an ordinary name lookalike.

The declared ES2025-or-newer binary64 contract requires correctly rounded finite
positive roots, signed-zero and positive-infinity preservation, and numeric NaN
for negative nonzero or NaN input. Decode a RawFloat input once and perform the
operation once. A computed NaN gains no payload authority; its raw-bit observation
retains FLOAT_NUMERIC_NAN_BITS_PROFILE. The separate original raw input remains
observable. No MathF/Single, wider Math family, FMA, hardware or payload claim follows.

The 20-case/280-integer scalar gate passes both outputs with 8 generated, 7 invoked
methods, 8 contexts and 20 Runtime Sqrt calls. The ordinary name lookalike invokes
its own managed Sqrt twice and the scalar role zero times. MathF.Sqrt 06000618 still
stops at Producer's InternalCall boundary. Preserve all original prime/collection
callers and their complete branches; bounded Sqrt evidence does not authorize a
high-level prime replacement or product implementation.
