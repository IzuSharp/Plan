# JS-BINDING-IR — Canonical binding graph and semantic validation

Status: `planned_candidate`; implementation authorization: `not_authorized`.
Boundary ownership: JS-FOUNDATION seeds the frozen records/interfaces once in
their final directories, without behavioral implementations, then transfers those
files to this module owner. Consume those real shared types; do not create a
second private BindingGraph/NativeCallPlan/protocol copy. Later shared changes
require coordinated contract review, not concurrent edits by multiple owners.
Design revision: `35a2f96fd5d0f567671989b9daf4d0eb426846ad`; JS-C07 v0.1.0 in
`docs/korda-react/interop-bindings.md`.

## Dependencies and exclusive scope

Start/acceptance dependency: JS-FOUNDATION. Consume frozen, provenance-labelled
CheckerGraph fixtures. There is no acceptance dependency on JS-TS-EXTRACT, which
would otherwise risk a schema/extractor cycle. JS-BINDING-GENERATOR and final
integration exercise both real services together.

Own `src/JavaScript/Korda.JavaScript.BindingModel/{Types,Symbols,Modules,Origins,
Normalization,Serialization,Validation}/`, `BindingGraph.cs`, `GraphHasher.cs`,
`Diagnostics.cs`, `tests/JavaScript/Bindings/Model/` and
`tests/JavaScript/Conformance/Fixtures/binding-ir/`. Foundation owns the shared
wire envelope/protocol identifiers; coordinate any incompatible schema change.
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

`Property` carries `JsKey`, `CanOmit`, separate read/write type IDs, readonly state
and origins. `Signature` retains `this`, optional/rest, ordered overloads, type
parameters, predicates and return type. `Module` retains exact resolved condition
set and entry/content identity. A named external type can defer member expansion
without losing its symbol, arguments or declaration provenance.

1. Validate the input envelope, versions, references and origins. Distinguish
   stable SymbolId from versioned ContentHash. No tool-object memory address,
   process ID or absolute checkout path may contribute to public identity.
2. Assign named identities from package/module/export/declaration identity and
   generic parameter position. Anchor anonymous nodes to canonical named roots
   and labelled semantic edge paths. Traverse roots/sets in canonical order;
   preserve overload/tuple/parameter order. Intern before recursion.
3. Decompose recursive graph components to validate cycles and scope, and generate
   reproducible local node numbering. Full structural-isomorphism deduplication
   is optional; determinism and correct references are mandatory. Do not use a
   nondeterministic "first encountered" traversal without stable root/edge ordering.
4. Normalize redundant exact union members and literal/primitive forms only with
   semantic proof. Keep overlapping object unions, unique symbols and discriminant
   relations. Preserve intersection constituents plus the Checker's effective view.
5. Keep open mapped/conditional expressions and scoped operands. Record any closed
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
| Two unique symbols sharing a display name | Distinct identity; no merge by printed name |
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
fixture, doubling nodes/edges should not introduce superlinear traversal work:
instrument visited node/edge counts and require each normalized node/edge to be
processed a bounded number of times. Do not make this claim for arbitrary TS type
checking, which is outside this module. An unchanged graph rewrites zero output
files. A failed/cancelled graph creates no published package.

Return the reviewed schema/hash vectors, compatibility/version decision and
actual validation commit. Changes to shared data kinds require coordinated owner
review; downstream packages must not maintain private incompatible graph copies.
