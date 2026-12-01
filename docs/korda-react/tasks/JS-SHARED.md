# JS-SHARED — Compile shared business rules and enforce platform/source closure

Design baseline: [3159b5073778500cd20fb79bf0a609816f1aed95](https://github.com/IzuSharp/Korda-Design/tree/3159b5073778500cd20fb79bf0a609816f1aed95/docs/korda-react), candidate contracts 0.4.0.

Status: `planned_candidate`; product implementation is **not authorized**.

Design revision: 0.4 candidate; use the final immutable `design.commit` in the implementation graph and the complete public-contracts declaration units.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Support one ordinary C# business source under .NET and JS while rejecting reachable forbidden host dependencies and protected output content. This is separate from sharing DTO definitions.

Full-stack.md section 8 fixes the algorithm. Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`: Native AOT DependencyAnalyzer static/conditional/dynamic reason edges and ILLink RequireDynamicallyAccessedMembersAction/FlowAnnotations (DS-19/20). Kotlin `9180ce6a7a7d3627f88b424717583f28ddca052d`: UsefulDeclarationProcessor fixed point (KS-07) and real common JVM/JS KV-08. FS-E05 actually compiled shared C# pricing and exercised seven closure cases.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-FRONTEND, JS-MODULE-LINK, JS-JS-AST, JS-NUMERICS, JS-VALIDATION.
Use real JS-C03 identities and the linker's dependency graph; do not maintain a second guessed call graph. Unit tests can begin with explicit edges. Final acceptance uses real frontend/lowering/emitter components in memory; JS-BUILD later wires the guard into MSBuild, so this task must not depend back on JS-BUILD.

| Files | Responsibility |
| --- | --- |
| `Portability/{CapabilityManifest,CapabilityResolver,ClosureValidator}.cs` | Exact symbol/package capabilities and target closure |
| `Portability/{DependencyTrace,SourceExposurePlanner,OutputExposureAudit}.cs` | Reproducible shortest reason paths and independent map/resource admission |
| `Fixtures/shared/{Pricing,Generated,Callbacks,TypeInit,Reflection,Exposure}/` | Positive source sharing and indirect leak/host negatives |

## Concrete implementation

1. Resolve Portable/Browser/Node/ServerOnly/OS/native/thread capabilities from exact symbols/manifests, not namespace prefixes.
2. Seed entry/export/callback/serializer/retained-metadata roots; traverse constructed symbol contexts with reason edges. Reuse linker dispatch and generic dependency candidates.
3. Follow calls, method groups, fields/initializers, constructors, accessors, side-effect imports, generic dictionaries, reflection retention and generated-code dependencies. Run all relevant generators first.
4. Reject unavailable capabilities with the original root and shortest full path; an unresolved dynamic target needs an explicit finite capability/retention policy.
5. Freeze the admitted executable/resource set independently from sourcesContent. Production defaults omit embedded sources; dev embeds only admitted client/shared files, omitting protected mixed files unless verified redaction preserves line positions.
6. Compile shared business rules twice from identical hashes and compare .NET/JS behavior. Project/platform adapters remain explicit.
7. Audit output JS/declarations/maps/assets against the admitted set and sentinel fixtures; DCE alone is not a source-exposure proof.

## Diagnostics and negative behavior

Implement KJSSHARE0001–0003. Error traces distinguish unavailable host capability from unknown compiler implementation. Reject post-generator leaks, unknown reflection closure and forbidden sources/resources before atomic publication. Unreachable server members may be omitted, but their source text is not automatically safe to embed.

## Validation and expected results

Run the FS-E05 680 pricing cases with public compiler components; include checked overflow, short-circuit invalid input and >2^53 money. Reproduce direct/helper/method-group/static-initializer/generated ServerOnly rejection and two safe cases. Add virtual override, generic static, event callback, reflection, side-effect import and resource edges. Negative maps include an unused server secret in the same file as a client method; no output may expose it. A clean and incremental build after capability changes must agree.

Future product acceptance command (not a command executed by this document PR):

```bash
node tests/JavaScript/Conformance/run.mjs --suite shared --configuration Release --require-generated
```

Memoize by canonical symbol/context plus capability requirements; test repeated diamond graphs and cycles for bounded traversal. Diagnostics retain shortest useful traces without copying a full path per graph edge. Source-exposure filtering is build-time work and adds no runtime sandbox/interpreter.

## Round-two canonical closure and ownership

Own the single `Korda.JavaScript.Contracts/Portability/SharedContracts.cs` unit
after Foundation. Consume verified canonical IR/dependency reasons from the hybrid
frontend and module linker; neither public IOperation alone nor a syntax grep is
a complete executable closure after Roslyn synthesis. Native source plans,
compiler-generated methods, exact metadata retention and serializer writer
predicates all contribute edges before admission.

Cache semantic capability closure and debug/source exposure separately. Two modules
with equal local IDs remain distinct, and identical logical profile IDs with
different resolved content invalidate the relevant result. Linux host scope does
not authorize a Browser root to reach Node/ServerOnly/native process APIs.

## Delivery and coordination

Deliver generic portability policy, exposure planning/audit and actual shared-source fixtures. Do not put HTTP, React or an ORM into the core policy. JS-BUILD consumes the validator; JS-INTEGRATION demonstrates the full shared app.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.
