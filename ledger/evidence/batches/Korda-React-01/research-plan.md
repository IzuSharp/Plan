# Korda-React-01 research and delivery plan

Status: round-three research active; remaining semantic and implementation gates open.
Round-one delivery remains a preserved historical checkpoint. Product
implementation is unstarted and remains unauthorized.
Revision: 3.7. Date: 2026-11-29.

## Round three: restore, reproduce and close remaining research

The current instruction reopens the complete research acceptance gate. Previous
reviewed deliveries remain valid for their recorded bounds; neither document CI
nor a future task closes an unexecuted or failing semantic branch. Linux remains
the only operating-system scope, with Linux x64 as the actual experiment baseline.

Remote PRs were read at startup: Design #25 is open and unmerged at
`95ce19726f6d9f36a420a1d7cafdf4983ef64456`; Plan #42 is open and unmerged at
`3eab85454533a9c49bd597e9d6155e201c21afd5`. Both use `task/Korda-React-01`.
The existing clean task/repository-named worktrees match those exact commits.
Current main, AGENTS, phase boundaries and document routing were checked. The
prior experimental compiler, Runtime/BCL ports, fixed upstream sources, contracts,
interop and Full Stack experiments are accessible locally. Reuse them after
checking their source/provider lineage; do not reconstruct missing work by assertion.

### Remaining capability register and first connected experiments

The following are research closure groups, not replacements for the existing
193 historical language IDs, 24 supplements, 60 Kotlin IDs or exact BCL member IDs.
Each detailed evidence update must retain those identities and identify its exact
source, branch, input, expected observation, actual result, design correction and
future implementation owner. Counts remain separate by evidence axis.

| ID | Starting evidence and unresolved branch | First actual closure work | Owners / task anchors | Starting status |
| --- | --- | --- | --- | --- |
| R3-LANG | 193 historical entries: 70 linked generated subsets, 10 compile/.NET-only, one manual model, 110 without local evidence, two non-executable entries; 24 supplements require independent review | Recompute joins, execute uncovered executable semantics and compile-only bindings/diagnostics; adapt pinned Roslyn tests and high-risk combinations | Language; JS-LANGUAGE-COVERAGE, JS-FRONTEND | Partial validation; individual unverified rows remain open |
| R3-FLOAT | Generated Single negation 46/48 and roundtrip 6/8; isolated raw model is not integrated evidence | Preserve raw NaN bits through actual shared IL/IR lowering, value/field/array/generic/box/ref/memory paths and conversions; rerun original failures | Language; JS-NUMERICS, JS-LOCATIONS | Actual validation failed |
| R3-IL | Bounded typed CFG and a separate 18-input C03 producer/verifier/emitter | Audit opcode/prefix/stack/metadata/EH/generic coverage, integrate actual canonical contracts, reject invalid inputs and check source/PDB joins | Language; JS-STATIC-IL-IMPORT, JS-IR | Partial validation |
| R3-ASYNC | Selected Task/ValueTask/awaiter/iterator paths only | Custom builders, scheduler/context flow, cancellation and exception/finally interactions through emitted source | Language; JS-ASYNC, JS-TASKS-CANCELLATION | Partial validation |
| R3-DYNAMIC | Selected metadata, expression and dynamic cases | Closed generic/cross-module identity, runtime-created types and separately rooted Portable IL execution | Language; JS-METADATA-REFLECTION, JS-DYNAMIC-BINDER, JS-PORTABLE-IL | Partial validation |
| R3-BCL | 11,076 selected declarations; 179 registered, 362 referenced and 336 attempted rows are distinct | Trace actual source-body dependency closures and official tests to exact members; extend implementation algorithms and real generated calls without rescanning an equivalent index | BCL; JS-BCL and algorithm tasks | Partial validation |
| R3-COLLATION | Generated comparison consumes native-produced elements; separate JS trie reader | Portable text-to-element iteration, options, sort keys and search against fixed ICU/.NET controls | BCL; JS-COLLATION, JS-TIME-GLOBALIZATION | Partial validation |
| R3-DECIMAL | Earlier selected semantic models do not prove complete source-compiled Decimal bits/rounding | Compile adapted Runtime algorithms, check scale/sign/rounding/overflow and actual callers; extend BigInteger/generic-math dependencies | BCL; JS-DECIMAL, JS-NUMERICS, JS-MATH | Partial validation / manual-model branches |
| R3-NPM | Actual Checker, facade and selected package consumers | Complex type projection and new real router/state/form/component consumers with positive and negative C# and TS checks | Interop; JS-BINDING-PROJECTION, JS-NPM-CONFORMANCE | Partial validation |
| R3-REACT | Actual Props/SSR/hydration; unsafe opaque-wrapper memoization has a stale-state counterexample | Determine safe generated forms and explicit opt-out boundaries; exercise missing Hooks/context/ref/lazy/suspense/portal behavior | Interop; JS-REACT-LOWERING, JS-REACT-ECOSYSTEM | Partial validation; rejected optimization remains rejected |
| R3-WORKER | Bounded Int32 shared queue only | Separate actual host restrictions from unfinished managed-storage designs; validate feasible shared state and handle/ownership alternatives | Interop plus BCL; JS-CONCURRENT-COLLECTIONS, JS-IO-HOST | Partial validation |
| R3-WIRE | 54 graph cases and HTTP cases; stateful services/configured converters/modifier closures not closed | Compile actual service/configuration/closure bodies, preserve instance identity and exact reader/writer lifetime/errors, extend policy and generic/cross-module cases | Coordinator; JS-WIRE-MODEL, JS-WIRE-MATERIALIZATION, JS-WIRE-CODECS | Partial validation |
| R3-TOOLS | Bounded original-source Node debugging and module/build experiments | Verify cross-module identities, invalidation, maps, local build and package boundaries; join each Kotlin row to actual scoped evidence | Coordinator; JS-MODULE-LINK, JS-INCREMENTAL, JS-BUILD, JS-DEBUG | Partial validation |

