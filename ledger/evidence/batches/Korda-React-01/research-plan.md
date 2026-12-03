# Korda-React-01 research and delivery plan

Revision **3.60**, 2026-12-02 (America/Los_Angeles).

## Authority and current binding

Continue compiler/library research in the retained Producer, independent
Verifier, public C03 Consumer/Babel and shared Runtime. Official shared BCL
algorithms and ordinary assemblies use one static IL/IR route. Product
implementation, main-branch merges, deployment and mobile research remain outside
scope. All 75 tasks stay planned_candidate and implementation_authorized stays
false. Task IDs, statuses, write scopes and dependencies are unchanged: 74 start
edges, 438 acceptance edges, 506 distinct combined edges and maximum prerequisite
depth 20 nodes / 19 edges. Linux remains the only operating-system scope.

All task packets, the graph and execution protocol bind published Profile40
Design [`becba34ecf8c7d369d65f2c0dcfabca9a819fc22`](https://github.com/IzuSharp/Korda-Design/tree/becba34ecf8c7d369d65f2c0dcfabca9a819fc22/docs/korda-react),
root tree `0c05a265c346124be5840bf7ae8f6a8207b34db3`, docs subtree
`66b4aa3dfa1f1bb3b87f4d201f58b6205fd103bd`. Its exact-head
[Documentation CI run 47044283718](https://github.com/IzuSharp/Korda-Design/actions/runs/47044283718)
succeeded. Accepted40 preserves tested source002/deployed002: 157 implementation/
tool files, sixteen unchanged C03 0.3 declaration sources and 41 evidence pins.
The freeze and acceptance index execute no compiler or target. Both documentation
PRs remain open and unmerged; declaration candidates remain version 0.4.0.

## Current shared contract and build lineage

Profile 40-frame-storage proves a finite original five-instruction sequence:
constant byte size, conv.u, localloc, constant element count and the original
Span/ReadOnlySpan pointer constructor. Producer and independent Verifier each
check the physical IL, method execution header, actual InitLocals, closed scalar
width, exact size/count product, single entry and EH boundaries. The existing
frame-storage-reference intrinsic consumes the actual nativeUInt SSA capture;
the pointer construction projects through the original managed ref-T constructor.
No original pointer-constructor body receives import, generation or call credit.

Allocation's own effects are Allocate | Throw. Reading the captured size adds
Read, making the exact complete C03 effect Read | Allocate | Throw. The actual
count and original constructor body/dependencies remain visible. The shared
Runtime uses private byte storage with per-byte initialization masks and releases
it through the true owner frame's finally path. Unknown data, complete-width
writes, active lifetime, bounds, readonly permissions and nonescape are preserved;
the existing byte codecs, scalar representation restrictions and borrow semantics
are not widened. Null tracking leaves old nonallocating calls unchanged.

Explicit budgets are 16 MiB per region, 64 MiB shared live bytes and 65,536 active
regions. Their profile errors are not CLR exception equivalence. This rule does
not admit arbitrary pointer arithmetic, pointer fields, dynamic size/count,
unbounded aggregates or escaping frame references.

Actual build001 passes in 20.989 seconds with zero warnings/errors. Before the
first target, a runner-only correction adds required frameStorage observations
and cleanup predicates. Source002/deployed002 reuse all actual build001 binary
pins with additionalCompiler = 0. There is no build002. Independent source and
runner-lineage reviews verify this distinction without building or running targets.

## Finite positive, guarded and malformed domains

| Retained domain | Actual execution and result |
| --- | --- |
| Positive fixture | Each ordinary/compact output matches all 14 cases / 64 Int32 observations against the original CLR oracle; 33 generated physical managed definitions, 30 invoked, 55 closed contexts |
| Unknown-byte boundary | Four fresh-Runtime invocations: two source cases × two outputs, exact FRAME_STORAGE_UNINITIALIZED_READ before observation, zero CLR runs |
| Malformed canonical controls | Six first-attempt Canonicalize and six Verifier processes; all six exact rules reject; zero Consumer/targets |
| Complete-root request | One Producer-only failed attempt; zero Verifier/Consumer/CLR/targets and no accepted combined publication |

Twenty-two physical positive sites produce 23 dynamic allocations and 146 bytes
per output. All are released; final active regions/live bytes are zero. Three
generated ThrowHelper bodies remain uninvoked. Original Span and ReadOnlySpan
managed ref constructors execute, while both pointer constructors have no body or
call credit. The supplementary source-derived byteWrites total is 173. The prior
textual sum 193 was corrected as arithmetic before reading the target result;
neither value was an original frozen matrix criterion.

Unknown-byte guards retain complete frameStorage objects, exact call maps and
the runner's clean-state predicates. Raw frame/EH arrays are not retained there;
do not upgrade those predicates into a claim of full snapshot equality. Every
guard has zero completed observations, releases its own region and leaves no live
frame storage. No CLR comparison is claimed for this guarded unknown-data domain.

| Single-cause canonical control | Actual independent Verifier rule |
| --- | --- |
| Invented InitLocals | FRAME_STORAGE_ACTUAL_INIT_LOCALS |
| Same-native-type earlier size capture | VALUE_CAPTURE_READ_AND_COPY |
| Wrong same-width element type | FRAME_STORAGE_ORIGINAL_ELEMENT_TYPE |
| Changed original count | VALUE_CONSTANT_LINEAGE |
| Repeated allocating store under a fresh statement ID | VALUE_STATEMENT_ORDER_AND_OWNER |
| Omitted original managed ref-constructor MethodBody dependency | MISSING_DEPENDENCY |

Independent file-only reviews reparse original PE/header/IL and join complete
physical/C03/proof/publication/invocation evidence. The positive review verifies
1,210 pins, unknown review 760, controls review 772 and whole-request review 1,289.
Counts belong to separate audits and are not summed into unique global evidence.
The controls review independently reconstructs full canonical transport and the
five changed body hashes; the sixth preserves its original body and removes only
the outgoing constructor dependency. No audit reruns a compiler or target.

## Actual complete-root frontier

The same ordered 1,084 BodyRoots, 184 PEs and five provider families are preserved
against both the original authority and previous Profile39 request. Only Scope,
MechanismRevision and RuntimeSource change. All 1,283 frozen input pins remain
unchanged. One Producer attempt exits 2 after 27.603 seconds with
UNKNOWN / PROFILE_REFUSED and the diagnostic
`struct fields require ordinary typed value/reference storage Void* _ptr`.

The exact physical chain is LINQ TryGetLast 0600026c → GetComparer 06000287 →
Comparer<T>.get_Default 0600a2b5 → .cctor 0600a2ba → Create 0600a2b4 →
ComparerHelpers.CreateDefaultComparer 0600a2c1 IL58 →
System.RuntimeTypeHandle.CreateInstanceForAnotherGenericParameter 06000658 IL19 →
System.Runtime.CompilerServices.QCallTypeHandle..ctor(ref RuntimeType) 060082e2.
QCallTypeHandle is ref-like and has physical _ptr void* and _handle native-int
fields. The last failure does not claim an instruction offset in its constructor.

The earlier String.FormatHelper localloc boundary is no longer the first failure.
This is compiler-stage progress; complete FormatHelper import and execution are
not established. There is no failed-body import credit, accepted combined
publication or downstream execution. The historical profile23/campaign014
partitioned union stays 1,078 eligible original/source-generated LINQ MethodDefs
plus six separately classified adapters, with no new whole-source generated count.

## Next work and ownership

Investigate the real closed comparer factory, RuntimeTypeHandle and QCallTypeHandle
boundary from original metadata and IL. Preserve all roots/providers and original
algorithms and exceptional branches. A high-level comparer replacement or arbitrary
pointer carrier is not an accepted substitute. New mechanisms and the unexecuted
invalid-escape fixture proposal remain outside accepted40. Another full request
attempt requires a material common mechanism change and its finite gate first.

JS-STATIC-IL-IMPORT owns the exact original allocation sequence and evaluation;
JS-IR owns independent physical proof, SSA/effects and constructor dependencies.
JS-LOCATIONS owns frame origin, permissions, initialization and nonescape;
JS-MEMORY-SPANS owns scalar extents and original ref-constructor/slice semantics.
JS-EXCEPTIONS owns owner-frame cleanup and unwind. JS-BCL/JS-LINQ preserve original
algorithm/provider closure and separate accounting. JS-TYPE-DISPATCH retains exact
closed identity and conservative body requirements at the next factory boundary.
JS-VALIDATION owns all full vectors, separate boundary/control domains, build
lineage, frozen inputs and independent proof/output joins.

## Validation and recovery

Require one verified current inventory and standalone Korda_Current_Research.zip
with accepted40 sources, original inputs, observations, proofs and direct SDK/
reader/tool dependencies. Document publication does not update an older archive
or establish current package availability. Keep accepted40 immutable and distinct
from new unaccepted research. Removed old archives and ZIP overlays are not
recovery prerequisites. Record package hashes only after full verification.

Run the full PR document router against origin/main and HEAD. Branch-wide
selection includes seven checks and 54 self-tests. These establish document
integrity, not compiler or product acceptance. Source, experiments, binaries,
logs and temporary receipts stay outside both documentation repositories. The
[handoff](handoff.md) supplies exact evidence paths and acceptance hashes.
