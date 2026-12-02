# JS-BINDING-IR — Canonical binding graph and semantic validation

Status: `planned_candidate`; implementation authorization: `not_authorized`.
Boundary ownership: JS-FOUNDATION seeds the frozen records/interfaces once in
their final directories, without behavioral implementations, then transfers those
files to this module owner. Consume those real shared types; do not create a
second private BindingGraph/NativeCallPlan/protocol copy. Later shared changes
require coordinated contract review, not concurrent edits by multiple owners.
Design revision: `ff1d120571ac15e0e197b8bbbda0308d734e60e1`; JS-C07 v0.3.0 in
`docs/korda-react/interop-bindings.md`.


The complete 0.4.0 declaration candidate units in Design `public-contracts.md` and
`public-contracts-ecosystem.md` supersede abbreviated first-round records. Shared
immutable models live in `Korda.JavaScript.Contracts`; provider algorithms and
React authoring facades remain separate. All execution/host acceptance is Linux.

## Dependencies and exclusive scope

Start/acceptance dependency: JS-FOUNDATION. Consume frozen, provenance-labelled
CheckerGraph fixtures. There is no acceptance dependency on JS-TS-EXTRACT, which
would otherwise risk a schema/extractor cycle. JS-BINDING-GENERATOR and final
integration exercise both real services together.

Own `src/JavaScript/Korda.JavaScript.Contracts/Binding/` and
`src/JavaScript/Korda.JavaScript.BindingModel/{Normalization,Serialization,Validation}/`,
`GraphHasher.cs`,
`Diagnostics.cs`, `tests/JavaScript/Bindings/Model/` and
`tests/JavaScript/Conformance/Fixtures/binding-ir/`. Foundation initially seeds the
shared binding envelope/protocol declarations, then transfers the complete C07
unit to this owner. Coordinate incompatible changes with all named consumers;
Foundation is not a permanent parallel schema owner.
Do not edit the TS adapter, C# generator, package resolver or React definitions.

## Mature references and reuse boundary

TypeScript 6.0.3 `050880ce59e30b356b686bd3144efe24f875ebc8`, Apache-2.0,
`src/compiler/types.ts` (type/symbol/signature contracts) and `checker.ts`
(aliases, intersections, mapped/conditional relations) define the upstream facts.
Use an independently owned graph; do not serialize private TS objects.

Karakum alpha.133 `64c35307615e4a8b45af736cbb1a2c6afbf8861c`, Apache-2.0,
`extension/plugins/{TypeScriptPlugin,DeclarationMergingPlugin,MappedTypePlugin}.kt`
under `karakum/src/jsMain/kotlin/io/github/sgrishchenko/karakum/` provides useful
service/merge scenarios. Its union/conditional Any fallback is rejected. Source
references, notices and transformed fixture lineage must survive any code port.

## Data structures and algorithm

Implement `NormalizeBindings(CheckerGraph, NormalizationPolicy) -> BindingGraph`
and `Validate(BindingGraph) -> Diagnostics`. Nodes include all kinds in JS-C07:
primitives/literals, unions/intersections, object/function/constructor signatures,
tuples/arrays, parameters/named instantiations, mapped/conditional/indexed/keyof/
template expressions, unique symbols, never, unknown and explicit upstream any.

`BindingProperty` carries `Key`, `CanOmit`, separate read/write type IDs, readonly state
and origins. `BindingSignature` retains `this`, optional/rest, ordered overloads, type
parameters, predicates and return type. `BindingModule` retains exact resolved condition
set and entry/content identity. A named external type can defer member expansion
without losing its symbol, arguments or declaration provenance.

1. Validate the input envelope, versions, references and origins. Distinguish
   stable BindingSymbolId from versioned ContentHash. No tool-object memory address,
   process ID or absolute checkout path may contribute to public identity.
2. Assign named identities from package/module/export/declaration identity and
   generic parameter position. Anchor anonymous nodes to canonical named roots
   and labelled semantic edge paths. Traverse roots/sets in canonical order;
   preserve overload/tuple/parameter order. Intern before recursion.