Do not collapse sufficiently researched/validated, partial, compile-only,
manual-model, unverified, failed, demonstrated platform restriction and objective
environment block into one status. A capability group closes only its actual
asserted branches. Repeated input permutations do not create new feature coverage.

### Parallel ownership and review

Four actual agents are available: one coordinator and three parallel domain
owners. Language owns shared experimental compiler core; BCL and interop own their
extensions and fixtures and coordinate changes to shared representations. The
coordinator owns Full Stack/toolchain, formal plan/handoff, aggregate coverage,
contract amendments, graph/pin reconciliation and publication. Formal domain
writing proceeds alongside experiments with exclusive files. Rotate independent
reviewers across source, generated output, oracle and documented claims before
publishing each substantive increment.

All experiment implementations, inputs, generated outputs and raw observations
stay outside Git and external storage. Commit only maintained designs, algorithms,
precise reusable test definitions, source maps, concise verified conclusions and
implementation packets. The existing prose registration covers this plan/handoff;
no new workflow, runner or product CI is needed. Existing product tasks remain
`planned_candidate` with `implementation_authorized: false`. Both existing PRs
remain unmerged; final Plan pins must identify the actual resulting Design commit.

### Published checkpoint one

The first technical Design increment is
`5cca599d8d9e5c44b654194c81f0eb63837249f4`; exact outcomes and continuing gaps are
recorded in the maintained handoff's round-three checkpoint-one section. The
Single failure controls now pass in the shared generated route, the portable
collation lane no longer consumes expected native elements, and the new service
and generator lanes execute real source bodies. These resolve specified branches,
not complete R3-LANG/BCL/IL/NPM/TOOLS groups. The Plan graph and packets consume
that actual immutable Design revision while retaining all 75 unauthorized
planned candidates and the existing dependency topology.

Independent review checked source/oracle/output lineage and corrected the
source-generator origin recipe and executable tracked-step assertions. The
stateful lane additionally caught and repaired trailing-input and lazy-metadata
identity errors after the initial 80-input subset passed; its final 124-input
corpus replaces, rather than adds to, that subset for coverage totals.

### Next actions

1. Extend actual canonical C03 constraint/profile coverage and remaining dynamic,
   vararg, typed-reference lifetime and async combinations. Preserve the final generic
   constraint counterexamples and separately executed type-equivalence profile;
   repaired Single, nested-cleanup, array-interface and constrained-equality failures
   are not problems to rediscover. The pinned-clear and comparison/field/expression
   repairs now form one actual 5,679-request shared combination. Preserve its exact
   source/PE refusals and signed-address capability boundary. Subsequent language
   mechanisms need their own independent controls and affected integration replay.
2. Continue public BCL source-body closures, especially additional encoding
   profiles, culture and collection/LINQ/date boundaries. E15's original TimeSpan
   arithmetic and dependencies now have 1,729-request private and shared replays,
   plus a complete 66-signature algorithm map. The 349 exact called keys joining
   345 selected rows do not cover all 11,076 target declarations. Preserve the
   separate NaN comparer/Dictionary/HashSet failures. The private repair now has
   independent 280-input replay per variant; compose it only after this frozen
   checkpoint and rebuild affected publications. The original Dictionary source
   closure has passed a source check; actual Emit/import/execution and official
   enumeration/capacity/comparer controls remain its next acceptance gates.
3. Extend serializer policies and complex DTOs from E03's actual four-PE boundary
   and E04's executed mutable metadata, configuration/cache and typed value-entry
   profile. Its 281 main inputs and isolated capacity control now also pass on the
   composed shared core. E05 adds actual public-record consumption, native method
   identity and implementation-closure checks with preserved caller/field/hash
   counterexamples. Extend its currently static-call/root-operation/single-value
   profile to actual configured instance receivers and cross-module bodies;
   arbitrary converter/schema families remain open.
   Continue real npm automatic projection and React/worker host behavior from
   the now installed native-binding package and executed lifecycle subsets.
4. Continue SDK/watch/cache/debug integration and package-upgrade boundaries.
   TG09 and N11 now execute general and native-binding installed consumers;
   TG-R3-10 now has an independently reviewed, version-specific post-binding GC
   recovery without reload. Preserve the original unassisted failure, the
   normalized runtime-vector boundary, cold-start and explicit-reload routes,
   and each Kotlin row's exact scope. Other hosts and ongoing async workloads
   still need their own evidence.
5. Independently review each connected increment, run applicable document CI,
   publish maintained conclusions and reconcile immutable Design/Plan versions.

### Seventh checkpoint: composed language, TimeSpan and executable C10 records

The independently reviewed pinning/comparison/field/expression repairs now compose
on one shared core. Forty-four positive groups execute 5,679 requests per variant;
fifteen PE and nine source negatives preserve their separate diagnostic outcomes.
The coordinator checks every result/frame record and all 45 current publication
gates. This record audit is distinct from a second execution of all groups.

E15 executes the unchanged 1,729 TimeSpan fixture requests on both the private and
fresh shared publications. Original source extraction, six files/314 spans and
the exact signature/member joins are independently verified. Sixty-nine direct
keys join 69 changed rows, including one previously counted constructor; the
cumulative join becomes 349 keys / 345 rows. Two virtual-slot-only keys and three
static fields remain separate evidence. All 11,076 selected declarations remain
in scope, including the unjoined remainder.

