# Korda-React-01 research and delivery plan

Revision **3.58**, 2026-12-02 (America/Los_Angeles).

## Authority and current binding

Continue compiler/library research in the retained Producer, independent
Verifier, public C03 Consumer and shared Runtime. Official shared BCL algorithms
and ordinary assemblies use one static IL/IR route. Product implementation,
main-branch merges, deployment and mobile research remain outside scope. All 75
product tasks stay `planned_candidate`; `implementation_authorized` stays false.

Profile38's finite gates and accepted source/evidence freeze have completed. The
graph, all 75 task packets and execution protocol now bind published Profile38 Design
[`a905abd9206402c5e6885f425a4cda8acc571fce`](https://github.com/IzuSharp/Korda-Design/tree/a905abd9206402c5e6885f425a4cda8acc571fce/docs/korda-react),
tree `64db19db27c1f93d17c6001149dedeff7c6ba522`. Its exact-head
[Documentation CI run 47034341321](https://github.com/IzuSharp/Korda-Design/actions/runs/47034341321)
succeeded. Accepted38 pins the tested corrected deployment: 152 source/deployed
files, 16 unchanged C03 0.3 declaration sources and 58 evidence records. Freezing
these existing results caused no new compiler or target execution.

Task identities, statuses, write scopes and dependency edges remain unchanged:
74 start edges, 438 acceptance edges, 506 distinct combined edges, and maximum
prerequisite depth 20 nodes / 19 edges. Document changes grant no product authority.

## Current shared contract

Public C03 remains **0.3** and all 16 declaration source files are unchanged.
Readonly-RVA/Ref ABI, scalar Sqrt, numeric/RawFloat, native64 and vector contracts
continue in force. Profile38 uses the existing method/runtime contracts for one
exact CoreCLR-specific platform boundary.

- Match original CoreLib `Object.MemberwiseClone` independently in Producer and
  Verifier: owner 0200006d, MethodDef 06000633, MethodFlags 0085 (FamilyOrAssembly),
  ImplFlags 0000, signature 20001c, original 68-byte IL/locals and both real method
  attributes. Preserve public ManagedIl, FlagsNone and null Body. Bind only
  `object.memberwise-clone`, authority `korda.platform.bcl`, version 1, ABI 0.3.
- Keep a DirectInstance call with one receiver evaluation, zero explicit/type
  arguments, Object result and the usual Read/Write/Allocate/Throw/TypeInitialization
  platform effects. Require the original caller's exact NullReferenceException
  TypeShape and RuntimeAbi dependencies. The helper checks null itself; an ordinary
  callvirt null check alone does not establish that direct-call behavior.
- Admit arrays from their actual element/rank/vector/length/bounds descriptor,
  typed boxes from their typed cell and ordinary objects from complete closed
  base/instance-field plans. Copy values recursively and references by identity;
  preserve private/readonly/inherited fields, reference aliases and self references.
  Allocate fresh storage without constructors, type initializers, user hooks,
  identity hashes or copied view caches. Reject runtime/host sidecar carriers before
  ordinary object fallback; a normal reference field may still point to one.
- Admit nominal System.Array upcasts only to the three exact same-scope,
  zero-argument nongeneric IEnumerable/ICollection/IList identities independently
  confirmed by original InterfaceImpl rows. Keep ordinary no-Throw conversions,
  opaque Array metadata and existing ArrayRank/Vector/generic rules unchanged.
  An unrelated target must still reject at CONVERSION_TYPE.

Original Array.Clone/Delegate.Clone and shared collection/LINQ methods keep their
complete managed IL. The platform leaf receives no managed-body credit. RawFloat
storage copies preserve bits without giving numeric NaN a payload guarantee.
No arbitrary pointer/MethodTable/GC admission, finalizer scheduling, native OOM or
new lifecycle guarantee follows. Detailed rationale belongs in Design.

## Actual finite results

Counts are **per ordinary or compact JavaScript output**. Every gate retains
complete prewritten observations and exact original-input/proof/source pins.

| Gate | Complete observations | Generated / invoked / contexts | Runtime clone |
| --- | --- | --- | ---: |
| Ordinary cloning corpus | 20 cases; 244 Int32 values | 56 / 55 / 60 | 19 |
| Nominal Array interface upcasts | 3 cases; 31 Int32 values | 3 / 3 / 3 | 0 |
| Direct-null and opaque-carrier boundary | managed NRE; plain carrier refusal; 2 Observe returns / 10 Int32 values | 7 / 7 / 7 | 2 |

The main CLR and both JavaScript outputs match all 20/244 observations. Each output
calls original Array.Clone 13 times and the ordinary NoInlining SingleFromBits
helper four times. Cases observe actual array shape, values and reference aliases,
complete object fields, value copies, temporary boxes, RawFloat storage, lifecycle
counters and an ordinary name lookalike. The present multidimensional observations
use default elements; they do not establish nonzero multidimensional element
mutation. The box fixture reaches the service through ordinary ldobj/box/call;
it does not establish arbitrary preexisting-box support. Bare Object, scalar boxes
and enum boxes have no direct finite differential witness.

The Array supplement matches CLR and both outputs for 3/31, with all three original
nongeneric assignments represented as no-Throw conversions. It invokes three
managed definitions/contexts and makes zero clone service calls. These results do
not widen generic interface admission or general assignability.

The separate boundary gate has four target calls across three root definitions
per output. D0 directly enters original
Array.Clone with null, reaches the helper's managed NullReferenceException and
then a complete Observe vector. R0 enters original Delegate.Clone and receives
plain OBJECT_CLONE_UNSUPPORTED_CARRIER, followed by another complete Observe vector.
Array.Clone and Delegate.Clone each run once; both Runtime clone calls fail as
expected, successful clone returns are zero and managed clone never runs. Seven runs twice, the cctor once; each step
has clean Runtime/EH
state and both recorded final Runtime snapshots agree. These are target-only probes with zero
CLR target runs, not differential null-safety or opaque-carrier oracles.

## Corrections and semantic controls

The first CLR fixture retained a Single signalling-NaN quieting mismatch already
present before the first raw storage observation. A separate bounded diagnostic
isolated the literal-input construction path. A fresh ordinary NoInlining helper
then passed the unchanged 20/244 matrix; no expectation was rewritten and no
universal literal-NaN or exact JIT-stage claim is made.

The initial target chain retained a Verifier refusal at the original nominal
Array→IEnumerable conversion. The exact three-interface assignability repair left
Conversion rules unchanged. The next chain retained a boxed value-copy refusal;
the helper was corrected to use the existing type-directed load-copy rule. Because
RuntimeSource changed, positive-003 regenerated the full request/Producer/proof/
publication chain. Its complete success does not overwrite either earlier failure.

Seven single-cause canonical controls keep original PEs/origins intact and recompute
all affected catalogs/dependency hashes before independent Verifier admission:
physical-header invention, role substitution, omitted Allocate effect, duplicate
receiver evaluation, omitted NRE TypeShape, omitted NRE RuntimeAbi and an unrelated
Array-upcast target. All seven hit their prewritten semantic rules/details, with
579 frozen input pins unchanged and no negative Consumer or target execution.
The main positive's independent review reconstructs the complete Runtime and all
three ordinary/compact module pairs and checks every observation/counter. The
combined independent review also verifies all seven controls and complete boundary
steps, with 1,507 distinct file pins unchanged. Accepted38 records these bounded
results and limitations. This Plan revision binds their published Design above;
document publication does not widen their finite execution scope.

## Real complete-root frontier

The initial Profile38 Producer-only diagnostic retains **1,084 roots, 184 PEs,
five provider families and 891 frozen pins**. After **28.115 seconds** it stops with
`DISPATCH/CONSTRAINED_INSTANCE_PROFILE` in original String.FormatHelper 0600094d.
The diagnostic text names Object/ValueType/Enum constrained boxing fallback; it
does not prove this concrete call requires boxing. The actual chain is:

`ICollectionToArray 0600012b → ICollection<IGrouping>.CopyTo 0600018a →
ThrowIfNegative<Int32> 06000bf1 → ThrowNegative<T> 06000be8 →
SR.Format 06002040 → String.Format 06000944 → String.FormatHelper 0600094d`.

Physical follow-up identifies IL73 constrained ValueStringBuilder and IL79 callvirt
Object.ToString, with original reuse-slot override ValueStringBuilder.ToString
060047ba. The next mechanism must preserve original override selection through
the common constrained Object-slot contract. These physical facts add no new
whole-request or target execution.

That request has zero Verifier, Consumer, CLR or target executions and no accepted
combined publication. It used the initial Profile38 freeze; the corrected Runtime
positive is a separate finite gate. The partitioned baseline stays 1,078 eligible
original/source-generated methods plus six resource adapters.

Study common constrained Object-slot dispatch and original override selection at
that exact call site, with separately bounded boxing cases, before a further retry. Preserve receiver evaluation, typed values, exact
slots, effects and exception/formatting paths. Keep shared collection/LINQ
algorithms, original dependencies and the complete root/provider request. Do not
replace a high-level algorithm, prune the failing error path or count finite clone
results as full LINQ. Retry only after a material shared mechanism change and its
finite gate. A separate 9-case/65-integer constrained-object-slot proposal is frozen
as unaccepted research and has no accepted38 behavioral credit. Its own retained
handoff records subsequent preparation and execution.

## Ownership, validation and recovery

JS-BCL owns exact platform routing and complete closure accounting. JS-TYPE-DISPATCH
and JS-LOCATIONS own actual descriptors, complete field evidence, typed value copies
and carrier exclusions. JS-EXCEPTIONS owns direct-helper NRE dependencies and clean
post-refusal state. JS-STATIC-IL-IMPORT and JS-IR preserve original headers, bodies,
origins and evaluation order; JS-LINQ preserves the algorithms and complete request.
JS-VALIDATION owns complete observations, canonical controls and independent proof/
Runtime/AST review. Existing scalar/readonly-data owners retain earlier obligations.

Refresh and verify one current inventory and one standalone Korda_Current_Research.zip
with current source, original inputs, expectations, proof/output records and
direct reader/tool dependencies. Design publication alone does not make an older
package an accepted38 recovery artifact. Removed historical raw archives and old ZIP
chains are not recovery prerequisites. Record final accepted/package hashes only
after verification. Temporary source, logs, binaries and receipts stay outside
the documentation repos; the maintained documents hold concise conclusions.

With this published Design binding, run the full PR router against origin/main and HEAD,
not only the last commit. Current branch-wide selection includes seven checks and
54 self-tests. Document CI establishes document integrity, not compiler behavior
or product acceptance. The [handoff](handoff.md) records current evidence.
