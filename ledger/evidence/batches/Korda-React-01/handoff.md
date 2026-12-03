# Korda-React-01 maintained handoff

Revision **3.57**, 2026-12-02 (America/Los_Angeles).

## Authority and publication state

Continue research in the retained Producer, independent Verifier, public C03
Consumer and shared Runtime. Product code remains read-only. All 75 Plan tasks
stay `planned_candidate` with `implementation_authorized: false`; dependencies
and exclusive ownership do not change. This update authorizes no product work,
main merge, deployment or mobile research.

All 75 task packets, the graph and execution protocol bind published Profile37
Design [`7742a627efd00dcf9a0c88cd6d0a122100ab2e2c`](https://github.com/IzuSharp/Korda-Design/tree/7742a627efd00dcf9a0c88cd6d0a122100ab2e2c/docs/korda-react),
tree `a44e8d0aac720ba5dc60e078ff45c54d49f5f525`. Its exact-head
[Documentation CI run 47022898322](https://github.com/IzuSharp/Korda-Design/actions/runs/47022898322)
completed successfully. Accepted37 is frozen with 150
source/deployed files, 16 unchanged C03 0.3 sources and 37 evidence pins; all five
independent reviews pass.

## Profile37 exact scalar contract

The research profile is `37-scalar-sqrt`; public C03 remains **0.3**, with all 16
public declaration source files unchanged. Original CoreLib
`System.Math.Sqrt(Double) -> Double` MethodDef 06000596 is the sole new
`scalar.sqrt-f64` version 1 / ABI 0.3 role. Producer and Verifier independently
match owner 0200006b, signature 00010d0d, MethodFlags 0096, ImplFlags 1000,
RVA 0 and actual parameter/attribute metadata. Preserve public ManagedIl plus
InternalCall and null Body. The role has no managed-body execution credit.

The declared ES2025-or-newer binary64 operation preserves signed zero and positive
infinity, correctly rounds finite positive roots and returns numeric NaN for
negative nonzero or NaN input. Raw input payload is separately preserved; a numeric
result gains no NaN payload authority. Original caller dependencies, evaluation
order and conservative platform effects remain intact. Existing readonly-RVA,
Ref ABI, module/field identity, native64, vector and borrow rules continue unchanged.

## Actual gates

All table counts are **per ordinary or compact output**. Prewritten expectations
were not changed after observing CLR or targets.

| Gate | Complete result | Generated / invoked / contexts | Sqrt Runtime calls |
| --- | --- | --- | ---: |
| Scalar numeric | 20 cases; 280 integers | 8 / 7 / 8 | 20 |
| Original CoreLib/source prime algorithms | 58 cases; 342 integers; 4 ArgumentExceptions | 16 / 15 / 15 | 44 |
| Ordinary name lookalike | 2 cases; 2 integers; own managed Sqrt called twice | 2 / 2 / 2 | 0 |
| Numeric-NaN raw-bit boundary | 3 exact refusals; 3 Observe returns; 15 integers | 10 / 9 / 10 | 6 |

The scalar CLR calibration passes 20/280. The original-prime CLR calibration
passes 58/342 plus four exceptions. The prime request has six exact physical roots,
182 providers, zero families and original open Span Length/Item BodyRoots. It
retains all original getter/GetPrime/IsPrime branches, invokes four source-component
definitions and checks every case's dynamic method counts. Each provider's
getter/GetPrime/IsPrime totals are 14/14/25, with two distinct original 288-byte
regions and 14 references per field. Sqrt managed-body calls remain zero.

Prime cases witness table boundaries, negative exceptions, beyond-table search,
modulo-101 exclusion and strict Int32 upper-bound termination. IsPrime(1) keeps
its original true result. Complete original bodies and selected path witnesses
do not measure a branch-edge coverage percentage or accept HashSet/full LINQ.
The prior owned-byte 58-case/3,945-integer corpus is a separate recorded gate.

## Controls and Runtime limits

Two recomputed-hash canonical mutations reach independent semantic rejection:

| Mutation | Actual refusal |
| --- | --- |
| Erase original InternalCall execution flag | `PHYSICAL_METHOD_EXECUTION_HEADER` |
| Replace exact scalar helper role | `PLATFORM_MEMBER_SOURCE` |

Neither mutation reaches Consumer or target execution. The separate MathF.Sqrt
control stops at Producer `HOST_CAPABILITY/INTERNAL_CALL_BODY_BOUNDARY`, with no
negative CLR, Verifier, Consumer or target run. The name lookalike remains an
ordinary managed method and never binds the scalar role.

The Runtime probes read result bits after sqrt(-1), a raw quiet NaN and a raw
signalling NaN. All three reach `FLOAT_NUMERIC_NAN_BITS_PROFILE` as non-Managed
profile refusals. Each is followed by an original managed Observe call in the
same Runtime. Complete vectors preserve cumulative argument counts 2/4/6,
sqrt(4) result bits and the separate raw NaN payload. Across both outputs,
12 saved steps yield six refusals and 30 safe integers. Frames, EH state and
foreign segments are clean after every step; final states agree exactly.
There is no CLR error oracle or numeric-NaN result payload claim.

Independent Verifier, Producer/Consumer/Runtime delta, scalar/control, original-prime
and Runtime-boundary reviews pass. The boundary review checks 658 input pins,
15 physical methods, both complete 391,145-byte Runtime reconstructions and all
six ordinary/compact emitted module files. These reviews preserve the distinction
between generated bodies, invoked definitions, closed contexts and platform calls.

## Complete-root diagnostic and continuation

The `profile37-sqrt-retry` attempt retains **1,084 roots, 184 PEs, five provider
families and 885 frozen pins**. Producer exits 2 after **31.218 seconds** at
`UNKNOWN/PROFILE_REFUSED`, rejecting the `System.Object* _ptr` field reached by:

`Any 0600000a → GetCount 06000229 → HashSet .ctor 0600a3c4 →
ConstructFrom 0600a3c7 → Array.Clone 060001f6 → Object.MemberwiseClone 06000633 →
ObjectHandleOnStack.Create 060082da`.

The prior Sqrt frontier is passed. This complete request has zero Verifier,
Consumer, CLR and target executions and no accepted combined publication.
The partitioned LINQ baseline remains 1,078 eligible original/source-generated
methods plus six resource adapters. Its counts are not increased by the finite
prime gate.

Next investigate the general object-cloning/platform-storage contract under the
established shared-algorithm/JS-platform split. CoreCLR-specific internals may use
exact JS platform implementations; reproducing native pointers, MethodTable or GC
machinery is not a prerequisite. Preserve shared collection/LINQ algorithms, their
dependencies and every root/provider. The refusal grants no arbitrary pointer
storage, high-level HashSet replacement or branch pruning.

## Current evidence and recovery

Paths are relative to `research/platform-bcl-integration`; raw receipts stay
outside the documentation repositories.

| Evidence | Path |
| --- | --- |
| Accepted37 source/deployment/contracts/evidence freeze | `checks/accepted-scalar-sqrt-v37-source/manifest.json` |
| Accepted37 evidence index | `checks/scalar-sqrt-stage/acceptance-index-001.json` |
| Frozen scalar matrix | `checks/scalar-sqrt-stage/prewritten-matrix-001.json` |
| Scalar positive retained gate | `checks/scalar-sqrt-stage/positive-001/gate-001/result.json` |
| Independent Producer/Consumer/Runtime delta review | `checks/scalar-sqrt-stage/scalar-sqrt-producer-consumer-runtime-independent-review-001.json` |
| Independent Verifier review | `checks/scalar-sqrt-stage/scalar-sqrt-verifier-independent-review-001.json` |
| Independent positive/control review | `checks/scalar-sqrt-stage/scalar-sqrt-positive-controls-independent-review-001.json` |
| Canonical semantic controls | `checks/scalar-sqrt-stage/semantic-controls-001/result.json` |
| MathF/lookalike controls | `checks/scalar-sqrt-stage/admission-controls-001/execution-001/result.json` |
| Original prime gate | `checks/scalar-sqrt-stage/original-prime-algorithms/gate-001/result.json` |
| Independent original-prime audit | `checks/scalar-sqrt-stage/original-prime-algorithms/independent-fixture-review-001.json` |
| Numeric-NaN Runtime boundary | `checks/scalar-sqrt-stage/runtime-boundary-001/result.json` |
| Independent Runtime boundary review | `checks/scalar-sqrt-stage/scalar-sqrt-runtime-boundary-independent-review-001.json` |
| Complete-root first failure | `checks/static-abstract-stage/whole-source-closure/profile37-sqrt-retry/result.json` |

Accepted37 manifest SHA256:
`8f882f4ec0e05b0f29e0bc2bb1f0a24442f72c367e217582d41f0b5369e5c4cc`.
Its evidence index SHA256 is
`cc8882bf1d0d8d15aa4139607777bb40a5bb5f8a2fd8cf49282b5adf627bbe30`.
The snapshot freezes the actual accepted bounded profile; direct SDK and JavaScript
dependencies remain explicit. Package completion and hashes are recorded separately
after verification.

Recovery uses one current inventory and one standalone `Korda_Current_Research.zip`
with current source/deployment, contracts, original PEs, unchanged expected data,
oracles, proofs, outputs and direct reader/tool requirements. Superseded archives
and old ZIP overlays are not prerequisites. Record final package hashes only
after verification. Keep the accepted baseline distinct from any next research
draft inside the current package.

Use the retained offline wrapper and fresh result directories for necessary
execution. Select validation from actual changes and retain exact source/proof
correspondence. Bind the final published Design head before the full PR document
router against `origin/main` and `HEAD`; its current branch-wide gate selects
seven checks and 54 self-tests. Integrity and document CI do not grant behavioral
acceptance or product authority.