E04's unchanged 281-input corpus, isolated capacity case and six original value
controls are independently executed on the composed core in .NET, Node and
Chromium. The native PE comparison identifies every changed build-identity byte;
all 406 methods retain their IL/signature/EH/local records. The research Host does
not assert deterministic Emit, and each extractor/importer still consumes its own
exact defining PE.

E05 transports actual public C10 records and binds ordinary generated codec and
factory bodies. The final independently reviewed publication runs nine main
inputs, the eight original caller and six mutable-carrier controls, plus original
and new admission controls. The versioned UTF-16 canonical hash, native PE joins,
whole-module/provider closure and complete factory invocation-list fingerprints
have separate counterexamples and bounded evidence. Three original null-row
failures are repaired and replayed using the exact original JSON/runtime context.
Instance receivers, other service lifetimes and cross-module consumption are not
inferred from this static root-operation profile. Contracts remain 0.3.0 / 806
public types, C10 wire 0.3 and C03/C07 wire 0.2.

The next isolated dynamic-invocation corpus preserves 40 original differences
among 47 requests per variant. Its first private binder repair passes those same
requests but still needs independent boundary review and composition. The NaN
collection repair has independent private evidence, while the new original
Dictionary closure is awaiting execution. These active experiments are not
credited as shared checkpoint acceptance. The original 75 planned candidates,
authorization=false and dependency topology remain unchanged.


### Sixth checkpoint: versioned debugger recovery

TG-R3-10 retains TG09's original failed warm attachment and adds independently
reproduced recovery on the exact reported Linux Chromium/V8 build. Awaiting GC
after binding restores the first missed source check; subsequent checks cover
four source/variant positions with 77 post-recovery pauses. The last three
already hit before their own GC, and the runtime vectors retain TG09's uncaught
message normalization. Strong retained state and a DOM listener survive the
experiment, without a guarantee about weak references, finalizers or latency.

Actual installed-artifact timing/location controls, normal-flag extracted JS
reproduction, closure-retention controls and a separately flagged handwritten
reduction accompany the exact upstream source study. The product plan uses an
explicit running-session recovery and later actual source-hit confirmation. It
does not silently replay application actions or claim a proven engine patch.

The shared compiler remains at the checkpoint-five stable hashes. The newer
field/expression candidate's 2,507-request replay is separate from twelve newly
added constant-cache controls, four of which still fail per variant in that
recorded candidate. Those failures require further repair before shared
composition and the pending TimeSpan replay. An actual public C10 record
consumer experiment is also under independent review; it does not yet replace
E04's published direct-entry evidence. The complete research gate remains open.

### Second checkpoint: evidence-driven contract and integration closure

The historical C# matrix now has no completely unassociated row; association
remains distinct from whole-feature acceptance and compile-time-only facts.
Nineteen actual malformed PE inputs are rejected before JS publication. The
independent official verifier's diagnostics, two tool exceptions and one missed
backedge are recorded explicitly. Actual PIA embedding and 22 Linux identity
observations establish the current oracle boundary without pretending to execute
an enabled portable type-equivalence relation.

The BCL extension executes 6,049 Decimal inputs, 3,190 BigInteger inputs and
1,494 generic-math inputs per JS variant; portable search executes 71,645 requests
including initialization, with 71,293 independent native/Unicode expectations.
LINQ executes 994 per variant, including 22 adapted official methods and actual
callback/disposal traces. The exact selected-member join is 92 rows. Independent
review separates helper registration, source kernels, original public members,
official expectations and repeated inputs. Public-facade breadth remains active.

The Full Stack E02 corpus is 152 inputs, covering a compiled lazy factory,
original cached exceptions and both success/failure reentry orders. This required
four additive C10 public types and a required service table, with a complete
activation matrix and wire schema 0.3. All sixteen declarations now compile into
806 public types; independent producer/consumer builds execute 116 checks with
zero warnings/errors. Independent review inspected exact source/binary lineage.
The declaration candidate is 0.3.0, while other protocol schemas retain their
independent versions. Foundation receives concrete declarations, not a new design
assignment.

Ten separately compiled DLLs exercise 45 original-.NET/ordinary/optimized inputs
in Node and Chromium, including generic identity, cyclic metadata and module
initializers. Three actual negative joins fail before emission. Native worker
ownership, real router/state/form/Dialog lifecycles and type-only export/bare npm
import repairs add separate ecosystem evidence. The next work still includes
full generated serializers across modules and complete local-tooling seams.

This checkpoint preserves all 75 planned candidates, implementation authorization
false, existing graph edges and original PRs. It is a substantive publication
increment, not final research acceptance. Exact commit/CI linkage is maintained
in handoff and the graph's current Design pin.

### Third checkpoint: verifier defects, public facades and local publication

The historical language association is now 181 generated-associated, ten
compile-time-only and two non-executable rows. The independent 24 supplements
have 22 generated associations and two projection-only entries. This closes
inventory blanks while leaving explicit semantic branches active. TypedReference,
managed varargs, broader dynamic/portable equivalence and complete generic C03
integration are not silently marked complete.

Independent C03 mutation review exposed five real wrong acceptances. The repaired
consumer now checks exact declaration/value/category relationships and operation
matrices; valid producer Boolean/Char conventions were corrected as explicit
semantic nodes. Actual 65-, nine- and 224-input corpora pass typed ordinary/
optimized and C03 formatting variants, with 112 malformed-record controls,
three publication controls and six source-to-tool-build controls kept distinct.

Actual public CompareInfo, stateful UTF-8 Decoder and Regex matching/capture/split
source closures execute 5,606, 605 and 2,242 requests per variant. Independent
source/artifact/expected-result and exact-call review reproduces 196 keys over
195 selected rows. E08/E10's localized message differences are explicit and are
not included in their selected result/exception-type comparison. Replacement,
other encoding state, wider collection/LINQ/date algorithms and necessary exact
member closure continue separately.

