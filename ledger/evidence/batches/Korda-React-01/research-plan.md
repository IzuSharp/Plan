# Korda-React-01 research and delivery plan

Revision **3.57**, 2026-12-02 (America/Los_Angeles).

## Authority and current binding

Continue compiler/library research in the retained Producer, independent
Verifier, public C03 Consumer and shared Runtime. Official shared BCL algorithms
and ordinary assemblies use one static IL/IR route. Product implementation,
main-branch merges, deployment and mobile research remain outside scope. All 75
product tasks stay `planned_candidate`; `implementation_authorized` stays false.

The graph, all 75 task packets and execution protocol bind published Profile37
Design [`7742a627efd00dcf9a0c88cd6d0a122100ab2e2c`](https://github.com/IzuSharp/Korda-Design/tree/7742a627efd00dcf9a0c88cd6d0a122100ab2e2c/docs/korda-react),
tree `a44e8d0aac720ba5dc60e078ff45c54d49f5f525`. Its exact-head
[Documentation CI run 47022898322](https://github.com/IzuSharp/Korda-Design/actions/runs/47022898322)
completed successfully. Accepted37 freezes 150
source/deployed files, 16 unchanged C03 0.3 declaration sources and 37 evidence
pins; all five independent reviews pass.

Task identities, statuses, write scopes and dependency edges remain unchanged:
74 start edges, 438 acceptance edges, 506 distinct combined edges, and maximum
prerequisite depth 20 nodes / 19 edges. Document changes grant no product authority.

## Current shared contract

Public C03 remains **0.3** and all 16 declaration source files are unchanged.
Profile36's explicit FieldOperand, complete original readonly-RVA proof,
metadata-only blobs, module-lived Ref ABI witness and original managed Span
construction remain in force. Profile37 introduces one exact platform role
through the existing method/runtime contracts.

- Match original CoreLib `System.Math.Sqrt(Double) -> Double` independently in
  Producer and Verifier: MethodDef 06000596, owner 0200006b, signature 00010d0d,
  MethodFlags 0096, ImplFlags 1000, RVA 0, exact original parameter and attribute
  metadata. Keep public ManagedIl/InternalCall metadata and null Body. Ordinary
  names or another physical provider do not select this role.
- Use `scalar.sqrt-f64`, authority `korda.platform.bcl`, version 1, ABI 0.3,
  with the existing conservative platform effects. Preserve original call-site
  dependencies, argument evaluation order, typed Double values and nongeneric
  static context. Decode RawFloat once and evaluate the scalar operation once.
- Require the ES2025-or-newer binary64 square-root contract: correctly rounded
  finite positive results, both signed zeros and positive infinity retained,
  and numeric NaN for negative nonzero or NaN inputs. No managed arithmetic
  exception or NaN sign/payload promise is invented. A numeric NaN result still
  refuses raw-bit observation with `FLOAT_NUMERIC_NAN_BITS_PROFILE`; a separate
  original RawFloat source retains its exact bits.
- Keep original getters, GetPrime, IsPrime, Span and collection callers as complete
  managed bodies. Sqrt and projected CreateSpan/GetSpanDataFrom receive no managed
  body credit. MathF/Single, other Math overloads, SIMD and native payload behavior
  retain independent boundaries.

Detailed rationale belongs in Design. The owners below carry these exact
obligations through their existing product scopes when implementation is authorized.

## Actual finite results

Counts are **per ordinary or compact JavaScript output**. Each gate retains its
own original inputs, unchanged prewritten expectations and exact proof/source pins.

| Gate | Complete observations | Generated / invoked / contexts | Runtime Sqrt |
| --- | --- | --- | ---: |
| Scalar numeric corpus | 20 cases; 280 Int32 values | 8 / 7 / 8 | 20 |
| Original prime algorithms | 6 roots; 58 cases; 342 Int32 values; 4 ArgumentExceptions | 16 / 15 / 15 | 44 |
| Ordinary name lookalike | 2 cases; 2 Int32 values | 2 / 2 / 2 | 0 |
| Numeric-NaN raw-bit boundary | 3 refusals; 3 Observe returns; 15 Int32 values | 10 / 9 / 10 | 6 |

The scalar matrix has 14 exact non-NaN result-bit cases and six NaN classification
cases. CLR calibrates the same 20/280 observations. The original prime CLR gate
passes its unchanged 58/342 plus four exceptions; reflection only resolves and
binds typed host delegates, and that observer assembly never enters the target.

The prime gate requests 182 exact providers and zero families. It executes both
original getter/GetPrime/IsPrime triples and original managed Span Length/Item
reads. Four source-component definitions are generated and invoked. Per provider,
getter/GetPrime/IsPrime calls are 14/14/25; each table retains its distinct 288-byte
RVA region and materializes 14 references. The 44 Sqrt calls are Runtime calls,
with zero managed Sqrt calls. Cases cover table hits, negative exceptions,
beyond-table search, the original modulo-101 exclusion and strict Int32 upper
bound. IsPrime(1) retains the original true result. These are selected behavioral
witnesses with complete original bodies, not numeric branch-edge coverage.

Two recomputed-hash canonical controls reject erased InternalCall metadata at
`PHYSICAL_METHOD_EXECUTION_HEADER` and a substituted role at
`PLATFORM_MEMBER_SOURCE`. Neither reaches Consumer or targets. MathF.Sqrt 06000618
stops at Producer `HOST_CAPABILITY/INTERNAL_CALL_BODY_BOUNDARY`, with no negative
CLR or downstream run. The ordinary name lookalike invokes its own managed Sqrt
twice and makes zero scalar-role calls.

The three NaN boundary probes are target-only profile refusals, without a CLR
error oracle. The same Runtime then returns complete safe vectors with cumulative
argument counts 2, 4 and 6, sqrt(4) bits and the unchanged separate raw NaN input.
Every step has clean frames/EH. Twelve saved steps across both outputs yield six
refusals and 30 integers. Independent scalar/control, Verifier, original-prime and
boundary reviews pass, including complete Runtime reconstruction and output joins.
No new union is added to earlier source counts; the older 58-case/3,945-integer
owned-byte corpus remains separate historical evidence.

## Real complete-root frontier

The Profile37 Producer retry keeps **1,084 roots, 184 PEs, five provider families
and 885 frozen pins**. Only scope, mechanism revision and current Runtime source
pins change. After **31.218 seconds**, it stops with `UNKNOWN/PROFILE_REFUSED` on
`System.Object* _ptr` storage in ObjectHandleOnStack. Its exact dependency chain is:

`Any 0600000a → GetCount 06000229 → HashSet .ctor 0600a3c4 →
ConstructFrom 0600a3c7 → Array.Clone 060001f6 → Object.MemberwiseClone 06000633 →
ObjectHandleOnStack.Create 060082da`.

That request has zero Verifier, Consumer, CLR or JavaScript executions and no
accepted single publication. Passing Sqrt moves the original dependency frontier;
it does not establish cloning, pointer-containing structs or complete LINQ.
The partitioned baseline stays 1,078 eligible original/source-generated methods
plus six resource adapters.

Investigate the general object-cloning/platform-storage contract next, following
the established shared-algorithm/JS-platform split. Exact JS platform
implementations may replace CoreCLR-specific internals; native pointer, MethodTable
and GC machinery need not be ported before that architectural judgment. Preserve
shared collection/LINQ algorithms and the complete request. Do not admit arbitrary
raw object-pointer fields as ordinary typed storage, replace a HashSet algorithm,
prune branches or drop roots. Retry only after a material shared mechanism change
and its finite gate.

## Ownership, validation and recovery

JS-MATH and JS-NUMERICS own the exact scalar semantics and value/bit distinctions.
JS-BCL owns physical platform routing and the next complete closure boundary.
JS-STATIC-IL-IMPORT and JS-IR preserve original metadata, complete bodies, origins,
evaluation order and independent physical proof. JS-LINQ retains the original
algorithms and complete request. JS-VALIDATION owns exact observations, separated
refusal domains, current source/proof correspondence and independent audit.
Existing readonly-data/location owners retain their accepted36 obligations.

Keep one current inventory and one standalone `Korda_Current_Research.zip` with
its checked manifest and direct tool/input dependencies. Superseded raw archives
and old ZIP chains were removed at the user's request. They are not prerequisites
for recovery. Record final accepted and package hashes only after those artifacts
exist and are verified; this draft does not claim packaging complete.

Maintain concise contracts, plans and conclusions in the documentation repos.
Keep temporary source, logs, binaries and execution receipts outside them. After
exact Design rebinding, run the full PR router against `origin/main` and `HEAD`,
not only the last commit. Current branch-wide selection includes seven checks and
54 self-tests. Document CI establishes document integrity, not compiler behavior
or product acceptance. The [handoff](handoff.md) records current evidence.
