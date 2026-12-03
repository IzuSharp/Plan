# Korda-React-01 maintained handoff

Revision **3.56**, 2026-12-02 (America/Los_Angeles).

## Authority and publication state

Continue research in the retained Producer, independent Verifier, public C03
Consumer and shared Runtime. Product code remains read-only. All 75 Plan tasks
stay `planned_candidate` with `implementation_authorized: false`; dependencies
and exclusive ownership do not change. This update authorizes no product work,
main merge, deployment or mobile research.

The current published Design binding is
[`a92daf473d79ccd084dbc4f40aa86bbc4ba2d671`](https://github.com/IzuSharp/Korda-Design/tree/a92daf473d79ccd084dbc4f40aa86bbc4ba2d671/docs/korda-react),
tree `75e75f4266a271483c5ea8a32acc9113c87dec8a`. The graph, all 75 packets and
execution protocol bind it. Exact-head
[Documentation CI run 47018286543](https://github.com/IzuSharp/Korda-Design/actions/runs/47018286543)
passed. Positive, canonical/readonly control, late source/deployment,
original-getter and Runtime-boundary independent reviews all pass. The exact005
accepted36 freeze records 148 source/deployed files, 16 C03 0.3 declaration
sources and 43 evidence pins.

## Profile36 contract and finite acceptance

The current research profile is `36-rva-readonly-data`, with public C03 **0.3**.
Its explicit `FieldOperand(FieldReference)` names metadata without evaluating a
field. Producer and Verifier separately reconstruct the original adjacent
`ldtoken FieldDef; RuntimeHelpers.CreateSpan<T>` pattern, every original byte,
complete provider RVA interval census, real metadata/layout and full PE bounds.
The projection retains a module-lived readonly reference, independent floor
count and the original managed `ReadOnlySpan<T>(ref T, int)` constructor.

The Ref ABI witness permits that original binding without granting write rights.
Blob declarations have positive original extents no greater than 16 MiB and
remain metadata only, preserving their physical layout and absence of ordinary
executable contents. Scoped module/field identity determines
storage; equal content is not shared across original fields. Formation, complete
access width, nominal element identity and readonly capabilities remain checked.
No projected CreateSpan/GetSpanDataFrom helper receives managed-body credit.

| Current gate, per JavaScript output | Complete result | Generated / invoked / contexts |
| --- | --- | --- |
| Ordinary RVA | 18 roots; 36 cases; 1,000 integers; 70 RVA materializations; 11 regions; 18 views | 51 / 48 / 139 |
| Separately authored PE | 11 roots; 22 cases; 378 integers; 22 materializations; 11 regions; 11 views | 37 / 34 / 92 |
| Original getters | 4 cases; 292 integers; 4 materializations; two distinct 288-byte regions | 6 / 5 / 5 |
| Affected owned-byte-offset corpus | 58 cases; unchanged 3,945 integers | 148 / 30 / 147 |
| Runtime boundary | 7 exact refusals; 7 Observe returns; 224 integers; clean final frames/EH | 16 / 15 / 26 |

The two positive RVA corpora have a deduplicated physical MethodDef union of
**74 generated and 71 invoked**. Their 58 cases contain **1,378** complete
integers per output. Keep this result separate from the affected 58-case corpus
with **3,945** integers. CLR expectations were written before execution and remain
unchanged. The ordinary 36-case view selects the original 50-case CLR baseline;
the separately authored PE has its own recorded 22-case CLR execution.

The getter gate executes original CoreLib `get_Primes 0600a059` and source
`get_Primes 060001bb`, retaining both spans across calls and reading Length and
all 72 values through original managed Span methods. One source MethodDef is
generated and invoked. The equal 288-byte tables retain distinct original
module/field identities. No GetPrime, IsPrime, HashSet or full-LINQ behavior is
claimed. Positive source/PE/output, canonical/readonly control, late
source/deployment, original-getter and Runtime-boundary independent reviews pass.

## Controls and limits

Six canonical mutations recompute hashes before independent Verifier admission:

| Mutation | Actual refusal |
| --- | --- |
| Original byte changed with matching content hash | `RVA_PUBLIC_ORIGINAL_BYTES` |
| Field operand scope changed | `RVA_REFERENCE_FIELD_AND_ELEMENT` |
| Derived floor count incremented | `VALUE_CONSTANT_LINEAGE` |
| Nominal enum element erased | `RVA_REFERENCE_FIELD_AND_ELEMENT` |
| Constructor bindings reordered | `RVA_CONSTRUCTOR_ARGUMENT_ORDER` |
| Data blob exposed as an ordinary field location | `RVA_DATA_ONLY_RUNTIME_VALUE` (profile refusal) |

These are five semantic refusals and one explicit profile refusal, with zero
Consumer publications or target executions. Two separate valid-source controls,
DirectStore and CrossDllWrite, stop at Producer `MANAGED_MEMORY/BORROW_PROVENANCE`.
They establish readonly-write rejection, not canonical Verifier coverage.

The seven separate Runtime probes exercise formation extent, full access extent
and unsupported storage/layout. Each failure is followed by a generated Observe
call comparing complete state. They are exact non-Managed profile refusals;
there is no CLR execution or CLR error oracle for those probes. This gate grants
no write, cross-field access, arbitrary layout or unsupported Boolean/NaN-domain
coverage. Existing float, enum, native64 and vector limits remain explicit.

## Complete-root diagnostic and next mechanism

The fresh `profile36-rva-retry` Producer attempt retains **1,084 roots, 184 PEs,
five provider families and 879 frozen pins**. It exits 2 after **28.767 seconds**
at `HOST_CAPABILITY/INTERNAL_CALL_BODY_BOUNDARY` for original
`System.Math.Sqrt 06000596`. Its physical dependency path is:

`Aggregate 06000007 → MoveNext 06000225 → HashSet .ctor 0600a3c5 →
Initialize 0600a3f0 → GetPrime 0600a05b → IsPrime 0600a05a IL 7 → Sqrt 06000596`.

The original RVA/token frontier has been passed. This whole-root attempt has
zero Verifier, Consumer, CLR and target executions, and no accepted single
publication. The recorded partitioned LINQ baseline remains 1,078 eligible
original/source-generated methods plus six resource adapters.

Sqrt physical/numerical research is underway and is not accepted. Its exact
MethodDef has signature `00010d0d`, MethodFlags `0x0096`, ImplFlags `0x1000`
(InternalCall) and RVA 0. Preserve `CodeKind=ManagedIl`, the separate InternalCall
flag and null body. Retain original GetPrime/IsPrime bodies and all dependencies;
a high-level replacement algorithm or branch pruning is outside the contract.

## Current evidence and recovery

Paths below are relative to `research/platform-bcl-integration`. They identify
current inputs and results; raw receipts stay outside the documentation repos.

| Current evidence | Path |
| --- | --- |
| Accepted36 source/deployment/contracts/evidence freeze | `checks/accepted-rva-readonly-v36-source/manifest.json` |
| Positive physical/output union review | `checks/numeric-guard-stage/rva-positive-independent-summary-005.json` |
| Original getter result | `checks/numeric-guard-stage/original-prime-getters/gate-002/js/summary.json` |
| Canonical admission controls | `checks/numeric-guard-stage/rva-semantic-controls-004/result.json` |
| Direct/cross-DLL readonly controls | `checks/numeric-guard-stage/rva-readonly-controls-004/result.json` |
| Independent canonical/readonly controls review | `checks/numeric-guard-stage/rva-controls-independent-review-004.json` |
| Late metadata/deployment review | `checks/numeric-guard-stage/rva-late-metadata-deployed-independent-review-005.json` |
| Runtime boundary result | `checks/numeric-guard-stage/rva-runtime-boundary-006/result.json` |
| Independent Runtime boundary review | `checks/numeric-guard-stage/rva-runtime-boundary-independent-review-006.json` |
| Independent original-getter review | `checks/numeric-guard-stage/rva-original-prime-getters-independent-review-002.json` |
| Affected byte-offset result | `checks/numeric-guard-stage/affected-owned-byte-offset/js-005/summary.json` |
| Complete-root diagnostic | `checks/static-abstract-stage/whole-source-closure/profile36-rva-retry/result.json` |
| Exact original Sqrt metadata/callsites | `checks/numeric-guard-stage/original-prime-getters/sqrt-physical-review.json` |

The accepted36 manifest SHA256 is
`a2e7bfe2cc3a41a3f39df309cbf23810b8757dd7ac160ded8223c46472f6acc4`.
It freezes the exact005 baseline and recorded evidence; SDK and JavaScript
dependencies remain external to that snapshot. The separate Profile37 Sqrt draft
has no accepted36 execution credit.

Recovery uses one current inventory and one standalone
`Korda_Current_Research.zip`, including actual source/deployment, original PEs,
prewritten expectations, oracle, proof/output data and direct reader/tool
requirements. The user removed superseded experiments and archive chains; old
ZIP overlays and restoration of historical profiles are not prerequisites.
Record completed package and manifest hashes only after verification. Packaging
is not yet claimed complete by this handoff.

Use a fresh result directory and the retained offline wrapper for any necessary
execution. Preserve original expectations and exact tool/proof correspondence.
Malformed canonical controls stop at Verifier; valid unsafe-domain probes do not
run on CLR. Select affected validation from the real source change. Document CI
and file-integrity checks establish neither behavioral acceptance nor product
authorization.
