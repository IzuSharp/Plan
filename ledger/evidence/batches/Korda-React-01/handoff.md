# Korda-React-01 maintained handoff

Revision **3.60**, 2026-12-02 (America/Los_Angeles).

## Authority and publication state

Continue research in the retained Producer, independent Verifier, public C03
Consumer/Babel and shared Runtime. Product code stays read-only. All 75 tasks stay
planned_candidate with implementation_authorized false. Task identities, write
scopes and all dependency edges remain unchanged. This publication grants no
product work, main merge, release, deployment or mobile research.

Accepted40 freezes tested source002/deployed002: 157 implementation/tool files,
sixteen unchanged C03 0.3 declaration sources and 41 evidence pins. All task
packets, the graph and execution protocol bind published Design
[`becba34ecf8c7d369d65f2c0dcfabca9a819fc22`](https://github.com/IzuSharp/Korda-Design/tree/becba34ecf8c7d369d65f2c0dcfabca9a819fc22/docs/korda-react),
root tree `0c05a265c346124be5840bf7ae8f6a8207b34db3`, docs/korda-react subtree
`66b4aa3dfa1f1bb3b87f4d201f58b6205fd103bd`. Its exact-head
[Documentation CI run 47044283718](https://github.com/IzuSharp/Korda-Design/actions/runs/47044283718)
succeeded. Both documentation PRs remain open and unmerged. The finite result does
not accept complete formatting, comparer factories or combined LINQ/HashSet.

## Profile40 contract and actual build lineage

Profile 40-frame-storage uses unchanged public C03 **0.3** and the sixteen shared
declaration sources. The bounded rule admits a consecutive original constant byte
size / conv.u / localloc / constant element count / pointer-constructor sequence
for an admitted closed scalar layout with exact positive byte/count product.
Producer and Verifier independently prove the physical headers, actual InitLocals,
IL operands, one entry, EH boundaries and actual SSA size/count provenance.
Dynamic sizes, arbitrary pointer operations, pointer fields and escaping storage
are not admitted by this finite rule.

The existing frame-storage-reference intrinsic consumes the actual nativeUInt
capture, closed scalar type and actual initialization flag. Allocation itself is
Allocate | Throw; the captured-size read makes the complete effect exactly
Read | Allocate | Throw. Construction uses the original managed ref-T constructor
and original count. Its real MethodBody/dependency proof remains required, while
the pointer-constructor body has no import, generated-method or call credit.

The common Runtime owns private Byte-source storage with a per-byte initialized
mask. InitLocals false remains unknown even if the JavaScript buffer starts zero.
A complete byte write sets the corresponding mask without first reading unknown
data. Existing typed byte codecs, scalar restrictions, readonly aliases, active
frame checks and borrow nonescape remain in force. The actual owner's finally
releases regions after its own EH cleanup; a child does not release parent storage.
The null-tracker path preserves old nonallocating calls. Limits are 16 MiB per
region, 64 MiB shared live bytes and 65,536 active regions, with explicit profile
errors rather than a claimed CLR resource-exception equivalence.

Source001 compiles once as actual build001: 20.989 seconds, zero warnings/errors.
Before any target execution, the runner's existing snapshot whitelist was found
to drop the required frameStorage counters. Source002 changes only
tests/linq-stage/run-js.mjs to retain them, per-case before/after/deltas and optional
active/live/region cleanup checks. Original calls, observations and comparison
algorithms remain unchanged. Deployed002 reuses the exact build001 binary and
protocol-copy pins, with actualBuildTag 001, currentSnapshotTag 002 and
additionalCompiler 0. No build002 is claimed. Independent runner-lineage review
checks complete source001/source002/deployment correspondence without a rebuild.

## Actual complete positive observations

The first full request → Producer → Verifier → Consumer → JavaScript chain passes.
Each ordinary/compact output matches the original CLR oracle for **14 cases and
64 complete Int32 observations**. There are **33 generated physical managed
definitions, 30 actually invoked and 55 closed contexts**. Three generated original
ThrowHelper bodies remain uninvoked: ThrowArgumentOutOfRangeException 06002542,
ThrowIndexOutOfRangeException 06002541 and ThrowNotSupportedException 0600257f.

Twenty-two original physical sites produce **23 dynamic allocations / 146 bytes**
per output. Both original pointer constructors have zero generated-body/call
credit. Original Span(ref T,int) and ReadOnlySpan(ref T,int) constructors execute
25 and three times respectively; those totals also include ordinary slicing and
are not allocation counts. Every region/byte is released. Peak active regions
are four and peak live bytes are 20; final active/live storage is zero.

Each output records 22 zero-initialized allocations / 142 bytes and one unknown
allocation / four bytes, with four explicit byte initializations, no unknown-read
failure and 173 byte writes. The last total was independently derived from source
and per-case deltas [8,20,6,23,32,4,16,16,20,8,8,4,8,0]. A prior textual sum 193 was
an arithmetic error corrected before inspecting the actual result. The original
frozen matrix did not contain that metric; it remains supplementary evidence,
not a retroactively imposed pass criterion. Complete ordinary/compact recorded
Runtime snapshots agree. No successful target gate is rerun.

The independent positive review checks 1,210 pins, all original method/header/IL
joins, 22 allocation projections, complete vectors, actual calls and build lineage.
Fixture code is an ordinary semantic probe and adds no official LINQ union credit.

## Four separate unknown-byte guards

A separate ordinary assembly retains two actual InitLocals-false allocation sites:
unwritten byte and partial-byte-then-wide read. One full chain produces both outputs.
Four fresh Runtime invocations, two inputs per output, each stop at the exact plain
FRAME_STORAGE_UNINITIALIZED_READ before any completed observation. There are zero
CLR runs, no managed-exception equivalence claim and no successful return credit.

Each invocation allocates/releases one region and one or four bytes; the partial
case initializes/writes exactly one byte. Every guard records one unknown-read
failure and zero remaining active/live storage. Complete frameStorage objects and
call maps are retained. For other frame/EH state the runner stores predicates,
not full raw arrays; independent review verifies that pinned predicate logic and
the fresh-Runtime loop. Do not describe those predicates as complete raw snapshot
equality. The independent review verifies 760 pins and joins the actual entry root,
provider PE, original sites, public C03 projections and all four results.

## Six first-attempt semantic controls

| Single-cause canonical control | Actual independent Verifier rule |
| --- | --- |
| Change physical InitLocals false to true | FRAME_STORAGE_ACTUAL_INIT_LOCALS |
| Replace size capture with an earlier same-native-type capture | VALUE_CAPTURE_READ_AND_COPY |
| Replace Char with same-width Int16 | FRAME_STORAGE_ORIGINAL_ELEMENT_TYPE |
| Change original element count from four to five | VALUE_CONSTANT_LINEAGE |
| Duplicate an allocating EvaluateStore under fresh statement ID 375 | VALUE_STATEMENT_ORDER_AND_OWNER |
| Remove only the original managed ref-constructor MethodBody edge | MISSING_DEPENDENCY |

All six first-attempt Canonicalize processes exit 0 and all six Verifier processes
exit 2 at SEMANTIC_REJECTION with the prewritten exact rule and detail. There are
zero compiler, CLR, Producer, Consumer and target executions for these controls;
the original PE inputs are unchanged. All 723 frozen control pins remain fixed.

A separate independent review checks 772 pins and reconstructs each entire
canonical transport with its own encoder, the single semantic mutation and all
applicable dependency digests. Controls one to five change one MethodBody and its
incoming digest; control six retains the complete original body and removes only
the outgoing ref-constructor dependency. Physical witnesses join the separately
reparsed original PE. This review is distinct from the control author's file audit
and reruns no Canonicalizer, Verifier or target.

## Actual unchanged whole-root attempt and continuation

One Producer attempt keeps the exact ordered **1,084 BodyRoots, 184 PEs and five
provider families** against the original authority and prior Profile39 request.
Only Scope, MechanismRevision and RuntimeSource change. All **1,283 frozen pins**
remain unchanged. After **27.603 seconds**, Producer exits 2 with
**UNKNOWN / PROFILE_REFUSED** and the diagnostic
`struct fields require ordinary typed value/reference storage Void* _ptr`.

| Original physical dependency | Token and retained site |
| --- | --- |
| LINQ OrderedIterator<T>.TryGetLast | 0600026c, IL2 callvirt |
| LINQ ImplicitlyStableOrderedIterator<T>.GetComparer | 06000287, IL31 call |
| Comparer<T>.get_Default | 0600a2b5, IL0 ldsfld |
| Comparer<T>..cctor | 0600a2ba, IL0 call |
| Comparer<T>.Create | 0600a2b4, IL10 call |
| ComparerHelpers.CreateDefaultComparer | 0600a2c1, IL58 call |
| System.RuntimeTypeHandle.CreateInstanceForAnotherGenericParameter | 06000658, IL19 newobj |
| System.Runtime.CompilerServices.QCallTypeHandle..ctor(ref RuntimeType) | 060082e2; no final instruction offset claimed |

The final ref-like owner has original _ptr void* and _handle native-int fields.
The declaring owner before it is RuntimeTypeHandle, not RuntimeType. The independent
whole-request review reparses all eight physical methods/instructions and those
field signatures, checks 1,283 input / 1,289 total pins and verifies the exact
failure/output set. No compiler or target is rerun by that audit.

The previous FormatHelper localloc refusal is no longer the first failure. This
does not prove complete FormatHelper import or formatting execution. The failed
request has no failed-body import credit, accepted combined publication or
Verifier/Consumer/CLR/JavaScript execution. The historical profile23/campaign014
partitioned union stays 1,078 eligible original/source-generated LINQ MethodDefs
plus six resource adapters, with no new whole-source generated count.

Continue read-only physical study of the closed comparer factory, runtime type
identity and QCallTypeHandle boundary before a new common mechanism. Keep every
root/provider, original algorithm and exceptional branch. Do not replace the
high-level comparer or admit arbitrary pointer storage. New implementation and
unexecuted invalid-escape fixture proposals remain outside accepted40; a material
mechanism change and its finite gate precede any further full retry.

## Exact evidence and recovery

Paths below are relative to research/platform-bcl-integration. Source, binaries,
logs and temporary receipts remain outside the documentation repositories.

| Evidence | Path |
| --- | --- |
| Accepted40 source/deployment/contracts/evidence freeze | checks/accepted-frame-storage-v40-source/manifest.json |
| Bounded acceptance and actual execution index | checks/frame-storage-stage/acceptance-index-001.json |
| Original fixed physical contract review | checks/frame-storage-stage/original-pe-review-001.json |
| Independent core review | checks/frame-storage-stage/independent-core-review-001.json |
| Actual successful compiler build | checks/frame-storage-stage/build-result-001.json |
| Runner-only source002 to actual build001 lineage | checks/frame-storage-stage/runner-only-build-lineage-001.json |
| Independent runner/deployment lineage review | checks/frame-storage-stage/independent-runner-lineage-review-001.json |
| Actual deployed002 with build001 linkage | checks/frame-storage-stage/deployed-002.json |
| Exact deployed snapshot | checks/frame-storage-stage/deployed-002/manifest.json |
| Frozen positive matrix | checks/frame-storage-stage/prewritten-fixture-matrix-001.json |
| Original CLR oracle manifest | checks/frame-storage-stage/fixture-001/clr-001/manifest.json |
| Complete original CLR vectors | checks/frame-storage-stage/fixture-001/clr-001/clr.json |
| Actual complete positive chain | checks/frame-storage-stage/positive-001/execution-001.json |
| Independent positive/projection/observation review | checks/frame-storage-stage/independent-positive-review-001.json |
| Supplementary source-derived byteWrites note | checks/frame-storage-stage/independent-positive-expectation-notes-001.json |
| Four actual unknown-byte guards | checks/frame-storage-stage/unknown-boundary-001/result.json |
| Independent unknown-byte result review | checks/frame-storage-stage/independent-unknown-review-001.json |
| All six actual semantic controls | checks/frame-storage-stage/semantic-controls-001/result.json |
| Control author's complete file audit | checks/frame-storage-stage/semantic-controls-file-audit-001.json |
| Independent reconstructed controls review | checks/frame-storage-stage/independent-controls-review-001.json |
| Actual unchanged complete-root retry | checks/frame-storage-stage/whole-source-retry-001/result.json |
| Independent complete-root physical review | checks/frame-storage-stage/independent-whole-retry-review-001.json |

Accepted40 manifest SHA256:
b073fac25dc6e8cedea51c130a697a2d2815f8ce6d9414cf473e0e8564d4f665.
Acceptance index SHA256:
81b3f6cf04b5e5e29a0bc34b6b760f93c6dec52e66c8456eee90694b758a99a1.
The index and accepted snapshot remain immutable; their original pending-publication
field is resolved by the separate exact-head Design/Plan publication receipt,
not by rewriting the accepted evidence. All four independent result audits are
already bound in that original accepted40 freeze.

Require one verified current inventory and standalone Korda_Current_Research.zip
with accepted40 sources, fixed inputs, complete observations and direct SDK/reader/
tool dependencies. Publication does not update an older archive. Keep the immutable
accepted snapshot separate from next unaccepted research. Removed old archives and
ZIP overlays are not prerequisites. Record package hashes only after independent
verification; this binding alone asserts no current archive availability.

Use the retained offline wrapper and fresh result directories for necessary
execution. The full PR document router compares origin/main and HEAD; current
branch-wide selection includes seven checks and 54 self-tests. Document checks
remain separate from compiler behavior and product implementation authority.
