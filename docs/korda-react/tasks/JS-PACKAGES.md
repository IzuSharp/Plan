# JS-PACKAGES — Package independent NuGet/npm layers and verify fresh consumers

Design baseline: [95ce19726f6d9f36a420a1d7cafdf4983ef64456](https://github.com/IzuSharp/Korda-Design/tree/95ce19726f6d9f36a420a1d7cafdf4983ef64456/docs/korda-react), candidate contracts 0.2.0.

Status: `planned_candidate`; product implementation is **not authorized**.

Design revision: 0.2 candidate; use the final immutable `design.commit` in the implementation graph and the complete public-contracts declaration units.
Read [execution-protocol.md](../execution-protocol.md) and the graph before work.

## Goal and frozen inputs

Create independently consumable packages with exact facade/semantic/runtime/declaration identities and complete provenance. Validate local package archives in clean consumers before any release is considered.

Packages-compatibility.md fixes C14/C15 manifests. Kotlin Wrappers `8b01510fcad3e6dc985fdc759f5f52e3a9ca3f40` independent package/build conventions; Kotlin `9180ce6a7a7d3627f88b424717583f28ddca052d` npm resolution states; TS6 `050880ce59e30b356b686bd3144efe24f875ebc8` actual program/module resolution; actual React `61aa00df822d0eb76d0362eb8b6fdd3527693efe` is a peer runtime. Use locked package integrities from the source maps, not guessed matching version numbers.

## Dependencies and file ownership

Start: JS-FOUNDATION. Final acceptance: JS-BCL, JS-INTEROP, JS-BINDING-GENERATOR, JS-REACT, JS-BUILD, JS-CLIENT, JS-SERVER, JS-REACT-ECOSYSTEM, JS-NPM-CONFORMANCE.
Develop packaging manifests and clean-consumer harness against frozen stub packages. Final acceptance packages real modules and their complete JS-C04 artifacts, including actual browser/Node/server-renderer modules through JS-REACT-ECOSYSTEM. Module project/runtime files stay with domain owners; this task owns packaging rules, local archive assembly and compatibility tests.

| Files | Responsibility |
| --- | --- |
| `eng/javascript/packaging/{pack,verify,manifest,provenance}.py` | Deterministic local archive assembly, allowed files and source/package ledger |
| `src/JavaScript/Packaging/*.props`, package metadata | Shared NuGet/npm conventions, exports/peer metadata and matching artifact identities |
| `Fixtures/packages/{Numeric,Browser,Node,ThirdParty,Shared}/` | Fresh consumers installed only from local archives/locked peers |
| `docs/JavaScript/packages/` | Version/ABI policy, port notices and maintainer update procedure |

## Concrete implementation

1. Define distinct package releases and IR/runtime/export/binding/wire/build ABI versions. Embed exact compiler/runtime requirements in each artifact manifest.
2. Pair reference assemblies with semantic artifacts by assembly identity, source/surface hash and ABI; reject a facade that binds but has no matching JS implementation.
3. Publish granular runtime subpath exports and accurate sideEffects metadata. Keep build-time Babel/TS/Roslyn and optional ASP.NET out of browser packages.
4. Separate Browser/Node/React.Server packages; record npm export conditions, type declaration identity, peer ranges and exact resolved integrity.
5. Generate SBOM/dependency and narrow port ledgers with file-level notices. Preserve Kotlin Dart/GWT and C# specification/tool licensing distinctions.
6. Pack to a temporary local directory, install in clean consumers without workspace/source shortcuts, and verify exports, declarations, runtime import graphs and offline-restored builds.
7. Reconcile TS7 package/source provenance explicitly before a release claim; keep independently identified published package/tag when no reproducible source-build identity is available, never invent it.

## Diagnostics and negative behavior

Reject mismatched schema/runtime ABI, missing semantic artifact, unsupported host, invalid export condition, incompatible peer, untracked port/license or unexpected package file. Metadata-only CLR restore cannot be labeled JS compatibility. Multiple incompatible runtime/React instances require actionable resolution diagnostics, not silent type-identity corruption.

## Validation and expected results

Fresh .NET and npm consumers for a React-free numeric library, browser React app, Node tool, independent real-library binding and shared contract. Positive import/require/types resolution where supported; negative incompatible peer/ABI/profile, missing artifact and stale binding declaration. Inspect final packages for source leaks, unwanted compiler dependencies and correct notices. Run TS6/TS7 strict generated declaration consumers.

Future product acceptance command (not a command executed by this document PR):

```bash
node tests/JavaScript/Conformance/run.mjs --suite packages --configuration Release --require-generated
```

Attribute raw/minified/compressed bytes to reachable helpers. Numeric-only package must not import React/decimal/whole BCL; server renderer must not acquire Browser capability merely from a package barrel. Compare package graph/bytes against the frozen previous baseline under C13, not an empty application.

## Round-two full range and declaration identity

Own `Korda.JavaScript.Contracts/Packaging/PackageContracts.cs` after Foundation.
PackageVersionRange retains ecosystem, full original expression, exact parser
package/ruleset and prerelease policy. Never collapse npm unions/caret/tilde rules
into a minimum/maximum interval. The actual peer expression
`^7.2.1 || ^8.1.3 || ^9.0.0` accepts 7.2.1/8.1.3/9.0.0, rejects 8.0.0/10.0.0 and
rejects 9.1.0-beta.1 under the tested default policy; retain that gap/prerelease
counterexample with the pinned node-semver parser.

Bind generated .d.ts/.d.mts identity to the same PublicAbiModel and JS export
artifact, then run strict positive/negative TS6/TS7 consumers. Include actual
independent package/runtime conformance from JS-NPM-CONFORMANCE, not only extracted
root counts or successfully restored CLR metadata. Keep upstream declaration
errors visible instead of declaring them Korda-generated diagnostic passes.

## Delivery and coordination

Deliver packaging scripts/conventions, local archive consumer tests and provenance ledger. Public NuGet/npm publication, credentials, version release and deployment remain explicitly outside this task's authority.

Keep fixtures/source under owned product paths only after separate implementation
authorization. No public publish, deployment, main push or merge is implied by this
packet. Foundation's seeded declarations transfer to this owner at acceptance;
use the actual frozen types for doubles, never create a parallel contract model.
