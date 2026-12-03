# Korda-React-01 maintained handoff

Revision **3.58**, 2026-12-02 (America/Los_Angeles).

## Authority and publication state

Continue research in the retained Producer, independent Verifier, public C03
Consumer and shared Runtime. Product code remains read-only. All 75 Plan tasks
stay planned_candidate with implementation_authorized false; task IDs, write
scopes and dependency edges do not change. This update grants no product work,
main merge, deployment or mobile research.

The finite Profile38 gates and independent main-positive/control/boundary reviews
have completed. Accepted38 freezes 152 source/deployed files, 16 unchanged C03 0.3
declaration sources and 58 evidence records. All 75 task packets, the graph and
execution protocol now bind published Profile38
Design [`a905abd9206402c5e6885f425a4cda8acc571fce`](https://github.com/IzuSharp/Korda-Design/tree/a905abd9206402c5e6885f425a4cda8acc571fce/docs/korda-react),
tree `64db19db27c1f93d17c6001149dedeff7c6ba522`. Its exact-head
[Documentation CI run 47034341321](https://github.com/IzuSharp/Korda-Design/actions/runs/47034341321)
succeeded on that exact head. The Design and Plan PRs remain open and unmerged.
Publication records these finite results without accepting the complete combined
request or any separate Profile39 research.

## Profile38 exact cloning contract

The research profile is 38-memberwise-clone; public C03 remains **0.3**, with all
16 declaration sources unchanged. The new role is object.memberwise-clone,
authority korda.platform.bcl, version 1, ABI 0.3. It binds only original CoreLib
Object.MemberwiseClone 06000633, owner 0200006d, signature 20001c, flags 0085 and
ImplFlags 0000. Producer and independent Verifier retain the real FamilyOrAssembly,
ManagedIl, FlagsNone header, 68-byte original IL/locals and NullableContext(1)/
Intrinsic attributes. C03 Body is null; the exact platform leaf gets no generated
or invoked managed-body credit.

Calls remain DirectInstance, one receiver evaluation, zero explicit/type arguments
and Object result, with conservative platform effects. Both exact caller NRE
TypeShape and RuntimeAbi dependencies are required. The helper checks null before
storage inspection. Original Array.Clone 060001f6 and Delegate.Clone 06000412 keep
their seven-byte managed bodies and original IL1 call to MemberwiseClone.

Arrays clone actual descriptors, dimensions and typed element storage. Typed boxes
receive a fresh ownerless cell with the correct value-copy rule. Ordinary objects
require complete closed base/instance-field plans, including inherited/private/
readonly fields. Values copy recursively; references retain identity, including
aliases and self references to the original object. No constructor, cctor or user
hook runs; identity hashes and cached views are not copied. Runtime/host/native
sidecar carriers refuse before ordinary-object fallback. Normal reference fields
may still refer to those objects by identity.

Nominal System.Array gains only the three physical nongeneric upcasts to same-scope,
zero-argument IEnumerable/ICollection/IList identities. Original InterfaceImpl
rows prove those relations; opaque Array metadata, Conversion rules and existing
ArrayRank/Vector/generic branches remain unchanged. RawFloat storage keeps bits
without a numeric-NaN payload promise. Native pointer/MethodTable/GC machinery,
finalizer scheduling and native OOM behavior remain outside this finite contract.

## Actual finite gates

All counts are **per ordinary or compact output**. Prewritten expectations were
not changed after observing CLR or targets.

| Gate | Complete result | Generated / invoked / contexts | Runtime clone |
| --- | --- | --- | ---: |
| Ordinary cloning corpus | 20 cases; 244 Int32 values | 56 / 55 / 60 | 19 |
| Three nominal Array interface upcasts | 3 cases; 31 Int32 values | 3 / 3 / 3 | 0 |
| Direct-null / opaque-carrier boundary | managed NRE; plain carrier refusal; 2 Observe returns / 10 Int32 values | 7 / 7 / 7 | 2 |

Positive-003 is a fresh five-step request/Producer/Verifier/Consumer/JavaScript
chain after the Runtime correction. Its steps exit 0 in 0.616 / 9.631 / 19.771 /
2.271 / 0.967 seconds. Both outputs match the same CLR-calibrated 20/244 vectors,
call original Array.Clone 13 times and ordinary SingleFromBits four times, and
keep managed-clone calls at zero. Independent review joins the exact deployment,
proof, source aggregates and Runtime recipes; it reconstructs the complete Runtime
and all three ordinary/compact module pairs and checks observations and counters.

The Array supplement independently matches CLR and both outputs for 3/31. Its
original assignments contain all three no-Throw nominal conversions, with zero
clone service calls. The present multidimensional cases inspect default-element
arrays and shape, not nonzero multidimensional mutation. The positive box case
uses an ordinary temporary ldobj/box/call path; it does not establish arbitrary
preexisting-box support. Bare Object, scalar boxes and enum boxes have no direct
finite differential witness. Prior Sqrt/RVA/vector gates remain separate historical
results and are not added to new source-body unions.

## Retained failures and bounded corrections

The original CLR fixture retained two Single raw-bit mismatches caused by quieting
already visible before the first raw storage read. A separate three-input diagnostic
isolated literal-input construction; a fresh ordinary NoInlining SingleFromBits
helper then passed all unchanged 20/244 expectations. No exact native JIT stage,
universal literal-NaN behavior or clone-induced quieting is claimed.

Positive-002 first stopped at the no-Throw Array→IEnumerable CONVERSION_TYPE
refusal. Its exact three-interface repair did not relax Conversion checks. The
next downstream chain stopped at B0 LOAD_COPY_BOUNDARY after 17 matching ordinary
cases; compact never started. The Runtime box branch then adopted the existing
type-directed load-copy rule. RuntimeSource changed, so positive-003 used fresh
request/Producer/proof/publication outputs. The old failures remain failed evidence.

## Seven canonical semantic controls

Each control changes exactly one prewritten semantic field or dependency. Original
PEs and origins remain intact; Canonicalize recomputes every affected catalog and
dependency hash before independent Verifier admission.

| Mutation | Exact observed rule |
| --- | --- |
| Invent InternalCall on the physical managed method | PHYSICAL_METHOD_EXECUTION_HEADER |
| Replace the exact clone role | PLATFORM_MEMBER_SOURCE |
| Omit Allocate from clone call effects | PLATFORM_CALL_EFFECTS |
| Duplicate receiver evaluation | PLATFORM_CLONE_CALL_CONTEXT |
| Omit caller NRE TypeShape dependency | MISSING_DEPENDENCY |
| Omit caller NRE RuntimeAbi dependency | MISSING_DEPENDENCY |
| Change the ordinary no-Throw Array upcast to unrelated Node | CONVERSION_TYPE |

All seven match their prewritten rule and full Detail, with all 579 input pins
unchanged. Seven Canonicalize runs take 34.879 seconds in total; seven Verifier runs
take 101.389 seconds. Every negative stops at admission, with zero Consumer or target
runs. The execution audit compares each entire mutated graph with the positive,
then compares canonical rehash differences and exact refusal artifacts. The separate
combined independent review passes all seven controls and complete boundary steps,
with 1,507 distinct file pins unchanged before and after review.

## Target-only Runtime boundary

D0 uses a fresh physical direct call through original Array.Clone with null and
observes managed NullReferenceException from the helper. R0 uses original
Delegate.Clone on an opaque delegate carrier and observes plain
OBJECT_CLONE_UNSUPPORTED_CARRIER. Each is followed by an original managed Observe
call in the same Runtime, giving two complete returns / 10 Int32 values per output.

Array.Clone and Delegate.Clone each run once; both Runtime clone calls fail as
expected, with zero successful clone returns and zero managed-clone calls. Seven and delegate.invoke each run twice,
the cctor once. Every saved step has clean managed/EH
state and both recorded final Runtime snapshots are identical. There are zero CLR target runs;
these probes provide no CLR native-null safety or differential refusal oracle.
Ordinary callvirt null checks in the main fixture are a separate observation.

## Complete-root diagnostic and continuation

The initial Profile38 whole-root attempt retains **1,084 roots, 184 PEs, five
provider families and 891 frozen pins**. Producer exits 2 after **28.115 seconds**
with DISPATCH/CONSTRAINED_INSTANCE_PROFILE in original String.FormatHelper 0600094d.
The diagnostic names unsupported Object/ValueType/Enum constrained boxing fallback;
it does not prove that this concrete call requires boxing. Its actual
chain runs from ICollectionToArray and IGrouping CopyTo through ThrowIfNegative,
ThrowNegative, SR.Format and String.Format. The earlier native-pointer clone
frontier is passed. Original-PE follow-up identifies IL73 constrained
ValueStringBuilder → IL79 callvirt Object.ToString and the existing reuse-slot
override ValueStringBuilder.ToString 060047ba. Those are physical facts, not a new
whole-request or target execution.

This diagnostic uses the initial Profile38 freeze, not the later corrected Runtime
positive. It has zero Verifier, Consumer, CLR and target executions and no accepted
combined publication. The partitioned LINQ baseline remains 1,078 eligible original/
source-generated methods plus six resource adapters. Finite clone gates do not
increase that baseline or establish complete HashSet/LINQ behavior.

Next study common constrained Object-slot dispatch and original override selection
at that call site, with separately bounded boxing cases. Preserve exact receiver/slot/evaluation/effect evidence and all original
formatting and exception paths. Keep shared algorithms and every root/provider;
do not prune error paths or substitute a high-level collection/formatting helper.
Retry only after a material mechanism change and its finite gate. The separately
frozen 9-case/65-integer constrained-object-slot proposal is separate unaccepted
research and has no accepted38 behavioral credit. Its current preparation or
execution state must be read from its own retained handoff.

## Current evidence and recovery

Paths are relative to research/platform-bcl-integration; raw receipts stay outside
the documentation repositories. The accepted38 manifest/index records the existing
passed gates and bounded coverage; it executes no new compiler or target.

| Evidence | Path |
| --- | --- |
| Accepted38 source/deployment/contracts/evidence freeze | checks/accepted-memberwise-clone-v38-source/manifest.json |
| Accepted38 bounded evidence index | checks/memberwise-clone-stage/acceptance-index-001.json |
| Tested corrected deployment | checks/memberwise-clone-stage/revised-deployed-003/manifest.json |
| Exact physical contract | checks/memberwise-clone-stage/memberwise-clone-contract-001.md |
| Unchanged original 20/244 matrix | checks/memberwise-clone-stage/prewritten-cases-001.json |
| Ordinary CLR calibration | checks/memberwise-clone-stage/fixture-proposal-002/clr-001/clr.json |
| Fresh main retained gate | checks/memberwise-clone-stage/positive-003/gate-001/result.json |
| Main proof | checks/memberwise-clone-stage/positive-003/admission-001/proof.json |
| Independent main positive proof/Runtime/AST review | checks/memberwise-clone-stage/positive-003/positive-independent-review-001.json |
| Array supplement actual chain | checks/memberwise-clone-stage/array-upcast-positive-001/chain-review-001.json |
| Array repair independent static review | checks/memberwise-clone-stage/array-upcast-draft-independent-review-001.json |
| Seven canonical control results | checks/memberwise-clone-stage/semantic-controls-002/result.json |
| Complete control execution self-audit | checks/memberwise-clone-stage/semantic-controls-execution-review-002.json |
| Runtime direct-null/carrier boundary | checks/memberwise-clone-stage/runtime-boundary-001/result.json |
| Independent seven-control/complete-boundary review | checks/memberwise-clone-stage/semantic-controls-and-boundary-independent-review-001.json |
| Complete-root first failure | checks/static-abstract-stage/whole-source-closure/profile38-clone-retry/result.json |

Accepted38 manifest SHA256 is
594e67b41ffffda98aa9cb7d34783af82b6c97317a03d9a20c4ab657334047e9.
Its bounded evidence index SHA256 is
f18083965bb70aaa5cc0649464d672e998854638ce40ec2a2fe7d164352c6e87.
They retain the exact tested corrected deployment, unchanged expected observations
and current limits. Package verification remains separate from this Design binding.
Refresh and verify one current inventory and one standalone
Korda_Current_Research.zip with direct SDK, input and reader/tool dependencies;
do not label an older package as accepted38 merely because Design is published.
Removed raw archives and old ZIP overlays are not prerequisites. Keep accepted
sources distinct from any next unaccepted research inside that current package.

Use the retained offline wrapper and fresh result directories for necessary
execution. Select checks from actual changes. This revision binds the verified
Design head before full PR document CI against origin/main and HEAD; current branch-wide selection
includes seven checks and 54 self-tests. Document integrity and publication do not
grant compiler behavior or product implementation authority.
