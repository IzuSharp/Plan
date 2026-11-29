# JS-MATH — implement mathematical BCL algorithms and vector values

Status: `planned_candidate`; `implementation_authorized: false`.

## Fixed outcome and dependencies

Implement JS-C05 version 0.1.0 from Design `35a2f96fd5d0f567671989b9daf4d0eb426846ad`, target profile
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
Record which route each member uses and preserve MIT notices on ports.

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

Future commands: `dotnet test tests/JavaScript/Math/Math.Tests.csproj -c Release
--disable-build-servers` and `node tests/JavaScript/Conformance/run.mjs --suite math
--configuration Release --require-generated`. Test integral/decimal outputs
exactly, IEEE special cases by bits where the contract permits, and explicitly
document ULP tolerances for platform-dependent transcendental functions.

Value algorithms must not allocate per element when fixed scalar/typed storage
suffices. Vector operations cannot deep-copy unrelated objects. An Int32 Add
program roots no transcendental/Complex/vector helper. Benchmarks compare the
same scalar/accelerated numerical contract; proposed regression gate is 15% from
the accepted host-specific baseline, after numerical correctness passes.

## Result and review

Record API coverage, kernel/host mappings, accuracy policy, source/test ports and
generated provenance. A native Math call's speed does not prove compatibility.
Shared registry/project/graph changes remain with the coordinator.
