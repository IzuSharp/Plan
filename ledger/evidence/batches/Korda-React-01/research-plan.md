# Korda-React-01 research and delivery plan

Revision **3.56**, 2026-12-02 (America/Los_Angeles).

## Authority and current binding

Continue compiler/library research in the retained Producer, independent
Verifier, public C03 Consumer and shared Runtime. Official shared BCL algorithms
and ordinary assemblies use one static IL/IR route. Product implementation,
main-branch merges, deployment and mobile research remain outside scope. All 75
product tasks stay `planned_candidate`; `implementation_authorized` stays false.

The published Design binding is
[`a92daf473d79ccd084dbc4f40aa86bbc4ba2d671`](https://github.com/IzuSharp/Korda-Design/tree/a92daf473d79ccd084dbc4f40aa86bbc4ba2d671/docs/korda-react),
tree `75e75f4266a271483c5ea8a32acc9113c87dec8a`. The graph, all 75 task packets
and the execution protocol bind this exact Profile36/C03 0.3 revision. Its
[Documentation CI](https://github.com/IzuSharp/Korda-Design/actions/runs/47018286543)
passed. Positive, control, late source/deployment, original-getter and
Runtime-boundary independent reviews all pass. Accepted36 is frozen with 148
source/deployed files, 16 C03 0.3 declaration sources and 43 evidence pins.

Task identities, statuses, write scopes and dependency edges are unchanged:
74 start edges, 438 acceptance edges, 506 distinct combined edges, and maximum
prerequisite depth 20 nodes / 19 edges. These properties grant no product authority.

## Current shared contract

Public C03 **0.3** adds `FieldOperand(FieldReference)` as an explicit,
non-evaluating metadata operand. The contract is not a private token string or
an ordinary field value. Carry the new public schema and contract hashes through
Producer, Verifier and Consumer together.

- Independently prove the exact original `ldtoken FieldDef; CreateSpan<T>` site,
  helper and constructor metadata/IL, adjacency, control flow and EH region.
  Project the readonly data reference, independently derived floor count and
  original managed `ReadOnlySpan<T>(ref T, int)` constructor with exact origins,
  argument/evaluation order and consuming-site dependencies.
- Prove complete original bytes and every provider FieldRVA extent against the
  physical PE, virtual section, raw section and file bounds. Reject unknown,
  overlapping or writable storage and misaligned selected element views. Keep
  original layout, legal packing and a positive blob extent no greater than 16 MiB. An empty explicit
  blob is metadata only, including its real physical absence of fields, methods,
  MethodImpl rows and initialization.
- Preserve scoped module/field identity, nominal element type, module lifetime
  and readonly rights. The explicit Ref ABI witness permits the original
  constructor binding; it grants no writable capability. Cache equal bytes from
  different modules as distinct regions. Ordinary blob values, locals, parameters,
  returns and executable receiver participation remain unsupported.
- Keep the readonly RVA codec separate from ordinary raw storage. Retain exact
  scalar/native64/RawFloat representation, canonical Boolean and nominal integral
  enum rules, finite formation bounds and complete-width access checks. Do not
  add arbitrary reference/aggregate storage or cross-field address movement.
- Preserve original getter, Span, collection, HashHelpers and LINQ algorithms.
  Projected CreateSpan/GetSpanDataFrom helpers receive no managed-body execution
  credit. Generated definitions, invoked definitions, contexts, Runtime calls and
  branch observations remain separate evidence categories.

The existing native64 byte-offset, certified-vector, ordinary borrow, readonly
write and exception contracts continue to apply. Owner packets specify the
acceptance obligations; detailed design belongs in Korda-Design.

## Current finite results

All counts below are **per ordinary or compact JavaScript output**, unless a
physical union is explicitly named. Prewritten complete expectations are unchanged.

| Gate | Complete observations | Managed definitions / contexts | RVA evidence |
| --- | --- | --- | --- |
| Ordinary RVA corpus | 18 roots; 36 cases; 1,000 Int32 values | 51 generated; 48 invoked; 139 contexts | 70 materializations; 11 regions; 18 typed views |
| Separately authored PE corpus | 11 roots; 22 cases; 378 Int32 values | 37 generated; 34 invoked; 92 contexts | 22 materializations; 11 regions; 11 typed views |
| Original CoreLib/source getters | 2 roots; 4 cases; 292 Int32 values | 6 generated; 5 invoked; 5 contexts | 4 materializations; two distinct 288-byte regions |
| Affected owned-byte-offset corpus | 58 cases; 3,945 Int32 values | 148 generated; 30 invoked; 147 contexts | Original corpus and expectations retained |
| Separate Runtime boundary | 7 refusals plus 7 Observe returns; 224 Int32 values | 16 generated; 15 invoked; 26 contexts | Complete state after each refusal; clean frames/EH |

The two positive RVA corpora have a **74 generated / 71 invoked physical
MethodDef union**. Their 58 cases contain **1,378** integers; they are distinct
from the affected 58-case/3,945-integer corpus. Do not sum per-publication contexts
or duplicate physical definitions into a new coverage claim. The ordinary CLR
baseline is an unchanged selection of the recorded 50-case CLR run; selecting
36 cases did not create another CLR execution.

The original getter gate invokes CoreLib `0600a059` and source `060001bb`, then
observes all 72 table elements and Length through original managed Span methods.
It adds exactly **one source definition generated and invoked**, with two
separate original field identities. It does not execute GetPrime, IsPrime,
HashSet or the complete LINQ component.

Six rehashed canonical controls reach five semantic refusals and one explicit
profile refusal. Direct and cross-DLL readonly writes produce two separate
Producer refusals. Neither control family reaches Consumer or targets. The
seven valid-source Runtime boundary probes have no CLR execution or CLR error
oracle credit. Positive physical/output, canonical/readonly control, late
source/deployment, original-getter and Runtime-boundary independent reviews pass.
The accepted36 freeze records those actual gates; a file freeze alone grants no
additional behavioral acceptance.

## Real complete-root frontier

One Profile36 RVA Producer attempt retains **1,084 roots, 184 PEs and five
provider families**, with **879 frozen pins**. It stops after **28.767 seconds**
at `HOST_CAPABILITY/INTERNAL_CALL_BODY_BOUNDARY`, exact original
`System.Math.Sqrt` MethodDef `06000596`, reached from original
`GetPrime 0600a05b` and `IsPrime 0600a05a` at IL 7.

That attempt has zero Verifier, Consumer, CLR and JavaScript target executions;
it is not an accepted single publication. The historical partitioned LINQ result
remains 1,078 eligible original/source-generated methods plus six resource
adapters. No whole-source execution or branch coverage follows from these counts.

Continue the exact low-level Sqrt physical and numerical contract study. The
original declaration has RVA 0 and InternalCall; it is a platform boundary with
no managed body. The separate Profile37 Sqrt draft is **not accepted** by this update.
Keep GetPrime and IsPrime as original algorithms, including every branch and
dependency. Retry the unchanged complete request only after a material shared
mechanism change and its finite acceptance gate.

## Ownership, validation and recovery

The existing owners are JS-BCL, JS-STATIC-IL-IMPORT, JS-IR, JS-LOWERING,
JS-LOCATIONS, JS-MEMORY-SPANS, JS-NUMERICS, JS-TYPE-DISPATCH, JS-VALIDATION,
JS-LINQ and JS-EXCEPTIONS. Their current task obligations add the RVA contract
without changing exclusive product paths or dependency gates. Coordinate one
source/deployment build; keep source authors and independent evidence review
separate where practical. Choose regressions from the actual diff, not an
unrelated historical suite replay.

Keep one current inventory and one standalone `Korda_Current_Research.zip` with
its checked manifest and direct tool/input dependencies. Superseded raw archives
and old ZIP chains were removed at the user's request. They are not prerequisites
for current recovery. Record package hashes only after the package exists and is
verified; current results do not prove that packaging has completed.

Maintain contracts, concise plans and conclusions in the documentation repos.
Keep temporary source, logs, binaries and execution receipts outside them. Run
only the existing document checks selected by the actual diff, review exact
Design/task bindings, and publish the authorized documentation. Document CI
proves document integrity, not compiler behavior or product acceptance. The
[handoff](handoff.md) identifies the current evidence and remaining gates.