3. Walk reference fields by the exact node/shape/signature schema, including index
   keys, object generic parameters and conditional inferred parameters. A literal
   string such as t1 never becomes a reference by spelling. Keep qualified lexical
   owners for same-file/same-name unique symbols; source spans and Checker's
   diagnostic display IDs cannot determine public names. Decompose recursive graph
   components to validate cycles and scope, and generate
   reproducible local node numbering. Full structural-isomorphism deduplication
   is optional; determinism and correct references are mandatory. Do not use a
   nondeterministic "first encountered" traversal without stable root/edge ordering.
4. Normalize redundant exact union members and literal/primitive forms only with
   semantic proof. Keep overlapping object unions, unique symbols and discriminant
   relations. Preserve intersection constituents plus the Checker's effective view.
5. Validate BindingResolutionConfig and its complete options/input hashes. Reject
   duplicate explicit/additional options, unknown projection-relevant settings,
   mismatched config/lib input hashes and invalid module/resolver combinations.
   Preserve effective strict/optional/indexed flags and ordered path targets.
   Keep open mapped/conditional expressions and scoped operands. Record any closed
   specialization's exact arguments, input hash and source relation; no arbitrary
   generic property widening. Preserve original any/unknown versus missing mapping.
6. Freeze immutable collections, serialize deterministically and compute separate
   graph/content/public-shape hashes. Cancellation or resource exhaustion returns
   a diagnostic and cannot publish a partially valid graph.

## Acceptance fixtures

| Case | Exact expected behavior |
| --- | --- |
| Actual 16-root research fixture | Same optional/read/write distinctions, two overloads, six Query alternatives, closed mapped fields and open conditional relation |
| Root/property inventory order permuted ten ways | Byte-identical canonical output and IDs; signature/tuple order unchanged |
| Recursive tree, mutually recursive generic interfaces and self alias | Terminate with finite references; no stack overflow or dangling ID |
| `name?: string`, required `string \| undefined`, nullable required string | Three distinct metadata shapes; hash changes if any write/presence distinction changes |
| Two unique symbols sharing a display name in different namespaces of one file | Distinct identity; no merge by short name, file or diagnostic display ID |
| Unrelated export inserted before recursive/indexed/generic roots | Same public IDs/names despite changed snapshot-local numbering |
| Duplicated versus shared primitive/subgraph nodes, and literal t1 | Stable chosen structural fingerprints; literal remains text |
| Number index with unchecked reads versus readonly number index | Read number-or-undefined; write number for mutable and no WriteType for readonly |
| Intersection with conflicting property and overload contributions | Preserve upstream effective result and conflict provenance; no last-writer guess |
| Out-of-scope parameter, unknown reference, duplicate export identity | KJSB11xx with paths; reject entire graph |
| Explicit upstream any vs an unprojected conditional | Different node kinds; latter never changes to Any/Unknown automatically |
| Declaration content change with stable symbol name | Stable symbol identity where applicable, changed content/dependent hashes |
| Source root moved to another local checkout | No public hash or emitted-byte change |

## Validation and performance

