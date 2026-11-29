# JS-FOUNDATION — Freeze interfaces, project seams and exclusive ownership

Status: `planned_candidate`; product implementation is **not authorized**.

Design: [IzuSharp/Korda-Design at 35a2f96fd5d0f567671989b9daf4d0eb426846ad](https://github.com/IzuSharp/Korda-Design/tree/35a2f96fd5d0f567671989b9daf4d0eb426846ad/docs/korda-react), contracts JS-C01, JS-C02, JS-C03, JS-C04, JS-C06, JS-C07, JS-C10, JS-C12, JS-C13, JS-C14, JS-C15 version 0.1.0.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Turn the pinned Design boundary declarations into one buildable contract surface and establish module projects/ownership. Implement no semantic pass or renderer. Every downstream worker receives real stable types and fixture formats, so it can compile against doubles without waiting for the complete compiler.

Use C03 BoundModule/IIrPass, C06 NativeCallPlan/PublicAbiModel, C07 BindingGraph, C10 WireContractBundle and C12 BuildRequest/Result exactly. Pin .NET SDK 11.0.100 and Roslyn package 5.12.0/source `1324e1d34a0490454837a22370e75bbaeecffb87`; IR/provider separation derives from Kotlin `9180ce6a7a7d3627f88b424717583f28ddca052d`, KS-02. All other package identities come from the pinned C14/C15 inventories, not latest tags.

## Dependencies and file ownership

Start: none. Final acceptance: this task's independent contract gates .
This task is the brief common start boundary. Its broad source scope is temporary: seed declarations in each final module directory, record hashes/owner handoff, and stop editing that domain after acceptance. Shared solution/dependency registration subsequently belongs to JS-INTEGRATION; no two active domain tasks share a production file.

| Files | Responsibility |
| --- | --- |
| `src/JavaScript/Korda.JavaScript.slnx`, `Directory.Build.props`, `Directory.Packages.props` | Independent JS solution, deterministic/nullable/language policy and exact tool pins |
| `src/JavaScript/Korda.JavaScript.Contracts/Diagnostics/`, `Versioning/`, `Origins/` | Common immutable diagnostics, schema/ABI versions, origins and result envelopes |
| Final-owner model/interface files named by C02–C12 | Seed complete frozen boundary declarations with no fake algorithm; transfer to named owners |
| Each module `.csproj` | Explicit references respecting the Design dependency graph |
| `tests/JavaScript/Directory.Build.props` | Common oracle/test policy; no module-specific fixtures |
| `packages/javascript/package.json`, lockfile | Exact independent build-tool packages; browser runtime is not this workspace package |

## Concrete implementation

1. Enumerate each public boundary type, producer, consumers, final file and schema/ABI version from contracts.md. Resolve any duplicate name before writing source.
2. Seed the declarations in the final module directory, including closed enums/variants and required fields. An unimplemented service uses an explicit test double in tests, not a production success stub.
3. Create project references so IR/contract code has no Roslyn/React/Babel/TS/ASP.NET provider dependency. Provider-specific adapters reference the contract direction only.
4. Establish canonical UTF-8/hash/path rules and deterministic fixture serialization. Numeric literals use tagged exact encodings from C03/C04.
5. Supply one intentionally minimal valid module, one invalid module, one import/export model, one binding graph and one wire model as declared module fixtures.
6. Build all contract assemblies and facade declarations with C# 15 and warnings-as-errors. Compile representative fake producer/consumer pairs against the same assemblies.
7. Record the ownership transfer and API hashes. Freeze the interface version before parallel work begins; later changes go through producer/consumer review.

## Diagnostics and negative behavior

Reject cyclic project/provider dependencies, duplicate contract definitions, invalid enum variants, provider object leakage and conflicting file ownership. Do not omit a hard field merely to make the seed compile. Missing algorithms remain visibly unimplemented outside acceptance fixtures.

## Validation and expected results

Unit tests compare canonical model roundtrips and deterministic hashes. Negative fixtures reject missing required fields, invalid references and provider-only payloads. Compile a fake frontend -> real IR model -> fake backend and a fake Checker -> real BindingGraph -> fake projection. Inspect assembly references to prove no core React/Roslyn/Babel dependency. These are contract tests, not C# execution claims.

Future product acceptance command (not a command executed by this document PR):

```bash
dotnet build src/JavaScript/Korda.JavaScript.slnx -c Release
node tests/JavaScript/Conformance/run.mjs --suite foundation --configuration Release --require-generated
```

Record seed build time/size, but do not set product runtime claims. Contract models must not retain a provider compilation/tree or process-global mutable cache. Test one graph with shared references to ensure interning does not duplicate an unbounded object tree.

## Delivery and coordination

Deliver only contract/project scaffolding, fixture schema and handoff table in the future product repository. JS-VALIDATION owns the maintained runner; before it is available the contract unit projects supply this task's independent validation. The runner command becomes mandatory in the combined foundation/validation acceptance checkpoint.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.