E03 now extracts effective STJ metadata from the actual separate Services PE,
compiles codecs against that identity, and verifies both root and inherited
property MVID/token contexts. Its 152 complete stateful observations pass through
four independent assemblies on .NET and JS/Chromium. TG06–08 execute the normal
MSBuild graph, exact PDB/source capture, real Node/browser breakpoints, measured
backend reuse and physical-process publication. Actual review counterexamples
required candidate-to-snapshot binding and separation of cold/warm work statistics
from deterministic publication identity.

N08 extends actual React Hooks, streams, hydration and lifecycle comparisons.
N09 moves a real Checker graph through independently compiled public C07
consumption into generated package callers. Semantic review repaired four invalid
shape acceptances, lost predicates and collapsed cross-module export identities;
independent graph identities and dedicated controls now have their own finite
profile. The unchanged sixty Kotlin rows each have a new explicit evidence join.

Continue the connected compiler/runtime combinations, public BCL source families,
serializer policy extensions and package/development seams from these results.
A newly found nested-cleanup failure and the ongoing local package experiment
are active research, not completed checkpoint evidence. The fixed 75-task graph,
product authorization and two original PRs remain unchanged. This increment is
published for review while the expanded research mandate remains open.

### Fourth checkpoint: generic constraints, native packages and stateful codecs

A real Regex source closure exposed nested cleanup and pending-transfer errors.
The repaired runtime retains parent pending transfers while an inner target
remains inside its cleanup, and catches retain their own exception identity.
Independent review executes eight additional .NET/ordinary/optimized cases;
controlled async uses a new explicit completion gate while the original Task.Yield
source and both legal scheduling traces remain preserved.

Public C03 now carries generic owner/ordinal identity, open signatures and closed
substitution/constraint proofs. Independent review found five invalid unused-type
instantiations accepted by the first consumer. Final admission checks argument
kind, nonnullable struct rules and actual PE abstract/byref-like/public-constructor
facts. Thirty additional controls include those five and three further profile-
kind false acceptances; all original inputs now reject. The 37 original generic
controls and earlier 112 rules remain separate. Final 36/65/9/224/5/13-input
corpora run through official .NET, typed ordinary/optimized and two C03 formatting
outputs. Selected results/types match; main/operator message-only differences
remain explicit. Broader constraints and dynamic semantics remain active.

E11 compiles actual Regex replacement parser/rule/callback bodies and executes
10,548 requests per variant, with 257 independent expectations and exact pinned
Unicode simple-case data. E12 compiles stateful UTF-8 Encoder/fallback/Rune/String
bodies and executes 1,126 requests per variant, including custom callbacks,
invalid arguments and original upstream assertions. Independent review repairs
then reruns the original cross-Encoder fallback-identity failure. The current
source/call join is 233 keys over 231 selected rows; counts exclude private and
outside-profile members and retain slot-only calls separately.

N10 fixes actual callable-intersection, optional-write and native-number-domain
counterexamples. N11 then packs that unchanged generated facade and binding
metadata into a local NuGet archive, builds a new PackageReference consumer and
imports both real PEs. Original Zustand is independently installed from verified
registry archive bytes. Node and Chromium execute thirty native-equivalent cases
and two declaration-violation rejections per variant. Six installed NuGet payloads,
52 native files, real metadata and 22 parsed-admission controls are independently
checked; parsed controls are not physical package-corruption tests.

TG09 executes real NuGet library/analyzer/buildTransitive installation and compiled
npm archives, original C# source maps and actual TS6/native-TS7 consumers. A review
counterexample repaired aliased package artifact paths. Cold debugging passes;
late attach to warmed code produces zero pauses. Normal-flags reload preserves
URL breakpoints and restores thirteen mapped pauses, with explicit application-
state reset. The unresolved warm path is retained rather than hidden by tier flags.

Formal algorithms, exact source mappings, reconstructible cases and task packets
are updated together. The independent review ledger records original failures,
repairs, output hashes and comparison domains. This publication still leaves the
complete round-three gate open; the 75 candidates, dependency graph, Linux scope
and product authorization boundary are unchanged.

### Fifth checkpoint: typed storage, source collections and runtime metadata

The stable shared compiler now incorporates the reviewed array/interface relation,
TypedReference execution/effect rules, constrained Equals/null-receiver repairs
and an observer-only nullable/derived-field correction. Its sixteen combined
groups contain 3,079 inputs per JS output with complete raw agreement and zero
retained frames. Independent domain reviews retain their actual bounds: original
TypedReference 116 and effect delta, array 1,297, constrained equality 1,537 plus
targeted null/reference calls, and observer 44. The combined replay is not
relabeled as a second independent replay of every historical compiler corpus.
The 24 supplement rows now have 23 bounded generated associations and one
projection association; that accounting does not close every semantic branch.

BCL E13 adds 1,122 span/state Encoder/Decoder inputs with 243 explicit expected
results and reproduced ASCII tables. E14 adds 1,275 List range/bulk/predicate and
ToList inputs, 35 original List members, original assertion bodies and independent
tail/alias expectations. Independent review preserves twelve message-only
differences and two non-List ToList rejection controls outside the positive count.
The exact source/static/positive-call join is now 281 keys over 277 declaration
rows; the complete selected target remains 11,076 declarations. These new rows
are not added arithmetically to historical overlapping attempts.