Implement and run:

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 dotnet test tests/JavaScript/Bindings/Model/Korda.JavaScript.BindingModel.Tests.csproj -c Release
python3 tests/JavaScript/Bindings/Model/verify-determinism.py --repetitions 10
node tests/JavaScript/Conformance/run.mjs --suite binding-ir --configuration Release --require-generated
```

The shared runner is owned by JS-VALIDATION. These graph/schema fixtures identify
their metadata lane; they do not claim to be a generated C# execution proof.
Use actual serialized input permutations, corrupted graphs and large recursive
graphs rather than tests that only call the same constructor twice. Record node,
edge, byte, cold/warm-time and memory counts. On a fixed ordinary object/recursive
fixture, measure discovery/serialization separately from any recursive shape
refinement. Discovery/serialization process each node/edge a bounded number of
times. Refinement uses SCC/worklist processing with explicit iteration/edge budgets and adversarial
cycle/sharing inputs. The scratch full-pass partition experiment proves its finite
vectors, not a linear-time bound; do not hide quadratic rescans in a traversal
counter. Arbitrary TypeScript checking remains outside this module. An unchanged graph rewrites zero output
files. A failed/cancelled graph creates no published package.

Return the reviewed schema/hash vectors, compatibility/version decision and
actual validation commit. Changes to shared data kinds require coordinated owner
review; downstream packages must not maintain private incompatible graph copies.

## Third-round tuple meaning and graph evidence

R3-N03 in Design `npm-round3-validation.md` extracts 60 selected official TS
aliases plus five targeted inputs. The compact research graph is not a completed
C07 wire implementation. Canonical TupleElement.Type denotes the declared/write
value domain; Optional additionally admits undefined in the derived read view.
Preserve label, element kind and readonly status. This meaning uses the existing
record and does not authorize a private alternate tuple schema. Fingerprints
must retain the declared domain, kind and all semantic edges; a read projection
must not erase the exact-optional write distinction. Test graph round trips and
closed variadic suffixes independently from generated execution.


## Third-round actual C07 transport gate

R3-N09 now produces the real C07 records from sixteen Checker roots and consumes
them in an independent .NET executable referencing the existing shared assembly.
Reconstruct its thirty canonical types, two signatures, nineteen symbols and 245
actual inputs, then verify required/unknown fields, references, origins, enum and
closed-profile rules plus independent options/public-shape/content hashes. Its 36
corrupted transports are separate negatives. Preserve UTF-16 code units and exact
IEEE payloads through every private projection stage; never recover them from a
lossy JSON string or rounded integer.

Actual leading-comment and unrelated-export Checker runs retain the prior root
IDs; only the latter changes PublicShape. Restoring source and relocating the
local checkout reproduce canonical bytes. These finite controls do not replace
full generic scopes, symbolic variants, merged declarations, arbitrary module
profiles or resource/cancellation publication tests. The repaired independent
consumer now rederives the defined closed TypeId/SignatureId and signature Scope
from schema-declared type/signature edges. Retain the documented rooted partition
refinement, fixed UTF-16/integer encoding and nominal-symbol identity rules.
Eleven controls distinguish six stale/forged identity rejections from five valid
order/reindex/cycle admissions. Equivalent recursive sharing is stable; changed
semantic properties are distinct. Full open/symbolic identity remains pending.

Preserve the six independent review counterexamples and their original hashes.
Four malformed property/BigInt/tuple/rest records receive structural diagnostics;
predicates retain every field; equal export names retain distinct module/export
identities. Reproduce these semantic repairs independently of stronger ID checks,
so an incidental hash rejection cannot disguise lost information.

R3-N10 adds actual closed Zustand instantiations: eleven roots, 41 canonical
types, eighteen signatures, twelve symbols and 194 input records. A deferred
callable intersection must receive the real Checker's EffectiveShape before C07
serialization; absence cannot be represented as an empty object. Preserve both
constituents and the effective callable/property surface. The independent
consumer's graph/hash admission does not independently prove every upstream
typing decision. Keep that boundary separate from the observed native value
violations and the generated C# projection controls.

R3-N11 preserves this already admitted closed C07 transport and its source/graph
identities inside an independently installed binding NuGet. Package admission
checks exact payload bytes and the actual managed assembly metadata before PE
import; it does not rerun the Checker or independently establish every upstream
typing decision. Keep that distribution validation separate from the remaining
open/symbolic C07 semantic and identity gates.


## Selector overload transport: additional implementation prerequisites

Design `npm-round4-validation.md` R4-N08 carries the actual Zustand 5.1.0
subscribeWithSelector endpoint through C07 wire 0.3 and the unchanged shared
807-type aggregate. The requested roots are DemoState, Subscribe and PlainSubscribe;
the real Checker separately confirms one nonempty mutator tuple. Preserve the
25 canonical types, 12 signatures, 15 scopes and three aliases, with all 84 actual
Program inputs, including eight original package declarations. Do not relabel
this endpoint as complete StateCreator, conditional-type or augmentation transport.
This task remains a planned candidate and defines no additional public kind.

Derive each ordered overload's lexical owner before computing its signature
scope. Singleton callables retain their existing path. Preserve the two real
Subscribe signatures and the independent plain signature. The selector method's
U is shared by selector return, listener pair and equality pair; its name and
ordinal do not permit merging it with another signature owner. In the authored
three-overload control, both U records have ordinal zero and the same name, yet
have distinct public IDs and scopes. Borrowing one in the other's selector return
must fail KJSB1173 even when complete hashes are deliberately bypassed for a
semantic test. Retain owner collision, missing binder, escaped binder, wrong
ordinal, reused signature owner and foreign-scope controls.

ReadType for an optional property includes the implicit undefined read while
WriteType retains the exact declared type. The first local extractor omitted that
read alternative; the corrected consumer refuses its preserved old graph with
KJSB1162. CanOmit alone must not choose a write domain or erase an explicitly
allowed undefined write. Keep dangling read references as KJSB1163 and all enum,
reference and scope checks ahead of downstream projection. The previous bounded
consumer's KJSB1172 on the new overload graph remains its historical capability
boundary; its source/binary is not silently replaced by this local consumer.

The eight semantic mutations, four complete-hash mutations and reexecuted-facts
negative retain their distinct gates. A stale source hash without recomputed
content fails hash admission; actual file-byte/source provenance joins are a
separate producer/replay check. Independent .NET typed/hash admission does not
rerun or prove the TypeScript checker. A valid symbolic graph may still be refused
by a C# projection policy: the actual overlap control passes C07 and reaches
KJSB1201, without erasing an overload or widening a parameter. Preserve that
separation and prohibit partial source/package publication after a failed root.

Coordinator replay reexecutes the author C07 and projection controls against the
same shared Contracts identity. The separately authored original-API reviewer
executes zero C07 and zero C03/managed cases; its native callback/order observations
are not additional schema coverage. Broader symbolic/merged/recursive graphs,
constructor scopes, cancellation and resource bounds remain separate gates.

## Fourth-round typed original-package subscription evidence

Design `runtime-native-subscription-round4.md` records the current finite research route.
Use the TS6 public Checker and retain every actually read Program source and
package-resolution input; the current ordinary-subscribe graph has 87 inputs,
nine types and three signatures. Recompute actual compiler options and graph
identity before admission. Ten actual malformed graph controls and a separate
admitted-snapshot mismatch refuse; root replays the same author definitions.
Do not equate this finite graph with full TS projection or TS7 execution.

This adds bounded research evidence and required implementation behavior; task
status and product implementation authorization remain unchanged.

## Fourth-round managed/native exception composition

Design `runtime-managed-native-eh-round4.md` records the current finite research route.
Carry the new dual-alias selection in the existing public C07 graph, retaining module/export/type/signature/source identities and the exact merge parameter type. The independent consumer resolves closed state, listener, release and merge signatures and recomputes content/public-shape identities. Four actual semantic C07 controls and the 27 C03 native controls are distinct input sets and stages.

A state type ID shared by conversion records does not establish a valid structural carrier. Resolve the actual closed native type and require the selected plain object shape; the repaired primitive-Number false admission demonstrates why ID agreement alone is insufficient. This carrier gate is not managed property access or complete TS structural assignability.

This adds research evidence and implementation obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round returned-native-callable source and lifetime evidence

Design `runtime-returned-native-failures-round4.md` records this finite source/admission/execution result.
The new source-kind gate joins the exact selected public BindingModule.Id and Import mode through ResolvedInput to a unique BindingInput.Key/content, then to actual selected/authored source SHA/integrity. Keep logical graph identity separate from physical path spelling, output location and native module identity. The independent actual C07 reader validates finite shape, origins, compiler options and source/emit joins; the first false unread-package requirement is corrected without changing graph bytes. Private emission receipts do not create a second public BindingGraph or redefine the shared schema. A receipt proves an association only together with the actual source/compiler/AST evidence.

This adds research evidence and acceptance obligations only. Task status,
public declarations, dependency edges and product authorization remain unchanged.

## Fourth-round pending-cleanup and finite source-control evidence

Design `full-stack-pending-cleanup-round4.md` and `runtime-returned-native-failures-round4.md` §12
record separate native and frozen-core admission evidence.

N02/N03 refresh the affected C07 graph hash domains, C06/C03 ABI values, physical header pin and the exact owner's PublicAbi dependency before independent rejection. Preserve selected BindingModule/ResolvedInput/content identity and the finite unique authored-source association. N03 has unique keys and must not be misreported as duplicate-key coverage. Constructed invalid graphs are explicitly distinct from actual admitted Checker facts; no public C07 schema is extended.

This appends research evidence and acceptance obligations only. Public declarations,
task status, graph edges and product authorization remain unchanged.
