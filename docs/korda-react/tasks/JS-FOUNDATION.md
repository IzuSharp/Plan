# JS-FOUNDATION — Instantiate the frozen contracts and transfer exclusive ownership

Design baseline: [fa5cce8d2715d1ef1be3e6cdc93af939a34a3331](https://github.com/IzuSharp/Korda-Design/tree/fa5cce8d2715d1ef1be3e6cdc93af939a34a3331/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.
Platform: Linux only. Design revision: 0.4 candidate; the final immutable Design
pin is `design.commit` in the implementation graph. Read
[execution-protocol.md](../execution-protocol.md) before work.

## Goal and frozen inputs

Instantiate the already determined complete declarations from Design's
public-contracts-core/backend/ecosystem documents. Foundation creates the buildable
projects and records ownership transfer; it does not reopen the IR, serializer,
interop or Props design. Unresolved foundational research must be settled in the
Design round before this candidate task can be activated.

The research declarations compile together in one provider-free Contracts
assembly. Candidate 0.4.0 contains 807 public types after the evidence-driven
GenericAliasType addition; C07 wire is 0.3. The earlier 0.3.0 assembly has 806
public types and 116 recorded structural/protocol observations. The new build
and targeted independent C03/C07 consumers do not claim those 116 historical
observations were all replayed. Preserve their fixtures and the new alias/scope
controls when constructing the real seed; bounded checks are not acceptance of
a production verifier or compiler.
Pin Linux .NET SDK 11.0.100, C# 15, Roslyn 5.12.0 and every provider/package identity
in the accepted source manifests. No moving latest resolver is introduced.

## Dependencies and exclusive ownership transfer

Start: none. Acceptance: the independent contract/project gates below. Foundation
has a temporary broad creation scope. After acceptance, each complete declaration
file has exactly one final owner; every other task is a consumer/reviewer.

All paths below are relative to `src/JavaScript/Korda.JavaScript.Contracts/`.

| Complete declaration unit | Final file owner |
| --- | --- |
| `Profiles/TargetProfileContracts.cs` | JS-LANGUAGE-COVERAGE |
| `IR/Identity.cs`, `IR/IrModel.cs` | JS-IR |
| `Frontend/FrontendContracts.cs` | JS-FRONTEND |
| `Runtime/RuntimeContracts.cs` | JS-BCL |
| `Backend/JavaScriptAst.cs` | JS-JS-AST |
| `Backend/BackendContracts.cs` | JS-EMITTER |
| `Build/BuildContracts.cs` | JS-BUILD |
| `Binding/BindingContracts.cs` | JS-BINDING-IR |
| `Interop/InteropContracts.cs` | JS-INTEROP |
| `React/ReactModel.cs` | JS-REACT |
| `Host/HostContracts.cs` | JS-DOM |
| `Wire/WireContracts.cs` | JS-WIRE-MODEL |
| `Portability/SharedContracts.cs` | JS-SHARED |
| `Validation/ValidationContracts.cs` | JS-VALIDATION |
| `Packaging/PackageContracts.cs` | JS-PACKAGES |

The Contracts project references only its selected framework assemblies. Roslyn,
Babel, TypeScript, React, HTTP, ASP.NET and native providers reference it in the
other direction. User-facing React/interop/BCL facades live in separate projects;
record declarations for provider planning are not React authoring props classes.

Foundation also seeds the independent JS solution/project files, shared build and
package pins, test properties and suite registry. Shared solution/dependency/npm
registration subsequently transfers to JS-INTEGRATION. Do not keep editing an
accepted domain's files merely because Foundation originally created them.

The independent fixture projects are
`tests/JavaScript/ContractProtocols/Producer/Producer.csproj` and
`tests/JavaScript/ContractProtocols/Consumer/Consumer.csproj`, referencing the real
Contracts project. Foundation has temporary creation ownership of that complete
fixture directory and `tests/JavaScript/Conformance/Suites/registry.json`.
At acceptance, the fixture directory transfers to JS-VALIDATION; the registry
transfers to JS-INTEGRATION. These paths are explicit in the graph. Neither
requires a completed conformance runner for the initial direct protocol checks.

## Concrete implementation

1. Copy the complete accepted declaration units verbatim, retaining namespaces,
   closed variants, identity domains and nullability. Verify their canonical API
   hashes against the Design source fences; no abbreviated parallel model is legal.
2. Build one Contracts assembly, independent producer/consumer fixture projects,
   and the separate authoring facade projects. Add exact dependency references
   without a provider cycle. Production services remain unimplemented outside the
   declared test doubles; no success-returning algorithm stub is installed.
3. Supply minimal valid and invalid fixtures for BoundModule/VerifiedModule,
   NativeCallPlan/PublicAbiModel, BindingGraph, WireContractBundle and build/package
   envelopes. Use real shared types, including module-qualified references and
   exact constants; no dictionary-shaped replacement contracts.
4. Exercise producer -> serialized fixture -> consumer protocols. Keep logical
   module/symbol identity separate from content/version and source locations.
   Literal payloads preserve -0, NaN bits, full-width integers, decimal words and
   arbitrary UTF-16. A source span cannot stand in for a native call-site ID.
5. Implement deterministic fixture encoding/hash and validate only the bounded
   structural rules this task owns. The full canonical IR verifier belongs to
   JS-IR. Profile IDs do not replace resolved profile content hashes in caches.
6. Compile with C# 15 and warnings as errors. Inspect public API and assembly
   references for provider-object leakage. Compile independent producer/consumer
   projects without implementation assemblies and reconstruct the historical 116
   protocol checks: twenty core, fifty historical wire, thirty service-activation,
   two binding-index and fourteen runtime-origin/execution-owner observations. Preserve
   closed generic/service/delegate identities, reader leases/final flags and
   independent index read/write domains and module-qualified activation/throw/
   rethrow origins. Execution PlanOwner separately scopes local EH/type/block IDs
   and closed method arguments; diagnostic origin never substitutes for that owner.
   The original twenty and the later 72-check checkpoint are
   historical subsets; rebuilding the amended declarations is required.
   Include required WireContractBundle.Services and the C10 wire-0.3 activation
   matrix. Reject missing/default/null tables, unmatched service identities,
   incompatible factory signatures/results, premature DTO/reader roles and
   options-to-operation captures. Add public GenericAliasType declaration identity,
   unused arity/default/constraint and lexical binder controls, explicit callback
   this, closed enum domains and arbitrary UTF-16 identity vectors. Reject the
   C07 0.3 envelope in old readers and reject its new kind masquerading as 0.2.
   The declaration assembly candidate is 0.4.0; C07/C10 wire 0.3 and C03 wire 0.2
   retain their independent values. New fixture counts must be reported from
   actual execution rather than adding unrelated historical totals.
7. Record exact hashes, project reference edges and the one-owner transfer table.
   Later changes require affected producer/consumer compilation under the same
   version protocol. Foundation does not become a permanent integration bottleneck.

## Negative behavior and independent acceptance

Reject duplicate/missing declarations, invalid zero IDs, cross-module ID aliasing,
dangling references, invalid return types, conflicting ownership, provider types
in contracts and unversioned payload changes. Verify native argument evaluation
order, omitted argument without an evaluation index, bad-index rejection, two
modules each with origin 1, and diagnostic resolution to the correct document.
Roundtrip C05 activation definitions and ordered throw/rethrow origins across
those modules; reject unknown origin owners and missing local entries. Exercise
the same diagnostic origin with distinct execution owners, exact body-scoped
pending-transfer targets with empty cleanup, and rejection of unknown execution
module/method, stale body content and missing blocks. Those fourteen ownership
controls do not claim a complete EH dispatcher. Suspension preserves the logical
runtime activation ID independently from the shared plan and diagnostic origin.
Changing roots/origins or the resolved content under an unchanged logical profile
ID must alter the appropriate artifact/cache identity.

Compile the complete contract source and all fixture producers/consumers from a
clean Linux checkout. C# authoring facade snippets include required/init/object
initializers, collection expressions, generic component props and callbacks in
one declarative Props API. Contract compilation is not runtime component proof.

```bash
dotnet build src/JavaScript/Korda.JavaScript.slnx -c Release
dotnet run --project tests/JavaScript/ContractProtocols/Consumer/Consumer.csproj -c Release
node tests/JavaScript/Conformance/run.mjs --suite foundation --configuration Release --require-generated
```

Until JS-VALIDATION is ready, the independent contract fixture projects provide
this task's executable checks; the central runner is required at the combined
Foundation/Validation checkpoint. Missing providers remain explicit, not pass.

## Delivery

Deliver complete declarations, project scaffolding, deterministic fixtures and
ownership/API hash handoff. No semantic implementation, renderer, production
library clone, release or application is part of this packet. Foundation executes
resolved design; it is not a substitute for the current research phase.