E04 executes mutable JSON metadata and real compiled modifier, accessor, callback
and codec bodies, with exact PE/MVID/member ownership. Its algorithms distinguish
64 weak caching contexts, first-used equivalent options, raw terminal entries,
separate configuration failures, property-parent/list mutation rules and typed
single-value versus root-operation ownership. Independent review exposed parsed
metadata type/row/key false accepts and incompatible/null resolver results; retain
those original controls and the repaired admission/execution evidence. Existing
C10 records express the resulting exact service/call bindings; no speculative
new declaration unit or competing serializer contract is introduced.

All formal algorithm/source/validation changes are paired with their existing
implementation packets. New work remains active for vararg/pinning/native-address
combinations, additional BCL closures (including the original TimeSpan/Int128
counterexamples), broader dynamic/serializer/binding profiles and the unresolved
warm-debug path. Isolated candidates with independently found failures do not
enter the stable shared compiler or receive completion credit. This checkpoint
does not authorize product implementation or close the expanded research gate.

The following round-two sections are preserved historical research and delivery
records. Their completion statements do not close the expanded round-three gate.

## Round two: Linux-only implementation-level research

The user's second-round supplement reopens research depth and evidence coverage.
The latest explicit platform instruction limits current work to **Linux**.
Linux x64 is the available execution baseline. Browser, Node, .NET and Native AOT
experiments run on Linux; Windows, macOS, Android, iOS and other host-port work are
outside this round and are not outstanding acceptance gates. Host restrictions
inside Linux/browser/Node remain distinct from language support.

Continue existing PRs Design #25 and Plan #42 on task/Korda-React-01. Remote PR
heads at round-two opening were checked: Design 35a2f96fd5d0f567671989b9daf4d0eb426846ad and Plan
847d03abb5823ce1b6b1ed30035cd7c85d63deb2, both open and unmerged. Retain all valid
first-round evidence, source pins and design decisions unless new evidence requires
a specific correction. Do not restart the project or create another direction.

### Final reviewed Design and implementation plan

