# JS-WIRE-MATERIALIZATION — Generated managed read and write schedules

Design baseline: [b95f13666d406219761b707948713e308e839e31](https://github.com/IzuSharp/Korda-Design/tree/b95f13666d406219761b707948713e308e839e31/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.
Platform: Linux only. Design revision: 0.4 candidate; use the final graph pin.
Read [execution-protocol.md](../execution-protocol.md).

## Goal and exact inputs

Consume the complete JS-C10 ConstructionPlan and SerializationPlan, and generate
ordinary typed managed functions implementing the selected serializer effects.
DTO constructors, field initializers, setters/init accessors, getters, predicates,
callbacks, enumerators and exceptions execute their actual compiled C# bodies.

Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT:
ObjectDefaultConverter OnTryRead/OnTryWrite;
ObjectWithParameterizedConstructorConverter and Small/Large argument caching;
JsonPropertyInfoOfT ReadJsonAndSetMember/GetMemberAndWriteJson;
ReadStackFrame/WriteStackFrame; JsonConverterOfT ReadCore/WriteCore;
JsonTypeInfoOfT ReadHelper/WriteHelpers. The source generator's constructor and
property-initializer parser supplies policy metadata. See full-stack-implementation
and FS-R2-E01–E08 for actual selected branches and distinct evidence lanes.

## Dependencies and ownership

Start: JS-FOUNDATION. Acceptance: JS-WIRE-MODEL, JS-FRONTEND, JS-DECLARATIONS,
JS-LOCATIONS, JS-EXCEPTIONS, JS-SEQUENCE-COLLECTIONS, JS-ITERATORS,
JS-TASKS-CANCELLATION, JS-JSON-READER, JS-JSON-WRITER, JS-EMITTER, JS-VALIDATION.
Develop from frozen owned plans; accept only with real generated bodies and
reader/writer/runtime implementations.

Own `Korda.Contracts.Codecs/Materialization/`, `Korda.Contracts.Codecs/Serialization/`
and `Fixtures/wire-materialization/`. JS-WIRE-MODEL owns effective metadata
extraction and WireContracts; JS-WIRE-CODECS owns scalar selection, root linking,
public codec facades and .NET context generation. No shared schema clone is added.

| Files | Concrete responsibility |
| --- | --- |
| `Materialization/{ReadPlanner,ConstructorSlots,DeferredValues,ManagedReadWriter}.cs` | Typed read plans and emitted managed construction schedules |
| `Serialization/{WritePlanner,PropertySchedule,ManagedWriteWriter}.cs` | Getter/field/predicate/callback/reference schedule and emitted source |
| `Materialization/{SerializerEh,ContinuationState,PlanVerifier}.cs` | Source-defined catch/cleanup and resumable typed state |
| `Fixtures/wire-materialization/` | Actual DTO bodies, metadata controls and observable effects |

## Concrete algorithms

1. Validate every target symbol/type/codec and behavior version before generation.
   EarlyObject creates the real object before ordinary property assignment;
   BufferedCreator initializes typed constructor defaults and collects arguments
   before the selected required check/constructor/creation-initializer phases.
2. Preserve every property occurrence and encounter order. Required and duplicate
   checks use their declared phase; do not deduplicate into a native dictionary.
   Full-input replay retains a valid raw slice/lease and converts deferred members
   after creation. StreamingContinuation caches converted typed values before
   creation. These modes have different observable failure timing.
3. Emit legal typed constructor, field and accessor calls. An init operation uses
   the exact generated access plan/UnsafeAccessor identity; never replace an
   effectful accessor with a backing-field store. Value copy/boxing/string identity
   use ordinary runtime services and are eligible only for proven optimizations.
4. Generate nested/list/map/nullable/enum/reference/tagged-union dispatch from the
   canonical recursive graph. Retain exact element and key codecs. Populate and
   reference preservation have distinct source-defined branches and temporary
   object tables; reject an unregistered custom codec before emission.
   Keep ordinary tagged unions distinct from STJ polymorphism. Emit exact closed
   method/field references, current-DTO versus retained-service receivers and
   explicit argument roles, including a closed static delegate's bound argument.
   Invoke ordered delegate lists with source-defined stop/return/ref behavior.
   Preserve four reference modes, early versus buffered registration, arbitrary
   reserved-dollar checks only during active metadata, class-plus-interface
   nearest-ancestor ambiguity, unknown read/write policies and tagless mappings.
   Classifier copies retain the complete input window and actual final flag;
   non-final completeness probing cannot suppress final-input user effects.
5. For synchronous Metadata object writing, run the selected before callback phase,
   then read each getter/field once in effective order. Evaluate ignore/default or
   ShouldSerialize after that read; Always-ignored members never invoke a getter. Enforce getter
   nullability, write the selected codec, and run OnSerialized after the object's
   selected write phase completes. That callback is not transport commitment.
   Continuation writers persist object-start/property/converter state across flush
   and model the selected source's resumed getter/predicate evaluations and held
   iterator. The synchronous read-once result does not admit this separate path;
   changed omission after a property has started requires an explicit capability
   policy, as FS-R4-E02 demonstrates.
6. Generate ordinary managed ReadCore/WriteCore try/catch/rethrow scopes using the
   shared EH model. Preserve user error identity, attach missing JSON paths to
   the same JsonException, retain existing paths, and perform the explicit
   NotSupportedException wrapping rule. Synchronous pending disposables and
   async root disposal use the selected source-defined owner and timing.
7. Emit async C# for true pending reader/writer operations; use actual Task and
   cancellation semantics. Generated finally awaits cleanup. An independent
   cleanup failure replaces an in-flight failure according to managed semantics;
   do not swallow arbitrary dispose errors.
8. Emit C# names/literals with actual C# lexical rules and exact UTF-16 payloads.
   Wire names and source identifiers remain separate. Generated source is a
   reconstruction intermediate; semantic output goes through the normal verified
   frontend/IR/backend and links as a managed artifact, never a foreign body shim.

## Validation and expected observations

Reconstruct E01–E03's ten actual metadata roots, 42 construction/string scenarios
and four managed/direct filter controls. Add nested conversion failures, struct
copies, required/init combinations, reference cycles and custom codec boundaries.
Compare result, exact error/path/identity and every constructor/accessor/callback
event with the actual matching .NET serializer mode.

Reconstruct E06's 41 actual HTTP/DeserializeAsync comparisons and E07's six
transport/lifetime invariants using a fixture-owned independent real HTTP/Fetch
adapter under this task's test scope. It exercises pending operations and cleanup
in the generated materializer with actual accepted reader/runtime dependencies;
it is not a clone or acceptance of the product client. JS-CLIENT and JS-INTEGRATION
own the later actual product-client join. This avoids a reverse dependency through
CLIENT -> WIRE-CODECS -> WIRE-MATERIALIZATION. Preserve the distinction between
differential .NET cases and native lifecycle assertions.
Reconstruct E08's 36 writer cases, then add continuation flush boundaries,
enumerator disposal, extension data, polymorphic/ref-preserving branches and
nontrivial compiled predicates. Use both ordinary and optimized JS output.

Reconstruct E12's 54 graph scenarios, including typed optional defaults, mixed
class/interface fallback and unknown dollar-prefixed object/dictionary names.
Reconstruct E13's 54 HTTP requests per variant across two capacities and three
actual classifier bodies, preserving the full reader window, offsets and suffix
Read observations. Run the same admitted modules in Linux Node and Chromium.

Negative plans reject stale symbols, incompatible constructor slots, a raw replay
lease crossing Supply, an unregistered resolver delegate and unmatched serializer
behavior hashes. A substituted handwritten DTO method must fail provenance.

For FS-R3-E04, materialize mutable metadata from exact default member identities,
then invoke the actual compiled modifier/delegate list. Implement the separate
configuration state machine and readonly/error ownership in Design sections
13.3–13.4: freeze before configuration, return an in-progress recursive metadata
object, configure dependencies before user serialization effects, and retain the
same configuration failure. Preserve mutable option resolution versus readonly
cache use and canonical metadata.Options. The provider's 64 weak-context tracker
has its own options equality and capacity rules; a service activation table is
not a substitute for that algorithm.

Port ConfigurationList and JsonPropertyInfoList validation order, parent retention
after removal, exact List bounds and enumerator versions. Reconstruct the original
empty/nonempty modifier tests, null insertion/indexer controls, three property-list
shapes, cross-parent removal, recursive type graphs, cached configuration failures,
equivalent/different options and reentrant filter traces. Do not collapse all
setter validation: options/type NumberHandling validate flags immediately, whereas
the selected JsonPropertyInfo setter has its own later configuration behavior.
Validate resolver Type/Options compatibility inside the terminal-candidate capture
scope. Keep a legitimate cached null separate from a captured exception: public
GetTypeInfo creates a fresh missing-metadata exception after selecting that null,
whereas an incompatible nonnull result rethrows the cached validation exception.
Reconstruct mutable/readonly null, foreign-type and foreign-options returns with
two initial failures and a repaired third factory policy; compare calls and all
exception/returned-contract identities against the independent six-input oracle.
For the missing-metadata resource, call the resolver's actual virtual ToString
and substitute `<null>` only when the resolver or that result is null. Reconstruct
both original controls and compare the complete messages; do not replace the
virtual call with a type name or an empty display string.

Compile the Int32 quoted-number parser from the selected Runtime body; require
complete consumption and exact overflow/sign behavior. Preserve default/predicate
precedence, stable property order, case-insensitive incoming property spelling,
escaped object paths and UTF-8 line/byte positions. E04's full raw comparison
includes caught error messages and parameter names. The separate Nullable observer
repair is reporting evidence, not serializer execution coverage. The admitted
object/int/nullable/string/Boolean profile does not establish every converter,
collection or streaming policy.

```bash
node tests/JavaScript/Conformance/run.mjs --suite wire-materialization --configuration Release --require-generated
```

Account for seen flags, deferred values, retained input leases and required
reference tables separately. Optimize only after preserving all side effects and
failure phases; a native object parser is not an equivalent allocation control.

## Delivery

FS-R2-E10 additionally runs the same compiled reader/writer/HTTP artifacts in
Linux Chromium with no Node Buffer shim: 42 synchronous, 36 writer, 41 HTTP and
six transport observations per emitted variant pass. Preserve host-specific
evidence; repeating those inputs in a browser does not add language features.

Deliver typed plan verifiers, generated managed reader/writer functions and exact
effect corpus. No parallel exception runtime, general schema interpreter or
handwritten DTO execution engine is introduced. The public contract owner reviews
protocol changes; final composition belongs to JS-WIRE-CODECS and Integration.

## Fourth-round stateful stream cancellation boundary

Design `full-stack-validation-round4.md` FS-R4-E01 combines retained converters
with actual pending Stream reads. Its 52 native inputs/94 Deserialize calls are
prerequisite observations, not new generated-JavaScript coverage. The same native
assembly's two closed entrypoints are actually rejected by the then-frozen shared
`r4-static-values-c03` producer with `PROFILE instance call`, before canonical
publication. Keep that refusal and the planned product state.

Preserve exact converter receiver/options/type-info identity across awaits and a
retry on a new stream with an uncancelled token. A cancelled/failed attempt can
leave converter counters and earlier user effects intact. Early-object allocation
and assignment can precede cancellation; buffered construction can remain absent
even though a deferred property converter already ran. OnDeserialized can finish
before EOF validation, and a later read cancellation can prevent result delivery
without rolling back those callbacks. Do not label explicit application capture
of an observed instance as an internal serializer leak.

Match actual cancellation checkpoints: converter-initiated cancellation in a
non-final block is observed at a later read, while the selected already-final
buffer completes despite the token becoming cancelled. Do not insert an implicit
rollback, converter recreation or unconditional late cancellation check while
claiming native parity. Retain synchronous Stream versus full-span construction
order, original I/O/user exception identity, JSON member paths and caller Stream
ownership. Execute the same combination through accepted Task/async/EH/instance
and continuation implementations before admitting it as generated behavior.

Independent review reproduces the entire 52/94 report byte-for-byte. Its separate
six scenarios/eighteen native calls show that copied options plus new generated
metadata can retain the same converter; only a fresh converter resets that state.
An already cancelled token prevents a new conversion, while extra trailing JSON
can fail at `$` after OnDeserialized. Retain these independent controls separately
from the repeated base corpus and from the author-run C03 refusal.

## Fourth-round output continuation and provider capability

FS-R4-E02 executes 21 native inputs/33 SerializeAsync calls, including retained
converter state, output writes, pending MoveNext and DisposeAsync, and resumed
getters/predicates. It does not change the earlier synchronous generated writer
result. Independent execution verifies all final observations and 701 assertions;
five intermediate scheduling differences remain visible. Ten separately authored
native calls add 267 independent checks. These are evidence counts, not generated
coverage or product acceptance.

The selected successful native continuation evaluates the getter and predicate
twice in total when MoveNext suspends, or three times in total when cleanup also
actually returns Pending and completes successfully.
Keep the original enumerator independently of later getter values. Test the
actual Pending observation, not only entry to DisposeAsync: an early owner release
can select synchronous completion. Preserve exact getter/predicate errors and
cleanup-failure replacement, including a third getter throwing after disposal.

The fixed provider can return a completed Task and run OnSerialized after a resumed
predicate becomes false, while emitting malformed JSON and omitting native
enumerator cleanup. The raw bytes, parser rejection, callback and native/caller
cleanup counts are separate observations; `allRequestedCapabilitiesPassed=false`.
A property-name or array-start token already written cannot be treated as an
unstarted omitted property. Define and test the admitted value/decision/converter
state across suspension, or conservatively reject the unsupported behavior. An
explicit snapshot policy changes effectful native getter/predicate semantics and
needs its own identity and execution evidence; it is not an implicit optimization.

Destination writes may already commit a prefix before a later callback/iterator
failure. OnSerialized may run before the first write succeeds. Preserve retained
converter state on fresh-stream retry, source-defined token checkpoints and the
await of application-owned pending operations even after an output failure.
Successful writes call destination FlushAsync in this provider; the serializer
leaves the supplied Stream to its owner.

All three actual E02 entrypoints are refused by Array-candidate producer
`a532f706b7f53aac41c44cdd49ea6d7e10e7bcdbe1d99cb607a921c9a44b7857` under
`r4-static-arrays-c03` with `PROFILE instance call`, before canonical publication.
The independent review audits their frozen identity/requests/logs without rerunning
that importer. This is separate from E01's older `r4-static-values-c03` refusal,
from final Array acceptance, and from a combined C03 serializer implementation.
Task/async, instance dispatch, EH and continuation support remain prerequisites.

## Fourth-round explicit property-continuation policies

Design FS-R4-E03 executes two local policies for the exact direct root and its one
async-enumerable property. RejectDrift preserves the selected repeated user
getter/predicate evaluations until a changed enumerable reference or inclusion
decision produces an explicit policy failure. Snapshot instead evaluates the
actual getter and predicate once at their first phases and resumes the originally
selected converter. It deliberately suppresses later user evaluations and their
possible exceptions. Neither is an implicit native-parity optimization, a new
product default or a change to the public C10 declarations.

Preserve the already started property across both pending MoveNext and genuinely
pending DisposeAsync. A predicate which first becomes false on the third entry
can still omit the closing array token after the enumerator has been disposed;
that differs from the earlier false branch which leaves it undisposed. When the
same disposal also fails, native behavior, RejectDrift and Snapshot have different
observed error priorities. Test the selected policy's exact outcome and error
identity rather than treating all guards as interchangeable repairs.

For an admitted policy, bind the exact installed metadata/mode, frozen options,
property object and getter/predicate delegates before the first native call or
callback. Reject missing installation, changed bindings, unsupported modes and
the wrong root. Claim each operation scope atomically once; a rejected concurrent
reuse must not clear an already admitted call's selection. New attempts require
new scopes even when root, options and converter are intentionally retained.
Clear per-operation receiver/value references in finally without resetting the
converter. The tested ambient-scope implementation requires ordinary execution-
context flow at entry and rejects suppressed flow before native effects; it does
not override the caller's suppression or prove arbitrary callbacks preserve flow.

The fifty-call native matrix consists of thirteen inputs under three modes, nine
same-object retry calls and two controlled overlapping calls. Its 1,021 assertions
and independent replay retain four original native malformed successes; both
explicit policies avoid them within this shape. Independent before/after controls
also cover twelve cases/fourteen entry attempts, with eight early refusals after
the fix, and seven metadata cases, with two installation refusals and four entry
refusals. Four further author controls receive a read-only review, not a replay.
These results do not admit arbitrary nested graphs, aliases, custom collection
converters, thread-safe user code or a generated async serializer.

One actual corrected adapter entry is refused by frozen Array-candidate-2 producer
`ac241e33ee127df4a9d7971ffd6428bd23aeb1f90b23f4907f749f6b6a9f7355` with
`PROFILE instance call`, before canonical publication. Keep that refusal separate
from E01/E02's older importer identities and from native policy execution. The
independent review audits this invocation's request, hashes and error without
reexecuting it. Public C03 Task/async/EH and instance support remain required.

## Fourth-round occurrence ownership for a repeated receiver

Design FS-R4-E04 executes one root whose two direct properties return the same
child, with a pending async-enumerable property. A whole-operation cache keyed
only by receiver and property chooses the wrong enumerable on its second
appearance and can reuse an earlier false decision. Treat that receiver-only
candidate as rejected. An explicit snapshot policy needs occurrence ownership
in addition to operation, receiver and metadata identity.

The finite candidate creates a frame before the real child OnSerializing, caches
the first value/decision for that occurrence, and removes the exact frame in a
finally around the original OnSerialized. A callback error retains its original
identity. A failed before callback or failed disposal has no matching after
callback; leave the unmatched frame to the admitted operation's final cleanup,
without inventing a user callback. Clear selected references and restore any
prior ambient operation after native completion. A fresh-operation retry still
retains its deliberately shared converter state.

Construct bindings through the factory and freeze the exact metadata/options
before entry. Require the declared root/state/mode and execution-context behavior.
An unused operation scope alone does not make an active mutable root safe to
re-enter. Independent A-to-B-to-A execution exposes the original immediate-parent
check: the third A runs and contaminates the outer result. The repair binds an
active parent chain, rejects any matching ancestor root before native effects,
and clears only the admitted operation's own parent/root/selection references.
Its positive nested control has a different root/state and synchronously completed
inner API. The chain is not a global concurrent graph registry.
General graphs, cycles, reference preservation, custom object/collection converters
and arbitrary callback changes to flow remain separate obligations.

The author matrix has seven scenarios under three modes, 33 actual native calls
including nine retries and three nested calls, and 1,337 assertions. Independent
replays before and after the ancestor repair agree on thirty terminal outer/retry
records, three nested records and final event order; each comparison retains
eight intermediate snapshot differences, so raw reports are not byte-identical.
Ten reviewer-authored definitions execute fourteen Start attempts per revision:
nine native calls before the repair and eight after it, with five then six early
entry refusals. Three metadata assignments and one invalid-mode Bind are separate
from those attempts. The same reviewer executable verifies the repair with only
the adapter dependency changed. Its 63 before checks record the actual defect;
all 70 after checks pass. The repaired main matrix also passes its 1,337 assertions
on independent replay. The exact ten inputs and final review identities are in
Design sections 17–18; acceptance remains limited to that executed profile.
Keep the original malformed-success provider result distinct from the rejected
local receiver-cache candidate and the limited occurrence policy. Its two before/
three after callbacks and eventual native disposal differ from E03's single-root
cleanup failure. This is no new C03/generated-JavaScript acceptance.

## Fourth-round retained-reader native C10 and HTTP evidence

Design `full-stack-retained-http-read-round4.md` records this native input and its concrete generated obligations.
The reconstructed Early/mid-cancel/chunk16 row keeps its historical E01 credit. Before cancellation, native instance 1 already has Value 103 with constructor/before/Value effects and no Id/Tail/after effects; cancellation returns no DTO and does not roll those effects back. The same converter/options/type-info scope then returns distinct instance 2 with Value 203, Id 7, Tail 5 and the second converter call. Both converter invocations use the same actual options receiver within each process. Preserve this selected continuation/materialization schedule in future generated bodies without confusing it with default buffered JSON. Native STJ execution and partial-object observation do not implement or accept this packet's managed read planner, continuation state or generated materializer.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.