The immutable Design baseline is
[`95ce19726f6d9f36a420a1d7cafdf4983ef64456`](https://github.com/IzuSharp/Korda-Design/tree/95ce19726f6d9f36a420a1d7cafdf4983ef64456/docs/korda-react),
candidate contracts 0.2.0. It includes the earlier typed interop checkpoint
`af629379bd28c5b3c88ee180111b201dceb442d0` and graph/wire checkpoint
`d9fd771969f2337c519237c5418077bfd69933b7`. The final sixteen-unit Contracts
assembly has 802 public types and 86 bounded protocol observations; the 72-check
wire checkpoint remains historical. Its amended producer/consumer build was rerun.

All 60 Kotlin baseline rows now join current language/library/import/export
evidence separately. The independent C# inventory retains 193 historical entries
and 24 supplements. The 34-family BCL target selects 206 types, 11,076 declarations
and 1,544 linked accessors. Across 37 admitted suites, 179 rows have exact helper
registration, 362 have static references and 336 have observed attempted calls;
none of those counters is complete behavioral acceptance.

Normalization, Complex/Hypot/matrix/FMA and collation now have selected current
source/data mechanisms and bounded local results. The final review retains the
two generated Single signaling-NaN failures and distinguishes their passing
550-input raw-bit model. It also separates portable collation comparison from
native-produced elements and the independently checked data reader. These are
specific product implementation and acceptance obligations, not unanswered basic
representation choices or difficulty-based exclusions.

The graph and all 77 direction Markdown files pin the same final Design commit.
There are 75 planned candidates, 74 start edges, 438 acceptance edges and 506
distinct combined edges. The graph is acyclic; every task reaches final acceptance
through acceptance dependencies. After Foundation's explicit one-time transfer,
all production/test write scopes and the sixteen declaration files have unique
owners. The longest unweighted prerequisite path contains 20 nodes / 19 edges.
All product tasks remain unauthorized. The maintained handoff records final
document checks and publication; temporary implementations and raw results are
excluded from both repositories.

### Required delta and closure rule

The published first-round profile already contains B01–B34. Earlier summary text
counted 33; correcting that omission does not add or validate a family.

The published starting matrix was independently recomputed: among 193 historical
C# rows, 173 had no registered local evidence, five had .NET-only evidence, two had
bounded generated numeric evidence, eleven had manual-model subset evidence and
two were documentation/compiler-service entries. The 24 supplements had no per-row
local evidence column. Keep all 34 BCL families and 60 Kotlin parity rows in scope.
Join new evidence to the exact row/member and branch; count distinct capabilities
separately from input permutations.

The first round-two technical Design checkpoint is
10d4a33981d75215994e94c57c3cc1270a36c922: 16 compiled contract units, 18 structural
checks, 83 bounded generated scenario entries / 86 inputs per variant, and a
separate 34-snippet compile-time corpus. The maintained handoff gives the exact
limits and revision linkage. This checkpoint does not close the expanded mandate.
The selected hybrid main frontend reuses official Roslyn synthesis after public
source-semantic capture; complete canonical import and all remaining research
obligations are still required.

The next Design increment, `1b75eb4fa6fe69dfdec75ec528cc1f9902857b3d`, records
20 contract/protocol checks, explicit native UTF-16 and pre-Emit carrier contracts,
actual generated read/write/HTTP materialization and original C# debugger evidence.
Writer coverage is 36 cases per variant; 65,544 default-encoder inputs test one
scalar algorithm. The maintained handoff and dedicated Design validation ledgers
record exact bounds. These published increments do not close the canonical IR
integration or remaining BCL/npm/plan reconciliation work.

Design `c236daf82177796a2c02f7febaf22733ebe20a48` next publishes the curated
34-family exact BCL index and E01–E12 algorithm/evidence records: 206 types,
11,076 declarations and 1,544 separately linked accessors. Its 207-key helper
registry, 179 registered rows, 301 static rows and 289 attempted-invocation rows
are separate evidence axes. Dynamic Runtime Regex source compilation now matches
2,564 requests per variant; the maintained handoff states the actual limits.
Remaining persistent/concurrent, numeric/globalization and connected ecosystem
mechanisms continue as research rather than being transferred to Foundation.

Design `a860c463aaa3e620e3c3c697172db4cd7b5520ed` reconciles the selected hybrid
frontend across eleven architecture/language documents. L01–L15 reach 120 distinct
scenarios / 123 inputs per ordinary/optimized variant. The separate actual C03
producer/verifier/consumer lane checks 18 inputs, three suspension snapshots per
formatting variant and fifteen rejection cases. Its proof binds both canonical
module and exact-member catalog; formatting is not optimization evidence. The
maintained handoff records limits and the reviewed tree. Complete IL/canonical
coverage, real ecosystem connections and the final graph remain required work.

Design `33f0dcc08c657a12e618ca67f7a626cb5faedda6` establishes the selected
persistent AVL/builder, default frozen hash and concurrent queue mechanisms using
actual Runtime source bodies. Independent original .NET oracles and both generated
variants agree on 68, 60 and 78 inputs respectively. The same generated Int32 queue
segment also passes six actual Linux Node-worker runs with two producers and two
consumers. These bounded results do not certify arbitrary shared managed-reference
storage or every public collection overload. The maintained handoff preserves
those limits; normalization/provider and remaining numeric research continue.

Executable language coverage must trace real C# source through official .NET
execution, Roslyn binding, owned IR, lowering, generated JavaScript and actual
JavaScript execution. Record optimized/unoptimized behavior, side effects,
identity, exception phases, cancellation and cleanup where applicable. Pure
compile-time rows instead require appropriate real binding/inference/diagnostic
tests. A handwritten model or .NET-only run cannot close a generated-code row.

Build a shared experimental compiler and reusable Linux differential runner outside
both document repositories. Local implementations may be extensive. Keep alternate
frontend/runtime experiments attributable to their actual path; a route change
requires evidence and an explicit contract correction. Ordinary static code must
not acquire a mandatory interpreter or browser CLR/Wasm runtime.

BCL scope must become an exact type/member/overload inventory with source,
algorithm, dependency, representation, exception, test and implementation-owner
mapping. Determine actual required scope from compiler and application consumers;
do not shrink normal language/library requirements to make coverage appear closed.
Curated normative API/evidence indexes may be maintained documents; raw metadata
dumps, experiment code and generated bindings remain local research material.

Deepen each implementation packet with exact signatures, nodes/fields, algorithms,
port edits, inputs, expected IR/JS/observations and negatives. Compile-check the
shared interface declarations locally. Foundation instantiates already determined
contracts rather than designing the missing core interfaces. Split tasks when
independent algorithms/ownership justify it; 48 is not a fixed task-count ceiling.

### Concurrent research and writing ownership

| Stream | Initial ownership | Integration boundary |
| --- | --- | --- |
| Language/compiler | Recompute language evidence, expand actual source-to-IR-to-JS coverage, declarations/generics/dispatch/control/value/ref/EH/async/iterator/dynamic routes and high-risk combinations | Publish real experimental compiler inputs/outputs and stable owned IR/runtime seams for other streams; no case-name or oracle-result substitution |
| BCL and backend reference | Exact reference-assembly member inventory, concrete Runtime ports and upstream tests, collections/LINQ/text/regex/time/math, Kotlin/backend parity gaps | Consume shared compilation seams, distinguish port tests from generated C# tests, reconcile representations with language owner |
| Interop/npm/Props | Real Checker type projections and C# positive/negative consumers across representative libraries; real React behavior and Linux browser/Node lanes | Keep one BindingGraph and Props API; contribute actual generated bindings and normal compiled consumers to integration |
| Coordinator/integration | Linux scope, maintained plan/handoff, compiled public-contract assembly, Code First/shared code, toolchain/incremental/source maps, cross-stream integration and publication | Own shared indexes, task graph, CI and immutable cross-repository pins; independent authors reread major changes |

Research and formal writing proceed concurrently with exclusive file ownership.
Use successive focused waves when an owner completes an independent subsystem;
do not park all work behind one unfinished compiler component. Final claims still
require the real connected path, not only interface-compatible doubles.

### Evidence and publication gates

Keep separate evidence states for .NET compilation/execution, semantic extraction,
IR conversion, lowering, generated JS execution, full differential comparison,
upstream test execution/adaptation, algorithm port, manual model, unverified,
falsified, environment-blocked and demonstrated platform limitation. Maintain the
eight separate coverage axes requested by the user: language, members, imports,
exports, npm mapping, Props, Full Stack, and tooling/optimization.

For each meaningful closed research increment, update maintained design and packet
content, review the complete staged diff, run applicable document checks, commit
and publish to the existing PR branch. Preserve a reconstructible recipe from
fixed sources, algorithms and test inputs rather than only scratch paths. Never
upload experimental compiler/runtime/BCL projects, raw tests/logs, generated
outputs, dependencies, binaries or agent reports to any external destination.

Round two cannot be declared complete while important executable feature families,
necessary member algorithms or core contracts still require basic research by a
future implementer. Continue source study, local implementation and differential
validation for solvable gaps. Record genuine external blocks and alternative
attempts honestly. No medium-scale application delivery is added in this round.
All product tasks remain planned_candidate / implementation_authorized false.

## Mandate and authority

Design a modern C# JavaScript target with Kotlin/JS and Kotlin Wrappers as the
minimum product capability reference. Research the entire stable C# language
independently: Kotlin is not a ceiling on C# support. Deliver source-backed
architecture, bounded executable experiments, public contracts and an independent,
implementation-ready parallel task graph. This study does not implement the
production product.

The user's final supplement supersedes the earlier invitation to use a React
Fluent Builder: React has one strongly typed, declarative Props model. Investigate
object initializers, target typing, required/init properties, collection expressions,
generics and lambdas. Do not maintain multiple equivalent component authoring APIs.
Type representation, children, callbacks, optional values, property composition,
binding generation and lowering must be determined from source and experiments.

Only IzuSharp/Korda-Design and IzuSharp/Plan may change, on
`task/Korda-React-01`. IzuSharp/Korda is read-only. Do not push main, merge PRs,
execute future product tasks or modify unrelated directions. Deliver two reviewable
PRs after the research gates pass; external blocks must remain explicit if they do not.

## Baselines and isolation

| Repository | Initial main commit | Role |
| --- | --- | --- |
| Korda-Design | ca66e1150122377a893d44b0c6456cabaa2e4233 | Maintained research conclusions, target profile, contracts and design |
| Plan | ab712769a54d1870a73c07f2b8f356aa4821d545 | This plan, handoff, task packets, dependency graph and delivery status |

No task branch or matching PR was found at startup. Use independent task-named
worktrees. Proposed formal paths are `docs/korda-react/` in each repository;
maintain this plan and [handoff.md](handoff.md) in this batch directory. Preserve
historical task identities, statuses and accepted conclusions. Check current remote
heads again before publishing final changes.

## Product scope

The target emits standard JavaScript and normal web assets. C# application logic,
React, npm, browser APIs, Node extensions, shared contracts and compatible shared
business logic are first-class concerns. React and npm implementations remain
upstream dependencies. A browser CLR or .NET WebAssembly runtime is not the main
execution mechanism. Necessary, independently trimmable semantic helpers are
allowed; JavaScript still has its own garbage collector.

Keep frontend, compiler core, IR/lowering, emitter, optimizer, standard library,
interop, binding generation, framework bindings, Code First and tooling separated.
No compiler dependency on React, one npm package, an ORM or a server implementation.
Do not assume arbitrary NuGet/OS APIs can run in a browser, or that C#-to-TypeScript
automatically preserves C# semantics.

## Research streams and ownership

The first plan and handoff must be committed and pushed before large parallel
research starts. The environment currently exposes four concurrent agent slots;
one coordinator and up to three independent researchers can work simultaneously.
Research, formal document writing and future product implementation are three
separate parallelism requirements.

| Stream | Questions and authoritative inputs | Expected outputs and validation |
| --- | --- | --- |
| R1: Kotlin baseline and compiler | Stable Kotlin compiler/stdlib, IR, JS passes, linker, DCE, incremental caches, exports, tooling, official tests | Pinned source map; real support/limitations per capability; pass and module contracts; executable local probes where available |
| R2: C# semantic frontend and runtime | C# specification; Roslyn public operations/CFG versus Bound Tree/lowerers; IL; Runtime/CoreLib/AOT/ILLink; EF Core and Razor | Complete language inventory; CLR-versus-JS semantics; frontend route comparison; numeric/value/ref/async probes; runtime and trimming contracts |
| R3: interop, bindings and React | Kotlin Wrappers and its actual generator; TypeScript and typescript-go; React/DOM and representative real npm declarations | Checker-driven mapping; strong Props model; import/export separation; real-library positive/negative tests; React behavior and integration evidence |
| R4: Full Stack, toolchain and integration | ASP.NET Core, System.Text.Json generation, client generators, Node/browser build tools, source maps and tests | Wire contracts, shared-code target filtering, build/IDE/debug and deployment contracts; differential harness; integration and review |

Streams may be regrouped after source inspection. The coordinator owns this plan,
the handoff, cross-stream contracts, graph assembly, scope isolation and final
publication. Each researcher owns distinct formal files; raw reports and experiments
remain outside both repositories. No simultaneous edits to the handoff or graph.

## Version and evidence policy

Independently establish the latest stable releases actually verifiable at execution
time, with release source, release status, tag and immutable commit. Do not infer a
version from the calendar, previous conversations or a main-branch feature. Record
prerelease or unverified status explicitly. Separate upstream stable capability,
local tool availability and proposed Korda support.

Every important conclusion must identify appropriate specification/source symbols,
upstream tests, local reproduction, positive/negative cases and limitations.
Use distinct labels: source-confirmed, locally-validated, design-inference,
unverified, falsified and environment-blocked. A handwritten JS example is not a
C# compiler result, and a TypeScript type-check is not a C# semantic proof.

## Mandatory coverage record

Create a capability matrix and C# JavaScript Target Profile covering language,
standard library, interop, exports, ecosystem, modules, optimization, shared code
and tooling. Each capability records:

1. Kotlin/JS counterpart, exact source and actual support/platform limitations.
2. C# counterpart and official Roslyn/.NET semantic authority.
3. Proposed lowering, direct reuse/port and independently implemented portions.
4. Separate C# internal language, standard library, JS import and JS/TS export status.
5. Local verification, missing evidence and diagnostic/boundary behavior.
6. Implementation task, acceptance cases and justification for any true exclusion.

Independently enumerate all stable C# feature generations and current feature
specifications. Do not group language constructs so broadly that important C#-only
features disappear. Difficulty is not a platform impossibility. If an important
Kotlin capability lacks a credible Korda route, inspect further mature sources and
test alternatives rather than reduce scope or declare completion.

## Experiments and decisions to resolve

- Compare Roslyn public semantic APIs, selected source-level lowerers, a maintained
  frontend fork and IL input on semantic fidelity, source maps and maintenance.
- Compare direct JS, TS intermediate and JS plus declarations. Establish whether
  a mature emitter/checker can be reused without losing C# integer, value, generic,
  exception, evaluation-order and lifetime behavior.
- Exercise overflow/division/64-bit/decimal, mutable struct copies, boxing,
  constrained dispatch, refs, closures, iterators, async/cancellation and disposal
  against .NET; distinguish full prototype results from isolated helper probes.
- Inspect actual Kotlin pass ordering, module/link and standard-library decisions.
- Exercise missing/null/undefined, overloads, callbacks, receivers, Promise and
  modules through the proposed interop mechanism.
- Run TypeScript Checker against real npm declarations, including unions,
  intersections, conditionals, mapped/indexed/template literal types and generics.
  Do not hide mapping gaps behind object/dynamic.
- Validate one canonical Props API, required/optional fields, children, key/ref,
  callback identities, property ordering and real React rendering behavior.
- Validate Code First serialization, errors, cancellation and compatible shared
  logic, including server-only code exclusion. Network calls remain explicit.
- Establish source-map, incremental invalidation, module, local build and browser
  test contracts. Measure bounded baselines with stated limitations.

## Formal design and implementation planning

The Design deliverable must define concrete data structures, stage interfaces,
pass ordering, conversion rules, diagnostics, package boundaries, lifecycle,
extension mechanisms and real developer examples. Pin mature source reuse and its
license/maintenance consequences. Alternatives need evidence-based decisions.

Each future Plan packet must contain a unique ID; pinned Design contract; upstream
version/SHA/path/symbol; owned files; inputs/outputs; signatures; algorithms;
implementation steps; diagnostics; prerequisites/non-goals; positive, negative,
boundary, differential and integration cases; exact expected results; validation
commands; measurable performance gates; and coordination rules. Future tasks stay
`planned_candidate` and `not_authorized`.

Create an independent DAG using stable contracts and test doubles so frontend,
IR, lowering, emitter, runtime, interop, binding generation, React, Code First and
tooling can proceed in real parallel worktrees. Keep true dependencies and explicit
file ownership. Do not make the finished compiler a universal prerequisite.

## Repository and CI policy

Read and preserve the repositories' current Path -> Type -> Check -> Dependency
Impact CI. Startup plan/handoff are prose covered by `ledger/*.md` and require no
new check. Design `docs/*.md` already covers nested articles. The current Plan
IndependentGraph mechanism can host a new isolated direction; inspect its fixtures
before registering the graph. Reuse schemas and checks where they fit; change
runner/workflow only for a demonstrated general requirement.

Respect the different PR diff semantics of the repositories. Run applicable local
checks and, for CI changes, meaningful positive/negative and real-Git selection
self-tests. Do not add product compiler/npm/database test jobs or artifact uploads.

Only maintained plans, designs, contracts, concise final evidence and necessary
document CI may be committed. Keep clones, prototypes, generated bindings,
dependencies, raw logs, benchmarks, binaries and temporary scripts outside the
repositories. Inspect the full staged diff before every commit; no blanket add.

## Review and completion gates

Independent reviewers must challenge source fidelity, C# semantics, realistic
parity, compiler/ecosystem separation, Props consistency, task readiness, parallel
ownership, CI routing and evidence honesty. Repair findings and repeat affected
validation. Simple React success, document count or green document CI cannot
establish overall compiler acceptance.

Completion requires source-backed route selection, necessary local experiments,
full target/matrix/source mapping, detailed Design and Plan, reviewed independent
DAG, passing applicable CI, clean branch/history audit, pinned cross-repository
versions, current handoff and two unmerged PRs. An objectively blocked gate stays
open with attempted alternatives, impact and a precise continuation action.

## Progress

| Stage | State | Exit evidence |
| --- | --- | --- |
| Repository baseline and constraints | Complete | Current main SHAs and contributor/CI audit; isolated worktrees and direction |
| Initial plan/handoff publication | Complete | Plan aa4d66d2772b05f4427df31c57b88adf9e16852a, pushed before parallel research |
| Parallel source research and experiments | Complete for this research scope | Four actual concurrent owners; four maintained source/validation sets distinguish generated paths, manual models, source inspection and limits |
| Formal contracts and target profile | Complete and published | Reviewed Design 35a2f96fd5d0f567671989b9daf4d0eb426846ad; JS-C01–15, 193 C# history entries +24 supplements, 34 BCL families, 60 Kotlin parity rows |
| Detailed parallel implementation packets | Complete | 48 packets and acyclic graph; separate start/acceptance gates, exclusive domain ownership and exact Design pin |
| Independent technical review | Complete | Cross-owner review, affected reruns and final rereads; 20 recorded finding groups closed, including DTO construction/reader/EH and exact managed codec mapping |
| Repository CI and final PR delivery | Complete | [Design PR #25](https://github.com/IzuSharp/Korda-Design/pull/25) and [Plan PR #42](https://github.com/IzuSharp/Plan/pull/42) are open and unmerged; local Design selects zero, Plan full/PR modes pass seven checks and 54 self-tests each, and both checkpoint Actions runs succeeded; exact revisions and final prose delta are in the maintained handoff |

The final codec review added a bounded 46-observation .NET source-generated
serializer oracle, 42 generated-plan comparisons, four rejected shortcut controls,
four EH comparisons and the ordered-reader source/experiment decision. It did not
relabel hand-modeled constructor bodies as source-compiled product output.

The graph has 48 nodes, 47 start edges, 204 acceptance edges and 245 distinct
combined edges, with a longest prerequisite path of 16 nodes/15 edges. Every
node reaches final acceptance. These are structural scheduling facts, not effort
estimates. The final handoff is the authority for actual PRs and CI delivery state.
